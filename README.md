# HarenessEngineering

This repository is an end-to-end production harness engineering guide for AI engineers.

Read the full guide in [GUIDE.md](GUIDE.md).

## Table of contents

1. [What a harness is](GUIDE.md#1-what-a-harness-is)
- [End-to-end architecture](GUIDE.md#end-to-end-architecture)
2. [System design](GUIDE.md#2-system-design)
3. [Context and memory engineering](GUIDE.md#3-context-and-memory-engineering)
4. [Tool and action design](GUIDE.md#4-tool-and-action-design)
5. [Evaluation](GUIDE.md#5-evaluation)
6. [Reliability and operations](GUIDE.md#6-reliability-and-operations)
7. [Security and safety](GUIDE.md#7-security-and-safety)
8. [Team practice](GUIDE.md#8-team-practice)
9. [Worked examples and decision rules](GUIDE.md#9-worked-examples-and-decision-rules)
10. [Production readiness checklist](GUIDE.md#10-production-readiness-checklist)
11. [Sources](GUIDE.md#sources)

## Architecture diagrams

The diagrams below show the production harness. The same figures, with the surrounding explanation, are in [End-to-end architecture](GUIDE.md#end-to-end-architecture).

![End-to-end architecture](diagrams/end-to-end-architecture.svg)

The full production harness, from caller through the control loop to models, tools, memory, policy, evaluation, and operations.

![Request lifecycle](diagrams/request-lifecycle.svg)

One request end to end, including retries, timeouts, approval, cancellation, and safe degradation.

![Control and data flow](diagrams/control-and-data-flow.svg)

What control, data, audit, and telemetry move between harness components.
