# Installing these as individual Claude skills

Each `.zip` in this folder is one standalone skill — a single `SKILL.md` file at the archive root, with nothing else in it: no code, no scripts, no permissions, no network or file access. Each one is pure reasoning/writing guidance that Claude reads and follows when relevant; installing one carries no more risk than installing a text file.

To install one:
1. In Claude, go to **Plugins → Upload a plugin**.
2. Drop in one `.zip` (e.g. `venture-build.zip`).
3. It validates as a single skill (no plugin manifest needed) and installs.
4. Repeat for each skill you want — the uploader takes one file per upload, so there's no single-step "install all 25."

## The 25 skills, grouped as they are in the Framework Library

**Diagnose** — venture-build, org-issue-tree-gauntlet, mece-problem-structuring
**Level** — competency-band-model, altitude-lens, decision-authority-mode
**Argue** — language-system, dual-legibility-writing, mechanism-card, adversarial-design-critique
**Show** — radial-capability-map, radial-taxonomy-chart, zoomable-circle-pack, bound-centre-venn
**Deliver** — discovery-intake-protocol, m1-m7-milestone-harness, standard-unit-of-design-work, vendor-layer-influence-protocol, complete-answer-discipline, standing-communication-protocol
**Scaffold** — task-interstitial-diagnostic, adhd-safe-task-scaffolding, what-do-you-think-readiness-gate
**Core (cross-cutting, install alongside any of the above)** — evidence-tagging, provenance-discipline

If you'd rather install the whole set as one plugin instead of 25 separate uploads, that needs a `.claude-plugin/plugin.json` manifest wrapping all 25 — say the word and I'll build that version too.
