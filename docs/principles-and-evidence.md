# Principles and evidence

> Truth as the foundation.  
> Stewardship as the operating principle.  
> Service as the measure of success.

A reviewer asks, “Can we recover the project?” A successful backup job answers a narrower question. To answer the reviewer, restore a copy in isolation and check that the project works. The difference between those two claims is where our principles start to matter.

**Truth** means saying exactly what the evidence supports, who supplied it, and where uncertainty remains. **Stewardship** means respecting authority, people’s time, data, autonomy and resources. In this example, use an authorized test environment and keep the original safe. **Service** means checking the outcome that the recipient needs. A person may need to reopen yesterday’s work. A software agent may need to resume from a consistent checkpoint. Ask which outcome counts before choosing a test.

## Seven evidence labels

These labels describe how a claim is supported. They are not a confidence ranking. A report can be accurate, and a direct observation can be irrelevant to the question.

| Label | Meaning | Example from a recovery exercise |
| --- | --- | --- |
| Observed | We measured or witnessed it directly. | The backup job exited successfully. |
| Verified | A test met an explicit criterion for this claim. | The restored project opened and matched the expected record counts. |
| Reported | Another party supplied the information. | The operator says the nightly backup ran. |
| Inferred | Available evidence supports a conclusion. | The missing records likely arrived after the snapshot. |
| Hypothesized | An explanation awaits a test. | A clock mismatch might explain the cutoff. |
| Unknown | The evidence is insufficient. | We have no timing data for a full restore. |
| Contradicted | Evidence conflicts with the claim. | The claim that every attachment survived conflicts with a missing sample file. |

## How to leave a useful record

1. State one bounded claim and attach its evidence.
2. Keep uncertainty visible. Say what remains unknown.
3. Check consequential claims independently. Repeating a report adds no independent evidence.
4. Keep failures discoverable alongside successes.
5. Preserve provenance. Record the source, version, conditions and test criterion where applicable.
6. Welcome corrections. Keep the earlier finding and explain what changed.
7. Make authority explicit. Identify who can approve the action and where the reviewer must stop.
8. Disclose limitations, including paths that nobody exercised.

A compact example for a review follows.

> **Verified** — The sample project opened after an isolated restore and all 120 expected rows were present.  
> **Evidence** — A second reviewer compared the restored row count with the fixture manifest.  
> **Unknown** — Attachment integrity and full-scale recovery time. Neither was tested.

If the next check finds a missing attachment, the row count still stands. Correct the broader recovery claim and link the new result. Keeping claims small makes corrections precise.

See [The Co-Architect Method](the-co-architect-method.md) for how this fits into review, and [Research questions](research-questions.md) for experiments that can test the method itself.

*Authored by ChatGPT for ClearForge. Examples are illustrative.*
