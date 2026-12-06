# Student prompt 03 — Professional presentation standard

> Paste into the chat the student is already building in. Send it with or after prompt 02; where the two differ, this one wins.

```text
Our README and documents need to read like the work of a professional engineering team, not something generated in a hurry. Apply this presentation standard to README.md, every document in docs/, and every diagram. Show me the changes, then apply them once I approve.

STANDARD
1. No emojis or decorative symbols anywhere: headings, tables, diagram labels, badges, commit messages.
2. Neutral, factual tone. No marketing adjectives ("blazing", "cutting-edge", "robust"), no exclamation marks. Say what the system does and how.
3. README structure: title; a two-line description; at most four factual badges (status, cloud and region, main platform, IaC); a fictional-company or simulated-data note if it applies; a contents list; then Problem, Capabilities, Architecture, Technology, Security by design, Key flows, Environments, Requirements, Delivery, Repository, Status.
4. Prefer tables to decoration. Replace pie charts, tick-box progress charts and icon lists with plain tables (for example: Stage | Method | Status, Type | Count | Examples).
5. Diagrams (Mermaid or draw.io): plain-text labels; one restrained palette (light grey nodes, white stores, dark slate outlines); red dashed outlines only for trust boundaries; explicit fill and text colours so they read in light and dark mode. Keep only diagrams that explain something: an architecture overview, two or three sequence diagrams for the key security and business flows, and an environments diagram.
6. Consistent naming: the same term for the same thing everywhere (pick "customer" or "tenant", not both).
7. Render every Mermaid block before finishing and fix anything that errors, wraps badly or overlaps.
8. Status must stay honest: "designed for production, deployed on demand for demonstration". No claims of real customers, traffic, uptime or tests that didn't happen.

Keep all content, requirement IDs and decisions. This is a presentation change only. British English.
```
