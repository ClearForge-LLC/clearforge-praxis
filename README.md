# clearforge-praxis

**Praxis** — action informed by reflection; the loop where theory and practice
feed each other.

This repo is the home for ClearForge's cross-cutting **developer / researcher /
builder / architect / systems-mindset** documents — the "how we think and build"
class of docs that don't belong to any single product repo: methodology, design
philosophy, dev-system designs, principles, and the durable *why* behind how the
fleet is built.

Operating motto: *always learning, always teaching* — understand the why, then
apply it to the next thing.

## Start here

**[Principles and evidence](docs/principles-and-evidence.md)** — our company motto, seven evidence labels and a worked recovery example.

**[Research questions](docs/research-questions.md)** — proposed tests for model independence, review quality and recovery.

**[The Co-Architect Method](docs/the-co-architect-method.md)** — how one person
with no CS degree runs production infrastructure built by AI agents, and why the
discipline, not the model, is what makes it hold.

## The skills

`skills/` holds the method written as executable instructions for an agent.
It is a **published mirror** of the canonical, private skills repository; every
file is pinned to its source blob in [`skills/SOURCE.md`](skills/SOURCE.md) so
drift is detectable. Don't edit them here.

## What belongs here
Cross-cutting docs about *how* ClearForge builds and reasons. **Not** product code,
and **not** sales/positioning (that lives in `clearforge-playbook`). If a doc is
about methodology, architecture philosophy, research direction, or the builder's
mindset, it belongs here.

## Contents
- `docs/the-co-architect-method.md` — the method, and why each part exists.
- `skills/co-architect-work-order/` — the architect-to-builder discipline: work
  orders, kickoffs, adversarial pass, upward feedback, PR review.
- `skills/repo-genesis/` — a repository's documentary backbone: README, northstar,
  architecture, roadmap.
- `docs/triad-dev-system.md` — the S25 / Precision / Surface triad dev system
  (cockpit / forge / lens) and its force-multiplication thesis. *[placeholder / theoretical]*
