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
**Status:** Agreed (full-product direction, 11 November 2026)
**Decision:** CustomerLoop is an AI intelligence and optimization layer connecting existing marketing, CRM, communication, and sales/business-development tools rather than replacing them with an all-in-one CRM or ad platform.
**In scope conceptually:** Bring together customer interactions, acquisition context and outcomes; analyze patterns and comparable cohorts; recommend improvements to marketing and sales work; track results; where appropriate, support actions via connected tools.
**Not in scope as core product strategy:** Rebuilding a comprehensive CRM, email client, or advertising platform.
**Critical challenge:** Third-party integrations are not automatically easier or cheaper than in-app features. APIs, permissions, platform limitations, data linkage, syncing, rate limits, privacy and changing third-party requirements can dominate MVP complexity.
**Open decision:** Which *specific* integrations, if any, must be live in the first MVP; whether approved CSV/CRM exports are acceptable for the initial working pilot. No commitment to integrate every platform at launch.

## Stage status
- Stage 1 (full product specification): In progress.
- MVP feature selection: Not yet finalized. Do not treat the complete long-term vision as an MVP requirement.
- Coding and deployment: Not yet begun.
