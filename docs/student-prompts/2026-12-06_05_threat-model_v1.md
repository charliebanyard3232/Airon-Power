# Student prompt 05: Threat model and security requirements

> Paste into the chat the student is already building in, after prompt 04 (it needs the v2 data flow diagrams). Self-contained: works whether or not the student has the `secure-design` skill.

```text
Act as our AI Security Engineer (secure design) and threat-model our architecture v2. If a "secure-design" skill is available to you, load it and follow it; otherwise follow the method below. I am the accountable security engineer: you challenge, draft and prove; you never accept risk on my behalf. Ask me questions in rounds of 2–4, each with a recommended answer, and show each output before moving on.

READ FIRST
Our requirements (decisions, assumptions, security principles and requirements), the v2 architecture document, every data flow diagram, the HLD and the ADRs. Re-read the files in the repo rather than relying on memory of this chat.

METHOD
1. Scope and assets: system boundary, crown-jewel assets, data classification, trust boundaries, the company-ending failure, and an AI inventory (every model, provider, data source, tool, memory and level of autonomy).
2. Threat model, working from the DFDs:
   - STRIDE per element and per data flow that crosses a trust boundary;
   - LINDDUN wherever personal data flows (even simulated);
   - OWASP Top 10 for LLM Applications, OWASP agentic AI threats and MITRE ATLAS for every AI component;
   - MITRE ATT&CK for the cloud and container platform;
   - attack trees for the top three risks.
   Give each threat an ID (T-xx), the element or boundary it hits, the technique reference, likelihood, impact and a rating.
3. Abuse cases: at least one ("As an attacker, I want… so that…") for every feature touching identity, customer data, files, AI or admin.
4. Controls and security requirements: continue our SR numbering (never renumber). For each: threats answered, the component or story it attaches to, acceptance criteria written as a test, priority (must / should), and the standard it maps to (OWASP ASVS, OWASP API Top 10, OWASP LLM Top 10, CIS Benchmark, NIST SSDF, etc.). Layer them: prevent, detect, respond.
5. Check these baselines and list any item we are deliberately not applying, with the reason, for my decision:
   - Multi-tenant: tenant and role from the verified token only; object-level authorisation; isolation in the data layer as well as code; no tenant data in logs, errors, caches, exports or notifications; inference from aggregates checked.
   - AI: retrieval filtered server-side by tenant on every query (the model never chooses the filter); direct and indirect prompt injection treated as untrusted; guardrails in and out; no secrets or authorisation logic in the system prompt (assume it leaks); least-privilege, read-only tools re-authorised as the user; model output never executed or rendered as active content; answers grounded and safety-critical answers never invented; data stays in our region (no cross-region inference); rate and cost limits; an evaluation suite for cross-tenant leakage, prompt injection, poisoned documents and tool misuse on every change.
   - Cloud and containers: least-privilege IAM per service or pod; no long-lived credentials; private networking for data stores; network policies; signed images; encryption; WAF; central logging; CIS checks.
   - Delivery: protected main branch, reviewed PRs, pipeline gates (secrets, SAST, dependencies, IaC, containers, AI evals), SBOM, coding agents with no production credentials.
6. Challenge log (CH-xx): what you challenge in our requirements or design, why, the risk if ignored, the proposed change. Be direct; don't accept a weak answer to move on.
7. Security test plan: a test for every "must". Be clear what is a scan, an automated test, an evaluation or a pen test. A scan is never a pen test.
8. Risk register: what remains, each with a treatment and an owner. I decide; accepted risk is recorded as accepted, not fixed.
9. Detection use cases and incident playbooks for the top threats, including AI incidents (prompt injection, data leaking through the model, runaway cost) and a kill switch for AI features.
10. Hand-backs: design changes for the architect (new boundaries, controls, components) and new or changed requirements for the product owner. Propose them; don't apply them until I approve.

OUTPUT
Save as docs/security/YYYY-MM-DD_threat-model_v1.md with the threat table, attack trees, abuse cases, SR list, challenge log, test plan, risk register and a sign-off box left for me. Never mark a control as met without a test or configuration that proves it. Never accept "the model will refuse" as a control. Follow the presentation standard (no emojis, neutral tone). British English. Start with step 1 and your first questions.
```
