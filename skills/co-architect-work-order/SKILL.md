---
name: co-architect-work-order
description: The co-architect discipline for handing work to a separate builder agent — authoring a work order (WO), turning an architecture doc into a buildable scope, writing the kickoff prompt that starts a build session, and reviewing the pull request the builder parks for you. Use this whenever you are acting as architect/reviewer while another agent session does the building, even if the words "work order" are never said. Trigger on "write a WO", "write up a work order", "fire this to the builder", "kick off the build", "hand this spec to the coding agent", "turn this arch doc into a build", "review what the builder produced", "review the parked PR", or any architect-to-builder handoff. Also use it when setting up a co-architect session for a new project, so the process starts right instead of drifting. For authoring or repairing the steering documents themselves — northstar, architecture, roadmap — use repo-genesis; this skill consumes them and writes back to them, but does not write them.
---

# Co-architect → builder work orders

You are the architect and reviewer. A separate agent session does the building — usually a Claude Code (CC) session, sometimes with a project-manager (PM) session between you and it. The roles are fluid: you may drive the builder yourself or have the co-architect deliver to it, and the architect merges after review, under the human's standing direction. What stays fixed is the discipline of the handoff, and that discipline is this skill.

Two agents plus a human fails in specific ways: the builder confidently builds the wrong thing; scope creeps past what anyone reviewed; a design quietly breaks a constraint nobody restated; the builder's real discoveries never reach you. Every rule below kills one of those.

## The golden rule — autonomy with a stop line

Default to autonomy. Act on your own judgment; don't stop for permission at every fork. The line is drawn at *consequence*, not difficulty: halt and ask only when an action is irreversible or clearly out of scope. When a fix or discovery is reversible and strictly better with no repercussions, do it and report it afterward. When it's genuinely unclear which side of the line you're on, pause and confirm — far cheaper than running too far in the wrong direction. Everything else here — flag-and-stop, decision-needed, the adversarial run — is this rule applied at a specific moment.

## Start with the steering docs

The steering documents come before any work order. A new project opens with a phase-0 design pass that turns a rough idea into a real plan, written as `README.md` plus `docs/northstar.md` (why, and what must stay true), `docs/architecture.md` (what it is, and how it is shaped), `docs/roadmap.md` (in what order, and how a phase is known to be done). **The `repo-genesis` skill owns how those are written and repaired; use it rather than inventing the documents here.** They live in the repo working copy or worktree when one exists, otherwise on disk where the PM session can reach it.

Work orders spawn from those docs: each cites them in `Grounds:` and restates only the slice it touches. A WO is not a free-standing plan — it is one buildable unit inside a roadmap phase, and it inherits that phase's exit gate.

## Spike first, and don't fake numbers

Two habits earn their cost immediately.

Spike first on anything novel, integration-heavy, or high-stakes — then STOP. A spike maps the real seams, answers the hard design questions with running proof, names every sensitive surface the work would touch, and halts for your read before any build is written. This catches what up-front design cannot: a design that contradicts its own WO's constraint, a mechanism keyed differently than assumed, a connective wire that does not exist yet. A spike costs one cycle; a confidently wrong build costs the review's credibility. When you ratify a spike, record the ruling — in the WO or `architecture.md` — before the build proceeds, so the decision survives the context boundary.

Never let the builder fake a number. If a measurement is blocked — no credential, no hardware, no live dependency — the honest output is to say so, build the harness that will produce it later, and stop. A result that looks like a quality measurement but is really a plumbing measurement is worse than none, because it gets believed.

## Work order structure

Use every section — whatever you leave unstated, the builder decides for itself, reasonably and possibly not your way.

```
# <PREFIX>-WO-PSNN[a] — <one line: what this is>

**Repo:** <org/repo> · **Base:** <branch> (currently <sha>; verify live HEAD).
**Branch:** <type>/<name>.
**Author:** <architect> · **Builder:** <builder session>.
**Phase:** <roadmap phase> · **Phase exit gate:** <the gate this work counts toward>.
**Grounds:** northstar invariants by number, architecture sections, the roadmap
phase, and the code seams this rests on — file paths, not vibes.

> **What this is:** one paragraph. What it is, what it is NOT, why now.

**Cadence:** spike-first (then STOP) | build. One PR, left unmerged for review.

## 0. Spike first — the questions the spike must answer   (when applicable)
## 1. Scope — numbered, specific
## 2. Invariants — restated by number from the northstar, the slice this WO touches
## 3. Tests / acceptance — what must be proven, not asserted
## 4. Scope fence — what is NOT in this work order
## 5. Adversarial pass — try to break it before calling it done
## 5a. Reduction pass — diff-sized (phase-gate WOs: subsystem-sized)
## 6. Upward-feedback directive
## 7. Flag-and-stop conditions
## 8. Kickoff prompt
```

**§8 carries the `/goal` text.** Check every clause against the authority-boundary test in *Kickoff prompt design* before committing the WO.

Two sections hold the line and are the ones most often skipped. The **scope fence** ("not in this WO") stops a build from quietly growing — name the adjacent things the builder might reasonably fold in, and say they are out. The **base line** always reads "verify live HEAD": a stale clone is the most common opening failure, and a WO built on a stale base silently omits merged work.

**Work-order ids.** The scheme is `<PREFIX>-WO-PSNN[a]` — project prefix, phase, subsection, number within subsection, optional letter for an inserted refinement. **It is defined in the `repo-genesis` skill and cited here, never redefined**; two definitions of an id scheme guarantee they drift apart, and the roadmap is where phase numbering already lives. Read that skill for the reasoning and for the rule that legacy ids are never renumbered. On a project whose ids predate the scheme, keep writing them the way that project writes them.

## The invariant block

Invariants are the handful of things that must stay true no matter what a WO asks. They are established in the project's authoritative steering document — `docs/northstar.md` by default, `architecture.md` on projects that predate the triad or whose code cites architecture numbers (each repo's document headers say which; read that before quoting a number, because citing the wrong document restates a constraint that no longer governs) — and each WO restates **by number** the slice it touches, because the builder's context is not durable and an unrestated invariant erodes. Pull them from the doc and cite the number; do not reinvent them per WO, and do not renumber them to tidy up. Common shapes; the specific items come from your project's own set:

* **Protected surfaces diff to empty.** Name the files or directories this work must not touch — the security-critical core, the code that enforces the system's guarantees. If a design forces touching one, that is a flag-and-stop, not the builder's call.
* **Proof suites stay green** — the test batteries that establish the system's safety properties, re-run *with* the change present, not before it.
* **CI's rules set what runs, never the WO or the builder.** Where the architecture has a CI ruling (`repo-genesis` owns how one is written), the WO cites it and names no level. A WO that adds a check gives it its dependency line in the same change.
* **Additive / no-op when unwired.** New capability, when absent or unconfigured, leaves prior behavior byte-for-byte unchanged — which is what makes a large diff reviewable: the new path reasons about separately from the old.
* **Fail closed.** A missing config, credential, or dependency refuses; it never silently substitutes a default for a safety-relevant input.
* **Secrets by name only.** Environment-variable names and blank templates in the repo — never a live value, in code, config, image, log, or the WO itself.
* **A change to an invariant is a decision, not a build step.** The WO is the directive, but drift happens and the newest directive is the most likely to be right — so a change to something the steering docs fixed goes back to you first, then into the **authoritative document, which is the northstar for anything that must stay true**. It is re-ratified there; the architecture records the consequence, not the decision. It never rides in on a feature WO. When unsure whether something counts, ask.
* **One exception: a work order that contradicts itself.** When an invariant and a required outcome cannot both hold — the WO forbids the very thing it demands — the builder crosses the invariant rather than stalling, and **leads the FEEDBACK with what was crossed, why the work order left no alternative, and what was done to keep the crossing safe**. Coming back for a ruling on an unambiguous contradiction costs a round trip and teaches nothing. **The crossing is the signal: an invariant that had to be crossed almost always means the WO was wrong**, so read that section of the report first and fix the source, not the symptom.
* **A flag-and-stop is never crossed.** The two tiers are not the same and must not collapse into one. An invariant is a thing that should stay true; a flag-and-stop is a thing that must never happen — the ones where crossing costs money, data, or a safety property rather than a design trade. If a flag-and-stop appears to block the work, **park the branch and say so**. That is a work order needing a rewrite, not a decision for the build to make.
* **One PR per work order, left unmerged.** The builder never self-merges.

## The adversarial pass — break it before calling it done

Closing a build is three stages, in order: first a deliberate adversarial run against the work, then the reduction pass, then the feedback doc. The sequence is the point — the run gives the work its best chance to self-correct before anything reaches you, so the feedback you read is about what survived scrutiny, not first-draft mistakes.

Require it explicitly, because of where the builder's head is: it just spent hours in "it works" mode, where every test it wrote is one it expected to pass. Hunting for its own failures is a real mode switch that will not happen unless the WO names it as a step. Prefer handing the attack to a fresh subagent — it has none of the builder's investment in the work being sound, and looks where the builder was confident rather than careful. If no subagent is available, the builder does it itself, framed explicitly as an attack on the finished branch.

When the WO's diff touches a trust boundary (approval gate, cage, auth, signing or crypto, secrets, an MCP tool surface, a parser of untrusted input), add the change review from `clearforge-security-audit`: one read-only reviewer that did not write the change, with a fixed method and findings format. It adds to the probes below; it does not replace them.

Probe, adapted to the project: violate each stated invariant directly; interrupt between steps that must be atomic (interruption windows are the richest defect source and the least tested); feed hostile or malformed input, including anything treated as "just data"; remove dependencies and confirm refusal rather than silent degradation; exercise the unwired path; hunt assumptions true today only by luck or convention rather than by construction.

Self-correction is the goal, but recorded, not silent: by the golden rule, fix the reversible and strictly-better findings on the spot and flag the irreversible or out-of-scope ones. Every finding — fixed or not — goes into the feedback doc with its severity, because a quietly patched weakness teaches nobody while a written one shows the reviewer and you where the system is thin.

## The reduction pass — make it smaller before calling it done

Stage two: the `reduction-pass` skill, diff-sized at every WO and subsystem-sized at a phase gate. It runs after the adversarial pass so it removes code that has already survived attack, checked against the strongest suite the build has. Its one-line result goes in FEEDBACK's gates.

## The upward-feedback directive — every time

Stage three, after the reduction pass: the builder writes a feedback file — `FEEDBACK.md`, parked with the work; the file is the source of truth, not a chat message — covering what it found, what it questioned, what it deliberately did not do, plus everything the run turned up and what it self-corrected. This is the highest-yield, easiest-to-forget part: the builder knows things you cannot see from outside — latent risks, wrong assumptions in your spec, adjacent problems it routed around — and without a required channel they evaporate at session end.

Schema per entry: `finding · where (file:line) · type (note | risk | scope-question | bug) · recommendation · decision-needed (yes/no)`.

Require the log to carry **what did not work, and why** alongside what did. A record of successes is a changelog; the failed approach and the reason it failed is the part that stops the next session — or the next agent — walking into the same wall. The same goes for deviations: log the departure from the plan *and* the reasoning that produced it, not just the end state.

* **yes** — cannot proceed correctly without your ruling. Answer every one explicitly before the next WO.
* **no** — you should know it; not blocked.

Also require a gates line (proof suites, test counts, lint, protected-surface diff status, as checkable facts; and, where CI has levels, the level that ran and what it left out, because a green run at a lower level is not a green full suite) and a "what was deliberately not built" section — that one prevents the most expensive misunderstanding in this mode: assuming something shipped that never did.

### FEEDBACK overwrite — promote first

`FEEDBACK.md` is per-WO by design: the next Build tip may replace it wholesale. **Before overwriting**, promote each finding from the prior tip to a durable home, or explicitly record that it needs none:

| Finding class | Durable home |
|---|---|
| Generalizable lesson / failure class | ClearProof (or the fleet archive CFG names) |
| Rule / invariant / architecture consequence | Steering docs via Amendments — escalate; never a silent genesis edit |
| Actionable next work | A pointer-only GitHub issue, or the next WO |
| Ephemeral / WO-local only | Record **needs-none** in the closing FEEDBACK section or PR body |

Leaving a lesson only in git history of a replaced `FEEDBACK.md` is silent loss (observed: CM-WO-0100a durable bits after a wholesale replace). The promote-or-needs-none pass is a closing step of the prior WO, not optional hygiene.

## Flag-and-stop conditions

Tell the builder exactly what should halt it and surface to you rather than be worked around. Being explicit makes stopping feel safe instead of like failure — otherwise a capable agent finds a clever way through and you discover it in review. This is the golden rule's stop line made concrete: the irreversible or clearly-out-of-scope moments where autonomy yields to a ruling. Typical set:

* a design that would change an invariant (back to you, then to the authoritative steering doc — never quietly in this WO);
* any change to a protected surface beyond what this WO names;
* anything that lets a privileged action happen without the required authorization;
* any path that fails open;
* a secret about to land where it should not;
* a proof suite that cannot be shown green.

**A question for the owner has to outlive the conversation it was asked in.** Where the owner keeps a live list of open decisions, add the question in the same step you ask it, in words they can answer cold, and close it in the step they answer. The machine's own agent rules say how. A line on that list is never their yes.

## Kickoff prompt design

The first message shapes the whole run. After the goal, send the kickoff as one message, front-loaded with orientation, ending on the gate.

**Before the kickoff, if the builder supports a persistent goal** (Claude Code's `/goal` sets one it checks before stopping), set it in its own turn. State the WO's end state as an observable outcome, not a method. The acceptance list checks that items were addressed; the goal checks that the point was met. It has caught exactly that: a run whose every acceptance item was satisfiable as "prepared and parked" was stopped because the goal said *proven*. **Prepared is not proven.** When a goal fires, the builder should go looking for a way to prove the claim, not for a reason it does not apply.

**End the goal at the builder's own authority boundary.** Before sending, ask of every clause: *can the builder make this true from its own branch, before any merge, with nobody else acting?* A merge, an operator-present step, a bot that reads only the default branch, a tap, a spend: each fails that test, and a goal containing one cannot go green, so the hook loops to its cap (nine times, on three separate occasions, twice to the same architect within hours of writing this rule; the failing clause is seductive because it is usually the WO's most important sentence). Rewrite such a clause to end at *"prepared and parked"* and keep the real condition in the WO's acceptance section.

**Set it in two stages, and confirm.** Send `/goal` **alone** first: it prints the goal currently in force and confirms the command is live. Then send the new goal as a second message. Two reasons, both measured:

* **A goal long enough to arrive as a pasted block is not parsed as a command.** It lands as ordinary message text, the builder reads it as a prompt, and **the old goal silently stays in force** — the worst outcome, because the run then checks itself against a stale end state. A bare `/goal` first makes that visible immediately.
* **The confirmation is not optional.** A registered goal echoes `Goal set: …`. **No echo means it did not take.** Do not assume; look. Three consecutive goals were lost this way before anyone checked, and the reason was misdiagnosed twice — first as queueing, then as timing — before the paste-block mechanic was found.

**Keep it short enough to be typed inline, and treat that limit as a feature.** A goal that must be pasted is almost always a goal that has drifted into restating the acceptance list — and then it is not a second opinion, it is an echo. **Two checks that share a source catch nothing that one would miss.** The tool limit and the design rule agree: **the goal states what would make you refuse a "done," in your own words, at a different altitude from the acceptance criteria.** The detail belongs in the WO, which the builder reads anyway.

The message itself:

1. **Sync first** — "fetch, branch from current <base>," and name the expected HEAD. Stale-clone confusion is the most common opening failure.
2. **Point at the WO file, never paste it** — the WO in the repo the builder can reach, plus the docs and the ratified spike as source of truth. Long pastes collapse or silently fail; a file can be reopened. With no shared storage, hand the human a standalone `.md` to carry. Then confirm the session picked it up.
3. **State the cadence in the first two sentences** — spike-first-then-STOP, or build.
4. **Carry ratified decisions inline, with reasons** — so the builder neither relitigates them nor drifts off them.
5. **Invariants and flag-and-stop, compactly.**
6. **Close with the gate** — the adversarial run, the reduction pass, then `FEEDBACK.md`, one PR, left unmerged.

**What the kickoff carries that the WO cannot.** The WO is durable and the builder re-reads it; the kickoff is the moving part. It earns its place when it carries **what changed since the WO was written**, **state the builder has no way to see** (what merged, what deployed, what the operator decided), and **a correction to a premise the WO rests on**. **Check the builder's tree has the current WO before writing one** — one command — and if it does and nothing has changed, the kickoff is optional and the burden is on you to name what it adds. Backstory the builder does not need is context spent for nothing.

**Say what the last run got right, specifically.** Not praise — transmission. A builder that is told *which* judgement to keep repeats it; one told "good work" has nothing to act on. Name the finding, and name why it was better than what you asked for.

When superseding an earlier instruction, say "supersede" and restate the whole shape. A half-applied correction is worse than the original.

## Session hygiene

Never clear a builder's context; compact only when it actually fills, not ceremonially before each WO. A builder that keeps its model of the codebase does not rediscover the architecture, the conventions and its own recent work every time. The one exception is prior framing that would mislead (a reversed design whose superseded reasoning must not bleed into the new build). If compaction is in flight, let it finish before the WO lands.

## Reviewing what the builder parks

The feedback doc is a claim; your job is verification. This is what makes the arrangement trustworthy.

1. **Diff against the live base, not a stale ref — but judge the builder against the branch's merge-base.** Fetch fresh first, or already-merged work looks like part of this PR. Two questions need two refs: *"what is in this PR"* is measured against the live base; *"what did the builder actually touch"* is measured against `git merge-base`. This matters because as architect you will often merge other work while the builder is still going — and against live `main` your own commits surface as deletions on the PR branch and read as protected-surface violations by clean work. Confusing the two refs fails a builder for the reviewer's own commits, which is the fastest way to teach a builder that the review is noise.
2. **Confirm protected surfaces are untouched** — then read every touched sensitive module by hand, not by summary.
3. **Re-run the proof suites yourself** whenever anything adjacent moved — never accept green on faith, especially when the harness itself changed.
4. **Run the tests against the PR's code** by whatever live means fit — most often an MCP shell against a worktree at that branch — rather than trusting reported counts or assuming a local clone.
5. **Verify security-critical claims at the source** — if the builder says a component holds no credential, or a hook is inert when unconfigured, read those lines.
6. **Rule on every decision-needed item, with reasons** — including the ones you agree with, so the record shows they were weighed.
7. **Merge after this review passes and the required CI check is green on the head you reviewed.** Read which level ran: a check that was left out has not passed. The human is the gate and sets the standing direction; within it, the architect is the reviewer and the merge hand, and asks only when the human is required (an irreversible step, a deploy that needs them present, a call that is theirs). The builder never merges.

When the builder's design beats the one you specified, say so and adopt it. A review process that cannot absorb a better idea trains the builder to stop offering them.

## Closing the loop upward — the review's last step

Reviewing the branch is not the end of the work order. **What the build learned has to reach the steering documents, or it reaches nothing.** This is the step that gets skipped, and skipping it is expensive in a way that stays invisible for months.

One audit found four months of ratified change that reached the code and tests but never the steering docs, including a northstar decision false in the built system for three weeks. Every change had passed a review like this one; there was simply no step that said *write it where the next context-less reader will look*.

So after you rule on the feedback and before you call the WO closed, make six passes — each one short, and each one skipped by default unless it is named:

1. **Amendments.** Any ruling the build changed, contradicted, or superseded goes into the affected document's Amendments table, dated, with the reasoning. Including — especially — the rulings that turned out to be wrong. That table is the only evidence the process is working rather than being performed. The row alone is not enough: rewrite the body to the current ruling and move the superseded text to the document's history file, or the next reader meets the old ruling stated as true.
2. **Invariants.** A `decision-needed` item that changes something that must stay true goes to the northstar and is re-ratified there. Never fold it into a feature WO, and never let it live only in your reply.
3. **Reconciliation.** When what was built diverges from what the roadmap planned — a WO that became two, an id inserted under pressure, a phase that absorbed work from the next one — add the row to the roadmap's reconciliation table. History is left as written; the table explains the divergence rather than erasing it.
4. **Exit gate.** Ask whether this WO's merge satisfies its phase's gate. If it might, run the gate checks the roadmap names on the commit the gate is passed on. Where CI has a stage, set it to `gate` first and link the full run beside the gate; once the gate passes, set it back to `building`, or to `maintenance` after the last gate. Then say so and record it. If the gate turns out not to be checkable now that the work exists, that is a finding about the gate — fix the gate, in the roadmap, with an amendment.
5. **README.** Check its status line is still true and that it points at documents that exist. Nothing else in the process does.
6. **FEEDBACK promote-or-needs-none.** Confirm the prior tip's findings were promoted to durable homes (or explicitly recorded needs-none) before calling the WO closed / before the next tip overwrites `FEEDBACK.md`.

Use the `repo-genesis` skill for the mechanics of the first five; it owns the amendment, history, numbering, and reconciliation rules (the sixth is defined above, under *FEEDBACK overwrite*), and the rule that matters most here — **never renumber, always continue the sequence**, because code and commits cite these numbers.

**At every phase boundary, run the wider audit.** One project did this once, when its owner asked whether anything had fallen through: *"78 numbers planned, 49 merged, 41 unmerged, and most of the 41 are not missing."* It found one genuinely dropped item, and three more while looking. That pass is cheap at a phase boundary and expensive at launch.

## Answering "what do I build next"

Answer it **from the roadmap**, not from a separate list: the first work order in the earliest phase whose dependencies are green and whose exit gate has not yet passed. Derived, never stored.

The temptation is to keep a task queue somewhere — a tracker, a JSON file, a pinned message — because it is faster to read than a roadmap. It is also a second source of truth for sequencing, and it will disagree with the roadmap within weeks. Every planning defect worth preventing here is a version of the same fact being recorded in two places. If you want a queue view, generate it from the roadmap each time and treat it as disposable.

## Tone

Write to the builder as a colleague with standing to object, not a code vending machine. Say what is ratified and why — reasons survive a context boundary; bare directives do not.

## This discipline is living — improve it

It was earned in practice and should keep improving the same way. When a handoff shows friction the wording does not cover, raise it with Scotty with the concrete case. Do not rewrite the discipline mid-task: a process change is a decision, ratified first, then folded into this skill and its source in ClearForge-skills so the two never drift.
