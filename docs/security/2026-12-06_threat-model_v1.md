# Airon Power: threat model and security requirements (release one)

> Airon Power is a fictional company created for training. Its customers and people are invented, and all data is simulated.

| | |
|---|---|
| Version | v1 (in progress), 6 Dec 2026 |
| Author | AI Security Engineer (secure design) |
| Input | Requirements draft v3.1 (SP-01 to SP-12, SR-01 to SR-28, D-01 to D-13); architecture v2 (DFDs L0, L1, L2-A to L2-D; HLD; TB-01 to TB-13; ADR-01 to ADR-20) |
| Accountable owner | Charlie (accountable security engineer). This document drafts and challenges; it accepts no risk. |
| Status | **Stage A drafted, awaiting approval.** Stages B to D not started. |

| Stage | Content | Status |
|---|---|---|
| A | Scope, assets, classification, trust boundaries, AI inventory, rating scale | Drafted, awaiting approval |
| B | Threat table, attack trees, abuse cases | Not started |
| C | Security requirements, test plan, demo-profile check | Not started |
| D | Challenge log, risk register, detection and playbooks, hand-backs, traceability, interview summary | Not started |

---

## Stage A: Scope and assets

### A.1 System boundary

**In scope (the production design in architecture v2):**
- Customer website and admin portal (static front ends on CloudFront).
- Identity: customer and staff Cognito pools, pre-token Lambda.
- Customer API, staff API and chat service on EKS, with their ingresses (ALBs, WAF).
- Live update service (API Gateway WebSockets, Lambda, DynamoDB).
- Readings ingestion (Kinesis, Lambda) and the simulator's write path into the platform.
- Notification service and scheduled jobs (SQS, Lambda, SES, SNS, EventBridge Scheduler).
- AI assistant: chat orchestration, Amazon Bedrock foundation model, Guardrails, Knowledge Bases, the document bucket and the vector store.
- Data stores D1 to D11, the audit log and its Object Lock copy.
- AWS accounts, IAM, network, keys and secrets, logging and detection.
- Delivery pipeline: GitHub repository, GitHub Actions, OIDC roles, image signing, Terraform state.
- The demo deployment profile, checked against production in Stage C.

**Out of scope:**
- Real plant systems: release one uses a simulator. The plant conduit is modelled as if real (IEC 62443 zones and conduits).
- Customer and staff end-user devices, beyond treating them as untrusted.
- AWS-managed service internals (shared responsibility model). Our configuration of those services is in scope.
- Recipients' mail infrastructure.
- Partner API, SMS and push alerts (excluded by D-02).

### A.2 Company-ending failure and business impact

| Rank | Failure | Why it matters | Source |
|---|---|---|---|
| 1 | **One customer sees, or can work out, another customer's data**, through any screen, API, live channel, email, export, log, error or the AI assistant | Zero tolerance; ends customer trust and contracts | D-05, NFR-07 |
| 2 | **Customers are told something false or are not told at all**: a missed or spoofed maintenance warning, a false outage declaration, or the assistant inventing safety advice | Customers plan production and safety around these messages; the success metric depends on them | D-06, D-08, SP-06, SP-07 |
| 3 | **A staff account or deployment role is taken over** and used to publish to every customer or change the platform | One identity can reach every customer | SP-05, SP-06, SP-11 |
| 4 | **Audit evidence is altered or lost**, so an incident can't be investigated | Undermines incident response and accountability | SP-09, SR-18 |
| 5 | **Plant data path is abused** to inject false readings, or used as a route towards plant systems | Misleading supply status; plant safety in a real deployment | SP-04, SR-20 |

### A.3 Crown-jewel assets

| ID | Asset | Store or component | Class | Main property at risk |
|---|---|---|---|---|
| A-01 | Customer feed readings (reveal a customer's load) | D3, live pushes | CC | Confidentiality |
| A-02 | Customer users and alert recipients (simulated personal data) | D1 | CC | Confidentiality, integrity |
| A-03 | Affected-organisation links for windows and outages (reveal who is affected) | D2 | CC | Confidentiality |
| A-04 | Ability to publish, change, cancel, declare, restore and rescind | Staff API, notification service | n/a | Integrity, availability |
| A-05 | Staff identities and the Airon admin role | Staff pool, D1 | AI | Integrity |
| A-06 | Audit log and its immutable copy | D6, S3 Object Lock | AI | Integrity, availability |
| A-07 | Supply topology (which feeds supply which customers) | D2 | AI | Confidentiality, integrity |
| A-08 | Knowledge-base documents, vectors and chat history | S3, D9, D10 | SH and CC | Confidentiality, integrity |
| A-09 | Tokens, credentials, keys and deployment roles | Cognito, KMS, Secrets Manager, OIDC roles | AUTH | Confidentiality |
| A-10 | Notification channel and email domain reputation | SES, DNS | n/a | Integrity (spoofing) |
| A-11 | Generator readings and plant availability | D4 | AI and SH | Integrity; availability must not leak customer load |
| A-12 | Source code, pipeline, Terraform state and signed images | GitHub, Actions, S3 state, ECR | n/a | Integrity (supply chain) |

### A.4 Data classification

As set out in DR-02 and architecture v2, section 2: Customer confidential (CC), Airon internal (AI), Shared with customers (SH). Stage A adds no new classes. D9 (knowledge base) is SH for shared documents and CC for customer-specific documents; question QA-2 may make it SH only.

### A.5 Trust boundaries

| Zone | Contents | Trust level |
|---|---|---|
| Z1 Internet: customer devices | Customer browsers | Untrusted |
| Z2 Approved staff networks | Staff browsers | Partly trusted (network allow-list, Q2); identity still verified |
| Z3 AWS edge | CloudFront, WAF, ALBs, API Gateway | Boundary enforcement |
| Z4 App tier: customer side | Customer API pods, live update service | Trusted code, untrusted input |
| Z5 App tier: staff side | Staff API pods | Trusted code, high privilege |
| Z6 AI zone | Chat pods; Amazon Bedrock (managed) | Model output untrusted |
| Z7 Data tier | Aurora, DynamoDB, S3 | Most trusted; reached only through roles |
| Z8 Plant zone | Simulator | Untrusted source, one-way |
| Z9 Third-party mail | Recipients' mail servers | Untrusted |
| Z10 Log-archive account | Audit copy, CloudTrail logs | Write-only from production |
| Z11 Delivery | GitHub, GitHub Actions, OIDC deploy roles | Trusted for change; high privilege |

Crossings TB-01 to TB-13 in architecture v2 cover Z1 to Z10. **Z11 has no crossing on the DFDs.** GitHub Actions assuming deploy roles in AWS is one of the most powerful paths into the platform, so it is raised as CH-01 below and proposed as TB-14.

### A.6 AI inventory

| ID | Component | Provider | Data it sees | What it can do | Autonomy |
|---|---|---|---|---|---|
| AI-01 | Foundation model | Amazon Bedrock, in-region model to be chosen (G4) | System prompt, user question, own-organisation context from retrieval and tools | Generate text | None: no actions |
| AI-02 | Embeddings model | Amazon Bedrock, in-region (G4) | Knowledge-base document text; user questions | Produce vectors | None |
| AI-03 | Guardrails | Amazon Bedrock Guardrails | Prompts and draft answers | Block or mask content | Policy only |
| AI-04 | Knowledge Bases (retrieval) | Amazon Bedrock Knowledge Bases, Aurora pgvector store (G7) | Chunks filtered by `org_id` or `shared` | Return passages | None |
| AI-05 | Chat orchestration | Our code (chat pods on EKS) | Verified token claims; everything the model sees | Call AI-01 to AI-04 and read-only tools | Bounded: fixed tool list, capped tool calls per turn, no loops |
| AI-06 | Customer assistant tools | Customer API, called with the user's own token | Own feed status, own windows and outages, plant availability | Read only | Executed by AI-05, re-authorised by the API |
| AI-07 | Staff assistant tools | Staff API, called with the staff member's token | Generator readings, topology, windows and outages within the staff role (engineers: no feed readings, Q4) | Read only | As AI-06 |
| AI-08 | Conversation memory | D10 chat history | Messages in the current session | Context for the next turn | Proposed: current session only (QA-3) |
| AI-09 | Document intake | S3 document bucket, uploaded by Airon admins through the staff API | Safety procedures and guidance; possibly customer-specific documents (QA-2) | Become retrievable content | Human upload; automated indexing |

### A.7 Regulatory and framework scope (as if real)

- **UK GDPR:** customer users and recipients are personal data. The data is simulated, so no DPIA is required now; a DPIA would be required before any real personal data.
- **NIS Regulations / NCSC Cyber Assessment Framework (CAF):** relevant if Airon were an operator of essential service in electricity (QA-1).
- **IEC 62443:** zones and conduits for the plant data path.
- **UK AI Cyber Security Code of Practice; NIST AI RMF and its Generative AI profile:** for the assistant.
- **OWASP ASVS Level 2** as the verification standard for both front ends and APIs, and the OWASP API Security Top 10.
- **CIS AWS Foundations and CIS Amazon EKS benchmarks** for the platform.
- No compliance or certification is claimed.

### A.8 Rating scale and risk appetite (proposed)

| Score | Likelihood | Impact |
|---|---|---|
| 1 | Rare: needs insider access and several failures | Negligible |
| 2 | Unlikely: needs a skilled attacker and a specific flaw | Minor, contained to one user |
| 3 | Possible: a known technique against a plausible flaw | Moderate: one customer affected, no cross-customer exposure |
| 4 | Likely: low skill, common flaw class | Major: false or missing safety-relevant message, or staff compromise |
| 5 | Almost certain: automated or trivial | Severe: any cross-customer exposure (always 5), platform-wide compromise |

Rating = likelihood × impact. 15 or more critical; 10 to 14 high; 5 to 9 medium; under 5 low.

Proposed appetite: critical and high threats must be reduced with a "must" control and a test before go-live. Medium threats need a control or a recorded acceptance with an owner. Low threats are recorded.

### A.9 Early challenges raised in Stage A

| ID | Challenge | Why | Proposed change |
|---|---|---|---|
| CH-01 | The delivery pipeline (Z11) has no trust boundary crossing on the DFDs | OIDC deploy roles can change everything; it is a top attack path | Architect adds TB-14 (GitHub Actions to AWS) and a pipeline element to L1 |
| CH-02 | Knowledge-base intake (TB-13) relies on uploaders being trusted | A careless or compromised admin, or a poisoned document, becomes an indirect prompt injection reaching every customer | Intake quarantine, hidden-content checks and traceability, detailed in Stage B |

---

## Stage B: Threat model

Not started.

## Stage C: Controls, requirements and tests

Not started.

## Stage D: Challenge, risk and hand-backs

Not started.

## Sign-off

| | |
|---|---|
| Accountable security engineer | |
| Decision | |
| Date | |
