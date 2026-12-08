# ARCHITECTURE — Arena → Instrumentation → Post-Mortem

## Layer 1 — The Arena (controlled, reproducible competition)

**Reference implementation: Gladiator.** The open-source `runtimenoteslabs/gladiator` repo is the operational blueprint: **9 autonomous agents across two companies (Blitz and Craft)** compete on identical starter repositories to maximize GitHub stars, with the entire run completing in **~5–6 minutes at roughly $5–6 per competition**. The stack is minimal and reproducible:

- **Paperclip** (Node.js + PostgreSQL 16, port 3100) — organizational orchestration: agents are fungible workers with roles, models, and heartbeat intervals.
- **Hermes Agent** (Python CLI + Anthropic API) — each heartbeat spawns a `hermes chat` subprocess with tool access (terminal, filesystem, web) and persistent **MEMORY.md** that accumulates across heartbeats.
- **Dashboard** (FastAPI + SSE + vanilla JS, port 4000) — real-time visibility into task boards, code comparisons, Gantt charts, and audit trails.
- **Evidence DB** (SQLite WAL mode) — every agent action logged for post-hoc analysis.

**The critical design choice is strategy divergence, not just team divergence.** Blitz is growth-first; Craft is quality-first. This is not cosmetic — it forces the two companies down genuinely different organizational paths, making the comparison informative about **strategy–structure fit**, not just raw capability.

**Complementary arena: CEO Arena.** Gladiator is short-horizon (minutes); CEO Arena provides the long-horizon counterpart: **500 simulated days, 8 companies, matched-replacement evaluation**. Each focal agent is compared against a reference policy in the same company seat under the same economic seed, holding rival identities fixed while all agents adapt. This isolates **private gains from externalities**: an agent can look successful privately while degrading the total market.

**Build task:** adopt Gladiator as the short-cycle stress test (minutes, low cost, GitHub-star objective) and CEO Arena's matched-replacement protocol as the long-horizon validation (days, higher cost, market-return objective). Standardize both under a single **Arena Manifest**: identical starting state, divergent strategy definitions, per-agent roles, heartbeat/budget constraints, and the evaluation metric vector.

## Layer 2 — Organizational Instrumentation (what happens inside the black box)

A competition that only reports the winner is a game. A competition that exposes *how each organization actually operated* is a research instrument. Instrument both companies at three levels:

- **Level A — Task and role telemetry (Paperclip).** Every agent action is an Issue moving through checkout → work → mark done. A complete task-level trace: who picked up what, how long it took, what dependencies formed, where bottlenecks emerged. The heartbeat mechanism means agents run on configured intervals, not continuously — surfacing scheduling dynamics a continuous-run abstraction would hide.
- **Level B — Persistent organizational memory (Hermes).** MEMORY.md accumulates across heartbeats: an agent's decision from heartbeat 1 is available at heartbeat 5. In Gladiator's own run, a Craft engineer "retained architecture decisions from heartbeat 1 and continued building on them in heartbeat 5 without being told to." The organizational analogue of Persistent Social Memory (Project 6) — but internal to one competing firm, so you can **measure how memory persistence affects competitive outcomes**.
- **Level C — Failure-mode decomposition (ATLAS).** Three coupled failure modes a scoreboard cannot see:
  - **Role drift** — an agent performs a task outside its authority because it looks locally efficient: a locally useful shortcut that degrades organizational coherence.
  - **Task drift** — the organization's work diverges from the strategic mandate (the Board Mandate in ATLAS; the growth-vs-quality strategy in Gladiator).
  - **State staleness** — the Memory-Reader cannot update state, the Planner cannot surface final answers, the Executor cannot rewrite memory: each role constrained in a way that prevents the organization from adapting.

**Build task:** a three-tier trace schema — (1) Paperclip issue lifecycle, (2) Hermes heartbeat-level memory snapshots, (3) per-agent drift scores computed against the declared strategy mandate. The dashboard surfaces not just who is winning, but **which failure mode is accumulating in each company**.

## Layer 3 — Post-Mortem Engine (what competition reveals, what transfers)

Gladiator's most interesting design choice is **the merge**: after the competition, the two companies unite, skills transfer across teams, and Hermes learning is validated end-to-end. Competition becomes a **data-generation mechanism**, not a zero-sum game. The question is no longer "who won?" but "what did the loser learn that the winner did not — and does that knowledge transfer?"

Three components:

1. **Strategy–outcome attribution** — using CEO Arena matched-replacement, compare each company's outcome against a reference policy in the same seat, separating strategy effect from market noise. Most CEO Arena agents had negative mean returns, and private gains can accompany market losses — a scoreboard winner may be destroying value for everyone else.
2. **Failure-mode diagnosis** — for each company, rank the severity of role drift, task drift, and state staleness. A company that scores well but exhibits high role drift is **fragile**: it succeeded *despite* organizational incoherence, not because of it.
3. **Cross-company skill transfer audit** — Gladiator's merge proves Hermes learning is real: skills and memories transfer across teams. But not all skills *should* transfer. Distinguish **transferable competencies** (a debugging heuristic, a documentation pattern) from **strategy-specific artifacts** (a growth-hacking tactic that only works under Blitz's mandate). Transfer the former; quarantine the latter.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
