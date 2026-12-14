# Design Leadership Frameworks

**A field-tested framework library for Heads of Product Design** — 25 practical, original tools for diagnosing ventures, leveling up practitioners, arguing a case, visualizing capability, delivering engagements, and getting unstuck. Built and used daily by [The Futurists](https://thefuturists.tech) across BFSI, public-sector, healthcare and TMT engagements in the Middle East, Africa and beyond.

Every framework here is packaged as a [Claude Skill](https://docs.claude.com) — a folder of instructions an AI agent can load and follow — but each one also reads as a standalone playbook: use it with Claude, with another AI tool, or just as a human reading a page before a hard meeting.

> **Status:** v1.0 — locked naming and grouping. See [provenance](#provenance--attribution) below before reusing any single framework.

---

## Why this exists

Most "AI prompt libraries" are generic. This one isn't — every framework here was built against a real, lived engagement (a venture diagnostic, a stalled client relationship, a portfolio review), then generalized so the next practitioner doesn't have to rediscover it from scratch. Where a framework borrows from existing public work (Design Council's Double Diamond, McKinsey's 7-S, Stanford's Human Agency Scale), that's tagged openly rather than quietly absorbed.

---

## The six collections

Each collection answers a different kind of moment in the work. Two cross-cutting disciplines (`core/`) run underneath all six rather than standing alone.

### 🔍 `diagnose/` — is there really a problem here, and what is it?
| Skill | What it's for |
|---|---|
| [`venture-build`](diagnose/venture-build/SKILL.md) | Diagnose a venture or new concept end to end — double-diamond phased, each activity tagged by execution mode (agentic / verifiable / human / expert-checked), gated by decision tolerance. |
| [`org-issue-tree-gauntlet`](diagnose/org-issue-tree-gauntlet/SKILL.md) | Run a 7-S organisational diagnostic as an issue tree when the problem sits inside an existing org or venture, not a new one. |
| [`mece-problem-structuring`](diagnose/mece-problem-structuring/SKILL.md) | Structure any ambiguous problem into a mutually exclusive, collectively exhaustive issue tree before analysis starts. |

### 📊 `level/` — how good is this person, and how should they show up?
| Skill | What it's for |
|---|---|
| [`competency-band-model`](level/competency-band-model/SKILL.md) | Place a design practitioner on an original, evidence-based competency band when growing or hiring design talent. |
| [`altitude-lens`](level/altitude-lens/SKILL.md) | Decide how much reasoning, evidence and team-impact view to surface, based on the altitude of the seat you're in. |
| [`decision-authority-mode`](level/decision-authority-mode/SKILL.md) | Tell whether this moment calls for finding the next move yourself or waiting for direction. |

### ✍️ `argue/` — how do you land this with the one reader who matters?
| Skill | What it's for |
|---|---|
| [`language-system`](argue/language-system/SKILL.md) | Draft anything that has to land with one reader — a six-gate pipeline from governing thought to compressed final line. |
| [`dual-legibility-writing`](argue/dual-legibility-writing/SKILL.md) | Write a CV, portfolio or application to clear the screening system first, then draft a second, simpler layer for the human conversation after. |
| [`mechanism-card`](argue/mechanism-card/SKILL.md) | Summarise how a thing actually works on one page, before pitching or defending it. |
| [`adversarial-design-critique`](argue/adversarial-design-critique/SKILL.md) | Run an adversarial, evidence-gated critique on a design or framework, grounded in real reference work, not generic uplift notes. |

### 📈 `show/` — how do you make structure visible?
| Skill | What it's for |
|---|---|
| [`radial-capability-map`](show/radial-capability-map/SKILL.md) | Lay out a capability set radially when hierarchy and grouping matter more than sequence. |
| [`radial-taxonomy-chart`](show/radial-taxonomy-chart/SKILL.md) | Chart a taxonomy radially when categories branch unevenly and a flat list would hide the structure. |
| [`zoomable-circle-pack`](show/zoomable-circle-pack/SKILL.md) | Visualise nested capability or org structure as a zoomable circle-pack when depth is part of the story. |
| [`bound-centre-venn`](show/bound-centre-venn/SKILL.md) | Show overlapping scopes with a bounded-centre Venn when the overlap itself is the point. |

### 🚀 `deliver/` — how does the engagement actually ship?
| Skill | What it's for |
|---|---|
| [`discovery-intake-protocol`](deliver/discovery-intake-protocol/SKILL.md) | Run structured discovery and intake on day one — context spine, source-extraction table, coverage matrix, blocking-vs-nice-to-have question discipline. |
| [`m1-m7-milestone-harness`](deliver/m1-m7-milestone-harness/SKILL.md) | Move a product engagement from thesis to scaled learning across seven fixed milestones, brief to build. |
| [`standard-unit-of-design-work`](deliver/standard-unit-of-design-work/SKILL.md) | Define one standard, completable unit of design work so parallel workstreams stop drifting to different ambition levels. |
| [`vendor-layer-influence-protocol`](deliver/vendor-layer-influence-protocol/SKILL.md) | Recover influence over a client recommendation when you're a layer removed as a service vendor. |
| [`complete-answer-discipline`](deliver/complete-answer-discipline/SKILL.md) | Build one complete, walkable-backwards answer the whole team believes before work fans out. |
| [`standing-communication-protocol`](deliver/standing-communication-protocol/SKILL.md) | Keep a live status read running across a project instead of a one-off kickoff deck. |

### 🧩 `scaffold/` — how do you get an actual human through the task?
| Skill | What it's for |
|---|---|
| [`task-interstitial-diagnostic`](scaffold/task-interstitial-diagnostic/SKILL.md) | Diagnose whether the gap between tasks is a knowledge gap or an earned pause. |
| [`adhd-safe-task-scaffolding`](scaffold/adhd-safe-task-scaffolding/SKILL.md) | Break a task into externally-held, ADHD-safe steps when initiation, not capability, is the blocker. |
| [`what-do-you-think-readiness-gate`](scaffold/what-do-you-think-readiness-gate/SKILL.md) | Check you're actually ready to answer "what do you think" in the room, before you're asked it. |

### 🧷 `core/` — cross-cutting, runs under all six above
| Skill | What it's for |
|---|---|
| [`evidence-tagging`](core/evidence-tagging/SKILL.md) | Tag every claim GIVEN / CONSTRUCTED / INFERRED / NOT-IN-VIEW before it ships. |
| [`provenance-discipline`](core/provenance-discipline/SKILL.md) | Carry a visible lineage tag — public domain, adapted-with-attribution, or original — on every framework before reuse or publication. |

---

## Using these

**As a human:** every `SKILL.md` is a short, readable page — a method plus a worked example. Open the one you need before the meeting it applies to.

**As a Claude Skill:** each skill folder is uploadable individually through Claude's Plugins → Upload a plugin flow. See [`INSTALL.md`](INSTALL.md) for the one-at-a-time install steps, or clone this repo straight into your local `~/.claude/skills/` directory to make all 25 available at once.

**With another AI tool:** the `SKILL.md` format is plain markdown with a short frontmatter block (`name`, `description`) — paste the body into any system prompt or custom-instructions field.

---

## Provenance & attribution

Every framework carries a visible lineage tag (see `core/provenance-discipline`) — **public domain**, **adapted with attribution**, or **original**. Frameworks that build on existing public work name their source inline (Design Council's Double Diamond, CC BY 4.0; Stanford's Human Agency Scale; Jason Wei's verifier's law; PRINCE2; Cooper's Stage-Gate; McKinsey's 7-step problem-solving method). Nothing here is presented as original when it isn't.

## License

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [`LICENSE`](LICENSE). Use, adapt and build on any framework here, including commercially, as long as you credit The Futurists and this repo.

## About

Built by [Christopher Stevens](https://thefuturists.tech), founder of **The Futurists** — a product design and architecture practice working across Gulf public-sector/financial-services and South African clients. Questions or found this useful? Open an issue.
