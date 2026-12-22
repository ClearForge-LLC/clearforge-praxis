# Research questions

How do we reliably transform human intent into verified outcomes using heterogeneous, imperfect, replaceable intelligence?

We use *intelligence systems engineering* as a working name for this question. It brings together systems engineering, agent and harness design, knowledge engineering, evaluation, operations research, human factors and distributed systems. The framework below is a proposal for testing our method. It makes no claims about achieved performance.

## Six layers to inspect

| Layer | Question a new team should be able to answer |
| --- | --- |
| Human intent and authority | Who sets the goal, approves consequential actions and can stop the work? |
| Knowledge and steering documents | Which decisions, constraints and reasons will survive a change of model? |
| Work orders and coordination | What is the deliverable, who owns it and what counts as done? |
| Intelligence selection | Which local or hosted model can meet the task’s criteria? |
| Execution environments | Where can the worker act, and what limits its access? |
| Verification and evidence | How can someone else check the result and find failures? |

A model swap can preserve the code and lose the reasons behind it. Try handing a replacement worker the same work order. If it cannot identify the approval boundary, investigate how the decision was recorded and delivered before blaming the model.

## Proposed sovereignty levels

These are ClearForge evaluation proposals, not an industry standard. Define essential operations and acceptable quality, time and cost before testing. Record evidence for each capability separately. An offline system can still be impossible to rebuild.

| Level | Capability | Test |
| --- | --- | --- |
| 0 | Dependent | Identify an essential operation that stops when a particular provider is unavailable. |
| 1 | Replaceable | Demonstrate another hosted provider taking over the work. |
| 2 | Hybrid | Show a local model meeting criteria for selected production tasks. |
| 3 | Independent | Sustain essential operations without any frontier provider. |
| 4 | Offline | Sustain them without an external network, using local resources. |
| 5 | Recoverable | Rebuild from independently controlled backups, software, models and documented configuration. |

## Five experiments others can repeat

Use authorized, isolated copies and known test data. Record inputs, versions, limits, expected outcomes and [evidence labels](principles-and-evidence.md). Keep failed trials.

1. **Model substitution.** Give several builders the same bounded work order. Compare correctness, interventions and failure patterns.
2. **Context efficiency.** Hold the task and model constant. Vary the work order, architecture notes and statement of purpose. Compare quality and context cost while keeping safety constraints fixed.
3. **Independent review.** Mix historical defects with clean controls. Collect findings before reviewers see one another’s answers. Count confirmed and unique findings, false positives, misses, time and cost.
4. **Local model readiness.** Let a local model attempt a task in parallel without acting on its output. Compare against the same acceptance tests and predefined promotion criteria.
5. **Provider loss.** Simulate losing a provider. Record blocked work, missing context, broken authorization and quality regressions.

## What to share

A handbook can teach responsibilities, context selection, work orders, authority, verification, local model integration and recovery. A modular reference implementation can show how dispatch, adapters and evaluation fit together. A reproducible evidence library can let others challenge the findings.

Start by looking for existing open-source work. Understand it, reproduce its behavior, measure it, document the adoption decision and contribute improvements upstream where useful. Publish only material cleared for sharing.

*Research outline by ChatGPT for ClearForge.*
