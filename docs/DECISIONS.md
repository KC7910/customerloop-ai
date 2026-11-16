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
**Status:** Broad principle agreed; precise feature boundaries and integrations remain open (11 November 2026).
**Agreed direction:** CustomerLoop is an integration-friendly AI intelligence and optimization application for marketing, sales and business development. Prefer connecting to established tools that customers already rely on (e.g., email, meetings, CRM, advertising platforms) rather than asking customers to abandon those tools. Where CustomerLoop can create unique value, consider building native workflows inside the application, potentially replacing certain specialized tools.
**Important refinement:** The decision to integrate versus build must be made *per capability*, not simply by whether an existing vendor is large or small. Niche tools may have deep expertise, customer loyalty, or costly-to-reproduce functions. Conversely, building native functionality can be warranted even where established vendors offer overlapping features if CustomerLoop's distinctive workflow requires it.
**Evaluation criteria for each capability:** customer value/differentiation; switching friction; API/data rights and limitations; development and ongoing maintenance cost; security/privacy implications; reliability; unit economics; MVP feasibility.
**Not decided:** Specific vendors or APIs; which specialized tools to replace; what functionality CustomerLoop must own; first-MVP integration count; exact commercial model or pricing.
**Policy:** Do not begin building connectors or replacing tools without an explicit later scope decision. No assumption that integration is automatically easy or that native development improves margins.

## D-003 — Role-oriented application experience
**Status:** Broad principle agreed; roles, visibility, privileges and content of each interface remain open.
**Decision:** CustomerLoop will be one application with distinct, role-oriented experiences rather than a single identical screen for all users. This should preserve shared cross-functional intelligence.
**Not decided:** Exact roles, what each role can see, individual permissions, feature ownership, dashboard content, and ability to customize views. Previous example table was illustrative and is not a locked requirement.
**Work sequencing:** Define roles, core responsibilities and visibility/permission needs at product-specification level in Stage 1. Define security enforcement during the security architecture stage and detailed screens/navigation in UX design. Do not conflate screen visibility with authorization: sensitive data must be protected by backend permissions.

## D-004 — Whole-customer-lifecycle intelligence
**Status:** Agreed principle (11 November 2026); specific features and permissions to be scoped later.
**Decision:** CustomerLoop's full product vision spans prospect discovery, lead generation, active sales/BD, existing-customer success and retention, renewals, expansion/upsell/cross-sell, lost opportunities, churn and potential re-engagement.
**Core concept:** Signals from any customer-lifecycle stage may inform insights and recommendations in other functions, including sales, retention, marketing, and broader business/competitive intelligence. Retention and renewal conversations are explicitly included as potential inputs to churn-risk analysis and marketing campaign/positioning recommendations.
**Important safeguards:** Differentiate anecdotal/emerging signals from robust trends or validated predictions. Churn prediction requires timestamped inputs and observed historical outcomes, with no future-data leakage. Respect consent, contractual restrictions, purpose limitation, and role-specific information access. Assess selection bias/representativeness before generalizing retention observations to the wider market.
**Not decided:** Data sources, specific AI models, churn scoring design, automation level, features for the first MVP, or which roles see each insight.

## D-005 — Data collection: integrated automatic capture plus manual contributions
**Status:** Agreed product principle; specific sources/permissions/MVP scope open.
**Decision:** CustomerLoop should automatically obtain relevant, authorized customer and commercial information from connected systems wherever feasible, minimizing routine employee data-entry. Users must also be able to add missing context from offline, telephone, informal, and other interactions; correct or clarify captured information; and provide notes or files where appropriate.
**Example:** Email may establish an application/inquiry, interview invitation, or rejection, while a telephone discussion may require a manual note. The system must not assume a lack of digital evidence means the event did not occur.
**Design goals:** Low-friction input; usable structured notes alongside free-text; traceable origins of facts (integration versus human); correction and conflict handling; distinguish verified records from AI inference; no unsupported assumption of continuous all-access synchronization.
**Safety/technical boundary:** Automatically collect only necessary, authorized data for defined purposes; respect consent and permissions, data minimization, retention requirements and source API limits. More data is not always better. Do not treat access to a connected inbox or transcript as unlimited permission to ingest/store it indefinitely.
**Not decided:** Which integrations to build first, sync frequency, precise data fields, recording/transcription capabilities, ingestion architecture or specific UI.

## D-006 — AI discovery: proactive plus on-demand intelligence
**Status:** Broad product principle agreed; frequency, thresholds and technical implementation remain undecided (12 November 2026).
**Decision:** CustomerLoop should proactively surface selective, consequential findings from relevant marketing, sales, BD and retention data; users can also ask questions or request deeper analysis. Avoid overwhelming users with low-value notifications. Distinguish emerging observations from well-supported findings, and show supporting evidence and uncertainty.
**Critical nuance:** Hybrid proactive + on-demand is not inherently cheaper than proactive-only. Lower processing cost comes from how often data is processed, where inexpensive rules/statistics replace full AI analysis, deduplication, selective triggers, caching, batching, and choice of model. On-demand inquiries introduce additional usage costs. Design for alert usefulness and spend controls without blindly sacrificing detection quality.
**Not decided:** Exact alert triggers/thresholds, notification cadences, role-specific delivery, query UX, model selection or spending limits.

## D-007 — User-configurable, bounded AI autonomy
**Status:** Agreed high-level product principle; per-action policy and MVP scope remain open.
**Decision:** CustomerLoop should support selective autonomous execution of permitted actions. Authorized company users can configure which action categories AI may execute automatically and which require human sign-off. This is a configurable version of selective autonomy (previous Option C), not unrestricted agency.
**Safety/administration guardrails:** Organizational administrators set maximum permissions, policies, scopes and budget limits; individual users cannot grant themselves privileges beyond those boundaries. High-risk or irreversible actions may require mandatory approval regardless of user preference. Record all AI actions with provenance; allow pausing/revoking autonomy; apply spending/rate limits and safe rollback when feasible. Existing platform and customer permissions still apply.
**Examples for future evaluation:** Auto-create internal draft/task where authorized; require sign-off for sending external messages, deleting records, material spend changes or other sensitive actions, subject to organization policy.
**Not decided:** Which exact actions are eligible, approval thresholds, responsible approvers, settings UI, technical controls, and which capabilities are part of MVP.

## D-008 — Cross-company learning and shared intelligence
**Status:** Level 1 first-build approach agreed (13 November 2026); Levels 2 and 3 remain future options, not approved for data pooling or training.
**Question:** Can CustomerLoop create cross-company network/data advantages while ensuring customers cannot access each other's proprietary records or infer commercially sensitive information?
**Architecture levels under review:**
1. One common general-purpose AI engine, with strictly separate customer data, prompts, retrieval indices, records and memories. No cross-company learning from customer-provided data.
2. Permitted, sufficiently protected pooled/statistical learning, subject to cohort representativeness, aggregation safeguards, privacy, confidentiality, customer contracts and competition-law screening.
3. Shared models actually trained/fine-tuned from multiple organizations' permitted data, with additional risk of personal-data memorization/extraction and complex processing roles.
**Key constraints to assess:** GDPR controller/processor roles and lawful purposes of re-use; data-subject privacy and potential DPIA; anonymisation vs pseudonymisation; confidentiality, trade secrets and vendor contracts; competitive information exchange among rival customers; AI Act use-case obligations; subprocessor and international transfer safeguards; and effective isolation/security.
**Product implication:** Customers should not see other customers' underlying data by default; that restriction alone does not make pooled training legal or risk free. Never assume that an enterprise client's opt-in overrides obligations toward its own customers, prospects, or employees. Test whether pooled patterns actually improve predictive outcomes versus tenant-only baselines.
**Status of permission:** No cross-tenant pooled analytics, model training, or transfers are approved by this decision log.

## D-009 — Cross-company intelligence monetization (hypothesis)
**Status:** Promising commercial hypothesis, NOT settled packaging or prices.
**Concept:** If legally permitted cross-company intelligence demonstrably improves customer outcomes, consider charging for distinct additional capabilities (e.g., privacy-safe industry benchmarks, comparable-cohort insights, advanced analytics, specialized predictive services). Do not automatically map technical approaches (separate tenant, pooled statistics, shared model training) into subscription tiers.
**Risks/testing:** More pooled data need not improve outcomes due to heterogeneous firms, inconsistent definitions, selection effects and negative transfer. Validate performance on held-out data per company/segment against tenant-only baselines, checking calibration, usefulness and potential harm. Keep confidential data segregated; screen any cross-company product for GDPR, contractual, trade-secret and competition concerns; never assume statistical aggregation suffices. Do not artificially degrade the accuracy of the core product solely to differentiate subscription tiers.
**Unresolved:** Eligibility/participation, pricing, premium feature boundaries, contribution incentives, benchmark design, sector comparisons, permissions and launch timing.

## D-010 — Stage cross-company learning over time: Level 1 first
**Status:** Agreed development sequencing (13 November 2026).
**Decision:** Start the initial CustomerLoop build with Level 1: shared AI technology but each client company's customer/commercial records, derived intelligence and model context remain isolated. Do not build cross-tenant analytics (Level 2) or pooled model training (Level 3) as requirements of the first build. They remain possible later capabilities, subject to demonstrated value, legal permission, security and economic feasibility.
**Clarification:** 'AI learns from the company' may initially mean analyzing its historical data, indexed retrieval, rules, and company-specific analytics, not necessarily training or fine-tuning a bespoke foundation model.
**Forward compatibility:** Keep clear organizational boundaries and traceable data provenance; design for future extension where reasonably inexpensive. Do not pre-build unvalidated cross-company learning infrastructure.
**Hypothesis to test:** More comparable, high-quality data *may* improve predictions, but improvements are not automatic even among similar companies. Benchmark later shared approaches against isolated-company baselines on held-out outcomes.
**Not decided:** Exact initial MVP features or integration list, analytics methodology, subscription packages, prices, whether Levels 2/3 will ever launch, or legal grounds for pooled use.

## D-011 — Closed-loop recommendation and outcome learning
**Status:** Agreed core product principle (13 November 2026); MVP depth and methodology remain open.
**Decision:** CustomerLoop must track not only recommendations, but whether authorized users accepted, rejected, modified or executed them and what subsequently happened. Use both successful and unsuccessful outcomes to inform future evidence-backed recommendations across marketing, sales, BD and retention. This outcome-feedback loop is fundamental to the intended product rather than a possible optional enhancement.
**Minimum conceptual flow:** Opportunity/signal → recommendation (with rationale and intended KPI) → decision and action status → relevant outcome over an appropriate time horizon → assessment and updated future recommendations.
**Important rigor:** Track provenance, users' reasons for rejection where offered, delays and missing outcomes. Do not mistake a temporal association for causality. Support baselines, comparison cohorts or experiments when practical; qualify uncertain/low-sample claims. Do not imply a model necessarily updates its weights automatically: storing outcomes and consulting learned insights can work without model retraining.
**Unresolved:** Precise outcome measurements, attribution/experiment methods, data-retention periods, UI, automation, integration dependencies and which subset of feedback-loop features must ship in first MVP.

## D-012 — Company-owned goals with AI-assisted optimization from onboarding
**Status:** Agreed product principle (13 November 2026); specific onboarding fields, metrics and MVP implementation open.
**Decision:** Each customer company defines and approves its own strategic/business priorities. CustomerLoop may recommend appropriate objectives, KPIs, trade-offs and optimization approaches but does not unilaterally set or change company strategy. AI-assisted setup should work even if no historical company data is available, using general business/domain knowledge and information the customer supplies about business model, industry, lifecycle and priorities. Recommendations must be explicitly provisional in the absence of company-specific evidence.
**Progression:** (1) Onboarding: propose candidate metrics and priorities based on company description; user confirms/modifies. (2) After authorized integration/import: evaluate those against actual company history; suggest data-informed refinements. (3) Once outcomes accrue: continuously track goal alignment and recommend adjustments, subject to company approval.
**Guardrails:** Distinguish general guidance from validated company-specific findings; do not invent benchmarks or specific numeric targets as facts. Understand trade-offs among acquisition, profitability, retention and growth. Company goals may conflict and need explicit prioritization.
**Not decided:** Exact goal configuration UX, candidate metric library, decision ownership by role, KPI weighting, target-setting algorithms or initial MVP scope.

## D-013 — Initial customer focus: interaction-heavy, future transaction-heavy support
**Status:** Agreed product direction (November 2026); target industry/ICP and precise MVP scope still open.
**Decision:** CustomerLoop's long-term product should support both interaction-heavy and transaction-heavy business models, regardless of B2B/B2C designation. For the initial build and early pilots, prioritize interaction-heavy businesses where emails, meetings, calls, sales/BD and retention conversations produce fragmented information and actionable improvement opportunities.
**Why:** The same core loop (capture → connect/contextualize → analyze → recommend/act → measure → learn) can apply to both, but data models, integrations, volumes, metrics and recommended actions differ substantially. Focusing first makes development and evidence gathering more tractable.
**Future direction:** Preserve reasonable extensibility for high-volume transaction events, e-commerce funnels and behavioral data without pre-building transaction-specific integrations and analytics now.
**Caveat:** This is a product focus hypothesis, not validation of market demand, willingness to pay or best customer segment. Specific customer profiles and first workflows will need testing.
**Not decided:** B2B/B2C exclusion, target industry or company size, launch geography, initial integrations, first MVP workflow, or when transaction-heavy capabilities will be added.

## D-014 — CRM optional; integrate or use lightweight native CRM
**Status:** Agreed full-product principle (13 November 2026); precise features and MVP sequencing still open.
**Decision:** CustomerLoop should not require an existing CRM. Companies with a supported CRM can integrate it and continue using their existing tool. Companies without a CRM should be able to use an appropriately scoped native customer-management workspace inside CustomerLoop, including the information necessary for CustomerLoop's relationship history and closed-loop intelligence. This is not a commitment to build a feature-for-feature replacement for HubSpot, Salesforce or other full CRM suites.
**Broader strategy:** Integrate with fundamental business tools such as email, meeting/video calls and established CRMs rather than trying to replace them. Native capabilities are justified where necessary to give customers a useful product without external dependencies or to differentiate.
**Design considerations:** Avoid forcing duplicate data entry; integrated CRM and native records should present a coherent view. Define a source of truth, synchronization direction, conflict resolution, permissions and what happens if integrations disconnect before implementing.
**Not decided:** Native CRM feature list; which vendors to support first; two-way vs read-only sync; contact/account/deal schemas; migration/import and deduplication; MVP availability and pricing.

## D-015 — Historical data onboarding: maximize useful authorized history
**Status:** Agreed product principle (November 2026); integration implementation and initial MVP scope remain open.
**Decision:** CustomerLoop should be able to import all available, relevant and authorized historical customer and commercial information, rather than imposing an arbitrary time cutoff. The company should be able to control the scope of historical import and exclude sources or records where appropriate.
**Product behavior:** Evaluate the relevance and reliability of older information in light of changed products, customer segments, sales processes and market conditions. Preserve temporal context and distinguish dated evidence from current trends. Use appropriate processing strategies to control ingestion and AI costs without arbitrarily sacrificing valuable history.
**Safeguards:** Respect processing purposes, permissions, retention rules, confidentiality and security. "All available" does not mean indiscriminately ingesting unrelated private data.
**Not decided:** Specific import connectors, extraction mechanics, UI, record-level controls, sync schedules, processing budgets, default historical ranges or initial MVP scope.

## D-016 — Handle incomplete and contradictory evidence with selective clarification
**Status:** Agreed product principle (November 2026); detailed implementation and MVP scope open.
**Decision:** CustomerLoop should automatically reconcile routine, low-risk discrepancies when evidence is sufficiently clear; continue useful analysis when nonessential information is missing; and ask users to clarify or approve when uncertainty could materially alter a consequential recommendation or action.
**Illustrative cases:** An accepted Outlook reschedule may resolve a stale calendar entry; conflicting deal value, confirmed customer budget, and salesperson estimate must remain distinct until clarified. Record information provenance, timestamps, uncertainty and user-confirmed corrections rather than falsely choosing a single 'fact.'
**Governance:** Any actual changes to external systems are constrained by organization/user permissions and the AI autonomy policy (D-007). Do not treat an inferred resolution as necessarily verified. Cost/impact of error should influence escalation.
**Not decided:** Confidence thresholds, tie-breaking rules, clarification UI, system-of-record update policy, or exact MVP behavior.

## D-017 — Central CustomerLoop workspace as initial employee interface
**Status:** Agreed initial product/UI distribution decision (November 2026); future outbound channels not excluded.
**Decision:** Start with Option A: employees primarily discover, review and act on insights, recommendations and approval requests inside CustomerLoop's own application. Do not make delivery embedded in external email, CRM or chat apps a requirement for the first build. Distinguish inbound integrations/data collection from outbound presentation and execution; choosing an in-app experience does not negate agreed integrations (D-002, D-005, D-014) or approved actions in other systems (D-007).
**Rationale:** Avoid the costs and complexities of maintaining multiple external user surfaces initially; maintain coherent product experience, controls, visibility and learning loop. Owner hypothesizes app engagement and data capture may improve retention.
**Critical nuance:** Maximizing user time in the app is not the same as maximizing customer value, defensibility, useful data quality or retention. Automated inbound synchronization, outcomes and completed actions can generate valuable learning even when users spend little time in the interface. Avoid artificial friction that forces app visits; measure active workflows, outcomes, reliability and stickiness instead.
**Risk:** If users do not regularly enter the app, important proactive alerts and follow-ups may be missed. Design strong in-app prioritization and evaluate timely, permission-aware external notifications or embedded workflows later based on actual usage and customer needs.
**Not decided:** Detailed UI/screens, exact notification channels, launch integration list, future adoption of options B/C, or alert delivery thresholds.

## D-018 — Cross-functional intelligence with granular company-controlled access
**Status:** Agreed product principle (14 November 2026); permissions design and UI details not yet specified.
**Decision:** CustomerLoop should derive useful insights across marketing, sales/BD, retention and other functions using authorized business information, but must enforce compartmentalized access. Each customer company should configure which departments, teams, roles and individual employees may see specific underlying information and derived insights. High-level management may be granted broad visibility or an organization-wide perspective where company policy and applicable rights permit it; all-access must not be assumed solely from seniority.
**Safeguards:** Apply least privilege by default, including to AI-generated summaries, searches and cross-department recommendations, not merely original documents. Prevent sensitive source content being exposed or reconstructed through derived output; log privileged access and permission changes. Role/group permissions may be supplemented with user-specific exceptions, where allowed. Organizational administrators govern access, subject to legal and contractual constraints.
**Example:** Marketing may receive a suitably protected trend about recurring competitive concerns from retention discussions without automatically receiving customer identity, pricing, transcripts or confidential negotiations.
**Not decided:** Specific default roles, who can grant permissions, role inheritance, field-level policies, approval workflow, tenant settings, or initial MVP implementation scope.

## D-019 — Guided company-specific customization on a standard foundation
**Status:** Agreed product principle (14 November 2026); detailed templates, boundaries and MVP scope open.
**Decision:** CustomerLoop should offer standardized core structures and ready-to-use workflows/templates, with guided customization to fit each company's business processes, stages, fields, KPIs and relevant rules. The underlying intelligence and core data concepts must remain coherent across configurations, rather than requiring every company to adopt a single rigid workflow or supporting unconstrained bespoke software.
**Examples:** A B2B software sales process, real estate inquiry/viewing process, and agency prospect-to-account lifecycle may use different configured stages and language.
**Design safeguards:** Maintain consistent underlying semantics for key outcomes (e.g. won/lost), stage histories and metrics; ensure AI understands company-specific definitions and changes over time. Avoid uncontrolled configuration that breaks integrated data or analysis; respect permissions on customization.
**Not decided:** Which configurations are allowed, exact template library, who can edit workflows, migration/validation of changed stages, UI or MVP implementation.

## D-020 — Optimize customer-facing business processes, not employee performance
**Status:** Agreed product-scope principle (14 November 2026); specific metrics and insights remain open.
**Decision:** CustomerLoop should primarily identify, recommend and measure improvements in how organizations attract, convert, serve, retain and expand customer relationships. It should not be positioned or initially built as a platform for named employee performance rankings, employee appraisals, HR/L&D coaching programs or training-course delivery.
**Boundary:** CustomerLoop may use authorized, appropriately protected information about which approaches work in particular interactions to identify reusable practices and give contextual next-action suggestions. It may personalize assistance for the employee currently handling a lead or account. That is not authorization to evaluate, rank or infer individual employee quality for managers.
**Rationale:** Keep a coherent commercial/customer intelligence vision; avoid adjacent HR platform scope creep, intrusive monitoring and unreliable comparisons across employees with different customer mixes or responsibilities.
**Safeguards:** Access and processing restrictions still apply to employee-related data (D-018), and AI-generated process insights must not be repackaged into employee scores by default. Distinguish a process pattern from an individual's performance, and observed outcomes from causal effects.
**Not decided:** Detailed metric definitions, exactly which employee-related fields can be used, consent/worker-law compliance in each market, and initial MVP process analytics.

## D-021 — Conversation assistance: before/after first, live assistance as future premium candidate
**Status:** Agreed initial sequencing (14 November 2026); future feature and pricing not committed.
**Decision:** Prioritize asynchronous pre-meeting preparation, post-conversation analysis, follow-up recommendations and feedback-loop measurement for the initial CustomerLoop product. Real-time in-call suggestion/co-pilot capability is a possible later extension, not a requirement for the first build.
**Potential commercialization:** If validated, live conversation guidance may be packaged as an optional paid capability / higher subscription tier, similar to the *commercial hypothesis* of offering additional paid cross-company intelligence (D-009). These are distinct dimensions: conversation-assistance features vs sources of learning; neither premium structure has been finalized.
**Why defer:** Live transcription and streaming, low-latency analysis, call-platform compatibility, employee distraction, consent/privacy and higher runtime costs add complexity. It is not inherently an HR/employee evaluation feature if aimed at customer outcomes, but keep D-020 boundary.
**Nonnegotiable:** Appropriate notice/consent and permissions for processing live calls, controlled handling of transcripts, no surreptitious monitoring, explicit users' ability to ignore suggestions.
**User's illustrative value examples for potential future premium real-time assistance:** (1) quickly answering quantitative customer questions and calculating results during a live interaction; (2) swiftly retrieving details from earlier customer discussions, without an employee having to search through records mid-call. These examples clarify why the future live feature could provide valuable service. They are not a new product proposal, separate intermediate-feature request, or change to development priority.
**Packaging note:** A future premium feature remains a hypothesis to evaluate in ordinary product validation, not a claim that the user is inventing features without value.
**Not decided:** Whether real-time assistance will be built, vendor integrations, rollout timing, exact packaging/pricing or MVP specifics.

## D-022 — Core scope: cross-functional commercial optimization, not product strategy
**Status:** Agreed product boundary (November 2026); specific recommendation types remain open.
**Decision:** CustomerLoop's core mission is to connect information and intelligence across sales, marketing, business development and retention to improve their existing customer-facing activities and business outcomes. It should not proactively become a product development, feature prioritization, new-service innovation or corporate strategy platform merely because its customer data can reveal adjacent opportunities.
**Practical distinction:** Customer comments about a missing product feature may be relevant *evidence* when explaining why deals were lost, why customers churned, or how to qualify or position existing offerings. That does not imply CustomerLoop should recommend that the company build the feature or manage product roadmaps.
**Rationale:** Preserve one coherent product mission and avoid adjacent scope creep. A technically possible or potentially valuable analysis is not automatically within CustomerLoop's intended job.
**Future possibility, explicitly deferred:** If CustomerLoop eventually gains a meaningful customer base and discovers validated demand, consider a *separate complementary product* for product teams (e.g., product-feedback intelligence), potentially using an appropriate, permissioned connection to CustomerLoop insights. This is not a current roadmap commitment and should not expand CustomerLoop's initial core scope.
**Not decided:** Exact data tagging/reporting options, future adjacent-product strategy, shared-data permissions, or exceptions driven by validated customer demand.

## D-023 — Cross-functional pilots first, departmental entry as fallback
**Status:** Agreed go-to-market testing priority (14 November 2026); final first-pilot selection and thresholds open.
**Decision:** Prioritize early pilots involving at least two commercial functions (e.g., marketing and sales, or sales and retention) so CustomerLoop can demonstrate and validate its core value proposition: better business decisions from combining information across organizational silos. Do not require organization-wide adoption.
**Commercial flexibility:** If initial outreach/pitches show inadequate traction, consider a narrower department-first pilot (e.g., sales only) as an entry point to the customer, even though it would demonstrate only part of CustomerLoop's distinctive value. Treat this as a pragmatic fallback, not a rejection of cross-functional intelligence.
**Validation distinction:** A successful single-department pilot can validate engagement, local workflow usefulness and willingness to pay for that narrower service; it does not, by itself, validate cross-department synergies. Track adoption hurdles and why prospects decline broader participation rather than assuming the product thesis is invalid.
**Not decided:** What counts as insufficient traction, exact pilot scope and customer profile, price, team recruitment strategy or rollout milestones.

## D-024 — Lightweight coordination for CustomerLoop recommendations
**Status:** Agreed product principle (November 2026); specific implementation and MVP scope open.
**Decision:** CustomerLoop should support lightweight cross-functional coordination of actions directly arising from its own intelligence and recommendations. Relevant teams/users can see recommended actions, assign ownership, track approval/implementation status and check outcomes within the shared CustomerLoop workspace. This helps make the closed-loop recommendation system (D-011) real and actionable.
**Explicit scope boundary:** Do not attempt to replace general-purpose project management systems (e.g., Asana, Monday.com). CustomerLoop should not become a generic project/task management product: tracking is scoped to actions arising from its own analyses and recommendations. Where useful and technically feasible, integrate with existing project-management tools in the future, consistent with the integration-first approach.
**Permissions:** Respect company-set departmental and individual visibility/action permissions (D-018), and policy-controlled automation/approvals (D-007).
**Not decided:** Exact task fields, reminders, cross-department approval flow, supported external integrations, UI, and first-MVP scope.

## D-025 — Justified experiments recommended by AI, authorized by humans
**Status:** Agreed product principle (16 November 2026); MVP experimentation scope open.
**Decision:** CustomerLoop may suggest controlled experiments (e.g., marketing message A/B tests, sales process trials) when they are likely to resolve consequential uncertainty and the expected business value warrants the time, cost, sample size and implementation risk. Employees with appropriate authority decide whether an experiment proceeds; CustomerLoop must not initiate an experiment without that human approval, regardless of general configurable automation permissions.
**Closed-loop integration:** Proposals should state the hypothesis, intended outcomes/KPIs, alternatives/control, relevant commercial risks, requirements and expected evaluation method. Track approval, setup, implementation, measured outcomes and uncertainty to update future advice.
**Safeguards:** Do not require experiments for every recommendation. Avoid claims of causation from simple before/after observations; evaluate sample size and practical feasibility, ensure any experiment respects budgets, permissions, privacy and customer-impact constraints.
**Not decided:** Exact experimentation feature set, eligible tests, evaluation methods, threshold for proposing an experiment, integration support or launch tier.

## D-026 — Evidence-first recommendations; financial impact estimates optional
**Status:** Preferred decision (16 November 2026); user leaned Option A based on uncertainty about data availability and customer willingness to share financial information. Treat as the working direction, subject to explicit revision.
**Decision direction:** CustomerLoop should focus on well-supported insights, recommendations, operational outcomes and clear uncertainty. Financial-impact estimation is NOT mandatory for every recommendation and sophisticated predictive financial modeling is not a prerequisite for initial product value. Do not require clients to grant additional sensitive financial-data access to receive core intelligence.
**Permitted enhancement:** Where authorized and reliable operational/financial inputs are already available, CustomerLoop may present conditional scenario calculations with transparent assumptions (e.g., extra conversions × average deal value), not falsely precise forecasts or causal estimates. Explain missing inputs, distinguish revenue from profit and keep speculative estimates clearly labeled.
**Rationale:** Financial consequences require relevant baseline metrics, costs, margins, attributable impacts and credible improvement assumptions, which may be absent, unreliable or too sensitive for clients to share.
**Not decided:** Which outcome calculations ship in MVP, which financial fields can be accepted, advanced forecasting roadmap or paid packaging.

## D-027 — External market enrichment deferred; premium packaging hypothesis
**Status:** Agreed product sequencing (November 2026); premium pricing/packaging remains a hypothesis, not finalized.
**Decision:** Begin with a strong core product analyzing each customer's own authorized commercial information and connecting relevant internal marketing, sales, business development and retention intelligence. Targeted external research/enrichment may later supplement particular internal findings (e.g. competitor announcements or market changes) only when directly relevant to existing commercial optimization. Do not make comprehensive market intelligence, competitor surveillance or independent market research part of the initial product.
**Packaging hypothesis:** The later targeted external-enrichment capability is a plausible premium feature, potentially bundled with advanced intelligence capabilities or offered as an add-on. Do not assume every advanced capability needs its own tier; decide based on tested customer value, willingness to pay, variable provider/model costs and usage patterns.
**Guardrails:** Keep the core product independently valuable. Externally sourced facts require relevance/source checks, proper licensing and protected handling of confidential company data; external context must not be treated as proof of causation. Consider quotas and cost controls.
**Not decided:** Provider/API, exact trigger conditions, launch timing, tier names, pricing, bundling, included usage or whether external research proves economically viable.

## D-028 — Build-workspace scope and company-size flexibility
**Status:** Agreed scope clarification (16 November 2026).
**Workspace focus:** This conversation and its product decisions concern HOW to build CustomerLoop: product behavior, requirements, data architecture, integrations, security/permissions, AI learning and execution, UX, implementation, testing and rollout engineering. Do not introduce go-to-market segmentation, sales strategy, budget, pricing or fundraising as standalone discussion topics here. Record earlier potential premium capabilities as deferred product hypotheses only; commercial planning belongs elsewhere.
**Company-size decision:** Do NOT choose or impose a specific customer employee-count segment as a prerequisite for the initial product architecture. Build a common, scalable, configurable system able to support different-size organizations in principle, using isolated tenants, suitable permission models and capacity that can be expanded. Enterprise-specific scale, procurement requirements, advanced compliance or integrations may require later work; avoid implying that every enterprise need must be met at launch.
**When to revisit:** Discuss company size only if a concrete engineering or product requirement demands a decision now, and explain the technical consequence. The withdrawn Q25 was a go-to-market question rather than a necessary build decision.

## Stage status
- Stage 1 (full product specification): In progress.
- MVP feature selection: Not yet finalized. Do not treat the complete long-term vision as an MVP requirement.
- Coding and deployment: Not yet begun.
