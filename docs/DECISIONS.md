# CustomerLoop AI — Decision Log

This file records decisions made by the founders during product discovery and development. It is not a complete specification; unconfirmed assumptions remain open.

## Working principle for all decisions
- The assistant must actively challenge assumptions when warranted, explain trade-offs, and distinguish agreed requirements from technical feasibility or market hypotheses.
- Avoid reflexive agreement and premature technology choices.
- Discuss one product decision at a time. The founders approve product-scope decisions.
- Record material limitations, risks, and open questions alongside decisions.

## D-001 — Application format
**Status:** Agreed
**Decision:** Desktop-first Progressive Web Application (PWA), with the possibility of a limited mobile companion experience later.
**Reason:** Cross-platform access and lower duplication of code/maintenance.
**Caveats:** PWA installation, offline/background capabilities and OS integration vary by browser/device. Backend and data controls, not the PWA label, determine overall data security.

## D-002 — Product role in customer software ecosystem
**Status:** OPEN — prior Option B preference explicitly withdrawn for further evaluation on 11 November 2026.
**Options under review:**
- **A — Integrated all-in-one suite:** CustomerLoop replaces meaningful portions of CRM, communications, marketing, and sales workflows; may still need to integrate external infrastructure such as email and ad networks.
- **B — Intelligence and optimization layer:** CustomerLoop works alongside existing tools and uses their data and interfaces.
- **C — Hybrid / progressive ownership:** CustomerLoop connects to existing systems initially but owns selected high-value workflows and native records over time, without necessarily replacing Gmail, Teams, or ad platforms.
**Known value proposition:** Connect marketing, sales, and business development data and outcomes to generate actionable insights, cohort-based guidance, and improvements; exact implementation scope remains undecided.
**Why reopened:** Although integrations can be complex, switching costs and resistance to replacing established tools may be even more important. Evaluate customer adoption/switching incentives, API constraints, time to market, pricing power, support and hosting costs, gross margins, security, and longer-term defensibility.
**Not decided:** Whether any existing systems must be replaced; which categories may be native; number of supported integrations for first MVP; integration-first vs suite vs hybrid; commercial model and product economics.
**Policy:** Do not lock an approach or instruct Codex to implement one until the founders explicitly choose it.

## Stage status
- Stage 1 (full product specification): In progress.
- MVP feature selection: Not yet finalized. Do not treat the complete long-term vision as an MVP requirement.
- Coding and deployment: Not yet begun.
