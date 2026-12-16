# WeFix Home - Technical Architecture

**Version:** v1.5
**Status:** Draft — Pending Technical Review and Founder Approval

### Revision History

| Version | Change Summary |
|---|---|
| v1.4 | Coordinated remediation of commission liability, reviews, complaints, staff permissions, Founder approval, MYR, database access, storage and PostgreSQL-version requirements. |
| v1.5 | Aligned mandatory written reviews and documented fail-closed handling for post-settlement commission disputes pending Founder policy. |

## 1. System Overview

### 1.1 Approved System Context

WeFix Home is a home-services marketplace for a controlled pilot in Jenjarom
and Banting, Selangor. It provides five user-facing applications:

1. Customer Mobile App
2. Customer Website
3. Provider Mobile App
4. Admin Website
5. Admin Mobile App

All applications use one shared Node.js/Express/TypeScript backend and one
PostgreSQL/Supabase data platform. The modular monolith is divided into
business modules while remaining deployable as one application during the
MVP.

### 1.2 Approved Business Context

- Customer fee: RM0.
- No fixed provider subscription.
- MVP provider commission: 2%, settled monthly by providers to WeFix Home.
- Customers pay providers directly; WeFix Home does not hold customer funds
  or operate escrow.
- Super Admin manages commission rate configuration; every rate change
  requires Founder approval.
- Each commission record immutably snapshots the applied rate, calculation
  basis, commission amount, and effective date. Historical records are never
  recalculated when the rate changes.
- Calculate commission on the final agreed job amount; exclude tips and
  separately recorded expenses outside the agreed service price.
- All MVP financial records and reconciliations use MYR.
- Monthly billing cutoff is the last calendar day at 11:59:59 PM Malaysia
  Time (MYT, UTC+8). Eligibility timestamps and actual billing periods are
  distinct; after-cutoff eligibility is billed in the next cycle.
- A liability not included in an issued invoice may be carried forward with
  its original eligibility timestamp and financial snapshots intact only if
  it has not already been fully settled through monthly-balance allocation.
  An invoiced liability stays attached to its original invoice, including
  during a dispute.
- No in-app payment gateway, FPX, QR payment, wallet, or escrow is included in
  the MVP.
- Service configuration supports Instant Booking, Request Quotation, or
  Hybrid flows.
- Provider approval is mandatory before a provider can receive bookings.
- Emergency services are excluded from the MVP.
- Native in-app chat is the primary customer-provider communication channel.
- Production deployment requires Founder Danial's approval.

### 1.3 Logical System Diagram

```mermaid
flowchart LR
  CM[Customer Mobile App] --> API
  CW[Customer Website] --> API
  PM[Provider Mobile App] --> API
  AW[Admin Website] --> API
  AM[Admin Mobile App] --> API

  API[Shared Backend API<br/>Node.js + Express + TypeScript]
  API --> PG[(PostgreSQL / Supabase)]
  API --> AUTH[Supabase Auth]
  API --> STORAGE[Supabase Storage]
  API --> MAPS[Google Maps Platform]
  API --> FCM[Firebase Cloud Messaging]

  PG --> RLS[Row Level Security]
  STORAGE --> BUCKETS[Private / Controlled Buckets]
```

### 1.4 Scope and Constraints

This architecture does not introduce customer payment processing, an in-app
payment gateway, wallet, escrow, or automatic refund infrastructure. It does
include monthly provider commission records and settlement tracking, separate
from customer-provider service payments. It does not assume emergency services,
nationwide coverage, paid ranking, or future paid service categories.

### 1.5 Admin Mobile App Boundary

**Approved requirement:** The Admin Mobile App is restricted to authorised
staff and is not public-facing.

**Recommended implementation boundary:** Admin Mobile should expose only the
limited operational functions approved for mobile use, such as urgent
booking, complaint and provider-verification alerts and monitoring. It must
not assume that every Admin Website function is available on mobile. Access
must use the same Supabase identity, backend authorization, role/permission
model, audit logging and session controls as other staff interfaces.

## 2. Architecture Principles

### 2.1 Approved Principles

- One shared backend and database for all five applications.
- Server-side authorization; client interfaces are not security boundaries.
- TypeScript for agreed application and backend code.
- Least-privilege access to data and sensitive files.
- Module boundaries by business capability rather than application-specific
  duplication.
- Every accepted booking and quotation state change is persistent and auditable.
- External-service failures must be visible and recoverable where safe.
- No false success when underlying persistence or delivery fails.
- Sensitive records and audit events remain access-controlled.
- Production deployments require Founder approval.

### 2.2 Recommended Engineering Principles

- Design modules behind explicit application services and repository interfaces.
- Keep framework and transport concerns at the API edge.
- Use dependency injection or factory-based construction where it improves testability.
- Prefer transactions and optimistic locking for state-dependent operations.
- Make operations idempotent where duplicate requests are possible.
- Return stable, documented API errors and avoid exposing secrets or internals.
- Keep the MVP modular monolith rather than deploying microservices.

## 3. Monorepo Structure

### 3.1 Recommended Structure

```text
apps/
  customer-mobile/
  customer-web/
  provider-mobile/
  admin-web/
  admin-mobile/
packages/
  shared/
  types/
  ui/
server/
database/
  migrations/
  seeds/
docs/
assets/
  brand/
```

The repository is a private GitHub monorepo. A package manager and workspace
tool must be selected during environment setup; no specific paid or proprietary
workspace service is assumed.

### 3.2 Package Responsibilities

| Package/Area | Responsibility |
|---|---|
| `apps/customer-mobile` | Customer Android/iOS experience |
| `apps/customer-web` | Responsive customer web experience |
| `apps/provider-mobile` | Provider Android/iOS experience |
| `apps/admin-web` | Full operational administration interface |
| `apps/admin-mobile` | Restricted staff mobile interface |
| `packages/shared` | Cross-application non-UI utilities and validation |
| `packages/types` | Shared API/domain contracts and enums |
| `packages/ui` | Reusable interface primitives where platform-neutral |
| `server` | Shared Express API and modular-monolith business modules |
| `database/migrations` | Versioned schema and policy migrations |
| `database/seeds` | Development/test seed data only |
| `assets/brand` | Supplied official logo assets |

### 3.3 Ownership Rules

- Shared domain contracts must not be added to a client to bypass server
  authorization.
- Application code must not directly infer a role or record owner as a security
  control.
- Platform-specific UI code remains inside each app.
- Database migrations and seed data are not application code and require review.

## 4. Frontend Architecture

### 4.1 Mobile Architecture

All mobile applications use React Native, Expo, and TypeScript.

Recommended client layers:

- Screen/route composition.
- Feature modules for the user journey.
- Typed API client.
- Authentication/session state.
- Server-state cache and synchronization.
- Offline-safe form state where required.
- Push-notification registration and in-app notification handling.
- Shared UI components and tokens.

Mobile code should treat network and push delivery as best-effort. Core event
history must remain readable through the backend and in-app notification
records.

### 4.2 Web Architecture

Customer and Admin web applications use React, Vite, and TypeScript.

Recommended client layers:

- Route composition.
- Feature modules.
- Typed API client.
- Authentication/session state.
- Server-state cache.
- Shared web UI components.
- Responsive layout and accessible states.

### 4.3 UI and Brand Alignment

The supplied brand assets are authoritative for logos and brand marks.
The Figma document is the current visual reference, including Manrope and
mobile-first/component principles. The Coral/Navy Figma palette and the
teal/golden logo identity remain unreconciled; they must not be silently
merged or replaced. UI implementation should use only a Founder-approved
design-system update.

The recommended UI foundation includes:

- Reusable buttons and inputs.
- Search components.
- Service, provider, booking, and status components.
- Navigation primitives.
- Modal/dialog, notification, loading, empty, validation, and error states.

## 5. Backend Architecture

### 5.1 Deployment Shape

The MVP uses a modular monolith:

- One Node.js/Express process deployment.
- One shared PostgreSQL database.
- Shared authentication and authorization middleware.
- Internal module imports with explicit public application services.
- Separate module deployment only if later capacity or operational needs require
  a documented Founder-approved evolution.

### 5.2 Request Flow

```mermaid
flowchart LR
  C[Application Client] --> H[Express HTTP Handler]
  H --> V[Validation and Session Middleware]
  V --> P[Permission Guard]
  P --> S[Application/Domain Service]
  S --> R[Repository]
  R --> DB[(PostgreSQL)]
  S --> N[Notification / External Adapter]
```

Every protected request must resolve:

- Authenticated subject.
- Platform role.
- Record ownership or authorised case assignment.
- Permission for the requested action.
- Validation and current state.

### 5.3 Recommended Internal Layers

- Transport controllers/routes.
- Request validation and DTO mapping.
- Application services for use cases.
- Domain rules and state-transition validation.
- Repositories/data-access functions.
- External-service adapters.
- Audit-event publishers.

## 6. Backend Modules

The following module boundaries are technical recommendations derived from
the approved PRD scope.

| Module | Principal responsibilities |
|---|---|
| Identity | Supabase identity mapping, account state, verification, session integration |
| Profiles | Customer, Individual Provider, and Registered Business profiles |
| Verification | Provider evidence, review, decision, status and resubmission workflow |
| Catalog | Active categories, services, modes and operational configuration |
| Locations | Addresses, pilot-area checks, coverage and Maps adapter |
| Discovery | Category/provider search and public approved provider fields |
| Requests | Instant requests and quotation requests |
| Quotations | Quote versions, validity, revision, selection and withdrawal |
| Bookings | Schedule confirmation, status transitions, cancellations and history |
| Jobs | Progress, evidence, completion and rectification records |
| Communication | Booking/request-linked chat, reports and authorised admin access |
| Notifications | In-app and push notification records and delivery state |
| Payments/Records | Direct customer-provider payment statements and confirmation; no customer payment processing |
| Commission | Super Admin rate configuration, commission snapshots, and monthly provider settlement records |
| Reviews | Required star rating plus written review, published only through the approved safe moderation projection |
| Complaints | Complaint cases, evidence, assignment, investigation and resolution |
| Admin/Operations | Role-controlled operational actions and operational records |
| Audit | Append-oriented security, state, role and sensitive-action events |
| Integrations | Maps, Storage and FCM adapters |

A payment module must not represent direct statements as guaranteed payment.
Provider commission records track monthly provider-to-WeFix Home settlement
separately; they do not process customer payments or imply customer-fund
custody. No payment-provider, escrow, wallet, or platform-payout module
belongs in the MVP.

## 7. Database Integration

### 7.1 Approved Direction

PostgreSQL through Supabase is the approved database platform. Supabase Auth,
Supabase Storage, and PostgreSQL RLS are intended components.

### 7.2 Recommended Data Responsibilities

- Store identity-provider subject IDs and application account records.
- Separate account verification, provider approval, and account activation
  states.
- Maintain provider, business, verification, service, coverage, availability,
  request, quote, booking, evidence, review, complaint, notification, audit,
  and monthly provider commission records.
- Record state changes as append-oriented history where traceability is required.
- Store timestamps in UTC and preserve display-timezone information where it
  affects a user's calendar event.
- Use foreign keys, constraints, indexes, and transaction boundaries.
- Maintain RLS for direct Supabase access and backend authorization for API
  operations.
- Keep public, authenticated, staff-only, and private evidence/access domains
  separate.

### 7.3 Transaction and Consistency Recommendations

- Use database transactions for quote selection, booking confirmation,
  completion submission, and sensitive status transitions.
- Use unique constraints or idempotency keys for operations susceptible to
  duplicate submission.
- Reject invalid state transitions in a central rule layer.
- Store actor, timestamp, prior state, new state, and outcome in relevant
  histories.
- Apply approved commission-rate changes only with Founder approval; snapshot
  the applied rate, calculation basis, commission amount, and effective date
  on each commission record, and never recalculate historical records.
- Finalize and reconcile each provider's eligible commission liabilities
  before monthly statement/invoice issuance. Assign late-eligible or
  previously un-invoiced liabilities to a later billing period without
  changing `eligible_at` or recalculating the commission snapshot.
- Keep issued statements and invoices immutable. Pre-invoice disputes block
  invoice issuance until resolution. A post-invoice dispute blocks collection
  confirmation while unresolved but does not cancel, replace, or relink the
  invoice; resume collection through that same invoice after resolution.
- Prevent duplicate billing/settlement with a single authoritative invoice
  link per liability, transactional summary/commission locks, post-lock
  validation, and append-only audit events for any permitted carry-forward.
- Do not use platform payment fields to imply custody or guarantee.

### 7.4 Payment and Booking Status Separation

**Approved business rule:** Customer and provider payments are direct
arrangements. WeFix Home does not collect or hold customer service payments,
operate escrow, or process automatic refunds in the MVP. Separately, providers
pay WeFix Home a 2% commission monthly; this is not a fixed provider
subscription.

The architecture will store separate records and state machines for:

- **Booking/Job Status:** request, schedule, confirmed booking, progress,
  completion, rectification, cancellation or no-show status.
- **Customer Payment Status:** direct-arrangement payment statements or
  confirmations, disputes and resolutions.
- **Provider Commission:** approved rate configuration, immutable per-record
  calculation snapshots, and monthly commission settlement tracking.

**Recommendation:** A payment-record state transition must not automatically
change booking/job status, and a booking/job state transition must not
automatically change payment status. Independent records and explicit audit
events are required. Payment fields may represent party statements and
confirmation only; they must not assert independent platform verification or
payment custody.

No in-app customer payment gateway, FPX, QR payment, wallet, escrow, or payout
is part of this architecture. Commission records do not represent customer
payment processing or custody.

No migrations or seed data are created by this architecture task.

### 7.5 Monthly Commission Billing Workflow

The cutoff is the last calendar day of each month at 11:59:59 PM MYT
(UTC+8). The trusted database operation captures eligibility once with
`clock_timestamp()` as UTC `TIMESTAMPTZ`; period assignment converts it to
`Asia/Kuala_Lumpur` and treats next-month midnight as an exclusive boundary,
including sub-second instants in the final second. The eligibility timestamp
is immutable and determines the applicable rate snapshot; the monthly
summary period is the actual billing period and may be later. Liabilities
eligible after cutoff enter the next monthly cycle. A liability discovered
after issuance may move forward only if it is not present in any issued
invoice and has not already been fully settled through monthly-balance
allocation. The reassignment, old/new summary totals, actor and reason are
recorded atomically in existing audit history; issued statements and invoices
are never edited.

Before issuing a statement or invoice, the backend locks and revalidates the
provider's summary and source commissions, reconciles the complete eligible
liability set, and blocks issuance while any pre-invoice commission dispute
remains unresolved. A post-invoice dispute leaves the invoice and its
commission-line ownership unchanged. Payment confirmation is blocked while
the liability is disputed; after resolution, full confirmed collection
continues against the original invoice. Monthly-balance settlement remains
available only where no invoice exists. Every liability has at most one
collectible invoice and one authoritative settlement path.

This workflow uses the existing monthly summary, commission, statement,
invoice and audit records; it does not add application tables or statuses.
If the next billing period has already been issued when an un-invoiced
liability is discovered, the safe action is to block reassignment and issuance
until an approved operational policy determines the next available cycle.

An eligible liability is created only when the booking reaches `COMPLETED`
after customer confirmation or authorized Admin confirmation of the latest
completion submission. The database captures `eligible_at` once as UTC
`TIMESTAMPTZ`; it is immutable, drives rate selection and remains distinct
from the actual billing-period assignment. A completion submission alone,
direct customer-provider payment, no-show report, unresolved cancellation,
incomplete job or unresolved rectification does not independently create
collectible commission. Such unresolved outcomes remain fail-closed pending a
separate Founder-approved rule.

An issued invoice is not cancelled or replaced through ordinary MVP
operations. The existing `CANCELLED` invoice value is unavailable until a
separate Founder-approved replacement policy and corresponding integrity
controls are specified. A cancelled invoice must never silently release its
commission lines for monthly-balance settlement. Until then, the issued
invoice remains the authoritative liability and collection path.

If a dispute is reported after full confirmed settlement, preserve commission
`PAID`, payment `CONFIRMED`, settled totals and issued records. Record the
report for Founder review and block reversal, adjustment, waiver, refund,
reopening or additional collection. This is a conservative proposed hold, not
an approved dispute outcome or financial adjustment mechanism; Founder
approval is required before any correction policy is enabled.

Only fully settled statements and monthly summaries may be closed in ordinary
operations. Any future Founder-approved exception allowing closure with an
outstanding amount must preserve the liability as recorded, traceable and
recoverable; closure is not `PAID`.

### 7.6 PostgreSQL Major Version

**Recommended target:** PostgreSQL 17, using the latest supported 17.x minor
release offered for the selected Supabase project at deployment time. The
proposed schema requires PostgreSQL 15+ for `security_invoker` views; PostgreSQL
17 also supports the proposed RLS, deferred constraint triggers, GiST
exclusion constraints and required extensions, subject to confirming
`btree_gist` availability for the selected project. PostgreSQL 17 remains
community-supported through 8 November 2029. Confirm that the selected
Supabase project offers PostgreSQL 17 and the required extension; this
recommendation does not assert that PostgreSQL 17 is the newest major or that
PostgreSQL 18/19 is available on Supabase.

The PostgreSQL project version has not been provisioned or verified. Before
deployment, confirm the Supabase project offers PostgreSQL 17, use its latest
minor release, validate extensions and permissions, and execute migration,
RLS, trigger, exclusion-constraint and settlement-concurrency tests. PostgreSQL
17 community support is scheduled through 8 November 2029; plan and rehearse a
Supabase-supported major upgrade before that date, reviewing intermediate
release notes, extensions, backups, restore procedures and application
compatibility. Source: [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/)
and [Supabase upgrading guide](https://supabase.com/docs/guides/platform/upgrading).

## 8. Authentication

### 8.1 Approved Direction

Supabase Auth is the approved authentication provider.

### 8.2 Recommended Authentication Model

- Supabase Auth issues the identity/session.
- Backend maps the authenticated subject to an application account and role.
- Mobile and web clients keep refresh/session state according to platform best
  practice.
- Password recovery follows configured Supabase Auth flows.
- Sign-out invalidates or revokes the active session as appropriate.
- Account verification and provider approval remain application-level states,
  separate from authentication.
- Authentication failures must not reveal whether an account exists.
- Admin sessions require stronger controls, including MFA as approved in the
  Admin founder decision record.

### 8.3 Limitations

Supabase Auth is not itself a complete RBAC or provider-verification workflow.
The backend and database must enforce application roles and record ownership.

## 9. Authorization and RBAC

### 9.1 Approved Roles

The MVP role model is:

- Super Admin
- Admin
- Customer Support Officer
- Verification Officer
- Complaint Officer
- Operations Officer

The PRD also identifies Customers and Providers as account roles.

### 9.2 Approved Role Controls

- Super Admin assigns, changes, and revokes staff roles.
- Staff cannot grant permissions to themselves.
- Record and interface access follows role and record ownership.
- Sensitive staff actions and authorised chat access are audit logged.
- Provider and platform-admin permissions are separate.
- Danial is the initial Super Admin for the controlled pilot.

### 9.3 Recommended Enforcement

Authorization should be evaluated in the backend and in RLS:

1. Authentication middleware identifies the subject.
2. Account-state middleware blocks suspended or closed accounts.
3. Role/permission middleware authorises the operation.
4. Record-level checks enforce ownership or assigned-case scope.
5. Sensitive operations require an audit event.

The proposed least-privilege permission matrix is defined in PRD Section 10.
It is a role ceiling, not a blanket role grant: each permission code must be
explicitly mapped, each operation must enforce ownership or assignment scope,
and unauthenticated or unassigned staff fail closed. The matrix remains
pending Founder approval; do not seed or activate its grants before approval.
Role titles alone never authorize financial access. Commission, invoice and
provider-payment permissions default to Super Admin only; a non-Founder Super
Admin cannot approve a rate change. Founder approval is validated against the
separately designated active Founder account and authenticated session.

Complaint events distinguish internal staff notes from customer-facing
updates. Customers and providers can read only explicitly customer-visible
updates for their own case; internal notes and evidence metadata require
authorized staff permission and active case assignment. Published reviews
are available to authenticated customers through an explicit safe projection;
hidden reviews are restricted to their author and authorized moderators, and
providers cannot modify or moderate reviews.

## 10. API Communication

### 10.1 Recommended Transport

- REST/JSON over HTTPS.
- Versioned route groups.
- Typed request and response contracts.
- Shared correlation/request IDs.
- Pagination for list endpoints.
- Consistent error response shape.
- Idempotency keys for duplicate-sensitive create and state-change operations.
- Backend timeouts and bounded retries for external adapters.

### 10.2 Recommended Error Shape

The API specification should define fields for:

- Stable error code.
- Human-readable and safe message.
- Field-level validation details.
- Request/correlation ID.
- Retry guidance where applicable.

### 10.3 Realtime vs Polling

Realtime delivery is a technical recommendation for chat and immediate
operational updates. It must not bypass persistence or authorization.

The initial implementation may use:

- Persistent message/notification data in PostgreSQL.
- Realtime Supabase channel delivery where technically suitable and secured;
  or
- Short-lived polling initially if realtime infrastructure or security is not
  ready.

The chosen mechanism is not approved until API and database design is completed.

## 11. File Storage

### 11.1 Approved Direction

Supabase Storage is the approved file platform.

### 11.2 Recommended Storage Domains

- Public approved provider profile media only.
- Private provider identity and business verification documents.
- Booking-linked location and job evidence.
- Chat image attachments.
- Complaint evidence.

Bucket policies and signed-access rules must enforce role and record ownership.
Identity/business documents must never be public.

### 11.3 Controls

- For sensitive evidence and documents, the recommended workflow is:
  1. The application requests upload authorization from the backend.
  2. The backend validates authentication, role, record ownership and the
     allowed file metadata.
  3. The backend issues a short-lived signed upload URL or equivalent
     Supabase Storage authorization.
  4. The application uploads the file directly to Supabase Storage.
  5. The backend verifies the completed upload and records file metadata,
     object identity, owner/booking/complaint relationship, uploader, type,
     size and timestamp.
- Server-issued signed download URLs must be short-lived and re-authorized.
- Recommended MVP technical limits, pending Founder approval: JPEG/PNG/PDF
  verification documents at 10 MiB each; JPEG/PNG/WebP/PDF job, request and
  complaint evidence at 20 MiB each; JPEG/PNG/WebP chat images at 10 MiB
  each. Disallow SVG, HTML, XML, archives, macro-enabled documents,
  executables and active content.
- Treat direct-upload objects as private and untrusted until the server
  verifies actual content bytes, MIME allowlist, size and malware scan.
  Finalization and metadata insertion fail closed on a scanner error or
  unavailable scanner; no download URL is issued for unfinalized objects.
- Re-authorize the typed parent and current owner/assignment at upload
  finalization and download. A signed download URL expires within five
  minutes; it is a bearer credential until expiry.
- Audit events for sensitive document and evidence access.
- Link storage objects to their owning booking, provider, chat or complaint
  record.
- Define retention and deletion before launch.
- Prevent deletion or reuse that would invalidate an audit record.

## 12. Real-time Chat Architecture

### 12.1 Approved Requirement

Native in-app chat is the primary communication channel. Chat is linked to a
booking or quotation request. Text, images, reporting and controlled logged
admin access are in scope.

### 12.2 Recommended Architecture

- Persist chat threads and messages in PostgreSQL.
- Authorize thread membership and message operations server-side.
- Use Supabase Realtime or another adapter only as a delivery mechanism.
- Store a separate immutable or append-oriented event for sensitive
  administrative access.
- Route chat image uploads through Storage controls.
- Generate in-app notification records for new messages.

### 12.3 Required Pre-launch Decisions

- Retention and deletion policy.
- Maximum file and message limits.
- Admin conversation-access process and purpose/reason fields.
- Realtime channel authorization.
- Abuse/report moderation workflow.
- Search or moderation data access.

## 13. Notification Architecture

### 13.1 Approved Direction

Firebase Cloud Messaging is the intended push provider. In-app notification
history remains the source of event history. Push delivery is best-effort and
permission/device dependent.

### 13.2 Recommended Flow

```mermaid
flowchart LR
  E[Domain Event] --> T[Transactional Outbox or Equivalent]
  T --> DB[(PostgreSQL: In-App Notification and Outbox)]
  W[Async Delivery Worker] --> T
  W --> D[Recipient Device Resolution]
  D --> FCM[Firebase Cloud Messaging]
  FCM --> Mobile[Customer / Provider / Staff Device]
  W --> DB
```

### 13.3 Notification Guarantees

- Recommended reliable delivery design: commit a domain event and outbox record
  atomically with the accepted booking or other business transaction.
- An asynchronous worker delivers each outbox event and persists in-app
  notification, dispatch, delivery and read state.
- Booking persistence must not depend on FCM availability or successful push
  delivery.
- The outbox should use stable event IDs and notification IDs. Delivery
  processing must be idempotent so retries do not create duplicate in-app
  notifications or duplicate FCM sends.
- Store retry count, next retry time and terminal failure state for operational
  review where practical.
- Delivery failure must not undo a confirmed booking or other accepted event.
- Denied permission or a delivery failure must not block in-app access.
- Link targets must be authorization-checked on open.
- Store dispatch, delivery and read status where platform support permits.

Digital-doorbell and voice-call notification details from provider decisions
require technical review for permissions, sound limitations, acknowledgement
truth, and data retention.

## 14. Google Maps Integration

### 14.1 Approved Direction

Google Maps Platform is the approved dependency for address search, map
selection and location/service-area workflows.

### 14.2 Recommended Integration

- Use client-restricted API keys for mobile/web browser requests only where a
  Google Maps service requires direct client use.
- Restrict mobile keys by application package/bundle and signing where supported;
  restrict web keys by approved HTTP referrers.
- Use separate server-side API keys for backend-only Maps operations. Server-side
  secrets must remain outside source control, frontend bundles and mobile clients.
- Restrict key permissions to the minimum required Maps APIs and environment.
- Document API restrictions, enabled Maps products, usage limits, quotas and
  billing dependencies. Billing and quota failures are vendor-managed limitations.
- Never place a server-side service credential or unrestricted key in an
  Expo, React, Android, iOS or browser build.
- Store normalized address and selected coordinates with appropriate precision.
- Validate selected addresses against Jenjarom and Banting pilot coverage.
- Block or clearly label out-of-area requests.
- Preserve provider location detail only for authorised request/booking records.

### 14.3 Limitations

- Maps availability and billing/quota are vendor-managed.
- A Maps failure must allow retry or supported manual address entry without a
  false success.
- Customer precise location is sensitive and needs minimum-necessary access.
- The architecture must not imply GPS or Maps accuracy is guaranteed.

## 15. Security Architecture

### 15.1 Approved Controls

- Authentication and server-side authorization.
- RBAC and record-ownership checks.
- Encryption in transit and at rest.
- Least privilege for staff and service credentials.
- Secrets outside source control and client bundles.
- Validated and safely handled input and uploads.
- Protected sessions and sensitive administrative actions.
- Data minimisation and account-deletion handling.
- Appropriate privacy/legal review before public launch.

### 15.2 Recommended Controls

- TLS for all public connections.
- Short-lived access tokens and secure refresh-token storage.
- MFA for platform Admin accounts.
- Rate limiting on authentication and abuse-sensitive endpoints.
- Restricted service credentials and environment separation.
- Signed file access for private objects.
- Dependency and secret scanning in CI.
- Security-focused testing of RLS and API authorization.
- Incident-response procedures for account, chat and evidence misuse.

### 15.3 Supabase Backend and RLS Relationship

**Recommended security model:** Backend authorization and PostgreSQL RLS are
defence-in-depth controls, not interchangeable mechanisms.

- The Express backend validates the authenticated Supabase subject, account
  state, platform role, record ownership or case assignment before an operation.
- PostgreSQL RLS remains the database-level boundary for authorized direct
  Supabase access and must independently enforce the same subject/ownership rules.
- RLS policies must derive identity from the authenticated Supabase session;
  they must not trust a role or owner ID supplied only in a client request.
- Application role records and staff assignments must be represented by
  server-controlled database state. RLS must not infer unrestricted access from
  client-supplied claims.
- Supabase service-role credentials are server-only and must never be delivered
  to a mobile or web application.
- The backend may use a service role only for narrowly defined trusted operations
  that cannot safely run under an end-user session. All such operations require
  explicit backend authorization and audit logging.
- Direct client access must use end-user credentials and RLS. A direct access
  policy must fail closed when role, ownership or case scope cannot be proven.

The exact key-management and vendor configurations are unresolved technical
design decisions.

Schema access must separately grant schema `USAGE`, object privileges and
function `EXECUTE`; RLS does not grant any of them. Revoke `CREATE` and
unneeded `USAGE` from `PUBLIC`, `anon` and `authenticated`; keep `private`
outside the PostgREST exposed-schema list. Grant authenticated `USAGE` on
`private` only as needed for RLS helper resolution, with helper `EXECUTE`
granted narrowly. Grant `USAGE` on the exposed `api` schema only to callers
that need its narrowly granted RPCs. The `public` schema is not an implicit
data grant: base-table/column privileges, default privileges, RLS, views and
function grants must each be explicit. Revoke default PUBLIC function
execution and all runtime sequence privileges unless a specifically granted
routine requires them. Use default privileges for the application object
owner to preserve this deny-by-default posture. Supabase `service_role`
bypasses RLS; keep its credential server-only, revoke its direct application
table/sequence/general-function privileges, and do not use it as a generic
business-write identity. Use dedicated, narrowly privileged function owners
for trusted operations; Storage service credentials are isolated to the
authorized Storage endpoint.

The Founder approver is represented by one deployment-designated active staff
account, not by an email address or a client-supplied identifier. A
privileged deployment-only configuration step binds that account to the
database Founder-approver flag; ordinary Super Admin role/permission
operations cannot set or change it. Commission-rate approval must derive the
approver from the authenticated Supabase subject, verify the designated
account in the database, and append immutable proposal/approval audit events
in the same transaction as the approved rate row. Until the Founder account
is configured, rate changes fail closed.

## 16. Audit Logging

### 16.1 Approved Audit Scope

Record actor, target, action, timestamp and outcome for sensitive
administrator/security actions, role changes and authorised admin access to
chat.

### 16.2 Recommended Audit Events

- Authentication and account-state changes.
- Role grants, changes and revocations.
- Provider verification decisions.
- Booking and quotation state transitions.
- Cancellation, no-show and rescheduling decisions.
- Complaint evidence and resolution actions.
- Chat/conversation access.
- Storage document access.
- Configuration changes.
- Emergency or maintenance actions.

Audit records should be append-oriented and access restricted. The audit
retention period remains unresolved and must be defined before launch.

## 17. Error Handling

### 17.1 Backend Rules

- Reject invalid input before state mutation.
- Return actionable, safe errors.
- Preserve entered data in clients where safe.
- Log diagnostic context without secrets or unnecessary personal data.
- Use correlation IDs for support and incident investigation.
- Do not report success for failed persistence or external delivery.

### 17.2 External-Service Degradation

Maps, authentication, Storage and FCM failures must have controlled fallback
and retry behaviour:

- Authentication unavailable: preserve safe sign-in failure.
- Maps unavailable: permit retry or documented manual address entry.
- Storage unavailable: prevent false upload success.
- FCM unavailable: preserve the in-app event and notification record.

## 18. Environment Configuration

### 18.1 Recommended Environments

| Environment | Purpose |
|---|---|
| Local | Developer and component integration |
| Staging/Test | Integrated testing and UAT |
| Production | Approved controlled-pilot deployment |

### 18.2 Configuration Areas

- Supabase project URLs and keys.
- Supabase Auth settings.
- Database connection credentials.
- Storage bucket names and access policies.
- Google Maps Platform key restrictions.
- Firebase project and push credentials.
- Log/monitoring configuration.
- Feature/configuration flags.

Environment-specific secrets must not be committed. Supabase service credentials
must be server-only. Production promotion and rollback require recorded
Founder approval as required by the PRD.

## 19. Deployment Architecture

### 19.1 Approved Deployment Controls

- Development precedes staging/testing.
- Staging/testing precedes production.
- Every production deployment, hotfix and emergency deployment requires
  Founder Danial's approval.
- The repository is a private GitHub monorepo.

### 19.2 Recommended Deployment Pattern

- CI for formatting, type checking, tests and migrations validation.
- One deployable modular-monolith backend artifact.
- Independent web/mobile release artifacts where distribution services require.
- Database migrations applied by a controlled process with backup/rollback
  review.
- Mobile store or distribution configuration resolved during technical planning.
- Health and startup checks before routing production traffic.

### 19.3 Rollback

Rollback must address application artifact, database compatibility and external
configuration independently. A rollback plan must be documented and rehearsed
before production release.

## 20. Backup and Recovery

### 20.1 Approved Direction

Automated database backups and documented recovery procedures are required.
RPO and RTO targets are not approved and must be defined during technical
design.

### 20.2 Recommended Approach

- Enable Supabase-supported automated database backups in the production
  environment.
- Document backup scope, schedule and retention.
- Perform periodic restore tests in a controlled environment.
- Document data restoration, application deployment and service configuration.
- Verify that private files and database records can be recovered as needed.
- Record restore evidence and approval.

The exact backup cadence, retention and restore method require technical
selection and cost review. No paid backup product is assumed.

## 21. Monitoring and Logging

### 21.1 Approved Direction

Monitoring and alerts are required. Ownership and numerical thresholds are
unresolved.

### 21.2 Recommended Sources

- Backend application and request logs.
- Health/readiness endpoints.
- Authentication and authorization failures.
- API latency and error rate.
- Database and migration failures.
- External adapter failures.
- Storage upload/download failures.
- Push dispatch/delivery failures.
- Background job or notification-event failures.

### 21.3 Log Controls

- Structured JSON logging is recommended.
- Add trace/correlation IDs.
- Redact credentials, identity documents, chat content and unnecessary personal
  data.
- Restrict technical log access.
- Separate operational and technical monitoring views.
- Define retention and alert ownership.

## 22. Testing Strategy

### 22.1 Recommended Test Levels

| Test level | Coverage |
|---|---|
| Unit | Domain rules, validation and state transitions |
| Integration | Module-to-database and external-adapter behavior |
| API | Authentication, authorization, validation and response behavior |
| RLS | Cross-customer/provider/staff data isolation |
| Component | Reusable mobile/web UI components and states |
| End-to-end | Customer, provider and admin journeys |
| Security | Role boundaries, sensitive files, chat access and session handling |
| Migration | Schema upgrade and rollback behavior |
| Reliability | Network interruption, retry and external-service degradation |
| UAT | Representative pilot workflows |

### 22.2 Minimum Security Tests

- Unauthenticated access is denied.
- One user cannot access another user's protected records.
- Provider approval is enforced before booking eligibility.
- Staff role and record-scope checks are enforced.
- Super Admin-only role management is enforced.
- Sensitive document access is denied for unrelated parties.
- Authorized chat access is audited.
- Duplicate and invalid state transitions are rejected.

### 22.3 Acceptance Evidence

Test plans and defect severity thresholds remain unresolved and must be agreed
before UAT. No milestone is complete based only on implementation; evidence
must be retained.

## 23. Scalability Considerations

The approved architecture prioritizes a small controlled pilot. It does not
require microservices or early infrastructure overprovisioning.

### 23.1 Recommended Scaling

- Scale the modular-monolith backend horizontally if it becomes necessary.
- Use indexes and query review for bookings, quotations, notifications and chat.
- Enforce bounded pagination and background processing for expensive operations.
- Use external-service rate limits and caching only where safe and approved.
- Preserve module boundaries so a future bounded context can be separated.
- Avoid paid ranking or matching services unless separately approved.

### 23.2 Initial Capacity

Initial performance and capacity targets are undecided. Supabase limits,
database connection behavior and mobile/network performance must be tested
against the pilot size.

## 24. Data Flow Diagrams

### 24.1 Customer Discovery and Booking

```mermaid
sequenceDiagram
  actor Customer
  participant App as Customer Application
  participant API as Shared Backend
  participant DB as Supabase/PostgreSQL
  participant Maps as Google Maps
  participant Notify as Notification Outbox/Worker
  participant FCM as Firebase Cloud Messaging

  Customer->>App: Select category/address
  App->>Maps: Search or validate address
  Maps-->>App: Address suggestion/result
  App->>API: Discover eligible providers
  API->>DB: Authorised catalogue/location query
  DB-->>API: Eligible providers/services
  API-->>App: Approved public provider data
  Customer->>App: Submit instant or quotation request
  App->>API: Create request
  API->>DB: Persist and validate request
  DB-->>API: Persisted request
  API->>DB: Persist notification outbox event
  Notify->>DB: Claim eligible outbox event
  Notify->>FCM: Deliver asynchronously if permitted
  FCM-->>Notify: Delivery result
  API-->>App: Created request record
```

### 24.2 Quotation and Booking Confirmation

```mermaid
flowchart TD
  Q[Customer submits quotation request] --> R[Only approved eligible providers receive it]
  R --> P[Provider submits quotation]
  P --> C[Customer compares offers]
  C --> S[Customer selects one unexpired quotation]
  S --> SC[Schedule confirmation pending]
  SC --> A[Provider confirms or proposes schedule]
  A --> B[Both parties agree]
  B --> BC[Booking confirmed]
```

### 24.3 Job Completion

```mermaid
sequenceDiagram
  participant ProviderApp as Provider App
  participant API as Shared Backend
  participant DB as Supabase/PostgreSQL
  participant Storage as Supabase Storage
  participant Chat as Chat Persistence/Delivery
  participant Notify as Notification Outbox/Worker
  participant FCM as Firebase Cloud Messaging
  participant CustomerDevice as Customer Device
  actor Customer

  ProviderApp->>API: Request completion submission
  API->>DB: Validate booking state
  API-->>ProviderApp: Short-lived signed upload authorization
  ProviderApp->>Storage: Upload private evidence
  Storage-->>ProviderApp: Upload result
  ProviderApp->>API: Confirm upload and submit completion metadata
  API->>DB: Persist completion and evidence metadata atomically
  API->>Chat: Persist completion event/message if configured
  API->>Notify: Persist notification outbox event
  Notify->>DB: Claim eligible outbox event
  Notify->>FCM: Deliver asynchronously if permitted
  FCM-->>Notify: Delivery result
  FCM-->>CustomerDevice: Push notification if permitted
  CustomerDevice-->>Customer: Display notification
  Customer->>API: Confirm or raise issue
  API->>DB: Persist customer response and valid transition
```

## 25. Architecture Decision Records

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Use a private GitHub monorepo | Approved technology baseline |
| ADR-002 | Use React/Vite/TypeScript for web | Approved technology baseline |
| ADR-003 | Use React Native/Expo/TypeScript for mobile | Approved technology baseline |
| ADR-004 | Use Node.js/Express/TypeScript for the shared API | Approved technology baseline |
| ADR-005 | Use PostgreSQL through Supabase | Approved technology baseline |
| ADR-006 | Use a modular monolith for the MVP | Approved architecture baseline |
| ADR-007 | Use Supabase Auth | Approved technology baseline |
| ADR-008 | Use Supabase Storage | Approved technology baseline |
| ADR-009 | Use Google Maps Platform | Approved technology baseline |
| ADR-010 | Use Firebase Cloud Messaging | Approved technology baseline |
| ADR-011 | Keep one shared backend and database | Approved PRD decision |
| ADR-012 | Do not implement escrow or platform custody; commission was excluded under the prior MVP model | Commission exclusion superseded by ADR-019; no-custody rule remains approved |
| ADR-013 | Native in-app chat is the primary communication channel | Approved PRD decision |
| ADR-014 | UI must use server-side authorization and RLS | Approved recommendation derived from approved security requirements |
| ADR-015 | Keep RPO/RTO and performance targets unspecified until technical design | Approved PRD state |
| ADR-016 | Keep booking status independent from direct-arrangement payment status | Approved PRD business rule |
| ADR-017 | Use a transactional outbox or equivalent for asynchronous notification delivery | Recommended reliability pattern |
| ADR-018 | Backend authorizes private staging uploads, validates parent ownership/type/size and malware-scans content before finalization and metadata insertion | Recommended Storage pattern |
| ADR-019 | Apply a 2% MVP provider commission settled monthly; Super Admin manages rate configuration, changes require Founder approval, and commission records preserve immutable rate/basis/amount/effective-date snapshots | Founder-approved business decision, 16 December 2026 |
| ADR-020 | Use a last-calendar-day 11:59:59 PM MYT monthly commission cutoff; preserve immutable eligibility and financial snapshots, carry un-invoiced liabilities forward, block pre-invoice disputes, and keep post-invoice disputed liabilities on their original invoice | Founder-approved billing policy, 16 December 2026 |
| ADR-021 | Use a fail-closed, least-privilege six-role permission map with explicit permission codes and ownership/assignment scope; no role-name-only grants | Proposed technical baseline; pending Founder approval |
| ADR-022 | Target PostgreSQL 17 on Supabase, latest available minor; this is a recommendation, not a deployed version | Proposed technical baseline; deployment compatibility check required |

Additional Architecture Decision Records may be added for:

- Monorepo package/workspace tooling.
- Realtime chat delivery implementation.
- Mobile distribution and supported OS versions.
- Observability vendor/target implementation.
- Backup cadence and restore tooling.
- API versioning and response conventions.
- Technical enforcement of approved commission configuration, immutable
  snapshots, and monthly reconciliation.
- Payment statement fields and audit handling.

## 26. Unresolved Technical Decisions Requiring Founder Approval

The following items are technical design choices or measurements. They do not
change approved business decisions unless separately stated.

1. Exact registration fields and account-verification mechanism.
2. Supported Android/iOS versions, browser versions and device test matrix.
3. Mobile distribution method and whether the Admin Mobile App is pilot-
   distributed separately.
4. Exact service eligibility/routing rules and quote expiry timezone handling.
5. State-transition representation for all booking and quotation statuses.
6. Founder approval of the proposed six-role permission matrix and staff
   assignment controls before permission grants are seeded or activated.
7. Founder approval of the proposed category-specific Storage MIME allowlists
   and size limits; chat report handling, retention and deletion schedule.
8. Admin chat-access purpose, access-record format and retention.
9. Sensitive evidence and document retention/deletion periods.
10. Account-deletion and deactivated-account implementation timing.
11. Google Maps API key strategy, billing, quotas and supported address behavior.
12. Firebase project configuration, device-permission handling and notification
    delivery monitoring.
13. Voice-call provider/technology where it is implemented beyond the PRD
    chat baseline.
14. Measurable performance, availability, load, RPO and RTO targets.
15. Backup frequency, restore-test approach and recovery ownership.
16. Monitoring alert thresholds and incident response ownership.
17. Detailed UAT participant criteria, severity levels and launch-blocking defect
    thresholds.
18. Local, staging and production environment promotion and rollback steps.
19. Exact brand/UI palette reconciliation between the Figma reference and official
    logo assets.
20. Configure and verify the designated Founder account before allowing
    commission-rate changes.
21. Founder approval of the narrowly scoped invoice cancellation/replacement
    policy; until then ordinary cancellation/replacement is disabled.
22. Founder decision on the next available billing period when an eligible,
    un-invoiced liability is discovered after the nominal next period has
    already been issued; hold the liability and do not invent a period.
23. Founder decision on unresolved commission eligibility outcomes for
    cancellation, no-show, incomplete and rectification cases.

Founder approval is required before production deployment regardless of these
technical decisions.

## 27. Concise Architecture Summary

WeFix Home should use five TypeScript clients, one shared
Node.js/Express/PostgreSQL modular monolith, Supabase Auth and Storage,
Google Maps Platform and Firebase Cloud Messaging. The clients will use typed
APIs and server-validated state transitions; PostgreSQL RLS and backend
authorization will protect customers, providers and staff. Supabase Storage
will contain private and public object domains, chat will persist in PostgreSQL
before realtime delivery, and notifications will persist in-app before push
delivery. Customer-provider service payments remain direct, while providers
pay a 2% commission to WeFix Home monthly. The MVP includes no in-app customer
payment gateway, FPX, QR payment, wallet, escrow, or customer-fund custody.

## 28. Unresolved Blockers

1. [BLOCKER] The database schema and migration plan are not defined.
2. [BLOCKER] The API specification is not defined.
3. [BLOCKER] The proposed RBAC permission matrix still requires Founder
   approval, implementation and authorization tests before any role grants
   are activated.
4. [BLOCKER] Chat and evidence retention/deletion policies are unresolved.
5. [BLOCKER] Supported device/browser versions and accessibility targets are unresolved.
6. [BLOCKER] RPO/RTO, performance, availability and alert targets are unresolved.
7. [BLOCKER] The Figma and official logo palette reconciliation requires approval.
8. [BLOCKER] Production environment, third-party credentials, quotas and billing
   responsibilities are not configured.
9. [BLOCKER] UAT, defect severity and pilot approval evidence are not defined.