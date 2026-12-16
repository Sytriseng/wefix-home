# WeFix Home — API Specification

## 1. Document Control

| Field | Value |
|---|---|
| Document | API Specification |
| Version | v1.0 |
| Status | Draft — Pending Technical Review and Founder Approval |
| Prepared for | WeFix Home product and engineering team |
| Scope | MVP REST API design; documentation only |
| Related documents | PRD v1.5; Architecture v1.5; Database Schema v1.29; ERD v1.0; root `Milestone.txt` |
| Approval status | Not approved; no implementation or deployment is claimed |

### Change history

| Version | Change |
|---|---|
| v1.0 | Initial API design for Milestone 4.4, aligned to the verified MVP requirements and existing 63-table schema. |

This specification defines proposed contracts, not deployed routes, database
objects, permissions, or operational controls. Where the source documents do
not settle a policy or provide a required persistence capability, the affected
operation is explicitly blocked or marked pending review rather than inferred.

### Non-negotiable MVP business boundaries

- Customer platform charge is RM0. There is no fixed provider subscription.
- Commission is 2% of the final agreed service amount, excluding tips and
  separately recorded expenses outside that amount, settled monthly by
  providers to WeFix Home.
- Customers pay providers directly. No in-app customer payment gateway, FPX,
  QR payment collection, platform wallet, escrow, customer-fund custody,
  provider payout, automatic refund or automatic financial penalty is part of
  this MVP.
- A booking, quotation, completion or direct-payment statement is not proof
  that a customer-to-provider transfer occurred.

## 2. Source Documents and Design Status

The verified design baseline is PRD v1.5, Architecture v1.5, Database Schema
v1.29 and ERD v1.0. The database schema is the authority for existing table
names and relationships; the ERD is a cross-check, not an independent schema.
The source schema documents 63 application tables. No table is added or
renamed by this specification.

`docs/DEVELOPMENT_READINESS_REVIEW.md` is stale: it describes the Architecture
and Database Schema as empty and says this API specification is empty. The
Architecture and Schema now contain material, and this API specification now
contains the proposed design. That readiness review is not changed by this
task; its stale status should be corrected in a separately authorized review.
It also states that platform and transaction commission are 0%, which
conflicts with the current Founder-approved 2% monthly provider commission in
PRD v1.5/FD-16. The PRD and current schema/architecture remain the verified
design sources for this API specification.

The repository does not contain a numbered F-01–F-12 finding register. A
repository-wide search found no such IDs, so the exact prior finding-to-ID
mapping and original resolution states cannot be verified. No F-ID is
reassigned or claimed resolved here. The concrete topics called out for this
API design are tracked below, using only the verified PRD, Architecture,
Schema and ERD evidence:

| Dependency topic | Current documented state | API specification treatment | Status |
|---|---|---|---|
| Commission disputes and invoice authority | Billing and invoice rules are documented; post-settlement dispute outcome remains pending | Preserve the original invoice and immutable liability; block confirmation while an unsettled dispute exists; post-settlement reports preserve `PAID`/`CONFIRMED` and block correction. | DESIGN ONLY — IMPLEMENTATION PENDING; post-settlement outcome: PENDING FOUNDER DECISION |
| Review privacy and published-review projection | Safe projection and hidden-review isolation are documented in Schema | Use typed published-review and own-review reads. | DESIGN ONLY — IMPLEMENTATION PENDING |
| Internal complaint notes vs customer-visible updates | Separate event visibility is documented in Schema | Staff-only note path and safe customer update projection. | DESIGN ONLY — IMPLEMENTATION PENDING |
| Complaint relationships and participant validation | Exactly-one-parent and participant checks are documented | Validate parent, submitter and review/booking linkage in one transaction. | DESIGN ONLY — IMPLEMENTATION PENDING |
| Mandatory written reviews and duplicate prevention | PRD and Schema require non-empty review text and one review per booking/customer | Validate eligibility and rely on the documented unique key. | DESIGN ONLY — IMPLEMENTATION PENDING |
| Six-role permission mapping | Proposed baseline only; Founder approval is outstanding | Fail closed; do not infer grants from role names. Staff endpoints requiring the mapping are blocked pending approval. | PENDING FOUNDER DECISION; DESIGN ONLY — IMPLEMENTATION PENDING |
| Founder identity and configuration | Designated active Founder account must be configured outside ordinary runtime role management | Rate approval remains blocked until that deployment-only configuration is verified. | PENDING FOUNDER DECISION; NOT VERIFIED |
| Immutable commission eligibility timestamp | `eligible_at` is documented as database-captured and immutable | Never accept it from a client; trusted completion/commission operation required. | DESIGN ONLY — IMPLEMENTATION PENDING |
| MYR currency consistency | PRD and Schema specify MYR for MVP financial records | Reject other currencies on commission/billing operations. | DESIGN ONLY — IMPLEMENTATION PENDING |
| RLS and least privilege | Detailed default-deny design exists; it is not deployed or tested | Enforce both backend authorization and database RLS. | DESIGN ONLY — IMPLEMENTATION PENDING |
| Private documents and signed URLs | Private storage, re-authorization, scanning, and short-lived links are documented; limits need approval | Fail closed for unfinalized/unsafe files. | PENDING FOUNDER DECISION; DESIGN ONLY — IMPLEMENTATION PENDING |
| PostgreSQL/Supabase compatibility | PostgreSQL 17 is a target recommendation, not a provisioned project | Verify version and `btree_gist` support against the selected project before deployment. | NOT VERIFIED |

## 3. API Design Principles

### 3.1 Transport, URL and versioning

- Use REST over HTTPS and JSON for synchronous application APIs.
- Prefix routes with `/api/v1`; version the public contract in the path. Do not
  version by query parameter or silently change v1 response meanings.
- Use plural, kebab-case resource names and opaque UUID identifiers. Use
  action subresources only for explicit state transitions, for example
  `POST /bookings/{id}/accept`.
- Use `GET` for reads, `POST` for creation or domain commands, `PATCH` for
  partial editable fields, and `DELETE` only for documented soft removal.
  Financial, audit, event, issued billing, and immutable snapshot records have
  no ordinary delete endpoint.
- Recommended production base URL is environment-configured, for example
  `https://api.<approved-domain>/api/v1`. The domain is not specified here.
- External identity and file-storage operations may use the approved
  Supabase Auth/Storage SDK or narrowly authorized adapters; credentials and
  service-role keys must remain server-side.

### 3.2 JSON and naming

- JSON request and response keys use `snake_case` to align with the existing
  database vocabulary. Enum strings use the exact uppercase values documented
  in the Schema.
- Use ISO 8601 UTC timestamps with `Z`; dates are `YYYY-MM-DD`; monetary
  amounts are decimal strings with exactly two fractional digits and a
  `currency_code` of `MYR`. Do not use binary floating-point for money.
- UUIDs are strings. Nullability is explicit; omitted and `null` are not
  interchangeable for PATCH fields.
- Never accept client-controlled `account_id`, staff role, permission,
  ownership, audit actor, status-history actor, `eligible_at`, confirmed
  amount, or payment-confirmation timestamp. Derive actor and authority from
  the authenticated session and trusted database state.

### 3.3 Backward compatibility

- Within v1, additive optional response properties are compatible; removing
  fields, changing meanings, loosening security, adding enum values that
  clients must understand, or changing state transitions requires a reviewed
  versioned change.
- Unknown request fields are rejected for privileged and financial commands;
  ordinary clients should also receive deterministic validation errors rather
  than silently accepted fields.
- Publish a deprecation date and migration guidance before retiring any route.
  Do not remove a route while supported mobile clients may still use it.

## 4. Authentication, Sessions and Common Access Rules

### 4.1 Authentication model

Supabase Auth is the approved identity provider. The API validates the
Supabase access token, maps its subject to `accounts.auth_user_id`, checks
account activation, and derives application roles/permissions from database
state. Supabase Auth does not itself grant application RBAC.

- Customer and provider sessions use the configured Supabase Auth flow.
- Staff endpoints require an active staff account and stronger controls;
  MFA is required by the approved Admin decision record. Exact MFA enforcement
  configuration remains an implementation prerequisite.
- Access tokens are short-lived according to the approved Auth configuration.
  Refresh tokens remain in platform-secure client storage and are never logged
  or put in URLs.
- Logout revokes/ends the active session through Supabase Auth; clients clear
  local session material. Password reset and email verification use the
  configured Supabase Auth flow and generic responses that do not disclose
  account existence.
- Suspended, deactivated or closed accounts are denied protected application
  operations. Provider verification/approval remains separate from account
  authentication and is checked before provider booking eligibility.
- Authentication errors must not reveal whether an email/account exists.

### 4.2 Six approved staff roles and authorization

Approved staff roles are Super Admin, Admin, Customer Support Officer,
Verification Officer, Complaint Officer, and Operations Officer. Customer,
Individual Provider and Registered Business Provider are account/profile
classifications, not staff permission grants.

| Role | Permitted ceiling in current PRD; not an activated grant |
|---|---|
| Super Admin | Broad operations and financial access under explicit permission, lifecycle, immutable-history and audit controls; only the separately designated Founder identity can approve rate changes. |
| Admin | No permission from role name alone. Only explicit approved permission codes and assigned resource scope. |
| Customer Support Officer | Minimum support fields for assigned accounts; customer-visible complaint updates only by default. |
| Verification Officer | Assigned provider verification applications and documents; permitted verification decisions only. |
| Complaint Officer | Assigned complaint/moderation cases and evidence under explicit permissions. |
| Operations Officer | Assigned booking/request operations; catalogue actions only with the explicit catalogue permission. |

The permission map is a proposed baseline pending Founder approval. No
permission grants may be seeded or activated until approved. Default deny
applies to missing, inactive, unassigned, or ambiguous roles and permissions.
The documented codes include `staff.roles.manage`,
`staff.assignment.manage`, `support.account.read`,
`support.account.note`, `verification.application.read`,
`verification.application.decide`, `operations.booking.read`,
`operations.booking.update`, `operations.catalogue.manage`,
`complaint.case.read`, `complaint.customer_update.write`,
`complaint.internal_note.read`, `complaint.internal_note.write`,
`complaint.evidence.read`, `review.moderate`, `commission.read`,
`commission.issue`, `commission.payment.confirm`,
`commission.rate.propose`, `super_admin.read`, and `audit.read`.
Do not grant beyond the Schema's proposed ceilings.

Every endpoint below names a permission where one exists. If it says
“approved permission mapping required,” that operation is blocked until the
Founder-approved mapping is configured. Role names alone do not authorize
staff writes. Record ownership, active assignment, field allowlists and
department scope are additional requirements, not alternatives to permission.

### 4.3 Response envelopes

Success response:

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-000000000001"
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000002"
  },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

List `data` is an array. `meta` contains pagination or operation metadata
when applicable. No success envelope is returned until the required
persistence transaction commits.

Error response:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted information is invalid.",
    "details": [
      { "field": "review_text", "code": "REQUIRED" }
    ],
    "retryable": false
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000002"
  },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

Do not include SQL, stack traces, secrets, access tokens, private notes,
document contents, or another user's existence in error messages.

### 4.3.1 Important request and response examples

Examples use fictional IDs. Tokens, request IDs and references are illustrative.

**Customer registration**

```http
POST /api/v1/auth/register
Content-Type: application/json
```

```json
{
  "email": "customer@example.test",
  "password": "<sent securely to Supabase Auth>",
  "account_type": "CUSTOMER",
  "display_name": "Aina"
}
```

```json
{
  "success": true,
  "data": {
    "account_id": "00000000-0000-4000-8000-000000000101",
    "account_type": "CUSTOMER",
    "verification_status": "PENDING",
    "activation_status": "ACTIVE",
    "next_step": "VERIFY_EMAIL"
  },
  "meta": { "request_id": "00000000-0000-4000-8000-000000000102" },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

**Instant booking request**

```json
{
  "provider_profile_id": "00000000-0000-4000-8000-000000000201",
  "service_id": "00000000-0000-4000-8000-000000000202",
  "address_id": "00000000-0000-4000-8000-000000000203",
  "scheduled_start_at": "2026-12-20T02:00:00Z",
  "scope_description": "Repair a leaking kitchen tap"
}
```

```json
{
  "success": true,
  "data": {
    "booking_id": "00000000-0000-4000-8000-000000000204",
    "status": "REQUEST_PENDING",
    "source_type": "INSTANT_BOOKING",
    "currency_code": "MYR",
    "booking_confirmed": false
  },
  "meta": { "request_id": "00000000-0000-4000-8000-000000000205" },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

Provider acceptance is not booking confirmation; schedule confirmation is
still required. The request creates no platform or customer charge.

**Quotation submission**

```json
{
  "scope_description": "Inspect and replace the damaged tap connector",
  "price_amount": "1200.00",
  "currency_code": "MYR",
  "availability_text": "Available after 20 December",
  "terms": "Parts included as specified"
}
```

```json
{
  "success": true,
  "data": {
    "quotation_id": "00000000-0000-4000-8000-000000000301",
    "version_id": "00000000-0000-4000-8000-000000000302",
    "status": "ACTIVE",
    "valid_until": "2026-12-30T10:00:00Z",
    "currency_code": "MYR"
  },
  "meta": { "request_id": "00000000-0000-4000-8000-000000000303" },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

The timestamp above illustrates the shape only; the precise local-calendar
expiry boundary remains `PENDING FOUNDER DECISION` and must not be copied as
an approved timezone rule.

**Complaint submission**

```json
{
  "booking_id": "00000000-0000-4000-8000-000000000204",
  "category": "SERVICE_QUALITY",
  "description": "The reported issue remains unresolved."
}
```

```json
{
  "success": true,
  "data": {
    "complaint_id": "00000000-0000-4000-8000-000000000401",
    "case_reference": "WF-EXAMPLE-001",
    "status": "OPEN"
  },
  "meta": { "request_id": "00000000-0000-4000-8000-000000000402" },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

**Provider commission settlement (not a customer payment)**

```json
{
  "allocation_type": "INVOICE",
  "invoice_id": "00000000-0000-4000-8000-000000000501",
  "payment_reference": "PROVIDER-REF-EXAMPLE",
  "amount": "24.00",
  "currency_code": "MYR"
}
```

```json
{
  "success": true,
  "data": {
    "payment_id": "00000000-0000-4000-8000-000000000502",
    "status": "PENDING_CONFIRMATION",
    "allocation_type": "INVOICE",
    "amount": "24.00",
    "currency_code": "MYR",
    "settled": false
  },
  "meta": { "request_id": "00000000-0000-4000-8000-000000000503" },
  "timestamp": "2026-12-16T10:00:00Z"
}
```

Only an authorized, independent staff confirmation after full amount and
target reconciliation can change this to `CONFIRMED`; the provider's
submission alone never means `PAID`.

### 4.4 HTTP status codes

| Code | Use |
|---|---|
| 200 | Successful read, update, transition or completed operation with a response body. |
| 201 | Resource created; include its stable identifier and `Location` where practical. |
| 202 | Accepted asynchronous Auth, upload scanning, or notification operation; do not imply final completion. |
| 204 | Successful operation with no response body, such as logout or a simple read-state update. |
| 400 | Malformed JSON, invalid query syntax, or malformed idempotency key. |
| 401 | Missing, invalid, expired or revoked authentication. |
| 403 | Authenticated but not authorized, not owner/participant/assignee, or account state blocks access. |
| 404 | Resource absent or intentionally concealed because it is outside caller scope. |
| 409 | Duplicate, stale-state, idempotency conflict, current-state transition conflict, or a blocked unresolved policy. |
| 410 | A previously valid, time-limited resource or signed workflow has expired and is not reusable. |
| 422 | Well-formed request with invalid fields, state, business rule, ownership relationship, or financial amount. |
| 429 | Rate limit or abuse limit exceeded; return safe retry guidance. |
| 500 | Unexpected internal failure; return only correlation ID. |
| 503 | Required Auth, database, Storage, scanner or other dependency unavailable; no success-shaped fallback. |

### 4.5 Validation, pagination and filtering

- Validate type, length, enum, required/nullable status, UUID format, date/time
  ordering, currency, numeric range, and parent ownership before mutation.
- Use cursor pagination ordered by `(created_at, id)` or the resource's
  immutable chronological key. Default page size 25; maximum 100. Return
  opaque `next_cursor`, `has_more`, and stable sort order.
- Allowlist sort fields and direction; do not interpolate client values into
  SQL. Search is bounded, parameterized, and scope-filtered before results
  are returned.
- Date ranges are half-open `[from, to)` in UTC unless the endpoint explicitly
  uses a business calendar. Commission period selection uses the documented
  `Asia/Kuala_Lumpur` monthly cutoff rules.
- Field errors use `422 VALIDATION_ERROR`; malformed syntax uses 400.
  Duplicate submissions use 409 or the original idempotent result.
- Reject client-supplied status transitions not allowed from the row's
  currently locked state. Return the latest safe state with a 409 only when
  the caller is entitled to see it.

### 4.6 Idempotency, concurrency and transaction boundaries

- Require `Idempotency-Key` (UUID) for booking creation, quotation selection,
  completion submission/confirmation, commission eligibility recording,
  statement generation/issue, invoice generation, provider commission
  payment submission/confirmation, review submission, complaint submission,
  file finalization, and other non-repeatable writes.
- Store/compare the key in the relevant existing unique key where available
  (including `provider_commission_payments.idempotency_key`) or in a
  server-side idempotency mechanism. The current schema has no general
  idempotency table; a durable general-purpose mechanism is a proposed
  implementation dependency, not an assumed new table.
- A repeated key with the same normalized request returns the original
  resource/result; a repeated key with different content returns 409. Unique
  constraints remain authoritative against concurrent requests.
- Lock the authoritative parent and then child rows in a deterministic order;
  re-read state after locks. Use one transaction for state mutation,
  required history/audit rows, and outbox event creation. Roll back all changes
  on any failure.
- Booking/quote/review uniqueness and financial protections are enforced by
  existing unique/composite constraints, triggers or transaction checks
  described in Schema/ERD. Do not substitute client-side checks.
- Commission creation, statement issue, invoice creation, carry-forward and
  payment confirmation serialize on the provider monthly summary; invoice
  allocation is authoritative whenever that summary has an invoice.
- External Auth, Storage, Maps and FCM work cannot share a PostgreSQL
  transaction. Use explicit pending/finalize or outbox workflows and surface
  dependency failure without claiming successful persistence.

## 5. Endpoint Inventory and Specifications

All routes are proposed under `/api/v1`. Unless an endpoint states otherwise,
it requires a valid bearer access token, active account, request correlation
ID, input validation, and server-side authorization. `R` and `W` below mean
database read and write. “Audit” means a committed `audit_logs` event when
required by the source documents. Permissions listed for staff remain
inactive pending Founder approval.

The inventory contains 170 proposed route records, including routes explicitly
blocked pending a business decision or reviewed schema capability.

### A. Authentication and accounts

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| AUTH-01 | `POST /auth/register` | Register a Customer or Provider identity. | Public; only `CUSTOMER` or `PROVIDER` account types. | `{email,password,account_type,display_name}` → account ID, verification and activation state, next step. | Password/email validated by Supabase Auth; generic duplicate response; `201,400,409,422,429,503`. | Auth provider creates identity; W `accounts`, and `customer_profiles` for customer; external Auth + DB saga, compensate/mark incomplete on DB failure; no role accepted; idempotency required for retry. |
| AUTH-02 | `POST /auth/login` | Sign in. | Public. | `{email,password}` → Auth session/access and refresh tokens from Auth adapter, safe account status. | Generic invalid-credentials response; suspended/closed account not granted app access; `200,400,401,403,429,503`. | R `accounts`; Auth issues session; no application write except approved last-login event if separately defined; rate-limit and never log credentials/tokens. |
| AUTH-03 | `POST /auth/logout` | End active session. | Authenticated. | Empty body → 204. | Repeated logout is safe; `204,401,503`. | Auth provider revocation; no table mutation required; never expose refresh token; no idempotency key required. |
| AUTH-04 | `POST /auth/password-reset-requests` | Start password recovery. | Public. | `{email}` → generic accepted message. | Same response whether account exists; `202,400,429,503`. | Supabase Auth only; no application table write; rate-limit and avoid account enumeration. |
| AUTH-05 | `POST /auth/password-resets` | Complete password recovery. | Valid Auth recovery proof. | `{recovery_token,new_password}` → 204. | Token and password policy validated by Auth; expired proof returns 410; `204,400,401,410,422,429,503`. | Supabase Auth; never persist token/password in application tables or logs. |
| AUTH-06 | `POST /auth/email-verification-requests` | Request verification email. | Public or authenticated per configured Auth flow; generic response. | `{email}` → accepted. | No account-existence disclosure; `202,400,429,503`. | Supabase Auth only; request rate-limited. |
| AUTH-07 | `POST /auth/email-verification-confirmations` | Confirm Auth verification proof. | Valid verification proof. | `{verification_token}` → account verification state. | Auth proof verified; no caller-selected account ID; `200,400,401,410,422,503`. | Auth adapter and R/W `accounts.verification_status` only through trusted account-sync operation; atomic state sync; audit security event as configured. |
| AUTH-08 | `GET /me` | Read caller's own account and safe profile summary. | Authenticated account owner. | No body → account type, account state, safe profile reference. | No other account selector; `200,401,403,404`. | R `accounts`, `customer_profiles` or `provider_profiles`; no write; omit auth subject and privileged fields. |
| AUTH-09 | `GET /me/status` | Read account verification/activation state. | Authenticated account owner. | No body → own verification and activation states. | No staff-only decision fields; `200,401,403,404`. | R `accounts`; no write/audit; owner-scoped projection. |

### B. Customer management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| CUS-01 | `GET /customers/me/profile` | Read own customer profile. | Customer owner. | No body → `display_name`, safe phone and verification state. | `200,401,403,404`. | R `customer_profiles`, safe account fields; no write; scoped projection. |
| CUS-02 | `PATCH /customers/me/profile` | Update editable customer fields. | Customer owner. | `{display_name?,phone_e164?}` → updated safe profile. | Allowlist fields; phone verification remains separate; `200,400,401,403,404,422`. | W `customer_profiles`; one row update after ownership check; security audit only for sensitive changes; no idempotency required for deterministic PATCH. |
| CUS-03 | `GET /customers/me/addresses` | List caller's active addresses. | Customer owner. | Cursor/filter → address summaries. | Exclude `is_deleted`; bounded pagination; `200,401,403`. | R `addresses`, `pilot_areas`; no write; precise location shown only to owner. |
| CUS-04 | `POST /customers/me/addresses` | Create service address. | Customer owner. | `{label?,formatted_address,latitude?,longitude?,postcode?,pilot_area_id?}` → address ID. | Coordinate range and pilot-area validation; Maps failure is surfaced; `201,400,401,403,422,503`. | W `addresses`; resolve coverage and insert atomically; location is private; idempotency required. |
| CUS-05 | `PATCH /customers/me/addresses/{address_id}` | Update an owned address. | Customer owner. | Same editable address fields, partial → updated address. | Reject cross-owner ID; `is_deleted` and ID are server-controlled; `200,401,403,404,409,422`. | W `addresses`; transaction verifies owner; historical snapshots unchanged. |
| CUS-06 | `DELETE /customers/me/addresses/{address_id}` | Soft-remove an owned address. | Customer owner. | No body → 204. | Set `is_deleted`; reject if policy requires retention/active transaction handling; `204,401,403,404,409`. | W `addresses.is_deleted`; no physical deletion; address snapshots and linked bookings remain. |
| CUS-07 | `GET /customers/me/bookings` | View own booking history. | Customer owner. | Cursor, status/date filters → booking summaries. | Allowlisted filters; `200,401,403`. | R `bookings`, `services`, safe provider projection, `booking_status_history`; read-only and owner-scoped. |

### C. Provider management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| PRO-01 | `POST /providers/me/profile` | Create provider profile of selected legal type. | Authenticated Provider, own account. | `{provider_type,public_name,description?}` → profile ID and `DRAFT` state. | Exactly Individual or Registered Business; account must not already own a provider profile; `201,401,403,409,422`. | W `provider_profiles` and exactly one subtype table; transactional subtype integrity; ID and owner derived; idempotency required. |
| PRO-02 | `GET /providers/me/profile` | Read own full editable profile. | Provider owner. | No body → private provider profile/status. | Do not expose verification file contents in profile response; `200,401,403,404`. | R `provider_profiles`, appropriate subtype, `provider_services`, service areas; owner-only. |
| PRO-03 | `PATCH /providers/me/profile` | Update allowed provider profile claims. | Provider owner. | `{public_name?,description?,availability_status?}` → updated profile. | No approval/status/`approved_at` writes; only allowlisted draft fields; `200,401,403,404,422`. | W `provider_profiles`; current-state check; audit material public-profile changes as configured; no client-controlled verification. |
| PRO-04 | `PATCH /providers/me/business-information` | Update registered-business details. | Registered Business Provider owner. | `{ssm_registration_number?,representative_account_id?,business_phone_e164?}` → safe business status. | Reject Individual profile; representative must be authorized account; `200,401,403,404,409,422`. | W `registered_business_profiles`; private fields; change creates/requires verification review, no verified flag from client. |
| PRO-05 | `GET /providers/me/services` | List own service listings. | Provider owner. | Cursor → provider service records. | Only active catalogue IDs accepted for writes; `200,401,403`. | R `provider_services`, `services`; owner-scoped. |
| PRO-06 | `PUT /providers/me/services/{service_id}` | Create or update provider's service listing. | Provider owner; verification approval required before customer availability. | `{scope_description?,listed_price?,currency_code:"MYR",price_basis?}` → listing. | Unique provider/service pair; nonnegative price; instant price required only under approved service rules; `201,200,401,403,404,409,422`. | W `provider_services`; upsert under composite key; status review remains server-controlled; no publication until eligible. |
| PRO-07 | `DELETE /providers/me/services/{service_id}` | Remove listing from new discovery. | Provider owner. | No body → 204. | Soft state only (`REMOVED`); linked bookings/history preserved; `204,401,403,404,409`. | W `provider_services.status`; no hard delete; audit if required. |
| PRO-08 | `GET /providers/me/service-areas` | Read own pilot coverage. | Provider owner. | No body → covered areas and status. | Only configured pilot areas exposed. | R `provider_service_areas`, `pilot_areas`; no write; `200,401,403`. |
| PRO-09 | `PUT /providers/me/service-areas/{pilot_area_id}` | Set provider coverage in a supported area. | Provider owner; staff review when status requires it. | No body → area/status. | Active pilot area only; status cannot be client-set to privileged approval; `201,200,401,403,404,409`. | W `provider_service_areas`; composite-key idempotent upsert; unknown/out-of-pilot areas rejected or held for review. |
| PRO-10 | `GET /providers/me/availability` | Read weekly windows and unavailability. | Provider owner. | No body → windows and blocked intervals. | Timezone is not yet resolved; responses identify stored local-time values without implying a timezone. | R `provider_availability_windows`, `provider_unavailable_dates`; `200,401,403`. |
| PRO-11 | `PUT /providers/me/availability/windows` | Replace own weekly availability windows. | Provider owner. | `{windows:[{weekday,start_time,end_time,is_active}]}` → saved windows. | Weekday 1–7; valid non-overlapping times; timezone interpretation is `PENDING FOUNDER DECISION`; do not confirm schedule until resolved; `200,401,403,409,422`. | W `provider_availability_windows`; validate whole set and save atomically; no booking schedule conflict bypass. |
| PRO-12 | `POST /providers/me/unavailable-dates` | Record an unavailable interval. | Provider owner. | `{start_at,end_at,reason?}` → interval ID. | End after start; timezone policy and overlap behavior must be finalized; `201,401,403,409,422`. | W `provider_unavailable_dates`; transaction checks existing schedule; idempotency required. |
| PRO-13 | `GET /providers/me/booking-history` | Read own requests, quotations and bookings. | Provider owner. | Cursor and filters → provider-scoped history. | Only provider-associated rows; `200,401,403`. | R `quotation_request_providers`, `quotations`, `bookings`, `booking_status_history`; paginated, private address minimization. |
| PRO-14 | `GET /providers/me/status` | Read verification and operational eligibility. | Provider owner. | No body → account, profile readiness, verification and availability states. | Must not imply booking access unless approved; `200,401,403,404`. | R `accounts`, `provider_profiles`, latest `provider_verification_applications`; no write. |

### D. Provider verification

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| VER-01 | `POST /providers/me/verification-applications` | Create or resume own application. | Provider owner. | `{}` → application ID/status. | One active workflow per approved process; type-specific checklist; `201,401,403,409,422`. | W `provider_verification_applications`; provider and subtype consistency checked; idempotency required. |
| VER-02 | `GET /providers/me/verification-applications/{application_id}` | Read own application status and requirements. | Provider owner. | No body → status, safe reason, required document metadata. | Do not expose staff-only notes or private document bytes; `200,401,403,404`. | R application/events/documents via safe projection; no write. |
| VER-03 | `PATCH /providers/me/verification-applications/{application_id}` | Edit own draft or action-required application. | Provider owner. | Type-specific permitted profile claims → updated application summary. | Only editable states; no decision/assignee fields; `200,401,403,404,409,422`. | W application and subtype draft fields; lock and recheck state; audit state changes. |
| VER-04 | `POST /providers/me/verification-applications/{application_id}/submissions` | Submit or resubmit application. | Provider owner. | `{document_ids?,submission_note?}` → submitted state. | Required Individual vs Business information and accepted documents; exact mandatory checklist remains technical design; `200,401,403,404,409,422`. | W application/status, append `provider_verification_events`; same transaction; idempotency required. |
| VER-05 | `POST /staff/verification-applications/{application_id}/assignments` | Assign application to reviewer. | Super Admin or explicitly permissioned Admin; target active Verification Officer. | `{assignee_account_id,reason?}` → assignment state. | Requires `staff.assignment.manage` and approved role mapping; `403`/`409` until approval. | W `provider_verification_applications.assigned_to_account_id`, `audit_logs`; atomic assignment+audit; no self-assignment. |
| VER-06 | `GET /staff/verification-applications` | List assigned review queue. | Assigned Verification Officer; approved Super Admin/Admin scope. | Cursor/status filters → minimum application fields. | Assignment and `verification.application.read`; `200,401,403`. | R application/events/documents metadata; private fields only for assigned application. |
| VER-07 | `POST /staff/verification-applications/{application_id}/decisions` | Approve, reject or request required action. | Assigned Verification Officer, Super Admin, or explicitly authorized Admin. | `{decision:"APPROVED"|"REJECTED"|"ACTION_REQUIRED",reason}` → updated status. | Valid transition, reason, complete type-specific evidence; requires `verification.application.decide`; `200,401,403,404,409,422`. | W application/provider fields and append event/audit atomically; `approved_at` and actor server-set; idempotency required. |
| VER-08 | `GET /staff/verification-applications/{application_id}/status` | Read decision/status for assigned case. | Assigned reviewer or provider owner through own route. | No body → status/timestamps and safe reason. | No unassigned staff access; `200,401,403,404`. | R application; scope checked on every request. |
| VER-09 | `POST /providers/me/verification-applications/{application_id}/documents` | Submit a typed verification-document link. | Application-owning Provider. | `{storage_file_id,provider_type,document_type,expires_at?}` → document record/status. | File must be finalized/private and owned by this application; provider type/document requirement must match; `201,401,403,404,409,422`. | W `provider_verification_documents`; `ct_provider_verification_document_integrity`; transaction and idempotency required; no file bytes or signed URL in response. |

### E. Service categories, services and discovery

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| CAT-01 | `GET /service-categories` | List active categories. | Authenticated customer/provider; anonymous access is not enabled by this specification. | Cursor → active categories. | Only active rows; `200,400,401,429,503`. | R `service_categories`; read-only cache permitted with invalidation. |
| CAT-02 | `GET /service-categories/{category_id}` | View active category and services. | Authenticated customer/provider. | No body → category and active service summaries. | Inactive category is 404 for new discovery; `200,401,404`. | R `service_categories`, `services`; no private provider data. |
| CAT-03 | `GET /services/{service_id}` | View service details and booking mode. | Authenticated customer/provider. | No body → active service details and mode. | Hide inactive services for new requests; `200,401,404`. | R `services`, `service_categories`; no write. |
| CAT-04 | `POST /staff/service-categories` | Create category. | Super Admin or approved catalogue permission. | `{code,name,is_active?}` → category. | Unique code; supported MVP scope; `201,401,403,409,422`. | W `service_categories`, audit in same transaction; requires approved mapping. |
| CAT-05 | `PATCH /staff/service-categories/{category_id}` | Update/deactivate category. | Super Admin or approved catalogue permission. | `{name?,is_active?}` → category. | Do not hard-delete or retroactively alter historical records; `200,401,403,404,409,422`. | W `service_categories`, audit; permission `operations.catalogue.manage` or approved Admin grant. |
| CAT-06 | `POST /staff/services` | Create catalogue service and mode. | Super Admin or approved catalogue permission. | `{category_id,name,description?,booking_mode,is_active?}` → service. | Mode enum exactly `INSTANT_BOOKING`, `REQUEST_QUOTATION`, `HYBRID`; `201,401,403,409,422`. | W `services`; category lock and audit; unsupported new category/area requires Founder approval. |
| CAT-07 | `PATCH /staff/services/{service_id}` | Update service description/mode/activity. | Super Admin or approved catalogue permission. | Editable catalogue fields → service. | Existing bookings/quotes remain unchanged; `200,401,403,404,409,422`. | W `services`; audit before/after; no retroactive mode rewrite. |
| CAT-08 | `GET /providers` | Discover eligible providers by category/area. | Authenticated Customer. | `service_id,pilot_area_id,cursor,availability?` → approved provider projection. | Provider approved, active service/coverage, supported area; `200,400,401,404,422`. | R `provider_profiles`,`provider_services`,`provider_service_areas`,`pilot_areas`; scoped query, no private contact, precise customer location or verification evidence. |
| CAT-09 | `GET /providers/{provider_profile_id}/public-profile` | View approved provider profile and active services. | Authenticated Customer/Provider safe projection. | No body → public name, approved description, service/coverage and rating summary. | Never return identity or business documents, private contact, hidden reviews; `200,401,404`. | R `provider_profiles`,`provider_services`,`service_categories`,`provider_service_areas`; review count/rating derived only from `PUBLISHED` rows. |

### F. Booking management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| BKG-01 | `POST /bookings` | Create an instant-booking request. | Customer owner. | `{provider_profile_id,service_id,address_id,scheduled_start_at?,scope_description}` → booking in `REQUEST_PENDING`. | Service allows Instant or Hybrid; provider approved, offers service/covers area; customer owns address; snapshot created; `201,401,403,404,409,422`. | W `bookings`,`address_snapshots`,`booking_status_history`; atomic create; customer/location scope; idempotency required. |
| BKG-02 | `GET /bookings/{booking_id}` | Read booking and safe status history. | Booking customer/provider; assigned staff with approved permission; complaint participants only within assigned case. | No body → booking, schedule, safe parties and event history. | Verify relationship on each request; minimize precise address until needed; `200,401,403,404`. | R `bookings`,`booking_status_history`,`services`,`address_snapshots`; no write. |
| BKG-03 | `PATCH /bookings/{booking_id}` | Update permitted, not-yet-agreed request details. | Booking customer before provider acceptance; provider only through permitted offer response. | Editable request fields such as preferred timing/scope before acceptance → updated booking. | Cannot change provider/service/accepted snapshot or bypass two-party confirmation; `200,401,403,404,409,422`. | W allowed `bookings` fields; lock and state check; schema has no dedicated immutable bilateral scope/price change history, so post-agreement changes are blocked pending schema review. |
| BKG-04 | `POST /bookings/{booking_id}/accept` | Provider accepts an instant request. | Assigned, approved booking provider. | `{}` → `PROVIDER_ACCEPTED` / `SCHEDULE_CONFIRMATION_PENDING` state. | Only `REQUEST_PENDING`; accepting does not confirm booking; `200,401,403,404,409`. | W `bookings`,`booking_status_history`, notification/outbox; transaction; actor derived; idempotency required. |
| BKG-05 | `POST /bookings/{booking_id}/reject` | Provider rejects an instant request. | Assigned provider. | `{reason_code,reason_text?}` → rejection result. | **Blocked:** `booking_status_enum` has no rejection value and the source documents do not approve mapping rejection to `CANCELLED`; return `409 FOUNDER_DECISION_REQUIRED` until status semantics are reviewed. | No state mutation; a reviewed schema/workflow correction is required before implementation. |
| BKG-06 | `POST /bookings/{booking_id}/schedule-proposals` | Propose or reschedule a service time. | Booking customer or assigned provider. | `{proposed_start_at,proposed_end_at?}` → proposal ID/status. | Valid future interval, availability/no conflict, both-party confirmation; timezone and working-hour policy unresolved; `201,401,403,404,409,422`. | W `booking_schedule_proposals`; transaction checks booking and availability; idempotency required; precise address not returned unnecessarily. |
| BKG-07 | `POST /booking-schedule-proposals/{proposal_id}/accept` | Accept other party's schedule proposal. | Other booking participant only. | `{}` → accepted proposal and booking schedule state. | Cannot accept own proposal; stale or withdrawn proposal is 409; `200,401,403,404,409`. | W proposal and booking schedule/status history atomically; actor derived; idempotency required. |
| BKG-08 | `POST /booking-schedule-proposals/{proposal_id}/reject` | Reject proposal. | Other booking participant. | `{reason?}` → rejected proposal. | Valid pending proposal only; `200,401,403,404,409,422`. | W `booking_schedule_proposals`; audit/history as defined; no unilateral confirmation. |
| BKG-09 | `POST /bookings/{booking_id}/cancellations` | Record party cancellation. | Booking participant; staff only with an approved operational permission and reason. | `{reason_code,reason_text?,responsible_account_id?}` → cancellation and state. | Responsible party not caller-controlled without validation; no automatic refund or penalty; `201,401,403,404,409,422`. | W `booking_cancellations`,`bookings`,`booking_status_history`; atomic; idempotency required; financial effects prohibited. |
| BKG-10 | `POST /bookings/{booking_id}/no-show-reports` | Report a no-show. | Booking participant. | `{reported_party_account_id,reason_code,description?}` → report `REPORTED`. | Party must belong to booking; report does not imply guilt, penalty, payment, or commission; `201,401,403,404,409,422`. | W `booking_no_show_reports`,`booking_status_history`; transaction; idempotency required; fail-closed commission/review eligibility. |
| BKG-11 | `PATCH /bookings/{booking_id}/progress` | Provider advances an allowed job progress state. | Assigned provider; assigned Operations Officer only for approved operational action. | `{status}` → latest permitted state. | Exact enum/transition guard; no arbitrary client status; `200,401,403,404,409,422`. | W `bookings`,`booking_status_history`; parent row locked and history appended; idempotency key for transition command. |
| BKG-12 | `POST /bookings/{booking_id}/completion-submissions` | Provider submits completion for customer review. | Assigned provider. | `{notes,evidence_ids?}` → completion ID/status. | Booking in eligible state; mandatory notes; evidence finalized and booking-linked; `201,401,403,404,409,422`. | W `job_completions`,`job_evidence` references, booking state/history, outbox; atomic; idempotency required. |
| BKG-13 | `POST /job-completions/{completion_id}/customer-confirmations` | Customer confirms completion or raises issue. | Booking customer. | `{decision:"CONFIRMED"|"COMPLAINT_RAISED",reason?}` → completion/booking state. | Only latest submission; issue does not imply resolution; `200,401,403,404,409,422`. | W `job_completions`,`bookings`,`booking_status_history`; atomic; idempotency required; eligible timestamp is generated only by trusted operation after valid confirmation. |
| BKG-14 | `POST /bookings/{booking_id}/scope-change-proposals` | Propose a scope or agreed-price change. | Customer or assigned provider. | `{scope_description,price_amount,currency_code:"MYR",reason}` → proposed change. | Both parties' consent and prior/new snapshots are required. No dedicated change-history relation exists in the 63-table schema; route remains disabled pending schema review. | No write until approved schema supports proposal, both confirmations and append-only history; proposed schema change requires review; never overwrite accepted terms silently. |
| BKG-15 | `POST /booking-scope-change-proposals/{proposal_id}/confirmations` | Record the other party's confirmation of a scope/price change. | Other booking participant. | `{decision:"CONFIRMED"|"REJECTED"}` → change status. | Disabled with BKG-14; no existing persistence for bilateral change history. | No DB write; return 409 `SCHEMA_CAPABILITY_UNAVAILABLE` until reviewed schema change exists. |
| BKG-16 | `GET /bookings/{booking_id}/history` | Retrieve booking status and event history. | Booking party or scoped assigned staff. | Cursor → status/cancellation/schedule/completion events. | Hide unrelated staff and private evidence metadata; `200,401,403,404`. | R `booking_status_history`,`booking_schedule_proposals`,`booking_cancellations`,`booking_no_show_reports`,`job_completions`; read-only. |
| BKG-17 | `POST /bookings/{booking_id}/direct-payment-records` | Record provider/customer statement of direct service payment. | Provider party to booking; customer may confirm through separate action. | `{amount?,currency_code:"MYR",method?}` → `UNPAID`/pending record. | One record per booking; method enum unresolved; never assert transfer/custody; `201,401,403,404,409,422`. | W `direct_payment_records`,`payment_status_history`; no link to commission settlement; transaction and idempotency required; no gateway, FPX, QR, wallet, escrow or payout. |
| BKG-18 | `POST /direct-payment-records/{record_id}/confirmations` | Record customer confirmation of reported direct payment. | Booking customer. | `{}` → direct-payment status. | Customer confirmation is a party statement, not platform bank verification; disputed states require complaint handling; `200,401,403,404,409`. | W `direct_payment_records`,`payment_status_history`; append history; never triggers commission eligibility or booking completion. |

### G. Quotation management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| QUO-01 | `POST /quotation-requests` | Create a custom-work quotation request. | Customer owner. | `{service_id,address_id,description,preferred_timing?,attachment_ids?}` → request `OPEN`. | Service allows quotation/hybrid; address is owned; no payment/confirmed booking; `201,401,403,404,409,422`. | W `quotation_requests`,`address_snapshots`,`quotation_request_attachments`; atomic; idempotency required. |
| QUO-02 | `GET /quotation-requests/{request_id}` | View a request. | Owner, invited/eligible provider, assigned staff. | No body → request and caller-allowed responses. | Verify invitation/assignment; hide other providers' private data until customer comparison flow; `200,401,403,404`. | R request/providers/attachments; safe scoped projection. |
| QUO-03 | `PATCH /quotation-requests/{request_id}` | Edit an open customer request. | Request owner before selection/closure. | `{description?,preferred_timing?,attachment_ids?}` → updated request. | Only editable states; attachments finalized and request-linked; `200,401,403,404,409,422`. | W request/attachment links, audit relevant changes; lock and state check. |
| QUO-04 | `POST /quotation-requests/{request_id}/provider-responses` | Provider records interest or rejection of an invitation. | Invited eligible provider. | `{response:"INTERESTED"|"REJECTED"}` → routing response state. | Provider approved, invitation exists, request open; `200,401,403,404,409,422`. | W `quotation_request_providers`; actor/provider derived; idempotency required. |
| QUO-05 | `POST /quotation-requests/{request_id}/quotations` | Submit provider quotation. | Invited, approved provider. | `{scope_description,price_amount,currency_code:"MYR",availability_text?,terms?}` → quotation/version with `valid_until`. | Unique provider/request offer; positive MYR amount; default validity 14 calendar days; exact calendar/timezone expiry convention remains pending; `201,401,403,404,409,422`. | W `quotations`,`quotation_versions`,`quotation_request_providers`; immutable version and transaction; idempotency required. |
| QUO-06 | `GET /quotations/{quotation_id}` | View a quotation and versions. | Request customer or quoting provider. | No body → current quote/version and history visible to caller. | Enforce parent participant; `200,401,403,404`. | R `quotations`,`quotation_versions`,`quotation_revision_requests`; immutable versions. |
| QUO-07 | `POST /quotations/{quotation_id}/revisions` | Request a quote revision. | Customer or quoting provider before selection/expiry. | `{request_text}` → revision request `PENDING`. | Existing statuses only; cannot modify version in place; extension policy unresolved where applicable; `201,401,403,404,409,422`. | W `quotation_revision_requests`; append-style new version after provider response; idempotency required. |
| QUO-08 | `POST /quotations/{quotation_id}/versions` | Provider submits a revised offer. | Quoting provider. | `{scope_description,price_amount,currency_code:"MYR",availability_text?,terms?,valid_until?}` → new immutable version. | Not accepted/withdrawn; valid_until respects 14-calendar-day default; exact expiry timezone rule pending; `201,401,403,404,409,422`. | W `quotation_versions`,`quotations.current_version_id`; transaction validates ownership and version increment. |
| QUO-09 | `POST /quotations/{quotation_id}/withdrawals` | Provider withdraws offer before customer acceptance. | Quoting provider. | `{reason?}` → `WITHDRAWN`. | Active and unselected only; `200,401,403,404,409`. | W `quotations`,`quotation_request_providers`; audit/status event mechanism uses existing audit; idempotency required. |
| QUO-10 | `POST /quotations/{quotation_id}/expirations` | Process or request expiry of an expired quotation. | Trusted scheduler; read-only status endpoint for participants. | Internal scheduler command; response is updated state. | Only when `valid_until` has passed; timestamp boundary must be specified; no caller can expire early; `200,401,403,404,409`. | W `quotations.status`; scheduler service identity, append audit; implementation blocked on expiry timezone policy. |
| QUO-11 | `POST /quotation-requests/{request_id}/selections` | Customer selects exactly one eligible quotation/version. | Request customer. | `{quotation_id,quotation_version_id}` → selection and `SCHEDULE_CONFIRMATION_PENDING`. | One selection per request; quote active, unexpired, unwithdrawn; exactly matching request/provider/version; `201,401,403,404,409,422`. | W `quotation_selections`,`quotation_requests`,`bookings` only when conversion is transactionally permitted; unique key + composite checks; idempotency required. |
| QUO-12 | `POST /quotation-selections/{selection_id}/schedule-confirmations` | Selected provider confirms proposed schedule. | Selected provider; customer confirmation if required by agreed flow. | `{scheduled_start_at,scheduled_end_at?}` → schedule state; booking confirmed only after required confirmation. | One selected quote; no instant booking before schedule; availability and timezone policies checked; `200,401,403,404,409,422`. | W `bookings`,`booking_schedule_proposals`,`booking_status_history`; atomic conversion, at most one booking per selection; idempotency required. |
| QUO-13 | `POST /quotations/{quotation_id}/rejections` | Customer declines a quotation. | Request customer. | `{reason?}` → rejection result. | **Blocked:** existing quotation/request-provider enums do not represent a customer decline distinctly; do not map it to provider `REJECTED` or `WITHDRAWN`. Requires schema/workflow review; `409 SCHEMA_CAPABILITY_UNAVAILABLE`. | No state mutation until a reviewed persistent representation is available. |

### H. In-app chat

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| CHAT-01 | `POST /chat-threads` | Create or retrieve the primary conversation for one parent. | Booking/request customer or provider participant. | `{booking_id? ,quotation_request_id?}` → thread ID. | Exactly one parent; caller participant; one primary thread per parent; `201,200,401,403,404,409`. | W/R `chat_threads`; unique partial indexes; idempotent get-or-create; no arbitrary participant IDs. |
| CHAT-02 | `GET /chat-threads` | List caller conversations. | Authenticated participant; staff only for assigned authorized case and audited access. | Cursor → thread summaries, unread count. | Derived membership; admin access requires reason and permission; `200,401,403`. | R `chat_threads`,`chat_messages`; no content in broad list; staff reads audit. |
| CHAT-03 | `GET /chat-threads/{thread_id}/messages` | Retrieve authorized messages. | Thread participant; explicitly authorized assigned staff. | Cursor → messages and attachment metadata. | Check membership/assignment every request; staff access requires purpose; `200,401,403,404`. | R `chat_messages`,`storage_files`; sensitive staff access audit required; no unrestricted search. |
| CHAT-04 | `POST /chat-threads/{thread_id}/messages` | Send text or finalized image message. | Customer/provider thread participant. | `{message_type,body?,storage_file_id?}` → message. | Exactly valid body/file for type; no unfinalized file; message limits pending; `201,401,403,404,409,422`. | W `chat_messages`,`notification_outbox`; persist before delivery; idempotency required; escape/render safely. |
| CHAT-05 | `POST /chat-messages/{message_id}/reports` | Report message. | User who can view message. | `{reason}` → report `OPEN`. | Reporter is participant; duplicate report behavior must be idempotent; `201,401,403,404,409,422`. | W `chat_message_reports`; staff handling assignment policy unresolved; no message content in notification. |
| CHAT-06 | `POST /chat-threads/{thread_id}/read-cursors` | Mark conversation messages read. | Thread participant. | `{last_read_message_id}` → 204/read cursor result. | Message belongs to thread; no cross-user mutation; `200,204,401,403,404,422`. | Existing schema has no explicit per-participant read-cursor table/field; blocked pending schema review, no inferred write. |
| CHAT-07 | `POST /staff/chat-threads/{thread_id}/access` | Record authorized staff conversation access purpose. | Staff with explicit scope/permission and active case assignment. | `{purpose,complaint_id?}` → access granted or denied. | Purpose required; role/assignment checked; permissions pending Founder approval; `200,401,403,404,409,422`. | R thread/messages; W `audit_logs` with actor/target/reason/correlation in same authorized access flow; no generic staff bypass. |

### I. Customer reviews

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| REV-01 | `POST /bookings/{booking_id}/reviews` | Submit required rating plus written review. | Booking customer only. | `{score,review_text}` → hidden review ID/status. | Score 1–5, non-empty text; booking completed and latest completion confirmed/admin-confirmed; open no-show/rectification blocks; one per booking/customer; `201,401,403,404,409,422`. | W `ratings`; eligibility trigger/unique key under booking lock; initial review hidden until moderation; idempotency required. |
| REV-02 | `GET /providers/{provider_profile_id}/reviews` | List published reviews using privacy-safe projection. | Authenticated customer/provider; no public access unless separately approved. | Cursor → ID, provider ID, score, review text, submitted time only. | `PUBLISHED` only; no rater or booking identifiers; `200,400,401,404`. | Typed `api.list_published_provider_reviews(provider_profile_id)` projection; no base-table SELECT. |
| REV-03 | `GET /customers/me/reviews` | Read caller's own submitted reviews. | Review author. | Cursor → own review and visibility state. | No other author's data; `200,401,403`. | Typed `api.get_own_ratings()` projection; no base-table direct SELECT. |
| REV-04 | `GET /staff/reviews/{rating_id}` | Read hidden review for moderation. | Assigned Complaint Officer or explicitly permissioned Admin/Super Admin. | No body → review and minimum linked booking context. | Requires `review.moderate`, assignment and approved permission mapping; `403` until approval. | R `ratings` via scoped projection; audit sensitive moderation access if required. |
| REV-05 | `POST /staff/reviews/{rating_id}/moderation` | Publish or hide review. | Assigned Complaint Officer or explicitly permissioned Admin/Super Admin. | `{visibility_status:"PUBLISHED"|"HIDDEN",reason}` → current visibility. | Existing enum only; no new status; reason required; `200,401,403,404,409,422`. | W `ratings.visibility_status`, append `rating_edit_history`/`audit_logs` as documented; transaction; idempotency required. |
| REV-06 | `POST /reviews/{rating_id}/reports` | Report a review via complaint path. | Customer/provider participant as applicable. | `{category,description,booking_id}` → complaint case. | Reported review must belong to same booking; participant validation; `201,401,403,404,409,422`. | W `complaints` with `reported_rating_id` composite booking integrity; idempotency required; moderation permission not implied. |

### J. Complaint management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| CMP-01 | `POST /complaints` | Submit a complaint linked to a booking or quotation request. | Customer/provider participant in exactly one parent. | `{booking_id? ,quotation_request_id?,reported_rating_id?,category,description}` → case reference/status. | Exactly one supported parent; submitter is its participant; rating uses same booking; `201,401,403,404,409,422`. | W `complaints`; `ct_complaint_parent_and_submitter` and composite rating FK; transaction; idempotency required. |
| CMP-02 | `GET /complaints/{complaint_id}` | Read safe case summary. | Case participant; assigned staff within permission; Super Admin audited. | No body → status, safe participant-facing fields and visible updates. | Never include internal `resolution`, notes, staff IDs or private evidence metadata to customer/provider; `200,401,403,404`. | R `complaints` and safe projections; participant/assignment scoped. |
| CMP-03 | `GET /complaints/{complaint_id}/customer-updates` | Read customer-safe case updates. | Booking/request participant. | Cursor → visible event type, details, timestamp. | `customer_visible=true` only; only allowed event types; `200,401,403,404`. | Typed `api.list_customer_complaint_updates(complaint_id)`; no base `complaint_events` access. |
| CMP-04 | `POST /staff/complaints/{complaint_id}/assignments` | Assign/reassign case. | Super Admin or Admin with `staff.assignment.manage`; target role/scope validated. | `{assignee_account_id,reason?}` → active assignment. | Complaint Officer or Customer Support Officer as allowed by assignment; mapping pending approval; `201,401,403,404,409,422`. | W `complaint_assignments`,`audit_logs`; assignment and audit atomic; idempotency required. |
| CMP-05 | `POST /staff/complaints/{complaint_id}/internal-notes` | Add staff-only investigation note. | Assigned Complaint Officer with `complaint.internal_note.write`; Super Admin under approved policy. | `{details}` → note event ID/time. | Must remain `customer_visible=false`; no note in customer response or notifications; `201,401,403,404,422`. | W append-only `complaint_events`; atomic audit; assignment checked; idempotency required. |
| CMP-06 | `POST /staff/complaints/{complaint_id}/customer-updates` | Publish customer-safe update. | Assigned CS/CO or approved staff with `complaint.customer_update.write`. | `{details,event_type:"STATUS_CHANGE"|"RESOLUTION"}` → visible update. | Internal evidence/note types cannot be customer-visible; safe text review; `201,401,403,404,409,422`. | W append-only `complaint_events`; visibility explicit; audit and transaction required. |
| CMP-07 | `POST /complaints/{complaint_id}/evidence` | Link finalized evidence to case. | Case participant or assigned authorized staff. | `{storage_file_id}` → evidence event. | File parent/category/owner and assignment revalidated; private object; `201,401,403,404,409,422`. | W `complaint_events`,`storage_files`; typed parent check; idempotency required; no public URL. |
| CMP-08 | `POST /staff/complaints/{complaint_id}/status-transitions` | Investigate, escalate or resolve complaint. | Assigned Complaint Officer; initially Super Admin for launch; approved permission mapping required. | `{status,event_type,details?,resolution?}` → updated case and event. | Existing enum transitions only; unresolved cases remain open; no automatic refund/penalty; `200,401,403,404,409,422`. | W `complaints`,`complaint_events`,`audit_logs`; locked transition, append-only event, transaction. |
| CMP-09 | `GET /staff/complaints` | List assigned case queue. | Assigned CS/CO; Super Admin or approved Admin scope. | Cursor/status filters → minimum safe case fields. | Assignment and `complaint.case.read`; `200,401,403`. | R `complaints`,`complaint_assignments`; no internal note body in summary. |

### K. Commission management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| COM-01 | `POST /internal/bookings/{booking_id}/commission-eligibility` | Record eligible completion and immutable commission snapshot. | Trusted completion workflow/DB operation only; not a provider/customer-facing arbitrary command. | Completion ID; no client amount, rate, provider or timestamp → commission ID and snapshot. | Booking completed after customer/admin confirmation of latest submission; `eligible_at=clock_timestamp()`; unresolved cancellation/no-show/incomplete/rectification fails closed; 2% MYR; `201,401,403,404,409,422,503`. | W `commission_records`,`commission_status_history`,`audit_logs`; lock booking, exact provider, applicable rate at eligible_at, final agreed amount; unique booking; no client input for snapshot; idempotency required. |
| COM-02 | `GET /providers/me/commissions` | Provider reads own liability history. | Provider owner. | Cursor, period/status filters → immutable snapshot and current state. | Own provider only; `200,401,403`. | R `commission_records`,`commission_status_history`,`provider_monthly_commissions`; hide unrelated providers. |
| COM-03 | `GET /staff/commissions` | Staff financial oversight. | Super Admin or explicitly permitted staff with `commission.read`; Founder approval mapping applies. | Cursor/provider/period filters → scoped commission records. | Requires approved permission mapping; `403` until enabled. | R commission tables; every staff read is scope-checked and audited where sensitive. |
| COM-04 | `POST /staff/commissions/{commission_id}/disputes` | Place eligible commission on dispute hold. | Provider may report own dispute; staff records resolution only under approved authority. | `{reason,details?}` → `DISPUTED` state/report reference. | Does not erase liability or alter snapshot/invoice; post-settlement report retains `PAID`; allowed outcome/evidence and typed case link remain pending Founder decision; `201,401,403,404,409,422`. | W `commission_records`,`commission_status_history`,`audit_logs`; no dedicated complaint FK exists; preserve traceability; idempotency required. |
| COM-05 | `POST /staff/commissions/{commission_id}/dispute-resolutions` | Resolve a pre-settlement commission dispute. | Authorized Super Admin under documented policy; policy and staff grants pending approval. | `{resolution,reason}` → eligible financial status only if approved rules allow. | Do not alter snapshot or issued records; post-settlement corrections disabled; `200,401,403,404,409,422`. | W status/history/audit in one transaction; no adjustment, waiver, refund, reopening or additional collection without Founder-approved policy. |
| COM-06 | `GET /providers/me/commission-history` | Read historical snapshots and billing periods. | Provider owner. | Cursor/date filters → original `eligible_at`, rate, basis, amount, assigned billing period and status. | Original snapshot immutable and not recalculated; `200,401,403`. | R `commission_records`,`provider_monthly_commissions`,`commission_statements`,`commission_invoices`; provider-scoped. |
| COM-07 | `POST /staff/commission-rate-proposals` | Propose a future commission-rate configuration. | Super Admin with `commission.rate.propose`; permission mapping pending Founder approval. | `{rate_percentage,effective_from,reason}` → proposal audit event ID. | No effective rate change until separate Founder approval; no non-2% change without approval; exact designated active Founder must be configured; `201,401,403,409,422`. | Proposal recorded in `audit_logs` per Schema; no proposals table exists; no client-selected approver; no rate-row mutation. |
| COM-08 | `POST /founder/commission-rate-proposals/{audit_event_id}/approvals` | Founder approves exact proposal. | Authenticated designated active Founder account only. | `{}` → approved rate row/effective date. | Fails closed until `accounts.is_founder_approver` configured; separate Super Admin role is insufficient; `201,401,403,404,409,422`. | W `commission_rates`,`audit_logs`; trusted operation derives `auth.uid()`, serializes rate rows, checks non-overlap and atomically inserts approval; historical commission unchanged. |

### L. Monthly statements, invoices and balances

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| BILL-01 | `POST /staff/provider-monthly-commissions/generations` | Create/reconcile provider monthly summary. | Trusted billing job or Super Admin with `commission.issue`; permission mapping pending. | `{provider_profile_id,period_start}` → summary and reconciliation totals. | Canonical calendar month; MYT cutoff; no arbitrary period; one provider/month; `201,401,403,409,422,503`. | W `provider_monthly_commissions`,`commission_records`; lock provider/period, assign eligible records once, reconcile totals; audit; idempotency required. |
| BILL-02 | `GET /providers/me/monthly-commissions` | Provider reads monthly balances. | Provider owner. | Cursor/period/status → monthly summary. | MYR only; distinguish outstanding from paid; `200,401,403`. | R `provider_monthly_commissions`; provider scope. |
| BILL-03 | `POST /staff/commission-statements/generations` | Create draft statement and source lines. | Trusted billing job or explicitly permitted Super Admin. | `{monthly_summary_id}` → DRAFT statement and lines. | Full liability reconciliation; no disputed/ineligible liability; no duplicate statement per summary; `201,401,403,404,409,422`. | W `commission_statements`,`commission_statement_items`; lock summary/commissions, immutable snapshots, audit; idempotency required. |
| BILL-04 | `GET /providers/me/commission-statements/{statement_id}` | Retrieve own statement and lines. | Statement provider. | No body → statement, line snapshots and status. | No other provider's financial data; `200,401,403,404`. | R `commission_statements`,`commission_statement_items`; no write. |
| BILL-05 | `POST /staff/commission-statements/{statement_id}/line-actions` | Exclude/reinstate/cancel a DRAFT line. | Super Admin or explicitly permitted commission staff. | `{line_id,action,reason}` → current line state. | DRAFT only; `CANCELLED_DRAFT` is line-level only, never cancels liability or parent status; `200,401,403,404,409,422`. | W `commission_statement_items`,`audit_logs`; line/parent lock; recalc draft total; no commission status mutation; idempotency required. |
| BILL-06 | `POST /staff/commission-statements/{statement_id}/issuances` | Issue fully reconciled statement. | Super Admin or approved `commission.issue` permission. | `{}` → immutable ISSUED statement. | Include/reconcile all eligible liabilities or authorized carry-forward; block unresolved pre-invoice disputes; nonempty statement; `200,401,403,404,409,422`. | W statement/items/commissions/status history/summary/audit in one locked transaction; only current eligible OUTSTANDING records; idempotency required. |
| BILL-07 | `POST /staff/commission-invoices` | Generate and issue invoice from one issued statement. | Super Admin or approved `commission.issue` permission. | `{statement_id}` → invoice ID/reference, total and lines. | One invoice per statement; summary not paid; no confirmed monthly-balance settlement; no disputed line; no ordinary cancel/replacement; `201,401,403,404,409,422`. | W `commission_invoices`,`commission_invoice_items`,`provider_monthly_commissions`; exact copied lines and amounts; common summary lock; immutable; idempotency required. |
| BILL-08 | `GET /providers/me/commission-invoices/{invoice_id}` | Provider retrieves own invoice. | Invoice provider. | No body → invoice, immutable lines, status, due date if set. | No non-owner access; `200,401,403,404`. | R invoice and item tables; invoice is authoritative if it exists. |
| BILL-09 | `GET /providers/me/commission-balances` | View reconciled outstanding balance. | Provider owner. | Optional period → MYR outstanding and authoritative route per summary. | Invoice target whenever invoice exists; no double collection; `200,401,403`. | R summaries, statements, invoices, payments; computed/reconciled, not an independent financial source. |
| BILL-10 | `POST /staff/provider-monthly-commissions/{summary_id}/carry-forwards` | Move a permitted un-invoiced liability to later available month. | Super Admin or approved financial permission. | `{commission_record_id,reason}` → source/destination summary totals and event. | Not in any issued invoice; no confirmed monthly-balance settlement; if an issued statement line exists it must be `EXCLUDED` (an included issued line cannot move); destination period not issued; never changes original timestamp/rate/amount; `200,401,403,404,409,422`. | W commission summary assignment/totals and audit atomically under deterministic source/destination locks; preserve issued records; idempotency required. |
| BILL-11 | `POST /staff/commission-statements/{statement_id}/overdue-transitions` | Apply an approved overdue rule. | Trusted scheduler; staff read only unless separately authorized. | Internal due evaluation → status. | Due date/threshold is `PENDING FOUNDER DECISION`; endpoint disabled until policy exists; positive outstanding only; `409` while unresolved. | W status and audit only under approved rule; never confirms payment; no inferred due date. |
| BILL-12 | `POST /staff/commission-statements/{statement_id}/closures` | Close fully settled statement. | Authorized staff with financial permission. | `{reason}` → `CLOSED`. | Only full confirmed settlement under ordinary operations; unpaid closure blocked; `CLOSED` is not `PAID`; `200,401,403,404,409,422`. | W status and audit; immutable after close; any outstanding-liability exception requires separate Founder-approved policy and preserved traceable/recoverable liability. |
| BILL-13 | `POST /staff/provider-monthly-commissions/{summary_id}/closures` | Close fully settled monthly summary. | Authorized staff with financial permission. | `{reason}` → `CLOSED`. | Only fully settled; unpaid summary cannot be administratively closed under current policy; `200,401,403,404,409,422`. | W summary status and audit; immutable; closure never erases liability or represents payment. |
| BILL-14 | `POST /staff/commission-invoices/{invoice_id}/overdue-transitions` | Apply an approved invoice overdue rule. | Trusted scheduler; staff diagnostics are read-only unless explicitly permitted. | Internal due evaluation → `OVERDUE`. | Due date/threshold is `PENDING FOUNDER DECISION`; only unpaid `ISSUED` invoice; `409` until policy approved. | W invoice/summary/statement status and audit under common settlement lock; never changes amount or confirms payment. |
| BILL-15 | `POST /staff/provider-monthly-commissions/{summary_id}/overdue-transitions` | Apply an approved monthly-summary overdue rule. | Trusted scheduler; staff diagnostics are read-only unless explicitly permitted. | Internal due evaluation → `OVERDUE`. | Positive outstanding balance and approved due rule required; `409` until policy approved. | W summary/statement statuses and audit under lock; must remain traceable and recoverable; never confirms payment. |

### M. Provider commission payment recording and reconciliation

These are provider-to-WeFix Home commission-payment records only. They are not
customer checkout, payment gateway, FPX, QR, wallet, escrow, or payout APIs.
The provider's direct service payment to another provider is handled only by
the separate direct-payment statement operations under BKG-17/18.

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| PAY-01 | `POST /providers/me/commission-payments` | Record a provider-stated commission payment. | Provider owner. | `{allocation_type,invoice_id? ,monthly_summary_id?,payment_reference?,amount,currency_code:"MYR"}` → `PENDING_CONFIRMATION`. | Exactly one target; invoice if exists; monthly balance only if no invoice; full amount only; no partial/overpayment; `201,401,403,404,409,422`. | W `provider_commission_payments`; `api.submit_provider_payment`-style trusted function; normalized-reference/idempotency checks; idempotency key required. |
| PAY-02 | `POST /providers/me/commission-payments/{payment_id}/evidence` | Upload/link payment evidence. | Paying provider owner. | `{upload_id}` → evidence processing state. | **Blocked: current Schema has no payment-evidence relationship or payment-evidence file category.** Requires a reviewed schema capability before enabling; no new table is added here; `409 SCHEMA_CAPABILITY_UNAVAILABLE`. | Do not accept unlinked polymorphic file metadata as proof; any schema change requires separate technical review and approval. |
| PAY-03 | `GET /providers/me/commission-payments` | Provider payment history. | Provider owner. | Cursor/period → payment status, target and amounts. | Own provider only; pending/disputed is not paid; `200,401,403`. | R `provider_commission_payments`,`commission_invoices`,`provider_monthly_commissions`; no write. |
| PAY-04 | `GET /staff/commission-payments` | Staff payment verification queue. | Super Admin or approved `commission.payment.confirm` permission. | Cursor/status/target filters → minimum payment details. | Role mapping pending Founder approval; `403` until approved. | R payments, invoice/summary and commission disputes; assignment/permission scope required; audit sensitive reads. |
| PAY-05 | `POST /staff/commission-payments/{payment_id}/confirmations` | Confirm a full provider-to-platform settlement. | Authorized staff distinct from paying provider. | `{}`; amount/actor/time are derived and checked → `CONFIRMED` and reconciled statuses. | Amount exactly full outstanding; no dispute; invoice authority whenever invoice exists; no duplicate settlement; pending/disputed/under-investigation never PAID; `200,401,403,404,409,422`. | W payment, invoice/summary, commissions, statement status/history/audit atomically via trusted confirmation operation; summary lock; idempotency required. |
| PAY-06 | `POST /staff/commission-payments/{payment_id}/disputes` | Mark submitted payment under dispute/investigation. | Authorized staff; provider may report issue on own pending payment. | `{reason}` → payment status. | Does not settle liability; confirmed payment cannot be reversed under current rules; `200,401,403,404,409,422`. | W payment status/audit/history if supported; current Schema has no separate commission-payment status-history table, so append audit log; no confirmation while unresolved. |
| PAY-07 | `POST /staff/commission-payments/{payment_id}/rejections` | Reject an unconfirmed payment record. | Authorized staff with approved financial permission. | `{reason}` → rejected/review state supported by current enum. | No new status may be invented; current enum has no `REJECTED`; use only approved existing `DISPUTED`, `UNDER_INVESTIGATION` or `RESOLVED` meaning after policy clarification; disabled pending decision; `409`. | No unsupported status mutation; require approved policy/schema if a distinct rejection state is needed. |
| PAY-08 | `POST /staff/provider-monthly-commissions/{summary_id}/reconciliations` | Reconcile source liabilities, confirmed payments and balance. | Super Admin or approved financial permission; trusted job allowed. | `{}` → reconciled totals and exceptions. | Exact source-to-total match; any disputed or missing path blocks paid state; `200,401,403,404,409,422`. | R/W summary totals and audit under lock; full-confirmed-only; same liability at most one authoritative settlement route. |

### N. Notifications

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| NOT-01 | `GET /notifications` | List caller's in-app notifications. | Recipient only. | Cursor/read filter → safe notification records. | Linked-resource access rechecked on navigation; `200,401,403`. | R `notifications`; recipient scope; never leak protected entity by type/ID. |
| NOT-02 | `POST /notifications/{notification_id}/read` | Mark own notification read. | Recipient only. | `{}` → read timestamp or 204. | Cannot alter recipient/body/link; `200,204,401,403,404`. | W only `read_at`; no general PATCH; idempotent. |
| NOT-03 | `PUT /me/push-devices/{device_id}` | Register/refresh push token. | Authenticated owner. | `{platform,device_token}` → enabled device state. | Supported platform enum; stable device ID; token secret; `200,201,401,403,409,422`. | W `push_device_tokens`; account/device uniqueness; encrypt/redact token; idempotent upsert. |
| NOT-04 | `DELETE /me/push-devices/{device_id}` | Revoke own push registration. | Device owner. | No body → 204. | Own device only; `204,401,403,404`. | W disable/revoke existing token; audit only if security policy requires; never delete another account's token. |
| NOT-05 | `GET /me/notification-preferences` | Read event preferences. | Authenticated owner. | No body → preference map. | **Blocked: no notification-preferences table/columns exist among 63 tables.** | Do not persist preferences in an invented table or client-supplied JSON. A reviewed schema change is required. |
| NOT-06 | `PATCH /me/notification-preferences` | Update event preferences. | Authenticated owner. | `{preferences:{...}}` → saved preference map. | **Blocked: no schema capability exists.** Device-level opt-in is handled by NOT-03 only. | No database write; schema change requires review. |
| NOT-07 | `GET /staff/notification-deliveries` | Inspect operational delivery outcomes. | Super Admin or explicitly permissioned diagnostics staff. | Cursor/status/time filters → redacted delivery results. | No payload secrets or PII; `200,401,403`. | R `notification_outbox`; worker/admin access scoped and audited. |

### O. Administration and operations

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| ADM-01 | `GET /staff/dashboard/metrics` | Read operational dashboard metrics. | Staff with explicit dashboard scope; mapping pending approval. | Date window → counts by documented states. | Define denominators and state filters; no financial/customer-payment inference; `200,401,403,422`. | Read-only aggregates over existing accounts/providers/bookings/complaints/verification tables; bounded window and role scope. |
| ADM-02 | `GET /staff/accounts` | Search authorized account records. | Super Admin; Customer Support Officer for assigned support accounts; Admin only with explicit permission. | Cursor/search/status → minimum fields. | `support.account.read` for support scope; avoid account-existence leakage; `200,401,403,422`. | R `accounts`,`customer_profiles`,`provider_profiles`; assigned scope and column allowlist. |
| ADM-03 | `POST /staff/accounts/{account_id}/support-assignments` | Assign support owner. | Super Admin or Admin with `staff.assignment.manage`. | `{assignee_account_id,reason?}` → assignment. | Target active Customer Support Officer; mapping pending approval; `200,401,403,404,409,422`. | W `accounts.support_assigned_to_account_id`,`audit_logs`; same transaction, actor derived. |
| ADM-04 | `POST /staff/accounts/{account_id}/support-notes` | Record authorized support interaction. | Assigned Customer Support Officer with `support.account.note`; explicit Admin/Super Admin permission. | `{note}` → audit/support event reference. | **Current Schema has no dedicated support-note table.** Do not store note in unrelated fields; blocked pending reviewed schema capability. | No database write until a supported record exists; protects sensitive support data. |
| ADM-05 | `POST /staff/accounts/{account_id}/status-transitions` | Suspend/reactivate account where authorized. | Super Admin or explicitly permissioned Admin; exact permission mapping pending. | `{activation_status,reason}` → account state. | Existing enum only; deactivation/closure retention policy unresolved; no account deletion; `200,401,403,404,409,422`. | W `accounts.activation_status`,`audit_logs`; lock and audit; disable until permission and account-lifecycle policy approval. |
| ADM-06 | `GET /staff/providers` | Search provider operational status. | Super Admin; assigned Verification/Operations role; Admin explicit permission. | Cursor/status/service/area → minimum provider data. | Purpose and assignment-scoped; private docs omitted; `200,401,403`. | R provider profiles/verification/services/coverage; do not return sensitive verification fields outside assigned case. |
| ADM-07 | `GET /staff/bookings` | Booking oversight. | Super Admin or assigned Operations Officer/authorized Admin. | Cursor/status/date/provider filters → operational list. | `operations.booking.read` and assignment; no cross-scope location exposure; `200,401,403,422`. | R bookings/history and related service; scope filtering before pagination. |
| ADM-08 | `POST /staff/bookings/{booking_id}/provider-assignments` | Assign or reassign a provider before booking confirmation. | Super Admin or assigned Operations Officer with approved `operations.booking.update`; Admin only explicit permission. | `{provider_profile_id,reason,expected_current_provider_profile_id?}` → booking/provider state. | Target must be approved and eligible; only permitted pre-confirmation state; authorization map pending approval; `200,401,403,404,409,422`. | W `bookings.provider_profile_id`,`audit_logs` atomically; capture old/new provider and reason; lock and recheck; idempotency required. |
| ADM-09 | `POST /staff/bookings/{booking_id}/operational-actions` | Perform explicitly permitted intervention. | Super Admin or assigned Operations Officer with `operations.booking.update`; Admin explicit permission. | `{action,reason}` → resulting state. | Only existing valid transitions and approved action; no automatic refund/penalty; `200,401,403,404,409,422`. | W booking/status history/audit atomically; reason required; idempotency required. |
| ADM-10 | `GET /staff/reports/operations` | Report requests, bookings, provider coverage and cases. | Super Admin, Operations Officer assigned scope, or explicit Admin permission. | Date/filter/page parameters → aggregate rows. | Definitions and date boundaries returned; no sensitive free-text export; `200,401,403,422`. | Read-only aggregates from existing tables; consistent snapshot and scoped queries. |
| ADM-11 | `GET /staff/service-areas` | List configured pilot areas. | Customer/provider safe active list; staff operational view. | No body → area records. | Only initial approved areas unless expansion approved; `200,401,403`. | R `pilot_areas`; no write for clients. |
| ADM-12 | `POST /staff/service-areas` | Add or configure service area. | Super Admin or explicitly permissioned catalogue/area staff. | `{name,state,country_code,is_active?}` → area. | New geography requires Founder approval; route blocked for unapproved expansion; `201,401,403,409,422`. | W `pilot_areas`, audit; no deletion of referenced area. |

### P. Staff, roles and permissions

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| RBAC-01 | `GET /staff` | List staff accounts within authorized administration. | Super Admin; Admin only with explicit permission. | Cursor → staff-safe identity/active role summary. | No private user fields; `200,401,403`. | R `accounts`,`account_roles`,`roles`; sensitive read audit as required. |
| RBAC-02 | `POST /staff/{account_id}/roles` | Assign a staff role. | Super Admin with `staff.roles.manage`. | `{role_id,reason?}` → assignment. | Staff account, approved role, no self-grant; permission mapping not active pending Founder approval; `201,401,403,404,409,422`. | W `account_roles`,`role_assignment_history`,`audit_logs` atomically; idempotency required. |
| RBAC-03 | `PATCH /staff/{account_id}/roles/{assignment_id}` | Revoke/change active staff role. | Super Admin with `staff.roles.manage`. | `{action:"CHANGE"|"REVOKE",new_role_id?,reason?}` → active roles/history. | Actor cannot grant to self; preserve prior assignment; `200,401,403,404,409,422`. | W revoke old row, insert new if changed, append history/audit atomically. |
| RBAC-04 | `GET /staff/permissions` | Read permission codes and approved assignments. | Super Admin; explicitly authorized auditor. | Cursor → permission catalog and mapping status. | Do not imply proposed mapping is active; `200,401,403`. | R `permissions`,`role_permissions`,`roles`; mapping remains pending Founder approval. |
| RBAC-05 | `PUT /staff/roles/{role_id}/permissions` | Change explicit role-permission mapping. | Super Admin with role-management authority, only after Founder approval of mapping. | `{permission_codes[],reason}` → active mapping. | **Blocked until matrix is Founder-approved.** No permissions inferred from role title; `409` while pending. | W `role_permissions`,`audit_logs`; transaction, no self-escalation, changes traceable. |
| RBAC-06 | `GET /staff/{account_id}/role-history` | Inspect role changes. | Super Admin or approved `audit.read` scope. | Cursor → actor, prior/new role, action, reason/time. | Read-only; `200,401,403,404`. | R `role_assignment_history`; audit-log access controlled. |

### Q. File and storage management

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| FILE-01 | `POST /files/upload-authorizations` | Authorize a private upload. | Authenticated owner/participant or assigned staff for the typed parent. | `{owner_entity_type,owner_entity_id,file_category,file_name,mime_type,size_bytes}` → upload authorization and opaque upload ID. | Validate actual parent relationship, category allowlist, per-category size, private bucket and approved file controls; limits pending Founder approval; `201,401,403,404,409,413,415,422,503`. | No final `storage_files` row yet; server authorizes private Storage staging path; idempotency required; never trust client MIME/name. |
| FILE-02 | `POST /files/{upload_id}/finalizations` | Verify upload and commit file metadata. | Upload owner and same authorized parent scope. | `{}` → file metadata ID/status. | Inspect bytes/signature, actual size/type, checksum and malware scan; unavailable/failed scan remains quarantined; `201,401,403,404,409,422,503`. | W `storage_files` and typed-link table; finalization metadata + relation atomic; no success before both succeed; idempotency required. |
| FILE-03 | `GET /files/{file_id}` | Read safe file metadata. | Owner, linked participants, or assigned staff by purpose. | No body → category, type, size, state, creation time. | No object path for unauthorized users; `200,401,403,404`. | R `storage_files` through typed-parent check; sensitive access audited. |
| FILE-04 | `POST /files/{file_id}/signed-downloads` | Create short-lived private download URL. | Owner/linked party/assigned authorized staff. | `{}` → URL and expiry. | Fresh parent/assignment check; finalized, nondeleted, no hold violation; maximum five-minute lifetime; `200,401,403,404,409,503`. | R file metadata; Storage signed URL generated only server-side; URL is bearer secret, redact from logs. |
| FILE-05 | `DELETE /files/{file_id}` | Request authorized archival/removal. | Owner or authorized staff only if retention policy permits. | `{reason}` → restricted/deleted state or blocked response. | No hard delete; retention policy and account deletion are unresolved; preservation hold blocks; endpoint disabled until policy approved; `409` while unresolved. | Future permitted action updates `storage_files.deleted_at` and audit; object and metadata retention must remain consistent. |
| FILE-06 | `POST /files/{file_id}/restrictions` | Restrict access to a file under approved case/retention action. | Authorized staff with assignment and permission. | `{reason}` → access state. | Exact policy unresolved; never change public access or remove preservation hold without authorization; `200,401,403,404,409`. | W `storage_files` access/hold fields only through trusted operation; audit required. |

### R. Audit, system health and operational monitoring

| ID | Method / path | Purpose | Authorization | Request → response | Validation / statuses | Database mapping, transaction, audit, idempotency and security |
|---|---|---|---|---|---|---|
| OBS-01 | `GET /staff/audit-events` | Search authorized audit records. | Super Admin or explicit `audit.read`; assigned-case auditors limited to scope. | Cursor/filter by actor/action/target/time/outcome → redacted events. | Read-only; no arbitrary metadata secrets; `200,401,403,422`. | R `audit_logs`; access itself monitored; bounded time range. |
| OBS-02 | `POST /internal/audit-events` | Not a public route; backend records required audit events. | Internal trusted operation only. | Domain event context derived by server → persisted audit ID. | Reject client-supplied actor/trusted metadata; no generic public audit-write endpoint. | W `audit_logs` in the same transaction as sensitive mutation; append-only; operational detail in §12. |
| OBS-03 | `GET /health/live` | Liveness probe. | Public or infrastructure allowlist; returns no dependency details. | No body → `{status:"ok"}`. | No secrets or environment info; `200,503`. | No database read; no audit. |
| OBS-04 | `GET /health/ready` | Readiness probe. | Infrastructure/internal network; staff diagnostic view requires authorization. | No body → ready/degraded dependency flags. | Redacted public response; `200,503`. | Bounded dependency checks; no credentials or raw exception disclosure. |
| OBS-05 | `GET /staff/operations/metrics` | Read API performance and delivery indicators. | Super Admin or explicit operations/diagnostics permission. | Time window → aggregate latency/error/dependency metrics. | No raw tokens, chat bodies, private documents or unrestricted logs; `200,401,403,422`. | Monitoring backend; not a business-table mutation endpoint. |
| OBS-06 | `GET /staff/security-events` | Review authentication, authorization and security audit events. | Super Admin or explicit `audit.read`; assigned-case auditors limited to scope. | Cursor/time/actor/outcome filters → redacted events. | No tokens, credentials or sensitive payloads; `200,401,403,422`. | R `audit_logs`; filtered event types, read-only and access-controlled. |
| OBS-07 | `GET /staff/operations/logs` | Read authorized operational diagnostics. | Super Admin or explicitly permissioned operations/diagnostics staff. | Cursor/time/service/severity filters → redacted log summaries. | No direct log-store access from clients; no PII, secrets or chat/document contents; `200,401,403,422`. | Read from approved observability backend, not a new application table; access audited. |

## 6. Database Mapping and Integrity Contract

### 6.1 Existing table coverage

The endpoints above map only to existing schema entities. The complete 63-table
coverage is:

| Domain | Existing tables |
|---|---|
| Identity/RBAC | `accounts`, `roles`, `permissions`, `role_permissions`, `account_roles`, `role_assignment_history` |
| Profiles/verification | `customer_profiles`, `provider_profiles`, `individual_provider_profiles`, `registered_business_profiles`, `provider_verification_applications`, `provider_verification_events`, `provider_verification_documents` |
| Catalogue/locations | `service_categories`, `services`, `provider_services`, `pilot_areas`, `addresses`, `address_snapshots`, `provider_service_areas`, `provider_availability_windows`, `provider_unavailable_dates` |
| Requests/quotations/bookings | `quotation_requests`, `quotation_request_attachments`, `quotation_request_providers`, `quotations`, `quotation_versions`, `quotation_revision_requests`, `quotation_selections`, `bookings`, `booking_status_history`, `booking_schedule_proposals`, `booking_cancellations`, `booking_no_show_reports` |
| Jobs/direct payments | `job_completions`, `job_evidence`, `rectification_requests`, `rectification_events`, `direct_payment_records`, `payment_status_history` |
| Commission/billing | `commission_rates`, `commission_records`, `commission_status_history`, `provider_monthly_commissions`, `commission_statements`, `commission_statement_items`, `commission_invoices`, `commission_invoice_items`, `provider_commission_payments` |
| Reviews/communications/complaints | `ratings`, `rating_edit_history`, `chat_threads`, `chat_messages`, `chat_message_reports`, `voice_call_records`, `complaints`, `complaint_assignments`, `complaint_events` |
| Notifications/files/audit | `notifications`, `notification_outbox`, `push_device_tokens`, `storage_files`, `audit_logs` |

`voice_call_records` is the remaining existing table in the 63-table inventory.
No voice-call API is proposed: the PRD does not define an MVP voice-call
workflow and the Architecture leaves any call technology unresolved.

### 6.2 Read/write and relationship enforcement

- All write requests are command-oriented and execute through the domain
  service and narrow database operation. Authenticated clients do not receive
  generic base-table write privileges.
- Read paths must follow Schema §22 RLS policy matrix. Use typed projections
  for mixed-scope rows, especially published reviews and customer-visible
  complaint updates. Never grant a broad base-table read solely to simplify
  an endpoint.
- Apply existing PK/FK/unique/composite constraints and the ERD's 143 scalar
  FK plus 7 composite-FK register. All deletes are restricted or soft-removal
  flows; no ordinary API physically deletes referenced business history.
- Cross-row lifecycle constraints require the named constraint triggers or
  transaction checks in Schema §8 and ERD §3. These include quotation
  selection/version/request ownership, booking conversion, provider subtype,
  chat participants, complaint parent/submitter, rating eligibility,
  evidence/file parent, commission source/rate/summary, statement line,
  invoice source and provider-payment target integrity.
- Key composite/unique integrity that API writes must preserve includes:
  account-owned address references on quotation requests/bookings;
  quotation/request/provider matching in routing and selection;
  quotation/version matching; booking/provider matching for commission;
  rating/reported-review matching to the same booking; commission rate ID and
  snapshot triple matching; one summary per provider/month; one statement per
  summary; one invoice per statement; and one selected quotation/booking per
  quotation request/selection. Payment allocation must populate exactly one
  target, match the provider, and use the invoice whenever one exists.
- Named trigger-dependent checks in Schema include
  `ct_quotation_selection_integrity`, `ct_booking_selection_integrity`,
  `ct_quotation_current_version_integrity`, `ct_address_snapshot_owner`,
  `ct_provider_subtype_integrity`,
  `ct_provider_verification_document_integrity`, `ct_chat_participants`,
  `ct_rating_customer_eligibility`,
  `ct_complaint_parent_and_submitter`, `ct_job_evidence_owner`,
  `ct_storage_parent_integrity`, `ct_commission_source_integrity`,
  `ct_commission_rate_approval_integrity`,
  `ct_commission_statement_item_integrity`, and
  `ct_invoice_source_integrity`. These are design requirements and remain
  unimplemented/unverified.
- Transaction boundaries are mandatory for status + history + audit,
  verification decision + event, quotation selection + booking conversion,
  completion confirmation + commission eligibility, draft issuance,
  invoice copy, carry-forward, payment confirmation + all reconciled totals,
  role assignment + history, file finalization + typed link, and complaint
  event + visibility.
- List filters and sort orders must align with the indexes documented in the
  Schema; inspect query plans and workload before release. Any missing index
  is a proposed schema change requiring review, not an API-time workaround.
- Database views/functions, RLS policies, constraints, RPCs and triggers
  described by the source documents are design requirements only. They have
  not been deployed or verified.

### 6.3 Missing schema capabilities: blocked, not invented

| Capability needed by requested API | Current schema gap | Handling |
|---|---|---|
| Bilateral booking scope/price change history | No typed proposal/confirmation history table or equivalent persisted fields | BKG-14/15 blocked pending schema review; do not overwrite agreed booking snapshot. |
| Provider rejection of instant booking | `booking_status_enum` has no rejection value and no approved semantic mapping | BKG-05 blocked pending review; do not reuse `CANCELLED` or add a status in this API document. |
| Explicit booking provider-assignment history | Booking stores the current provider but has no typed provider-assignment history table | ADM-08 is limited to authorized pre-confirmation changes and requires audited old/new provider details; schema review is required if persistent relational history beyond `audit_logs` is required. |
| Commission payment evidence | No typed payment-to-file relationship or payment evidence file category | PAY-02 blocked pending schema review. |
| Notification preferences | No preference table or fields | NOT-05/06 blocked pending schema review. |
| Per-participant chat read cursor | `chat_messages` has no recipient/read cursor record | CHAT-06 blocked pending schema review. |
| Dedicated support notes | No support-note entity | ADM-04 blocked; do not misuse complaint events or audit metadata. |
| General idempotency storage | Only specific idempotency fields/unique constraints exist | Implement safe existing unique constraints; any general durable store requires technical/schema review. |
| Commission-payment rejection lifecycle | `commission_payment_status_enum` has no `REJECTED` value | PAY-07 disabled; do not add or simulate a new status. |
| Customer quotation rejection | Existing quote/provider response enums have no distinct customer-declined state | QUO-13 blocked pending schema/workflow review; do not use provider rejection or withdrawal values. |
| Commission dispute case link | No direct typed relation from commission to complaint | Preserve audit/history; case linkage policy remains unresolved, do not invent FK. |

## 7. Commission, Payment and Billing Safety

1. The commission rate is 2% for MVP. Rate changes require the separately
   authenticated designated Founder and a new approved rate row; the
   Super Admin role alone is not Founder authority.
2. Commission is calculated from the final agreed service amount in MYR,
   excluding tips and separately recorded expenses outside the agreed price,
   using PostgreSQL `NUMERIC` and the Schema's two-decimal rounding rule.
3. Only a completed booking following customer or authorized Admin
   confirmation of the latest completion submission can create a liability.
   The trusted database operation captures immutable `eligible_at`; the API
   never accepts this timestamp or a rate/amount snapshot from the client.
4. Historical rate, basis, amount, effective date and eligibility timestamp
   are immutable. Never recalculate from the current rate.
5. Billing cutoff is the last calendar day at 11:59:59 PM MYT; the
   implementation uses next-month midnight as an exclusive boundary to
   include the full final second. Actual billing period may differ from
   eligibility month and must remain traceable.
6. Pre-invoice dispute blocks statement/invoice issuance. A post-invoice
   dispute keeps the original invoice and liability links immutable and
   blocks payment confirmation until resolved; collection resumes only through
   the original invoice.
7. Carry-forward is only for a liability absent from every issued invoice and
   without confirmed monthly-balance settlement. It preserves original
   eligibility and financial snapshots, updates summary assignment/totals
   atomically and is audited. If the next available period has already been
   issued, hold; do not select an unapproved substitute period.
8. Invoice allocation is authoritative whenever an invoice exists. A
   monthly-balance allocation is permitted only when no invoice exists for
   that summary. One liability cannot be settled through both paths.
9. A payment must equal the full positive remaining amount. Partial and
   overpayment are unsupported. `PENDING_CONFIRMATION`, `DISPUTED` and
   `UNDER_INVESTIGATION` are not confirmed settlement and never mark a
   liability, statement, invoice or summary `PAID`.
10. A statement is `PAID` only after full confirmed settlement through its
    invoice whenever one exists, otherwise through full confirmed
    monthly-balance settlement for the same liability and summary. A draft
    statement cannot be paid.
11. `CLOSED` is not `PAID`. Under ordinary operations only fully settled
    statements and monthly summaries may close. Unpaid records cannot be
    administratively closed until a separate Founder-approved policy exists.
    Any future exception must leave the outstanding liability explicitly
    recorded, traceable and recoverable; no closure may waive or erase it.
12. `CANCELLED_DRAFT` applies only to a statement line. It neither cancels nor
    waives liability, changes the parent statement status, nor changes
    commission/payment state; the parent remains `DRAFT` unless an independently
    approved cleanup process applies.
13. Issued invoices/statements and their included lines are immutable.
    Ordinary invoice cancellation/replacement, refunds, adjustments,
    waivers, settlement reversals, and post-settlement dispute corrections
    are disabled pending the required Founder-approved policy.
14. Customer-to-provider service payment is a separate party statement.
    It is not a platform payment gateway and never creates commission
    eligibility by itself.

### 7.1 Cross-entity settlement reconciliation matrix

| Monthly summary / invoice / payment state | Permitted action | Result |
|---|---|---|
| `OPEN`, with or without an issued statement, no invoice, positive outstanding, no unresolved commission dispute | Accept one monthly-balance payment only for the full outstanding amount; staff confirms after verification. | On full confirmation, settle each liability assigned to that summary; if an issued statement represents the same liabilities, reconcile it to `PAID`. |
| `OPEN` with invoice already created/issued | Invoice-targeted payment only; monthly-balance allocation is forbidden. | Invoice remains the sole authoritative collection path. |
| `INVOICED` or invoice `OVERDUE` | Invoice-targeted full payment only; do not allocate to summary. | Invoice, related statement, commission records and summary become `PAID` only after full confirmation and no other assigned liability remains outstanding. |
| Any target with payment `PENDING_CONFIRMATION` | No `PAID` transition. | Keep payment pending and liability outstanding. |
| Any target with payment `DISPUTED` or `UNDER_INVESTIGATION`, or a disputed commission | No confirmation/issuance while blocked. | Preserve outstanding liability and authoritative target; resolve under approved policy before continuing. |
| Already fully settled target or liability | Reject any second allocation, duplicate invoice or alternate settlement route. | Preserve one authoritative confirmed settlement. |
| Any unpaid `OPEN`, `INVOICED` or `OVERDUE` statement/summary | No ordinary administrative close. | Keep liability explicitly recorded; `CLOSED` is not payment. |
| Issued invoice/statement with an un-invoiced liability discovered later | Carry only if absent from every issued invoice, not confirmed by monthly balance, and if an issued statement line exists it is `EXCLUDED`; destination period must be available. | Reassign atomically with immutable original snapshot and audit; carry-forward itself is not settlement. |

### 7.2 Commission and billing status transitions

- Commission starts `OUTSTANDING`; statement issue moves included eligible
  records to `STATEMENTED`. A full confirmed monthly-balance settlement may
  move an `OUTSTANDING` record directly to `PAID` only when no invoice exists.
- `STATEMENTED` can become `PAID` only through the full confirmed invoice
  allocation whenever an invoice exists, or monthly-balance settlement only
  when no invoice exists and the settlement covers the same liability.
  `PENDING_CONFIRMATION`, `DISPUTED`, and `UNDER_INVESTIGATION` never qualify.
- `DISPUTED` is a hold, not a waiver. Resolution may restore the still-eligible
  record to its pre-dispute `OUTSTANDING` or `STATEMENTED` state under the
  approved process; an invoiced record retains the same invoice linkage.
  `ADJUSTED` and reversal/reopening paths remain blocked pending approved
  policy. A settled `PAID` record is not silently reopened.
- `OVERDUE` is derived only after an approved due rule; it never confirms
  payment. Exact due dates/thresholds remain `PENDING FOUNDER DECISION`.
- Statement transitions are `DRAFT -> ISSUED`, then `ISSUED -> OVERDUE`
  under approved policy, and full-confirmed `ISSUED/OVERDUE -> PAID`.
  `PAID -> CLOSED` is allowed only after full settlement under ordinary
  operations. A DRAFT statement cannot become PAID or serve as a settlement
  target.
- Monthly summary transitions are `OPEN -> INVOICED` on invoice issuance,
  `OPEN -> PAID` only by full confirmed monthly-balance settlement with no
  invoice, `INVOICED/OVERDUE -> PAID` only after all liabilities assigned to
  the summary are fully confirmed through their authoritative path, and
  `PAID -> CLOSED` only after full settlement. Carry-forward is not payment.
- Invoice state remains `ISSUED`/`OVERDUE` until full confirmed invoice
  settlement; `CANCELLED` is not available in ordinary operations. No
  cancellation or replacement route may remove the liability.
- `CANCELLED_DRAFT` changes only a DRAFT statement line. Parent statement
  remains `DRAFT` absent a separately approved cleanup flow; commission,
  payment and monthly-summary liability are unchanged.

## 8. Security and Data Protection

- **Authentication:** Validate Supabase JWTs server-side, account state and
  token expiry; protect staff sessions with approved MFA; apply brute-force
  and abuse controls.
- **Authorization:** Use default-deny role/permission checks, ownership,
  participant, assignment and field-level scope. Hidden UI is not a control.
- **RLS:** Apply independently at PostgreSQL; derive identity from the
  authenticated Supabase session. Backend authorization and RLS are
  defense-in-depth, not substitutes. Never trust a client-supplied owner ID,
  role, permission, case assignment or status.
- **Privileges:** Keep Supabase service-role credentials server-only; no
  generic service-role proxy. Use narrow operation-specific routines,
  minimal grants, `SECURITY DEFINER` only where reviewed, fixed safe
  `search_path`, no dynamic SQL, and explicit audit.
- **Injection/XSS:** Parameterized SQL only; allowlisted order/filter
  expressions; context-encode user text; sanitize rich content if later
  supported. Do not render user text as HTML.
- **CSRF/CORS:** If browser auth uses cookies, apply SameSite, anti-CSRF token
  and Origin checks to state-changing requests. If bearer-only, do not store
  bearer tokens in ambient cookies; use strict CORS allowlists and never treat
  CORS as authorization.
- **Rate limiting:** Throttle authentication, registration, recovery,
  verification, message/report creation, uploads, review/complaint creation
  and expensive searches. Apply account/IP/device signals without returning
  sensitive enforcement data.
- **Privacy:** Minimize customer precise location and provider contact data;
  never return identity/business verification documents publicly. Customer
  complaint endpoints return only explicitly customer-visible updates;
  internal notes and evidence metadata remain staff-only.
- **Storage:** Private buckets, server-issued short-lived signed URLs (at most
  five minutes for downloads), parent/assignment authorization on each
  access, private quarantine until byte/MIME/size/malware verification, and
  fail closed if scanning is unavailable. Proposed file controls remain
  pending Founder approval.
- **Audit:** Record actor, target, action, outcome, timestamp, correlation ID
  and reason where required. Audit/history is append-only; no client or staff
  endpoint may edit/delete it.
- **Secrets/data:** Redact access/refresh tokens, device tokens, signed URLs,
  password/reset proofs, document contents, chat content and unnecessary
  personal data from logs. Encrypt in transit/at rest.
- **Retention:** Account deletion, file/chat retention, audit retention and
  legal/privacy review remain pre-launch requirements, not implemented
  policies in this specification.

## 9. API Workflows — Mermaid Sequence Diagrams

Diagrams are structural design illustrations, not implementation evidence.

### 9.1 Customer registration and login

```mermaid
sequenceDiagram
  actor Customer
  participant App as Customer App
  participant API as API v1
  participant Auth as Supabase Auth
  participant DB as PostgreSQL
  Customer->>App: Submit registration
  App->>API: POST /auth/register
  API->>Auth: Create identity and send verification
  Auth-->>API: Auth subject
  API->>DB: Create account and customer profile
  DB-->>API: Account state
  API-->>App: Safe registration result
  Customer->>App: Submit credentials
  App->>API: POST /auth/login
  API->>Auth: Authenticate
  Auth-->>API: Session and subject
  API->>DB: Resolve account and activation state
  DB-->>API: Authorized account context
  API-->>App: Session result
```

### 9.2 Provider registration and verification

```mermaid
sequenceDiagram
  actor Provider
  actor Reviewer as Assigned Verification Officer
  participant App as Provider App
  participant API as API v1
  participant DB as PostgreSQL
  participant Storage as Private Storage
  Provider->>App: Register and choose provider type
  App->>API: Create provider profile
  API->>DB: Create profile, subtype and DRAFT application
  Provider->>App: Upload required evidence
  App->>API: Authorize upload and finalize
  API->>Storage: Verify private object and scan
  API->>DB: Link verified metadata to application
  Provider->>App: Submit application
  App->>API: Submit verification application
  API->>DB: Record SUBMITTED state and event
  Reviewer->>API: Review assigned application and decide
  API->>DB: Validate permission; record decision and audit
  API-->>App: Provider status (no booking eligibility before approval)
```

### 9.3 Customer instant booking

```mermaid
sequenceDiagram
  actor Customer
  actor Provider
  participant App as Customer App
  participant API as API v1
  participant DB as PostgreSQL
  participant Outbox as Notification Outbox
  Customer->>App: Choose active service, area and address
  App->>API: Create instant booking request
  API->>DB: Check service mode, provider approval, coverage and ownership
  API->>DB: Insert booking, address snapshot and status history
  API->>Outbox: Persist request notification atomically
  API-->>App: REQUEST_PENDING
  Provider->>API: Accept or reject request
  API->>DB: Lock and validate booking transition
  API-->>Customer: Provider response
  Customer->>API: Confirm schedule proposal
  Provider->>API: Confirm schedule proposal
  API->>DB: Record schedule and BOOKING_CONFIRMED
```

### 9.4 Customer quotation request

```mermaid
sequenceDiagram
  actor Customer
  participant App as Customer App
  participant API as API v1
  participant DB as PostgreSQL
  Customer->>API: Submit request, service and address
  API->>DB: Validate service mode, ownership and pilot area
  API->>DB: Store request and immutable address snapshot
  API->>DB: Route to eligible approved providers
  API-->>App: OPEN request status
  Note over API,DB: Request is not a booking and creates no payment
```

### 9.5 Provider quotation submission and customer acceptance

```mermaid
sequenceDiagram
  actor Provider
  actor Customer
  participant API as API v1
  participant DB as PostgreSQL
  Provider->>API: Submit quotation scope, price and terms
  API->>DB: Verify invitation and provider approval
  API->>DB: Insert immutable quotation version with 14-day default
  Customer->>API: Select one quotation and version
  API->>DB: Lock request and verify unexpired eligible offer
  API->>DB: Insert unique selection; begin schedule confirmation
  Provider->>API: Confirm schedule
  API->>DB: Convert selection to at most one booking
  API-->>Customer: Booking confirmed only after schedule confirmation
```

### 9.6 Booking completion and commission eligibility

```mermaid
sequenceDiagram
  actor Provider
  actor Customer
  participant API as API v1
  participant DB as PostgreSQL
  Provider->>API: Submit completion notes and finalized evidence
  API->>DB: Store completion submission and status history
  Customer->>API: Confirm latest completion submission
  API->>DB: Lock booking and validate completion eligibility
  DB->>DB: Capture eligible_at and immutable 2% snapshot
  DB-->>API: Commission record (if policy conditions pass)
  API-->>Customer: Completion outcome
  Note over DB: Direct service payment does not establish commission eligibility
```

### 9.7 Monthly commission statement generation

```mermaid
sequenceDiagram
  participant Job as Trusted Billing Job
  participant API as API v1
  participant DB as PostgreSQL
  Job->>API: Reconcile provider and billing month
  API->>DB: Lock summary and all eligible source commissions
  DB->>DB: Apply MYT cutoff and verify immutable liability snapshots
  DB->>DB: Block if pre-invoice dispute or missing liability
  DB->>DB: Create/reconcile DRAFT statement and lines
  Job->>API: Request statement issue
  API->>DB: Revalidate complete population under lock
  DB->>DB: Issue immutable statement and mark included records STATEMENTED
  API-->>Job: Issued statement result
```

### 9.8 Invoice generation

```mermaid
sequenceDiagram
  actor Staff as Authorized Commission Staff
  participant API as API v1
  participant DB as PostgreSQL
  Staff->>API: Request invoice from issued statement
  API->>DB: Validate permission and lock monthly summary
  DB->>DB: Reject if already paid, disputed or monthly-balance settled
  DB->>DB: Copy included immutable statement lines
  DB->>DB: Create one issued invoice and update summary state
  API-->>Staff: Invoice reference and full amount
  Note over DB: No invoice replacement or amendment in ordinary operations
```

### 9.9 Provider payment recording and verification

```mermaid
sequenceDiagram
  actor Provider
  actor Staff as Authorized Verifying Staff
  participant API as API v1
  participant DB as PostgreSQL
  Provider->>API: Record provider-to-WeFix commission payment
  API->>DB: Validate full amount and authoritative target
  DB->>DB: Store PENDING_CONFIRMATION payment record
  Staff->>API: Confirm externally verified full settlement
  API->>DB: Lock target, payment and commission rows
  DB->>DB: Reject disputes, partial amount or duplicate settlement
  DB->>DB: Confirm payment and reconcile statuses atomically
  API-->>Provider: Confirmed full settlement result
```

### 9.10 Payment allocation and reconciliation

```mermaid
sequenceDiagram
  participant API as API v1
  participant DB as PostgreSQL
  participant Invoice as Invoice allocation
  participant Balance as Monthly-balance allocation
  API->>DB: Read monthly summary under lock
  alt Invoice exists
    DB->>Invoice: Require invoice as sole target
    Invoice->>DB: Confirm full invoice amount only
  else No invoice exists
    DB->>Balance: Permit full monthly-balance settlement
    Balance->>DB: Confirm full summary balance only
  end
  DB->>DB: Reconcile liability, payment, statement and summary
  DB-->>API: PAID only if full confirmed and no dispute
  Note over DB: One liability can never settle through both paths
```

### 9.11 Customer complaint submission and resolution

```mermaid
sequenceDiagram
  actor Customer
  actor Officer as Assigned Complaint Officer
  participant API as API v1
  participant DB as PostgreSQL
  Customer->>API: Submit complaint with booking or request parent
  API->>DB: Validate exactly one parent and participant relationship
  DB->>DB: Create complaint and audit/event record
  Officer->>API: Read assigned case and internal evidence
  API->>DB: Check assignment and complaint permissions
  Officer->>API: Add internal note and resolution decision
  API->>DB: Append staff-only event
  Officer->>API: Publish customer-safe status update
  API->>DB: Append explicitly visible update
  API-->>Customer: Return safe update only
```

### 9.12 Customer review submission and publication

```mermaid
sequenceDiagram
  actor Customer
  actor Moderator as Assigned Review Moderator
  participant API as API v1
  participant DB as PostgreSQL
  Customer->>API: Submit score and required written review
  API->>DB: Lock booking and latest completion
  DB->>DB: Check eligibility, no unresolved hold, unique booking/rater
  DB->>DB: Store review as HIDDEN
  Moderator->>API: Publish or keep hidden with reason
  API->>DB: Check review.moderate and assignment
  DB->>DB: Append moderation audit and set visibility
  Customer->>API: Read provider reviews
  API->>DB: Call safe published-review projection
  DB-->>Customer: Published projection without reviewer/booking IDs
```

Visual rendering has not been verified; the repository environment has no
confirmed Mermaid renderer. Structural checks are required before the
specification is considered document-complete.

## 10. Central API Error Catalogue

| Code | HTTP | Meaning / trigger | Expected client behavior |
|---|---:|---|---|
| `AUTHENTICATION_REQUIRED` | 401 | Token missing/invalid/expired. | Re-authenticate; do not retry unchanged token. |
| `INVALID_CREDENTIALS` | 401 | Auth rejected credentials without revealing account existence. | Show generic sign-in failure. |
| `ACCOUNT_SUSPENDED` | 403 | Account state blocks the operation. | Stop protected actions; use approved support route. |
| `PERMISSION_DENIED` | 403 | Missing role permission, ownership or assignment. | Do not retry with another guessed ID. |
| `INSUFFICIENT_PERMISSION` | 403 | Required permission code is absent or not approved/active. | Treat as blocked; contact authorized administrator. |
| `RESOURCE_NOT_FOUND` | 404 | Missing or intentionally concealed out-of-scope resource. | Refresh only the authorized collection. |
| `RESOURCE_ALREADY_EXISTS` | 409 | Unique resource/relationship already exists. | Use existing resource or resolve conflict. |
| `VALIDATION_ERROR` | 422 | Field or business validation failed. | Correct specified fields. |
| `IDEMPOTENCY_CONFLICT` | 409 | Same key reused with different normalized payload. | Submit a new key only for a genuinely new action. |
| `STALE_STATE` | 409 | Resource changed since client read. | Reload and choose an allowed current action. |
| `PROVIDER_NOT_VERIFIED` | 403 | Provider is not approved/eligible. | Complete verification; no booking acceptance. |
| `BOOKING_NOT_AVAILABLE` | 409 | Request or schedule is no longer available. | Refresh discovery or propose another time. |
| `QUOTATION_EXPIRED` | 410 | Quote validity elapsed. | Request a fresh quotation. |
| `BOOKING_ALREADY_COMPLETED` | 409 | Completion transition already committed. | Read current completion; do not resubmit. |
| `REVIEW_NOT_ELIGIBLE` | 409 | Booking/completion/no-show/rectification state disallows review. | Resolve the underlying service case; do not retry unchanged. |
| `REVIEW_ALREADY_SUBMITTED` | 409 | Unique review for booking/customer exists. | Read own review; edit is disabled absent approved policy. |
| `COMMISSION_ALREADY_RECORDED` | 409 | Booking already has its unique commission record. | Read existing immutable liability. |
| `COMMISSION_DISPUTED` | 409 | Dispute blocks issuance or payment confirmation. | Await authorized resolution; no alternate settlement path. |
| `STATEMENT_ALREADY_ISSUED` | 409 | Statement is immutable or already issued. | Read issued statement; do not regenerate. |
| `INVOICE_ALREADY_EXISTS` | 409 | Statement has authoritative invoice. | Use that invoice; no replacement endpoint. |
| `PAYMENT_PENDING` | 409 | Payment not fully confirmed. | Do not display as paid; await verification. |
| `PAYMENT_ALLOCATION_CONFLICT` | 409 | Wrong/duplicate settlement target or target already settled. | Use invoice if one exists; contact finance staff. |
| `FULL_PAYMENT_REQUIRED` | 422 | Amount is not exactly full outstanding balance. | Submit correct full amount; partials unsupported. |
| `CLOSED_LIABILITY_REMAINS` | 409 | Attempt to close unpaid record under ordinary operations. | Keep record open; closure is not payment. |
| `SCHEMA_CAPABILITY_UNAVAILABLE` | 409 | Requested feature lacks an existing reviewed persistence capability. | Do not retry; await schema review. |
| `FOUNDER_DECISION_REQUIRED` | 409 | Operation depends on an unresolved Founder policy/configuration. | Keep operation disabled pending approval. |
| `FILE_TYPE_NOT_ALLOWED` | 415 | Detected content type not in approved allowlist. | Upload an allowed file type. |
| `FILE_TOO_LARGE` | 413 | Actual object exceeds approved category limit. | Reduce file size within approved limit. |
| `FILE_SCAN_UNAVAILABLE` | 503 | Malware scan not available; file remains quarantined. | Retry later; do not access file. |
| `RATE_LIMIT_EXCEEDED` | 429 | Request limit exceeded. | Retry only after server-provided delay. |
| `DEPENDENCY_UNAVAILABLE` | 503 | Auth, database, Storage, Maps or required dependency unavailable. | Retry safely using idempotency key where applicable. |
| `INTERNAL_ERROR` | 500 | Unexpected server failure. | Retry only if safe; supply correlation ID to support. |

## 11. Observability and API Operations

- Assign a UUID request/correlation ID at ingress; echo it in success/error
  `meta` and propagate it through internal services and outbox events.
- Emit structured JSON logs with route template, method, status, latency,
  account pseudonymous identifier where allowed, dependency outcome and
  correlation ID. Do not log request bodies by default.
- Redact Auth credentials, reset/verification proofs, signed URLs, push
  tokens, file contents, precise locations where unnecessary, complaint
  internal notes and chat content.
- Monitor request volume/latency/error rate, authentication failures,
  authorization denials, DB transaction/constraint failures, RLS denial
  rates, file scanning/storage results, notification delivery and billing
  reconciliation exceptions.
- Audit events are immutable business/security records in `audit_logs`.
  Technical logs and metrics are separate, access-restricted operational
  systems; no new database table is implied.
- `/health/live` reveals only process health. `/health/ready` is network
  restricted or redacted and does not reveal credentials or detailed
  infrastructure configuration.
- Alert thresholds, on-call ownership, log retention, audit retention, SLO,
  availability, capacity and performance thresholds remain undefined and
  require technical/operational approval.
- Deprecate `/api/v1` routes only after a successor version, client migration
  window, owner, dates and security review are published. Maintain old behavior
  during the announced period; do not silently repurpose a v1 route.

## 12. Implementation Dependencies and Outstanding Decisions

### Pending Founder decision / approval

- Approve the six-role permission matrix before any role grants are active.
- Configure and verify exactly one deployment-designated Founder approver
  before commission-rate changes are enabled.
- Approve category-specific file limits/MIME controls and production scanning
  defaults.
- Decide quote expiry timezone/boundary details, schedule timezone behavior,
  and the exact supported availability interpretation where a business rule
  is required.
- Decide commission outcomes for cancellation, no-show, incomplete work and
  rectification; these remain fail-closed with no collectible liability.
- Decide overdue thresholds/due dates, commission dispute case linkage and
  post-settlement dispute outcome.
- Decide whether any exceptional administrative closure with an outstanding
  amount may ever be allowed. Until then only fully settled records close.
- Define retention/deletion/account-deactivation policies and permitted
  document deletion/access handling.

### Proposed schema/technical review required

- Persist bilateral scope/price-change proposals and confirmations without
  overwriting the original agreed snapshot.
- Add a typed relationship and allowed category if provider commission
  payment evidence is to be supported.
- Add notification preference persistence if notification preferences are
  required.
- Add participant read-cursor persistence if per-user chat read state is
  required.
- Define a dedicated support-note persistence mechanism rather than
  overloading audit or complaint events.
- Define a general idempotency persistence strategy if existing unique keys
  do not cover the operation.
- Clarify a provider commission payment rejection workflow; no `REJECTED`
  enum value currently exists.

### Deployment/implementation prerequisites

- Verify selected Supabase project PostgreSQL version (target recommendation
  PostgreSQL 17) and `btree_gist` extension support.
- Implement/test the Schema's RLS, grants, typed projections, triggers,
  transaction locks, state guards and indexes.
- Configure Supabase Auth, private Storage, malware scanning, Maps, FCM,
  environments, service credentials and alerting. None is claimed configured.
- Define exact request/response field limits, account verification,
  operational UAT, performance targets, RPO/RTO and monitoring ownership.

## 13. Implementation Readiness Assessment

**Design readiness: partial.** The document provides a proposed versioned REST
contract, module inventory, access boundaries, database mappings, high-risk
commission controls, error catalogue and workflows. It is not yet a
Founder-approved or implementation-ready production contract because the
permission map, several operational policies and multiple persistence
capabilities remain unresolved.

**Implementation status: pending.** No application code, API route, SQL
function, migration, database deployment, RLS policy, Storage configuration,
or frontend component was created by this specification. No endpoint is
claimed implemented or tested.

**Milestone 4.4 status:** Documentation work may be recorded as
`Done — Documentation Complete, Pending Technical Review and Founder Approval`
only after structural and cross-document validation succeeds. Milestone 4.5
and all subsequent milestones remain pending.