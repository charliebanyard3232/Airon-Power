# Airon Power — Data flow diagrams and high-level design (release one)

> **Fictional company for training purposes.** Airon Power, its customers, partners and people are invented. All data is simulated.

| | |
|---|---|
| Version | v1, 6 Dec 2026. **Superseded by [v2](2026-12-06_dfd-and-hld_v2.md)**; kept for history. |
| Author | Enterprise architect |
| Input | `docs/requirements/requirements.md` (draft v3, 22 Nov 2026) |
| Status | **Draft for review. Not signed off.** Secure design has not threat-modelled this yet. No code or infrastructure is to be built from it. |
| Next | Charlie reviews → decisions on section 1 and section 7 → Secure design threat-models these DFDs and the HLD → v2 |

## Contents

1. Basis: decisions and assumptions used
2. Data entity catalogue
3. Data flow diagrams (L0, L1, L2-A, L2-B, L2-C)
4. Trust boundary crossings (for Secure design)
5. High-level design
6. Architecture decision records
7. Gaps and questions for Charlie
8. Traceability
9. Handover to Secure design

Diagrams are in `docs/architecture/diagrams/`. Each has an editable `.drawio` file (AWS icons, open in draw.io or diagrams.net) and a `.png` preview generated from the same layout. The PNG uses simplified icons.

---

## 1. Basis: decisions and assumptions used

The design follows agreed decisions D-01 to D-10. Where an item is still open, it uses the **recommended answer** from the requirements document. Each is marked below with what would change if the answer is different.

| Item | Assumed answer | Where it shows in the design | If the answer changes |
|---|---|---|---|
| Q1 MFA | Everyone. Staff: passkeys or security keys. Customers: authenticator app or passkeys. | Two Cognito pools with different MFA policies (L2-A, HLD) | Customer pool MFA becomes optional; SR-04 is reworded |
| Q2 Admin exposure | Production admin portal and staff API reachable only from approved networks, plus MFA | WAF IP allow-list on the admin CloudFront distribution and the staff API (HLD ④ ⑥) | Allow-list removed; risk moves entirely to identity |
| Q3 Single operator | Yes, with step-up MFA, confirmed affected list, second-staff alert and rescind | Steps 4.1–4.5 (L2-C) | Two-person approval step added before 4.4 |
| Q4 Engineer readings | Engineers see generator readings only | Staff API role check; DB grant (L2-B) | Feed readings added to the engineer role |
| AS-02 | Engineers request; operators review and publish | Maintenance request entity and status (D2) | Request step removed |
| AS-03 | Under-48 h windows only as "urgent" with a reason; they count as misses | Step 4.3 (L2-C); warned-ahead job | Rule removed from 4.3 |
| AS-04 | One site per customer organisation | Site table exists; application allows one per org | Remove the one-site constraint; no schema change |
| AS-07 | Raw readings 90 days; aggregates, history, audit 2 years; notification and app logs 1 year | Partition drops, S3 lifecycle, Object Lock retention, log retention | Configuration values only |
| AS-08 | 24 h reminder, in addition to the 48 h warning | EventBridge Scheduler one-off schedule per window (L2-C 7.1) | Remove 7.1 |

`docs/architecture/requirements-challenge-log.md` and `docs/security/security-review.md` are referenced by the requirements but **not in the repository**. This design relies on the requirements as merged into v3.

---

## 2. Data entity catalogue

Tenant key = the column that row-level security (RLS) filters on. Every customer-owned row carries `org_id` from creation (DR-01, SP-10).

| Store | Entity | Owner | Class | Tenant key | Retention |
|---|---|---|---|---|---|
| D1 | organisation | Customer | CC | `id` (= org_id) | Life of contract |
| D1 | site | Customer | CC | `org_id` | Life of contract |
| D1 | user (customer) | Customer | CC | `org_id` | Until removed |
| D1 | user (staff, org = Airon) | Airon | AI | `org_id` = Airon | Until removed |
| D1 | invitation | Customer / Airon | CC | `org_id` | 7 days, then expired |
| D1 | alert_recipient | Customer | CC | `org_id` | Until removed |
| D1 | service_tier (on organisation) | Airon | AI | not exposed to customer role | Life of contract |
| D2 | generator, feed, supply_link (topology) | Airon | AI | feed carries `org_id` via site | Life of asset |
| D2 | maintenance_request | Airon | AI | none (staff only) | 2 years |
| D2 | maintenance_window, outage, outage_update, window_change | Airon | AI; customer sees own view | none on the parent row | 2 years |
| D2 | window_affected_org, outage_affected_org | Airon | CC (the link reveals who is affected) | `org_id` | 2 years |
| D3 | feed_reading (raw), feed_reading_hourly | Customer | CC | `org_id` | Raw 90 days; hourly 2 years |
| D4 | generator_reading | Airon | AI | not granted to customer role | Raw 90 days; hourly 2 years |
| D4 | plant_availability (snapshot) | Airon | SH | not tenant-scoped; no MW columns | 2 years |
| D5 | in_app_message | Airon (about customer) | CC | `org_id` | 2 years (history) |
| D5 | notification (log row: recipient, channel, sent, status) | Airon (about customer) | CC | `org_id` | 1 year |
| D6 | audit_event (Postgres, append-only) + S3 Object Lock copy | Airon | AI | `org_id` recorded, not filtered | 2 years |
| D7 | readings queue message | Airon | AI / CC | n/a (transient) | 4 days max (SQS) |
| D8 | notification queue message (IDs only, no customer data) | Airon | AI | n/a (transient) | 4 days max (SQS) |

How customers see a window or outage: the customer role can read a window or outage row **only through** a matching `*_affected_org` row for its own `org_id`. It can never read other orgs' link rows. This enforces FR-38 in the data layer.

---

## 3. Data flow diagrams

### Legend (all DFDs)

- Grey box: external entity. Rounded blue: process. Store colours follow DR-02: orange = Customer confidential (CC), purple = Airon internal (AI), green = Shared with customers (SH), yellow = mixed (separated by row), dashed = transient.
- Red dashed line: trust boundary. Orange line: untrusted input.
- Flow labels carry data and classification: `[AUTH]` credentials or tokens, `[CC]`, `[AI]`, `[SH]`.

### 3.1 Level 0: context

![DFD Level 0](diagrams/2026-12-06_dfd-l0-context_v1.png)

Six external entities: the five user roles, the readings simulator (one-way in) and recipients' mail servers (out, plus delivery events back).

### 3.2 Level 1: processes, stores and trust boundaries

![DFD Level 1](diagrams/2026-12-06_dfd-l1-platform_v1.png)

| Process | Does | Main requirements |
|---|---|---|
| 1.0 Customer identity | Customer sign-in, MFA, password reset, invitations; token claims from D1 | FR-01, FR-02, FR-34, FR-35, SR-04, SR-07, SR-08 |
| 2.0 Customer API | Every customer read and write; org and role from token only | FR-04, FR-08–FR-10, FR-12, FR-17, FR-18, FR-20, FR-26, FR-29, SR-01, SR-02, SR-14 |
| 3.0 Staff identity | Staff sign-in with passkeys; separate pool | FR-01, SR-05 |
| 4.0 Staff API | Readings, topology, requests, publish, declare, notification log, audit search, admin | FR-06, FR-07, FR-11, FR-14–FR-16, FR-19, FR-28, FR-31–FR-33, SR-09, SR-11, SR-13 |
| 5.0 Readings ingestion | Validate, store, compute availability | FR-13, SR-03, SR-20, NFR-21 |
| 6.0 Notification service | Per-org, per-recipient email and in-app; delivery status | FR-22–FR-25, FR-27, FR-36, SR-15, SR-16 |
| 7.0 Scheduled jobs | 24 h reminders, warned-ahead calculation, retention deletes | FR-24, FR-32, NFR-10 |

### 3.3 Level 2-A: customer request authorisation and separation

![DFD Level 2-A](diagrams/2026-12-06_dfd-l2a-authorisation_v1.png)

There are two separation layers (SP-02):
1. **API layer:** the authoriser accepts only customer-pool tokens. The handler takes `org_id` and role from verified claims, ignores any org or role in the path or body, and checks the role–permission matrix at object level.
2. **Data layer:** every transaction runs `SET LOCAL app.org_id = <claim>` under DB role `customer_app`. RLS policies on every CC table return only rows where `org_id = app.org_id`. With no org context, a query returns nothing (SR-02 acceptance test). `customer_app` has no grant on generator readings, topology, service tier or the audit log.

Immediate revocation (FR-05, SR-06): each request checks `user.status = active` and that the token was issued after `sessions_valid_after`. Removing a user, deactivating them or changing their password sets that timestamp and calls Cognito global sign-out.

### 3.4 Level 2-B: readings ingestion, availability and live supply view

![DFD Level 2-B](diagrams/2026-12-06_dfd-l2b-readings_v1.png)

- One-way conduit (SP-04, SR-20): an SQS queue whose resource policy allows `SendMessage` only from the simulator role. No platform role has any permission in the plant zone.
- Availability (D-07, SR-03) = generators running and % of nameplate capacity available. It comes from generator status only, so it cannot move when a customer's load moves.
- Live updates (FR-12): the browser polls every 15 seconds. That meets the 60-second freshness target (NFR-02) and reuses the API's authorisation (see ADR-04).

### 3.5 Level 2-C: publish window / declare outage and notification fan-out

![DFD Level 2-C](diagrams/2026-12-06_dfd-l2c-publish-notify_v1.png)

- Step-up (SR-11): sensitive staff actions require `auth_time` within 5 minutes, otherwise the portal forces passkey re-authentication.
- Transactional outbox: the window or outage, the affected-org rows, the audit entry and the outbox event commit together, so nothing is published without being notified and audited.
- Per-org, per-recipient (SR-15): 6.1 builds one org's view at a time and loads only that org's recipients. 6.2 sends one email per recipient, with no shared recipient lists.
- Warned (D-08): counted from D5 delivery status (SES delivery event or stored in-app message), not from "sent".

---

## 4. Trust boundary crossings (for Secure design)

| ID | Flow | From → to | Boundary crossed | Data | Control in design |
|---|---|---|---|---|---|
| TB-01 | Sign-in, MFA | Customer device → customer pool | Internet → AWS | AUTH | Cognito, MFA, rate limits, WAF on hosted endpoints |
| TB-02 | API requests | Customer device → customer API | Internet → AWS | AUTH, CC | Regional WAF, authoriser, handler authz, RLS |
| TB-03 | Static site | Customer device → CloudFront | Internet → AWS global edge | none | Private S3 with origin access control; CSP and security headers (SR-12) |
| TB-04 | Staff sign-in | Staff network → staff pool | Approved network → AWS | AUTH | Passkeys; IP allow-list (Q2) |
| TB-05 | Staff API | Staff network → staff API | Approved network → AWS | AUTH, AI, CC | WAF IP allow-list, staff-pool authoriser, step-up |
| TB-06 | Readings | Plant zone → readings queue | Plant → AWS app tier | AI, CC | IAM-signed send from simulator role only; schema validation |
| TB-07 | Email out | SES → recipients' mail servers | AWS → third party | CC | One recipient per message; TLS; DKIM, SPF, DMARC reject |
| TB-08 | Delivery events | Mail servers → SES → SNS | Third party → AWS | delivery metadata | SES event destination; SNS topic policy |
| TB-09 | Data access | Lambda → Aurora Data API | App tier → data tier | CC, AI, SH | IAM auth, one DB role per function, RLS, TLS |
| TB-10 | Audit copy | Prod account → log-archive bucket | Account → account | AI | PutObject only; Object Lock compliance mode; no delete grant |

---

## 5. High-level design

### 5.1 Production runtime

![HLD runtime](diagrams/2026-12-06_hld-runtime_v1.png)

### 5.2 Accounts, access and delivery

![HLD accounts and delivery](diagrams/2026-12-06_hld-accounts-delivery_v1.png)

### 5.3 Component catalogue

| Component | AWS service | Responsibility | Requirements |
|---|---|---|---|
| Customer website hosting | S3 (private) + CloudFront, origin access control | Static SPA; no data cached | FR-01, NFR-05, NFR-13, NFR-15, SR-12 |
| Admin portal hosting | S3 (private) + CloudFront, separate hostname; WAF (global) IP allow-list | Static SPA for staff | FR-01, SP-05, SR-05 (Q2) |
| DNS | Route 53 | Separate hostnames: customer site, admin portal, customer API, staff API | SP-05 |
| Customer identity | Cognito user pool (customer) | Sign-in, MFA, invitations, password reset | FR-01, FR-34, FR-35, SR-04, SR-07, SR-08 |
| Staff identity | Cognito user pool (staff), passkeys | Sign-in, phishing-resistant MFA | FR-01, SR-05 (see gap G3) |
| Pre-token Lambda | Lambda | Adds `org_id` and role from D1 to tokens; denies inactive users | SP-01, SR-01, FR-05 |
| Customer API edge | Regional WAF + API Gateway REST API, customer-pool authoriser | Rate limits, managed rules, token validation | SR-19, SR-01 |
| Staff API edge | Regional WAF (IP allow-list) + API Gateway REST API, staff-pool authoriser | As above for staff only | SR-05, SP-05 |
| Customer API | Lambda (one role) | All customer operations; CSV export with formula escaping | FR-04, FR-08–FR-10, FR-17, FR-18, FR-20, FR-26, FR-29, SR-14, SR-22 |
| Staff API | Lambda (one role) | All staff operations; step-up; free-text name check; outbox | FR-06, FR-07, FR-11, FR-14–FR-16, FR-19, FR-28, FR-31–FR-33, FR-37, SR-09, SR-11, SR-13, SR-21 |
| Readings ingest | Lambda + SQS readings queue (+ DLQ) | Validate, store, availability, staleness | FR-13, SR-20, NFR-21 |
| Simulator | Lambda + EventBridge schedule, own IAM role | Simulated generator and feed readings, faults, drops | FR-13, NFR-18 |
| Notification fan-out | Lambda + SQS notification queue (+ DLQ) | Per-org, per-recipient email and in-app | FR-22–FR-25, FR-36, SR-15, NFR-04 |
| Email | SES (eu-west-2), dedicated configuration set, DKIM, SPF, DMARC reject | Outbound email; delivery and bounce events | SR-16, D-08 |
| Delivery status | SNS (SES events) → Lambda | Writes delivered, bounced, failed to D5 | FR-27, FR-28, D-08 |
| Scheduled jobs | EventBridge Scheduler + Lambda | 24 h reminders, warned-ahead report, retention deletes, org deletion | FR-24, FR-32, NFR-10, NFR-27 |
| Database | Aurora Serverless v2 PostgreSQL, private subnets, Data API, KMS, RLS | D1–D6 | DR-01–DR-03, SP-02, NFR-11, SR-28 |
| Audit copy | S3 Object Lock (compliance mode, 2 years) in log-archive account | Immutable copy of audit events with hash chain | SR-18, SP-09, NFR-08 |
| Backups | Aurora point-in-time recovery + AWS Backup (35 days) | RPO and RTO; backups age out within 35 days | NFR-11, NFR-27 |
| Keys and secrets | KMS (keys per data class), Secrets Manager | Encryption at rest, secrets | SP-08, SR-23, SR-28 |
| Logging and monitoring | CloudWatch (logs, metrics, dashboards, alarms), CloudTrail org trail, GuardDuty, Security Hub (CIS), Config | Health, error rate, delivery rate; detections | NFR-16, NFR-24, SR-23, SR-27 |
| Delivery | GitHub Actions with OIDC per account; Terraform; AWS Signer code signing | Gated build and deploy; no long-lived credentials | SR-24–SR-27, NFR-19, SP-11, SP-12 |

### 5.4 Numbered flows on the runtime diagram

| # | Flow |
|---|---|
| ① | Customer browser loads the static customer website from CloudFront |
| ② | Customer signs in to the customer pool with MFA |
| ③ | Customer API calls: WAF → API Gateway (customer authoriser) → customer API Lambda |
| ④ | Staff browser loads the admin portal (global WAF IP allow-list) |
| ⑤ | Staff sign in to the staff pool with a passkey |
| ⑥ | Staff API calls: WAF (IP allow-list) → API Gateway (staff authoriser) → staff API Lambda |
| ⑦ | All functions reach Aurora through the Data API, each with its own DB role |
| ⑧ | Staff API outbox events → SQS notifications → fan-out |
| ⑨ | Fan-out sends one SES email per recipient and writes in-app messages |
| ⑩ | SES delivers to recipients' mail servers over TLS |
| ⑪ | SES delivery and bounce events → SNS → delivery status Lambda → D5 |
| ⑫ | Simulator → SQS readings → ingest Lambda |
| ⑬ | Audit copy to the S3 Object Lock bucket in the log-archive account |

### 5.5 Environments and accounts (D-10)

| Account | Purpose | Notes |
|---|---|---|
| Management | AWS Organizations, IAM Identity Center, SCPs, budgets | SCPs deny regions other than eu-west-2 (global services such as CloudFront, IAM and Route 53 excepted), deny disabling CloudTrail, GuardDuty and Config, and deny IAM user access keys |
| Log-archive / security | Org CloudTrail, audit Object Lock bucket, GuardDuty, Security Hub and Config delegated admin | No workloads. Prod operators cannot delete from it (SP-09) |
| Dev | Same Terraform modules as prod with smaller settings | No IP allow-list (Q2). Aurora auto-pause. Simulator on demand (gap G4) |
| Production | Release-one workloads | Deploys only from the main-branch release job with approval. No human write access by default. Break-glass role is audited |

Adding management and log-archive accounts goes beyond "separate dev and prod" (SR-23). It is recommended because SR-18 needs an audit store that the production account's own operators cannot change (ADR-06).

### 5.6 Network

- Lambdas run **outside a VPC** and reach Aurora through the Data API (IAM-authenticated HTTPS). There is no NAT gateway, which keeps dev idle cost down (NFR-17).
- Aurora sits in private subnets with no internet route and no public endpoint. Its security group allows nothing inbound. Access is through the Data API only.
- APIs are **regional** endpoints in eu-west-2, so customer data never passes through edge locations outside the UK (NFR-09). CloudFront serves static files only, and API responses are not cached (`Cache-Control: no-store`).

### 5.7 Non-functional requirements to components

| NFR | Met by |
|---|---|
| NFR-01 99.5% customer website (prod) | Managed multi-AZ services (CloudFront, API Gateway, Lambda, SQS, SES); Aurora storage across 3 AZs with writer failover. A reader instance in a second AZ is an option if the failover time proves too long |
| NFR-02 freshness ≤ 60 s; delayed after 5 min | 10 s readings, 15 s polling, staleness flag from last-reading time |
| NFR-03 warned-ahead ≥ 98% | Outbox + SQS retries + DLQ alarm; D-08 delivery status; warned-ahead job |
| NFR-04 notify ≤ 2 min p95 | Asynchronous SQS fan-out; SES sending quota sized for 5,000 users; load test |
| NFR-05 pages ≤ 2 s p95 | Static SPA on CloudFront; small JSON APIs |
| NFR-06 scale to 200 orgs, 5,000 users | Serverless scaling; Aurora ACU range; no per-tenant infrastructure |
| NFR-07 zero cross-customer exposure | Two-layer separation (L2-A); per-recipient notifications; inference guard |
| NFR-08 audit 100%, tamper-evident | Append-only table (no UPDATE or DELETE grants, blocking trigger) + hash chain + Object Lock copy |
| NFR-09 UK residency | eu-west-2 only for data; regional APIs; SCP region lock (see gap G2) |
| NFR-10, NFR-26, NFR-27 retention and deletion | Partition drops, SQS and log retention, S3 lifecycle, org deletion job, backups 35 days (see gap G1) |
| NFR-11 RPO 1 h, RTO 4 h (prod) | Aurora PITR (continuous backup); restore runbook; Terraform rebuild |
| NFR-12, NFR-13, NFR-15 accessibility, mobile, browsers | Front-end build standards; tested in EP-10 |
| NFR-14 UK time, UTC checks | Store UTC (`timestamptz`); render Europe/London; 48 h rule computed in UTC |
| NFR-16 observability | CloudWatch dashboard: health, error rate, notification delivery rate |
| NFR-17 dev ≤ £50 idle | Serverless, Aurora auto-pause, no NAT, simulator on demand; AWS Budgets alert (verify with the AWS Pricing Calculator before build) |
| NFR-18 simulated data only | Simulator; seed data review |
| NFR-19, SR-27 rebuild in 1 day, drift | Terraform for everything; scheduled plan; AWS Config |
| NFR-20 prod cost ceiling | AWS Budgets once AS-09 is set |
| NFR-21 reading volume | SQS + Lambda batch; 220 streams × 0.1/s is about 22 messages/s |
| NFR-22 operations | Runbooks; CloudWatch alarms to staff email in support hours |
| NFR-23 vulnerability SLAs | Dependency scanning in pipeline; Inspector for Lambda (option) |
| NFR-24 security monitoring | Metric filters and alarms on refused cross-org access, export volume, mass notifications; GuardDuty; Cognito sign-in events |
| NFR-25 incident response | Runbook (outside this design) |
| NFR-28 security testing | Separation, matrix and inference tests in pipeline; pen test before go-live |

### 5.8 Technology standards (release one)

| Area | Approved |
|---|---|
| Region | eu-west-2 for all data and compute; us-east-1 only for CloudFront's ACM certificates and global WAF configuration |
| Infrastructure as code | Terraform; remote state in S3 per account (versioned, KMS, public access blocked) |
| Compute | AWS Lambda, one IAM role per function |
| Database | Aurora PostgreSQL Serverless v2 (PostgreSQL 16) with RLS; Data API |
| Messaging | SQS standard queues with DLQs; EventBridge Scheduler; SNS for SES events |
| Identity | Amazon Cognito, two user pools |
| Email | Amazon SES in eu-west-2 |
| CI/CD | GitHub Actions with OIDC; gitleaks, Semgrep, dependency audit, Checkov or tfsec, Syft SBOM, AWS Signer |

The application language and front-end framework are not chosen here. Choosing them is a build decision for the product owner and builders, within these standards.

---

## 6. Architecture decision records

| ADR | Decision | Options considered | Why | Consequences | Requirements |
|---|---|---|---|---|---|
| ADR-01 | Serverless: Lambda, API Gateway, SQS | Containers on ECS Fargate; EC2 | Meets £50 dev idle; scales to NFR-06 with no redesign; no servers to patch | Cold starts (acceptable at NFR-05); 15-minute Lambda limit (not an issue) | NFR-05, NFR-06, NFR-17 |
| ADR-02 | Aurora PostgreSQL with RLS as the second separation layer | DynamoDB with partition-key isolation; schema or database per tenant | RLS enforces "no org context = no rows" in the database; relational model fits topology, windows and history | Every transaction must set `app.org_id`; RLS policies need their own tests | SP-02, SR-02, NFR-07 |
| ADR-03 | Data API, Lambdas outside a VPC | Lambdas in a VPC with NAT and RDS Proxy | No NAT cost in dev; IAM auth to the database | Data API request size limits; spike to confirm RLS session settings work in Data API transactions | NFR-17, SR-23 |
| ADR-04 | Polling every 15 s for supply screens | API Gateway WebSockets; AppSync | Reuses API authorisation, so there are no channels to get wrong (SR-10 needs no separate control); meets NFR-02 | More requests (trivial at release-one scale); revisit at 5,000 users | FR-12, NFR-02, SR-10 |
| ADR-05 | Two Cognito pools, two APIs, two hostnames | One pool with groups | A customer token can never be valid on the staff API; different MFA policies | Two sets of configuration | FR-01, SP-05, SR-05 |
| ADR-06 | Audit: append-only Postgres table for search, plus hash-chained copy in S3 Object Lock in the log-archive account | Postgres only; QLDB (discontinued) | Search for FR-31; immutability that prod operators can't override for SR-18 | Two writes per event; a reconciliation job compares them | FR-30, FR-31, SR-17, SR-18, SP-09 |
| ADR-07 | SES per-recipient sends, delivery status from SES events | Third-party email provider | Stays in eu-west-2 and in AWS; event data gives D-08 "delivered" | Must leave the SES sandbox and warm up the domain before go-live | FR-22–FR-27, SR-15, SR-16, D-08 |
| ADR-08 | Simulator in its own role; SQS as the only conduit | Simulator writing directly to the database | Mirrors a real plant zone and conduit (SP-04); swapping in real plant data later doesn't change the platform | Simulator moves to its own account if real plant integration comes | FR-13, SP-04, SR-20 |
| ADR-09 | CloudFront for static assets only; regional APIs | All traffic through CloudFront | Keeps customer data off non-UK edge locations | Certificates and global WAF live in us-east-1 (configuration only) | NFR-09 |
| ADR-10 | Terraform + GitHub Actions with OIDC per account | CDK; long-lived keys | Matches the repo's existing Terraform setup; no long-lived credentials | Prod apply role restricted to the main-branch release job with approval | SR-23–SR-27, SP-11, SP-12 |

---

## 7. Gaps and questions for Charlie

Recommended answers first. G1 and G2 need your decision before v2. G3 and G4 are design follow-ups I'll close.

| ID | Gap | Recommendation | Decision needed |
|---|---|---|---|
| G1 | **Conflict: deletion versus immutable audit.** NFR-10 and NFR-27 require full deletion of a customer's data on request, but SR-18 makes the audit log undeletable for 2 years, and audit entries reference that customer's users and records. | Audit entries hold IDs only (user ID, org ID, record ID), never names, emails or free text. On deletion, the ID-to-name mapping is removed, so remaining audit entries no longer identify the customer. Audit entries are kept for their 2-year period. Add this as a data requirement (DR-04). | Yes |
| G2 | **Residency exception.** CloudFront's ACM certificates and global WAF rules must be in us-east-1. They hold configuration only, never customer data. | Accept as a documented exception to NFR-09: static assets and configuration only; all data and processing in eu-west-2. | Yes |
| G3 | **Passkey-only staff sign-in in Cognito** needs confirming: it's unclear whether Cognito can refuse password-plus-TOTP for staff (SR-05). | Run a short spike in dev. Fallback: federate the staff pool from an identity provider that enforces FIDO2. | No (design spike) |
| G4 | **Dev cost versus 24/7 readings.** A simulator running all day keeps Aurora awake and puts the £50 idle target at risk. | Dev simulator runs on demand or in working hours only; production runs continuously. | No (design default) |

---

## 8. Traceability

Every requirement appears on at least one artefact. DFD = data flow diagram section; HLD = component catalogue (5.3); NFR map = 5.7.

| Requirements | Where covered |
|---|---|
| D-01, D-02 | Scope of all diagrams; no chatbot, partner API or SMS components |
| D-03, FR-02, FR-03 | D1 entities; L2-A handler and RLS; role checks in customer and staff APIs |
| D-04, NFR-09 | HLD region and SCPs; ADR-09; gap G2 |
| D-05, NFR-07, SR-01–SR-03 | L2-A; L2-B inference guard; ADR-02 |
| D-06, D-08, NFR-03, FR-32 | L2-C warned definition; scheduled jobs; delivery status |
| D-07, FR-09, SR-03 | L2-B availability (5.3); D4 has no MW columns for customers |
| D-09, FR-33, DR-03, SR-21 | D2 topology; L2-C step 4.2; staff API |
| D-10, NFR-17, SR-23 | 5.5 accounts; HLD accounts diagram |
| FR-01, FR-34, FR-35, SR-04–SR-08 | L1 1.0 and 3.0; L2-A; Cognito pools; ADR-05; gap G3 |
| FR-04, FR-05, FR-06, FR-07, SR-09 | Customer and staff APIs; revocation (3.3) |
| FR-08, FR-10–FR-13, NFR-02, NFR-21, SR-10, SR-20 | L2-B; ADR-04; ADR-08 |
| FR-14–FR-21, FR-38, SR-11–SR-13 | L2-C; D2 affected-org rows (section 2) |
| FR-22–FR-28, FR-36, SR-15, SR-16, NFR-04 | L2-C; SES, SNS, SQS; ADR-07 |
| FR-24, AS-08 | L2-C 7.1 EventBridge Scheduler |
| FR-29, SR-14, SR-19 | Customer API; WAF rate limits |
| FR-30, FR-31, SR-17, SR-18, NFR-08, SP-09 | D6; ADR-06; log-archive account |
| FR-37 | Service tier on organisation (D1), staff API |
| DR-01, DR-02, SP-10 | Section 2 entity catalogue |
| NFR-01, NFR-05, NFR-06, NFR-10–NFR-16, NFR-18–NFR-28 | NFR map (5.7) |
| SR-22 | L2-A step 2.5 |
| SR-24–SR-28, SP-11, SP-12 | HLD accounts and delivery; ADR-10 |
| SP-04 | L2-B one-way rule; ADR-08 |
| SP-05 | Separate hostnames, pools, APIs; ADR-05 |
| SP-06 | Step-up and audit in L2-C |
| SP-07 | SES domain authentication; in-app view as the record (D5) |
| SP-08 | KMS, Secrets Manager, OIDC, accounts |

Building blocks with no requirement: none. Each component in 5.3 lists its requirements.

---

## 9. Handover to Secure design

Secure design should threat-model, in this order:

1. **L2-A separation path**: token claims, RLS session setting, Data API transactions, the staff and customer DB roles, and error handling.
2. **L2-C publish and notify**: step-up, the affected-org confirmation, the free-text name check, per-recipient email build, rescind, and SES domain security.
3. **L2-B readings**: queue policy, validation, and availability inference.
4. **Boundary crossings TB-01 to TB-10** (section 4).
5. **Accounts and pipeline**: the OIDC trust policies, code signing and break-glass.

This design does not claim security sign-off. v2 follows the threat model and the decisions on G1 and G2.
