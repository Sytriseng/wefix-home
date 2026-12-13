# WeFix Home — Database Schema Design

**Version:** v1.22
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

Approved requirements are identified below. Technical recommendations are
clearly labeled as recommendations and do not amend approved business rules.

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
| `deactivated_at` | `TIMESTAMPTZ` |  | Nullable | None | Account deactivation time |
| `closed_at` | `TIMESTAMPTZ` |  | Nullable | None | Account closure time |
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
| `scheduled_start_at` | `TIMESTAMPTZ` |  | Nullable | None | Confirmed start time |
| `scheduled_end_at` | `TIMESTAMPTZ` |  | Nullable | None | Confirmed end time |
| `accepted_scope_description` | `TEXT` |  | Nullable | None | Agreed scope snapshot |
| `accepted_price_amount` | `NUMERIC(12,2)` |  | Nullable | None | Agreed stated price snapshot |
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
| `rate_percentage` | `NUMERIC(5,3)` |  | NOT NULL | `2.000` | Configurable commission percentage |
| `effective_from` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Start of rate applicability |
| `effective_to` | `TIMESTAMPTZ` |  | Nullable | None | Optional end time |
| `is_active` | `BOOLEAN` |  | NOT NULL | `true` | Whether this rate is active |
| `created_by_account_id` | `UUID` | FK `accounts.id` | NOT NULL | None | Authorized staff creator |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

The MVP approved rate is 2%. Historical commission records must store their
own immutable rate value and do not depend on later changes in this table.

Applicable commission rates must not have overlapping effective periods.
Recommended database enforcement:

- A transaction or exclusion constraint prevents inserting a new active rate
  whose `[effective_from, effective_to)` period overlaps another active rate.
- If `effective_to` is null, the period has no end until the row is superseded.
- Rate changes must close the prior period and create the new effective period
  atomically.
- Concurrent rate changes must be serialized by a database constraint or
  transaction lock.

A commission record uses the applicable rate snapshot at generation time.
Changing or closing a later rate row must not update existing
`rate_percentage_snapshot` or `commission_amount` values.

Commission rounding rule:

- Calculate: `eligible_amount * rate_percentage_snapshot / 100`.
- Round the result to exactly two decimal places using
  `ROUND_HALF_UP` as the proposed technical standard, subject to Founder
  approval.
- Store only the rounded result in `commission_records.commission_amount`.
- Statement and invoice item amounts copy the stored commission amount.
- No statement or invoice line recalculates 2% independently.

#### `commission_records`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission record |
| `booking_id` | `UUID` | FK `bookings.id`, Unique | NOT NULL | None | Eligible booking |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider owing commission |
| `commission_rate_id` | `UUID` | FK `commission_rates.id` | NOT NULL | None | Rate configuration used |
| `rate_percentage_snapshot` | `NUMERIC(5,3)` |  | NOT NULL | None | Immutable historical rate |
| `eligible_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Eligible booking amount used |
| `commission_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Calculated 2% amount |
| `currency_code` | `CHAR(3)` |  | NOT NULL | `MYR` | Commission currency |
| `status` | `commission_status_enum` |  | NOT NULL | `OUTSTANDING` | Current commission status |
| `eligibility_status` | `commission_eligibility_status_enum` |  | NOT NULL | `ELIGIBLE` | Eligibility review state |
| `eligible_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Eligibility determination time |
| `monthly_summary_id` | `UUID` | FK `provider_monthly_commissions.id` | Nullable | None | Assigned monthly provider summary |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Generation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

Commission records should not be created as collectible commission before the
approved eligibility condition is satisfied. If eligibility cannot yet be
resolved, the technical model may create no commission record or may create an
internal pending evaluation record outside this table. `commission_records`
itself represents an eligible commission and therefore:

- `eligibility_status` must be `ELIGIBLE`.
- `status` must begin at `OUTSTANDING`.
- `eligible_at` must be populated.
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
- `DISPUTED` and `ADJUSTED` commission records are held and excluded from
  statement or settlement operations unless an approved process explicitly
  permits and records the change.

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
| `period_start` | `DATE` |  | NOT NULL | None | Monthly period start |
| `period_end` | `DATE` |  | NOT NULL | None | Monthly period end |
| `total_eligible_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Eligible monthly booking amount |
| `total_commission_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Total monthly commission |
| `paid_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Recorded provider payments |
| `outstanding_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Remaining balance |
| `status` | `monthly_commission_status_enum` |  | NOT NULL | `OPEN` | Summary status |
| `due_at` | `TIMESTAMPTZ` |  | Nullable | None | Monthly payment due time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |
| `updated_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Update time |

#### `commission_statements`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission statement |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider |
| `period_start` | `DATE` |  | NOT NULL | None | Statement period start |
| `period_end` | `DATE` |  | NOT NULL | None | Statement period end |
| `monthly_summary_id` | `UUID` | FK `provider_monthly_commissions.id` | NOT NULL | None | Linked provider summary |
| `total_commission_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Statement total |
| `status` | `commission_statement_status_enum` |  | NOT NULL | `DRAFT` | Draft, issued or settled |
| `issued_at` | `TIMESTAMPTZ` |  | Nullable | None | Issuance time |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

#### `commission_statement_items`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Statement line |
| `statement_id` | `UUID` | FK `commission_statements.id` | NOT NULL | None | Parent statement |
| `commission_record_id` | `UUID` | FK `commission_records.id` | NOT NULL | None | Included commission |
| `commission_amount_snapshot` | `NUMERIC(12,2)` |  | NOT NULL | None | Immutable line amount |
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
The local `(statement_id, commission_record_id)` unique constraint is feasible
and is declared once. Preventing one commission record from appearing in
multiple issued statements requires transaction-level locking and a database
trigger or equivalent procedural enforcement; it cannot be implemented safely
by a partial unique index that joins to the parent statement status.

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
- `ISSUED`: The statement is generated and all statement items become
  immutable. This issuance changes each included commission record from
  `OUTSTANDING` to `STATEMENTED`.
- `PAID`: The source invoice and all linked commission liabilities have received
  full confirmed payment through the linked invoice.
- `OVERDUE`: The issued statement remains unpaid and an approved due-date or
  overdue rule applies. Exact due date and threshold remain unresolved.
- `CLOSED`: The statement is fully settled or administratively closed under an
  approved policy that does not erase outstanding liability. CLOSED statements
  are immutable billing records.
  Administrative closure must not waive or erase an outstanding liability.

Permitted statement transitions:

- `DRAFT -> ISSUED` when the statement is issued and its items become immutable.
- `ISSUED -> OVERDUE` only when an approved due-date or overdue rule applies
  and the statement remains unpaid.
- `ISSUED -> PAID` after full confirmed payment is reconciled to the linked
  invoice or approved monthly-balance settlement with no invoice.
- `OVERDUE -> PAID` after full confirmed settlement.
- `PAID -> CLOSED` only through an authorized administrative process or
  approved policy. A CLOSED statement is immutable.
- A DRAFT statement must not become PAID and must not be used as a settlement
  target. If monthly-balance settlement occurs where no invoice exists, DRAFT
  statement history must remain DRAFT or be cancelled/closed under an approved
  draft-process policy; it must not become a misleading paid billing record.
- Administrative closure is not a waiver, cancellation or liability-removal
  mechanism unless a separate Founder-approved policy explicitly authorizes it.
- CLOSED statements must represent fully settled liabilities. Until a separate
  Founder-approved policy exists, an unpaid statement must not be closed merely by
  administrative action. A CLOSED statement may exist only after full confirmed
  settlement or under a separately approved closure policy.
- No statement may become PAID by payment status `PENDING_CONFIRMATION`,
  `DISPUTED`, or `UNDER_INVESTIGATION`.

The statement and invoice statuses are complementary: an issued statement
becomes the source for one issued invoice, and invoice payment is reflected
back in statement and monthly summary reconciliation. The statement does not
become PAID until full confirmed payment reaches the linked invoice or other
approved full settlement target.

An issued statement may exist without an invoice. In that case, monthly-balance
settlement is permitted only if no invoice exists for the monthly summary.
Full confirmed settlement then:

- becomes the settlement of the monthly summary;
- changes the issued statement to PAID if it represents the same liability;
- changes assigned eligible commission records to PAID;
- does not create an invoice or duplicate the liability.

If an invoice is later created for an existing issued statement, it must be
created only from that statement's immutable issued items and must not create
another collectible liability.

#### `commission_invoices`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Commission invoice |
| `provider_profile_id` | `UUID` | FK `provider_profiles.id` | NOT NULL | None | Provider billed |
| `statement_id` | `UUID` | FK `commission_statements.id` | Unique | NOT NULL | Source statement |
| `invoice_reference` | `TEXT` | Unique | NOT NULL | None | Invoice reference |
| `total_amount` | `NUMERIC(14,2)` |  | NOT NULL | `0.00` | Invoice amount |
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
  Cancellation requires a separately approved policy and must preserve the
  historical liability record without automatic reallocation or reissue.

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

### Monthly summary status lifecycle

`provider_monthly_commissions.status` uses
`monthly_commission_status_enum`:

- `OPEN`: The summary exists with eligible commission but no issued invoice
  and a positive outstanding balance.
- `INVOICED`: An issued invoice exists for the monthly summary and its
  outstanding liability is represented by that invoice.
- `PAID`: The full liability has been confirmed paid through the issued
  invoice or, only when no invoice exists, the monthly-balance allocation.
- `OVERDUE`: The summary remains unpaid and its due date or approved
  overdue threshold has been reached. Exact due date and threshold remain
  Founder decisions.
- `CLOSED`: The summary is fully paid or closed under a later separately
  approved policy that does not erase unpaid liability. CLOSED records are immutable billing records and
  cannot accept new payment allocations.

Permitted operational transitions:

- `OPEN -> INVOICED` when an invoice is created and issued for the summary.
- `OPEN -> PAID` only for a full confirmed monthly-balance payment when no
  invoice exists.
- `INVOICED -> PAID` only after full confirmation of the invoice.
- `OPEN/INVOICED -> OVERDUE` only when an approved scheduled process applies
  an approved due-date policy and a positive outstanding balance remains.
- `OVERDUE -> PAID` only after full confirmed payment.
- `PAID -> CLOSED` only through an authorized staff process or a later
  approved policy. The exact closure policy is unresolved. OVERDUE,
  INVOICED, and OPEN summaries must not be closed solely to remove liability.
- Until a separate closure policy is approved, an unpaid monthly summary must
  remain OPEN, INVOICED or OVERDUE rather than becoming CLOSED. Administrative
  closure must not silently remove outstanding commission liability.

Scheduled processes may derive OVERDUE and update denormalized status, but
must not confirm payment. Staff-authorized transitions require audited actor
and reason data. CLOSED summaries are immutable; later corrections require a
separate approved process rather than silent status changes.

Invoice lifecycle and cancellation:

- `ISSUED` remains the authoritative collectible liability until it is paid,
  or cancelled. Partial payment is not supported in the MVP.
- A cancelled invoice remains a historical liability record and must not be
  silently converted into a monthly-balance payment target.
- Reissue or replacement of a cancelled invoice requires a separately approved
  process. No automatic cancellation/reissue transition is assumed.
- While cancellation/reissue is unresolved, monthly-summary allocation is
  prohibited for the same provider and period whenever the cancelled invoice
  still exists. The cancelled invoice and a monthly-balance allocation must
  never become independently collectible representations.
- Cancellation must be transactionally validated and audited. Existing
  commission records and statement items remain historical unless a separate
  approved adjustment process changes eligibility or status.

#### `commission_invoice_items`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Invoice line |
| `invoice_id` | `UUID` | FK `commission_invoices.id` | NOT NULL | None | Parent invoice |
| `commission_record_id` | `UUID` | FK `commission_records.id` | NOT NULL | None | Included commission |
| `line_amount` | `NUMERIC(12,2)` |  | NOT NULL | None | Invoice line amount |
| `created_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Creation time |

Each `(invoice_id, commission_record_id)` pair is unique. Preventing a
commission record from appearing in more than one issued invoice requires
transaction-level locking and a database trigger or equivalent procedural
check; a local partial unique index cannot evaluate the parent invoice status
cross-table. Invoice creation copies only issued statement items and must not
recalculate the original commission amount.
The source integrity rule is:

- Every `commission_invoice_item.commission_record_id` must exist in
  `commission_statement_items` under the invoice's source statement.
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

The payment status change alone must not confirm payment. Confirmation requires
the transaction-level amount, invoice, staff, timestamp and audit validations.

`MONTHLY_BALANCE` allocation is restricted to a summary that has no issued
invoice. It must not be used for a summary while a valid invoice exists.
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

This is a provider-stated commission payment record, not a banking or gateway
transaction. Partial payments and overpayments are not assumed; if confirmed
by Founder policy, allocation fields must be adjusted in a later approved
revision. Duplicate recording is prevented by the optional idempotency key and
provider/target/payment-reference uniqueness where payment references are used.

Payment confirmation audit:

- When `status = CONFIRMED`, `confirmed_by_account_id` and
  `wefix_confirmed_at` are required.
- `confirmed_by_account_id` must reference an authorized staff account; it
  must not be the paying provider or the provider account associated with the
  `provider_profile_id`.
- Provider self-confirmation is prohibited. Staff role and provider ownership
  must be enforced transactionally or by a database trigger.
- On confirmation reversal or transition to disputed/investigation/resolution,
  preserve `confirmed_by_account_id` and `wefix_confirmed_at` as immutable
  confirmation-history values. Append the reversal/dispute event to audit
  history instead of silently clearing them.

Allocation duplicate protection:

- The same real-world provider payment must not be represented once as an
  invoice allocation and again as a monthly-balance allocation. When a payment
  reference is supplied, references must be unique within the provider and
  across both allocation targets through transaction validation or a provider-
  level alternate duplicate key.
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
| `visibility_status` | `rating_visibility_status_enum` |  | NOT NULL | `HIDDEN` | Hidden or published |
| `submitted_at` | `TIMESTAMPTZ` |  | NOT NULL | `now()` | Submission time |

The rating schema intentionally preserves both rating-only and potential
written-review revisions. The Founder decision conflict is unresolved:

- The PRD currently describes customer ratings and written reviews.
- Later provider-flow founder decisions describe rating-only feedback.

The schema may support a future optional review text column or separate review
table without redesigning booking/rating ownership. Until the conflict is
resolved, no written-review requirement should be silently implemented or
removed.

#### `rating_edit_history`

| Column | PostgreSQL type | Key | Nullability | Default | Description |
|---|---|---|---|---|---|
| `id` | `UUID` | PK | NOT NULL | `gen_random_uuid()` | Edit event |
| `rating_id` | `UUID` | FK `ratings.id` | NOT NULL | None | Rating edited |
| `previous_score` | `SMALLINT` |  | NOT NULL | None | Prior score |
| `new_score` | `SMALLINT` |  | NOT NULL | None | New score |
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

- `accounts(auth_user_id)`, unique.
- `customer_profiles(account_id)`, unique.
- `provider_profiles(account_id)`, unique.
- `provider_profiles(verification_status, profile_readiness, availability_status)`.
- `provider_verification_applications(provider_profile_id, status)`.
- `services(category_id, is_active)`.
- `provider_services(provider_profile_id, service_id, status)`.
- `provider_service_areas(provider_profile_id, pilot_area_id, status)`.
- `addresses(account_id, is_deleted)`.
- `addresses(pilot_area_id)`.
- `quotation_requests(customer_account_id, status, created_at)`.
- `quotation_request_providers(quotation_request_id, provider_profile_id)`, unique.
- `quotation_request_providers(provider_profile_id, response_status)`.
- `address_snapshots(source_address_id)`.
- `provider_verification_documents(application_id, document_type)`.
- `provider_verification_documents(storage_file_id)`.
- `quotations(quotation_request_id, provider_profile_id, status)`.
- `quotation_versions(quotation_id, version_number)`, unique.
- `quotation_versions(valid_until)`.
- `quotation_selections(quotation_request_id)`, unique.
- `quotation_selections(quotation_id)`.
- `quotation_selections(quotation_version_id)`.
- `quotation_selections(quotation_request_id, quotation_id, quotation_version_id)`.
- `bookings(customer_account_id, status, created_at)`.
- `bookings(provider_profile_id, status, scheduled_start_at)`.
- `bookings(address_snapshot_id)`.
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
- `commission_records(provider_profile_id, status, created_at)`.
- `commission_status_history(commission_record_id, created_at)`.
- `provider_monthly_commissions(provider_profile_id, period_start, period_end)`, unique.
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
- `provider_commission_payments(invoice_id, payment_reference)`, unique partial index where reference is non-null.
- `provider_commission_payments(monthly_summary_id, payment_reference)`, unique partial index where reference is non-null.
- `provider_commission_payments(provider_profile_id, payment_reference)`, recommended provider-wide duplicate review index where reference is non-null.
- `ratings(booking_id, rater_account_id)`, unique.
- `chat_threads(booking_id)`, `chat_threads(quotation_request_id)`.
- `chat_messages(thread_id, sent_at)`.
- `chat_message_reports(status, created_at)`.
- `voice_call_records(booking_id, started_at)`.
- `complaints(status, severity, created_at)`.
- `complaint_assignments(complaint_id, assignee_account_id)`.
- `notifications(recipient_account_id, read_at, created_at)`.
- `notification_outbox(status, next_attempt_at)`.
- `notification_outbox(notification_id)`.
- `push_device_tokens(account_id, device_id)`, unique.
- `push_device_tokens(account_id, is_enabled)`.
- `storage_files(owner_entity_type, owner_entity_id)`.
- `storage_files(owner_account_id, file_category)`.
- `audit_logs(target_entity_type, target_entity_id, created_at)`.
- `audit_logs(actor_account_id, created_at)`.

## 8. Unique Constraints and Check Constraints

### Unique constraints

- `accounts.auth_user_id`.
- One customer profile and one provider profile per account.
- Only one active `account_roles` row per account and role; a revoked row may
  be retained and reassigned as a new row.
- One selected quotation per quotation request.
- One row in `quotations` per provider per quotation request.
- One provider response row per provider per quotation request.
- Incrementing quote versions are unique within each quotation.
- One direct payment record per booking.
- At most one commission record per booking.
- Commission records are assigned to at most one monthly summary.
- Each provider has at most one monthly summary and one primary statement per
  period.
- One active commission rate may apply at a time; historical
  `commission_records.rate_percentage_snapshot` is immutable.
- Commission rate effective periods must not overlap for active applicable
  rates.
- Each commission statement item includes a commission once per statement.
- Each invoice includes a commission once per invoice.
- One invoice per commission statement.
- One booking per quotation selection through a unique partial index on
  `bookings.quotation_selection_id`.
- One job completion submission number per booking.
- One rating per rater per booking.
- One push token registration per account and device identifier; token renewal
  updates the existing row or creates a new audited registration.
- Unique stable outbox event key.

### Check constraints

- `ratings.score BETWEEN 1 AND 5`.
- `provider_availability_windows.weekday BETWEEN 1 AND 7`.
- `provider_availability_windows.start_time < end_time`.
- `provider_unavailable_dates.start_at < end_at`.
- `storage_files.size_bytes >= 0`.
- `commission_statement_items.line_status = EXCLUDED or CANCELLED_DRAFT`
  requires `excluded_at`, `excluded_by_account_id` and an exclusion reason.
- `commission_statement_items.line_status = INCLUDED` requires no exclusion
  metadata.
- `job evidence and voice call GPS coordinates` must be within valid ranges.
- `direct_payment_records.amount IS NULL OR amount >= 0`.
- `commission_rates.rate_percentage >= 0`.
- `commission_rates.effective_to IS NULL OR
  effective_to >= effective_from`.
- `commission_records.eligible_amount >= 0`.
- `commission_records.commission_amount >= 0`.
- `commission_records.commission_amount` equals
  `eligible_amount * rate_percentage_snapshot / 100` at generation time.
- `commission_records.commission_amount` must be the two-decimal rounded
  result of the calculation above.
- `commission_statement_items.commission_amount_snapshot` must equal the
  source `commission_records.commission_amount`.
- `commission_invoice_items.line_amount` must equal the matching source issued
  statement item `commission_amount_snapshot`.
- `commission_statements.total_commission_amount` must equal the sum of its
  issued statement item amounts.
- `commission_invoices.total_amount` must equal the sum of its invoice item
  line amounts.
- `provider_monthly_commissions.period_end >= period_start`.
- `provider_monthly_commissions.total_commission_amount`,
  `paid_amount`, and `outstanding_amount` are non-negative.
- `provider_commission_payments.amount > 0`.
- Provider commission payment amount must equal the full outstanding invoice
  amount or full outstanding monthly summary balance, according to allocation
  type. Lower and higher amounts must not be confirmable.
- Invoice allocations require the invoice status to be `ISSUED` or `OVERDUE`
  and the invoice
  to have no existing confirmed or authoritative duplicate payment allocation.
- Monthly-balance allocations require a positive outstanding balance and no
  issued invoice for the same provider monthly summary.
- `provider_commission_payments.status = CONFIRMED` requires
  `confirmed_by_account_id IS NOT NULL` and
  `wefix_confirmed_at IS NOT NULL`.
- Provider commission payment allocation requires exactly one target:
  `(invoice_id IS NOT NULL) XOR (monthly_summary_id IS NOT NULL)`.
- Duplicate payment submission is prevented by:
  - unique `idempotency_key` when supplied;
  - allocation-target plus payment-reference uniqueness when supplied;
  - transaction-level reuse of an existing submitted or confirmed payment
    record for the same idempotency key or reference.
- These controls prevent duplicate requests and duplicate representations within
  WeFix Home. They do not prove whether a real-world bank transfer or provider
  payment was unique.
- An absent payment reference is supported; duplicate request detection then
  depends on idempotency key, explicit allocation context and approved manual
  review. The schema must not infer duplicate real-world payment solely because
  no reference exists.
- Invoice payments must use `allocation_type = INVOICE`.
- Monthly-balance payments must use
  `allocation_type = MONTHLY_BALANCE`.
- `quotation_versions.price_amount >= 0`.
- `provider_services.listed_price IS NULL OR listed_price >= 0`.
- `bookings.scheduled_end_at IS NULL OR scheduled_start_at IS NOT NULL AND
  scheduled_end_at > scheduled_start_at`.
- `chat_threads` must set exactly one of booking or quotation request.
- `chat_threads.booking_id` is unique where non-null.
- `chat_threads.quotation_request_id` is unique where non-null.
- `chat_threads` must fail validation when both or neither parent reference is set.
- `job_evidence.job_completion_id` and `job_evidence.rectification_event_id`
  must not both identify the same evidence as its purpose owner.
- `job_evidence.booking_id` must correspond to the booking referenced by the
  selected completion or rectification event.
- `bookings.quotation_selection_id` is unique where non-null.
- `bookings.source_type = QUOTATION` requires `quotation_selection_id`;
  `source_type = INSTANT_BOOKING` requires it to be null.
- Quotation-originated booking customer, provider and service values must match
  the selected quotation/request; proposed implementation is a transaction-
  level composite validation or application-triggered invariant.
- `quotation_request_providers.quotation_id`, if set, must belong to the same
  quotation request and provider profile.
- `quotations.current_version_id`, if set, must belong to the corresponding
  quotation.
- `quotation_selections.quotation_id` must belong to
  `quotation_selections.quotation_request_id`.
- `quotation_selections.quotation_version_id` must belong to the selected
  `quotation_id`.
- `job_completions.submission_number >= 1`.
- `storage_files.deleted_at` does not hide a preservation hold:
  `NOT (preservation_hold AND deleted_at IS NOT NULL)`.
- Job evidence must link to its booking and exactly one purpose owner for
  completion or rectification evidence where required.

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
  `PROVIDER_COMPETENCY`, `JOB_EVIDENCE`, `CHAT_IMAGE`, `COMPLAINT_EVIDENCE`.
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

An eligible completed job creates one `commission_records` row for the booking.
The unique `booking_id` constraint prevents duplicate commission generation.
The record preserves the 2% rate snapshot and eligible amount used for
calculation.

Monthly provider summaries aggregate the approved commission records assigned
to one provider and calendar month. Statements group each provider summary into
auditable line items. An invoice references exactly one statement and is created
from immutable invoice lines. Provider commission payments may reference an
invoice or monthly summary and are confirmed independently of job/payment status.

Outstanding balance is calculated from generated commission minus confirmed
provider commission payments. It is also stored in
`provider_monthly_commissions` as a denormalized operational summary, while
statement/invoice history remains the audit source. Overdue status is derived
from approved due dates and unresolved balances; no financial penalty is
assumed.

Financial reconciliation requirements:

- `provider_monthly_commissions.total_eligible_amount` must equal the sum of
  eligible booking amounts represented by commission records assigned to that
  provider and period.
- `provider_monthly_commissions.total_commission_amount` must equal the sum of
  assigned commission record amounts.
- `provider_monthly_commissions.total_eligible_amount` must equal the sum of
  `eligible_amount` values on the same assigned commission records.
- `commission_statements.total_commission_amount` must equal the sum of
  commission statement item amounts.
- `commission_invoices.total_amount` must equal the sum of commission invoice
  item amounts.
- Only provider payments with status `CONFIRMED` reduce paid/outstanding totals.
  `PENDING_CONFIRMATION`, `DISPUTED`, `UNDER_INVESTIGATION`, and `RESOLVED`
  without confirmed status do not reduce the outstanding balance unless an
  explicit approved resolution policy says otherwise.
- For an invoice-target payment, add confirmed amount once to the invoice
  paid/outstanding reconciliation and to the linked monthly summary
  `paid_amount/outstanding_amount`.
- Do not add the same confirmed payment again from a monthly-summary target
  when an invoice exists; invoice allocation is authoritative.
- A monthly-balance target is supported only when no invoice exists for that
  monthly summary. Confirmed payments allocated there reduce only the monthly
  summary balance.
- Denormalized totals must be recalculated or adjusted transactionally with the
  source line/commission/payment record. Audit history must remain in
  `commission_status_history`, `audit_logs`, and the relevant direct-payment,
  provider-payment and line creation records.
- Full-payment reconciliation must be implemented transactionally:
  1. Lock the payment and its allocation target.
  2. Verify provider ownership and that no conflicting allocation exists.
  3. Verify no other confirmed or pending duplicate allocation represents the
     same payment/reference.
  4. Confirm the payment only when the authorized staff actor and timestamp
     conditions are satisfied.
  5. Update the relevant invoice or monthly summary and all included eligible
     commission records consistently.
  6. Append status, payment and audit history within the same transaction.

Commission eligibility is unresolved for cancellations, disputes, incomplete
jobs and rectification. Until Founder approval:

- Cancellation or no-show must not automatically generate commission.
- Incomplete jobs must not generate commission.
- Rectification/dispute cases must remain under review.
- Customer direct payment confirmation must not independently create a
  commission or change commission status.
- Reversal, deduction or waiver of an existing commission requires an
  explicit approved policy and a commission status history reason.

### Commission and payment status transitions

The status records are independent:

- Assignment to a monthly summary does not change the commission record's
  underlying status. It remains eligible and outstanding until the billing
  workflow changes it.
- Inclusion in an issued statement changes the commission record from
  `OUTSTANDING` to `STATEMENTED` and appends `commission_status_history`.
- Inclusion in an issued statement changes commission_records to `STATEMENTED`.
  This is the consistent definition: `commission_records.status = STATEMENTED`
  is set when the commission statement is issued, not earlier at draft and not
  later at invoice creation.
- The commission statement status is `ISSUED` when the statement is issued.
- The commission invoice status is `ISSUED` when it is created/issued from
  that statement. It is not necessary to change commission_records again.
- A provider payment in `PENDING_CONFIRMATION` leaves commission and invoice
  status unchanged and reduces no outstanding balance.
- `DISPUTED` or `UNDER_INVESTIGATION` on a provider payment leaves
  commission/invoice status unchanged unless an approved dispute policy is
  introduced. It does not reduce the outstanding balance.
- `CONFIRMED` provider payment changes each included commission record to `PAID`.
  Partial payments are not supported, so there is no partial commission
  status in the MVP.
- A confirmed invoice/summary payment updates the monthly summary and invoice
  reconciliation totals once, and appends the provider payment status/history
  and audit records.
- For a full confirmed payment against an invoice, the affected commission
  records in that invoice must become `PAID` because the current approved
  model does not support partial commission payments.
- For a full confirmed payment against a monthly summary with no invoice,
  every eligible commission record assigned to that summary must become `PAID`.
- A payment must not mark any commission record outside the selected invoice
  or monthly summary as paid.
- A `PENDING_CONFIRMATION` payment must not change any commission record status
  or paid/outstanding reconciliation totals.
- `RESOLVED` provider payment status does not itself confirm payment. It may
  preserve, dispute or confirm a resolution only through an explicit prior
  confirmed state or approved outcome; it must not reduce a balance unless
  status is confirmed.
- Dispute, investigation or resolution must not be inferred from customer
  direct-payment status or booking status. They are independent.

### Cross-entity full-payment reconciliation matrix

All reconciliation changes in one of the following scenarios must occur in a
single database transaction. No client-only status change is sufficient.

| Allocation | Payment confirmation requirement | Invoice | Statement | Monthly summary | Commission records |
|---|---|---|---|---|---|
| Invoice | Amount equals full outstanding invoice; invoice is ISSUED or OVERDUE and unpaid | Change ISSUED/OVERDUE to PAID | Change ISSUED/OVERDUE to PAID | Change INVOICED to PAID and update confirmed paid/outstanding once | Only invoice item records become PAID |
| Monthly summary with no invoice | Amount equals full monthly outstanding balance; no issued invoice exists | No invoice row is changed | Linked statement, if present, becomes PAID | Change OPEN/OVERDUE to PAID and update paid/outstanding once | Only eligible records assigned to that summary become PAID |
| PENDING_CONFIRMATION | No confirmation | No change | No change | No change | No change |
| DISPUTED or UNDER_INVESTIGATION | No confirmation | No change | No change | No change | No change |

For monthly-balance settlement with a linked DRAFT statement:

- No invoice is created.
- The DRAFT statement must remain DRAFT or follow a documented draft
  cancellation/closure process approved separately.
- The DRAFT statement must never become PAID.
- The monthly summary and eligible assigned commission records may settle
  only through the confirmed monthly-balance transaction.

Atomicity and concurrency requirements:

- Statement issuance and monthly-balance settlement must lock the affected
  monthly summary, commission records and draft/issued statement rows.
- Settlement and issuance must run in one transaction, and duplicate payment
  confirmation must be prevented by idempotency-key and allocation/reference
  uniqueness controls.
- Statement issuance must lock each source commission record and reject stale
  or already-paid items before changing any status or appending billing lines.
- Concurrent settlement must win only once; a second transaction must observe
  the settled status and fail or return the existing reconciliation result.
- A paid commission record must never be billed again in a later statement,
  invoice or summary allocation.

For invoice settlement, the confirmed payment must also update the linked
monthly summary once. The monthly summary must not be updated again through a
separate monthly-balance allocation. For monthly-balance settlement, no invoice
may exist at confirmation. Reconciliation must lock allocation rows and prevent
concurrent duplicate confirmation. Unrelated records must not change.

Commission record source validation:

- Invoice settlement may change only commission records that appear in the
  invoice item list and whose source statement item belongs to the invoice's
  source commission statement.
- The provider owner of every affected commission record must match the
  provider in the invoice and monthly summary.
- A record with `DISPUTED`, `ADJUSTED`, or any unresolved/non-standard status
  must not be silently overwritten. Only an explicit approved adjustment
  policy may change such a record.
- Monthly-balance settlement may change only eligible commission records
  assigned to the selected monthly summary and matching its provider and period.
- PENDING_CONFIRMATION, DISPUTED and UNDER_INVESTIGATION payments must not
  trigger reconciliation or change any commission/status/balance row.

Allowed source statuses:

- Statement issuance:
  - Only `OUTSTANDING` commission records may be included.
  - A record that is already `STATEMENTED`, `PAID`, `DISPUTED`, `ADJUSTED`,
    reversed or otherwise ineligible must be rejected or excluded through an
    audited draft cleanup path.
- Invoice settlement:
  - Only `STATEMENTED` records in the selected invoice and source statement
    may become `PAID`.
  - A disputed, adjusted, reversed or otherwise non-payable record must cause
    safe transaction failure or a documented non-billing exception.
- Monthly-balance settlement:
  - Only eligible `OUTSTANDING` or `STATEMENTED` records assigned to the
    selected monthly summary may become `PAID`.
  - `PAID`, `DISPUTED`, `ADJUSTED`, reversed or otherwise ineligible records
    must not be changed.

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
Sensitive case access is role and case-based. Refund arrangements are recorded
only as direct-party resolution records; the platform does not transfer funds.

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

## 21. Storage Metadata for Uploaded Documents and Images

`storage_files` records the Supabase bucket, object path, owner, category,
MIME type, size, access level and preservation hold. The backend authorizes
the upload, the application uploads directly, and the backend then records
verified metadata. Private verification and evidence files require signed access
and restricted policies.

## 22. Data Ownership and Conceptual RLS

Conceptual access boundaries:

- Customers: own profile, addresses, own quotation requests, own bookings,
  own party-visible chat and own complaints/ratings.
- Providers: own provider profile, verification submissions, services,
  coverage, availability and associated eligible requests/bookings.
- Super Admin: platform-wide approved operational access.
- Admin: role-controlled operational access.
- Customer Support: permitted customer/account access.
- Verification Officer: assigned verification records.
- Complaint Officer: assigned complaint and permitted evidence access.
- Operations Officer: operational booking and area records.

RLS must fail closed and must not trust `account_id`, `provider_profile_id`,
`booking_id`, `role`, or `owner_account_id` supplied solely by a client.
The backend must enforce the same authorization rules. Supabase service-role
credentials are server-only and must not reach a client.

## 23. Data Privacy and Retention

Identity documents, business verification documents, addresses, precise GPS,
chat content, job evidence and complaint evidence are sensitive.

Retention periods, deletion timelines, account-deletion exceptions and legal
holds are not approved numerically. They remain unresolved pending privacy,
legal and technical review. No row or file should be silently deleted while a
preservation hold or unresolved complaint/audit requirement exists.

## 24. Mermaid Entity Relationship Diagram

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
2. Final permission matrix and staff role assignment rules.
3. Exact accepted booking-status transition table.
4. Exact accepted quotation revision and quote-expiry time rules.
5. Rating-only provider/customer rules versus existing PRD written-review
   requirements must be reconciled in the product baseline.
6. Exact rectification status and 14-day confirmation representation.
7. Exact no-show route and call-record retention requirements.
8. Direct payment record confirmation/dispute fields and resolution evidence.
9. Chat retention, deletion and admin access history.
10. Storage bucket layout and private/public access policies.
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
21. Whether platform commission, refunds or reversals are handled as automatic or manual.
22. Whether payment dispute resolution evidence belongs only to complaints or
    requires additional direct-payment evidence ownership.
23. The exact approved eligibility condition for commission generation.
24. Commission treatment for cancellations, no-shows, incomplete jobs,
    rectification and disputes.
25. Monthly commission due date and overdue threshold.
26. Whether adjustments, waivers or reversals require separate approval.
27. Whether provider commission payment evidence has additional document fields.
28. Whether partial or split customer/provider direct payments are supported.
29. Whether invoice cancellation is permitted and whether replacement/reissue
    is required.
30. Whether invoice cancellation permits monthly-balance allocation or
    requires an approved replacement liability.
31. Whether provider commission may support partial or split payment allocations.
32. Whether ROUND_HALF_UP is approved as the commission rounding standard.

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
- [ ] Storage metadata is not recorded until upload is confirmed.
- [ ] Notifications persist independently from FCM delivery.
- [ ] Outbox delivery is idempotent and retryable.
- [ ] RLS and backend authorization cannot trust client-supplied ownership.
- [ ] Service-role credentials are server-only.
- [ ] Account role revocation preserves history and permits reassignment.
- [ ] Push-device uniqueness uses an account and stable device identifier.
- [ ] Job completion submissions preserve history and rectification remains separate.
- [ ] Commission records are unique per eligible booking.
- [ ] Commission rates are snapshotted and historical records remain unchanged.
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
- [ ] Invoice items originate only from the source statement's issued items.
- [ ] Invoice amount equals invoice item sum.
- [ ] Commission records cannot appear in multiple issued statements or invoices.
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
- [ ] Commission records become STATEMENTED when statement is issued.
- [ ] DRAFT statements remain DRAFT and are never marked PAID by monthly-balance settlement.
- [ ] CANCELLED_DRAFT is line-level and does not cancel the underlying commission or parent statement.
- [ ] Paid DRAFT statement items are excluded or preserved through an auditable cleanup path before later issue.
- [ ] DRAFT statement items are revalidated transactionally before ISSUED; paid or ineligible items are excluded or handled without billing.
- [ ] DRAFT exclusion/reinstatement/cancellation changes are append-audited.
- [ ] ISSUED statement items cannot be modified or deleted.
- [ ] Statement issuance locks source commission records and prevents paid duplicate billing.
- [ ] Invoice settlement changes only eligible STATEMENTED source records.
- [ ] Monthly-balance settlement changes only eligible assigned summary records.
- [ ] Statement lifecycle permits DRAFT, ISSUED, OVERDUE, PAID and CLOSED transitions only.
- [ ] Invoice lifecycle permits ISSUED, OVERDUE, PAID and separately approved cancellation transitions.
- [ ] ISSUED or OVERDUE invoices accept only full confirmed payment.
- [ ] Commission effective periods do not overlap.
- [ ] Commission calculations use documented two-decimal rounding.
- [ ] ROUND_HALF_UP is either approved or subject to an explicit unresolved decision.
- [ ] Cancelled invoices remain historical and cannot unlock duplicate monthly-balance allocation.
- [ ] Commission status transitions remain independent of booking/direct-payment status.
- [ ] Confirmed invoice payment reconciles invoice, statement, monthly summary and included commission records atomically.
- [ ] Confirmed monthly-balance payment reconciles only the summary and assigned commission records.
- [ ] Unpaid statements remain liable and cannot be CLOSED without authorized paid/approved closure conditions.
- [ ] Administrative closure does not waive or erase outstanding commission liability.
- [ ] Unpaid monthly summaries remain OPEN, INVOICED or OVERDUE and cannot be silently CLOSED.
- [ ] CLOSED statements and summaries never erase or waive outstanding liability.
- [ ] Confirmed provider payments require confirming staff and confirmation timestamp.
- [ ] Provider confirmation reversal fields are preserved in audit history.
- [ ] Reversal/adjustment actions preserve original commission amounts and audit history.
- [ ] Provider payments have exactly one allocation target and matching provider.
- [ ] Idempotency/reference duplicate controls are distinguishable from real-world payment detection.
- [ ] Outstanding and overdue balances are derived and auditable.
- [ ] Audit records cover role, verification, state and sensitive access changes.
- [ ] Retention, deletion and legal holds are approved before implementation.