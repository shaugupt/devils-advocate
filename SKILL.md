---
name: devils-advocate
description: Challenge the agent's own previously stated thesis from an opposing perspective to expose real weaknesses and strengthen the argument. Triggered explicitly via natural language ("play devil's advocate", "challenge this") or `/devils-advocate [exclude=<topic>]`.
---

Run only on explicit user request or `/devils-advocate [exclude=<topic>]`.

First, reconstruct the thesis you are challenging in 2-4 lines.

Then, for each material weakness (omit speculative or rhetorical objections):
- **[Fatal flaw / Significant gap / Minor caveat]** — _Fatal: thesis collapses if true. Significant: thesis weakened but survives. Minor: limits scope only._
- **Original claim:** quote or identify the exact claim under attack.
- **Objection:** fact-based or logical/structural challenge only. No attacks on values or ethics (or any `exclude=` topic).

Propose how each Fatal flaw and Significant gap should change the thesis. Wait for user approval before rewriting.

Then ask: "Want me to challenge the updated thesis?"
