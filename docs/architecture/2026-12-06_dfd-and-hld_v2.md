# Airon Power: data flow diagrams and high-level design (release one)

> Airon Power is a fictional company created for training. Its customers and people are invented, and all data is simulated.

| | |
|---|---|
| Version | v2, 6 Dec 2026 (supersedes v1, kept for history) |
| Author | Enterprise architect |
| Input | `docs/requirements/requirements.md` (draft v3.1, including decisions D-11 to D-13) |
| Status | **Draft for review. Not signed off.** Secure design has not yet threat-modelled this version. No code or infrastructure is to be built from it until it has. |
| Next | Charlie reviews, decides the open items in section 8, then secure design threat-models the DFDs and HLD, then v3 |

## Change history

| Version | Change |
|---|---|
| v1 | First DFDs and HLD on an all-serverless stack (Lambda, API Gateway, SQS). |
| v2 | Decisions D-11 to D-13 applied: customer and staff APIs on Amazon EKS; readings on Kinesis; live screens on WebSockets instead of polling; AI assistant (Amazon Bedrock) added to the full design with its own trust boundary and a new level 2 DFD; production designed in full with a demo deployment profile; ADRs updated (ADR-01 and ADR-04 superseded, ADR-11 to ADR-20 added); new gaps G4 to G8. |

## Contents

1. Basis: decisions and assumptions used
2. Data entity catalogue
3. Data flow diagrams
4. Trust boundary crossings
5. High-level design
6. Deployment profiles
7. Architecture decision records
8. Gaps and questions for Charlie
9. Traceability
10. Handover to secure design

Diagrams are in `docs/architecture/diagrams/` as editable `.drawio` files (AWS icons; open in draw.io or diagrams.net) with PNG previews generated from the same layout. The previews use simplified icons.

---

## 1. Basis: decisions and assumptions used

The design follows decisions D-01 to D-13. Where an item is still open, the recommended answer from the requirements is used and marked.

| Item | Assumed answer | Where it shows | If the answer changes |
|---|---|---|---|
| D-11 | APIs and chat service on EKS; one platform per workload | HLD; ADR-11 | Agreed |
| D-12 | Production designed and coded in full; only the demo profile is deployed | Section 6; HLD accounts diagram | Agreed |
| D-13 | AI assistant in the full design; build timing open | L1 process 8.0; L2-D; HLD AI zone | If built later, the AI zone is simply not deployed; no other change |
| Q1 MFA | Everyone; staff use passkeys | Two Cognito pools (L2-A) | Customer pool MFA becomes optional |
| Q2 Admin exposure | Staff ALB and admin portal reachable only from approved networks | WAF IP allow-lists | Allow-lists removed |
| Q3 Single operator | Allowed with step-up MFA, confirmation, second-staff alert, rescind | L2-C steps 4.1 to 4.5 | Two-person approval added before 4.4 |
| Q4 Engineer readings | Generator readings only | Staff API role check; DB grants | Feed readings added to the engineer role |
| AS-02, AS-03 | Engineers request, operators publish; under-48 h windows only as urgent and counted as misses | L2-C | Rules removed from 4.3 |
| AS-04 | One site per customer organisation | Site table exists; one-site constraint in the application | Constraint removed; no schema change |
| AS-07 | Raw readings 90 days; aggregates, history and audit 2 years; logs 1 year | Retention jobs, lifecycle rules, Object Lock | Configuration only |
| AS-08 | 24-hour reminder in addition to the 48-hour warning | L2-C step 7.1 | Remove 7.1 |

`docs/architecture/requirements-challenge-log.md` and `docs/security/security-review.md` are referenced by the requirements but are not in the repository.

---

## 2. Data entity catalogue

The tenant key is the column that row-level security (RLS) filters on. Every customer-owned row carries `org_id` from creation (DR-01, SP-10).

| Store | Entity | Owner | Class | Tenant key | Retention |
|---|---|---|---|---|---|
| D1 | organisation, site | Customer | CC | `org_id` | Life of contract |
| D1 | user (customer) | Customer | CC | `org_id` | Until removed |
| D1 | user (staff, organisation Airon) | Airon | AI | `org_id` = Airon | Until removed |
| D1 | invitation | Customer or Airon | CC | `org_id` | 7 days |
| D1 | alert_recipient | Customer | CC | `org_id` | Until removed |
| D1 | service_tier | Airon | AI | not granted to customer roles | Life of contract |
| D2 | generator, feed, supply_link | Airon | AI | feed carries `org_id` via site | Life of asset |
| D2 | maintenance_request | Airon | AI | staff only | 2 years |
| D2 | maintenance_window, outage, outage_update, window_change | Airon | AI; customer sees own view | through affected-org rows | 2 years |
| D2 | window_affected_org, outage_affected_org | Airon | CC | `org_id` | 2 years |
| D3 | feed_reading (raw), feed_reading_hourly | Customer | CC | `org_id` | Raw 90 days; hourly 2 years |
| D4 | generator_reading | Airon | AI | not granted to customer roles | Raw 90 days; hourly 2 years |
| D4 | plant_availability | Airon | SH | not tenant-scoped; no MW columns | 2 years |
| D5 | in_app_message | Airon (about customer) | CC | `org_id` | 2 years |
| D5 | notification (log row) | Airon (about customer) | CC | `org_id` | 1 year |
| D6 | audit_event (Postgres, append-only) and S3 Object Lock copy | Airon | AI | `org_id` recorded, not filtered | 2 years |
| D7 | readings record (Kinesis) | Airon | AI or CC | n/a (transient) | 24 hours |
| D8 | notification queue message (identifiers only) | Airon | AI | n/a (transient) | 4 days maximum |
| D9 | kb_chunk (pgvector) and source document in S3 | Airon (shared) or customer | SH if shared; CC if customer-specific | `org_id` or `shared` | Until document withdrawn |
| D10 | chat_session, chat_message | Customer (or Airon for staff chat) | CC | `org_id` | Proposed 90 days (G6) |
| D11 | live_connection (DynamoDB) | Airon (about customer) | CC | `org_id` | TTL 2 hours |

A customer role reads a window or outage only through a matching `*_affected_org` row for its own `org_id`, and never reads other organisations' link rows. This enforces FR-38 in the data layer. Knowledge-base chunks carry `org_id` metadata; retrieval always filters on the caller's organisation or `shared`.

---

## 3. Data flow diagrams

**Legend (all DFDs).** Grey box: external entity. Rounded blue: process. Store colours follow DR-02: orange Customer confidential (CC), purple Airon internal (AI), green Shared with customers (SH), yellow mixed (separated by row), dashed transient. Red dashed line: trust boundary. Orange line: untrusted input. Labels: `[AUTH]` credentials or tokens, `[CC]`, `[AI]`, `[SH]`.

### 3.1 Level 0: context

![DFD Level 0](diagrams/2026-12-06_dfd-l0-context_v2.png)

Seven external entities: the five user roles, the readings simulator (one-way in), recipients' mail servers, and Amazon Bedrock as a managed AI service in its own boundary.

### 3.2 Level 1: processes, stores and trust boundaries

![DFD Level 1](diagrams/2026-12-06_dfd-l1-platform_v2.png)

| Process | Does | Runs on | Main requirements |
|---|---|---|---|
| 1.0 Customer identity | Sign-in, MFA, password reset, invitations; token claims from D1 | Cognito, Lambda | FR-01, FR-02, FR-34, FR-35, SR-04, SR-07, SR-08 |
| 2.0 Customer API | Every customer read and write; organisation and role from token only | EKS | FR-04, FR-08–FR-10, FR-17, FR-18, FR-20, FR-26, FR-29, SR-01, SR-02, SR-14 |
| 3.0 Staff identity | Staff sign-in with passkeys; separate pool | Cognito | FR-01, SR-05 |
| 4.0 Staff API | Readings, topology, requests, publish, declare, notification log, audit search, administration, knowledge-base documents | EKS | FR-06, FR-07, FR-11, FR-14–FR-16, FR-19, FR-28, FR-31–FR-33, SR-09, SR-11, SR-13 |
| 5.0 Readings ingestion | Validate, store, compute availability, trigger live pushes | Kinesis, Lambda | FR-13, SR-03, SR-20, NFR-21 |
| 6.0 Notification service | Per-organisation, per-recipient email and in-app messages; delivery status | SQS, Lambda, SES, SNS | FR-22–FR-25, FR-27, FR-36, SR-15, SR-16 |
| 7.0 Scheduled jobs | 24-hour reminders, warned-ahead calculation, retention deletes | EventBridge Scheduler, Lambda | FR-24, FR-32, NFR-10 |
| 8.0 Chat service | AI assistant: guardrails, filtered retrieval, read-only tools, model call | EKS, Bedrock | D-13, SP-10, DR-01 |
| 9.0 Live update service | WebSocket connections bound to the token's organisation; pushes own-organisation updates | API Gateway WebSockets, Lambda, DynamoDB | FR-12, NFR-02, SR-10 |

### 3.3 Level 2-A: customer request authorisation and separation

![DFD Level 2-A](diagrams/2026-12-06_dfd-l2a-authorisation_v2.png)

Separation is enforced in two layers (SP-02):

1. **API layer.** The customer-api pod accepts only customer-pool tokens. The handler takes `org_id` and role from verified claims, ignores any organisation or role in the path or body, and checks the role–permission matrix at object level.
2. **Data layer.** Each transaction runs `SET LOCAL app.org_id = <claim>` under the `customer_app` role, connecting with IAM database authentication through EKS Pod Identity. RLS policies on every CC table return only rows where `org_id = app.org_id`; with no organisation context, a query returns nothing. `customer_app` has no grant on generator readings, topology, service tier or the audit log.

Revocation (FR-05, SR-06): every request checks that the user is active and that the token was issued after `sessions_valid_after`. Removing or deactivating a user, or a password change, updates that timestamp and calls Cognito global sign-out. The same token-only rule applies when the live update service binds a WebSocket connection and when the chat service scopes retrieval and tools.

### 3.4 Level 2-B: readings ingestion, availability and live supply view

![DFD Level 2-B](diagrams/2026-12-06_dfd-l2b-readings_v2.png)

- **One-way conduit (SP-04, SR-20).** A Kinesis stream that accepts `PutRecords` only from the simulator role. No platform role has any permission in the plant zone.
- **Availability (D-07, SR-03).** Calculated from generator status and nameplate capacity only, so it cannot move when a customer's load moves.
- **Live channels (SR-10).** The client never names a channel. The live update service binds each connection to `org_id` from the token at connect time and pushes only that organisation's data.

### 3.5 Level 2-C: publish window or declare outage, and notification fan-out

![DFD Level 2-C](diagrams/2026-12-06_dfd-l2c-publish-notify_v2.png)

The flow is unchanged from v1. The staff API now runs on EKS. Step-up authentication, the transactional outbox, per-organisation and per-recipient message building, and the delivered-not-sent definition of "warned" (D-08) all stand.

### 3.6 Level 2-D: AI assistant, from question to answer

![DFD Level 2-D](diagrams/2026-12-06_dfd-l2d-ai-assistant_v2.png)

| Step | Control | OWASP LLM Top 10 risk addressed |
|---|---|---|
| 8.2 | Organisation and role from the verified token, never from the prompt | Prompt injection (scope can't be changed by the prompt) |
| 8.3 | Bedrock Guardrails screen the prompt (prompt attacks, PII, denied topics) | Prompt injection, sensitive information disclosure |
| 8.4 | Knowledge-base retrieval filtered server-side to the caller's organisation or `shared` | Sensitive information disclosure; vector and embedding weaknesses |
| 8.5 | Tools are read-only calls to the customer API with the user's own token | Excessive agency |
| 8.6 | Foundation model in eu-west-2 only; no cross-region inference profiles | Supply chain; data residency (NFR-09) |
| 8.7 | Guardrails screen the answer; answers naming other customers are blocked (SR-13) | Improper output handling, sensitive information disclosure |
| 8.8 and 8.9 | History stored under RLS; refusals logged and repeated attempts alerted; per-user rate and token limits | Unbounded consumption; monitoring (NFR-24) |

The staff assistant follows the same path through the staff ALB and staff pool. Its tools call the staff API with the staff member's token and role.

---

## 4. Trust boundary crossings

| ID | Flow | From → to | Boundary | Data | Control |
|---|---|---|---|---|---|
| TB-01 | Sign-in, MFA | Customer device → customer pool | Internet → AWS | AUTH | Cognito, MFA, rate limits |
| TB-02 | API and chat requests | Customer device → customer ALB | Internet → AWS | AUTH, CC | WAF, JWT validation in the pod, RLS |
| TB-03 | Live updates | Customer device → WebSocket API | Internet → AWS | AUTH, CC, SH | Token verified on connect; connection bound to organisation |
| TB-04 | Static site | Customer device → CloudFront | Internet → AWS edge | none | Private S3 with origin access control; CSP and security headers |
| TB-05 | Staff sign-in and API | Staff network → staff pool, staff ALB | Approved network → AWS | AUTH, AI, CC | Passkeys; WAF IP allow-list; step-up |
| TB-06 | Readings | Plant zone → Kinesis | Plant → AWS app tier | AI, CC | IAM-signed records from the simulator role only; validation |
| TB-07 | Email out | SES → recipients' mail servers | AWS → third party | CC | One recipient per message; TLS; DKIM, SPF, DMARC reject |
| TB-08 | Delivery events | Mail servers → SES → SNS | Third party → AWS | delivery metadata | SES event destination; topic policy |
| TB-09 | Data access | Pods and Lambdas → Aurora | App tier → data tier | CC, AI, SH | IAM database authentication, role per service, RLS, TLS |
| TB-10 | Audit copy | Production account → log-archive bucket | Account → account | AI | PutObject only; Object Lock compliance mode |
| TB-11 | Model calls | Chat pod → Bedrock (PrivateLink) | App tier → managed AI service | CC (own organisation only) | VPC endpoint; in-region model; Guardrails in and out; output treated as untrusted |
| TB-12 | Knowledge-base retrieval | Bedrock Knowledge Bases ↔ Aurora pgvector | Managed AI service → data tier | SH, CC | Metadata filter on `org_id`; least-privilege KB service role |
| TB-13 | Document ingestion | S3 documents → Knowledge Bases | Data → managed AI service | SH, CC | Only Airon admins upload; documents tagged with `org_id` or `shared` at upload |

---

## 5. High-level design

### 5.1 Production runtime

![HLD runtime](diagrams/2026-12-06_hld-runtime_v2.png)

### 5.2 Accounts, access and delivery

![HLD accounts and delivery](diagrams/2026-12-06_hld-accounts-delivery_v2.png)

### 5.3 Component catalogue

| Component | AWS service | Responsibility | Requirements |
|---|---|---|---|
| Customer website hosting | Private S3 + CloudFront (origin access control) | Static SPA; no data cached | FR-01, NFR-05, NFR-13, SR-12 |
| Admin portal hosting | Private S3 + CloudFront, separate hostname; WAF (global) IP allow-list | Static SPA for staff | FR-01, SP-05, SR-05 |
| DNS | Route 53 | Separate hostnames for customer site, admin portal, customer API, staff API, WebSocket API | SP-05 |
| Customer identity | Cognito user pool (customer) | Sign-in, MFA, invitations, password reset | FR-01, FR-34, FR-35, SR-04, SR-07, SR-08 |
| Staff identity | Cognito user pool (staff), passkeys | Phishing-resistant sign-in | FR-01, SR-05 (G3) |
| Pre-token Lambda | Lambda | Adds `org_id` and role from D1; denies inactive users | SP-01, SR-01, FR-05 |
| Network | VPC across 3 AZs: public (ALBs, NAT), private (EKS nodes, VPC endpoints), isolated (Aurora, no route out) | Segmentation by tier | SR-23, SR-28 |
| Customer ingress | ALB + AWS WAF (managed rules, rate limits) | HTTPS to customer-api and chat pods | SR-19 |
| Staff ingress | Separate ALB + AWS WAF with IP allow-list | HTTPS to staff-api pods | SR-05, SP-05 |
| Container platform | Amazon EKS: managed node groups, EKS Pod Identity, VPC CNI network policies, namespaces `customer-api`, `staff-api`, `chat` | Long-running services with pod-level IAM and default-deny networking | D-11, SP-02, SR-02, SR-23 |
| Customer API | Pods in `customer-api` | All customer operations; CSV export with formula escaping | FR-04, FR-08–FR-10, FR-17, FR-18, FR-20, FR-26, FR-29, SR-14, SR-22 |
| Staff API | Pods in `staff-api` | All staff operations; step-up; free-text name check; outbox; knowledge-base document upload | FR-06, FR-07, FR-11, FR-14–FR-16, FR-19, FR-28, FR-31–FR-33, FR-37, SR-09, SR-11, SR-13, SR-21 |
| Chat service | Pods in `chat` | AI assistant orchestration: guardrails, retrieval, tools, model calls | D-13 |
| Image registry | Amazon ECR, Inspector scanning; admission policy admits only signed images | Supply-chain control | SR-25, SR-26 |
| Live updates | API Gateway WebSocket API, connect and push Lambdas, DynamoDB connection table | Push own-organisation updates | FR-12, NFR-02, SR-10 |
| Readings | Kinesis Data Streams (provisioned, one shard), ingest Lambda | Validate, store, availability, trigger pushes | FR-13, SR-20, NFR-21 |
| Simulator | Lambda + EventBridge schedule, own IAM role | Simulated readings with faults and drops | FR-13, NFR-18 |
| Notifications | SQS (+ DLQ), fan-out Lambda, SES, SNS, delivery-status Lambda | Per-recipient email and in-app; D-08 delivery status | FR-22–FR-28, FR-36, SR-15, SR-16 |
| Scheduled jobs | EventBridge Scheduler + Lambda | Reminders, warned-ahead report, retention, organisation deletion | FR-24, FR-32, NFR-10, NFR-27 |
| Database | Aurora PostgreSQL (writer + reader in production), RLS, pgvector, KMS | D1–D6, D9, D10 | DR-01–DR-03, SP-02, NFR-11, SR-28 |
| AI services | Amazon Bedrock: foundation model (in-region), Guardrails, Knowledge Bases (vector store: Aurora pgvector); S3 bucket for source documents | Model, safety screening, filtered retrieval | D-13 (G4, G7) |
| Private connectivity | VPC endpoints: Bedrock runtime, Bedrock agent runtime, ECR, STS, KMS, Secrets Manager, S3 | AWS calls without the internet | SR-23 |
| Audit copy | S3 Object Lock (compliance, 2 years) in the log-archive account | Immutable audit copy | SR-18, SP-09, NFR-08 |
| Backups | Aurora point-in-time recovery + AWS Backup (35 days) | Recovery point and time | NFR-11, NFR-27 |
| Keys and secrets | KMS (keys per data class), Secrets Manager | Encryption at rest, secrets | SP-08, SR-23, SR-28 |
| Detection and operations | CloudWatch (Container Insights), CloudTrail, GuardDuty (with EKS protection), Security Hub (CIS), AWS Config, Inspector | Health, error and delivery rates; detections; drift | NFR-16, NFR-24, SR-23, SR-27 |
| Delivery | GitHub Actions with OIDC per account; Terraform; Checkov and kube-linter; Syft SBOM; image signing | Gated build and deploy; no long-lived credentials | SR-24–SR-27, NFR-19, SP-11, SP-12 |

### 5.4 Numbered flows on the runtime diagram

| # | Flow |
|---|---|
| 1 | Customer browser loads the static website from CloudFront |
| 2 | Customer signs in to the customer pool with MFA |
| 3 | Customer API and chat requests: WAF and customer ALB to the customer-api and chat pods |
| 4 | Customer browser opens a WebSocket to the live update API |
| 5 | Staff browser loads the admin portal (global WAF IP allow-list) |
| 6 | Staff sign in to the staff pool with a passkey |
| 7 | Staff API requests: WAF (IP allow-list) and staff ALB to the staff-api pods |
| 8 | Pods connect to Aurora with IAM database authentication over TLS, each with its own role |
| 9 | Chat pods call Bedrock through a VPC endpoint (PrivateLink) |
| 10 | Simulator sends readings to Kinesis; the ingest Lambda stores them and triggers live pushes |
| 11 | Staff API outbox events go to SQS, then to the fan-out Lambda |
| 12 | SES delivers email to recipients' mail servers over TLS; delivery events return through SNS |
| 13 | Audit copy is written to the Object Lock bucket in the log-archive account |

### 5.5 Network

- Three tiers of subnet in each AZ: public (ALBs, NAT gateways), private (EKS nodes, VPC endpoints) and isolated (Aurora, with no route to the internet).
- Pods reach AWS services through VPC endpoints; the NAT gateway is only for outbound calls with no endpoint.
- Lambdas that touch the database (ingest, notifications, jobs) use the Aurora Data API with IAM, so they run outside the VPC (ADR-03, now limited to Lambdas).
- All APIs are regional endpoints in eu-west-2. CloudFront serves static files only; API responses are not cached.
- Kubernetes network policies deny traffic between namespaces by default. The chat namespace can reach only the customer and staff APIs (for tools) and the Bedrock endpoints.

### 5.6 Non-functional requirements to components

| NFR | Met by |
|---|---|
| NFR-01 99.5% (production) | Multi-AZ EKS node groups and ALBs; Aurora writer and reader in different AZs; managed regional services |
| NFR-02 freshness | 10-second readings; WebSocket push on change; staleness flag from the last-reading time |
| NFR-03 warned-ahead | Outbox, SQS retries, DLQ alarm; delivery status from SES events |
| NFR-04 notify within 2 minutes | Asynchronous fan-out; SES quota sized for 5,000 users |
| NFR-05 pages within 2 s | Static SPA on CloudFront; always-on pods (no cold starts) |
| NFR-06 scale | Horizontal pod autoscaling; Aurora sizing; Kinesis shards; no per-tenant infrastructure |
| NFR-07 zero cross-customer exposure | Two-layer separation (L2-A); per-recipient notifications; server-bound live channels; filtered retrieval and scoped tools for the assistant |
| NFR-08 audit | Append-only table with hash chain and an Object Lock copy |
| NFR-09 UK residency | eu-west-2 only for data and processing; in-region Bedrock model, no cross-region inference (G4); SCP region lock (G2) |
| NFR-10, NFR-26, NFR-27 retention and deletion | Partition drops, stream and queue retention, S3 lifecycle, DynamoDB TTL, organisation deletion job (G1) |
| NFR-11 RPO 1 h, RTO 4 h (production) | Aurora point-in-time recovery; restore runbook; Terraform rebuild |
| NFR-12, NFR-13, NFR-15 | Front-end standards; tested in EP-10 |
| NFR-14 time | UTC storage; Europe/London display; 48-hour rule in UTC |
| NFR-16 observability | CloudWatch with Container Insights: health, error rate, notification delivery rate |
| NFR-17, NFR-20 cost | Production defined, not deployed; demo profile created on demand with a budget alert (section 6). Reworded in requirements v4 (G8) |
| NFR-18 simulated data | Simulator; seed data review |
| NFR-19, SR-27 rebuild and drift | Terraform for everything; demo rebuilt for every demonstration; scheduled plan; AWS Config |
| NFR-21 volume | One provisioned Kinesis shard covers 220 streams at one record every 10 s |
| NFR-23 vulnerabilities | Inspector on ECR images; dependency scanning in the pipeline |
| NFR-24 security monitoring | Alarms on refused cross-organisation access, export volume, mass notifications, repeated assistant refusals; GuardDuty EKS protection |
| NFR-28 security testing | Separation, authorisation-matrix, inference and assistant red-team tests in the pipeline; independent test before any production go-live |

### 5.7 Technology standards (release one)

| Area | Approved |
|---|---|
| Region | eu-west-2 for all data, compute and AI; us-east-1 only for CloudFront certificates and global WAF configuration |
| Infrastructure as code | Terraform modules with per-environment settings (`production.tfvars`, `demo.tfvars`); state in S3 per account |
| Containers | Amazon EKS (current standard-support Kubernetes version), managed node groups, EKS Pod Identity, VPC CNI network policies; images in ECR, signed |
| Serverless | AWS Lambda for event-driven work, one IAM role per function |
| Data | Aurora PostgreSQL with RLS and pgvector; DynamoDB for live connections |
| Streaming and messaging | Kinesis Data Streams; SQS with DLQs; EventBridge Scheduler; SNS for SES events |
| Identity | Amazon Cognito, two user pools |
| AI | Amazon Bedrock (in-region model, Guardrails, Knowledge Bases) |
| CI/CD | GitHub Actions with OIDC; gitleaks, Semgrep, dependency audit, Checkov, kube-linter, Syft SBOM, image signing |

Application languages and frameworks are a build decision for the product owner and builders, within these standards.

---

## 6. Deployment profiles

One codebase and one set of Terraform modules. Profiles differ only in settings files. **Security controls are identical in every profile.**

| Setting | Production (`production.tfvars`) | Demo (`demo.tfvars`) | Why demo differs | Risk accepted in demo |
|---|---|---|---|---|
| Status | Defined in code; not deployed | Deployed on demand for demonstrations, then destroyed | D-12 | None: no real users or data |
| AWS accounts | Management, log-archive, production | One account; Object Lock audit bucket in the same account | Cost and set-up time | Audit copy shares an account (Object Lock compliance mode still prevents deletion) |
| Availability zones | 3 | 2 (the minimum EKS and Aurora accept) | Cost | No AZ-failure tolerance target |
| NAT gateways | One per AZ | One | Cost | Single point of egress failure |
| EKS nodes | Managed node groups across 3 AZs, autoscaling | One small node group, 2 nodes | Cost | Lower capacity |
| Aurora | Writer + reader | Writer only, minimum capacity | Cost | Longer failover |
| Kinesis | Provisioned shards sized to load | One shard | Volume | None at demo volume |
| SES | Production access, warmed domain | Sandbox; verified recipient addresses only | Set-up time | Can only email verified addresses |
| Bedrock | In-region model, Guardrails, Knowledge Bases | Same | n/a | None |
| WAF, MFA, RLS, network policies, encryption, logging, GuardDuty, Security Hub | On | On | Never differs | None |

**Demo operation.** Create about two hours before a demonstration and run the smoke test; destroy afterwards. Keep a budget alert on the demo account. Indicative running cost is a few pounds per day; confirm with the AWS Pricing Calculator before the first deployment.

---

## 7. Architecture decision records

| ADR | Decision | Options considered | Why | Consequences | Requirements |
|---|---|---|---|---|---|
| ADR-01 | **Superseded by ADR-11.** All-serverless compute | | | | |
| ADR-02 | Aurora PostgreSQL with RLS as the second separation layer | DynamoDB partition isolation; schema or database per tenant | "No organisation context, no rows" enforced in the database | Every transaction sets `app.org_id`; RLS policies need their own tests | SP-02, SR-02, NFR-07 |
| ADR-03 | Aurora Data API for **Lambdas only** | Lambdas in the VPC with RDS Proxy | Event-driven functions stay out of the VPC; IAM authentication | Spike to confirm RLS session settings inside Data API transactions | SR-23 |
| ADR-04 | **Superseded by ADR-12.** Polling every 15 s | | | | |
| ADR-05 | Two Cognito pools, two ingresses, two hostnames | One pool with groups | A customer token is never valid on staff endpoints; different MFA policies | Two sets of configuration | FR-01, SP-05, SR-05 |
| ADR-06 | Audit: append-only Postgres table plus hash-chained S3 Object Lock copy in the log-archive account | Postgres only | Search for FR-31; immutability operators can't override | Two writes per event; reconciliation job | FR-30, FR-31, SR-17, SR-18, SP-09 |
| ADR-07 | SES per-recipient sends; delivery status from SES events | Third-party email provider | Stays in eu-west-2; event data gives "delivered" | Leave the SES sandbox and warm the domain before any production use | FR-22–FR-27, SR-15, SR-16, D-08 |
| ADR-08 | Simulator in its own role; stream as the only conduit | Simulator writing directly to the database | Mirrors a real plant zone and conduit | Simulator moves to its own account if real plant integration comes | FR-13, SP-04, SR-20 |
| ADR-09 | CloudFront for static assets only; regional APIs | All traffic through CloudFront | Keeps customer data off non-UK edge locations | Certificates and global WAF in us-east-1 (configuration only) | NFR-09 |
| ADR-10 | Terraform + GitHub Actions with OIDC per account | CDK; long-lived keys | Matches the repo; no long-lived credentials | Apply roles limited to approved jobs | SR-23–SR-27, SP-11, SP-12 |
| ADR-11 | Customer API, staff API and chat service on **Amazon EKS** | ECS on Fargate; Lambda | Long-running services; pod-level IAM (Pod Identity) and default-deny network policies; no cold starts; common in customer estates | Cluster to run and upgrade within standard support; higher base cost (production not deployed; demo on demand) | D-11, NFR-05, SR-23 |
| ADR-12 | **WebSockets** (API Gateway) for live screens | Polling; AppSync | Live push; server-bound channels per organisation | Connection management in DynamoDB; SR-10 tests required | FR-12, NFR-02, SR-10 |
| ADR-13 | **Kinesis Data Streams** for readings | SQS | Ordered, replayable stream that fits telemetry; one shard covers 220 streams | Shard monitoring; 24-hour retention | FR-13, NFR-21 |
| ADR-14 | Chat orchestration in **our own service**, not Bedrock Agents | Bedrock Agents with action groups | Tool authorisation stays in our code with the user's token; easier to test | We maintain the orchestration logic | D-13, SR-01, SR-02 |
| ADR-15 | Bedrock Knowledge Bases with **Aurora pgvector** as the vector store | OpenSearch Serverless; separate vector database | Reuses Aurora (encryption, backups, residency); metadata filtering on `org_id` | Confirm support and filtering behaviour (G7) | D-13, DR-01, SP-10 |
| ADR-16 | **In-region foundation model only**; no cross-region inference profiles | EU cross-region inference | UK residency (NFR-09) | Model choice limited to what eu-west-2 offers (G4) | NFR-09 |
| ADR-17 | **Separate ALBs** for customer and staff traffic | One ALB with host rules | Separate exposure, separate WAF policies, IP allow-list only on staff | Two load balancers | SP-05, SR-05 |
| ADR-18 | **Deployment profiles**: production defined, demo deployed | Two always-on environments | Production-grade design without running cost | Production targets are designed, not operated; documented in section 6 | D-12 |
| ADR-19 | **IAM database authentication** from pods via EKS Pod Identity | Database passwords in Secrets Manager | No long-lived database credentials; role per service | Token refresh handled in the connection pool | SP-08, SR-23 |
| ADR-20 | **Signed images only**: admission policy admits images signed by the pipeline | Trust any image in ECR | Supply-chain integrity | Signing key management in the pipeline | SR-26 |

---

## 8. Gaps and questions for Charlie

G1, G2, G5 and G6 need a decision. The others are design spikes I'll close.

| ID | Gap | Recommendation | Decision needed |
|---|---|---|---|
| G1 | **Deletion versus immutable audit.** Full deletion on request (NFR-10, NFR-27) conflicts with an audit log that can't be deleted for 2 years (SR-18). | Audit entries hold identifiers only, never names, emails or free text. On deletion the identifier-to-name mapping is removed. Add as DR-04. | Yes |
| G2 | **Residency exception.** CloudFront certificates and global WAF rules must be configured in us-east-1. | Accept as a documented exception: configuration and static assets only. | Yes |
| G3 | **Passkey-only staff sign-in in Cognito** to be confirmed (SR-05). | Spike; fallback is federating the staff pool from an identity provider that enforces FIDO2. | No |
| G4 | **Bedrock model availability in eu-west-2.** Some models are offered in the UK only through cross-region inference, which would send prompts outside the UK. | Choose a foundation model and an embeddings model that run in eu-west-2; block cross-region inference profiles with IAM and an SCP. Spike before the build. | No (spike) |
| G5 | **Chatbot build timing** (D-13): designed now; build in release one or later? | Build after the core release-one flows (supply, maintenance, outages, notifications) work and pass separation tests. | Yes |
| G6 | **Chat history retention** isn't covered by AS-07. | 90 days, then deleted; only metadata goes to the audit log. | Yes |
| G7 | **Aurora pgvector as the Knowledge Bases vector store**, with metadata filtering, to be confirmed. | Spike; fallback is retrieving from pgvector directly in the chat service with an `org_id` predicate under RLS. | No (spike) |
| G8 | **Requirements wording.** D-10, NFR-01, NFR-11, NFR-17 and NFR-20 describe always-on environments; AI security requirements are still to come from the threat model. | Product owner updates them in requirements v4 after the threat model. | No |

---

## 9. Traceability

Every requirement and decision appears on at least one artefact. Every component in 5.3 lists the requirements it serves.

| Requirements | Where covered |
|---|---|
| D-01, D-02 | Scope of all diagrams; no partner API or SMS components. The chatbot is designed (D-13); build timing is G5 |
| D-03, FR-02, FR-03 | D1 entities; L2-A handler and RLS; role checks in the APIs |
| D-04, NFR-09 | Region, SCPs, ADR-09, ADR-16; gaps G2 and G4 |
| D-05, NFR-07, SR-01–SR-03 | L2-A; L2-B inference guard; L2-D retrieval filter; ADR-02 |
| D-06, D-08, NFR-03, FR-32 | L2-C; scheduled jobs; delivery status |
| D-07, FR-09 | L2-B availability; D4 has no MW columns for customers |
| D-09, FR-33, DR-03, SR-21 | D2 topology; L2-C step 4.2; staff API |
| D-10, D-12, NFR-17, NFR-20 | Section 6 deployment profiles; ADR-18; G8 |
| D-11 | EKS in HLD and component catalogue; ADR-11, ADR-17, ADR-19, ADR-20 |
| D-13 | L1 process 8.0; L2-D; AI zone in HLD; ADR-14 to ADR-16; TB-11 to TB-13 |
| FR-01, FR-34, FR-35, SR-04–SR-08 | L1 1.0 and 3.0; L2-A; Cognito pools; ADR-05; G3 |
| FR-04–FR-07, SR-09 | Customer and staff APIs; revocation (3.3) |
| FR-08, FR-10–FR-13, NFR-02, NFR-21, SR-10, SR-20 | L2-B; ADR-12, ADR-13, ADR-08 |
| FR-14–FR-21, FR-38, SR-11–SR-13 | L2-C; affected-organisation rows (section 2) |
| FR-22–FR-28, FR-36, SR-15, SR-16, NFR-04 | L2-C; SQS, SES, SNS; ADR-07 |
| FR-29, SR-14, SR-19 | Customer API; WAF rate limits |
| FR-30, FR-31, SR-17, SR-18, NFR-08, SP-09 | D6; ADR-06; log-archive account |
| FR-37 | Service tier on organisation; staff API |
| DR-01, DR-02, SP-10 | Section 2; knowledge-base `org_id` metadata |
| NFR-01, NFR-05, NFR-06, NFR-10–NFR-16, NFR-18, NFR-19, NFR-22–NFR-28 | NFR map (5.6) |
| SR-22 | L2-A step 2.5 |
| SR-23–SR-28, SP-08, SP-11, SP-12 | HLD accounts and delivery; ADR-10, ADR-19, ADR-20 |
| SP-04 | L2-B one-way rule; ADR-08 |
| SP-05 | Separate hostnames, pools and ALBs; ADR-05, ADR-17 |
| SP-06 | Step-up and audit in L2-C |
| SP-07 | SES domain authentication; in-app record in D5 |

---

## 10. Handover to secure design

Threat-model in this order:

1. **L2-D AI assistant**: prompt injection, retrieval filtering, tool authorisation, output handling, model residency, abuse and cost (OWASP LLM Top 10, MITRE ATLAS).
2. **L2-A separation path**: token claims, RLS session setting, IAM database authentication, error handling; the same rule for WebSocket binding and chat scoping.
3. **L2-C publish and notify**: step-up, affected-organisation confirmation, free-text name check, per-recipient email, rescind, SES domain security.
4. **L2-B readings**: stream policy, validation, availability inference, live channel binding.
5. **EKS platform**: Pod Identity scoping, network policies, admission control, node and image hardening.
6. **Boundary crossings TB-01 to TB-13** (section 4), then accounts and pipeline (OIDC trust, image signing, break-glass).

This design does not claim security sign-off. v3 follows the threat model and the decisions on G1, G2, G5 and G6.
