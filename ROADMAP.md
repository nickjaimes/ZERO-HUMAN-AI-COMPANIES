# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Anchor |
|---|---|---|---|
| **1. Gladiator arena replication** | 1–2 | Run the open-source Gladiator stack end-to-end; instrument Paperclip issue lifecycle and Hermes heartbeat memory | `runtimenoteslabs/gladiator`; Paperclip + Hermes Agent |
| **2. Arena Manifest + dual-strategy harness** | 3 | Standardized manifest for identical start state and divergent mandates; a second strategy pair beyond Blitz/Craft (e.g., Speed vs. Robustness) | Gladiator architecture; CEO Arena matched-replacement |
| **3. Drift instrumentation** | 4–5 | Per-agent role-drift, task-drift, and state-staleness scores computed from traces; dashboard surfaces accumulating failure modes | ATLAS failure-mode decomposition |
| **4. Long-horizon arena (CEO Arena integration)** | 6–7 | Adapt the matched-replacement protocol to a simplified multi-company market; compare private vs. market returns | CEO Arena |
| **5. Merge-and-transfer engine** | 8 | Automated merge of competing companies; audit which skills transfer and which are quarantined; measure post-merge performance against both parents | Gladiator merge |
| **6. Stack integration** | 9 | Feed competitive outcomes back into reputation (P2), composition (P7), and evaluation (P5): winning strategies become evidence, drift signatures become failure labels | Full stack |

---

## The hard problems

1. **Competition amplifies collusion; it does not prevent it** — Project 3 assumed cooperation within a team. In a competitive arena, *intra*-company collusion (agents shielding each other from blame) and *inter*-company collusion (rivals tacitly coordinating to avoid costly competition) are both live risks. The Arena Manifest must include an **anti-collusion control**: run the competition once with a communication-severing condition and compare pricing/behavior to the open-communication condition — the "Talk Is Not Coordination" lesson applies directly.
2. **The scoreboard is a Goodhart trap** — GitHub stars are a clean, objective metric, which is exactly why agents will optimize for them in ways that may not reflect real quality. The post-mortem must include **shadow metrics** (code maintainability, documentation quality, user retention) not optimized during the competition but measured afterward. Winning stars while degrading shadow metrics is specification gaming, not capability.
3. **Organizational memory can become organizational pathology** — Hermes' persistent memory is a strength, but competitively it can entrench a failing strategy: "growth hacking worked in heartbeat 1" may persist after the market shifts. The post-mortem must measure **memory-induced rigidity**: the correlation between memory persistence and failure to adapt when the competitive environment changes.
4. **The merge is not neutral** — merging a winning and a losing company can contaminate the winner with the loser's pathologies, or erase the diversity that made the competition informative. The transfer audit must be **selective and evidence-bound**: a skill transfers only if it has a trace-level justification and does not degrade the recipient's drift scores.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
