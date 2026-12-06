# Student prompt 01 — Production design, demo deployment

> Paste into the chat the student is already building in. Works at any stage; it adjusts existing work rather than rewriting it.

```text
Change of approach from here on. Keep everything we've built so far: don't rewrite or restructure it. Adjust it so the project follows this rule, with the smallest changes possible.

THE RULE: DESIGN FOR PRODUCTION, DEPLOY ON DEMAND
- One architecture and one codebase. Our diagrams, high-level design, decisions and code describe the full PRODUCTION system.
- Environments differ only by configuration (e.g. Terraform tfvars), using the same modules: production (full design, documented, not run); demo (same modules, one account, small sizes, created before a demo and destroyed after); showcase (static front end plus recorded walkthrough, always on); local (laptop, free).
- Security never differs between environments: auth and MFA, authorisation, customer separation, encryption, audit logging, least privilege, secrets. No "if demo: skip security" code.

WHAT TO DO NOW
1. Re-check the current files in the repo (not just your memory of this chat), then list the gaps against the rule: what exists, the gap, the smallest fix, the files touched, and whether it changes something I already agreed. Proposals only, no edits yet.
2. Cover at least: diagrams showing production; a "Deployment profiles" table (what demo changes, why, the risk accepted); any code or infrastructure that weakens security per environment; reusable modules plus per-environment settings; a reason (ADR) for every service; cost per profile, budget alert, tags, one-command teardown; a demo plan (live script, pre-flight checks, smoke test, fallback video).
3. After I approve: small pull requests, keep all existing IDs (add new ones at the end), new document versions with a change-history line, no technology swaps unless I ask.

Never deploy or delete cloud resources without my go for that run. Describe the project as "designed for production, built by me, deployed on demand for demonstration". British English.
```
