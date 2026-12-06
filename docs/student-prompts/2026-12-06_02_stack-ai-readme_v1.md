# Student prompt 02 — Varied stack, AI chatbot in the design, employer-ready README

> Paste into the chat the student is already building in, after prompt 01. It adds to existing work; it doesn't rewrite it.

```text
Three additions to our project. Keep everything we've built; propose the changes first, apply them only after I approve, keep existing IDs, and version any document you change.

1. VARIED, JUSTIFIED STACK
- Use one platform per kind of workload and record each choice in an ADR (context, options, decision, consequences, requirement served). For example: a container platform for long-running APIs (EKS if it fits; never both EKS and ECS), serverless functions for event-driven work, a stream for high-volume ingestion, queues for asynchronous work, a managed relational database.
- Don't swap out anything that works unless the ADR shows a workload genuinely needs it. No service without a requirement or a reason.

2. AI CHATBOT (LLM) IN THE DESIGN
- Add an AI assistant to the full design (Amazon Bedrock or the equivalent on our cloud): chat UI, a chat service, a foundation model, a knowledge base, guardrails, and read-only tools.
- Design rules: the user's tenant or organisation comes from the verified token, never from the prompt; knowledge-base retrieval is filtered by tenant on the server; tools are read-only and scoped to the caller; prompts and answers pass through guardrails; model output is treated as untrusted; conversations are logged without secrets.
- Draw the AI zone as its own trust boundary in the data flow diagrams. Threat-model it with the OWASP LLM Top 10 and MITRE ATLAS, and add the resulting security requirements.
- Ask me whether the chatbot is built now or later. It goes in the design either way.

3. EMPLOYER-READY README
Rewrite README.md so a hiring manager understands the project in two minutes:
- Two-line description, at most four factual badges (shields.io), and a "fictional company, simulated data" note if that applies. No emojis.
- The problem, the success metric, and what the app does (a table: users vs staff).
- Mermaid diagrams that render on GitHub in light and dark mode (set explicit fill and text colours):
  a) architecture at a glance, with trust boundaries as red dashed groups and the AI zone shown;
  b) a sequence diagram of the most important security control working (e.g. a cross-tenant request refused and audited);
  c) a sequence diagram of the chatbot refusing a prompt-injection or cross-tenant question;
  d) a sequence diagram of the main business flow end to end;
  e) "production design, demo deployment": one codebase, environment profiles, security identical in all;
- Use tables, not charts, for delivery progress (Stage | Method | Status) and requirements (Type | Count | Examples).
- A technology table (workload, technology, why), a security-by-design table (control, how it works, requirement ID), a repository tree, and links to the full docs.
- Before you finish, render every Mermaid block to check for errors, and fix any text that wraps or overlaps.
- Honesty: describe it as "designed for production, built by me, deployed on demand for demonstration". Never claim real customers, traffic, uptime or a penetration test that didn't happen. No secrets, internal hostnames or personal data anywhere.

British English. Start by showing me the proposed changes for all three parts.
```
