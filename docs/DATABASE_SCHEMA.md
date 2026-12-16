# WeFix Home — Database Schema Design

**Version:** v1.29
**Status:** Draft — Pending Technical Review and Founder Approval

### Revision History

| Version | Change Summary |
|---|---|
| v1.0 | Initial proposed PostgreSQL schema, relationship, constraint and RLS design. |
| v1.1 | Added quotation request provider response tracking and address snapshots; strengthened quotation, payment, verification, notification, push-token and role-assignment integrity; reviewed hybrid booking and completion/rectification modeling. |
| v1.2 | Corrected ERD cardinalities, strengthened booking-quotation integrity, added chat parent uniqueness, linked evidence to completion/rectification records, clarified RBAC separation and payment method status, and documented unresolved rating policy. |
| v1.3-v1.4 | Reconciled direct-payment scope and recorded the exclusion of in-app payment processing. |
| v1.5 | Removed excluded in-app payment tables and added the founder-approved 2% commission model, monthly statements/invoices, provider commission payments and status history. |
| v1.6 | Removed obsolete payment references and corrected commission monthly-summary, statement, invoice and payment-allocation relationships. |
| v1.7 | Strengthened commission provider ownership, duplicate billing/payment protection, invoice source integrity, and final cardinality/numbering consistency. |
| v1.8 | Corrected booking-provider commission ownership, invoice/source consistency, allocation duplicate protection, invoice issuance, financial reconciliation and commission eligibility lifecycle. |
| v1.9 | Reconciled invoice and monthly commission payment allocation, added two-decimal commission rounding and effective-rate integrity rules, and strengthened concurrent settlement validation. |
| v1.10 | Defined ROUND_HALF_UP commission rounding, invoice cancellation and reallocation rules, commission status transitions, and auditable provider-payment confirmation fields. |
| v1.11 | Separated monthly commission summary status from statement status and clarified full-payment reconciliation for invoice and monthly-summary allocations. |
| v1.12 | Added full outstanding-amount payment validation, monthly summary lifecycle rules, and consistent commission/statement/invoice status terminology. |
| v1.13 | Added overdue-invoice payment eligibility, renamed commission records to STATEMENTED, defined the commission statement lifecycle, and strengthened full-payment-only rules. |
| v1.14 | Restricted statement closure, added explicit cross-entity confirmed-payment reconciliation, and strengthened lifecycle consistency across commission records, statements, invoices and monthly summaries. |
| v1.15 | Clarified DRAFT statement settlement safety, full-payment reconciliation scope, and statement/summary closure constraints. |
| v1.16 | Hardened DRAFT statement handling after monthly-balance settlement, added source-status guards for billing and payment paths, and strengthened atomicity and concurrency controls. |
| v1.17 | Added safe DRAFT cleanup after monthly-balance settlement, reconciled commission reversal status references, and clarified issued statement and invoice creation/settlement relationships. |
| v1.18 | Added an auditable DRAFT item exclusion mechanism, separated eligibility and financial reversal semantics, and verified issued-statement monthly-balance settlement consistency. |
| v1.19 | Strengthened DRAFT item auditability and mutability rules, reversal and eligibility safeguards, PostgreSQL feasibility notes, and concurrency constraints. |
| v1.20 | Removed infeasible parent-status partial indexes, clarified eligibility/reversal lifecycle and DRAFT cancellation behavior, and aligned PostgreSQL constraints. |
| v1.21 | Removed duplicate index/check declarations, repaired PostgreSQL uniqueness guidance, clarified eligibility and reversal safeguards, and aligned DRAFT cancellation behavior. |
| v1.22 | Reconciled PAID settlement definitions, clarified line-only DRAFT cancellation, and tightened CLOSED lifecycle/liability-preservation rules. |
| v1.23 | Aligned PAID with full confirmed invoice or no-invoice monthly-balance settlement, and clarified CLOSED liability and payment restrictions. |
| v1.24 | Specified commission snapshots and rate approvals, enforceable constraints and transactions, calendar-month boundaries, ownership/RLS, payment-reference uniqueness, and FK deletion rules. |
| v1.25 | Specified privileged-column controls, concrete ownership enforcement, serialized settlement, private Storage policies, and represented staff assignment scopes without adding tables. |
| v1.26 | Tightened read/settlement/Storage controls and aligned written reviews with the PRD. |
| v1.27 | Added Founder-approved MYT billing cutoff, distinct eligibility and billing periods, controlled carry-forward, and pre-/post-invoice dispute handling. |
| v1.28 | Remediated commission liability paths, review and complaint access, rating/parent integrity, least-privilege RBAC, Founder identity, MYR enforcement, schema grants, Storage controls and PostgreSQL target; preserved 63 application tables. |
| v1.29 | Closed technical-review gaps in permission-code mapping, explicit MYR representation, cutoff precision, settled-dispute handling, deletion semantics and ERD traceability; preserved 63 application tables. |

## 1. Database Design Overview

This document defines the proposed PostgreSQL database design for the WeFix
Home MVP. It is aligned with the approved PRD and accepted architecture:

- PostgreSQL through Supabase.
- Supabase Auth supplies external identity subjects.
- Supabase Storage supplies private/public object storage.
- The application uses a modular monolith with one shared backend and database.
- Backend authorization and PostgreSQL Row Level Security (RLS) are
  complementary controls.
- The MVP is not multi-tenant.
- The current direct customer-provider payment model remains separate from
  the booking lifecycle. It records party statements and confirmations only.
- Customer and provider subscription fees are RM0.
- Customer pays the provider directly.
- The platform does not receive or hold customer payments.
- Providers pay accumulated 2% commissions to WeFix Home monthly.
- No fixed monthly provider subscription is charged.
- No in-app payment gateway, FPX or QR payment is included in the MVP.
- No platform custody, escrow, wallet or payout table is proposed.
- Booking lifecycle and commission lifecycle are independent.
- The MVP commission rate is 2%; the calculation basis is the final agreed job
  amount, excluding tips and separately recorded expenses not included in that
  agreed service price.
- Providers pay WeFix Home through monthly commission settlement. There is no
  fixed monthly provider subscription.
- Commission rate changes require Founder approval. A new rate applies only
  to jobs becoming eligible on or after its effective date; historical
  commission records are never recalculated.
- All MVP monetary amounts are denominated in MYR and database checks reject
  any other currency code on a financial row.
- Recommended PostgreSQL target is version 17 on Supabase, latest available
  minor release; the deployed platform version has not been selected or
  verified.

Approved requirements are identified below. Technical recommendations are
clearly labeled as recommendations and do not amend approved business rules.

### Recommended PostgreSQL major version

Target PostgreSQL 17 on Supabase, using the latest 17.x minor release offered
for the selected project. PostgreSQL 17 supports the proposed
`security_invoker` views (available since PostgreSQL 15), RLS, deferred
constraint triggers and GiST exclusion constraints. The `btree_gist` extension
is required by the same-provider monthly-period exclusion constraint and must
be verified as available/enabled on the selected Supabase project before
implementation. PostgreSQL 17 remains community-supported through
8 November 2029. The project version is not selected or provisioned; confirm
that the selected Supabase project offers PostgreSQL 17 and the required
extension before implementation. This recommendation does not claim that
PostgreSQL 17 is the newest PostgreSQL major or that PostgreSQL 18/19 is
available on Supabase.

This is a proposed target, not a claim that a Supabase project is provisioned
or running PostgreSQL 17. Confirm vendor availability and extension support
before deployment, keep to the latest 17.x minor, and plan a rehearsed
Supabase-supported major upgrade before PostgreSQL 17 community support ends
on 8 November 2029. Review release notes, extension compatibility, backups,
restore procedures and application/RLS/trigger/settlement tests during each
upgrade. References: [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/)
and [Supabase upgrading guide](https://supabase.com/docs/guides/platform/upgrading).

## 2. Database Naming Conventions

- Tables and PostgreSQL columns use `snake_case`.
- Table names are plural nouns, for example `bookings` and `chat_messages`.
- Primary keys use `id` and PostgreSQL `UUID` type.
- Foreign keys use the referenced entity plus `_id`, for example
  `customer_profile_id`.
- Actor fields use `actor_account_id`; they are never inferred from client input.
- Creation timestamps use `created_at`, update timestamps use `updated_at`.
- State history tables use immutable append-oriented records.
- Status fields use PostgreSQL ENUMs or constrained text values in a reference
  table; exact values are documented for implementation.
- Timestamps use `TIMESTAMPTZ` and are stored in UTC.
- Monetary fields are `NUMERIC(12,2)` but represent party-stated direct
  payment or quote amounts, not platform custody.
- Boolean defaults must be explicit.
- Soft removal fields must not silently discard required audit history.

## 3. Proposed Database Tables

The design proposes 63 application tables for the MVP:

- 54 existing direct-marketplace and direct-payment tables.
- 9 commission entities listed below.

No in-app payment gateway, FPX/QR, wallet, escrow or payout table is included.

### Identity and RBAC

1. `accounts`
2. `roles`
3. `permissions`
4. `role_permissions`
5. `account_roles`
6. `role_assignment_history`

### Profiles and Verification

7. `customer_profiles`
8. `provider_profiles`
9. `individual_provider_profiles`
10. `registered_business_profiles`
11. `provider_verification_applications`
12. `provider_verification_events`
13. `provider_verification_documents`

### Catalogue and Locations

14. `service_categories`
15. `services`
16. `provider_services`
17. `pilot_areas`
18. `addresses`
19. `address_snapshots`
20. `provider_service_areas`
21. `provider_availability_windows`
22. `provider_unavailable_dates`

### Booking and Quotation

23. `quotation_requests`
24. `quotation_request_attachments`
25. `quotation_request_providers`
26. `quotations`
27. `quotation_versions`
28. `quotation_revision_requests`
29. `quotation_selections`
30. `bookings`
31. `booking_status_history`
32. `booking_schedule_proposals`
33. `booking_cancellations`
34. `booking_no_show_reports`

### Job, Evidence, Payment and Ratings

35. `job_completions`
36. `job_evidence`
37. `rectification_requests`
38. `rectification_events`
39. `direct_payment_records`
40. `payment_status_history`
41. `ratings`
42. `rating_edit_history`

### Commission Management

43. `commission_rates`
44. `commission_records`
45. `commission_status_history`
46. `provider_monthly_commissions`
47. `commission_statements`
48. `commission_statement_items`
49. `commission_invoices`
50. `commission_invoice_items`
51. `provider_commission_payments`

### Communication and Support

52. `chat_threads`
53. `chat_messages`
54. `chat_message_reports`
55. `voice_call_records`
56. `complaints`
57. `complaint_assignments`
58. `complaint_events`

### Notifications, Files and Audit

59. `notifications`
60. `notification_outbox`
61. `push_device_tokens`
62. `storage_files`
63. `audit_logs`

## 4. Detailed Data Dictionary

### 4.1 Identity and RBAC

#### `accounts`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Application account identifier |
| `auth_user_id` | `UUID` | Unique; Supabase Auth subject | NOT NULL | None | Supabase Auth subject UUID |
| `account_type` | `account_type_enum` |  | NOT NULL | None | Broad account classification: customer, provider or staff |
| `verification_status` | `account_verification_status_enum` |  | NOT NULL | `PENDING` | Account verification state |
| `activation_status` | `account_activation_status_enum` |  | NOT NULL | `ACTIVE` | Active, suspended or closed |
| `is_founder_approver` | `BOOLEAN` | Unique partial index when true | NOT NULL | `false` | Deployment-designated Founder identity; set only by privileged deployment configuration |
| `deactivated_at` | `TIMESTAMPTZ` |  | Nullable | None | Account deactivation time |
| `closed_at` | `TIMESTAMPTZ` |  | Nullable | None | Account closure time |
| `support_assigned_to_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Active Customer Support Officer assigned to this account |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Last update time |

#### `roles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Role identifier |
| `name` | `TEXT` | Unique | NOT NULL | None | Approved role name |
| `description` | `TEXT` |  | Nullable | None | Human-readable role purpose |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Whether role can be assigned |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Approved seed names: `CUSTOMER`, `INDIVIDUAL_PROVIDER`,
`REGISTERED_BUSINESS_PROVIDER` are account/profile classifications only and
must not be staff RBAC role seeds.

Approved staff authorization role names are `SUPER_ADMIN`, `ADMIN`,
`CUSTOMER_SUPPORT`, `VERIFICATION_OFFICER`, `COMPLAINT_OFFICER`, and
`OPERATIONS_OFFICER`. Seed values and assignment are configuration, not
migration implementation.

#### `permissions`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Permission identifier |
| `code` | `TEXT` | Unique | NOT NULL | None | Stable permission code |
| `description` | `TEXT` |  | NOT NULL | None | Permission purpose |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `role_permissions`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `role_id` | `UUID` | PK, FK `roles.id` | NOT NULL | None | Assigned role |
| `permission_id` | `UUID` | PK, FK `permissions.id` | NOT NULL | None | Granted permission |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Assignment time |

#### `account_roles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Active-role assignment identifier |
| `account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Account receiving the role |
| `role_id` | `UUID` | FK `roles.id` | NOT NULL | None | Assigned role |
| `assigned_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting Super Admin |
| `assigned_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Assignment time |
| `revoked_at` | `TIMESTAMPTZ` |  | Nullable | None | Revocation time |
| `revoked_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Acting revoker |

Role assignment uses a unique partial constraint on `(account_id, role_id)`
where `revoked_at IS NULL`. Revoking sets `revoked_at` and preserves the row.
A later assignment may insert a new active row with the same account and role;
`role_assignment_history` preserves the complete prior/new-role timeline.

Exactly zero or one account may be designated as Founder approver by a unique
partial index on `accounts(is_founder_approver) WHERE is_founder_approver`.
The value defaults to false and is not writable by any runtime role, including
Super Admin. A privileged deployment-only operation may set the flag on one
active staff account and must append an audit event atomically. No rate change
is permitted until exactly one active designated account is configured.

#### `role_assignment_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | History event identifier |
| `target_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Account changed |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting account |
| `previous_role_id` | `UUID` | FK `roles.id` | Nullable | None | Previous role |
| `new_role_id` | `UUID` | FK `roles.id` | Nullable | None | New role |
| `action` | `role_assignment_action_enum` |  | NOT NULL | None | Assign, change or revoke |
| `reason` | `TEXT` |  | Nullable | None | Approved reason if required |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

### 4.2 Profiles and Verification

#### `customer_profiles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Profile identifier |
| `account_id` | `UUID` | FK, Unique `accounts.id` | NOT NULL | None | Owning account |
| `display_name` | `TEXT` |  | NOT NULL | None | Permitted display name |
| `phone_e164` | `TEXT` |  | Nullable | None | Verified or submitted phone |
| `phone_verified` | `BOOLEAN` |  | NOT NULL | `false` | Verification state |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

`account_type_enum` is the broad classification of the identity/account. It
is separate from `roles`: staff permission assignments, provider/customer
classification and record ownership must not be inferred from a client-supplied
account type. A staff account is assigned platform roles through
`account_roles`; customer/provider behavior is determined by profile and
authorized backend/RLS policy, not by a duplicated role grant.

#### `provider_profiles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Provider profile identifier |
| `account_id` | `UUID` | FK, Unique `accounts.id` | NOT NULL | None | Owning provider account |
| `provider_type` | `provider_type_enum` |  | NOT NULL | None | Individual or registered business |
| `public_name` | `TEXT` |  | NOT NULL | None | Publicly approved name |
| `description` | `TEXT` |  | Nullable | None | Public approved description |
| `verification_status` | `provider_verification_status_enum` |  | NOT NULL | `DRAFT` | Current verification status |
| `profile_readiness` | `provider_profile_readiness_enum` |  | NOT NULL | `INCOMPLETE` | Profile complete or incomplete |
| `availability_status` | `provider_availability_status_enum` |  | NOT NULL | `UNAVAILABLE` | Available or unavailable |
| `approved_at` | `TIMESTAMPTZ` |  | Nullable | None | Verification approval time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `individual_provider_profiles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `provider_profile_id` | `UUID` | PK/FK `provider_profiles.id` | NOT NULL | None | One-to-one provider profile |
| `identity_claim_status` | `verification_claim_status_enum` |  | NOT NULL | `SUBMITTED` | Platform review state |
| `identity_display_status` | `TEXT` |  | Nullable | None | Publicly approved indicator text |
| `contact_phone_e164` | `TEXT` |  | Nullable | None | Private contact number |
| `competency_claim_status` | `verification_claim_status_enum` |  | NOT NULL | `PENDING` | Licence/competency review state |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `registered_business_profiles`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `provider_profile_id` | `UUID` | PK/FK `provider_profiles.id` | NOT NULL | None | One-to-one provider profile |
| `ssm_registration_number` | `TEXT` |  | Nullable | None | Submitted SSM information |
| `representative_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Authorised representative |
| `business_phone_e164` | `TEXT` |  | Nullable | None | Private business phone |
| `registration_verified_status` | `verification_claim_status_enum` |  | NOT NULL | `PENDING` | SSM review state |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `provider_verification_applications`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Application identifier |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider being verified |
| `status` | `provider_verification_status_enum` |  | NOT NULL | `DRAFT` | Current verification status |
| `submitted_at` | `TIMESTAMPTZ` |  | Nullable | None | Submission time |
| `review_started_at` | `TIMESTAMPTZ` |  | Nullable | None | Review start time |
| `decision_at` | `TIMESTAMPTZ` |  | Nullable | None | Final or action-required decision |
| `decision_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Authorised decision-maker |
| `assigned_to_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Verification Officer currently assigned to review |
| `decision_reason` | `TEXT` |  | Nullable | None | Visible or internal reason by policy |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `provider_verification_events`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Event identifier |
| `application_id` | `UUID` | FK `provider_verification_applications.id` | NOT NULL | None | Linked application |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting provider or staff |
| `from_status` | `provider_verification_status_enum` |  | Nullable | None | Prior status |
| `to_status` | `provider_verification_status_enum` |  | NOT NULL | None | New status |
| `reason` | `TEXT` |  | Nullable | None | Decision or action reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

#### `provider_verification_documents`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Verification document link |
| `application_id` | `UUID` | FK `provider_verification_applications.id` | NOT NULL | None | Linked verification application |
| `storage_file_id` | `UUID` | FK `storage_files.id` | NOT NULL | None | Private supporting file |
| `provider_type` | `provider_type_enum` |  | NOT NULL | None | Individual or registered business requirement |
| `document_type` | `TEXT` |  | NOT NULL | None | Identity, SSM, representative or competency document |
| `requirement_status` | `verification_requirement_status_enum` |  | NOT NULL | `SUBMITTED` | Submitted, accepted or rejected |
| `is_mandatory` | `BOOLEAN` |  | NOT NULL | `true` | Whether the requirement blocks eligibility |
| `expires_at` | `TIMESTAMPTZ` |  | Nullable | None | Document expiry time |
| `reviewed_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Authorised reviewer |
| `reviewed_at` | `TIMESTAMPTZ` |  | Nullable | None | Review time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Submission time |

### 4.3 Catalogue and Locations

#### `service_categories`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Category identifier |
| `code` | `TEXT` | Unique | NOT NULL | None | Stable category code |
| `name` | `TEXT` |  | NOT NULL | None | Display name |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Whether it is available for new use |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `services`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Service identifier |
| `category_id` | `UUID` | FK `service_categories.id` | NOT NULL | None | Parent category |
| `name` | `TEXT` |  | NOT NULL | None | Display name |
| `description` | `TEXT` |  | Nullable | None | Scope description |
| `booking_mode` | `service_booking_mode_enum` |  | NOT NULL | `REQUEST_QUOTATION` | Instant, quotation or hybrid |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | New-request eligibility |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `provider_services`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `provider_profile_id` | `UUID` | PK/FK `provider_profiles.id` | NOT NULL | None | Provider |
| `service_id` | `UUID` | PK/FK `services.id` | NOT NULL | None | Published or submitted service |
| `status` | `provider_service_status_enum` |  | NOT NULL | `PENDING_REVIEW` | Active, removed or pending |
| `scope_description` | `TEXT` |  | Nullable | None | Provider-specific scope |
| `listed_price` | `NUMERIC(12,2)` |  | Nullable | None | Stated instant-booking price |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency for the listed price |
| `price_basis` | `TEXT` |  | Nullable | None | Stated price basis |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `pilot_areas`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Area identifier |
| `name` | `TEXT` | Unique | NOT NULL | None | Jenjarom or Banting |
| `state` | `TEXT` |  | NOT NULL | `Selangor` | State |
| `country_code` | `CHAR(2)` |  | NOT NULL | `MY` | Country code |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Active pilot area |

#### `addresses`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Address identifier |
| `account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Address owner |
| `label` | `TEXT` |  | Nullable | None | Home, office or custom label |
| `formatted_address` | `TEXT` |  | NOT NULL | None | Maps/address text |
| `latitude` | `NUMERIC(9,6)` |  | Nullable | None | Precise location |
| `longitude` | `NUMERIC(9,6)` |  | Nullable | None | Precise location |
| `postcode` | `TEXT` |  | Nullable | None | Postal code |
| `pilot_area_id` | `UUID` | FK `pilot_areas.id` | Nullable | None | Resolved pilot area |
| `is_deleted` | `BOOLEAN` |  | NOT NULL | `false` | Soft removal state |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `address_snapshots`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Snapshot identifier |
| `source_address_id` | `UUID` | FK `addresses.id` | Nullable | None | Mutable address at creation, if used |
| `formatted_address` | `TEXT` |  | NOT NULL | None | Address text preserved at transaction time |
| `latitude` | `NUMERIC(9,6)` |  | Nullable | None | Selected latitude at transaction time |
| `longitude` | `NUMERIC(9,6)` |  | Nullable | None | Selected longitude at transaction time |
| `postcode` | `TEXT` |  | Nullable | None | Postal code at transaction time |
| `pilot_area_id` | `UUID` | FK `pilot_areas.id` | Nullable | None | Resolved pilot area at transaction time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Snapshot time |

#### `provider_service_areas`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `provider_profile_id` | `UUID` | PK/FK `provider_profiles.id` | NOT NULL | None | Provider |
| `pilot_area_id` | `UUID` | PK/FK `pilot_areas.id` | NOT NULL | None | Covered area |
| `status` | `coverage_status_enum` |  | NOT NULL | `ACTIVE` | Active or pending outside-pilot review |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `provider_availability_windows`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Availability window |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider |
| `weekday` | `SMALLINT` |  | NOT NULL | None | 1–7; timezone behavior resolved |
| `start_time` | `TIME` |  | NOT NULL | None | Local time |
| `end_time` | `TIME` |  | NOT NULL | None | Local time |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Whether window is active |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `provider_unavailable_dates`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Temporary unavailability |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider |
| `start_at` | `TIMESTAMPTZ` |  | NOT NULL | None | Start time |
| `end_at` | `TIMESTAMPTZ` |  | NOT NULL | None | End time |
| `reason` | `TEXT` |  | Nullable | None | Optional provider reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

### 4.4 Booking and Quotation

#### `quotation_requests`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Quotation request |
| `customer_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Request owner |
| `service_id` | `UUID` | FK `services.id` | NOT NULL | None | Requested service |
| `address_id` | `UUID` | FK `addresses.id` | NOT NULL | None | Service location |
| `address_snapshot_id` | `UUID` | FK `address_snapshots.id` | NOT NULL | None | Immutable address used at request creation |
| `description` | `TEXT` |  | NOT NULL | None | Job description |
| `preferred_timing` | `TEXT` |  | Nullable | None | Customer preference |
| `status` | `quotation_request_status_enum` |  | NOT NULL | `OPEN` | Request lifecycle |
| `operations_assigned_to_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Operations Officer assigned to the request |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `quotation_request_attachments`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Attachment record |
| `quotation_request_id` | `UUID` | FK `quotation_requests.id` | NOT NULL | None | Linked request |
| `storage_file_id` | `UUID` | FK `storage_files.id` | NOT NULL | None | Stored object |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `quotation_request_providers`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Provider invitation or eligibility record |
| `quotation_request_id` | `UUID` | FK `quotation_requests.id` | NOT NULL | None | Linked quotation request |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Invited/eligible provider |
| `eligibility_status` | `quotation_provider_eligibility_status_enum` |  | NOT NULL | `ELIGIBLE` | Eligible, excluded or unavailable |
| `response_status` | `quotation_provider_response_status_enum` |  | NOT NULL | `INVITED` | Invitation and provider response state |
| `responded_at` | `TIMESTAMPTZ` |  | Nullable | None | Provider response or rejection time |
| `quotation_id` | `UUID` | FK `quotations.id` | Nullable | None | Submitted offer, if any |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Invitation or eligibility time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

This table records provider routing, interest, rejection and quotation submission
without duplicating the provider's offer in `quotations`.

#### `quotations`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Logical quotation |
| `quotation_request_id` | `UUID` | FK `quotation_requests.id` | NOT NULL | None | Parent request |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Quoting provider |
| `current_version_id` | `UUID` | Nullable FK `quotation_versions.id` | Nullable | None | Latest active version |
| `status` | `quotation_status_enum` |  | NOT NULL | `ACTIVE` | Active, withdrawn or expired |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `quotation_versions`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Version identifier |
| `quotation_id` | `UUID` | FK `quotations.id` | NOT NULL | None | Logical quotation |
| `version_number` | `INTEGER` |  | NOT NULL | `1` | Incrementing revision number |
| `scope_description` | `TEXT` |  | NOT NULL | None | Proposed scope |
| `price_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Stated quote amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency |
| `availability_text` | `TEXT` |  | Nullable | None | Proposed availability |
| `terms` | `TEXT` |  | Nullable | None | Terms or conditions |
| `valid_until` | `TIMESTAMPTZ` |  | NOT NULL | None | 14-day default or extension |
| `submitted_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Quoting provider account |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Submission time |

#### `quotation_revision_requests`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Revision request |
| `quotation_id` | `UUID` | FK `quotations.id` | NOT NULL | None | Quotation affected |
| `requested_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Customer or provider as approved |
| `request_text` | `TEXT` |  | NOT NULL | None | Revision details |
| `status` | `quotation_revision_status_enum` |  | NOT NULL | `PENDING` | Pending, accepted, rejected or closed |
| `responded_at` | `TIMESTAMPTZ` |  | Nullable | None | Provider response time |
| `extension_count` | `INTEGER` |  | NOT NULL | `0` | Applied 7-day validity extensions |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Request time |

#### `quotation_selections`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Selection record |
| `quotation_request_id` | `UUID` | FK, Unique `quotation_requests.id` | NOT NULL | None | One selection per request |
| `quotation_id` | `UUID` | FK `quotations.id` | NOT NULL | None | Selected quotation |
| `quotation_version_id` | `UUID` | FK `quotation_versions.id` | NOT NULL | None | Selected active version |
| `selected_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Selecting customer |
| `selected_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Selection time |

#### `bookings`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Booking identifier |
| `customer_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Booking customer |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Assigned provider |
| `service_id` | `UUID` | FK `services.id` | NOT NULL | None | Booked service |
| `address_id` | `UUID` | FK `addresses.id` | NOT NULL | None | Service location |
| `address_snapshot_id` | `UUID` | FK `address_snapshots.id` | NOT NULL | None | Immutable address used at booking creation |
| `source_type` | `booking_source_type_enum` |  | NOT NULL | None | Actual booking source: instant or quotation |
| `quotation_selection_id` | `UUID` | FK `quotation_selections.id` | Nullable | None | Quotation source if applicable |
| `status` | `booking_status_enum` |  | NOT NULL | `REQUEST_PENDING` | Current booking lifecycle state |
| `operations_assigned_to_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Operations Officer assigned to the booking |
| `scheduled_start_at` | `TIMESTAMPTZ` |  | Nullable | None | Confirmed start time |
| `scheduled_end_at` | `TIMESTAMPTZ` |  | Nullable | None | Confirmed end time |
| `accepted_scope_description` | `TEXT` |  | Nullable | None | Agreed scope snapshot |
| `accepted_price_amount` | `NUMERIC(12,2)` |  | Nullable | None | Agreed stated price snapshot |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency for the accepted service price |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

Cross-record constraints for quotation-originated bookings require transaction-
level validation:

- `customer_account_id` must equal the quotation request's
  `customer_account_id`.
- `provider_profile_id` must equal the selected quotation's
  `provider_profile_id`.
- `service_id` must equal the quotation request's `service_id`.
- The selected quotation and version must belong to the quotation request
  referenced by `quotation_selection_id`.
- Each `quotation_selections.id` may create at most one booking. A unique
  partial index on `bookings.quotation_selection_id` where the column is not
  null is the proposed implementation.
- For `source_type = QUOTATION`, `quotation_selection_id` is required; for
  `source_type = INSTANT_BOOKING`, it must be null.

#### `booking_status_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Status event |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Actor |
| `from_status` | `booking_status_enum` |  | Nullable | None | Prior status |
| `to_status` | `booking_status_enum` |  | NOT NULL | None | New status |
| `reason` | `TEXT` |  | Nullable | None | Cancellation or operational reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

#### `booking_schedule_proposals`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Proposal identifier |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `proposed_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Proposer |
| `proposed_start_at` | `TIMESTAMPTZ` |  | NOT NULL | None | Proposed start |
| `proposed_end_at` | `TIMESTAMPTZ` |  | Nullable | None | Proposed end |
| `status` | `schedule_proposal_status_enum` |  | NOT NULL | `PROPOSED` | Proposed, accepted or rejected |
| `responded_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Responding party |
| `responded_at` | `TIMESTAMPTZ` |  | Nullable | None | Response time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Proposal time |

#### `booking_cancellations`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Cancellation record |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Party or staff cancelling |
| `responsible_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Recorded responsible party |
| `reason_code` | `TEXT` |  | NOT NULL | None | Cancellation reason |
| `reason_text` | `TEXT` |  | Nullable | None | Additional detail |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Cancellation time |

#### `booking_no_show_reports`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | No-show report |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `reported_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Reporting party |
| `reported_party_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Party reported |
| `reason_code` | `TEXT` |  | NOT NULL | None | Selected reason |
| `description` | `TEXT` |  | Nullable | None | Additional description |
| `status` | `no_show_status_enum` |  | NOT NULL | `REPORTED` | Report and review state |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Report time |

### 4.5 Job, Evidence, Payment and Ratings

#### `job_completions`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Completion submission |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `submission_number` | `INTEGER` |  | NOT NULL | `1` | Numbered completion submission |
| `submitted_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Submitting provider |
| `notes` | `TEXT` |  | NOT NULL | None | Mandatory completion notes |
| `gps_latitude` | `NUMERIC(9,6)` |  | Nullable | None | Submission location |
| `gps_longitude` | `NUMERIC(9,6)` |  | Nullable | None | Submission location |
| `status` | `completion_status_enum` |  | NOT NULL | `PENDING_CUSTOMER_CONFIRMATION` | Completion response state |
| `submitted_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Submission time |
| `resolved_at` | `TIMESTAMPTZ` |  | Nullable | None | Customer/Admin resolution time |

Job completion may contain multiple submissions for a booking if resubmission
is allowed by the approved workflow. A unique `(booking_id, submission_number)`
constraint prevents duplicate submissions. Rectification remains a separate
booking/rectification lifecycle and does not overwrite original completion
history.

#### `job_evidence`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Evidence record |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `job_completion_id` | `UUID` | FK `job_completions.id` | Nullable | None | Completion submission to which evidence belongs |
| `rectification_event_id` | `UUID` | FK `rectification_events.id` | Nullable | None | Rectification event to which evidence belongs |
| `storage_file_id` | `UUID` | FK `storage_files.id` | NOT NULL | None | Evidence object |
| `evidence_type` | `job_evidence_type_enum` |  | NOT NULL | None | Arrival, before, after or rectification |
| `captured_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Capturing party |
| `captured_at` | `TIMESTAMPTZ` |  | Nullable | None | In-app capture time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Metadata time |

Evidence ownership must resolve through one of the two explicit purpose links:
`job_completion_id` or `rectification_event_id`. The booking remains a retained
relationship for scope and access control. A database check should require that
exactly one purpose link is populated where the evidence category is completion
or rectification. Arrival and before-work evidence may be associated with the
booking and an optional completion submission until an approved workflow defines
a more specific ownership rule.

#### `rectification_requests`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Rectification request |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `requested_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Customer |
| `description` | `TEXT` |  | NOT NULL | None | Rectification issue |
| `status` | `rectification_status_enum` |  | NOT NULL | `REQUESTED` | Request lifecycle |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Request time |
| `resolved_at` | `TIMESTAMPTZ` |  | Nullable | None | Resolution time |

#### `rectification_events`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Rectification event |
| `rectification_request_id` | `UUID` | FK `rectification_requests.id` | NOT NULL | None | Linked request |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting party |
| `event_type` | `rectification_event_type_enum` |  | NOT NULL | None | Accept, reject, schedule or complete |
| `scheduled_at` | `TIMESTAMPTZ` |  | Nullable | None | Proposed or agreed time |
| `reason` | `TEXT` |  | Nullable | None | Rejection or admin reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

#### `direct_payment_records`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Direct payment statement |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Independent booking link |
| `recorded_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Usually provider |
| `amount` | `NUMERIC(12,2)` |  | Nullable | None | Party-stated amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency |
| `method` | `direct_payment_method_enum` |  | Nullable | None | Direct method remains subject to reconciliation |
| `status` | `direct_payment_status_enum` |  | NOT NULL | `UNPAID` | Independent payment state |
| `provider_recorded_at` | `TIMESTAMPTZ` |  | Nullable | None | Provider statement time |
| `customer_confirmed_at` | `TIMESTAMPTZ` |  | Nullable | None | Customer confirmation time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

This table is a direct-payment statement and confirmation record only. It does
not prove transfer, custody or platform processing.

The MVP uses at most one direct payment record per booking. A dispute does not
create a second payment record; it changes the existing record to
`DISPUTED`, `UNDER_INVESTIGATION`, or `RESOLVED` and is preserved in
`payment_status_history`. Resolution evidence, complaint assignment and
administrative findings remain linked through the complaint/evidence model.

#### Payment channel architecture

**Approved Founder decision:** The MVP uses direct customer-provider payment
only. It does not include an in-app payment gateway, FPX or QR.

`direct_payment_records` represents the provider/customer statement and
confirmation of direct payment. It does not represent WeFix Home receiving,
holding or processing customer money.

Refunds and financial penalties are not automatic. Refund/reversal policy,
cancellation treatment and dispute treatment require separate Founder approval
before affecting commission eligibility or commission status.

#### `payment_status_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Payment event |
| `direct_payment_record_id` | `UUID` | FK `direct_payment_records.id` | NOT NULL | None | Linked payment record |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting party |
| `from_status` | `direct_payment_status_enum` |  | Nullable | None | Prior status |
| `to_status` | `direct_payment_status_enum` |  | NOT NULL | None | New status |
| `reason` | `TEXT` |  | Nullable | None | Dispute or resolution reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

#### `commission_rates`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission rate configuration |
| `rate_percentage` | `NUMERIC(5,3)` |  | NOT NULL | `2.000` | Commission percentage; the MVP rate is 2.000 |
| `effective_from` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Start of rate applicability |
| `effective_to` | `TIMESTAMPTZ` |  | Nullable | None | Exclusive end of rate applicability |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Current configuration indicator; not used for historical rate selection |
| `created_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Super Admin configuring the row |
| `founder_approved_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Founder approving this rate |
| `founder_approved_at` | `TIMESTAMPTZ` |  | NOT NULL | None | Founder approval time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

The initial and MVP commission rate is exactly 2.000%. A different rate may
apply only after Founder approval. Each changed configuration is a new row;
`rate_percentage`, `effective_from`, approver and approval time are immutable.
When a future row takes effect, the prior row's `effective_to` may be set once
to the new row's `effective_from`; both changes occur in one transaction.
Every row must also have an `audit_logs` event identifying the approved change
and correlating to that rate row. `created_by_account_id` records the Super
Admin who proposed it; the trusted database operation must verify that
`founder_approved_by_account_id` is the designated Founder account before
committing. A proposal is recorded as an immutable `audit_logs` event by a
Super Admin with `commission.rate.propose`; the Founder separately approves
the exact proposed rate and effective timestamp through a Founder-only
authenticated RPC. The RPC derives the actor from `auth.uid()`, verifies
`accounts.is_founder_approver = true` and active staff account state, then
inserts the rate row and approval audit event atomically. No client-supplied
approver ID, ordinary Super Admin operation or service-role request can
self-assign Founder authority. The deployment-only Founder flag is outside
runtime grants and must be configured before any rate change is enabled.

Applicable commission rates must not have overlapping effective periods.
Database enforcement:

- Use a PostgreSQL `EXCLUDE USING gist` constraint over
  `tstzrange(effective_from, effective_to, '[)')` to reject any overlapping
  rate periods, including concurrent inserts. A NULL `effective_to` is an
  unbounded upper end.
- Serialize configuration changes by locking the current rate row and
  inserting the approved row while closing the previous period in one
  transaction. A gap with no effective rate blocks commission generation;
  no default or fallback rate is inferred.
- Rate selection uses the half-open effective period, not `is_active`.

A commission record uses the rate effective at its `eligible_at` timestamp.
Changing or closing a later rate row must not update any historical
`rate_percentage_snapshot`, `rate_effective_from_snapshot`,
`eligible_amount` or `commission_amount`.

Commission rounding rule:

- `eligible_amount` is the final agreed job amount in MYR, excluding tips and
  separately recorded expenses that are not part of the agreed service price.
- Calculate using PostgreSQL `NUMERIC`, not floating-point arithmetic:
  `ROUND(eligible_amount * rate_percentage_snapshot / 100, 2)`.
- `eligible_amount` and `commission_amount` are non-negative `NUMERIC(12,2)`
  values. PostgreSQL `round(numeric, 2)` rounds ties away from zero, which is
  `ROUND_HALF_UP` for these non-negative amounts.
- Store only the rounded result in `commission_records.commission_amount`.
- Statement and invoice item amounts copy the stored commission amount.
- No statement or invoice line recalculates 2% independently.

#### `commission_records`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission record |
| `booking_id` | `UUID` | FK `bookings.id`, Unique | NOT NULL | None | Eligible booking |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider owing commission |
| `commission_rate_id` | `UUID` | Part of composite FK to `commission_rates(id, rate_percentage, effective_from)` | NOT NULL | None | Rate configuration used |
| `rate_percentage_snapshot` | `NUMERIC(5,3)` |  | NOT NULL | None | Immutable historical rate |
| `rate_effective_from_snapshot` | `TIMESTAMPTZ` |  | NOT NULL | None | Immutable effective date of the applied rate |
| `eligible_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Final agreed job amount used as the basis, excluding tips and separate expenses not in the service price |
| `commission_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Calculated 2% amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Commission currency |
| `status` | `commission_status_enum` |  | NOT NULL | `OUTSTANDING` | Current commission status |
| `eligibility_status` | `commission_eligibility_status_enum` |  | NOT NULL | `ELIGIBLE` | Eligibility review state |
| `eligible_at` | `TIMESTAMPTZ` |  | NOT NULL | `clock_timestamp()` | Immutable original eligibility time; set by the trusted operation and also selects the applicable commission rate |
| `monthly_summary_id` | `UUID` | FK `provider_monthly_commissions.id` | Nullable | None | Actual billing-period summary; may be later than the eligibility month |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Generation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

Commission records should not be created as collectible commission before the
approved completion and eligibility conditions are satisfied. If eligibility
cannot yet be resolved, create no collectible commission record.
`commission_records` itself represents an eligible commission and therefore:

- `eligibility_status` must be `ELIGIBLE`.
- `status` must begin at `OUTSTANDING`.
- `eligible_at` must be populated.
- `eligible_at` is the original eligibility timestamp and is immutable after
  record creation; it is not rewritten when a liability is carried forward.
- `rate_effective_from_snapshot` must equal the referenced rate row's
  `effective_from`, and `eligible_at` must be within that rate's half-open
  effective period.
- `eligible_amount` snapshots the final agreed service price at eligibility;
  it does not include tips or separately recorded expenses outside that price.
- Initial creation is validated so the initial `eligibility_status` is
  `ELIGIBLE` and the initial financial `status` is `OUTSTANDING`.
- `PENDING`, `UNDER_REVIEW`, `INELIGIBLE`, and
  `REVERSED_BY_APPROVED_POLICY` are eligibility status values or unresolved
  policy states; none makes a row collectible or billable.

This lifecycle defines initial creation and later eligibility transitions
without deciding an unresolved reversal policy:

- Initial creation requires `eligibility_status = ELIGIBLE`.
- The same record may later change to `PENDING`, `UNDER_REVIEW`,
  `INELIGIBLE`, or `REVERSED_BY_APPROVED_POLICY` only through an approved
  and audited process.
- A later eligibility change does not rewrite the original amount, rate
  snapshot, status history or statement/invoice/payment history.
- No pending, ineligible or reversed record may be billed or settled.

`booking_id` is unique to prevent duplicate generation.
`(commission_rate_id, rate_percentage_snapshot,
rate_effective_from_snapshot)` must reference the matching values on
`commission_rates`, preventing a rate snapshot from being paired with a
different rate row.

Reversal and adjustment semantics:

- `REVERSED_BY_APPROVED_POLICY` belongs to eligibility status only. It does
  not mean the financial commission status is reversed unless a separate
  approved adjustment policy changes `commission_records.status`.
- `REVERSED` is not a commission financial status and must not be used as an
  ENUM value in `commission_status_enum`.
- An approved reversal or adjustment must preserve the original
  `eligible_amount`, `commission_amount`, rate snapshot, invoice/statement
  history and status history. It must not silently erase or overwrite the
  original record.
- An adjustment may be represented by append-only `commission_status_history`
  and explicit adjustment reason/actor fields. No issued invoice or statement
  line may be modified after issuance.

Post-reversal safeguards:

- For a commission in `OUTSTANDING`, eligibility reversal blocks statement
  inclusion and is recorded append-only.
- For a commission in `STATEMENTED`, reversal or adjustment blocks invoice
  settlement until an approved policy resolves the status.
- For a commission in `PAID`, reversal or adjustment must not change invoice,
  statement or payment totals automatically. It requires an approved
  correction workflow and append-only audit history.
- `DISPUTED` commission records are held from statement/invoice issuance and
  payment confirmation until an authorized dispute-resolution transition
  restores the record to its pre-dispute eligible financial state. `ADJUSTED`
  records remain held pending a separately approved adjustment policy.

Technical reversal safeguards:

- No reversal action changes the original `eligible_amount`,
  `commission_amount`, `rate_percentage_snapshot`, invoice total or statement
  total.
- Reversal eligibility is resolved on the separate eligibility field; the
  financial record remains available for audit and for a separate approved
  adjustment workflow.
- A record in `DISPUTED`, `ADJUSTED`, or with a pending/approved reversal
  eligibility state must not be included in statement issuance or settlement.
- Existing issued/invoiced/paid history remains append-only and is not deleted
  or silently overwritten.
- Any reversal, adjustment or reinstatement creates `commission_status_history`
  and `audit_logs` events with actor, prior/new state, reason and timestamp.

Cross-table provider ownership is required:

- `commission_records.provider_profile_id` must equal
  `bookings.provider_profile_id` for `commission_records.booking_id`.
- If `monthly_summary_id` is populated, the commission record's
  `provider_profile_id` must equal the provider in that monthly summary.
- `monthly_summary_id` denotes the actual billing period, not the calendar
  month containing `eligible_at`. Billing-period assignment follows the
  approved cutoff/carry-forward rules below and is audited.
- A commission record may remain unassigned when `monthly_summary_id IS NULL`
  and must be handled by an eligible-computation/reconciliation process. It
  must not enter a statement or invoice until assigned to the matching summary.
- Enforcement must use an appropriate composite foreign key, transaction-level
  validation or a database trigger. These relationships must not rely solely
  on client-side or application validation.

#### `commission_status_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission event |
| `commission_record_id` | `UUID` | FK `commission_records.id` | NOT NULL | None | Linked commission |
| `actor_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Acting staff/account |
| `from_status` | `commission_status_enum` |  | Nullable | None | Prior status |
| `to_status` | `commission_status_enum` |  | NOT NULL | None | New status |
| `reason` | `TEXT` |  | Nullable | None | Status or adjustment reason |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

#### `provider_monthly_commissions`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Monthly provider summary |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider |
| `period_start` | `DATE` |  | NOT NULL | None | First day of the actual billing calendar month, inclusive |
| `period_end` | `DATE` |  | NOT NULL | None | First day after the actual billing calendar month, exclusive |
| `total_eligible_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Sum of eligible final agreed job amounts assigned to this billing period |
| `total_commission_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Sum of commission amounts assigned to this billing period |
| `paid_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Recorded provider payments |
| `outstanding_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Remaining balance |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Summary currency |
| `status` | `monthly_commission_status_enum` |  | NOT NULL | `OPEN` | Summary status |
| `due_at` | `TIMESTAMPTZ` |  | Nullable | None | Monthly payment due time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

Each summary represents exactly one calendar month: `period_start` is
the month's first date and `period_end` is the first date of the next month,
using the half-open interval `[period_start, period_end)`. No arbitrary
reporting periods are permitted. A row-level check validates the canonical
boundaries, and `(provider_profile_id, period_start)` is unique. Also use a
PostgreSQL exclusion constraint on
`(provider_profile_id WITH =, daterange(period_start, period_end, '[)') WITH &&)`
to reject overlaps under concurrent writes; the provider equality operator
requires the `btree_gist` extension. `total_eligible_amount` and all other
financial totals are non-negative.

The approved monthly billing cutoff is the last calendar day of each month at
11:59:59 PM Malaysia Time (MYT, UTC+8), inclusive. Store the eligibility event
timestamp as UTC `TIMESTAMPTZ`, captured once with PostgreSQL
`clock_timestamp()` by the trusted database operation at the eligibility
transition; do not accept it from the client or use a transaction-start
timestamp that can predate a long-running transaction.
Convert that timestamp to `Asia/Kuala_Lumpur` for period assignment. To
preserve the inclusive final second at PostgreSQL's sub-second timestamp
precision, treat the next month's 00:00:00 MYT as the exclusive boundary:
eligibility instants before that boundary belong to the closing calendar
month, and instants at or after it belong to the next cycle. This is equivalent
to including all representable instants through 11:59:59.999999 PM MYT.
The summary period is the actual billing period and is not required to contain
the original `eligible_at`. Eligibility time and billing period are separate
facts: preserve the original `eligible_at` and assign a liability eligible
after a period's cutoff to the next monthly billing cycle. A liability
discovered after statement/invoice issuance may be carried to a later period
only if no issued invoice contains that liability. If the nominal next period
has already been issued, do not alter issued records or silently select a
different period; hold the liability and follow an approved operational
policy before assignment.

Summary totals aggregate eligible commission records assigned to that actual
billing period, regardless of their eligibility month. A controlled
carry-forward atomically updates the source and destination summary totals
and outstanding balances and appends an audit event with the liability,
original `eligible_at`, old/new summary IDs and periods, actor, reason and
timestamp. It never changes the commission amount/rate snapshot or an issued
statement/invoice. The liability must be absent from every issued invoice and
must not have a confirmed monthly-balance settlement before reassignment.
If an issued statement contains the liability only as an `EXCLUDED` line, that
line remains immutable historical evidence and cannot be invoiced; an
included issued statement line cannot be carried forward. Carry-forward uses
the next billing period not yet issued; if that period is no longer available,
the hold rule above applies.

#### `commission_statements`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission statement |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider |
| `period_start` | `DATE` |  | NOT NULL | None | Statement period start |
| `period_end` | `DATE` |  | NOT NULL | None | Statement period end |
| `monthly_summary_id` | `UUID` | FK `provider_monthly_commissions.id` | NOT NULL | None | Linked provider summary |
| `total_commission_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Statement total |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Statement currency |
| `status` | `commission_statement_status_enum` |  | NOT NULL | `DRAFT` | Draft, issued or settled |
| `issued_at` | `TIMESTAMPTZ` |  | Nullable | None | Issuance time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `commission_statement_items`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Statement line |
| `statement_id` | `UUID` | FK `commission_statements.id` | NOT NULL | None | Parent statement |
| `commission_record_id` | `UUID` | FK `commission_records.id` | NOT NULL | None | Referenced commission record |
| `commission_amount_snapshot` | `NUMERIC(12,2)` |  | NOT NULL | None | Immutable line amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency of the immutable line amount |
| `line_status` | `commission_statement_line_status_enum` |  | NOT NULL | `INCLUDED` | Draft inclusion/exclusion state |
| `excluded_at` | `TIMESTAMPTZ` |  | Nullable | None | Draft exclusion time |
| `excluded_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Staff/account excluding the line |
| `exclusion_reason` | `TEXT` |  | Nullable | None | Required reason for exclusion |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Each `(statement_id, commission_record_id)` pair is unique. This local
constraint is declared once and prevents duplicate inclusion within one
statement even if statement generation is retried.

Cross-table integrity requires:

- `commission_statements.provider_profile_id` must equal
  `provider_monthly_commissions.provider_profile_id`.
- `commission_statements.period_start` and `period_end` must equal the linked
  monthly summary values.
- The `monthly_summary_id` unique relationship remains the primary
  one-statement-per-summary constraint.

Draft statements may contain mutable line items. Once a statement is issued,
its items become immutable; generation must not update or append billed records.
Before issuance, reconcile the complete eligible liability population assigned
to the billing period. No eligible liability may be silently omitted or
waived: include it in the statement or carry it forward only through the
controlled, audited rule in this section. An unresolved pre-invoice commission
dispute blocks statement and invoice issuance until resolved.
The local `(statement_id, commission_record_id)` unique constraint is feasible
and is declared once. Preventing one commission record from appearing in
multiple collectible issued statements requires transaction-level locking
and a database trigger or equivalent procedural enforcement; it cannot be
implemented safely by a partial unique index that joins to the parent
statement status. Historical `EXCLUDED` statement items may remain after a
permitted carry-forward, but they are immutable and cannot become invoice
lines.

Draft statement cancellation may keep the statement DRAFT for audit and mark
each draft line `CANCELLED_DRAFT`; it does not issue or pay the statement.
Cancellation must not modify or erase underlying commission/payment records.

PostgreSQL implementation guidance:

- The global uniqueness rules for issued statement items and issued invoice
 items require cross-row or cross-table enforcement. PostgreSQL cannot safely
 express the parent-status-dependent global rule with a local partial unique
 index that joins across tables.
- `commission_statement_items` immutability after issuance requires a database
  trigger: ISSUED, PAID, OVERDUE and CLOSED statements reject update/delete;
  only DRAFT items may change line state or metadata.
- Exclusion/reinstatement/cancellation must be transactionally guarded:
  verify the parent statement is DRAFT, lock the line and parent statement,
  update current `line_status`, append `audit_logs`, and recalculate the draft
  total from INCLUDED lines.
- Cross-table provider, source-invoice, commission-status and
  settlement-target consistency requires triggers or transaction-level
  validation. PostgreSQL alone cannot express most of those cross-table
  invariants through ordinary foreign keys or a partial unique index.
- Before issue, every assigned eligible liability must be reconciled against
  statement lines and billing-period totals. A liability can be carried
  forward only if it is not present in any issued invoice and has no confirmed
  monthly-balance settlement; source/destination summary locks and audit
  history are required. No excluded or disputed liability is treated as paid.

If a monthly-balance payment settles commission records that are also present
in a DRAFT statement:

- Preserve the DRAFT statement and its draft history.
- Exclude paid commission records from any later issuance attempt.
- Revalidate every remaining draft item against the current commission status
  and monthly summary before the DRAFT -> ISSUED transition.
- Allowed source status for statement issuance is only `OUTSTANDING` and the
  record must belong to the same monthly summary/provider.
- Paid, disputed, adjusted, reversed or otherwise ineligible records must not
  be issued.
- A `DISPUTED` commission blocks statement and invoice issuance. Once resolved
  as eligible, restore it to `OUTSTANDING` before statement issue. If it is
  already linked to an issued invoice, restore it to `STATEMENTED` and retain
  that invoice linkage.
- The final issuance transaction must reconcile every eligible commission
  assigned to the summary. If any liability is omitted, either include it or
  complete an authorized carry-forward before issuance; never issue a partial
  collectible statement for convenience.
- Rejected DRAFT items must follow a clearly documented technical exception:
  excluded from issue, preserved in DRAFT history, or removed/cancelled only
  through an approved draft cleanup process. The selected policy is unresolved
  and must not silently change financial liability.

Safe DRAFT cleanup implementation:

- Add a small exclusion/audit structure by extending `commission_statement_items`
  with mutable DRAFT-only state fields:
  `line_status`, `excluded_at`, `excluded_by_account_id`, and
  `exclusion_reason`.
- Permitted line statuses are `INCLUDED`, `EXCLUDED` and `CANCELLED_DRAFT`.
  These describe draft-line handling only and must not alter
  `commission_records.status`, monthly-summary status or payment status.
- Default technical behavior: preserve the original DRAFT item, set
  `line_status = EXCLUDED`, and record the exclusion reason, actor and
  timestamp. Exclusion is not deletion and does not change financial liability
  by itself.
- A DRAFT item remains in history and may be cancelled only through the
  approved DRAFT cleanup process. Its underlying commission/payment record
  remains immutable and auditable.
- Cancelled DRAFT items use `line_status = CANCELLED_DRAFT`; this line status
  does not change the commission record or add a commission statement status
  value.
- `CANCELLED_DRAFT` is line-level only. It does not cancel or waive the
  underlying commission liability, modify the original commission/payment
  record, or change the parent statement-level status. The parent statement
  remains `DRAFT` unless a separately approved cleanup process assigns another
  status.
- A new ISSUED statement must contain only currently eligible `OUTSTANDING`
  commission records; paid and excluded items are not copied.
- Recalculate the DRAFT total from remaining `INCLUDED` eligible items immediately
  before issue.
- An empty DRAFT may remain a historical draft or be cancelled through an
  approved draft cleanup process; it must never become ISSUED or PAID.
- Cancellation/removal of a DRAFT item must not change or erase the underlying
  commission, monthly summary or payment records.

Exclusion auditability uses the existing append-only `audit_logs` table. Every
line transition should create an audit event containing:

- `actor_account_id`
- target `commission_statement_items.id`
- action such as `DRAFT_LINE_INCLUDED`, `DRAFT_LINE_EXCLUDED`,
  `DRAFT_LINE_REINSTATED`, or `DRAFT_LINE_CANCELLED`
- prior and new `line_status`
- exclusion reason
- correlation and timestamp

Repeated exclusion/reinstatement/cancellation actions append new audit events;
they never overwrite prior events. `line_status` is the current state on
`commission_statement_items`, while `audit_logs` preserves complete history.

### Commission statement lifecycle

The commission statement uses `commission_statement_status_enum`:

- `DRAFT`: A statement is being assembled. Items may be mutable until issue.
  Issuance requires complete eligible-liability reconciliation for its actual
  billing period and is blocked while any pre-invoice commission dispute
  remains unresolved.
- `ISSUED`: The statement is generated and all statement items become
  immutable. This issuance changes each included commission record from
  `OUTSTANDING` to `STATEMENTED`.
- `PAID`: The full liability represented by the statement has been fully
  settled and confirmed either through the linked invoice, when an invoice
  exists, or through full confirmed monthly-balance settlement when no invoice
  exists for that monthly summary and the settlement covers the same liability.
  Invoice allocation remains authoritative whenever an invoice exists, and
  the same liability must never be settled twice. Only full confirmed
  settlement qualifies; `PENDING_CONFIRMATION`, `DISPUTED`, and
  `UNDER_INVESTIGATION` payments do not.
- `OVERDUE`: The issued statement remains unpaid and an approved due-date or
  overdue rule applies. Exact due date and threshold remain unresolved.
- `CLOSED`: The statement is fully settled and closed as an immutable billing
  record. Under ordinary operations, only fully settled statements may be
  closed. Until a separate Founder-approved closure policy exists, an unpaid
  statement must not be administratively closed. Any future Founder-approved
  exception allowing closure with an amount outstanding must keep that
  liability explicitly recorded, traceable and recoverable; administrative
  closure is not payment and must not waive or erase liability.

Permitted statement transitions:

- `DRAFT -> ISSUED` only after all eligible liabilities assigned to the
  billing period are reconciled and every liability is included or has been
  carried forward under the approved rule; unresolved pre-invoice commission
  disputes block issuance. Issuance makes statement items immutable.
- `ISSUED -> OVERDUE` only when an approved due-date or overdue rule applies
  and the statement remains unpaid.
- `ISSUED -> PAID` only after full confirmed settlement is reconciled through
  the linked invoice whenever one exists, or through monthly-balance settlement
  only when no invoice exists for the monthly summary.
- `OVERDUE -> PAID` after full confirmed settlement.
- `PAID -> CLOSED` only through an authorized administrative process and only
  after full settlement under current operations. No unpaid-to-CLOSED
  transition is permitted unless a separate Founder-approved closure policy
  later allows it. Any such exception must preserve outstanding liability
  explicitly as recorded, traceable and recoverable; CLOSED is not PAID.
- A DRAFT statement must not become PAID and must not be used as a settlement
  target. If monthly-balance settlement occurs where no invoice exists, DRAFT
  statement history must remain DRAFT unless a separately approved process
  applies. Such a process must follow the CLOSED restrictions above and must
  not make the statement a misleading paid billing record.
- Administrative closure must never silently waive, erase or remove
  outstanding commission liability. Until a separate Founder-approved
  closure policy exists, only fully settled statements may transition to
  CLOSED. A future Founder-approved exception must preserve outstanding
  liability as explicitly recorded, traceable and recoverable, and must not
  treat administrative closure as PAID.
- No statement may become PAID by payment status `PENDING_CONFIRMATION`,
  `DISPUTED`, or `UNDER_INVESTIGATION`.
- If an included commission becomes disputed after invoice issuance, the
  statement remains `ISSUED` or `OVERDUE`; the commission record is held as
  `DISPUTED`, and no payment may be confirmed while that dispute remains
  unresolved. Resolution restores the commission to `STATEMENTED` and
  collection continues through the original invoice without changing the
  statement, invoice, line amount or billing period.

The statement and invoice statuses are complementary: an issued statement
becomes the source for one issued invoice, and invoice payment is reflected
back in statement and monthly summary reconciliation. The statement becomes
PAID only after full confirmed settlement: through its invoice whenever an
invoice exists, or through monthly-balance allocation only when no invoice
exists for the monthly summary. Pending, disputed or under-investigation
payments do not qualify, and the liability must not be settled twice.

An issued statement may exist without an invoice. In that case, monthly-balance
settlement is permitted only if no invoice exists for the monthly summary and
only full confirmed settlement of the same liability qualifies. The same
liability must not also be settled through another allocation. Settlement then:

- becomes the settlement of the monthly summary;
- changes the issued statement to PAID if it represents the same liability;
- changes assigned eligible commission records to PAID;
- does not create an invoice or duplicate the liability.

Invoice creation is permitted only before any monthly-balance settlement of
the summary. Under the common summary lock, invoice creation must re-read the
summary, statement and payment rows and reject the transaction if the summary
or statement is `PAID`, any assigned commission is `PAID`, or a confirmed
monthly-balance allocation exists. A statement settled through the
monthly-balance route remains paid and can never later produce an invoice.
Invoice creation otherwise copies only `INCLUDED` items from the statement's
immutable issued items; `EXCLUDED` and `CANCELLED_DRAFT` lines are never
invoice lines. It cannot recast settled liability as a new collectible
invoice.
An issued invoice must represent every eligible liability still assigned to
its monthly summary. Before a statement is issued, an eligible liability must
either be included or be carried forward to an available later period through
the audited assignment transaction; an unresolved omission blocks issuance.
If an un-invoiced liability is discovered after statement issuance but before
invoice creation, the statement remains immutable and invoice creation is
blocked until that liability is carried forward under the same controls. After
invoice creation, if an un-invoiced liability is discovered in the summary,
the invoice remains immutable and that liability may be carried forward only
if it has no invoice item and no confirmed monthly-balance settlement; use the
same locked, audited reassignment transaction and an available destination
period. The liability remains outstanding during the temporary summary
imbalance and cannot be settled through monthly balance while any invoice
exists for its source summary. The summary remains `INVOICED`/`OVERDUE` until
the liability is carried forward and every liability remaining assigned is
fully settled through its authoritative path. It may become `PAID` or
`CLOSED` only after all such liabilities are settled, subject to the ordinary
full-settlement closure rule.

An un-invoiced liability carried forward from an issued period must not be
present in an issued invoice item and must not have a confirmed monthly-balance
settlement. If it appears as an `EXCLUDED` issued statement line, preserve
that line as non-collectible history. Under deterministic locks on both
summaries, move its existing `monthly_summary_id` to the next billing period
not yet issued, recompute both summaries, and append audit history. Do not
change its original `eligible_at`, amount, rate snapshot, or the issued
statement/invoice. The move itself is not settlement and leaves the carried
commission `OUTSTANDING`. A summary may become `PAID` after recomputation only
if all liabilities still assigned to it have already been fully confirmed
through their authoritative settlement path. An included line in an issued
statement cannot be carried forward.

#### `commission_invoices`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission invoice |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider billed |
| `statement_id` | `UUID` | FK `commission_statements.id` | Unique | NOT NULL | Source statement |
| `invoice_reference` | `TEXT` | Unique | NOT NULL | None | Invoice reference |
| `total_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Invoice amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Invoice currency |
| `status` | `commission_invoice_status_enum` |  | NOT NULL | `ISSUED` | Invoice status |
| `issued_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Issue time |
| `due_at` | `TIMESTAMPTZ` |  | Nullable | None | Optional due time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Invoices are always issued at creation. The technical model does not maintain
invoice drafts. `status` therefore remains `ISSUED` at creation and `issued_at`
is populated automatically at the same time.

Permitted invoice transitions:

- `ISSUED -> OVERDUE` only when an approved overdue rule applies and the
  invoice remains unpaid.
- `ISSUED -> PAID` only after full confirmed payment.
- `OVERDUE -> PAID` only after full confirmed payment.
- `ISSUED/OVERDUE/PAID -> CANCELLED` is not an ordinary payment transition.
  Ordinary cancellation is disabled until a separately Founder-approved
  policy and replacement linkage are implemented. It must preserve the
  historical liability and cannot automatically reallocate or reissue it.

Cross-table invoice integrity requires:

- `commission_invoices.provider_profile_id` must equal
  `commission_statements.provider_profile_id`.
- The invoice's provider and source statement must correspond to the same
  provider and billing period.
- `commission_invoices.total_amount` must equal the sum of invoice item
  `line_amount` values.
- An invoice item amount must equal the matching source issued statement item
  `commission_amount_snapshot`.
- Invoice creation must be transactional and copy immutable source lines.
- A post-issuance commission dispute does not change or detach the invoice
  item. Block payment confirmation while any invoice commission is disputed;
  after resolution, accept full confirmed settlement against the same invoice.
- Carry-forward is prohibited for every commission record present in an
  issued invoice item, including one whose payment is pending, disputed or
  under investigation. Invoice ownership remains authoritative regardless of
  payment status.

### Monthly summary status lifecycle

`provider_monthly_commissions.status` uses
`monthly_commission_status_enum`:

- `OPEN`: The summary exists with eligible commission but no issued invoice
  and a positive outstanding balance.
- `INVOICED`: An issued invoice exists for the monthly summary and its
  complete billed liability is represented by that invoice. An omitted,
  un-invoiced liability blocks invoice creation until it is carried forward
  under the audited rule; it cannot be settled through monthly balance while
  any invoice exists for that summary and is not erased by invoice issuance.
- `PAID`: The full liability has been fully settled and confirmed through the
  invoice whenever one exists, or through monthly-balance allocation only when
  no invoice exists for the summary. Only full confirmed settlement qualifies;
  pending, disputed or under-investigation payments do not. Invoice allocation
  remains authoritative whenever an invoice exists, and the same liability
  must never be settled twice. A carry-forward is not payment; `PAID` is
  allowed only after every liability still assigned to the summary has been
  fully settled through its authoritative confirmed-payment path.
- `OVERDUE`: The summary remains unpaid and its due date or approved
  overdue threshold has been reached. Exact due date and threshold remain
  Founder decisions.
- `CLOSED`: The summary is fully settled and closed as an immutable billing
  record. Under ordinary operations, only fully settled summaries may be
  closed. Until a separate Founder-approved closure policy exists, an unpaid
  summary must not be administratively closed. Any future Founder-approved
  exception allowing closure with an amount outstanding must keep that
  liability explicitly recorded, traceable and recoverable; administrative
  closure is not payment and must not waive or erase liability. CLOSED records
  cannot accept new payment allocations under current operations. Any future
  approved exception must preserve a recovery path for outstanding liability.

Permitted operational transitions:

- `OPEN -> INVOICED` when an invoice is created and issued for the summary.
- `OPEN -> PAID` only for a full confirmed monthly-balance payment when no
  invoice exists.
- `INVOICED -> PAID` only after full confirmation of the invoice and only
  when no other liability remains outstanding in that summary.
- `OPEN/INVOICED -> OVERDUE` only when an approved scheduled process applies
  an approved due-date policy and a positive outstanding balance remains.
- `OVERDUE -> PAID` only after full confirmed payment.
- `PAID -> CLOSED` only through an authorized staff process and only after
  full settlement under current operations. The exact closure policy is
  unresolved. OPEN, INVOICED and OVERDUE summaries must not be administratively
  closed while unpaid unless a separate Founder-approved closure policy later
  allows it.
- Until a separate closure policy is approved, an unpaid monthly summary must
  remain OPEN, INVOICED or OVERDUE rather than becoming CLOSED. Administrative
  closure must never silently waive, erase or remove outstanding commission
  liability. Any future Founder-approved exception must preserve it explicitly
  as recorded, traceable and recoverable, and CLOSED must not be treated as
  PAID.

Scheduled processes may derive OVERDUE and update denormalized status, but
must not confirm payment. Staff-authorized transitions require audited actor
and reason data. CLOSED summaries are immutable; later corrections require a
separate approved process rather than silent status changes.

Carry-forward may recompute a non-CLOSED source summary and destination summary
only in the guarded, audited transaction described above. A summary with an
issued invoice remains `INVOICED` while any liability assigned to it remains
outstanding; it may transition to `PAID` only after all liabilities still
assigned to it have full confirmed settlement through their authoritative
allocation. Moving a liability does not count as settlement. A CLOSED or
already-PAID summary is never reopened or altered to accommodate a late
liability.

Invoice lifecycle and cancellation:

- `ISSUED` remains the authoritative collectible liability until full confirmed
  payment. Partial payment is not supported in the MVP.
- Ordinary operations may not transition an issued or overdue invoice to
  `CANCELLED`. The existing enum value is reserved until a separate
  Founder-approved cancellation/replacement policy is documented and
  implemented; no cancellation or reissue mechanism is currently authorized.
- A cancelled invoice, if enabled by a future approved policy, remains
  historical and must not be silently converted into a monthly-balance target.
  Any future replacement must atomically retire the old collectible path and
  establish exactly one successor invoice path for the same liability; this
  requires a later schema revision because the current one-invoice-per-
  statement constraint has no replacement linkage.
- Until that policy and schema revision exist, a cancelled invoice does not
  permit monthly-balance allocation, and all cancellation/replacement requests
  fail closed. Never cancel an invoice if doing so would remove the only
  traceable and recoverable collection path for outstanding liability.
- Existing commission records and statement items remain historical and
  immutable; invoice cancellation must never adjust or waive their amounts.

#### `commission_invoice_items`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Invoice line |
| `invoice_id` | `UUID` | FK `commission_invoices.id` | NOT NULL | None | Parent invoice |
| `commission_record_id` | `UUID` | FK `commission_records.id` | NOT NULL | None | Included commission |
| `line_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Invoice line amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency of the invoice line amount |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Each `(invoice_id, commission_record_id)` pair is unique. Preventing a
commission record from appearing in more than one issued invoice requires
transaction-level locking and a database trigger or equivalent procedural
check; a local partial unique index cannot evaluate the parent invoice status
cross-table. Invoice creation copies only issued statement items and must not
recalculate the original commission amount.
The source integrity rule is:

- Every `commission_invoice_item.commission_record_id` must exist in
  `commission_statement_items` under the invoice's source statement, and that
  source item must have `line_status = INCLUDED`.
- A cross-table check or transactional validation is required because ordinary
  foreign keys cannot prove this relationship.
- Invoice items are immutable after issuance. No invoice line may be modified
  or moved to another invoice.

#### `provider_commission_payments`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Provider commission payment |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Paying provider |
| `allocation_type` | `commission_payment_allocation_type_enum` |  | NOT NULL | None | Invoice or monthly balance |
| `invoice_id` | `UUID` | FK `commission_invoices.id` | Nullable | None | Invoice allocation target |
| `monthly_summary_id` | `UUID` | FK `provider_monthly_commissions.id` | Nullable | None | Monthly balance allocation target |
| `payment_reference` | `TEXT` |  | Nullable | None | Manual/provider-stated payment reference |
| `idempotency_key` | `UUID` | Unique | Nullable | None | Safe duplicate-record prevention key |
| `amount` | `NUMERIC(14,2)` |  | NOT NULL | None | Provider-stated paid amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Currency |
| `status` | `commission_payment_status_enum` |  | NOT NULL | `PENDING_CONFIRMATION` | Provider payment lifecycle |
| `provider_recorded_at` | `TIMESTAMPTZ` |  | Nullable | None | Provider record time |
| `wefix_confirmed_at` | `TIMESTAMPTZ` |  | Nullable | None | Staff confirmation time |
| `confirmed_by_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Staff account confirming WeFix payment |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

Exactly one allocation target must be populated:

- `allocation_type = INVOICE` requires `invoice_id` and prohibits
  `monthly_summary_id`.
- `allocation_type = MONTHLY_BALANCE` requires `monthly_summary_id` and
  prohibits `invoice_id`.

Invoice is the authoritative allocation target whenever an invoice exists for
the monthly summary. A provider commission payment must not allocate to both
the invoice and the corresponding monthly summary or count the same confirmed
liability in both places.

Full-payment validation for invoice allocation:

- Lock the invoice and any existing provider commission payment allocation
  rows in the confirming transaction.
- The payment amount must equal `commission_invoices.total_amount` minus any
  already confirmed amount. In the current model, no partial payment is
  supported, so the only confirmable amount is the full remaining outstanding
  invoice amount.
- Reject confirmation if the amount is lower or higher than the outstanding
  invoice amount.
- An invoice status of `ISSUED` or `OVERDUE` remains eligible for full-payment
  confirmation if it has a positive outstanding balance.
- Reject confirmation if the invoice status is `PAID`, `CANCELLED`, or any
  other state that does not represent an open issued liability.
- Reject confirmation if the invoice is already linked to another confirmed
  payment allocation.
- Reject confirmation while any commission record on the invoice is
  `DISPUTED`; a pending payment may not be confirmed until the commission
  dispute is resolved. Resolution resumes collection through this same
  invoice.

The payment status change alone must not confirm payment. Confirmation requires
the transaction-level amount, invoice, staff, timestamp and audit validations.

`MONTHLY_BALANCE` allocation is restricted to a summary for which no invoice
exists. It must not be used for a summary while any invoice exists.
This rule must be enforced transactionally or by a database constraint/trigger,
including concurrent submissions.

Full-payment validation for monthly-balance allocation:

- Lock the `provider_monthly_commissions` row and relevant payment allocation
  rows in the confirming transaction.
- The payment amount must equal the summary's positive
  `outstanding_amount`.
- Reject confirmation if the amount is lower or higher than the outstanding
  balance.
- Reject confirmation if the summary has an issued invoice.
- Reject confirmation if `outstanding_amount <= 0`.
- Reject confirmation if another confirmed or otherwise authoritative payment
  allocation already settles the summary.
- Reject confirmation while any commission liability assigned to the summary
  is `DISPUTED`; a dispute is not a payment and must be resolved first.

This is a provider-stated commission payment record, not a banking or gateway
transaction. Partial payments and overpayments are not supported in the MVP.
Any future change requires approval and a later schema revision. Duplicate
recording is prevented by the optional idempotency key and provider-wide
normalized-reference uniqueness across both allocation targets.

Payment confirmation audit:

- When `status = CONFIRMED`, `confirmed_by_account_id` and
  `wefix_confirmed_at` are required.
- `confirmed_by_account_id` must reference an authorized staff account; it
  must not be the paying provider or the provider account associated with the
  `provider_profile_id`.
- Provider self-confirmation is prohibited. Staff role and provider ownership
  must be enforced transactionally or by a database trigger.
- A confirmed payment cannot be reversed or moved to disputed/investigation/
  resolution in ordinary operations. No reversal workflow is approved. If a
  future Founder-approved policy permits one, preserve
  `confirmed_by_account_id` and `wefix_confirmed_at`, append the event to audit
  history, and define its settlement-total/status effects before implementation.

Allocation duplicate protection:

- The same real-world provider payment must not be represented once as an
  invoice allocation and again as a monthly-balance allocation. When supplied,
  the normalized reference is unique across all targets and statuses for the
  provider by a provider-wide unique expression index.
- Idempotency keys prevent duplicate application submission for the same
  request. They do not prove that a real-world payment is unique.
- Without a supplied reference or idempotency key, duplicate real-world payment
  detection is unresolved and must require manual review; no automatic match or
  confirmation may be inferred.

Cross-table provider integrity requires:

- For an invoice allocation, `provider_commission_payments.provider_profile_id`
  must equal `commission_invoices.provider_profile_id`.
- For a monthly-balance allocation,
  `provider_commission_payments.provider_profile_id` must equal
  `provider_monthly_commissions.provider_profile_id`.
- Ordinary foreign keys cannot compare these provider IDs; enforcement requires
  composite foreign keys or transactional/trigger validation.


#### `ratings`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Rating identifier |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `rater_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Rater |
| `rated_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Rated party |
| `score` | `SMALLINT` |  | NOT NULL | None | Rating 1–5 |
| `review_text` | `TEXT` |  | NOT NULL | None | Required written review submitted by the eligible customer |
| `visibility_status` | `rating_visibility_status_enum` |  | NOT NULL | `HIDDEN` | Hidden or published |
| `submitted_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Submission time |

The approved MVP review requirement is a customer rating and required written
review for an eligible booking, consistent with PRD FR-REV-001. A row-level
CHECK rejects empty/whitespace-only `review_text`; no maximum length is
specified here. `ct_rating_customer_eligibility` validates that
`rater_account_id = bookings.customer_account_id` and
`rated_account_id` equals the account owning the booking's provider profile.
The unique `(booking_id, rater_account_id)` key prevents duplicate initial
submissions. Providers cannot submit ratings for customers. A rating is
eligible only when the booking status is `COMPLETED` and its latest
`job_completions` submission is `CONFIRMED` or `ADMIN_CONFIRMED`; the trigger
defines latest as the row with the greatest `submission_number`. It rejects
cancelled, no-show, incomplete and otherwise invalid bookings.
Until a Founder rule is approved, an unresolved no-show report or any
rectification request not in `REJECTED` or `CONFIRMED` also blocks a review.
The parent relationship is revalidated under lock on insertion and on changes
to booking/completion eligibility so later status changes cannot silently
invalidate eligibility.

`visibility_status = HIDDEN` means the review is not publicly/provider
visible; only a moderation operation with explicit permission may change it
to `PUBLISHED`. No additional moderation status is introduced. Hidden reviews
are visible only to the submitting customer and authorized moderation staff.
The provider receives the review only after it is `PUBLISHED`. Every
visibility change is append-audited with actor, reason, old/new visibility,
timestamp and target ID.

Authenticated customers and providers read public reviews only through the
typed `api.list_published_provider_reviews(provider_profile_id)` projection.
It returns only rating ID, provider profile ID, score, written review and
submission time, and filters to `PUBLISHED`; it never returns reviewer account
or booking identifiers. Hidden reviews remain available only to their author
and authorized assigned moderators through separate scoped reads. No
authenticated role receives direct base-table SELECT that could expose
moderation or reviewer fields. Providers have no insert, update, delete or
moderation permission. Rejected/hidden content remains `HIDDEN`; no new
moderation status is introduced.

#### `rating_edit_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Edit event |
| `rating_id` | `UUID` | FK `ratings.id` | NOT NULL | None | Rating edited |
| `previous_score` | `SMALLINT` |  | NOT NULL | None | Prior score |
| `new_score` | `SMALLINT` |  | NOT NULL | None | New score |
| `previous_review_text` | `TEXT` |  | NOT NULL | None | Prior required review text |
| `new_review_text` | `TEXT` |  | NOT NULL | None | Updated required review text |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Customer/editor authorized by the approved edit policy |
| `reason` | `TEXT` |  | Nullable | None | Edit reason, if required by the approved edit policy |
| `edited_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Edit time |

### 4.6 Communication and Support

#### `chat_threads`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Thread identifier |
| `booking_id` | `UUID` | FK `bookings.id` | Nullable | None | Linked booking |
| `quotation_request_id` | `UUID` | FK `quotation_requests.id` | Nullable | None | Linked quotation request |
| `customer_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Customer participant |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider participant |
| `is_closed` | `BOOLEAN` |  | NOT NULL | `false` | Whether thread is closed |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Exactly one of `booking_id` or `quotation_request_id` should be set for a
thread.

Proposed integrity controls:

- A check constraint requires exactly one of `booking_id` and
  `quotation_request_id` to be non-null.
- A unique partial index on `chat_threads.booking_id` where
  `booking_id IS NOT NULL` ensures at most one primary thread per booking.
- A unique partial index on `chat_threads.quotation_request_id` where
  `quotation_request_id IS NOT NULL` ensures at most one primary thread per
  quotation request.

#### `chat_messages`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Message identifier |
| `thread_id` | `UUID` | FK `chat_threads.id` | NOT NULL | None | Parent thread |
| `sender_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Sender |
| `message_type` | `chat_message_type_enum` |  | NOT NULL | `TEXT` | Text, image or system event |
| `body` | `TEXT` |  | Nullable | None | Text content |
| `storage_file_id` | `UUID` | FK `storage_files.id` | Nullable | None | Image attachment |
| `sent_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Send time |
| `edited_at` | `TIMESTAMPTZ` |  | Nullable | None | Edit time if allowed |
| `deleted_at` | `TIMESTAMPTZ` |  | Nullable | None | Restricted deletion time |

#### `chat_message_reports`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Report identifier |
| `message_id` | `UUID` | FK `chat_messages.id` | NOT NULL | None | Reported message |
| `reported_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Reporter |
| `reason` | `TEXT` |  | NOT NULL | None | Report reason |
| `status` | `chat_report_status_enum` |  | NOT NULL | `OPEN` | Report lifecycle |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Report time |

#### `voice_call_records`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Call identifier |
| `booking_id` | `UUID` | FK `bookings.id` | NOT NULL | None | Related booking |
| `initiator_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Caller |
| `recipient_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Recipient |
| `status` | `voice_call_status_enum` |  | NOT NULL | None | Answered, missed, rejected or failed |
| `started_at` | `TIMESTAMPTZ` |  | Nullable | None | Call start |
| `ended_at` | `TIMESTAMPTZ` |  | Nullable | None | Call end |

#### `complaints`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Complaint identifier |
| `case_reference` | `TEXT` | Unique | NOT NULL | None | Human-readable case reference |
| `submitter_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Submitter |
| `booking_id` | `UUID` | FK `bookings.id` | Nullable | None | Linked booking |
| `quotation_request_id` | `UUID` | FK `quotation_requests.id` | Nullable | None | Linked marketplace request |
| `reported_rating_id` | `UUID` | FK `ratings.id` | Nullable | None | Review reported through this complaint, if applicable |
| `category` | `TEXT` |  | NOT NULL | None | Complaint category |
| `description` | `TEXT` |  | NOT NULL | None | Complaint description |
| `severity` | `complaint_severity_enum` |  | NOT NULL | `NORMAL` | Pending approved classification |
| `status` | `complaint_status_enum` |  | NOT NULL | `OPEN` | Complaint lifecycle |
| `resolution` | `TEXT` |  | Nullable | None | Recorded resolution |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `complaint_assignments`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Assignment identifier |
| `complaint_id` | `UUID` | FK `complaints.id` | NOT NULL | None | Linked complaint |
| `assignee_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Assigned staff |
| `assigned_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting assigner |
| `assigned_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Assignment time |
| `released_at` | `TIMESTAMPTZ` |  | Nullable | None | Release time |

#### `complaint_events`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Complaint event |
| `complaint_id` | `UUID` | FK `complaints.id` | NOT NULL | None | Linked complaint |
| `actor_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Acting account |
| `event_type` | `complaint_event_type_enum` |  | NOT NULL | None | Note, evidence, escalation or resolution |
| `details` | `TEXT` |  | Nullable | None | Event content |
| `customer_visible` | `BOOLEAN` |  | NOT NULL | `false` | Explicitly approved customer-facing update; internal by default |
| `storage_file_id` | `UUID` | FK `storage_files.id` | Nullable | None | Attached evidence |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

### 4.7 Notifications, Files and Audit

#### `notifications`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | In-app notification |
| `recipient_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Recipient |
| `event_type` | `TEXT` |  | NOT NULL | None | Stable notification type |
| `linked_entity_type` | `TEXT` |  | NOT NULL | None | Booking, quotation, complaint or etc |
| `linked_entity_id` | `UUID` |  | NOT NULL | None | Entity identifier |
| `title` | `TEXT` |  | NOT NULL | None | Notification title |
| `body` | `TEXT` |  | NOT NULL | None | Safe notification text |
| `read_at` | `TIMESTAMPTZ` |  | Nullable | None | Read time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

`NOTE`, `EVIDENCE`, `ASSIGNMENT` and `ESCALATION` events are always internal.
Only `STATUS_CHANGE` or `RESOLUTION` events may set
`customer_visible = true`, enforced by a row-local CHECK and operation-specific
staff RPC. Customer-visible rows expose only safe event type, details and
timestamp through a scoped read; never expose actor IDs, storage IDs or
internal rows to customers/providers. Internal notes and evidence metadata
are readable only by the Super Admin or authorized, actively assigned staff.
Events are append-only; corrections create new events and audit records.

#### `notification_outbox`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Outbox event |
| `event_key` | `TEXT` | Unique | NOT NULL | None | Idempotency key |
| `notification_id` | `UUID` | FK `notifications.id` | Nullable | None | Persisted in-app notification; repeated delivery attempts may share it |
| `payload` | `JSONB` |  | NOT NULL | None | Safe delivery payload |
| `status` | `notification_outbox_status_enum` |  | NOT NULL | `PENDING` | Pending, claimed, delivered or failed |
| `attempt_count` | `INTEGER` |  | NOT NULL | `0` | Delivery attempt count |
| `next_attempt_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Retry schedule |
| `claimed_at` | `TIMESTAMPTZ` |  | Nullable | None | Worker claim time |
| `delivered_at` | `TIMESTAMPTZ` |  | Nullable | None | Delivery time |
| `last_error` | `TEXT` |  | Nullable | None | Safe diagnostic error |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `push_device_tokens`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Token record |
| `account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Device owner |
| `device_id` | `TEXT` |  | NOT NULL | None | Stable application/device identifier |
| `platform` | `push_platform_enum` |  | NOT NULL | None | Android, iOS or web |
| `device_token` | `TEXT` |  | NOT NULL | None | Push credential |
| `is_enabled` | `BOOLEAN` |  | NOT NULL | `true` | Delivery opt-in state |
| `last_seen_at` | `TIMESTAMPTZ` |  | Nullable | None | Last registration activity |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Registration time |

#### `storage_files`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | File metadata identifier |
| `bucket_name` | `TEXT` |  | NOT NULL | None | Supabase Storage bucket |
| `object_path` | `TEXT` |  | NOT NULL | None | Storage object path |
| `owner_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Uploading account |
| `owner_entity_type` | `TEXT` |  | NOT NULL | None | Verification, booking, chat or complaint |
| `owner_entity_id` | `UUID` |  | NOT NULL | None | Owning entity |
| `file_category` | `storage_file_category_enum` |  | NOT NULL | None | Identity, evidence or chat image |
| `mime_type` | `TEXT` |  | NOT NULL | None | Validated MIME type |
| `size_bytes` | `BIGINT` |  | NOT NULL | None | Uploaded size |
| `checksum_sha256` | `TEXT` |  | Nullable | None | Recommended integrity check |
| `access_level` | `storage_access_level_enum` |  | NOT NULL | `PRIVATE` | Public or private access |
| `preservation_hold` | `BOOLEAN` |  | NOT NULL | `false` | Prevents ordinary deletion |
| `deleted_at` | `TIMESTAMPTZ` |  | Nullable | None | Restriction/deletion time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Metadata time |

#### `audit_logs`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Audit event |
| `actor_account_id` | `UUID` | FK `accounts.id` | Nullable | None | Acting account |
| `target_entity_type` | `TEXT` |  | NOT NULL | None | Target entity type |
| `target_entity_id` | `UUID` |  | Nullable | None | Target identifier |
| `action` | `TEXT` |  | NOT NULL | None | Performed action |
| `outcome` | `audit_outcome_enum` |  | NOT NULL | None | Success, denied or failed |
| `reason` | `TEXT` |  | Nullable | None | Required purpose/reason |
| `correlation_id` | `UUID` |  | Nullable | None | Request correlation |
| `ip_address` | `INET` |  | Nullable | None | Network address |
| `metadata` | `JSONB` |  | NOT NULL | `{}` | Controlled diagnostic details |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Event time |

## 5. Primary and Foreign Key Relationships

- `accounts.auth_user_id` maps to a Supabase Auth subject and must be unique.
- `customer_profiles.account_id` is a one-to-one account relationship.
- `provider_profiles.account_id` is a one-to-one provider account relationship.
- Individual and registered-business data extend `provider_profiles`.
- One provider may offer many services and cover many pilot areas.
- A customer address belongs to one account, while a quotation or booking
  captures the address used at that time.
- A quotation request has many quotations and one optional selection.
- A quotation has many immutable versions and optional revision requests.
- A quotation selection belongs to exactly one selected quote and creates a
  schedule-confirmation workflow.
- A booking belongs to one customer and one provider and may originate from an
  instant request or quotation selection.
- Booking status, cancellations, no-show reports and schedule proposals have
  append-oriented booking history.
- Job completion and evidence belong to a booking.
- Payment records belong to bookings but do not control booking state.
- Eligible bookings have at most one commission record. Commission records
  preserve the applied rate and eligible amount independently of later rate changes.
- Commission statements, invoice lines and provider payments are append-auditable
  and must not duplicate a commission record across a monthly period.
- Chat threads belong to a booking or quotation request, never both in normal
  use.
- Complaints may link to a booking or quotation request and have assignments,
  events and evidence.
- Notifications and outbox records link by stored entity type/id and recipient.
- Storage metadata can be linked to verification, booking, chat or complaint
  records through foreign-key-specific join tables or owner fields.
- Quotation request providers may have zero or more provider records.
  `quotation_id` on that table is optional and, if present, must match the
  request/provider pair.
- Address snapshots are independent immutable copies. Mutable
  `address_id` remains for account management and discovery context, while
  snapshot IDs on quotation requests and bookings preserve transaction history.
- Provider verification applications link to supporting private files through
  `provider_verification_documents`.
- Notifications are one-to-many with outbox attempts: one notification may have
  one or more delivery attempts, while outbox-only events may remain before a
  notification record is created.

### Cross-table quotation integrity

Strong referential integrity should be implemented with composite keys or
transaction/trigger validation:

- `quotation_selections.quotation_id` must have the same
  `quotation_request_id` as the selection.
- `quotation_selections.quotation_version_id` must have the same
  `quotation_id` as the selection.
- `quotations.current_version_id` must have the same `quotation_id`.
- `quotation_request_providers.quotation_id`, if set, must have the same
  `quotation_request_id` and `provider_profile_id`.

These cross-table rules must be enforced transactionally or with constraints
and must not rely solely on client validation.

### Ownership and relationship integrity

- Declare the following composite keys and foreign keys (the referenced
  unique keys must be declared before each FK):
  - `addresses`: `UNIQUE (id, account_id)`; both `quotation_requests` and
    `bookings` use `FOREIGN KEY (address_id, customer_account_id)
    REFERENCES addresses (id, account_id) ON DELETE RESTRICT`.
  - `quotations`: `UNIQUE (id, quotation_request_id, provider_profile_id)`;
    `quotation_request_providers(quotation_id, quotation_request_id,
    provider_profile_id)` references that tuple when `quotation_id` is not
    null.
  - `quotation_versions`: `UNIQUE (id, quotation_id)`;
    `quotation_selections(quotation_version_id, quotation_id)` references
    that tuple.
  - `commission_records`: bookings declare `UNIQUE (id, provider_profile_id)`;
    commission records use `FOREIGN KEY (booking_id, provider_profile_id)
    REFERENCES bookings (id, provider_profile_id) ON DELETE RESTRICT`.
  - `commission_records(commission_rate_id, rate_percentage_snapshot,
    rate_effective_from_snapshot)` references the corresponding unique
    `(id, rate_percentage, effective_from)` on `commission_rates`.
  - `ratings` declares `UNIQUE (id, booking_id)`; a complaint with
    `reported_rating_id` uses `FOREIGN KEY (reported_rating_id, booking_id)
    REFERENCES ratings (id, booking_id) ON DELETE RESTRICT`.
- The composite keys above prevent mismatched parent identifiers, but do not
  prove all lifecycle and parent-chain relationships. Implement the following
  named, deferred constraint-trigger checks; each trigger must raise an
  exception on mismatch. Before reading a referenced parent value, lock that
  parent row `FOR UPDATE`, then re-read and validate it. `FOR KEY SHARE` is
  insufficient because PostgreSQL permits it to coexist with updates to
  non-key parent columns used by these invariants.
  - `ct_quotation_selection_integrity` on
    `quotation_selections`: selected quotation belongs to
    `quotation_request_id`, selected version belongs to `quotation_id`, and
    `selected_by_account_id` equals that request's customer. On
    `bookings`, `ct_booking_selection_integrity` additionally requires the
    booking customer/provider/service to match the selected request/quotation
    and the selected quote version. For instant bookings,
    `quotation_selection_id` remains null.
  - `ct_quotation_current_version_integrity` on `quotations`: a non-null
    `current_version_id` must reference a version of that same quotation.
  - `ct_address_snapshot_owner` on request/booking insert: if
    `source_address_id` is populated, it must equal the record's `address_id`
    and belong to its customer. Snapshot data is immutable afterward.
  - `ct_provider_subtype_integrity` on provider and subtype-table
    insert/update/delete, `DEFERRABLE INITIALLY DEFERRED`: at commit, exactly
    one subtype row exists and matches `provider_type`. This check cannot be
    reduced to a simple FK because both subtype tables are optional one-to-one
    extensions.
  - `ct_provider_verification_document_integrity` on
    `provider_verification_documents`: the document's `provider_type` must
    match the provider type reached through its application, and any
    `reviewed_by_account_id` must be an authorized reviewer for that
    application. Reject mismatches rather than trusting the duplicated type
    value.
  - `ct_chat_participants` on chat thread insert/update: the customer and
    provider must equal the booking parties, or the request customer and an
    invited/eligible provider in `quotation_request_providers`. Reject changes
    to parent participant IDs after messages exist.
  - `ct_rating_customer_eligibility` on rating insert and on relevant
    booking/completion changes: the rater must be the linked booking's
    customer; the rated account must own that booking's provider profile; the
    booking must be `COMPLETED`; the latest completion submission must be
    `CONFIRMED` or `ADMIN_CONFIRMED`; no unresolved no-show report may exist;
    and no rectification request may remain outside `REJECTED` or `CONFIRMED`.
    Lock the booking and relevant completion/no-show/rectification rows, then
    re-read before validating. If an update would make an existing
    rating ineligible, reject that update unless a separately approved
    moderation/eligibility policy governs it. Providers cannot rate customers. The trigger
    checks eligibility from parent rows, not caller-supplied participant IDs.
  - `ct_complaint_parent_and_submitter` on complaint insert/update and parent
    participant changes: exactly one supported parent is required by a
    row-level CHECK; the trigger validates submitter participation for that
    booking or quotation request. A rating-related complaint must reference
    the same booking as the rating through a composite FK and must not use a
    quotation-request parent. No unlinked or other polymorphic complaint type
    is supported.
  - `ct_job_evidence_owner` on job-evidence insert/update: when either purpose
    ID is set, its completion/rectification event must belong to the same
    `booking_id`; enforce the row-local allowed-purpose/category rule
    separately.
  - `ct_storage_parent_integrity` on `storage_files` and each typed-link
    insert: `file_category`, owner account, parent type/ID and typed-link row
    must agree. Validate provider verification files against the uploader's
    own application; request attachments against their request; job evidence
    against its booking; chat images against a participant's thread; and
    complaint evidence against the authorized case. Reject orphaned or
    mismatched storage metadata before finalization.
  - `ct_commission_source_integrity` on commission record insert and changes
    to its source booking/rate/summary: provider must equal the booking
    provider; `eligible_amount` must equal the booking's final accepted price;
    `eligible_at` must fall within the referenced rate's half-open effective
    period; and a linked monthly summary must have the same provider. Validate
    the summary assignment against the MYT cutoff and actual billing-period
    rules; do not require the summary period to contain `eligible_at`.
  - `ct_commission_rate_approval_integrity` on commission-rate insert and
    permitted prior-row closure: the approver must be the one configured
    active staff account with `accounts.is_founder_approver = true`; the
    authenticated Founder-only RPC must verify the caller's `auth.uid()`
    maps to that account; append-only proposal and approval `audit_logs`
    events must target the rate-row ID, the proposal actor must match
    `created_by_account_id`, and the approval actor/time must match the
    Founder fields. All rate/audit writes are atomic. Runtime roles cannot set
    or change the Founder flag.
  - `ct_commission_statement_item_integrity` on statement-item changes and
    commission billing-period reassignment: an INCLUDED line must match the
    statement's provider/summary, immutable commission amount and `MYR`
    currency from its source commission. EXCLUDED
    historical lines may refer to a carried-forward commission only when the
    line is non-collectible and no invoice item exists; a CANCELLED_DRAFT
    line remains valid only under a DRAFT parent. Reassignment must reject
    issued-invoice items and confirmed monthly-balance settlement, lock and
    revalidate source/destination summaries, and append audit history.
  - `ct_invoice_source_integrity` on invoice-item insert/update and invoice or
    statement source changes: every invoice item must be in the invoice's
    source statement, match an `INCLUDED` statement-item commission ID and
    amount/currency, and match provider ownership through the statement,
    summary and commission. Invoice and statement totals aggregate only
    matching `MYR` line rows.
    Issued invoice/statement items reject update/delete.
- Parent IDs and immutable source values used by these checks must not be
  mutable after dependent records exist. Add `BEFORE UPDATE` guards on the
  relevant booking, quotation, statement and invoice columns. For any
  permitted parent-field change, the parent update routine must acquire
  `FOR UPDATE` on that parent before changing the field, then revalidate all
  dependent rows under that lock. Child creation and parent mutation therefore
  contend on the same row lock; whichever acquires it second must re-read the
  committed/current values and validate the invariant before commit. No
  check-then-write path may rely on an unlocked `NOT EXISTS` query.
- Trigger implementations must be idempotent and handle DELETE/UPDATE by
  validating both old and new parent keys. Constraint triggers are
  `AFTER ... FOR EACH ROW DEFERRABLE INITIALLY DEFERRED`; local checks such as
  exactly-one-parent and nonnegative values remain ordinary row-level CHECKs.
  Do not use a trigger that silently repairs or rewrites financial amounts.

- Provider subtype consistency spans `provider_profiles` and its subtype
  tables. A deferred constraint trigger must enforce exactly one matching
  subtype: `INDIVIDUAL` requires `individual_provider_profiles` only, and
  `REGISTERED_BUSINESS` requires `registered_business_profiles` only. A
  row-level CHECK cannot enforce this cross-table invariant.
- Add `UNIQUE (addresses.id, addresses.account_id)` and composite foreign
  keys from `quotation_requests(address_id, customer_account_id)` and
  `bookings(address_id, customer_account_id)` to that pair. This prevents a
  caller from using another account's mutable address. A transaction/trigger
  must also validate the snapshot's source address and owner when the snapshot
  is created; snapshot contents remain independent and immutable.
- `chat_threads` must have exactly one booking or quotation-request parent
  (row-level CHECK). A deferred constraint trigger validates that the thread's
  customer and provider are the booking participants, or that its customer
  owns the quotation request and its provider is the request's invited/
  eligible provider. Parent uniqueness is enforced separately.
- `ct_rating_customer_eligibility` validates that each rating's rater is the
  booking customer, the rated account owns the booking's provider profile,
  the booking is `COMPLETED`, and its latest completion submission is
  `CONFIRMED` or `ADMIN_CONFIRMED`. It rejects cancelled, no-show and
  incomplete bookings. Until a Founder decision says otherwise, an
  unresolved no-show report or unconfirmed rectification request also blocks
  review submission. Providers cannot rate customers.
- A complaint must reference exactly one supported parent: a booking or a
  quotation request (row-level XOR CHECK). A deferred constraint trigger
  validates that the submitter is a participant in the selected interaction.
  For a rating complaint, a composite foreign key requires the rating and
  complaint to reference the same booking. No unlinked or unsupported
  polymorphic parent is allowed. Complaint assignment and event rows reference
  the same complaint; assignee authorization is transactional.
- `job_evidence` ownership by completion/rectification event and its booking
  requires a trigger or transaction check, because ordinary CHECK constraints
  cannot query the referenced rows.
- Polymorphic references in `storage_files`, `notifications` and
  `audit_logs` are not foreign keys. A trusted transaction must validate
  entity type, entity ID, ownership/recipient scope and the corresponding
  typed parent. RLS must not authorize access solely from a client-supplied
  type/ID pair.

### Foreign-key deletion behavior

Every foreign key uses `ON DELETE RESTRICT` unless an exception below is
explicitly listed. The only currently specified exception is
`address_snapshots.source_address_id ON DELETE SET NULL`. No `ON DELETE
CASCADE` behavior is currently authorized; any future cascade requires a
specific schema revision and approval even for disposable mapping rows.
Physical deletion is not the normal lifecycle for accounts,
providers, bookings, complaints, financial records or audit records; use
deactivation/soft removal and retain the referenced rows. No financial or
audit child is deleted by cascading from its parent.

- `address_snapshots.source_address_id` may use `ON DELETE SET NULL`; the
  immutable snapshot fields preserve the address used for the transaction.
  This is the only currently specified SET NULL relationship. All other
  optional historical actor/source references remain RESTRICT.
- Account deactivation does not delete the account row. Actor foreign keys in
  histories and audit records therefore remain resolvable.

## 6. Relationship Cardinality

| Relationship | Cardinality |
|---|---|
| Account → Customer Profile | 1:0/1 |
| Account → Provider Profile | 1:0/1 |
| Provider Profile → Individual/Business Detail | 1:0/1 for one subtype |
| Provider → Verification Applications | 1:N |
| Provider → Services | M:N through `provider_services` |
| Provider → Pilot Areas | M:N through `provider_service_areas` |
| Customer → Addresses | 1:N |
| Quotation Request → Quotations | 1:N |
| Quotation → Versions | 1:N |
| Quotation Request → Selection | 1:0/1 |
| Customer/Provider → Booking | 1:N on each side |
| Booking → Status History | 1:N |
| Booking → Schedule Proposals | 1:N |
| Booking → Payment Record | 1:0/1 in the MVP model |
| Booking → Job Evidence | 1:N |
| Booking → Job Completion Submission | 1:N |
| Booking → Chat Thread | 1:1 unique partial relationship |
| Quotation Request → Chat Thread | 1:1 unique partial relationship |
| Complaint → Events/Assignments | 1:N |
| Booking → Commission Record | 1:0/1 |
| Commission Record → Status History | 1:N |
| Provider → Monthly Commission Summary | 1:N |
| Monthly Summary → Commission Statement | 1:0/1; no duplicate period statements |
| Commission Statement → Statement Items | 1:N |
| Commission Statement → Invoice | 1:0/1 |
| Commission Invoice → Invoice Items | 1:N |
| Provider → Commission Payments | 1:N |
| Invoice/Monthly Summary → Commission Payments | 1:N by one authoritative allocation target |
| Account → Notifications | 1:N |
| Account → Push Devices | 1:N |
| Account → Audit Events | 1:N where applicable |
| Quotation Request → Provider Response Records | 1:N |
| Verification Application → Supporting Documents | 1:N |
| Address Snapshot → Quotation Request/Booking | 1:N in aggregate |
| Notification → Outbox Attempts | 1:N |

## 7. Required Indexes

PostgreSQL does not automatically index referencing-side foreign-key columns.
The list below is the documented baseline for known query, authorization,
uniqueness and reconciliation paths; it is not a claim that every FK column
has a standalone index. Before implementation, compare the full FK register
and RLS ownership filters with expected query patterns and data volume, add
indexes where joins, parent-change/delete checks or scoped reads require them,
and verify representative plans. Do not add blanket indexes without a
workload or integrity need.

- `accounts(auth_user_id)`, unique.
- `accounts(is_founder_approver) WHERE is_founder_approver`, unique partial
  index so no more than one designated Founder account exists.
- `accounts(support_assigned_to_account_id)` where non-null.
- `customer_profiles(account_id)`, unique.
- `provider_profiles(account_id)`, unique.
- `provider_profiles(verification_status, profile_readiness, availability_status)`.
- `provider_verification_applications(provider_profile_id, status)`.
- `provider_verification_applications(assigned_to_account_id, status)` where
  `assigned_to_account_id IS NOT NULL`.
- `services(category_id, is_active)`.
- `provider_services(provider_profile_id, service_id, status)`.
- `provider_service_areas(provider_profile_id, pilot_area_id, status)`.
- `addresses(account_id, is_deleted)`.
- `addresses(id, account_id)`, unique for address-owner composite foreign keys.
- `addresses(pilot_area_id)`.
- `quotation_requests(customer_account_id, status, created_at)`.
- `quotation_requests(operations_assigned_to_account_id, status)` where
  `operations_assigned_to_account_id IS NOT NULL`.
- `quotation_request_providers(quotation_request_id, provider_profile_id)`, unique.
- `quotations(id, quotation_request_id, provider_profile_id)`, unique for the
  composite provider-response foreign key.
- `quotation_request_providers(provider_profile_id, response_status)`.
- `address_snapshots(source_address_id)`.
- `provider_verification_documents(application_id, document_type)`.
- `provider_verification_documents(storage_file_id)`.
- `provider_verification_events(application_id, created_at)`.
- `quotations(quotation_request_id, provider_profile_id, status)`.
- `quotation_versions(quotation_id, version_number)`, unique.
- `quotation_versions(id, quotation_id)`, unique for the version/quote
  composite foreign key.
- `quotation_versions(valid_until)`.
- `quotation_selections(quotation_request_id)`, unique.
- `quotation_selections(quotation_id)`.
- `quotation_selections(quotation_version_id)`.
- `quotation_selections(quotation_request_id, quotation_id, quotation_version_id)`.
- `bookings(customer_account_id, status, created_at)`.
- `bookings(id, provider_profile_id)`, unique for the commission source FK.
- `bookings(provider_profile_id, status, scheduled_start_at)`.
- `bookings(operations_assigned_to_account_id, status)` where
  `operations_assigned_to_account_id IS NOT NULL`.
- `bookings(address_snapshot_id)`.
- `bookings(quotation_selection_id)`, unique where
  `quotation_selection_id IS NOT NULL`; one selected quotation creates at
  most one booking.
- `booking_status_history(booking_id, created_at)`.
- `booking_schedule_proposals(booking_id, status)`.
- `booking_cancellations(booking_id)`.
- `booking_no_show_reports(booking_id, status)`.
- `job_evidence(booking_id, evidence_type)`.
- `job_completions(booking_id, submission_number)`, unique.
- `direct_payment_records(booking_id)`, unique.
- `direct_payment_records(booking_id, status)`.
- `payment_status_history(direct_payment_record_id, created_at)`.
- `commission_records(booking_id)`, unique.
- `commission_records(booking_id, provider_profile_id)`, composite unique FK
  support for matching the booking provider where composite enforcement is used.
- `commission_rates(is_active, effective_from, effective_to)`.
- `commission_rates(id, rate_percentage, effective_from)`, unique for the
  immutable commission-rate snapshot foreign key.
- `commission_records(provider_profile_id, status, created_at)`.
- `commission_records(monthly_summary_id, status, eligibility_status)` for
  billing-period reconciliation and carry-forward checks.
- `commission_status_history(commission_record_id, created_at)`.
- `provider_monthly_commissions(provider_profile_id, period_start)`, unique;
  enforce month-range exclusion as described in Sections 4.5 and 8.
- `commission_statements(monthly_summary_id)`, unique.
- `commission_statements(provider_profile_id, period_start, period_end)`, unique.
- `commission_statement_items(statement_id, commission_record_id)`, unique.
- Remove the proposed parent-status-dependent global partial indexes for
  issued statement items and issued invoice items.
- Keep local uniqueness:
  `(statement_id, commission_record_id)` and
  `(invoice_id, commission_record_id)`.
- Enforce cross-record issuance uniqueness with transaction locks and triggers.
- `commission_statement_items(line_status)`, index for draft exclusion review.
- `commission_invoices(statement_id)`, unique.
- `commission_invoices(invoice_reference)`, unique.
- `commission_invoice_items(invoice_id, commission_record_id)`, unique.
- `provider_commission_payments(provider_profile_id, status, created_at)`.
- `provider_commission_payments(confirmed_by_account_id, status)`.
- `provider_commission_payments(idempotency_key)`, unique where non-null.
- `provider_commission_payments(invoice_id)`, unique where
  `invoice_id IS NOT NULL AND status = 'CONFIRMED'`.
- `provider_commission_payments(monthly_summary_id)`, unique where
  `monthly_summary_id IS NOT NULL AND status = 'CONFIRMED'`.
- One provider-wide unique expression index on
  `provider_commission_payments(provider_profile_id,
  upper(regexp_replace(btrim(payment_reference), '[[:space:]]+', '', 'g')))`
  where `payment_reference IS NOT NULL AND
  regexp_replace(btrim(payment_reference), '[[:space:]]+', '', 'g') <> ''`.
  This replaces target-scoped reference uniqueness and covers all settlement
  targets/statuses.
- `ratings(booking_id, rater_account_id)` and `ratings(id, booking_id)`,
  unique.
- `chat_threads(booking_id)`, `chat_threads(quotation_request_id)`.
- `chat_messages(thread_id, sent_at)`.
- `chat_message_reports(status, created_at)`.
- `chat_message_reports(message_id)`.
- `voice_call_records(booking_id, started_at)`.
- `complaints(status, severity, created_at)`.
- `complaints(reported_rating_id)` where non-null.
- `complaint_assignments(complaint_id, assignee_account_id)`, unique where
  `released_at IS NULL`.
- `complaint_events(complaint_id, created_at)`.
- `job_evidence(job_completion_id)` where non-null.
- `job_evidence(rectification_event_id)` where non-null.
- `notifications(recipient_account_id, read_at, created_at)`.
- `notification_outbox(status, next_attempt_at)`.
- `notification_outbox(notification_id)`.
- `push_device_tokens(account_id, device_id)`, unique.
- `push_device_tokens(account_id, is_enabled)`.
- `storage_files(owner_entity_type, owner_entity_id)`.
- `storage_files(owner_account_id, file_category)`.
- `storage_files(bucket_name, object_path)`, unique.
- `audit_logs(target_entity_type, target_entity_id, created_at)`.
- `audit_logs(actor_account_id, created_at)`.

## 8. Constraint Types and Transaction Integrity

PostgreSQL constraint types are not interchangeable. An ordinary `CHECK` is
limited to the current row; it must not query another table or enforce an
aggregate. Use `UNIQUE` for duplicate keys, foreign keys for references,
`EXCLUDE` for overlapping ranges, triggers for cross-row invariants, and
transaction-level validation for coordinated financial and workflow changes.

### Unique constraints

- `accounts.auth_user_id`; at most one Founder approver via
  `UNIQUE (is_founder_approver) WHERE is_founder_approver`; one
  customer/provider profile per account.
- One active `account_roles` row per account and role; revocation is retained
  and reassignment creates a new row.
- One selection per quotation request; one quotation and one provider response
  per provider/request; one version number per quotation.
- Composite unique keys `(id, quotation_request_id, provider_profile_id)` on
  `quotations`, `(id, quotation_id)` on `quotation_versions`, and
  `(id, provider_profile_id)` on `bookings` support the cross-table foreign
  keys in Section 5.
- One direct payment record per booking; one commission record per booking.
- One commission assignment per commission record; one summary and primary
  statement per provider/calendar month.
- `commission_rates(id, rate_percentage, effective_from)` supports the
  commission-record snapshot foreign key.
- One statement item per statement/commission and one invoice item per
  invoice/commission; one invoice per statement.
- One booking per non-null quotation selection; one completion submission
  number per booking; one rating per rater per booking.
- One push-device row per account/device and one stable outbox event key.
- One provider-wide normalized payment reference across every settlement
  target, payment status and concurrent transaction (see Section 7).

Global uniqueness of a collectible commission across issued statements and
invoices is dependent on parent/line state and cannot be expressed as a
partial unique index joining to those parents. Enforce it transactionally
with row locks and triggers. An issued `EXCLUDED` or a DRAFT
`CANCELLED_DRAFT` historical line is non-collectible and may remain linked to
the commission after an authorized carry-forward; it must never be copied
into an invoice.
Only one current billing assignment and one collectible issued invoice path
may exist for a liability. Local statement/invoice item uniqueness remains a
normal `UNIQUE`.

### Row-level CHECK constraints

These are checks of fields on the same row only:

- Ratings: `score BETWEEN 1 AND 5`.
- Ratings: `length(btrim(review_text)) > 0`; written review text is required.
- Currency-bearing rows: `currency_code = 'MYR'` on `quotation_versions`,
  `provider_services`, `bookings`, `direct_payment_records`,
  `commission_records`, `provider_monthly_commissions`,
  `commission_statements`, `commission_statement_items`,
  `commission_invoices`, `commission_invoice_items` and
  `provider_commission_payments`.
- Availability: `weekday BETWEEN 1 AND 7`, `start_time < end_time`;
  unavailability: `start_at < end_at`.
- Storage: `size_bytes >= 0`; `storage_files` enforces the category MIME
  allowlist and 10 MiB/20 MiB maximum for the row's category; a
  preservation-held file cannot be marked deleted. These are row-local
  checks; validating actual bytes and malware scanning occurs before the
  trusted finalization transaction inserts metadata.
- Statement-line exclusion (`EXCLUDED` or `CANCELLED_DRAFT`) requires
  `excluded_at`, `excluded_by_account_id` and a reason; `INCLUDED` has no
  exclusion metadata.
- Coordinates for job evidence and voice-call records are within valid ranges.
- Direct-payment amount is NULL or non-negative; quote/listed prices are
  non-negative; scheduled end is later than a non-null scheduled start.
- Commission rate: `rate_percentage >= 0`, `effective_to IS NULL OR
  effective_to > effective_from`, and `founder_approved_at <= effective_from`.
- Commission record: eligible amount and commission amount are non-negative;
  `commission_amount = ROUND(eligible_amount *
  rate_percentage_snapshot / 100, 2)`; the currency is `MYR`.
- Provider monthly summary: `period_start` is the first day of a month and
  `period_end` is the first day of the following month; all four stored totals,
  including `total_eligible_amount`, are non-negative.
- Provider commission payment: `amount > 0`, status `CONFIRMED` requires both
  `confirmed_by_account_id` and `wefix_confirmed_at`, and exactly one of
  `invoice_id` or `monthly_summary_id` is non-null.
- Booking source `QUOTATION` requires `quotation_selection_id`;
  `INSTANT_BOOKING` requires it to be NULL. A non-null quotation selection is
  unique.
- Chat thread and complaint parent columns each require exactly one supported
  parent ID.
- Complaints require exactly one parent:
  `(booking_id IS NOT NULL) <> (quotation_request_id IS NOT NULL)`.
  A non-null `reported_rating_id` requires a booking parent, and the composite
  FK to `ratings(id, booking_id)` proves it is the same booking.
- `complaint_events.customer_visible` may be true only for `STATUS_CHANGE` or
  `RESOLUTION`; all other event types are internal.
- Evidence purpose fields must satisfy their row-local XOR/type rules; whether
  their referenced records belong to the same booking is cross-table logic.

The commission amount calculation is row-local because its snapshots are on
the same row. The rate lookup/effective-period validation, source booking
price, provider ownership and every aggregate remain cross-table checks.
Every monetary amount has an explicit `currency_code` column constrained to
`MYR`, including provider listed prices and statement/invoice lines. Trusted
write routines also verify that each line currency matches its parent and
source record; aggregation must reject any mismatch rather than convert or
silently compare unlike currencies. A non-MYR currency is outside MVP scope
and requires a separately approved schema change.

### Foreign keys and delete actions

All foreign-key relationships and the default `ON DELETE RESTRICT` behavior,
including the single `address_snapshots.source_address_id ON DELETE SET NULL`
exception, are specified in Section 5. No CASCADE behavior is authorized.
The foreign key from a commission record to its rate row also
matches `(commission_rate_id, rate_percentage_snapshot,
rate_effective_from_snapshot)` to `(id, rate_percentage, effective_from)`.
Use an address-owner composite foreign key for request/booking address
ownership. Foreign keys do not by themselves validate the application-level
participant rules described in Section 5.

### EXCLUDE constraints

- `commission_rates`: exclude overlap on
  `tstzrange(effective_from, effective_to, '[)')` using GiST.
- `provider_monthly_commissions`: exclude overlap for the same provider on
  `(provider_profile_id WITH =, daterange(period_start, period_end, '[)') WITH
  &&)`, using `btree_gist`. Canonical calendar-month boundaries and the unique
  `(provider_profile_id, period_start)` key provide a second guard.

### Triggers and transaction-level enforcement

Use deferred constraint triggers or trusted transactional validation for:

- Provider subtype/type matching; address snapshot ownership; booking/quote
  source consistency; chat participants; rating participants; complaint
  submitter/parent; evidence booking/purpose-owner consistency.
- Matching commission provider to booking and monthly summary; selecting a
  rate effective at `eligible_at`; matching immutable source amount and rate
  snapshots; commission/statement/invoice item ownership and amount equality.
- Statement, invoice and monthly-summary totals; payment allocation target,
  provider match and full-outstanding-amount checks; preventing a liability
  from being allocated or settled twice.
- Immutable issued statement/invoice lines, approved rate changes, status
  transitions and append-only status/audit records.

### Atomicity, concurrency and failure handling

- Run commission eligibility capture, summary aggregation, statement
  issuance, invoice creation, payment confirmation, rate changes and their
  audit-history inserts in single database transactions.
- Use `READ COMMITTED` isolation for the settlement procedure with explicit
  row locks and fresh validation queries after the locks are acquired. Do not
  make a decision from a transaction-snapshot read taken before waiting on a
  lock. A SERIALIZABLE implementation is also valid only if it retries
  SQLSTATE `40001` by rerunning the whole transaction with the same
  idempotency key; a serialization failure is not a successful settlement.
- Resolve and lock a common provider-monthly-summary row first for both
  settlement routes: for an invoice target, read its source statement to find
  `monthly_summary_id`, then lock that summary `FOR UPDATE`; for a monthly
  balance target, lock the supplied summary `FOR UPDATE`. Next, in this fixed
  order, lock the invoice if any, payment row, statement row, then all affected
  commission rows ordered by UUID `FOR UPDATE`. Re-read and validate payment
  target, invoice/statement/summary links, provider, status and amounts after
  acquiring locks. All writers that can assign commissions, change summary
  totals, issue an invoice or confirm a payment must lock the same summary
  row first. This common serialization point prevents invoice and
  monthly-balance paths from racing on one liability. Commission dispute
  changes and carry-forward must lock the same summary row(s) before changing
  financial status or assignments.
- `provider_commission_payments` uses unique partial indexes on
  `(invoice_id) WHERE status = 'CONFIRMED'` and
  `(monthly_summary_id) WHERE status = 'CONFIRMED'`. These are final
  one-confirmed-payment-per-target guards, not substitutes for amount or
  cross-target checks. The summary lock and post-lock invoice-existence check
  prevent the same liability from being confirmed through another target.
- The confirmation routine is the only permitted operation to set a payment
  `CONFIRMED`. It verifies current state is `PENDING_CONFIRMATION`, exact
  full outstanding amount and provider ownership, then performs a guarded
  `UPDATE ... WHERE id = $payment_id AND status =
  'PENDING_CONFIRMATION'`; exactly one row must change. It updates invoice,
  statement, summary and included commission statuses/totals and inserts all
  history/audit rows before commit. No client may update status or totals
  directly.
- When inserting a new eligible commission, lock its booking `FOR UPDATE`,
  then lock the effective commission-rate row `FOR SHARE`; determine and
  verify the rate against immutable `eligible_at` after locking. Resolve the
  actual billing period using the approved MYT cutoff and whether the period
  is still available for issuance; do not infer billing period solely from
  the UTC calendar date. Create the provider's canonical month summary with
  `INSERT ... ON CONFLICT (provider_profile_id, period_start) DO NOTHING`,
  then select that row `FOR UPDATE` before assigning the commission;
  concurrent creators therefore serialize on the same unique summary key. A
  unique booking commission key and summary constraints guard retries.
- Carry-forward locks both source and destination monthly-summary rows in a
  deterministic order by `(provider_profile_id, period_start, id)`, then locks
  the relevant statement/invoice/payment rows and commission rows in the
  global order. After locking, re-read and verify the source assignment,
  destination period availability, provider, `OUTSTANDING` financial status,
  `ELIGIBLE` eligibility status, absence of an invoice item and absence of a
  confirmed monthly-balance settlement. Reject if a statement line is
  `INCLUDED`, the liability has been settled, either summary is `PAID`/`CLOSED`,
  or the destination has been issued. Permit only
  a non-collectible `EXCLUDED` historical statement line, a
  `CANCELLED_DRAFT` line under a still-DRAFT parent, or no statement line to
  remain at source. Recompute both summaries, append the assignment
  audit event, and commit all changes atomically.
- For a source summary without an invoice, do not carry forward while a
  monthly-balance payment is `PENDING_CONFIRMATION`, `DISPUTED` or
  `UNDER_INVESTIGATION`. Resolve the payment case without confirmation first;
  a `RESOLVED` payment is not settlement and cannot later be confirmed.
- The lock order above applies to all operations that touch these rows. On
  deadlock (`40P01`), retry the entire idempotent transaction with bounded
  retries; on constraint, authorization, amount or invariant failure, roll
  back and return an explicit failure. Do not retry semantic conflicts as
  success.
- Settlement routine sequence:
  1. Begin a `READ COMMITTED` transaction and authenticate/authorize the
     caller. Reject a missing actor or unsupported payment state.
  2. Resolve the monthly-summary ID from the payment's immutable target. For
     an invoice target, read its invoice/statement link to determine the
     summary; do not make a settlement decision from this preliminary read.
  3. Lock the summary row `FOR UPDATE`, then lock its invoice if one exists,
     the selected payment row, its statement, and included commission rows in
     the global order above. Verify the payment target did not change.
  4. Re-read all target and source rows after locking. Verify provider
     equality, target authority, absence of any invoice for the monthly-
     balance route, payment status `PENDING_CONFIRMATION`, exact full
     outstanding amount, and all source commission statuses/ownership.
  5. Perform guarded status updates. Require exactly one pending payment row
     to transition to `CONFIRMED`; rely on the confirmed-target unique partial
     index as a final guard. Update all affected totals and statuses from
     authoritative locked rows, not request payload totals.
  6. Insert payment/commission history and `audit_logs`; commit only after
     every affected row and reconciliation equation passes. Any failed guard,
     unique violation, deadlock or audit insert rolls back the whole
     transaction. A successful retry returns the prior result only for the
     same idempotency key and identical provider, target and amount.
- Invoice creation, monthly summary assignment and statement issuance acquire
  the same summary lock first and then lock dependent rows in the same order.
  For operations that touch two summaries, acquire both in the deterministic
  order above before dependent rows.
  This ensures a concurrent monthly-balance confirmation cannot pass its
  no-invoice check while invoice creation is committing.
- Invoice creation must also reject a monthly summary or source statement
  already settled by monthly-balance payment, and reject if any source
  commission record is already `PAID`. Perform these checks after acquiring
  the summary, invoice, statement and commission locks. No `ISSUED` invoice
  may be created from a paid statement, and no new status or non-collectible
  invoice type is introduced.
- Recalculate monetary totals from their authoritative child rows while those
  rows are locked. Never trust a client-supplied total or ownership ID.
- If any validation, authorization, constraint, audit insert or write fails,
  roll back every status, amount, allocation and history change in that
  operation. Return an explicit failure; do not report success or leave a
  partially applied settlement.
- Retried operations may reuse an existing result only when the idempotency
  key, provider, target and amount exactly match. A duplicate normalized
  payment reference on a different target is rejected, not reallocated.
- Cross-table/aggregate rules listed above are never represented as ordinary
  PostgreSQL `CHECK` constraints.

## 9. Proposed ENUMs and Status Values

### Identity and Account

- `account_type_enum`: `CUSTOMER`, `PROVIDER`, `STAFF`.
- `account_verification_status_enum`: `PENDING`, `VERIFIED`, `FAILED`.
- `account_activation_status_enum`: `ACTIVE`, `SUSPENDED`, `DEACTIVATED`,
  `CLOSED`.
- `role_assignment_action_enum`: `ASSIGN`, `CHANGE`, `REVOKE`.

### Provider

- `provider_type_enum`: `INDIVIDUAL`, `REGISTERED_BUSINESS`.
- `provider_verification_status_enum`: `DRAFT`, `SUBMITTED`, `UNDER_REVIEW`,
  `ACTION_REQUIRED`, `RESUBMITTED`, `ON_HOLD`, `APPROVED`, `REJECTED`.
- `provider_profile_readiness_enum`: `INCOMPLETE`, `READY`.
- `provider_availability_status_enum`: `AVAILABLE`, `UNAVAILABLE`.
- `provider_service_status_enum`: `PENDING_REVIEW`, `ACTIVE`, `REMOVED`.
- `verification_claim_status_enum`: `PENDING`, `VERIFIED`, `REJECTED`,
  `EXPIRED`.
- `verification_requirement_status_enum`: `SUBMITTED`, `ACCEPTED`, `REJECTED`,
  `EXPIRED`.

### Catalogue and Coverage

- `service_booking_mode_enum`: `INSTANT_BOOKING`, `REQUEST_QUOTATION`, `HYBRID`.
- `coverage_status_enum`: `ACTIVE`, `PENDING_APPROVAL`, `REMOVED`.

### Booking and Schedule

- `booking_source_type_enum`: `INSTANT_BOOKING`, `QUOTATION`.
  `HYBRID` is not a booking source; it remains a service configuration value
  in `service_booking_mode_enum` unless a separate Founder-approved workflow
  explicitly defines a hybrid booking source.
- `booking_status_enum`: `REQUEST_PENDING`, `PROVIDER_ACCEPTED`,
  `SCHEDULE_CONFIRMATION_PENDING`, `SCHEDULE_CONFIRMED`, `BOOKING_CONFIRMED`,
  `ARRIVED`, `AWAITING_CUSTOMER_ACKNOWLEDGEMENT`, `IN_PROGRESS`,
  `COMPLETION_SUBMITTED`, `PENDING_CUSTOMER_CONFIRMATION`,
  `PENDING_ADMIN_REVIEW`, `COMPLETED`, `CANCELLED`, `NO_SHOW_REPORTED`.
- `schedule_proposal_status_enum`: `PROPOSED`, `ACCEPTED`, `REJECTED`, `WITHDRAWN`.
- `no_show_status_enum`: `REPORTED`, `UNDER_REVIEW`, `RESOLVED`.

### Quotation

- `quotation_request_status_enum`: `OPEN`, `QUOTATION_SELECTED`,
  `SCHEDULE_CONFIRMATION_PENDING`, `CLOSED`, `EXPIRED`.
- `quotation_status_enum`: `ACTIVE`, `WITHDRAWN`, `EXPIRED`, `SUPERSEDED`.
- `quotation_revision_status_enum`: `PENDING`, `ACCEPTED`, `REJECTED`, `CLOSED`.
- `quotation_provider_eligibility_status_enum`: `ELIGIBLE`, `EXCLUDED`,
  `UNAVAILABLE`.
- `quotation_provider_response_status_enum`: `INVITED`, `INTERESTED`,
  `REJECTED`, `QUOTATION_SUBMITTED`, `WITHDRAWN`.

### Completion, Rectification and Payment

- `job_evidence_type_enum`: `ARRIVAL`, `BEFORE_WORK`, `AFTER_WORK`,
  `BEFORE_RECTIFICATION`, `AFTER_RECTIFICATION`.
- `completion_status_enum`: `PENDING_CUSTOMER_CONFIRMATION`,
  `CONFIRMED`, `RECTIFICATION_REQUESTED`, `COMPLAINT_RAISED`,
  `PENDING_ADMIN_REVIEW`, `ADMIN_CONFIRMED`.
- `rectification_status_enum`: `REQUESTED`, `ACCEPTED`, `REJECTED`,
  `SCHEDULED`, `IN_PROGRESS`, `COMPLETED`, `CONFIRMED`,
  `PENDING_ADMIN_REVIEW`.
- `rectification_event_type_enum`: `ACCEPT`, `REJECT`, `PROPOSE_SCHEDULE`,
  `AGREE_SCHEDULE`, `ARRIVE`, `COMPLETE`, `CONFIRM`.
- `direct_payment_method_enum`: unresolved; no direct method should be fixed
  as an approved MVP method without reconciliation. CASH may be recorded only
  as a provider-neutral/direct-party method after the applicable Founder decision.
- `direct_payment_status_enum`: `UNPAID`, `PENDING_CONFIRMATION`, `CONFIRMED`,
  `DISPUTED`, `UNDER_INVESTIGATION`, `RESOLVED`.
- `commission_eligibility_status_enum`: `PENDING`, `ELIGIBLE`, `INELIGIBLE`,
  `UNDER_REVIEW`, `REVERSED_BY_APPROVED_POLICY`.
- `commission_status_enum`: `OUTSTANDING`, `STATEMENTED`,
  `PAID`, `DISPUTED`, `OVERDUE`, `ADJUSTED`.
- `commission_statement_line_status_enum`: `INCLUDED`, `EXCLUDED`,
  `CANCELLED_DRAFT`.
- `commission_statement_status_enum`: `DRAFT`, `ISSUED`,
  `PAID`, `OVERDUE`, `CLOSED`.
- `monthly_commission_status_enum`: `OPEN`, `INVOICED`, `PAID`,
  `OVERDUE`, `CLOSED`.
- `commission_invoice_status_enum`: `ISSUED`,
  `PAID`, `OVERDUE`, `CANCELLED`.
- `commission_payment_status_enum`: `PENDING_CONFIRMATION`, `CONFIRMED`,
  `DISPUTED`, `UNDER_INVESTIGATION`, `RESOLVED`.
- `commission_payment_allocation_type_enum`: `INVOICE`, `MONTHLY_BALANCE`.

### Communication and Support

- `chat_message_type_enum`: `TEXT`, `IMAGE`, `SYSTEM_EVENT`.
- `chat_report_status_enum`: `OPEN`, `UNDER_REVIEW`, `RESOLVED`, `DISMISSED`.
- `voice_call_status_enum`: `ANSWERED`, `MISSED`, `REJECTED`, `FAILED`.
- `complaint_severity_enum`: `NORMAL`, `SERIOUS`, `HIGH_RISK`.
- `complaint_status_enum`: `OPEN`, `ASSIGNED`, `UNDER_INVESTIGATION`,
  `ESCALATED`, `RESOLVED`, `CLOSED`.
- `complaint_event_type_enum`: `NOTE`, `EVIDENCE`, `ASSIGNMENT`,
  `ESCALATION`, `STATUS_CHANGE`, `RESOLUTION`.

### Ratings and Notifications

- `rating_visibility_status_enum`: `HIDDEN`, `PUBLISHED`.
- `push_platform_enum`: `ANDROID`, `IOS`, `WEB`.
- `notification_outbox_status_enum`: `PENDING`, `CLAIMED`, `DELIVERED`,
  `FAILED`, `DEAD_LETTER`.

### Files and Audit

- `storage_file_category_enum`: `PROVIDER_IDENTITY`, `PROVIDER_BUSINESS`,
  `PROVIDER_COMPETENCY`, `JOB_EVIDENCE`, `CHAT_IMAGE`, `COMPLAINT_EVIDENCE`,
  `QUOTATION_REQUEST_ATTACHMENT`.
- `storage_access_level_enum`: `PUBLIC_APPROVED`, `PRIVATE`.
- `audit_outcome_enum`: `SUCCESS`, `DENIED`, `FAILED`.

ENUM values that conflict with provider/PRD flow details must be reconciled
before implementation rather than silently normalized.

## 10. Booking and Quotation Lifecycle Data Structure

The preferred structure is:

- A quotation request is the customer demand and never becomes a booking by
  itself.
- Every provider offer is a `quotation` with immutable `quotation_versions`.
- Default quote validity is 14 calendar days. Extended validity is stored per
  version and must be auditable.
- One request has at most one `quotation_selections` row.
- Selected quote and selected version are retained as historical references.
- Booking confirmation occurs only after the accepted schedule is confirmed.
- `booking_status_history` records every actor and state transition.
- Cancellation, no-show and rescheduling records are separate append-oriented
  data.
- Direct payment status exists in `direct_payment_records` and independent
  history. It never mutates booking status automatically.
- In-app payment, FPX and QR records are excluded from this MVP schema.
- No partial or split payment behavior is assumed.
- Payment disputes and resolutions are append-recorded in
  `payment_status_history` with actor, prior state, new state, reason and
  timestamp. Supporting evidence is linked through the complaint/evidence
  model; no refund or custody action is stored in a payment-gateway table.
- Agreed scope or price changes require both-party confirmations represented
  by application/domain events and audit evidence before updating the booking
  snapshot.

## 10A. Commission Lifecycle and Monthly Settlement

An eligible job creates at most one `commission_records` row, only when it
satisfies the approved completion and eligibility conditions. Customer payment
to the provider is direct and does not create, confirm, settle or change a
WeFix Home commission. The provider owes WeFix Home the monthly commission.
No gateway, FPX, QR payment, wallet, escrow, payout or fixed provider
subscription is represented.

The eligibility event is the transaction that changes the booking to
`COMPLETED` after the latest `job_completions` submission is
`CONFIRMED` or `ADMIN_CONFIRMED`. The database-generated UTC `eligible_at` is
captured once with `clock_timestamp()` during that transition, is immutable, and
selects the effective commission-rate row. A provider submission by itself,
customer-provider direct-payment confirmation, no-show report or review
publication does not establish commission eligibility. `eligible_at` is not
supplied by the client and is never changed when a liability is carried
forward.

The commission is 2% for MVP. At eligibility, `eligible_amount` snapshots the
final agreed job amount in MYR, excluding tips and separately recorded
expenses not included in the agreed service price. The rate row effective at
`eligible_at` is selected; its percentage and `effective_from` are snapshotted
into the commission record. The amount is
`ROUND(eligible_amount * rate_percentage_snapshot / 100, 2)` using PostgreSQL
`NUMERIC`. These snapshots are immutable. Later rate changes do not recalculate
existing records, and a new rate applies only when `eligible_at` is on or after
its `effective_from`.

The monthly billing cutoff is the last calendar day of each month at
11:59:59 PM Malaysia Time (MYT, UTC+8), inclusive. For exact timestamp
comparison, convert the database-generated UTC `eligible_at` to
`Asia/Kuala_Lumpur` and use the next month's 00:00:00 as the exclusive
boundary; this includes all sub-second instants in the final second.
`eligible_at` remains the original immutable eligibility timestamp and selects
the commission rate; `monthly_summary_id` identifies the actual billing
period. A summary period therefore need not contain the `eligible_at`
timestamp. Liabilities becoming eligible after cutoff are assigned to the
next monthly cycle. A liability discovered after issuance may be carried
forward only if it has not appeared in an issued invoice and has no confirmed
monthly-balance settlement. Preserve the original eligibility date, rate and
amount snapshots; audit the old and new billing-period assignments. Never
edit an issued statement or invoice. If the nominal next billing period has
already been issued, hold the liability rather than inventing another
period-assignment rule.

### Eligibility cases

- Completed: eligibility is established only by the event above: booking
  status becomes `COMPLETED` and its latest completion submission is
  `CONFIRMED` or `ADMIN_CONFIRMED`. Capture `eligible_at` once in UTC and
  select the effective rate using that timestamp. A submission alone is not
  sufficient.
- Cancelled: commission treatment, including cancellation after work or
  completion, is not decided here; no automatic outcome is inferred.
- No-show: eligibility treatment remains unresolved; no automatic commission
  is generated by a no-show report.
- Incomplete: no collectible commission is created before the approved
  completion and eligibility conditions are satisfied.
- Rectification: whether the original job remains eligible, is held, or changes
  eligibility after rectification requires the approved eligibility policy.
- Disputed job: whether a job/completion dispute affects eligibility is
  unresolved. A direct-payment dispute does not itself change commission
  eligibility.

These distinctions do not create new commission statuses. Until the unresolved
eligibility cases are approved, no collectible record is generated for a case
whose eligibility is not established.

Store `eligible_at` as UTC `TIMESTAMPTZ`. For billing-period assignment, convert
that instant to `Asia/Kuala_Lumpur` and compare against the calendar-month
cutoff at 11:59:59 PM MYT on the last day; eligibility after the cutoff is
assigned to the following calendar-month billing period. The source timestamp
does not move when the billing period is carried forward.

### Reconciliation equations and currency

For each provider and calendar-month summary, all amounts are MYR and use
two-decimal `NUMERIC` values:

- `total_eligible_amount = SUM(commission_records.eligible_amount)` for the
  eligible records assigned to that provider and actual billing period,
  regardless of their original eligibility month.
- `total_commission_amount = SUM(commission_records.commission_amount)` for
  those same assigned records.
- `paid_amount = SUM(confirmed provider payment allocations counted exactly
  once)`. An invoice-target payment is counted through the source invoice and
  its statement/summary; a monthly-balance payment is counted only if no
  invoice exists for that summary.
- `outstanding_amount = total_commission_amount - paid_amount`, and the
  result must be non-negative.
- Statement total equals its included statement-line amounts; invoice total
  equals its invoice-line amounts. An invoice line copies its source issued
  statement-line amount; none of these totals may be client supplied.
- A controlled carry-forward removes the liability from the source summary
  and assigns the same immutable commission record to the destination summary
  in one transaction. Recompute both summaries from their assigned records
  and append audit history. The move is not payment and leaves the commission
  `OUTSTANDING`; a summary may become `PAID` only if all liabilities remaining
  assigned to it have independently been fully settled by confirmed payments.

Exactly one current settlement path exists per collectible commission:
commission not present in any invoice may use monthly-balance allocation only
when no invoice exists for its assigned summary; once an invoice item is
created, that invoice is the sole authoritative path regardless of invoice or
payment dispute status. No payment may allocate the same liability through
both targets. A commission with no monthly summary assignment is recorded and
auditable but is not yet collectible through either settlement route. An
invoice cancellation, if ever separately approved, cannot create a second
path; the current schema has no replacement linkage and therefore rejects
cancellation rather than creating an uncollectible or duplicate liability.

Only full, confirmed payments reduce the balance. A confirmed invoice payment
updates that invoice and its monthly summary once. A monthly-balance payment
updates only its summary and assigned records, and is permitted only when no
invoice exists. A cancelled invoice remains historical and does not unlock
monthly-balance reallocation; replacement/cancellation policy remains subject
to approval. Partial or split provider commission payments are not supported.

If a dispute is raised after full confirmed settlement, the safe blocked
handling is to retain the commission as `PAID`, retain the payment as
`CONFIRMED`, preserve all settled totals and issued records, and append an
`audit_logs` event against the commission record recording the report, actor,
reason and time. Do not reopen, reverse, adjust, waive, refund or collect the
liability again. The event is a report for Founder review, not a financial
status transition or settlement path. The exact post-settlement dispute and
correction policy remains a Founder decision; until approved, no correction
operation is permitted.

### Financial status transitions and history

Transitions are independent of booking and customer/provider direct-payment
statuses. Only the trusted backend may execute them, after checking the
initiating actor's explicit permission. Role titles alone do not confer
commission-management or payment-confirmation permission.

| Entity/status | Valid ordinary transition | Initiator and enforcement |
|---|---|---|
| Commission `OUTSTANDING` | `STATEMENTED` when its included statement is issued; `DISPUTED` while the liability has not been fully settled and its dispute is unresolved | Authorized issuance or dispute operation; lock and revalidate the source and summary |
| Commission `STATEMENTED` | `PAID` only after full confirmed settlement of its authoritative invoice, or of its summary when no invoice exists | Authorized payment-confirmation operation in the same transaction |
| Commission `OUTSTANDING` | `PAID` only after full confirmed monthly-balance settlement when no invoice exists for the summary | Authorized payment-confirmation operation; lock and reconcile all assigned eligible records |
| Commission `STATEMENTED` | `DISPUTED` when a dispute is opened after statement issuance, whether or not its invoice has yet been issued | Authorized dispute operation; preserve issued statement/invoice links and amounts; block invoice issuance or payment confirmation until resolution |
| Commission `DISPUTED` | `OUTSTANDING` after resolution as eligible when not included in an issued statement; `STATEMENTED` after resolution when included in an issued statement | Authorized review operation with reason and append-only history; never alter snapshots, billing period or invoice ownership |
| Commission `OVERDUE` | Only under an approved due-date/overdue rule | No such due-date threshold is approved; do not set until that rule exists |
| Commission `ADJUSTED` | No ordinary transition or amount change | No financial adjustment process is approved; hold and escalate for explicit policy |
| Commission `PAID` | No ordinary transition; a post-settlement dispute is audit-only and leaves the confirmed settlement unchanged | Preserve PAID/CONFIRMED and settled totals; block reversal, adjustment, waiver, refund, reopening or additional collection pending a Founder-approved policy |
| Statement `DRAFT` | `ISSUED` after successful issuance validation; otherwise remains `DRAFT` | Staff with explicit commission-issuance permission; line and source records locked |
| Statement `ISSUED` | `OVERDUE` only under an approved due rule; `PAID` only on full confirmed authoritative settlement | Trusted due process or authorized payment-confirmation transaction |
| Statement `PAID` | `CLOSED` only after full settlement | Authorized backend operation; closure preserves the settled record and audit history |
| Statement `CLOSED` | No ordinary transition; immutable | No payment allocation or liability change; any future Founder-approved exception must keep outstanding liability recorded, traceable and recoverable |
| Monthly summary `OPEN` | `INVOICED` when its statement/invoice is issued; `PAID` only by full confirmed balance settlement with no invoice; `OVERDUE` only under approved due rule | Trusted issuance/payment/due operation, transactionally enforced |
| Monthly summary `INVOICED` | `PAID` only after full confirmed invoice settlement and when no other assigned liability remains outstanding; `OVERDUE` only under approved due rule | Trusted payment/due operation |
| Monthly summary `PAID` | `CLOSED` only after full settlement | Authorized backend operation; closure preserves the record and history |
| Monthly summary `CLOSED` | No ordinary transition; immutable | No payment allocation or liability change; any future Founder-approved exception must keep outstanding liability recorded, traceable and recoverable |
| Invoice `ISSUED` or `OVERDUE` | `PAID` only on full confirmed invoice settlement; `CANCELLED` only under a separately approved cancellation process | Authorized payment confirmation or separately approved cancellation operation |
| Provider payment `PENDING_CONFIRMATION` | `CONFIRMED` after evidence and full outstanding amount are verified and no invoice commission is disputed; or `DISPUTED`/`UNDER_INVESTIGATION` for review | Provider may submit its own pending payment; only staff with explicit payment-confirmation permission can confirm; authorized review staff can open a dispute/investigation |
| Provider payment `DISPUTED` or `UNDER_INVESTIGATION` | `RESOLVED` records case resolution only and does not confirm or settle payment | Assigned, authorized review staff with reason and audit record |
| Provider payment `CONFIRMED` or `RESOLVED` | No ordinary transition back to a pending/confirmed state | Any confirmation reversal or resolution-to-confirmation outcome lacks an approved policy; do not alter settlement totals or status until approved |

`OVERDUE`, `DISPUTED` and `ADJUSTED` values already present in the enums do
not authorize a transition by themselves. Dispute entry/resolution uses the
guarded transitions above and must be audited; it never changes the financial
snapshot or an issued invoice. Do not set an overdue status until the due date
and overdue threshold are approved.

Commission-record status changes append to `commission_status_history`. There
is no dedicated statement, monthly-summary or provider-payment history table;
their transitions must append immutable `audit_logs` entries in the same
transaction with entity type/id, prior and new status, actor, reason,
timestamp and correlation ID. Rate approval/change audit entries use the same
append-only audit record. History inserts and state changes roll back together.
No history or financial record may be updated/deleted through ordinary
operations. A transition into or out of commission `DISPUTED` requires a
non-empty reason in `commission_status_history` and a matching audit event in
the same transaction. The case-record relationship is unresolved (Section 25);
do not fabricate a case identifier or silently omit the dispute rationale.

`CANCELLED_DRAFT` is a statement-line status only. It does not cancel or waive
commission liability, does not change the parent statement status, and leaves
the parent `DRAFT` unless a separately approved process applies. It is not a
value in `commission_statement_status_enum`.

### Full-payment reconciliation matrix

Every row change in this matrix is one atomic database transaction. Pending,
disputed or under-investigation payments never qualify as settlement.

| Allocation | Required confirmation | Invoice | Statement | Monthly summary | Commission records |
|---|---|---|---|---|---|
| Invoice target | Full confirmed amount equals the full invoice outstanding amount; invoice is `ISSUED` or `OVERDUE` and unpaid | `PAID` | `PAID` if issued/overdue | `PAID` only if no other assigned liability remains outstanding; otherwise remains `INVOICED`/`OVERDUE` | Only source invoice items become `PAID` |
| Monthly balance, no invoice exists | Full confirmed amount equals the full positive summary balance | No invoice exists or changes | Linked issued/overdue statement becomes `PAID`; a linked `DRAFT` remains `DRAFT` | `PAID`; update paid/outstanding once | Only eligible records assigned to that summary become `PAID` |
| `PENDING_CONFIRMATION` | Not confirmed | No change | No change | No change | No change |
| `DISPUTED` or `UNDER_INVESTIGATION` | Not confirmed | No change | No change | No change | No change |
| `RESOLVED` without `CONFIRMED` | Resolution is not payment confirmation | No change | No change | No change | No change |
| Commission liability `DISPUTED` | Block invoice issuance and payment confirmation until authorized resolution | Any issued invoice/statement remains unchanged | Existing statement remains unchanged | No settlement/status reduction | Preserve commission amount, rate snapshot, billing period and invoice link; resume collection through the same invoice after resolution |
| Post-settlement dispute report | Report only; no settlement reversal or new collection is authorized | No change | No change (retain PAID or previously CLOSED) | No change (retain PAID or previously CLOSED) | Commission and payment remain PAID/CONFIRMED; append audit event and block correction pending Founder decision |
| Administrative closure | Ordinary operation permits only fully settled records to close | No change | No change; unpaid statements cannot close | No change; unpaid summaries cannot close | Never erase, waive or remove liability; CLOSED is not PAID |

`PAID` means full confirmed settlement through the linked invoice, or full
confirmed monthly-balance settlement only when no invoice exists for that
monthly summary. Pending, disputed and under-investigation payments do not
qualify. The same liability must never be settled twice. Invoice allocation
remains authoritative whenever an invoice exists. A DRAFT statement is never
marked `PAID` by monthly-balance settlement.

Under ordinary operations, only fully settled statements and monthly summaries
may transition to `CLOSED`; unpaid records must not be administratively
closed. `CLOSED` never silently waives, erases or removes liability and is not
`PAID`. No future exception is active. If a future Founder-approved exception
permits closure with an outstanding amount, that liability must remain
explicitly recorded, traceable and recoverable; no amount, status or history
may be silently removed or adjusted.

### Atomic settlement, concurrency and duplicate references

- Eligibility capture, summary aggregation, statement/invoice issuance, rate
  changes and provider payment confirmation update their source rows, totals,
  statuses and audit/history records in a single transaction.
- When approved completion conditions are met, the booking's transition to
  `COMPLETED`, latest completion confirmation, database-generated immutable
  `eligible_at`, selected rate/amount snapshot, commission record, monthly
  summary assignment and audit event commit atomically. If rate selection or
  liability capture fails, roll back the completion transition and return an
  explicit failure; never report completion while silently omitting an
  eligible commission.
- Lock the booking and effective rate for commission creation; lock statement
  and commission rows for issuance; lock the summary, invoice if present,
  payment and assigned commission rows for settlement. Constraints remain the
  concurrency-safe final guard.
- A provider payment reference is normalized by trimming and removing all
  whitespace, then converting to uppercase:
  `upper(regexp_replace(btrim(payment_reference), '[[:space:]]+', '', 'g'))`.
  Punctuation is preserved. The unique scope is the provider across both
  invoice and monthly-summary targets and every payment status. The unique
  expression index rejects concurrent duplicate inserts even when targets
  differ. Null or normalized-empty references are not treated as evidence of
  payment uniqueness; idempotency keys and explicit review remain necessary.
- Do not rely on a pre-insert lookup or a provider-row lock for reference
  uniqueness. The unique index is authoritative; on conflict, reject the
  duplicate and roll back the attempted payment/status/total/history changes.
- Confirm only when the payment is for the exact full outstanding amount, the
  target belongs to that provider, invoice allocation is authoritative if an
  invoice exists, and the staff actor is authorized. No partial payment is
  confirmed.
- If any validation, authorization, constraint, reference check or audit
  insert fails, roll back the whole operation and report the failure
  explicitly. A concurrent loser may return an existing result only when the
  idempotency key and target/amount exactly match; it must not report a
  duplicate-target payment as successful.
- Statement issuance locks each source record and rejects stale, paid,
  disputed, adjusted, reversed or otherwise ineligible items. A paid
  commission must never be billed again. DRAFT line exclusion or
  `CANCELLED_DRAFT` leaves the parent DRAFT and is append-audited.

## 11. Provider Verification Data Structure

The design separates:

- Account verification.
- Provider approval and verification status.
- Profile completeness.
- Available/unavailable status.
- Provider document and licence evidence.
- Verification application and decision history.

A provider cannot receive a booking until provider verification is
`APPROVED`, the profile is ready, and relevant profile/services/coverage
requirements are complete.

Individual and registered-business subtype tables keep differing evidence
requirements separate without duplicating the core provider profile.

## 12. Customer and Provider Profile Structure

Customer accounts use `customer_profiles`; providers use `provider_profiles`
with exactly one applicable subtype record. Public provider fields are
separated from private identity, contact and verification documents.

## 13. Service Catalogue and Service Configuration

The five MVP categories are data values, not separate schema structures:

- Plumbing
- Electrical
- Air Conditioning
- Cleaning
- Handyman

Each service has an approved `INSTANT_BOOKING`, `REQUEST_QUOTATION`, or
`HYBRID` mode. Existing requests retain the terms displayed at submission;
catalogue changes must not silently rewrite historical requests or bookings.

## 14. Address and Service Coverage Structure

Addresses belong to accounts. Booking and quotation records should preserve the
address snapshot used for that service record. Provider coverage is separate
from temporary availability. Pilot areas are Jenjarom and Banting; expanding
coverage outside the pilot requires approved configuration.

## 15. Availability and Scheduling Structure

Provider working windows and unavailable dates are separate. Availability
does not itself confirm a booking. Schedule proposals and bookings preserve
proposed and agreed times. Timezone representation must be resolved before
implementation.

## 16. Chat and Messaging Structure

Chat threads are linked to exactly one booking or quotation request.
Participants derive from those records and may not be supplied as trusted
client input. Messages and images have separate text/object storage references.
Admin access is permission-controlled and audit logged.

## 17. Complaint Management Structure

Complaints preserve submitter, linked booking/request, category, description,
severity, status, assignments, evidence, investigation events and resolution.
Exactly one booking or quotation-request parent is required. The submitter
must be a participant in that parent; a reported rating must belong to the
same booking. No other complaint parent type is supported. Internal notes and
private evidence are restricted to authorized, actively assigned staff;
customer-facing updates are separate `complaint_events` explicitly marked
`customer_visible` and contain no internal note or storage metadata. When an
internal note and customer update are both needed, write separate event rows:
the internal note is a non-visible `NOTE`, and only the customer-safe
`STATUS_CHANGE` or `RESOLUTION` update may be marked visible. Never mix private
investigation text into a customer-visible event.
Assignment and event history is append-only and audited. Refund arrangements
are recorded only as direct-party resolution records; the platform does not
transfer funds.

## 18. Notification and Notification Outbox Structure

In-app notifications are persistent and recipient-owned. The notification
outbox is atomically created with the triggering business event where practical.
An asynchronous worker should process stable event keys and prevent duplicate
FCM/in-app delivery.

## 19. Audit Logging Structure

The append-oriented `audit_logs` table records actor, target, action, outcome,
reason, correlation and timestamp. Sensitive actions include role changes,
provider decisions, booking interventions, chat access, evidence access,
payment disputes and complaint resolution.

## 20. Role-Based Access Control Data Structure

The model uses accounts, roles, permissions, role-permission assignments and
account-role assignments. The approved Super Admin is the only role allowed
to assign, change or revoke staff roles. Staff cannot grant permissions to
themselves. RLS and backend checks must derive role and ownership from
authenticated server state, not trusted client fields.

Permission codes are stable identifiers stored in the existing `permissions`
and `role_permissions` tables. The proposed code families are:

| Permission code | Purpose and maximum scope |
|---|---|
| `staff.roles.manage` | Assign/change/revoke staff roles and permission mappings; Super Admin only. |
| `staff.assignment.manage` | Assign/reassign/release support, verification, operations and complaint work items; Super Admin or Admin with this exact permission. |
| `support.account.read`, `support.account.note` | Minimum support fields for the assigned account; Customer Support Officer, Super Admin, or explicitly permissioned Admin. |
| `verification.application.read`, `verification.application.decide` | Assigned verification application and required private documents; Verification Officer, Super Admin, or explicitly permissioned Admin. |
| `operations.booking.read`, `operations.booking.update`, `operations.catalogue.manage` | Assigned bookings/requests and operational catalogue/area actions; Operations Officer, Super Admin, or explicitly permissioned Admin. |
| `complaint.case.read`, `complaint.customer_update.write` | Assigned-case status and customer-facing updates only; Customer Support Officer, Complaint Officer, Super Admin, or explicitly permissioned Admin. |
| `complaint.internal_note.read`, `complaint.internal_note.write`, `complaint.evidence.read` | Internal investigation and evidence for actively assigned cases; Complaint Officer or Super Admin; Admin only with explicit permission and assignment. |
| `review.moderate` | Publish/hide reviews for assigned moderation cases; Complaint Officer, Super Admin, or explicitly permissioned Admin. |
| `commission.read`, `commission.issue`, `commission.payment.confirm`, `commission.rate.propose` | Commission records and billing/payment operations; Super Admin only by default. Rate approval remains exclusively Founder-gated. |
| `super_admin.read` | Read operational records within the Super Admin operational mandate; does not grant writes, defeat column grants, bypass lifecycle rules, or confer Founder approval. |
| `audit.read` | Read-only audit access within the granted operational scope; Super Admin or explicitly permissioned Admin. |

The proposed role mapping is fail-closed and subject to Founder approval:

| Role | Permission mapping and resource scope |
|---|---|
| Super Admin | `super_admin.read` and all operational permission families, including `staff.roles.manage`, `staff.assignment.manage` and financial operations; access is audited. Does not acquire Founder approval authority from this role. |
| Admin | No permission from role name alone. Super Admin may grant named non-financial permission codes, including `staff.assignment.manage`; each action remains record/assignment-scoped. No default financial, internal-note, role-management or Founder-approval permission. |
| Customer Support Officer | `support.account.read`, `support.account.note`, `complaint.case.read`, `complaint.customer_update.write`; only assigned accounts/cases and no internal notes or private evidence by default. |
| Verification Officer | `verification.application.read`, `verification.application.decide`; only assigned applications and linked verification documents. |
| Complaint Officer | `complaint.case.read`, `complaint.internal_note.read`, `complaint.internal_note.write`, `complaint.evidence.read`, `review.moderate`; only actively assigned complaint/moderation cases. |
| Operations Officer | `operations.booking.read`, `operations.booking.update`; only assigned bookings/requests. Catalogue/area changes require the separately granted `operations.catalogue.manage` code. |

Until Founder approval, none of these role-permission grants is seeded or
activated. Assignment authorization also requires a current active role and
the exact permission code; knowing a case or parent ID never grants access.
The map does not add staff roles or application tables.

## 21. Storage Metadata for Uploaded Documents and Images

`storage_files` records the Supabase bucket, object path, owner, category,
MIME type, size, access level and preservation hold. PostgreSQL RLS on this
metadata table does not protect the corresponding `storage.objects` row or
object bytes. Configure Supabase Storage independently as follows:

The following are proposed MVP technical defaults, not separately
Founder-approved product decisions. Enforce the global 20 MiB cap in the
private bucket and the smaller category caps in upload authorization and
server finalization:

| Category | Allowed detected MIME types | Maximum object size |
|---|---|---:|
| `PROVIDER_IDENTITY`, `PROVIDER_BUSINESS`, `PROVIDER_COMPETENCY` | `image/jpeg`, `image/png`, `application/pdf` | 10 MiB each |
| `JOB_EVIDENCE`, `QUOTATION_REQUEST_ATTACHMENT`, `COMPLAINT_EVIDENCE` | `image/jpeg`, `image/png`, `image/webp`, `application/pdf` | 20 MiB each |
| `CHAT_IMAGE` | `image/jpeg`, `image/png`, `image/webp` | 10 MiB each |

Reject SVG, HTML, XML, archives, macro-enabled office documents,
executables, scripts and other active content. Do not trust filename
extensions or the client-supplied `Content-Type`; inspect file signatures
and actual bytes and record the server-detected MIME type and actual size.
Malware scanning is required before finalization for every category. If the
scanner is unavailable, times out or returns an error, leave the object
private in staging, do not insert final `storage_files`/typed-link metadata,
and issue no download URL. Record the attempt/result in append-only audit
history where the caller is authenticated; no new scan-status enum or table is
required.

- Create a private `wefix-private` bucket with public access disabled. All
  current identity, verification, booking, chat and complaint file categories
  remain private. A category does not become public merely because the
  `PUBLIC_APPROVED` enum value exists.
- Authenticated clients may only INSERT to a staging path
  `staging/<auth.uid()>/<random-uuid>` in `wefix-private`. The Storage INSERT
  policy requires the bucket ID, first path component `staging`, second
  component equal to the authenticated user's UUID, and a UUID-only object
  name. Clients receive no SELECT, UPDATE, UPSERT or DELETE grant on the
  private bucket. Staging is not downloadable by the uploader.
- The private-bucket upload policy is limited to this predicate; there is no
  authenticated SELECT/UPDATE/DELETE policy for `wefix-private`:

  ```sql
  CREATE POLICY private_stage_insert
  ON storage.objects FOR INSERT TO authenticated
  WITH CHECK (
    bucket_id = 'wefix-private'
    AND (storage.foldername(name))[1] = 'staging'
    AND (storage.foldername(name))[2] = (SELECT auth.uid())::text
    AND array_length(storage.foldername(name), 1) = 2
    AND storage.filename(name) ~ '^[0-9a-fA-F-]{36}$'
  );
  ```

- The server finalization endpoint authenticates the caller, validates the
  booking/request/application/complaint parent and the user's right to attach
  the file, and verifies that the source object is in bucket `wefix-private`
  at exactly `staging/<auth.uid()>/<valid-uuid>`, where the path UID equals
  the authenticated caller. It must reject any caller-supplied source path
  whose bucket, staging prefix, owner UID or UUID filename fails this check;
  knowing another object path is not authorization. The endpoint checks
  category-specific MIME allowlists and configured size limits, verifies the
  uploaded object and malware scan, and moves it to a server-generated final
  path `<entity-type>/<parent-uuid>/<random-uuid>`. It derives the final path,
  owner, category and access level from validated server-side parent and
  policy data, never from client fields. It then writes the `storage_files`
  row and typed link row only after content validation and malware scanning
  pass. Provider identity/business/competency files must belong to the
  uploader's own verification application; quotation request attachments
  must belong to the uploader's request; job evidence must belong to the
  linked booking; chat images must belong to a thread the uploader
  participates in; complaint evidence must belong to a complaint the uploader
  may access. The client cannot choose a final path, owner, access
  level or category. The storage move and PostgreSQL
  commit are not one distributed transaction: make finalization idempotent,
  commit metadata only after the final object is confirmed, and record/clean
  orphan staging/final objects through an auditable retry worker. Never report
  success when one half failed.
- The finalization test suite must attempt to finalize another authenticated
  user's valid staging path and a path in any non-staging prefix; both
  attempts must fail before move or metadata insertion.
- No authenticated client has direct SELECT on private `storage.objects`.
  Downloads go through an authorization endpoint that rechecks current
  ownership or staff assignment against the typed parent, verifies no
  preservation hold/deletion restriction, and issues a short-lived signed
  URL expiring within five minutes. A signed URL is a bearer credential until
  expiry; do not log or persist it.
- If an explicitly approved public asset is introduced later, it uses a
  separate public bucket and a server-only insert path after approval. No
  current sensitive category may use that bucket. Public-object RLS and
  metadata classification must agree; setting `access_level` alone never
  publishes an object.
- Deny client UPDATE/DELETE in Storage. A trusted retention worker may remove
  an object only after checking `preservation_hold = false`, the approved
  retention rule and successful audit logging. Service-role credentials stay
  server-only and are not exposed as a generic upload/download proxy.

`owner_entity_type`/`owner_entity_id` are polymorphic and cannot receive an
ordinary foreign key. Before upload metadata is committed, a trusted
transaction validates the typed parent, owner, access purpose and any matching
typed link row. Object access must independently apply the same parent scope;
knowing an object path or UUID is not authorization.

## 22. Row-Level Security Policy Matrix

RLS is default-deny for all tables and all operations. The matrix lists the
only permitted principal/scope for each operation; principals not named in a
cell are denied. `C` = customer, `P` = provider, `SA` = Super Admin, `A` =
Admin with the named permission, `CS` = Customer Support Officer, `VO` =
Verification Officer, `CO` = Complaint Officer, `OO` = Operations Officer,
`BE` = a trusted backend function/worker. “Own” means ownership derived from
the authenticated account and verified parent rows, never from client-supplied
IDs. Staff access is limited to the assigned record/case or the exact
permission's operational scope. Super Admin access is audited; it does not
permit mutation/deletion of append-only history or bypass financial lifecycle
rules.
The `INSERT` and `UPDATE` cells describe the authorized business operation
only, not direct SQL privileges: client writes are exclusively through the
operation-specific routines specified below. `DELETE = None` means no
ordinary hard-delete path; controlled retention deletion is server-only and
must satisfy approved retention and hold checks.

| Table | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| `accounts` | C/P own permitted fields; SA; CS assigned support fields | BE after Auth identity verification | C/P own non-privileged fields; SA; CS assigned support fields | None |
| `roles` | SA; A with role-management permission | SA | SA | None through ordinary operations |
| `permissions` | SA; A with role-management permission | SA | SA | None through ordinary operations |
| `role_permissions` | SA | SA | SA through audited permission change | SA only for audited permission revocation |
| `account_roles` | C/P own role names only; SA | SA | SA to set revocation fields | None |
| `role_assignment_history` | SA; A with audit permission | BE in same role-change transaction | None | None |
| `customer_profiles` | C own; SA; CS assigned support fields | BE on registration | C own editable fields; SA; CS assigned support fields | None |
| `provider_profiles` | P own; C approved public fields; SA; VO/OO assigned operational fields | BE on provider registration | P own editable fields; SA; VO/OO assigned review fields | None |
| `individual_provider_profiles` | P own; SA; VO assigned verification fields | P own through validated submission/BE | P own draft fields; VO assigned verification fields; SA | None |
| `registered_business_profiles` | P own; SA; VO assigned verification fields | P own through validated submission/BE | P own draft fields; VO assigned verification fields; SA | None |
| `provider_verification_applications` | P own; VO assigned; SA | P own draft/submission; BE | P own draft only; VO assigned status/review fields; SA | None |
| `provider_verification_events` | P own; VO assigned; SA | BE in application/decision transaction | None | None |
| `provider_verification_documents` | P own; VO assigned; SA | P own application documents through validated upload/BE | VO assigned review metadata; SA | None; retain file/history |
| `service_categories` | C/P; SA; A/OO operational scope | SA; A/OO with catalogue permission | SA; A/OO with catalogue permission | None; deactivate instead |
| `services` | C/P; SA; A/OO operational scope | SA; A/OO with catalogue permission | SA; A/OO with catalogue permission | None; deactivate instead |
| `provider_services` | P own; C active public listing fields; SA; OO assigned | P own; BE validates provider/service state | P own listing fields; SA/OO review fields | None; use `REMOVED` |
| `pilot_areas` | C/P; SA; OO | SA/OO with area-configuration permission | SA/OO with area-configuration permission | None; deactivate instead |
| `addresses` | C/P own | C/P own through validated API | C/P own; SA only for authorized support operation | C/P own-row soft removal only; no physical delete |
| `address_snapshots` | C/P parties to linked request/booking; SA; assigned CO/CS for case evidence | BE with parent/owner validation | None | None |
| `provider_service_areas` | P own; C active coverage fields; SA; OO assigned | P own; BE validates pilot area | P own; SA/OO review fields | None; use `REMOVED` |
| `provider_availability_windows` | P own; SA; OO assigned | P own | P own; SA/OO only for authorized operational correction | None; deactivate instead |
| `provider_unavailable_dates` | P own; SA; OO assigned | P own | P own; SA/OO only for authorized operational correction | None; retain or deactivate |
| `quotation_requests` | C owner; invited/eligible P; SA; OO assigned; CS/CO only for assigned case | C own; BE validates address, service and owner | C owner while editable; BE applies lifecycle transition; SA/OO only assigned operational correction | None |
| `quotation_request_attachments` | C request owner; invited/eligible P; SA; OO assigned; CO/CS assigned case | C request owner through validated upload/BE | None | None; retain references/history |
| `quotation_request_providers` | C request owner; P on own invitation; SA; OO assigned | BE/OO with routing permission | P on own response fields; OO assigned routing fields; SA | None |
| `quotations` | C request owner; P owner; SA; OO assigned | P invited to request; BE validates invitation | P owner on permitted quote lifecycle fields; OO/SA authorized correction | None |
| `quotation_versions` | C request owner; P owner; SA; OO assigned | P owner through quote submission/BE | None; versions immutable | None |
| `quotation_revision_requests` | C/P parties to quotation; SA; OO assigned | C/P party to quotation | Responding party on response fields through validated function | None |
| `quotation_selections` | C request owner; selected P; SA; OO assigned | C request owner through selection transaction/BE | None; selection is historical | None |
| `bookings` | C/P parties; SA; OO assigned; CO/CS only when linked to assigned case | C for instant request; BE for validated quotation conversion | C/P parties only through permitted workflow functions; OO assigned operational fields | None |
| `booking_status_history` | C/P parties; SA; OO assigned; CO/CS assigned case | BE atomically with booking transition | None | None |
| `booking_schedule_proposals` | C/P parties; SA; OO assigned | C/P parties to booking | Other party responds through validated function; OO assigned only when authorized | None |
| `booking_cancellations` | C/P parties; SA; OO assigned; CO/CS assigned case | C/P party through cancellation workflow/BE | None; append any correction as audited event | None |
| `booking_no_show_reports` | C/P parties; SA; OO assigned; CO/CS assigned case | C/P party to booking | OO/SA assigned review fields through audited workflow | None |
| `job_completions` | C/P parties; SA; OO assigned; CO assigned case | Assigned P through validated submission/BE | Customer confirmation and review status only through workflow function; no content rewrite | None |
| `job_evidence` | C/P parties to booking; SA; CO assigned case; VO only if evidence is part of assigned verification | Authorized booking party through validated upload/BE | None; append replacement evidence | None; retention/hold applies |
| `rectification_requests` | C/P parties; SA; OO assigned; CO assigned case | C party to booking through validated workflow | BE/OO assigned lifecycle fields only | None |
| `rectification_events` | C/P parties; SA; OO assigned; CO assigned case | C/P actor through validated workflow/BE | None | None |
| `direct_payment_records` | C/P parties; SA; CS/CO only for assigned payment-related case | P party to booking through validated record function | C/P confirmation through workflow; staff only assigned dispute fields | None |
| `payment_status_history` | C/P parties; SA; CS/CO assigned payment-related case | BE atomically with direct-payment transition | None | None |
| `commission_rates` | SA only | SA through Founder-approval-validated backend operation | SA through that operation; only prior `effective_to` may be closed once | None |
| `commission_records` | P own; SA; A/OO with explicit commission-management permission | BE only after eligibility and snapshot validation | BE only for permitted status/summary assignment transitions; snapshot fields immutable | None |
| `commission_status_history` | P own; SA; A/OO with explicit commission permission | BE atomically with commission transition | None | None |
| `provider_monthly_commissions` | P own; SA; A/OO with explicit commission permission | BE only | BE only through atomic summary/settlement workflow | None |
| `commission_statements` | P own; SA; A/OO with explicit commission permission | BE only | BE only through validated lifecycle transition | None |
| `commission_statement_items` | P own; SA; A/OO with explicit commission permission | BE only for DRAFT statement | BE only while parent is DRAFT; immutable after issue; `CANCELLED_DRAFT` line-only | None |
| `commission_invoices` | P own; SA; A/OO with explicit commission permission | BE only from validated statement | BE only through permitted payment/cancellation transition | None |
| `commission_invoice_items` | P own; SA; A/OO with explicit commission permission | BE only at invoice creation | None after creation | None |
| `provider_commission_payments` | P own; SA; A/OO with explicit payment-confirmation permission | P own provider profile, pending submission only, through validated function; BE | BE/staff with explicit confirmation permission; provider cannot edit submitted amount/reference/target | None |
| `ratings` | Customer/provider through `api.list_published_provider_reviews` for `PUBLISHED` rows only; author through own-rating projection; SA; CO assigned moderation case; Admin only with explicit moderation permission | Eligible booking customer through customer-only rating RPC | No author/provider direct update; visibility only through audited moderator RPC with `review.moderate` and assignment scope | None |
| `rating_edit_history` | Author through own-history projection; SA; assigned CO/Admin moderator only | BE atomically with a separately approved rating edit | None | None |
| `chat_threads` | Derived C/P participants; SA; CO/CS assigned case only, access audited | BE creates from validated booking/request | Participants through permitted thread-state function; staff assigned case actions audited | None |
| `chat_messages` | Derived C/P participants; SA; CO/CS assigned case only, access audited | Participant as authenticated sender; BE for system events | Author through permitted message-edit function; staff moderation through assigned case function | None; use audited moderation state |
| `chat_message_reports` | Reporter; assigned CO/CS; SA | Reporter who can view the message | Assigned CO/CS/SA report workflow fields | None |
| `voice_call_records` | C/P parties to booking; SA; CO assigned case | Booking participant through validated call event | BE status fields only | None |
| `complaints` | C/P parties through safe case projection that excludes internal `resolution`; assigned CO/CS within permission scope; SA | Authorized interaction participant through validated submission | Assigned CO/CS/SA through case workflow; customer-facing updates use `complaint_events` only | None |
| `complaint_assignments` | Assigned CO/CS; SA; authorized A | SA/A with assignment permission | SA/A with assignment permission | None; retain assignment history |
| `complaint_events` | C/P parties for `customer_visible = true` rows through safe projection; assigned CO with internal-note permission; assigned CS only customer-visible rows; SA, audited | BE through a permission- and assignment-scoped event RPC; customer/provider submissions use the complaint/evidence workflows, not direct event writes | None; append-only | None |
| `notifications` | Recipient only; SA only for audited support diagnostics | BE | Recipient may update only `read_at`; BE delivery fields | None |
| `notification_outbox` | BE; SA/A with explicit diagnostics permission, redacted | BE in event transaction | BE worker only | None |
| `push_device_tokens` | C/P own; SA only for audited support | C/P own | C/P own registration fields; BE refresh | C/P own token revocation only |
| `storage_files` | Owner and linked-record participants; SA; VO/CO/CS only for assigned document/case purpose | BE after validated upload and typed-parent check | BE for metadata/hold state; assigned officer review fields only | None by client; retention worker only after approved policy and hold check |
| `audit_logs` | SA; A with explicit audit permission | BE only, including denied/failed access events | None | None |

### Assignment records and exact scope

These are assignment fields on existing rows, not new tables or financial
statuses:

- `accounts.support_assigned_to_account_id` grants the named active Customer
  Support Officer access to that account's permitted support fields and
  minimum linked support records. It does not grant access to commission
  records or unrelated complaints.
- `provider_verification_applications.assigned_to_account_id` scopes
  Verification Officer access to that application and its linked documents,
  events and provider-verification fields. The assigned officer is not
  automatically the decision maker; `decision_by_account_id` remains the
  actual decision actor.
- `bookings.operations_assigned_to_account_id` and
  `quotation_requests.operations_assigned_to_account_id` scope Operations
  Officer access to those records and their operational children only.
- `complaint_assignments` is the case assignment source for Complaint
  Officers and Customer Support Officers. Only rows with
  `released_at IS NULL` grant access. Enforce unique
  `(complaint_id, assignee_account_id) WHERE released_at IS NULL`.
- Add a `BEFORE INSERT OR UPDATE OF ..._assigned_to_account_id` trigger for
  the existing assignment columns and for `complaint_assignments` that checks
  the target account is active and has the exact active role/permission
  required for that assignment. Only Super Admin, or an Admin with the
  explicit assignment permission, may assign/reassign/release. The assigned
  account itself cannot write assignment fields.
- Each assignment change, including release by setting the nullable field to
  NULL or setting `released_at`, writes one `audit_logs` row in the same
  transaction with target type/ID, old/new assignee, actor, reason, timestamp
  and correlation ID. Assignment write and audit failure roll back together.
  Index all non-null assignee columns and active complaint assignments.
- Every assignment-scoped RLS helper checks the current authenticated account
  against the stored assignment field/active assignment row and checks its
  current role and operation permission. Child-record visibility is inherited
  only by joining through the assigned parent; a client cannot supply an
  unrelated child ID to gain access.
- The target-role checks are fixed by scope: Support assignment requires an
  active `CUSTOMER_SUPPORT` role; verification assignment requires
  `VERIFICATION_OFFICER`; operations assignment requires
  `OPERATIONS_OFFICER`; complaint assignment requires
  `COMPLAINT_OFFICER` or `CUSTOMER_SUPPORT`. The assignment actor must be
  `SUPER_ADMIN` or have `staff.assignment.manage` through RBAC. Exact
  permission codes are defined in Section 20; the proposed role grants remain
  inactive pending Founder approval. A role title alone never grants
  assignment or field access.

### PostgreSQL roles, grants and RLS policy specification

RLS alone does not provide column-level security. Use PostgreSQL grants and
RLS together:

Before object-level grants, explicitly configure schema privileges:

- Revoke `CREATE` on application schemas from `PUBLIC`, `anon`,
  `authenticated` and runtime application roles. Schema owners and a separate
  migration role alone may create objects.
- Grant `USAGE` on `public` to `authenticated` only because reviewed,
  RLS-protected public-schema reads/RPCs are required; this is name resolution,
  not table access. Grant no `USAGE` on application schemas to `anon`.
- Grant `USAGE` on exposed `api` only to authenticated callers of its
  operation-specific RPCs. Keep `private` outside PostgREST's exposed schema
  list; grant authenticated `USAGE` on `private` only where policy/helper
  resolution requires it, and grant `EXECUTE` on each helper separately.
- Retain only the Supabase-managed `auth` schema usage and
  `auth.uid()` `EXECUTE` required by authenticated sessions and the reviewed
  security-definer helpers; do not grant broad access to other `auth` objects.
- Revoke unneeded schema privileges from `PUBLIC`; no schema `USAGE` grant
  substitutes for table, column, sequence or function privileges.
- Revoke all runtime sequence privileges by default. Grant `USAGE`/`SELECT`
  only to a specific trusted routine owner if a sequence-backed object is
  introduced. The current UUID-key design requires no client sequence grant.
- Set default privileges for the application object owner to revoke
  `PUBLIC` function `EXECUTE` and deny table, sequence and function privileges
  to runtime roles unless a later explicit grant is reviewed. Apply the same
  policy to every schema and future object owner; RLS does not grant access.

1. Enable and `FORCE ROW LEVEL SECURITY` on every application table that can
   contain account-owned, staff-only, financial, audit, verification,
   messaging or file metadata. The migration/table-owner role is not used by
   runtime connections.
2. Revoke all table privileges on all 63 base application tables from
   `PUBLIC`, `anon`, `authenticated` and Supabase `service_role` by default;
   configure default
   privileges so future application tables inherit the same deny posture.
   Then grant only the table/column SELECT needed for the explicit RLS-backed
   read path and views. Never grant table-level UPDATE to an authenticated
   user who may update only selected columns. Authenticated client writes use
   only narrowly scoped `SECURITY DEFINER` routines; no generic table-write
   RPC is allowed. Grant `EXECUTE` per routine to the minimum role, revoke
   default PUBLIC execute, and validate the authenticated actor inside the
   routine.
3. SELECT policy is table-specific and default-deny. A
   `security_invoker = true` view is permitted only when every base column it
   selects is safe for every principal allowed to see the underlying rows:
   PostgreSQL requires callers to hold privileges on the referenced columns,
   and granting those columns to the shared `authenticated` role also permits
   direct base-table SELECT of those columns, subject only to row RLS. For
   mixed-scope rows/columns, revoke base-table SELECT on sensitive columns
   from `authenticated` and use a narrowly typed read RPC; do not expose the
   column through an invoker view. Public provider projections contain only
   PRD-approved fields safe for all viewers and never identity/contact/
   verification evidence, exact address, financial or internal review fields.
   Owner/staff-specific projections use RPCs that return only their explicitly
   authorized fields.
   Do not grant authenticated direct base-table SELECT on `ratings`,
   `rating_edit_history`, or `complaint_events`. Provide typed
   `SECURITY DEFINER` projections instead:
   `api.list_published_provider_reviews(provider_profile_id)` returns only
   `PUBLISHED` review ID, provider profile ID, score, written text and
   submission time, never reviewer or booking identifiers;
   `api.get_own_ratings()` returns only the caller's own reviews; and
   `api.list_customer_complaint_updates(complaint_id)` returns only
   `customer_visible` event type, details and timestamp after validating the
   caller as an interaction participant. A separate staff complaint-event
   routine returns internal notes/evidence metadata only after checking the
   exact staff permission and active assignment. The complaint customer
   projection excludes `complaints.resolution`, actor IDs and private file
   metadata. Each RPC uses fixed `RETURNS TABLE` columns, a fixed
   `search_path`, derives the actor from `auth.uid()`, and denies a NULL or
   inactive account.
4. Define authorization helpers in the `private` schema, which is not exposed
   through PostgREST, with fixed
   `search_path`, fully qualified object names, no dynamic SQL, no
   client-controlled account/role parameters and no data-returning interface.
   Required helpers are:
   `private.current_account_id()` (maps `(SELECT auth.uid())` to one active
   `accounts.id`), `private.has_permission(text)`,
   `private.is_support_assigned(account_id)`,
   `private.is_verification_assigned(application_id)`,
   `private.is_booking_operations_assigned(booking_id)`,
   `private.is_request_operations_assigned(request_id)`,
   `private.is_complaint_assigned(complaint_id)`,
   `private.is_booking_party(booking_id)`,
   `private.is_request_participant(request_id)`,
   `private.is_commission_record_provider(commission_record_id)`, and
   `private.is_commission_summary_provider(monthly_summary_id)`.
   Authorization comes from `auth.uid()` joined to the current account,
   active `account_roles`, `roles`, `role_permissions` and `permissions`;
   never trust a JWT role-name claim as the application's RBAC decision.
   `current_account_id` returns at most one active account for
   `accounts.auth_user_id = auth.uid()`. `has_permission(code)` requires a
   non-revoked account role, active role and matching role-permission row.
   Party/assignment helpers compare the current account to verified parent
   rows or stored active assignment fields; commission helpers compare the
   record/summary provider's `provider_profiles.account_id` to the current
   account. A missing or ambiguous identity returns false/NULL and denies.
   Every helper is explicitly declared `SECURITY DEFINER STABLE` with
   `SET search_path = pg_catalog`; all table and `auth.uid()` references are
   schema-qualified. Each helper fails closed for a NULL `auth.uid()` except
   a separately restricted system-worker routine. Mixed-visibility read
   RPCs are also explicitly `SECURITY DEFINER`, return a fixed
   `RETURNS TABLE` projection, derive the actor from `auth.uid()`, and check
   ownership/permission inside the function before returning any row. Never
   return a whole table composite or accept caller-supplied actor IDs.
   The helper functions are owned by a dedicated
   `NOLOGIN NOSUPERUSER BYPASSRLS` role that owns no application tables and is
   neither `postgres` nor Supabase `service_role`. Grant that owner only
   column-level SELECT rights needed by reviewed helpers: `accounts(id,
   auth_user_id, account_type, activation_status,
   support_assigned_to_account_id, is_founder_approver)`,
   `account_roles(account_id, role_id, revoked_at)`, `roles(id, is_active)`,
   `role_permissions(role_id, permission_id)`, `permissions(id, code)`,
   `provider_profiles(id, account_id)`,
   `provider_verification_applications(id, provider_profile_id,
   assigned_to_account_id)`, `bookings(id, customer_account_id,
   provider_profile_id, operations_assigned_to_account_id)`,
   `quotation_requests(id, customer_account_id,
   operations_assigned_to_account_id)`,
   `quotation_request_providers(quotation_request_id, provider_profile_id,
   eligibility_status)`, `complaint_assignments(complaint_id,
   assignee_account_id, released_at)`, `complaints(id, submitter_account_id,
   booking_id, quotation_request_id)`,
   `commission_records(id, provider_profile_id)`, and
   `provider_monthly_commissions(id, provider_profile_id)`. It has no direct
   login, no write privileges and no data-returning function. Each helper
   returns only the current account UUID or a boolean. Revoke function
   EXECUTE from PUBLIC and grant only to
   `authenticated`; keep `private` outside the PostgREST exposed schema list;
   review all helper code and test for existence/assignment oracles. Business
   RPC owners are separate domain-specific
   `NOLOGIN NOSUPERUSER BYPASSRLS` roles with only the exact table/column
   rights required by their routine; they do not own tables.
5. Implement a separate `SELECT` policy per table/operation in the matrix.
   Each policy's `USING` clause must be the documented parent/owner/assignment
   predicate. For UPDATE routines, use both `USING` and `WITH CHECK`; this
   document grants no direct client UPDATE, so neither clause substitutes for
   routine validation. INSERT routines validate ownership and parent
   consistency before writing. There are no client DELETE policies.
   Status-history and `audit_logs` tables grant INSERT only to the same
   transaction routine that performs the state change; grant no UPDATE or
   DELETE to runtime roles. Add a `BEFORE UPDATE OR DELETE` trigger on
   `audit_logs` and all append-only history tables that raises an exception,
   including for privileged RPC callers. Corrections are new audit events,
   never in-place edits.
6. User-facing RPCs execute with the user's JWT context and derive actor via
   `auth.uid()`. Background jobs use a separate server-only database
   credential with narrowly granted routines. Supabase `service_role` bypasses
   RLS: it must never be exposed to a client, used as an unauthenticated
   generic proxy, or trusted to enforce authorization automatically. Revoke
   direct application-table, sequence and general-function privileges from
   `service_role`; it receives no generic application data path. Do not use it
   for ordinary SQL business writes; use the domain-specific RPC owner grants.
   If the Storage API requires its service credential for an
   authorized move or signed URL, isolate that action in the trusted server
   endpoint after parent/assignment validation. Each server action
   authenticates its caller, checks the required permission, limits
   rows/columns, and records the actor/audit event.

Policy predicate examples (the named helpers above are security-reviewed and
return only a boolean; all target IDs are taken from the row being checked):

```sql
-- Authenticated customer/provider party or specifically assigned operations
-- staff; the helper derives the actor from auth.uid().
CREATE POLICY bookings_select ON public.bookings
FOR SELECT TO authenticated
USING (
  customer_account_id = (SELECT private.current_account_id())
  OR private.is_booking_party(id)
  OR (
    operations_assigned_to_account_id =
      (SELECT private.current_account_id())
    AND private.has_permission('operations.booking.read')
  )
  OR private.has_permission('super_admin.read')
);

-- Provider sees own commission only; staff needs an explicit commission
-- permission. Customers and Customer Support have no path to this data.
CREATE POLICY commission_records_select ON public.commission_records
FOR SELECT TO authenticated
USING (
  private.is_commission_record_provider(id)
  OR private.has_permission('commission.read')
  OR private.has_permission('super_admin.read')
);

-- Only active case assignees and explicitly authorized Super Admin may read
-- complaint records. The same predicate is applied to child events/evidence.
CREATE POLICY complaints_select ON public.complaints
FOR SELECT TO authenticated
USING (
  submitter_account_id = (SELECT private.current_account_id())
  OR private.is_complaint_assigned(id)
  OR private.has_permission('super_admin.read')
);
```

These examples are policy specifications, not a substitute for generating
and testing policies for every table in the matrix. Column allowlists,
views, routine grants and row predicates must be tested together; a row policy
must never be treated as permission to edit every column in the row.

The no-direct-write rule applies to every row in the matrix, including staff.
Create only operation-specific RPCs, for example
`api.assign_support_account`, `api.assign_verification_application`,
`api.assign_operations_record`, `api.assign_complaint`,
`api.submit_provider_payment`, `api.confirm_provider_payment`,
`api.transition_booking`, and `api.submit_chat_message`. Each routine must
derive a user actor from `auth.uid()`; verify active account and exact
permission/assignment; accept only minimum business inputs (never actor,
owner, status-history or total fields); set only documented columns; validate
prior status and parent/ownership invariants; append audit/history in the same
transaction; and raise on invalid or unauthorized change. Use per-domain
function owners, `SET search_path = pg_catalog, public, auth, private`,
fully qualified references, no dynamic SQL, and explicit
`REVOKE EXECUTE ON FUNCTION ... FROM PUBLIC` followed by grants to the
required database role. User-triggered functions fail closed when `auth.uid()`
is NULL; server workers use a separate credential and operation-specific
grants, not a client-supplied actor parameter.

For private or mixed-visibility base tables, no sensitive-column base-table
SELECT grant is made to `authenticated`. Explicit-column
`security_invoker = true` views (PostgreSQL 15+) are restricted to columns
safe for every authorized viewer of each underlying row. Mixed-scope
projections must use the narrowly typed, actor-validating `SECURITY DEFINER`
read RPC above. Do not rely on column grants alone to distinguish customers,
providers and staff because all use the same `authenticated` database role.
Authenticated users get no direct
UPDATE column grants on `accounts.account_type`,
`accounts.verification_status`, provider approval/review fields, assignment
fields, financial amounts/statuses, confirmation actors/timestamps,
audit/history fields, file ownership/path/access fields or immutable
quotation/booking snapshots. Where an explicitly approved user-editable base
column is exposed, grant only that column and still require an RLS row policy;
all unlisted columns remain unwriteable.

### RLS and trusted-operation requirements

- Every policy derives identity from the authenticated server session and
  traverses verified foreign-key parent rows. Never authorize from supplied
  `account_id`, `provider_profile_id`, `booking_id`, role name, owner field,
  entity type or entity ID alone.
- Providers see only their own financial records; customers and customer
  support do not receive commission data. Staff access to financial rows is
  limited to Super Admin or explicit commission/payment permissions.
- Verification Officers see assigned applications and required private
  documents only. Complaint Officers and Customer Support Officers see only
  assigned cases and the minimum related records/evidence needed for that
  case. Operations Officers see only operational bookings/areas assigned to
  their duties. Admin has no implicit access beyond an explicit permission.
- File authorization is based on the typed parent record, case assignment,
  file category and access level. Private objects require short-lived signed
  access; object paths and `storage_files` metadata are not public grants.
- `notifications.linked_entity_type/id` must not reveal a protected entity:
  notification text and destination are scoped to the recipient, then the
  destination performs its own authorization check.
- Supabase service-role credentials bypass ordinary RLS. They remain
  server-only; each backend/worker operation must authenticate the caller,
  enforce the same matrix, constrain affected rows, and write required audit
  history. No generic client-controlled service-role proxy is permitted.
- Status/history, financial, verification-event and audit tables are
  append-only except for the explicitly described current-state fields and
  narrow workflow functions. No user or staff client has hard-delete access
  to retained business history.

## 23. Data Privacy and Retention

Identity documents, business verification documents, addresses, precise GPS,
chat content, job evidence and complaint evidence are sensitive.

Retention periods, deletion timelines, account-deletion exceptions and legal
holds are not approved numerically. They remain unresolved pending privacy,
legal and technical review. No row or file should be silently deleted while a
preservation hold or unresolved complaint/audit requirement exists.

## 24. Mermaid Entity Relationship Diagram

This compact diagram is an overview, not the complete relationship inventory.
The complete 63-table inventory, every documented foreign-key column,
cardinality, optionality, delete behavior, enforcement notes, domain diagrams
and cross-check are maintained in [`ERD.md`](ERD.md), generated from this
schema version. This overview must not be used to infer that an omitted edge
has no constraint.

```mermaid
erDiagram
  ACCOUNTS ||--o| CUSTOMER_PROFILES : owns
  ACCOUNTS ||--o| PROVIDER_PROFILES : owns
  PROVIDER_PROFILES ||--o| INDIVIDUAL_PROVIDER_PROFILES : extends
  PROVIDER_PROFILES ||--o| REGISTERED_BUSINESS_PROFILES : extends
  PROVIDER_PROFILES ||--o{ PROVIDER_VERIFICATION_APPLICATIONS : submits
  PROVIDER_VERIFICATION_APPLICATIONS ||--o{ PROVIDER_VERIFICATION_EVENTS : records
  PROVIDER_VERIFICATION_APPLICATIONS ||--o{ PROVIDER_VERIFICATION_DOCUMENTS : supports
  PROVIDER_VERIFICATION_DOCUMENTS }o--|| STORAGE_FILES : references
  PROVIDER_PROFILES ||--o{ PROVIDER_SERVICES : offers
  PROVIDER_PROFILES ||--o{ PROVIDER_SERVICE_AREAS : covers
  PROVIDER_PROFILES ||--o{ PROVIDER_AVAILABILITY_WINDOWS : defines
  PROVIDER_PROFILES ||--o{ PROVIDER_UNAVAILABLE_DATES : defines

  ACCOUNTS }o--o{ ROLES : assigned_through_account_roles
  ROLES }o--o{ PERMISSIONS : assigned_through_role_permissions
  ACCOUNTS ||--o{ ROLE_ASSIGNMENT_HISTORY : acts_or_is_changed
  ROLE_ASSIGNMENT_HISTORY }o--|| ROLES : records

  ACCOUNTS ||--o{ ADDRESSES : owns
  ADDRESSES ||--o{ ADDRESS_SNAPSHOTS : source_for
  SERVICE_CATEGORIES ||--o{ SERVICES : contains
  PROVIDER_PROFILES }o--o{ SERVICES : offers_through_provider_services
  PROVIDER_PROFILES }o--o{ PILOT_AREAS : covers_through_provider_service_areas

  ACCOUNTS ||--o{ QUOTATION_REQUESTS : creates
  QUOTATION_REQUESTS }o--|| ADDRESS_SNAPSHOTS : uses
  QUOTATION_REQUESTS ||--o{ QUOTATION_REQUEST_ATTACHMENTS : has
  QUOTATION_REQUEST_ATTACHMENTS }o--|| STORAGE_FILES : references
  QUOTATION_REQUESTS ||--o{ QUOTATION_REQUEST_PROVIDERS : invites
  QUOTATION_REQUEST_PROVIDERS }o--|| PROVIDER_PROFILES : responds
  QUOTATION_REQUESTS ||--o{ QUOTATIONS : receives
  QUOTATION_REQUEST_PROVIDERS o|--o| QUOTATIONS : links-submitted-offer
  QUOTATIONS ||--o{ QUOTATION_VERSIONS : has
  QUOTATION_REQUESTS ||--o| QUOTATION_SELECTIONS : has
  QUOTATION_SELECTIONS }o--|| QUOTATIONS : selects
  QUOTATION_SELECTIONS }o--|| QUOTATION_VERSIONS : selects
  QUOTATIONS ||--o{ QUOTATION_REVISION_REQUESTS : revises

  ACCOUNTS ||--o{ BOOKINGS : customer-side
  PROVIDER_PROFILES ||--o{ BOOKINGS : provider_side
  ADDRESS_SNAPSHOTS ||--o{ QUOTATION_REQUESTS : snapshots
  ADDRESS_SNAPSHOTS ||--o{ BOOKINGS : snapshots
  BOOKINGS ||--o{ BOOKING_STATUS_HISTORY : has
  BOOKINGS ||--o{ BOOKING_SCHEDULE_PROPOSALS : negotiates
  BOOKINGS ||--o| DIRECT_PAYMENT_RECORDS : records_separately
  DIRECT_PAYMENT_RECORDS ||--o{ PAYMENT_STATUS_HISTORY : has
  BOOKINGS ||--o{ BOOKING_CANCELLATIONS : records
  BOOKINGS ||--o{ BOOKING_NO_SHOW_REPORTS : records
  QUOTATION_SELECTIONS ||--o| BOOKINGS : creates_at_most_one

  BOOKINGS ||--o| COMMISSION_RECORDS : generates
  COMMISSION_RATES ||--o{ COMMISSION_RECORDS : used_by
  COMMISSION_RECORDS ||--o{ COMMISSION_STATUS_HISTORY : has
  PROVIDER_PROFILES ||--o{ COMMISSION_RECORDS : owes
  PROVIDER_PROFILES ||--o{ PROVIDER_MONTHLY_COMMISSIONS : summarized
  PROVIDER_MONTHLY_COMMISSIONS ||--o{ COMMISSION_RECORDS : assigns
  PROVIDER_MONTHLY_COMMISSIONS ||--o| COMMISSION_STATEMENTS : generates
  COMMISSION_STATEMENTS ||--o{ COMMISSION_STATEMENT_ITEMS : contains
  COMMISSION_RECORDS ||--o{ COMMISSION_STATEMENT_ITEMS : included_as
  COMMISSION_STATEMENTS ||--o| COMMISSION_INVOICES : billed_by
  COMMISSION_INVOICES ||--o{ COMMISSION_INVOICE_ITEMS : contains
  COMMISSION_RECORDS ||--o{ COMMISSION_INVOICE_ITEMS : included_as
  PROVIDER_PROFILES ||--o{ PROVIDER_COMMISSION_PAYMENTS : pays
  COMMISSION_INVOICES o|--o{ PROVIDER_COMMISSION_PAYMENTS : invoice_target
  PROVIDER_MONTHLY_COMMISSIONS o|--o{ PROVIDER_COMMISSION_PAYMENTS : balance_target

  BOOKINGS ||--o{ JOB_COMPLETIONS : has
  JOB_COMPLETIONS ||--o{ JOB_EVIDENCE : has
  BOOKINGS ||--o{ RECTIFICATION_REQUESTS : has
  RECTIFICATION_REQUESTS ||--o{ RECTIFICATION_EVENTS : has
  RECTIFICATION_EVENTS ||--o{ JOB_EVIDENCE : has
  BOOKINGS ||--o{ JOB_EVIDENCE : scoped_to
  BOOKINGS ||--o{ RATINGS : receives
  RATINGS ||--o{ RATING_EDIT_HISTORY : has

  BOOKINGS ||--o| CHAT_THREADS : has
  QUOTATION_REQUESTS ||--o| CHAT_THREADS : has
  CHAT_THREADS ||--o{ CHAT_MESSAGES : contains
  CHAT_MESSAGES ||--o{ CHAT_MESSAGE_REPORTS : has
  BOOKINGS ||--o{ VOICE_CALL_RECORDS : has

  BOOKINGS ||--o{ COMPLAINTS : referenced-by
  QUOTATION_REQUESTS ||--o{ COMPLAINTS : referenced_by
  COMPLAINTS ||--o{ COMPLAINT_ASSIGNMENTS : assigned
  COMPLAINTS ||--o{ COMPLAINT_EVENTS : has

  ACCOUNTS ||--o{ NOTIFICATIONS : receives
  NOTIFICATIONS ||--o{ NOTIFICATION_OUTBOX : has_delivery_attempts
  ACCOUNTS ||--o{ PUSH_DEVICE_TOKENS : registers
  ACCOUNTS ||--o{ STORAGE_FILES : uploads
  ACCOUNTS ||--o{ AUDIT_LOGS : acts_as
```

## 25. Unresolved Database Decisions and Assumptions

1. Exact account registration fields and verification mechanism.
2. Founder approval of the proposed six-role permission mapping in Section 20
   before any role-permission grants are seeded or activated. Until approval,
   staff grants fail closed.
3. Exact accepted booking-status transition table.
4. Exact accepted quotation revision and quote-expiry time rules.
5. Approved rating edit/duplicate-submission and moderation rules, including
   whether and when customers may edit a published written review. Until that
   policy is approved, no client may edit an existing rating/review; each
   initial customer submission remains unique per booking.
6. Exact rectification status and 14-day confirmation representation.
7. Exact no-show route and call-record retention requirements.
8. Direct payment record confirmation/dispute fields and resolution evidence.
9. Chat retention, deletion and admin access history.
10. Founder approval of the proposed category-specific Storage MIME
    allowlists and maximum object sizes in Section 21. Any future file
    category/public bucket requires separate approval; current files are
    private staging plus server-authorized download.
11. Document expiry status and mandatory/non-mandatory licence behavior.
12. Provider inactivity, deactivation and deletion timing and retention.
13. Privacy/legal retention periods and account-deletion exceptions.
14. Exact timezone policy for working hours and schedule records.
15. Backup, RPO, RTO and restore-test targets.
16. Audit log retention and technical-log separation.
17. Exact provider invitation and eligibility routing statuses.
18. Whether completion permits resubmissions and how many are operationally allowed.
19. Device identifier implementation for Android, iOS and web push registrations.
20. Whether a direct-payment method label is required beyond party statements.
21. Exact refund, commission reversal, deduction or waiver handling; no automatic financial adjustment is approved.
22. Whether payment dispute resolution evidence belongs only to complaints or
    requires additional direct-payment evidence ownership.
23. Whether customer review eligibility is affected by an open rectification
    request after a booking is `COMPLETED`; fail closed for the affected
    review until that rule is approved.
24. Separate commission eligibility outcomes for cancelled jobs (including
    cancellation after work/completion), no-shows, incomplete jobs,
    rectification cases and disputed jobs. Until decided, no automatic
    collectible commission is created for an unresolved case.
25. Monthly commission due date and overdue threshold.
26. Whether adjustments, waivers or reversals require separate approval.
27. Whether provider commission payment evidence has additional document fields.
28. Whether partial or split customer/provider direct payments are supported.
29. Founder approval of any future invoice cancellation/replacement policy.
    Ordinary cancellation/reissue is disabled; the current one-invoice-per-
    statement constraint has no replacement linkage.
30. If a future cancellation policy is approved, whether it permits monthly-
    balance allocation or requires a replacement invoice. Neither route is
    active; a cancelled invoice does not unlock monthly-balance settlement.
31. Configure exactly one active Founder-approver account through a
    privileged deployment-only operation that sets
    `accounts.is_founder_approver`; until configured and verified, rate changes
    fail closed. No real email or identity is embedded in the schema.
32. Whether Customer Support, Verification and Operations assignments may have
    multiple simultaneous assignees per record. The current existing-table
    columns represent one current assignee for those scopes; complaint
    assignments can represent multiple named active assignees. Do not grant
    broader access if the approved staffing model differs.
33. Verify that the selected Supabase project offers PostgreSQL 17 and
    `btree_gist`; PostgreSQL 17 is the documented target recommendation, not
    a deployed configuration. Keep the latest available minor release.
34. Operational handling when the nominal next billing period has already
    been issued before an eligible but un-invoiced liability is discovered.
    Until approved, hold the liability; do not alter issued records or infer
    a substitute period.
35. Whether commission disputes must be linked to an existing booking
    complaint or may use another case record. Current commission history and
    audit logs can preserve actor, reason and status transitions, but there is
    no direct typed case foreign key.
36. Founder decision on the permitted outcome and evidence requirements for a
    commission dispute raised after full confirmed settlement. Until approved,
    retain commission `PAID` and payment `CONFIRMED`, append an audit event,
    preserve all totals and records, and block reversal, adjustment, waiver,
    refund, reopening, or additional collection. This safe hold is not a new
    financial adjustment mechanism.
37. Whether any separate Founder-approved policy may permit administrative
    closure while a commission amount remains outstanding. Until such a policy
    exists, only fully settled statements and summaries may close; any future
    exception must keep the liability explicitly recorded, traceable and
    recoverable, and must not treat closure as `PAID`.

## 26. Database Design Validation Checklist

- [ ] Account and provider verification states are distinct.
- [ ] Account classification is separate from staff roles and provider/customer permissions.
- [ ] Provider approval is enforced before request eligibility.
- [ ] Individual and Registered Business verification are separate.
- [ ] All five MVP categories and both pilot areas are supported.
- [ ] Instant, quotation and hybrid service modes are represented.
- [ ] One quote selection per quotation request is enforced.
- [ ] Provider invitation, eligibility and response records are preserved.
- [ ] Quotation request and booking address snapshots are immutable.
- [ ] Selected quotes, selected versions and current versions pass cross-FK checks.
- [ ] One quotation per provider per request is enforced.
- [ ] Quote versions and 14-calendar-day validity can be audited.
- [ ] Booking status history preserves actor, prior state and timestamp.
- [ ] Booking status and direct-payment status cannot cross-trigger.
- [ ] No gateway, escrow, wallet or payout table exists.
- [ ] Direct payment data does not imply guaranteed custody or transfer.
- [ ] Direct payment is separate from provider commission payment.
- [ ] No in-app gateway, FPX, QR, wallet, escrow or payout entity exists.
- [ ] Partial or split payment rules remain excluded unless explicitly approved.
- [ ] Refund and dispute handling are distinct and do not imply automatic refunds.
- [ ] One direct payment record exists per booking and disputes use payment history.
- [ ] Provider verification applications link to supporting private Storage files.
- [ ] Cancellation, no-show, rescheduling and complaints are preserved.
- [ ] Chat threads are linked to exactly one booking or quotation request.
- [ ] Staff-sensitive chat access is audit logged.
- [ ] Private document/evidence access is role and record scoped.
- [ ] Private Storage bucket is non-public; authenticated clients may upload
      only to their own staging path, cannot list/read/update/delete private
      objects, and download requires a fresh parent/assignment authorization
      check before issuing a short-lived signed URL.
- [ ] Storage metadata is not recorded until upload is confirmed.
- [ ] Notifications persist independently from FCM delivery.
- [ ] Outbox delivery is idempotent and retryable.
- [ ] RLS and backend authorization cannot trust client-supplied ownership.
- [ ] Each table has tested default-deny SELECT policy predicates and no
      authenticated base-table INSERT/UPDATE/DELETE grant outside a narrow,
      actor-validating RPC.
- [ ] Sensitive mixed-visibility data is exposed only through explicit-column
      security-invoker views or typed read functions; protected columns cannot
      be changed through row-level UPDATE access.
- [ ] Every staff assignment is stored on the represented parent row or in
      `complaint_assignments`, role-validated, indexed and audit-logged in the
      same transaction as reassignment/release.
- [ ] Staff role/permission checks are derived from active RBAC rows, never
      client-supplied role claims or IDs.
- [ ] Service-role credentials are server-only.
- [ ] Account role revocation preserves history and permits reassignment.
- [ ] Push-device uniqueness uses an account and stable device identifier.
- [ ] Job completion submissions preserve history and rectification remains separate.
- [ ] Commission records are unique per eligible booking.
- [ ] Commission rates are snapshotted and historical records remain unchanged.
- [ ] MVP rate is 2%; a changed rate is Founder-approved, represented by a versioned rate row and never recalculates history.
- [ ] Commission records preserve the applied rate, final agreed amount basis, commission amount and rate effective date.
- [ ] `eligible_at` is immutable and selects the rate snapshot; monthly billing period is distinct from eligibility month.
- [ ] Billing cutoff is the last calendar day at 11:59:59 PM MYT (UTC+8), implemented using next-month midnight as an exclusive boundary to include the final second at sub-second precision.
- [ ] Late/un-invoiced carry-forward preserves original eligibility and financial snapshots, records the actual billing period, and requires the liability to be absent from every issued invoice and confirmed monthly-balance settlement.
- [ ] Carry-forward locks source/destination summaries deterministically, reconciles both totals, appends audit history, and cannot alter issued statements/invoices or itself mark the liability PAID; a summary is PAID only when all remaining assigned liabilities have full confirmed settlement.
- [ ] Pre-invoice disputes block statement/invoice issuance until resolved; post-invoice disputes preserve the original invoice and block confirmation until resolution, then collection resumes on that invoice.
- [ ] Tips and separately recorded expenses outside the agreed service price are excluded from the commission basis.
- [ ] PostgreSQL NUMERIC calculation and two-decimal ROUND_HALF_UP behavior are consistent across records, statements and invoices.
- [ ] Calendar-month summaries use first-day inclusive/next-month exclusive boundaries and prevent same-provider overlap.
- [ ] `total_eligible_amount` and every other monthly financial total are non-negative.
- [ ] Monthly eligible amount, commission, confirmed paid and outstanding totals reconcile to source rows exactly once.
- [ ] Commission creation uses approved completion/eligibility conditions; unresolved cancellation, no-show, incomplete, rectification and dispute outcomes remain undecided.
- [ ] Rate and commission snapshot foreign keys match, and rate selection uses the rate effective at `eligible_at`.
- [ ] Financial CHECK constraints are row-local; cross-table/aggregate rules use keys, exclusion constraints, triggers or transaction validation.
- [ ] Financial generation, issuance, rate changes and settlement are atomic, locked, auditable and roll back completely on failure.
- [ ] Concurrent invoice and monthly-balance confirmation uses one common
      monthly-summary lock, deterministic row lock order, post-lock
      revalidation and unique confirmed-target guards.
- [ ] A payment can transition to CONFIRMED only once for its authoritative
      target; parallel confirmations cannot overpay, double-count or mark
      unrelated commissions PAID.
- [ ] Provider payment references normalize consistently and are unique provider-wide across invoice/monthly targets and statuses.
- [ ] Required child-FK indexes exist for verification events, complaint events, message reports and both job-evidence purpose links.
- [ ] Provider subtype, address ownership, chat/rating participants, complaint parent and evidence ownership are enforced at the proper constraint/trigger layer.
- [ ] Rating submissions require non-empty written text and are limited to the booking customer; complaints reporting a rating link to the same booking.
- [ ] RLS matrix covers all 63 tables and SELECT/INSERT/UPDATE/DELETE with fail-closed, role- and record-scoped access.
- [ ] All foreign keys use RESTRICT except `address_snapshots.source_address_id` (SET NULL); no CASCADE behavior is authorized.
- [ ] Financial status changes have valid initiators, transactional enforcement and append-only history/audit records.
- [ ] No new status, table, gateway, wallet, escrow, payout, fixed subscription or financial adjustment mechanism is introduced.
- [ ] All six staff roles map to explicit least-privilege permission codes, including the defined `super_admin.read` used by RLS examples; case/record assignment scopes are enforced, and no role grant is active before Founder approval.
- [ ] Founder commission approval is authenticated against the deployment-designated account; ordinary Super Admin operations cannot set or change Founder identity.
- [ ] Every monetary amount has an explicit `currency_code` constrained to `MYR`; statement, invoice, summary and payment totals reconcile only matching MYR rows.
- [ ] Complaint rows require exactly one supported booking/request parent; rating complaints reference the same booking; internal event notes are never exposed to customers/providers, and customer-safe updates are separate events.
- [ ] Provider verification documents match the provider type and reviewer scope of their parent application.
- [ ] Customers can retrieve only published reviews through an explicit safe projection; review eligibility, written text, one-per-booking uniqueness and moderation authorization are enforced.
- [ ] PostgreSQL schema `USAGE`, table/column, sequence and function privileges are explicit; default privileges deny access, RLS is not treated as a grant, and `service_role` remains server-only.
- [ ] Storage MIME allowlists, category size limits, parent ownership checks, malware-scan fail-closed behavior and five-minute signed-URL expiry are enforced before finalization/download.
- [ ] PostgreSQL 17 latest available minor is verified on the selected Supabase project with required extensions before deployment; this schema recommendation is not a deployment claim.
- [ ] Security tests run as two unrelated authenticated users and prove
      cross-account rows are not readable or writable; direct privileged
      column UPDATEs and direct base-table DML are denied.
- [ ] Security tests prove mixed-visibility private columns cannot be read
      directly from base tables and are returned only by narrowly typed,
      actor-validating read RPCs; invoker views expose only universally safe
      columns.
- [ ] Security tests prove staff access is removed after assignment release
      or role revocation and cannot be obtained by supplying another actor,
      account, parent or assignment ID.
- [ ] Storage tests prove private object listing/download/update/delete are
      denied to clients; staging insert is limited to the caller's own UUID
      path; finalization/download recheck the linked parent and case scope.
- [ ] Storage finalization rejects a source object outside the authenticated
      caller's exact staging prefix, including another user's known staging
      path, before any move or metadata insertion.
- [ ] Constraint-trigger tests reject mismatched quote/provider/address/chat/
      rating/complaint/evidence/verification-document/commission/invoice parent relationships,
      including concurrent parent changes.
- [ ] Two-session settlement tests race invoice confirmation against invoice
      confirmation and monthly-balance confirmation; exactly one authoritative
      full settlement succeeds, and all totals/status/history reconcile once.
- [ ] Two-session tests race monthly-balance settlement against invoice
      creation; if settlement commits first, invoice creation rejects the
      already-paid source and cannot issue a second collectible liability.
- [ ] Audit/history UPDATE and DELETE attempts fail for runtime and
      application-function roles.
- [ ] Monthly statement and invoice lines cannot duplicate commission records.
- [ ] Commission status and booking/customer-payment status remain independent.
- [ ] Commission record provider matches its monthly summary provider.
- [ ] Commission record provider matches the referenced booking provider.
- [ ] Pending/ineligible commission evaluations do not create collectible commission records.
- [ ] Statement total equals statement item sum.
- [ ] Invoice total equals invoice item sum.
- [ ] Monthly summary totals reconcile with assigned commission records.
- [ ] Confirmed payments reconcile with invoice or monthly balance target.
- [ ] Commission statement provider and period match its monthly summary.
- [ ] Invoice provider matches its source statement.
- [ ] Invoice items originate only from `INCLUDED` items in the source issued statement; `EXCLUDED` and `CANCELLED_DRAFT` lines are never invoiced.
- [ ] Invoice amount equals invoice item sum.
- [ ] A commission cannot appear in multiple collectible issued statements or invoices; carried-forward EXCLUDED/CANCELLED_DRAFT history cannot become collectible.
- [ ] Invoice is authoritative for a summary that has an issued invoice.
- [ ] Monthly-balance allocation is used only when no invoice exists.
- [ ] Invoice and monthly summary paid/outstanding balances are reconciled once.
- [ ] Monthly summary uses its separate monthly status enum.
- [ ] Full confirmed invoice payments mark only included commission records PAID.
- [ ] Full confirmed monthly-summary payments mark only assigned summary records PAID.
- [ ] PENDING_CONFIRMATION payments do not change commission or balance status.
- [ ] Full invoice payment amount equals outstanding invoice amount.
- [ ] Full monthly-balance payment amount equals positive outstanding summary balance.
- [ ] Paid/cancelled invoices cannot accept payment confirmation.
- [ ] Monthly summary lifecycle follows OPEN, INVOICED, PAID, OVERDUE and CLOSED rules.
- [ ] Only included eligible commission records become STATEMENTED when a statement is issued; excluded/carried-forward liabilities remain outstanding and auditable.
- [ ] DRAFT statements remain DRAFT and are never marked PAID by monthly-balance settlement.
- [ ] CANCELLED_DRAFT is line-level, does not cancel or waive commission liability, and does not change the parent statement, which remains DRAFT unless a separately approved process applies.
- [ ] Paid DRAFT statement items are excluded or preserved through an auditable cleanup path before later issue.
- [ ] DRAFT statement items are revalidated transactionally before ISSUED; paid or ineligible items are excluded or handled without billing.
- [ ] DRAFT exclusion/reinstatement/cancellation changes are append-audited.
- [ ] ISSUED statement items cannot be modified or deleted.
- [ ] Statement issuance locks source commission records and prevents paid duplicate billing.
- [ ] Invoice settlement changes only eligible STATEMENTED source records.
- [ ] Monthly-balance settlement changes only eligible assigned summary records.
- [ ] Statement lifecycle permits DRAFT, ISSUED, OVERDUE, PAID and CLOSED transitions only.
- [ ] Ordinary invoice cancellation/replacement is disabled until a Founder-approved policy and required successor-liability linkage are implemented.
- [ ] ISSUED or OVERDUE invoices accept only full confirmed payment.
- [ ] Commission effective periods do not overlap.
- [ ] Commission calculations use documented two-decimal rounding.
- [ ] Cancelled invoices remain historical and cannot unlock duplicate monthly-balance allocation.
- [ ] Commission status transitions remain independent of booking/direct-payment status.
- [ ] Confirmed invoice payment reconciles invoice, statement, monthly summary and included commission records atomically.
- [ ] Confirmed monthly-balance payment reconciles only the summary and assigned commission records.
- [ ] PAID requires full confirmed invoice settlement, or full confirmed monthly-balance settlement only when no invoice exists for the summary; pending, disputed or under-investigation payments do not qualify.
- [ ] Disputed commission liabilities cannot be invoiced or payment-confirmed until resolved; post-invoice resolution retains the original invoice and liability link.
- [ ] A post-settlement dispute report preserves commission PAID and payment CONFIRMED, changes no settled totals, creates an audit event and blocks correction or additional collection pending a Founder-approved policy.
- [ ] Invoice allocation is authoritative whenever an invoice exists, and the same liability cannot be settled twice.
- [ ] Only fully settled statements and monthly summaries may transition to CLOSED under ordinary operations; unpaid records are not administratively closed.
- [ ] Any future Founder-approved closure exception preserves outstanding liability as explicitly recorded, traceable and recoverable; administrative closure is not PAID and never waives or erases liability.
- [ ] Confirmed provider payments require confirming staff and confirmation timestamp.
- [ ] Any future approved provider-payment reversal preserves confirmation evidence and audit history.
- [ ] Reversal/adjustment actions preserve original commission amounts and audit history.
- [ ] Provider payments have exactly one allocation target and matching provider.
- [ ] Idempotency/reference duplicate controls are distinguishable from real-world payment detection.
- [ ] Outstanding and overdue balances are derived and auditable.
- [ ] Audit records cover role, verification, state and sensitive access changes.
- [ ] Retention, deletion and legal holds are approved before implementation.