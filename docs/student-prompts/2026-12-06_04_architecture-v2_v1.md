# Student prompt 04: Architecture v2 (stack and AI applied to the design documents)

> Paste into the chat the student is already building in, after prompts 01 to 03. It brings the architecture documents and diagrams in line with the stack and AI decisions; the README alone is not enough.

```text
Our README now describes the varied stack and the AI assistant, but the architecture documents and diagrams must match it. Produce architecture v2 as NEW files (keep v1 and mark it "superseded by v2"). Show me the plan first, then build it once I approve.

WHAT V2 MUST CONTAIN
1. Change history at the top: what changed from v1 and why, with the decision IDs.
2. Updated data flow diagrams with trust boundaries and data classification on every flow:
   - level 0 with the AI model service as its own external entity and boundary;
   - level 1 with the chat service, any live-update service and new stores (knowledge base, chat history, connections);
   - a NEW level 2 for the AI assistant: token check, guardrails on the prompt, retrieval filtered by tenant, read-only tools using the user's own token, model call, guardrails on the answer, refusal path, history and audit. Map each step to the OWASP LLM Top 10 risk it addresses.
   - update the other level 2 diagrams where the platform changed (e.g. containers instead of functions).
3. Data entity catalogue: add the AI and live-update entities with owner, classification, tenant key and retention. Flag any retention not yet agreed as a question for me.
4. Trust boundary crossings table: add the model call, knowledge-base retrieval and document ingestion.
5. High-level design: runtime diagram showing network tiers (public, private, isolated), the container platform, the AI zone, private endpoints and the log-archive account; a component catalogue where every component lists the requirement IDs it serves.
6. Deployment profiles table: production vs demo, setting by setting, with why demo differs and the risk accepted. Security controls must be identical in both.
7. ADRs: mark replaced decisions "superseded by ADR-xx" (never delete them) and add new ADRs for the container platform, live updates, streaming, chat orchestration, vector store and model region.
8. Gaps and questions: include whether the chosen AI model and embeddings model run in our region without cross-region inference (data residency), and when the chatbot is built.
9. Traceability: every requirement and decision appears on at least one artefact.
10. Handover list for the threat model, AI path first.

Diagrams as editable draw.io files plus PNG previews. Render and check every diagram for overlaps before finishing. Follow the presentation standard (no emojis, neutral tone). Update README links to point at v2. British English.
```
