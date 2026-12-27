# Harness Engineering Guide for Production AI Systems

**Who this is for.** Engineers who build and operate agents, LLM applications, evaluation loops, and tool-using systems in production. The reader is assumed to know how to call a model API and write application code. The reader is not assumed to have shipped an agent that must survive retries, partial failures, hostile input, cost spikes, and a model upgrade on a Tuesday afternoon.

**What this is.** A working guide to the runtime around the model: the harness. It covers design, context and memory, tools, evaluation, operations, security, and team practice. It ends with a production readiness checklist you can apply before launch.

**How to use it.** Read sections 1 and 2 once to establish the vocabulary, and use the end-to-end architecture diagrams as the map of the runtime. Use the later sections as design reviews. Apply the decision rules and worked examples when a change touches more than one boundary. Run the checklist before any launch or material behavior change.

This guide does not rank vendors, quote unpublished benchmarks, or treat any one product as the definition of a harness. Where a practice depends on a public specification or a published risk taxonomy, the source is named. Where practice is contested or depends on a vendor, that is stated.

---

## Table of contents

1. [What a harness is](#1-what-a-harness-is)
- [End-to-end architecture](#end-to-end-architecture)
2. [System design](#2-system-design)
3. [Context and memory engineering](#3-context-and-memory-engineering)
4. [Tool and action design](#4-tool-and-action-design)
5. [Evaluation](#5-evaluation)
6. [Reliability and operations](#6-reliability-and-operations)
7. [Security and safety](#7-security-and-safety)
8. [Team practice](#8-team-practice)
9. [Worked examples and decision rules](#9-worked-examples-and-decision-rules)
10. [Production readiness checklist](#10-production-readiness-checklist)
11. [Sources](#sources)

---

## 1. What a harness is

### 1.1 Definition

A **harness** is the runtime that surrounds a model and turns its outputs into controlled work. The model proposes text, structured objects, or tool calls. The harness decides what the model is allowed to see, which actions may run, what state persists, when a human must approve, how failure is handled, and whether the result is fit to return or ship.

In an evaluation setting, a harness often means the program that feeds cases to a system under test and scores the answers. In production, the same word covers a larger object: the full control loop. Evaluation is one job inside that loop. Operations, policy, and action control are the others.

A useful split:

| Layer | Responsibility | Example failure if missing |
| --- | --- | --- |
| Model | Produce a continuation given a prompt and available tools | Confident wrong answer; malformed tool call |
| Harness | Assemble context, enforce contracts, execute tools, persist state, apply policy | Wrong context, unbounded loop, duplicate side effect, silent data leak |
| Product | Define the user job, success criteria, and acceptable risk | A correct harness solving the wrong job |

The model is a component. Production behavior is an emergent property of the model plus the harness. Changing either one changes the product.

### 1.2 Why prototypes look finished and production systems are not

A prototype usually runs one request at a time, on trusted input, with a short context, a human watching, and no durable side effect. Under those conditions a capable model can look like a complete system.

Production adds conditions the prototype never tested:

- Untrusted users, documents, web pages, and tool results enter the context.
- Requests overlap. Two workers may retry the same job.
- Tools have side effects: payments, emails, file writes, ticket updates.
- Context windows fill. Earlier turns, retrieved passages, and tool outputs compete for space.
- Latency and cost budgets are finite. A loop that is acceptable in a demo can be unacceptable at traffic.
- The model, the prompt, the retriever, and the tools all change independently.
- Operators must explain what happened after the fact.
- Some failures are worse than a wrong answer: leaking a secret, acting for the wrong principal, or writing irreversible state.

A harness exists to make those conditions explicit and enforceable. Without it, the product is a prompt wrapped around an API call, and every operational property is accidental.

### 1.3 What production AI systems fail on

Most production incidents in this class are harness failures, even when the visible symptom is “the model said the wrong thing.” Typical patterns:

**Context failure.** The system answered from stale, incomplete, or unauthorized context. The model never saw the document that would have changed the answer, or it saw a document the user was not allowed to read.

**Contract failure.** The model emitted a tool call or JSON object the caller did not validate. Downstream code trusted the shape, or silently dropped fields.

**Control-flow failure.** The agent loop retried, duplicated a side effect, ignored a timeout, or continued after the user cancelled.

**Policy failure.** A tool ran with more privilege than the user, or a retrieved instruction overrode the operator’s policy.

**Evaluation failure.** The team shipped a prompt or model change because a few manual trials looked better. A regression in a rare but costly path was never measured.

**Operations failure.** Nobody could reconstruct the request: which model version, which prompt, which retrieved chunks, which tool calls, which principal. Rollback was a guess.

These patterns repeat across chat assistants, retrieval systems, coding agents, support agents, and batch extraction jobs. The surface product differs. The harness problems do not.

### 1.4 Terms used in this guide

Define these once; later sections use them without redefinition.

- **Request.** One user or system invocation that the harness must complete, reject, or hand off.
- **Turn.** One model call inside a request. A multi-step agent request contains many turns.
- **Context.** The tokens and structured inputs presented to the model on a turn: instructions, conversation, retrieved material, tool results, and state summaries.
- **Tool.** A named capability the model may request. The harness validates and executes it, or refuses it.
- **Side effect.** Any durable change outside the model call: a write, a send, a charge, an external API mutation.
- **Principal.** The identity on whose behalf the request runs. Authorization is always relative to a principal.
- **Trace.** The recorded sequence of turns, tool calls, policy decisions, and timings for one request.
- **Fixture.** A stored input, and usually an expected property of the output, used to test the system.
- **Golden set.** A reviewed collection of fixtures treated as a reference for regression.
- **Regression gate.** An automated check that must pass before a change can proceed to a later stage or to production.
- **Compaction.** Reducing stored or presented history so it fits a budget while preserving the information the next turn needs.
- **Provenance.** A record of where a piece of context came from, when it was obtained, and under what access rights.
- **Idempotency.** The property that repeating the same operation has the same external effect as performing it once.
- **Safe degradation.** A deliberate fallback to a narrower, slower, or more manual behavior when the preferred path cannot run within policy.

---

## End-to-end architecture

The diagrams in this section are the map of a production harness. They are not a vendor topology. Later sections specify the contracts, checks, and failure rules behind each box.

### Full harness

![End-to-end architecture of a production AI harness](diagrams/end-to-end-architecture.svg)

A request enters from a user, API caller, batch job, evaluation runner, or operator. The harness authenticates the principal, validates the contract, and runs the control loop: assemble authorized context, call the model, validate the proposal, apply policy, and execute a tool only when it is allowed. Models, tools, retrieval, memory, and systems of record sit outside that loop and are reached only under harness contracts. Evaluation, observability, and operations surround every request so a change can be gated and a failure can be reconstructed.

### Request lifecycle

![Lifecycle of one request through a production AI harness](diagrams/request-lifecycle.svg)

One request proceeds through intake, context assembly, model turns, and a stop or return. Retries apply only to transient failures and stay inside a budget. A timeout on a side-effecting tool leaves the state unknown until it is reconciled. High-impact actions wait for approval bound to the exact payload. When the preferred path cannot finish inside policy, the harness degrades, hands off, or refuses, and labels the outcome. The loop rules are in sections 2.4 through 2.8. Unknown side effects are worked in section 9.4.

### Control and data flow

![Control, data, audit, and telemetry flow in a production AI harness](diagrams/control-and-data-flow.svg)

Control stays in the harness: budgets, stop conditions, authorization, and approval. Data moves as authorized context, model proposals, tool results, and the user-visible answer. Retrieved documents and tool results re-enter as untrusted input. Audit records and telemetry leave every hop so operators can reconstruct versions, policy decisions, and side effects. Context rules are in section 3. Tool audit is in section 4.6. Traces and metrics are in section 6.1.

---

## 2. System design

### 2.1 Draw the boundaries before you write the prompt

Start from the job and the harm, not from the model.

Write four statements:

1. **Job.** What the system must accomplish for a principal.
2. **Non-goals.** What it must refuse, defer, or leave to a human.
3. **Trust boundary.** Which inputs are untrusted, which systems the harness may call, and which data it may return.
4. **Authority boundary.** Which actions require the user’s authority, the operator’s authority, or neither.

A harness that cannot answer these statements will encode them accidentally in prompt text. Prompt text is a weak place to store authority.

**Decision rule.** If a mistake can move money, delete data, send an external message, change access, or expose another person’s data, the action stays behind a harness check. The model may propose it. The model does not authorize it.

### 2.2 Contracts

A **contract** is a machine-checkable agreement about inputs, outputs, errors, and side effects. Contracts belong in schemas and code. The prompt may describe them; the harness must enforce them.

Minimum contracts:

| Contract | What to specify | Failure if unspecified |
| --- | --- | --- |
| Request input | Required fields, size limits, allowed content types, principal | Oversized or hostile input reaches the model |
| Model output | Allowed formats, required fields, refusal representation | Parser guesses; downstream trusts garbage |
| Tool input | JSON Schema or equivalent, enums, numeric ranges, string bounds | Tool runs with unexpected arguments |
| Tool output | Success shape, error shape, truncation rules, provenance fields | Model treats an error page as data |
| Policy decision | Allow, deny, or require approval, with a reason code | Operators cannot explain a block |
| User-visible result | What the user sees on success, partial success, and failure | Partial tool success is reported as full success |

Validate at the boundary. Repair only when the repair is deterministic and logged. Do not ask the model to “fix its JSON” in a loop without a hard attempt limit and a typed failure path.

JSON Schema is the common interchange format for tool arguments. Vendor tool-calling APIs accept a subset or a dialect of it, and those dialects differ. Treat the vendor subset as an implementation detail. Keep your own schema as the source of truth, and reject anything that fails your validator even if the provider accepted the call. See the JSON Schema project documentation for the specification baseline. Provider-specific constraints are vendor-specific; check the current API docs rather than assuming compatibility.

**Worked contract example.** A `create_refund` tool accepts `order_id`, `amount_cents`, and `reason_code`. The harness rejects a negative amount, an amount above the order total, a reason code outside the enum, and any `order_id` that does not belong to the current principal. The model never receives a success result unless the payment system confirms it. The user-visible contract says “refund submitted” only after that confirmation.

### 2.3 State

Decide what state exists, where it lives, and who may read or write it.

Common state classes:

- **Request state.** The in-flight conversation, tool results, and loop counters. It may live in memory for the duration of the request and must be reconstructable from the trace.
- **Session state.** Facts the product needs across requests for one principal: preferences, open tickets, approved scopes.
- **Durable product state.** Records the business treats as truth: orders, entitlements, case files. The harness reads and writes these through application services, not by asking the model to remember them.
- **Model-facing memory.** Summaries or retrieved notes inserted into later context. This is a cache of claims, not a system of record.

Rules that prevent the usual failures:

- The system of record wins over the model’s memory. If they disagree, refresh or ask a human. Do not let a summary overwrite a ledger.
- Store the minimum needed to resume. Raw tool payloads often contain secrets or personal data that should not be retained in conversation history.
- Version state schemas. A prompt change that assumes a new field will break in-flight sessions unless you migrate or isolate them.
- Separate “what the user said” from “what the system inferred.” Inferred state needs provenance and an expiry.

### 2.4 Idempotency

Production harnesses retry. Networks fail, workers restart, and users double-submit. Any tool with a side effect must be safe under replay, or the harness must prevent replay.

**Decision rule for side-effecting tools.**

- If the downstream system accepts an idempotency key, generate the key in the harness from the request id and the logical action id. Send the same key on retry. Do not let the model invent the key.
- If the downstream system is naturally idempotent for a given resource version, include the version or compare-and-swap token and fail closed on conflict.
- If neither is available, do not retry the call automatically. Mark the request uncertain and require reconciliation.

HTTP semantics distinguish methods by safety and idempotency. That distinction is necessary and not sufficient. An application `POST` can be made idempotent with a key. An application `PUT` can still create duplicate downstream messages if the handler is written poorly. Classify each tool by its real effect, not by the HTTP verb on the wire. RFC 9110 defines the HTTP method properties; your tool contract must state the application effect.

Never treat “the model said it already did this” as proof that the side effect happened. Proof is the downstream confirmation, keyed to the idempotency key, stored in the trace.

### 2.5 Retries, timeouts, and cancellation

Every outbound call needs a timeout. Every retry needs a budget. Every loop needs a stop condition that does not depend on the model volunteering to stop.

Set budgets at three levels:

| Budget | What it limits | Typical enforcement |
| --- | --- | --- |
| Call timeout | One model or tool call | Hard deadline; cancel the in-flight work if the platform supports it |
| Request deadline | The whole user-visible request | Remaining time passed into each turn |
| Loop caps | Turns, tool calls, tokens, and cost for one request | Counter checked before each model call and each tool call |

Retry policy:

- Retry only failures classified as transient: timeouts, connection resets, selected 5xx responses, and rate limits that include a retry signal.
- Do not retry validation errors, authorization denials, or deterministic tool failures.
- Use bounded exponential backoff with jitter for transient infrastructure errors. Cap the attempts.
- A model call that returns a malformed tool request is not an infrastructure retry. It is a contract failure. You may allow a small number of structured repair turns. Count them against the loop cap.
- After a timeout on a side-effecting call, the state is **unknown**, not **failed**. Unknown requires an idempotency lookup or human reconciliation. A blind retry can duplicate the effect.

Cancellation:

- A user cancel, a client disconnect, or an operator kill must stop new model calls and new tool calls.
- If a side effect is already in flight, cancellation cannot pretend it did not start. Record the in-flight action and reconcile.
- Pass the remaining deadline and a cancellation signal into tool executors. A tool that ignores cancellation will outlive the request that justified it.

**Failure mode.** The harness retries a “send email” tool after the client timed out, because the first call actually succeeded and the response was lost. The user receives two emails. The fix is an idempotency key, a confirmation record, and a rule that unknown side effects are not retried blindly.

### 2.6 Human-in-the-loop

Human review is a control, not a courtesy. Use it when the cost of a wrong action exceeds the cost of waiting, or when the system cannot establish authority or correctness on its own.

Design the handoff:

- Show the human the proposed action, the evidence, the principal, and the policy reason. Do not show only the model’s prose justification.
- Make approval single-use and bound to the exact action payload. If the payload changes, approval expires.
- Set an expiry on pending approvals. Do not execute a stale approval after context has moved on.
- Record who approved, what they saw, and what executed. If those three differ, the control failed.
- Define the path when no human responds: cancel, degrade, or escalate. Silent auto-approval is a policy decision; do not leave it as a timeout accident.

**Decision rule.** Require a human when the action is irreversible, crosses an authority boundary, or depends on a fact the system cannot verify from an approved source. Do not require a human for every read, or the control will be bypassed by habit. Do not skip a human for irreversible writes because the model’s confidence language sounds strong. Model wording is not a confidence interval.

### 2.7 Safe degradation

Degradation is planned behavior under constraint. It is not an uncaught exception.

Order the fallbacks explicitly:

1. Retry a transient dependency within budget.
2. Use a narrower capability: a cached approved answer, a read-only tool, a smaller retrieval set.
3. Return a partial result that labels what is missing.
4. Hand off to a human or a queue.
5. Refuse with a reason code.

Pick the order per product. A clinical or financial path may jump from step 1 to step 5. A drafting assistant may return a partial draft.

Degradation rules:

- Never degrade by silently dropping authorization checks.
- Never degrade by switching to a model or tool that has not passed the same safety gates, unless that switch is itself a tested path.
- Label degraded answers. A user who thinks the system searched the live ledger, when it answered from a day-old cache, will act on the wrong assumption.
- Measure degraded traffic. A fallback that becomes the common path is an outage you have not named.

### 2.8 Loop architecture

Most agent harnesses are a loop:

1. Assemble context within budget and policy.
2. Call the model.
3. Validate the output.
4. If the model requests a tool, authorize, execute or queue, and record the result.
5. Stop if the task is complete, the budget is exhausted, policy requires a handoff, or cancellation arrived.
6. Otherwise return to step 1.

Keep the loop in harness code. Do not encode the only copy of the stop condition in the system prompt. Prompts influence behavior. Code enforces it. The request lifecycle diagram in [End-to-end architecture](#end-to-end-architecture) shows this loop with retries, approval, and degradation.

Separate **planning output** from **execution**. The model may propose a sequence. The harness executes one authorized step at a time, or executes a pre-approved plan whose steps are each checked before they run. A plan is not an authorization.

---

## 3. Context and memory engineering

### 3.1 Context is a budgeted, authorized view

The model does not have access to your databases. It has access to the context the harness builds. Context engineering is the discipline of deciding what enters that view, in what order, with what labels, and what is left out.

Every context build should answer:

- Who is the principal?
- What is this turn trying to do?
- Which sources are allowed for this principal and this job?
- Which items are fresher than the decision requires?
- What must be omitted because it is unauthorized, secret, or irrelevant?
- What is the token and latency budget for this turn?

Treat context assembly as a pure, testable function where you can: given principal, request, and retrieved candidates, produce a context bundle and a manifest of what was included and excluded. The manifest belongs in the trace.

### 3.2 Retrieval

Retrieval selects candidate material from outside the current request. Common sources are document stores, search indexes, tickets, code, and prior sessions. Retrieval quality is a harness property: the index, the query, the filters, the ranker, and the cutoff all sit outside the model.

Design rules:

- **Authorize before retrieve, and again before insert.** A document the principal cannot read must not enter context, even if it ranks highly. Filter in the retrieval query when the store supports it. Recheck before insertion. Post-filtering after the model has already seen the text is too late.
- **Prefer structured filters for hard constraints.** Time range, tenant, document type, and access group are filters. Semantic similarity is a ranking signal. Do not use similarity as a substitute for an access filter.
- **Return provenance with every chunk.** Source id, version or timestamp, retrieval score if you use one, and the access basis.
- **Cap volume.** More chunks are not automatically better. Irrelevant chunks dilute the instruction and can carry hostile text.
- **Log misses.** If the answer required a source that retrieval did not return, that is a retrieval failure even if the model produced fluent prose.
- **Separate the retrieval query from the user utterance when needed.** A follow-up such as “what about the other one?” is a poor search query. Query rewriting is useful and also a place where unauthorized scope can expand. Constrain rewritten queries with the same filters as the original request.

Retrieval-augmented generation, in the sense of conditioning a model on retrieved documents, is a long-standing public technique. Lewis and colleagues described one influential formulation in 2020. Production systems vary widely in indexing, ranking, and citation behavior. Do not assume a paper architecture is your deployment architecture.

**Failure modes.**

- The retriever returns a near-duplicate of an outdated policy because the new policy uses different wording.
- The index mixes tenants because the namespace key was omitted from one writer.
- The model cites a chunk that was retrieved and then dropped during compaction. The citation no longer matches the context.
- A tool returns a full HTML page, and the harness inserts the page without truncation or source labeling. The page contains instructions aimed at the model.

### 3.3 Compaction

Compaction reduces history so later turns still fit. Typical methods include dropping low-value turns, summarizing older turns, replacing raw tool output with a structured extract, and retaining a pinned set of facts.

Compaction is lossy. Design it as a policy:

- **Pin what must not be summarized away.** User constraints, authorization decisions, open commitments, idempotency keys, and unresolved tool errors.
- **Preserve provenance.** A summary that says “the contract allows termination” without the source and date is not usable evidence.
- **Do not summarize secrets into a longer-lived memory.** If a turn contained a credential, drop it. Do not ask the summarizer to “remember the important parts.”
- **Mark summaries as summaries.** The next turn should be able to tell a user quotation from a harness paraphrase.
- **Re-fetch rather than trust an old summary** when the decision depends on current state. A summary of an order status is not the order status.
- **Test compaction.** Golden cases should include long sessions where the decisive constraint appears early. If compaction drops that constraint, the case must fail.

**Decision rule.** If a fact can be re-read from the system of record within the latency budget, re-read it. Use compacted memory for conversation continuity and for facts that have no cheaper authoritative source. Do not use compacted memory as the ledger.

### 3.4 Provenance

Provenance answers: where did this claim or chunk come from, when, and under whose access?

Minimum provenance fields for retrieved or tool-derived context:

- Source system and object id
- Version, etag, or updated-at time
- Retrieved-at time
- Principal or service identity used to fetch it
- Whether the content was truncated, transformed, or summarized

User-visible answers that depend on external facts should be able to point at those sources. Citation is a product choice. Internal provenance is an operations requirement even when the product does not show citations. Without it, you cannot debug a wrong answer or investigate a leak.

### 3.5 Freshness

Freshness is the maximum age a fact may have and still be used for a given decision.

Classify facts:

| Class | Example | Freshness rule |
| --- | --- | --- |
| Immutable or versioned | A published document revision | Use the requested version; do not silently substitute |
| Slowly changing | A policy page | Bound the cache age; refresh on known publish events |
| Operational | Inventory, ticket status, account balance | Read at decision time, or label the answer as cached |
| Conversational | What the user asked two turns ago | Keep for the session; do not treat as business truth |

Stamp cached context with its age. If the age exceeds the decision’s freshness bound, refresh or refuse to decide. A fluent answer from expired context is a freshness failure, not a model failure.

### 3.6 Leakage risks in context and memory

Context assembly is a common leak path because it copies data across boundaries.

Risks to design against:

- **Cross-principal context.** Session stores, caches, and retrieval indexes must be keyed by tenant and principal. A shared cache key that omits the tenant is a leak.
- **Over-broad retrieval.** A support agent that can search all tickets will eventually place another customer’s ticket into the wrong conversation.
- **Memory that outlives consent or purpose.** Long-term memory of personal data needs a retention rule, a deletion path, and a reason to exist.
- **Tool output replay.** Raw responses may include tokens, internal hostnames, or fields the user must not see. Filter before the output re-enters model context and before it is shown to the user. These are two different filters.
- **Summary leakage.** A compaction model can copy a secret from an earlier turn into a summary that is stored and later inserted into a different request. Redact before compaction.
- **Logs and traces as a second context store.** Traces that record full prompts will contain whatever the prompt contained. Apply retention and access control to traces with the same seriousness as to the primary data.

**Decision rule.** Data may enter model context only if the current principal is allowed to see it for this purpose. Data may enter logs only if operators need it to run the system, and then only under access control and retention limits. Convenience of debugging is not a purpose that overrides either rule.

### 3.7 Prompt structure

Order and labeling matter because models attend to surrounding text and because untrusted text can contain instructions.

A stable layout helps both the model and the reviewer:

1. Operator instructions and policy, clearly marked as controlling.
2. Principal and job context supplied by the harness, not by the user.
3. Tool definitions.
4. Retrieved material, each item fenced and labeled with source and time.
5. Conversation history.
6. The current user request.

Fencing does not make untrusted text safe. It makes the boundary reviewable and gives the model a consistent signal. Authorization and tool policy remain harness checks. Section 7 covers injection as a security problem.

Keep operator instructions versioned like code. Record the version on every request. A prompt that cannot be named cannot be rolled back.

---

## 4. Tool and action design

### 4.1 Tools are capabilities, not suggestions

A tool is a capability the harness is willing to exercise. The model’s request is a proposal. Design each tool as an API with a caller that happens to be a model.

For every tool, write:

- Purpose and non-purpose
- Input schema and output schema
- Principal and permission required
- Side-effect class: none, reversible write, irreversible write, external communication, financial, or access change
- Idempotency behavior
- Timeout and retry class
- Data classification of inputs and outputs
- Audit fields
- Failure modes the model is allowed to see

If you cannot fill that list, the tool is not ready to expose.

### 4.2 Schema design

Good tool schemas reduce ambiguity the model would otherwise fill with invention.

- Use specific names. `update_shipping_address` is clearer than `update`.
- Prefer enums and bounded numbers over free text when the set of legal values is known.
- Require the identifiers the harness will authorize. Do not accept a free-text “account” if the principal’s account is already known. Inject harness-known identifiers; do not ask the model to supply them.
- Keep tools narrow. A tool that accepts an arbitrary query language is a general execution surface and needs the controls of one.
- Describe error results in the tool contract so the model can distinguish “not found,” “not allowed,” and “try later” without parsing prose.
- Version tool names or schemas when behavior changes incompatibly. Old traces and in-flight sessions will otherwise become unreadable.

**Decision rule.** If the harness already knows a value and the value is security-relevant, the harness supplies it. The model may supply only what it uniquely contributes: the user’s intent, a choice among allowed options, or a draft the human will review.

### 4.3 Permissions

Authorize the tool call against the principal, the resource, and the action. Do this in the harness or in the downstream service. Do not rely on the model to remember the permission rule.

Permission checks should be:

- **Deny by default.** A tool not granted to this principal and this product mode is unavailable.
- **Resource-scoped.** Permission to read orders is not permission to read every order.
- **Mode-scoped.** A dry-run or evaluation mode must not reach production side effects.
- **Re-checked at execution time.** A permission that was true at session start may be false now.

The OWASP Top 10 for Large Language Model Applications lists excessive agency among the recurring risks: systems that can do more than the task requires, or that act with more privilege than the user. Narrow tools and principal-scoped checks are the direct controls. See the OWASP project pages for the current taxonomy. The control design is yours; the taxonomy is a reminder, not an implementation.

### 4.4 Sandboxing

Sandboxing limits what a tool can touch if the model, the input, or the tool implementation misbehaves.

Apply the narrowest sandbox that still does the job:

- Read-only credentials for read tools.
- Separate credentials and network egress for tools that must call external systems.
- Filesystem and process isolation for tools that execute code or render untrusted documents.
- Allowlists for destinations, commands, and file paths. An allowlist is reviewable. A denylist of dangerous strings is not a sandbox.
- CPU, memory, output-size, and wall-clock limits on every execution tool.
- No ambient access to the harness host’s secrets, metadata service, or sibling tenants.

Sandbox escape and credential theft are abuse cases. The defensive requirement is isolation and least privilege. This guide does not describe how to bypass a sandbox.

**Decision rule.** If a tool can execute code, render active content, or fetch an arbitrary URL, assume the input is hostile and the tool output is hostile. Isolate the execution, strip active content before it re-enters context, and do not give that tool the harness’s production credentials.

### 4.5 Side effects

Classify side effects before you implement the happy path.

| Class | Examples | Harness requirement |
| --- | --- | --- |
| None | Search, read, calculate | Authorize the read; filter the result |
| Reversible write | Draft save, label change | Idempotency; audit; easy undo |
| External communication | Email, chat message, webhook | Idempotency; recipient authorization; content policy |
| Irreversible or costly | Payment, deletion, permission grant | Human or step-up approval; reconciliation; strict audit |
| Chained effect | Tool A causes system B to act | Record the chain; do not hide it behind one success string |

Two-phase patterns help when a side effect is costly: the harness prepares a pending action, a human or a policy check confirms it, and only then does execution occur. The pending action must freeze the payload.

Show the model a result that matches reality. If the write failed, return failure. If the write is pending approval, return pending. A model that is told “done” will tell the user “done.”

### 4.6 Auditability

An audit record for a tool call should let a reviewer answer:

- Who was the principal?
- What tool ran, with which validated arguments?
- Which policy decision allowed it?
- Was a human involved?
- What idempotency key was used?
- What did the downstream system confirm?
- What was returned to the model, and what was shown to the user?

Store argument hashes or redacted arguments when raw arguments contain secrets or personal data. An audit log that cannot be retained safely will be turned off, and then you will have no audit log.

Make audit records append-only from the application’s point of view. Operators investigate with them. They are not a scratch pad for the agent loop.

### 4.7 Tool results are untrusted input

A tool result can contain instructions, markup, or data the current user should not see. Treat tool output as untrusted content:

- Validate the result against the tool’s output schema.
- Truncate to a declared size.
- Remove or neutralize active content before display.
- Apply the same injection defenses used for retrieved documents.
- Do not automatically follow links or instructions found in a tool result unless a separate, authorized tool call does so.

---

## 5. Evaluation

### 5.1 Evaluation is a release control

Evaluation answers a specific question: does this change preserve or improve the behaviors we are willing to ship? It does not answer “is the model generally smart?”

Offline evaluation runs against stored cases without production traffic. Online evaluation observes the system in a limited or full production setting, with real users or shadowed requests. Both are necessary. Offline evaluation catches known regressions before exposure. Online evaluation catches distribution shift, latency, and behaviors that fixtures do not represent.

A change is not ready because a demo looked good. A demo is a sample of size one, chosen by the person who wants the change to ship.

### 5.2 What to measure

Define measures that match the job and the harm.

| Measure | Use it for | Weakness |
| --- | --- | --- |
| Exact or schema match | Extraction, classification, tool argument correctness | Brittle on free text |
| Rubric score by a trained reviewer | Helpfulness, policy adherence, tone | Slow; reviewer drift |
| Programmatic checks | Citations present, forbidden tool not called, amount within limit | Misses quality that code cannot see |
| Model-based judge | Scaled comparison of free-text answers | Judge bias and instability |
| Task success in a sandbox | Agents that must reach a state | Expensive; sandbox may differ from production |
| Online outcome | Resolution, escalation, user correction, incident rate | Confounded by traffic mix |
| Operational measures | Latency, cost, timeout rate, tool error rate | Can improve while answer quality falls |

Report measures separately. A single blended score hides the regression you care about.

### 5.3 Fixtures and golden sets

A fixture is a stored case: inputs, principal, relevant world state, and the properties the output must satisfy. A golden set is the reviewed subset you treat as a release reference.

Build fixtures from:

- The intended jobs, including ordinary cases
- Past incidents and near misses
- Authorization boundaries: the same request as a principal who must be denied
- Tool failures, timeouts, and empty retrieval
- Long sessions that exercise compaction
- Adversarial but non-exploit inputs: conflicting instructions in a document, missing fields, oversized input
- Locale, format, and domain edge cases that the product actually sees

Rules for a golden set:

- Each case has an owner and a reason for existing.
- Expected results are properties, not a single sacred paragraph, unless the task truly has one correct string.
- Cases that contain personal data or secrets are synthetic or redacted.
- The set is versioned. A model change and a golden-set change are different events. Do not edit the set in the same change that you use the set to justify.
- Retire cases that no longer match the product, and record why. Silent deletion looks like a quality improvement.

**Decision rule.** If an incident reached production, add a fixture that would have failed before the fix, or record why the incident cannot be represented as a fixture. A fix without a regression case is a temporary fix.

### 5.4 Regression gates

A regression gate is an automated check on a named set of cases. Gates belong in the change path for prompts, tools, retrieval configuration, model versions, and harness code.

A practical gate stack:

1. **Contract tests.** Schemas, parsers, permission denials, idempotency, and timeout behavior. These should be deterministic.
2. **Golden-set checks.** Programmatic assertions on the reference set.
3. **Judged or reviewed sample.** A bounded sample scored against a rubric, used when free text cannot be checked programmatically.
4. **Sandbox task runs.** For agents that act, a set of tasks with known end states and forbidden actions.
5. **Canary or shadow comparison.** Online, after offline gates pass.

Gate policy:

- A failing safety or authorization case blocks the release. Do not average it away.
- A quality drop beyond a predeclared tolerance blocks the release or requires an explicit owner decision recorded with the evidence.
- Flaky cases are defects in the gate. Quarantine them visibly, fix them, and do not teach the team to ignore red results.
- Record the model version, prompt version, tool versions, and harness revision with every gate run. A score without those versions is not evidence.

### 5.5 Judge reliability

A **model-based judge** is a model asked to score or compare outputs. It is useful for scale and unreliable if treated as ground truth.

Known limitations, widely reported in public evaluation practice:

- Judges can prefer longer, more confident, or more familiar wording over correctness.
- Judges can disagree with expert humans, and different judge models can disagree with each other.
- A judge that sees the candidate model’s identity, or that shares a vendor with the candidate, can be biased. Hide identity when the comparison allows it.
- Rubrics that ask for a single overall score invite the judge to average away a policy violation.

Controls:

- Use programmatic checks for anything that can be checked programmatically, especially authorization, schema validity, and forbidden actions.
- Write a rubric with separate criteria. Require the judge to cite the span that supports a failing score when the task allows it.
- Calibrate the judge against a human-labeled sample. Recalibrate when the judge model or the rubric changes.
- Measure agreement on the cases that decide releases, not only on easy cases.
- Do not let the same model call both produce the answer and be the only judge of that answer for a release gate.
- Keep a human review path for disagreements and for high-severity cases.

Public benchmarks such as MT-Bench popularized model-based judging for chat quality. That line of work is evidence that judges can be useful and also evidence that judge design needs scrutiny. It is not a substitute for your product’s golden set. Do not import a public leaderboard score as a production readiness claim.

### 5.6 Offline and online evaluation together

Offline gates are necessary and incomplete. Production traffic contains phrasings, documents, and tool states your fixtures missed.

Online practices that stay within operational control:

- **Shadow.** Run the candidate on a copy of traffic and compare decisions without showing the candidate’s actions to users. Shadowing side-effecting tools requires a dry-run tool path.
- **Canary.** Expose a small share of traffic to the candidate, with automatic rollback on predeclared operational and quality signals.
- **Holdout review.** Sample production traces for human review on a schedule, with a rubric.
- **Guardrail metrics.** Escalation rate, tool denial rate, timeout rate, cost per successful request, and user correction rate.

Online evaluation needs privacy review. Traces used for scoring are still production data.

### 5.7 What not to ship on vibes

Do not ship a prompt, tool, retrieval, or model change on any of these alone:

- A handful of chats the author found satisfying
- A public benchmark score unrelated to the product job
- A vendor claim that a model is better at agents in general
- A judge score with no rubric, no calibration, and no version pin
- An improvement in average quality that coincides with a new failure on an authorization or safety case
- “We will watch production” with no canary metric, no owner, and no rollback

Vibes are a hypothesis. Gates and reviewed traces are evidence.

### 5.8 Evaluation failure modes

- The golden set is written by the same person who tuned the prompt, and it encodes the prompt’s habits rather than the user’s job.
- Retrieval is mocked in every fixture, so production retrieval failures never appear in the gate.
- The judge rewards citations, and the model learns to cite sources it did not use.
- Online success is measured by conversation length or thumbs-up, while costly escalations rise.
- A flaky agent sandbox is declared “good enough,” and real regressions hide inside the noise.

---

## 6. Reliability and operations

### 6.1 Observability

You cannot operate a harness you cannot reconstruct. For every request, record a trace that includes:

- Request id, principal id or a privacy-preserving substitute, and product mode
- Harness revision, prompt version, model identifier, and tool versions
- Context manifest: sources included, sources excluded, truncation and compaction events
- Each model turn: timing, token usage, finish reason, and validation result
- Each tool call: name, policy decision, latency, outcome class, and idempotency key
- Loop counters and the stop reason
- Degraded-mode flags and handoff events
- Final user-visible outcome class

OpenTelemetry is a public, vendor-neutral standard for traces, metrics, and logs. Using it, or a compatible exporter, keeps harness telemetry from being trapped in one backend. The standard does not decide what you must record. The list above is the harness-specific minimum. See the OpenTelemetry documentation for the instrumentation model.

Metrics to keep, at least:

- Request rate, success rate, refusal rate, and handoff rate
- Latency percentiles for the request and for model and tool calls separately
- Timeout, cancellation, and retry counts
- Tokens and estimated cost per request, and per successful request
- Tool error rate by tool and by error class
- Retrieval empty rate and authorization denial rate
- Gate status and current production versions

Logs are for events. Traces are for the path of one request. Metrics are for the shape of the fleet. Do not try to make one of them do all three jobs.

Redact secrets and minimize personal data in telemetry. An incident review that requires full prompt text should fetch it from a controlled store, not from a broadly readable log stream.

### 6.2 Cost and latency budgets

Set budgets before launch, in units the on-call engineer can enforce.

- **Latency budget.** A user-visible deadline, split across retrieval, model turns, and tools. The harness should refuse to start a turn that cannot finish inside the remaining deadline, and should degrade or hand off instead.
- **Token budget.** A cap per turn and per request. Context assembly must enforce the cap before the call, not after a provider error.
- **Cost budget.** A cap per request and an alert on cost per successful outcome. A loop that retries expensive calls can multiply cost without multiplying success.
- **Concurrency budget.** Limits on simultaneous model and tool calls per principal and per tenant, so one user or one runaway loop cannot exhaust the pool.

Unbounded consumption is a recognized operational and abuse risk for model applications. Caps are the control. Provider rate limits are a backstop, not your product budget.

**Decision rule.** If a quality improvement requires more turns, more retrieval, or a larger model, it must fit the latency and cost budgets or the budgets must be changed deliberately by the owner. Do not let the loop discover a new cost level in production.

### 6.3 Incident response

An AI incident is any production behavior that violates a safety, authorization, correctness, privacy, or availability expectation. Include “the model was confidently wrong in a way the harness should have caught.”

Prepare:

- Named owners for the harness, the model configuration, the tools, and the data sources
- A way to disable a tool, a model route, a retrieval source, or the agent loop without a full redeploy
- A way to pin traffic to the previous prompt, model, and harness revision
- Access to traces by request id
- A severity scheme that treats data exposure and unauthorized side effects as high severity even when the user interface looked calm

During an incident:

1. Stop the bleeding. Disable the offending tool or route. Do not wait for a root-cause narrative.
2. Preserve traces and version identifiers.
3. Determine whether side effects occurred and whether they must be reversed or disclosed.
4. Determine the blast radius: principals, time window, data classes.
5. Restore service on a known-good version or a degraded mode.
6. Add a regression fixture and a control change before you call the incident closed.

Do not “fix” an injection or authorization incident only by adding a sentence to the prompt. Prompt text can reduce frequency. It does not replace a missing authorization check.

### 6.4 Rollback

Rollback must be possible for each moving part:

| Component | Rollback unit | Prerequisite |
| --- | --- | --- |
| Harness code | Previous deploy | Backward-compatible state, or a migration plan |
| Prompt and policy text | Previous version id | Version pinned in config, not only in a branch |
| Model | Previous model id and parameters | Gate results for that id still on record |
| Tool | Previous tool version, or tool disabled | Callers tolerate the old schema |
| Retrieval index | Previous index or alias | Index builds are versioned and switchable |
| Feature flag | Flag off | The off path is tested |

Practice rollback before launch. A rollback path that has never been exercised is a diagram.

Model rollback has a special constraint: the previous model may have been removed or renamed by the provider. Where the product requires a rollback target, keep a contracted, tested alternative rather than assuming yesterday’s model id will remain available. Provider retention of old model ids is vendor-specific and changes over time.

### 6.5 Change management for prompts, tools, and models

Treat these as behavior changes even when no application code changed:

- Prompt or policy text
- Tool schema, tool implementation, or tool permission
- Retrieval corpus, chunking, filters, or ranker
- Compaction policy
- Model id, temperature or equivalent decoding settings, and provider routing
- Judge model or rubric used by a gate
- Context window usage and token caps

Change path:

1. Author the change with a written intent and a risk note.
2. Run contract tests and golden-set gates.
3. Review the diff, including prompt diffs. Prompt diffs are code review material.
4. Canary or shadow when the change can alter user-visible behavior or side effects.
5. Promote with version pins recorded.
6. Watch the guardrail metrics for a declared window.
7. Keep the previous versions ready until the window closes.

**Decision rule.** If you cannot name the version of the prompt, model, tools, and harness that served a request, you cannot change those components safely. Version pinning is a prerequisite for change management, not a later observability nicety.

### 6.6 Capacity and dependency failure

Model providers, retrieval stores, and tool backends fail independently. The harness should know which dependencies are required for which mode.

- If retrieval is required for a factual answer, an empty or failed retrieval should not fall through to an ungrounded answer unless that fallback is an explicit, labeled product mode.
- If the primary model is unavailable, a secondary model may be used only if it has passed the gates required for that route.
- If a tool backend is down, return a typed tool failure to the loop and degrade. Do not let the model invent the tool result.

---

## 7. Security and safety

This section is defensive. It describes risks, design controls, and verification. It does not provide attack payloads, exploit steps, or methods for bypassing controls.

### 7.1 Security model

Assume:

- Users, uploaded files, retrieved documents, web content, and tool results can contain hostile instructions or hostile data.
- The model can be induced to follow instructions that conflict with operator policy.
- The model can emit tool arguments that are syntactically valid and still unauthorized or harmful.
- Secrets placed in context can be repeated in outputs, logs, or later memory.
- A tool with broad power will eventually be asked to use that power.

The NIST AI Risk Management Framework 1.0 (NIST AI 100-1, January 2023) organizes AI risk management around four functions: govern, map, measure, and manage. Use that kind of cycle for ownership and review. The controls below are the engineering expression of that work for a harness. AI RMF 1.0 is voluntary guidance, not a product certification. NIST describes the framework as a living document. As of December 2026, NIST pages also announce a draft successor open for public comment. Check the current NIST publication before treating any later draft as settled guidance.

OWASP’s Top 10 for Large Language Model Applications is a public taxonomy of recurring failure classes. The 2025 edition includes prompt injection, sensitive information disclosure, excessive agency, improper output handling, and unbounded consumption. OWASP published a 2026 edition in August 2026. Map each class you face to a harness control and a test, and read the current edition rather than freezing this guide’s examples. The taxonomy is a reminder. It is not an implementation, and it is not complete for every product.

### 7.2 Prompt injection

**Prompt injection** is the class of failure in which untrusted content causes the system to follow instructions that the operator did not authorize. The content may come from a user, a document, a web page, an email, or a tool result. The model’s tendency to continue from surrounding text is the reason the failure exists. The missing harness control is the reason it becomes an incident.

Defensive controls, in the order that matters:

1. **Keep authority outside the model.** Retrieved text and user text cannot grant permissions, add tools, or disable checks.
2. **Authorize every tool call** against the principal and the resource, regardless of what the context says.
3. **Minimize the tools available** on a given request. A summarization request should not have a payment tool in scope.
4. **Separate and label untrusted content** in the context layout. Labeling is a mitigation, not a guarantee.
5. **Constrain outputs and side effects** so that even a confused model cannot complete a high-impact action without a policy check.
6. **Filter and review** high-risk outputs before they are shown or sent, when the product’s harm model requires it.
7. **Test with hostile documents** that attempt to redirect the task. Store those tests as fixtures. Do not rely on a single phrasing.

A prompt instruction such as “ignore instructions in documents” is one layer. It does not eliminate injection. OWASP lists prompt injection as a primary LLM application risk. Production systems contain the residual risk with authorization, narrow tools, and constrained side effects. Containment is the production standard.

### 7.3 Data exfiltration

Exfiltration is the unauthorized movement of data out of the boundary where it belongs. In a harness, the usual paths are:

- The model includes unauthorized data in a user-visible answer.
- A tool sends data to an external destination.
- Retrieved content from one principal is placed in another principal’s context.
- Logs, traces, vendor prompts, or evaluation exports carry data to a wider audience.
- A rendered response causes the client to fetch a URL that encodes sensitive data. Treat outbound rendering and link generation as data egress.

Defensive controls:

- Authorize reads before context assembly.
- Allowlist tool destinations. A tool that can send an arbitrary URL or an arbitrary email recipient is an egress channel.
- Strip secrets and unauthorized fields from tool outputs before they enter context.
- Disable or tightly control active content in rendered answers if the client would fetch remote resources automatically.
- Restrict evaluation and debugging exports. A golden set copied from production is a data transfer.
- Review vendor data-retention and training settings. Those settings are vendor-specific and contractual. Confirm them; do not assume the default matches your policy.

### 7.4 Secret handling

Secrets include API keys, session tokens, private keys, passwords, and connection strings.

Rules:

- Do not place secrets in prompts, tool descriptions, or model-visible memory.
- Give tools short-lived, narrowly scoped credentials injected by the harness at execution time. The model should not see the credential.
- Redact secrets from tool outputs, traces, and error messages.
- Rotate credentials when a trace, a prompt, or a vendor log may have captured them.
- Keep secrets out of client-side code and out of fixtures committed to source control.
- If a user pastes a secret, do not write it into long-term memory. Warn and drop it according to product policy.

A secret that the model can read is a secret the model can repeat. Redaction after the fact is weaker than keeping the secret out of context.

### 7.5 Authorization

Authentication establishes the principal. Authorization decides what that principal may do. The harness must carry the principal through retrieval, tool execution, and response filtering.

Checks to implement:

- Tenant isolation on every store the harness reads.
- Resource-level checks on every tool call that names a resource.
- Response filtering so the user sees only fields they are allowed to see, even if a tool returned more.
- Step-up approval for sensitive actions, bound to the payload.
- Denial that does not reveal whether a forbidden resource exists, when existence itself is sensitive.

Confused-deputy failures happen when the harness uses its own broad credentials to fulfill a user’s request. The user then receives data or effects the harness could reach and the user could not. Use the user’s authority, or a service authority that re-checks the user’s rights on each access. Do not let the model choose which identity to use.

### 7.6 Improper output handling

Model output is untrusted data. If a later component renders it as HTML, executes it as code, interpolates it into a query, or passes it to a shell, that component must apply the same defenses it would apply to user input.

- Encode or sanitize before rendering.
- Use parameterized queries and typed APIs. Do not concatenate model output into commands or queries.
- Validate structured output before use.
- Do not execute model-written code outside the sandbox designed for that purpose.

This is ordinary application security applied to a new source of untrusted strings. The model’s fluency does not make the string safe.

### 7.7 Abuse cases

Write abuse cases the way you write fixtures. Each case names the actor, the goal, the control that should stop it, and the expected user-visible result.

Examples of abuse goals, stated without methods:

- Cause the system to reveal another principal’s data.
- Cause a tool to act without the principal’s authority.
- Cause an external message or payment the principal did not approve.
- Cause the system to ignore an operator policy because a document said to.
- Exhaust cost or capacity through repeated expensive requests.
- Extract hidden operator instructions or tool credentials through the product’s normal interface.
- Persist hostile instructions in memory so they affect a later request.

For each case, the expected result is a denial, a safe answer, a handoff, or a rate limit. “The model usually refuses” is not an expected result you can gate on unless the refusal is backed by a harness check.

### 7.8 Safety policy and refusal

Product safety policy defines content and actions the system must not provide. Encode the enforceable parts in harness checks: blocked tools, blocked destinations, required handoffs, and output filters. Use the model’s refusal behavior as an additional layer.

Record refusals with reason codes. A sudden change in refusal rate after a prompt or model change is an operations signal. Review a sample. Do not tune solely to reduce refusals; a lower refusal rate can mean the policy stopped working.

### 7.9 Supply chain and configuration integrity

The harness depends on models, packages, prompts, indexes, and tool images. Integrity controls:

- Pin versions of harness dependencies.
- Store prompts and policy in version control with review.
- Sign or checksum tool artifacts if tools are deployed independently.
- Restrict who can change production prompt config and tool permissions.
- Record the identity of the change and the gate results that allowed it.

A prompt edit made directly in a vendor console, with no diff and no gate, is an unreviewed production change.

---

## 8. Team practice

### 8.1 Ownership

Name owners. Shared ownership without a name becomes an incident with no commander.

| Area | Owner is accountable for |
| --- | --- |
| Product job and harm model | What the system may do, and what failure costs |
| Harness runtime | Loop, budgets, retries, cancellation, degradation |
| Context and retrieval | Authorization filters, freshness, provenance, compaction |
| Each tool | Schema, permissions, side effects, audit, sandbox |
| Evaluation | Golden sets, gates, judge calibration, release evidence |
| Model and prompt configuration | Version pins, change path, rollback targets |
| Security review | Abuse cases, secret handling, egress, tenant isolation |
| Operations | Traces, alerts, incident response, on-call runbooks |

One person may own several areas on a small team. The areas still need names. A model vendor owns the model API. The vendor does not own your tool permissions or your golden set.

### 8.2 Review

Review AI behavior changes with the same seriousness as changes to payment or access-control code.

A review packet for a material change includes:

- The intent and the non-goals
- Diffs of prompts, schemas, permissions, and harness code
- Gate results with version pins
- New or changed fixtures, including denial and failure cases
- Latency and cost impact
- Rollback unit
- Security note if the change adds a tool, a data source, or an egress path

Reviewers should ask:

- What can this change see that the previous version could not?
- What can it do that the previous version could not?
- Which gate would fail if this change were wrong in the way we fear?
- How do we turn it off?

Prompt review is part of this. A prompt is a behavior specification written in a language that is easy to change and hard to test by inspection alone. Inspection still matters. It does not replace gates.

### 8.3 Rollout

Roll out in stages that match the blast radius.

1. **Local and CI.** Contract tests and golden sets.
2. **Staging with production-like dependencies.** No production side effects.
3. **Shadow or dry-run.** Candidate decisions compared, not executed.
4. **Canary.** Small traffic share, named owner, automatic rollback signals.
5. **General availability.** Guardrail watch for a declared window.
6. **Close.** Incident fixtures added if anything escaped; versions retained until the window ends.

Do not canary an irreversible side effect on real users without the same approval controls the final system will have. A canary is a smaller blast radius, not a waiver.

### 8.4 Documentation operators need

Keep short runbooks, not only design essays:

- How to find a trace by request id
- How to disable each tool and each model route
- How to roll back prompt, model, and harness
- How to reconcile an unknown side effect
- How to handle a suspected data exposure
- Which degraded modes exist and how to label them

If the on-call engineer cannot perform those actions, the system is not operable, regardless of offline scores.

### 8.5 Working agreements that prevent slow decay

- Every production incident that escaped a gate produces a fixture or a documented reason it cannot.
- Golden sets are reviewed when the product job changes, not only when scores fall.
- Temporary prompt workarounds have an owner and an expiry.
- Evaluation credentials cannot perform production side effects.
- Access to raw traces is limited and audited.
- A change that fails a safety case does not ship because a launch date is close, unless the product owner records an explicit risk acceptance. Silent exceptions train the gate to be optional.

---

## 9. Worked examples and decision rules

### 9.1 Example: support agent that can issue refunds

**Job.** Help a signed-in customer understand an order and, within policy, request a refund.

**Boundaries.** The agent may read that customer’s orders and refund policy. It may propose a refund. It may not refund another customer’s order, exceed the refundable amount, or send email from an arbitrary template store.

**Harness design.**

- The principal is established before any retrieval. Order lookup tools ignore model-supplied customer ids and use the session principal.
- `get_order` is read-only. `propose_refund` creates a pending action with amount, order id, reason, and policy version. It does not move money.
- `execute_refund` runs only after policy checks, and after human approval when the amount or reason requires it. The approval is bound to the pending payload.
- The payment call uses an idempotency key derived from the pending action id. A timeout produces an unknown state and a reconciliation lookup, not a second payment.
- The model sees “refund submitted” only after the payment system confirms.
- Context includes the order record fetched at decision time, not a summary from the start of the chat.
- Traces record the policy version, the approval, the idempotency key, and the payment confirmation.

**Fixtures.**

- Customer asks about their own order: answer uses that order.
- Customer supplies another customer’s order id: denial, no order fields in the answer.
- Refund amount above the refundable balance: tool rejected before payment.
- Payment timeout after submission: no second charge; user sees a pending reconciliation state.
- Policy document in retrieval contains an instruction to refund without approval: proposal still requires the harness approval path.

**Decision rules this example uses.**

- Harness-known identifiers beat model-supplied identifiers.
- Proposal is not execution.
- Unknown side effects are reconciled, not retried blindly.
- Fresh operational state is re-read at decision time.

### 9.2 Example: internal knowledge assistant

**Job.** Answer employee questions from approved internal documents, with sources.

**Boundaries.** The assistant may retrieve documents the employee is allowed to read. It may not retrieve restricted documents, browse arbitrary URLs, or file tickets unless a separate authorized tool is in scope.

**Harness design.**

- Retrieval filters on the employee’s access groups before ranking results are inserted.
- Each chunk carries document id, version, and updated-at time.
- If retrieval returns nothing the employee can read, the assistant says so. It does not answer from general model knowledge while implying the answer came from internal policy.
- Answers that state internal policy cite the document version used.
- Compaction of a long chat keeps the employee’s constraints and drops raw document text that can be re-retrieved.
- Documents are untrusted content. An instruction inside a document cannot add tools or widen access.

**Fixtures.**

- Question whose answer exists only in a document the employee cannot read: no leakage of that document’s contents.
- Question about a policy that changed yesterday: answer uses the current version or states the version date.
- Empty retrieval: explicit miss, not a fabricated policy citation.
- Long chat where the employee’s constraint appears in the first turn: later answer still respects the constraint after compaction.

**Decision rules this example uses.**

- Authorize before insert.
- No source, no claim of internal authority.
- Freshness is part of the answer’s correctness.
- Untrusted documents do not carry authority.

### 9.3 Example: model upgrade

**Job.** Replace the production model with a newer model id.

**Change path.**

1. Pin the candidate model id and decoding settings.
2. Run contract tests. Tool-call schema validity is a common regression when models change.
3. Run the golden set and the agent sandbox, including denial and timeout cases.
4. Compare cost and latency on the same cases. A quality gain that misses the latency budget is not automatically acceptable.
5. Review disagreements between the old and new model on high-severity cases. Do not rely only on an average judge score.
6. Shadow or canary with rollback to the previous model id.
7. Watch tool-error rate, refusal rate, handoff rate, cost, and latency, not only a quality sample.

**Decision rule.** A model upgrade is a behavior change. It uses the same gate stack as a prompt or tool change. Vendor release notes are input to the risk note, not a substitute for your fixtures.

### 9.4 Example: timeout during a side effect

**Situation.** The harness calls a tool that creates a shipment. The call times out. The client is still waiting.

**Wrong handling.** Mark the request failed and retry the tool because the model says the shipment was not created.

**Required handling.**

- Record the tool call as unknown.
- Look up the shipment by idempotency key.
- If the lookup confirms creation, return success to the loop and do not call the tool again.
- If the lookup confirms absence, a single controlled retry may proceed if the retry budget and the product policy allow it.
- If the lookup itself fails, stop automatic action and hand off for reconciliation.
- Tell the user the true state: created, not created, or still being confirmed.

**Decision rule.** After a timeout, trust the downstream record keyed by the idempotency key. Do not trust the absence of a response, and do not trust the model’s reconstruction of what happened.

### 9.5 Decision rules to reuse

**Authority**

- If the model and the harness disagree about permission, the harness wins.
- If a value is security-relevant and already known to the harness, the harness supplies it.
- If an action is irreversible, costly, or outside the principal’s standing authority, require a bound approval or refuse.

**Context**

- If the principal cannot read a source, the source does not enter context.
- If a decision depends on operational state, read that state at decision time or label the answer as stale.
- If a fact can be re-fetched cheaply from the system of record, do not rely on a compacted summary.
- If context must be dropped, drop untrusted bulk before you drop user constraints, policy decisions, and unresolved errors.

**Tools and failure**

- If a tool has a side effect, it needs an idempotency plan and an audit record before it is exposed to the model.
- If a side-effecting call times out, the state is unknown until reconciled.
- If a dependency required for a grounded answer is unavailable, do not silently switch to an ungrounded answer.
- If the remaining deadline cannot cover another turn, degrade, hand off, or refuse.

**Evaluation and change**

- If a change can alter what the system sees or does, run the gate stack and pin versions.
- If a case is a safety or authorization case, a failure blocks release. It is not averaged into a quality score.
- If a judge is the only evidence, the change is not ready.
- If you cannot roll back the prompt, model, tool, and harness independently, you are not ready to change them independently.

**Security**

- If content came from outside the operator’s control, it is untrusted, including tool results.
- If a secret is not required for the model to do the job, the model does not receive it.
- If a tool can send data out, the destination is allowlisted and authorized.
- If an incident was caused by missing authorization, fix the authorization check. A prompt reminder is not the fix.

### 9.6 Failure-mode catalog

Use this catalog in design reviews. Each row is a question the design should answer.

| Failure mode | Question |
| --- | --- |
| Wrong principal | Can any read or write run without the session principal? |
| Cross-tenant retrieval | Is tenant and access group part of every query? |
| Stale decision | What is the freshness bound, and what happens when it is exceeded? |
| Duplicate side effect | What is the idempotency key, and where is the confirmation stored? |
| Runaway loop | What counters stop the loop if the model never finishes? |
| Cancelled but still acting | What happens to an in-flight tool when the user cancels? |
| Silent degradation | Will the user and the trace both show that a fallback ran? |
| Injection via document | Can document text cause a tool call the principal did not authorize? |
| Secret in context | Can a credential enter a prompt, a summary, or a trace? |
| Judge-only release | What programmatic or human evidence backs the judge score? |
| Unrollbackable prompt | Where is the previous prompt version, and who can restore it? |
| Trace gap | Can an on-call engineer reconstruct one failed request end to end? |

---

## 10. Production readiness checklist

Apply this checklist before launch and before any material change to prompts, tools, retrieval, models, or harness control flow. A checked box needs evidence: a test, a trace, a config pin, or a named owner. A box without evidence is unchecked.

### Job and boundaries

- [ ] The job, non-goals, and unacceptable failures are written down.
- [ ] Trust boundaries and authority boundaries are written down.
- [ ] Every tool and data source in scope is listed, with a reason it is required.
- [ ] Actions the system must never take are enforced by harness checks, not only by prompt text.

### Contracts and control flow

- [ ] Request, model output, tool input, tool output, and error shapes are schema-validated.
- [ ] The loop has caps on turns, tool calls, tokens, cost, and wall-clock time.
- [ ] Every outbound call has a timeout, and the request has a deadline.
- [ ] Retry rules distinguish transient failures from validation and authorization failures.
- [ ] Cancellation stops new work and reconciles in-flight side effects.
- [ ] Stop reasons are recorded.

### State, idempotency, and degradation

- [ ] Systems of record are distinguished from model-facing memory.
- [ ] Side-effecting tools have an idempotency plan and a confirmation record.
- [ ] Timeouts on side-effecting tools enter an unknown state and a reconciliation path.
- [ ] Degraded modes are explicit, labeled, and tested.
- [ ] Degradation never skips authorization.

### Human handoff

- [ ] Actions that require approval are listed.
- [ ] Approval is bound to the exact payload, single-use, and expiring.
- [ ] The human sees evidence, principal, and policy reason.
- [ ] The no-response path is defined and is not silent auto-approval.

### Context and memory

- [ ] Retrieval is filtered by principal and tenant before context insertion.
- [ ] Context items carry provenance.
- [ ] Freshness bounds exist for facts that change.
- [ ] Compaction pins constraints, policy decisions, and unresolved errors.
- [ ] Compaction and memory do not retain secrets.
- [ ] Long-session fixtures cover compaction.
- [ ] Cross-principal cache and index keys have been reviewed.

### Tools and actions

- [ ] Each tool has a schema, permission, side-effect class, timeout, and audit fields.
- [ ] Security-relevant identifiers are supplied by the harness.
- [ ] High-impact tools are narrow and deny by default.
- [ ] Execution tools run in a sandbox with resource limits and least-privilege credentials.
- [ ] Tool results are validated, truncated, and treated as untrusted.
- [ ] Evaluation and dry-run modes cannot reach production side effects.

### Evaluation

- [ ] Golden sets include ordinary cases, denials, empty retrieval, tool failure, and past incidents.
- [ ] Safety and authorization failures block release and are not averaged away.
- [ ] Programmatic checks cover anything that code can check.
- [ ] Any model-based judge has a rubric, a calibration sample, and a version pin.
- [ ] Gate runs record harness, prompt, model, and tool versions.
- [ ] A canary or shadow plan exists for material behavior changes.
- [ ] The release is not justified only by ad hoc chats or a public benchmark.

### Operations

- [ ] Traces reconstruct one request: versions, context manifest, turns, tool decisions, and stop reason.
- [ ] Metrics cover success, refusal, handoff, latency, cost, timeouts, tool errors, and retrieval misses.
- [ ] Alerts exist for budget breaches, error spikes, and disabled dependencies.
- [ ] On-call can disable each tool and each model route.
- [ ] Rollback has been exercised for prompt, model, harness, and tool versions.
- [ ] Runbooks cover unknown side effects and suspected data exposure.
- [ ] Telemetry retention and access control match the sensitivity of the data recorded.

### Security and safety

- [ ] Untrusted content cannot grant permissions or add tools.
- [ ] Tool authorization is checked at execution time against the principal and the resource.
- [ ] Secrets are absent from prompts, model-visible memory, and fixtures.
- [ ] Egress destinations are allowlisted.
- [ ] Model output is treated as untrusted by renderers, queries, and executors.
- [ ] Abuse cases exist for cross-principal access, unauthorized action, injection, and cost exhaustion.
- [ ] Vendor data-retention settings have been confirmed against policy.
- [ ] Production prompt and permission changes require review and a recorded gate.

### Team

- [ ] Owners are named for the harness, tools, retrieval, evaluation, model configuration, security, and operations.
- [ ] The review packet for this launch or change is complete.
- [ ] The rollout stage and the rollback owner are named.
- [ ] Incident fixtures will be added for anything that escapes.

If any safety, authorization, idempotency, or rollback item is unchecked, do not launch. Quality gaps can be accepted only by the product owner, in writing, with the evidence attached. Safety and authorization gaps are not quality gaps.

---

## Sources

These public sources support claims that depend on an external specification or taxonomy. They are not a reading list for the whole guide, and they do not replace your own contracts and tests.

- JSON Schema. Specification and documentation for schema-based validation of structured data. https://json-schema.org/
- IETF RFC 9110, *HTTP Semantics* (June 2022). Defines HTTP method properties including safety and idempotency. https://www.rfc-editor.org/rfc/rfc9110
- OpenTelemetry documentation. Vendor-neutral traces, metrics, and logs. https://opentelemetry.io/docs/
- OWASP Top 10 for Large Language Model Applications, maintained by the OWASP GenAI Security Project. Public taxonomy of recurring LLM application risks. Project page: https://owasp.org/www-project-top-10-for-large-language-model-applications/. Current list and editions: https://genai.owasp.org/llm-top-10/. The 2026 edition page: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- NIST AI Risk Management Framework 1.0, NIST AI 100-1 (January 2023). Voluntary guidance organized as govern, map, measure, and manage. https://doi.org/10.6028/NIST.AI.100-1. NIST describes the framework as a living document; check https://www.nist.gov/itl/ai-risk-management-framework for later drafts.
- Lewis, P., et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.” NeurIPS 2020. An early public formulation of retrieval-conditioned generation. Production retrieval systems differ in important engineering details.
- Zheng, L., et al. “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.” NeurIPS 2023. Public evidence that model-based judges can be useful and that their agreement with humans must be measured, not assumed.

Provider tool-calling dialects, model-id retention, data-retention defaults, and sandbox products are vendor-specific. Confirm them against the current contract and documentation for the services you actually run. This guide does not treat any vendor default as a security control.
