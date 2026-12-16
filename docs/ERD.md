# WeFix Home — Database Relationships & ERD

## Document Control

| Field | Value |
|---|---|
| Version | v1.0 |
| Status | Draft — derived from the Draft Database Schema; not an implementation record |
| Source of truth | [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) v1.29 |
| Scope | 63 application tables, their documented keys, constraints, and relationship flows |

This deliverable is derived from the actual v1.29 schema data dictionary and
relationship sections. The schema remains authoritative if a diagram or
summary here conflicts with it. The diagrams document a proposed design only;
they do not claim that PostgreSQL, Supabase, constraints, triggers, RLS or
policies have been deployed or tested.

## 1. Complete Application Table Inventory

`Parents` are the tables referenced by the row's FK columns. `Children` are
tables that directly reference the row's table; exact columns, optionality and
enforcement are in Section 2. Composite primary keys are shown in full.

| # | Table | Primary key | Parents | Children | Main purpose |
|---:|---|---|---|---|---|
| 1 | `accounts` | `id` | `accounts` (optional support assignee) | `account_roles`, `role_assignment_history`, `customer_profiles`, `provider_profiles`, `registered_business_profiles`, `provider_verification_applications`, `provider_verification_events`, `provider_verification_documents`, `addresses`, `quotation_requests`, `quotation_versions`, `quotation_revision_requests`, `quotation_selections`, `bookings`, `booking_status_history`, `booking_schedule_proposals`, `booking_cancellations`, `booking_no_show_reports`, `job_completions`, `job_evidence`, `rectification_requests`, `rectification_events`, `direct_payment_records`, `payment_status_history`, `commission_rates`, `commission_status_history`, `commission_statement_items`, `provider_commission_payments`, `ratings`, `rating_edit_history`, `chat_threads`, `chat_messages`, `chat_message_reports`, `voice_call_records`, `complaints`, `complaint_assignments`, `complaint_events`, `notifications`, `push_device_tokens`, `storage_files`, `audit_logs` | Application identity and account-level state; `auth_user_id` maps to an external Supabase Auth subject. |
| 2 | `roles` | `id` | — | `role_permissions`, `account_roles`, `role_assignment_history` | Explicit user/staff authorization roles; customer/provider classifications are not staff-role seeds. |
| 3 | `permissions` | `id` | — | `role_permissions` | Stable permission-code definitions. |
| 4 | `role_permissions` | (`role_id`, `permission_id`) | `roles`, `permissions` | — | Many-to-many role/permission mapping. |
| 5 | `account_roles` | `id` | `accounts`, `roles` | — | Active and historically revoked account-role grants. |
| 6 | `role_assignment_history` | `id` | `accounts`, `roles` (previous/new optional) | — | Append-only role assignment and revocation history. |
| 7 | `customer_profiles` | `id` | `accounts` | — | One-to-one customer profile extension. |
| 8 | `provider_profiles` | `id` | `accounts` | `individual_provider_profiles`, `registered_business_profiles`, `provider_verification_applications`, `provider_services`, `provider_service_areas`, `provider_availability_windows`, `provider_unavailable_dates`, `quotation_request_providers`, `quotations`, `bookings`, `commission_records`, `provider_monthly_commissions`, `commission_statements`, `commission_invoices`, `provider_commission_payments`, `chat_threads` | Provider identity, type and operational status. |
| 9 | `individual_provider_profiles` | `provider_profile_id` | `provider_profiles` | — | One-to-one individual-provider subtype. |
| 10 | `registered_business_profiles` | `provider_profile_id` | `provider_profiles`, `accounts` (representative optional) | — | One-to-one registered-business subtype and optional representative. |
| 11 | `provider_verification_applications` | `id` | `provider_profiles`, `accounts` (decision/assignee optional) | `provider_verification_events`, `provider_verification_documents` | Provider verification workflow. |
| 12 | `provider_verification_events` | `id` | `provider_verification_applications`, `accounts` | — | Append-only verification decisions and events. |
| 13 | `provider_verification_documents` | `id` | `provider_verification_applications`, `storage_files`, `accounts` (reviewer optional) | — | Typed links from verification applications to private files. |
| 14 | `service_categories` | `id` | — | `services` | Service-category taxonomy. |
| 15 | `services` | `id` | `service_categories` | `provider_services`, `quotation_requests`, `bookings` | Service catalogue entries. |
| 16 | `provider_services` | (`provider_profile_id`, `service_id`) | `provider_profiles`, `services` | — | Many-to-many provider/service availability and price. |
| 17 | `pilot_areas` | `id` | — | `addresses`, `address_snapshots`, `provider_service_areas` | Supported pilot-area values. |
| 18 | `addresses` | `id` | `accounts`, `pilot_areas` (optional) | `address_snapshots`, `quotation_requests`, `bookings` | Mutable, account-owned service addresses. |
| 19 | `address_snapshots` | `id` | `addresses` (optional source), `pilot_areas` (optional) | `quotation_requests`, `bookings` | Immutable transaction-time address copies. |
| 20 | `provider_service_areas` | (`provider_profile_id`, `pilot_area_id`) | `provider_profiles`, `pilot_areas` | — | Many-to-many provider/pilot-area coverage. |
| 21 | `provider_availability_windows` | `id` | `provider_profiles` | — | Weekly provider availability. |
| 22 | `provider_unavailable_dates` | `id` | `provider_profiles` | — | Provider-specific unavailable intervals. |
| 23 | `quotation_requests` | `id` | `accounts`, `services`, `addresses`, `address_snapshots`, `accounts` (operations assignee optional) | `quotation_request_attachments`, `quotation_request_providers`, `quotations`, `quotation_selections`, `chat_threads`, `complaints` | Customer quotation request and operational routing. |
| 24 | `quotation_request_attachments` | `id` | `quotation_requests`, `storage_files` | — | Private files attached to a quotation request. |
| 25 | `quotation_request_providers` | `id` | `quotation_requests`, `provider_profiles`, `quotations` (optional submitted offer) | — | Eligible/invited provider routing and response state. |
| 26 | `quotations` | `id` | `quotation_requests`, `provider_profiles`, `quotation_versions` (current version optional) | `quotation_request_providers`, `quotation_versions`, `quotation_revision_requests`, `quotation_selections` | Logical provider quotation and current version pointer. |
| 27 | `quotation_versions` | `id` | `quotations`, `accounts` | `quotations`, `quotation_selections` | Immutable versions of provider offers. |
| 28 | `quotation_revision_requests` | `id` | `quotations`, `accounts` | — | Requests to revise a quotation. |
| 29 | `quotation_selections` | `id` | `quotation_requests`, `quotations`, `quotation_versions`, `accounts` | `bookings` | The single selected offer/version for a request. |
| 30 | `bookings` | `id` | `accounts`, `provider_profiles`, `services`, `addresses`, `address_snapshots`, `quotation_selections` (optional), `accounts` (operations assignee optional) | `booking_status_history`, `booking_schedule_proposals`, `booking_cancellations`, `booking_no_show_reports`, `job_completions`, `job_evidence`, `rectification_requests`, `direct_payment_records`, `commission_records`, `ratings`, `chat_threads`, `voice_call_records`, `complaints` | Agreed customer/provider service job. |
| 31 | `booking_status_history` | `id` | `bookings`, `accounts` | — | Append-only booking status history. |
| 32 | `booking_schedule_proposals` | `id` | `bookings`, `accounts` (response actor optional) | — | Booking schedule proposals and responses. |
| 33 | `booking_cancellations` | `id` | `bookings`, `accounts` (actor and responsible party) | — | Cancellation records and responsibility. |
| 34 | `booking_no_show_reports` | `id` | `bookings`, `accounts` (reporter and reported party) | — | No-show reports. |
| 35 | `job_completions` | `id` | `bookings`, `accounts` | `job_evidence` | Completion submissions and confirmation. |
| 36 | `job_evidence` | `id` | `bookings`, `job_completions` (optional), `rectification_events` (optional), `storage_files`, `accounts` | — | Purpose-typed job and rectification evidence. |
| 37 | `rectification_requests` | `id` | `bookings`, `accounts` | `rectification_events` | Rectification request lifecycle. |
| 38 | `rectification_events` | `id` | `rectification_requests`, `accounts` | `job_evidence` | Rectification actions and events. |
| 39 | `direct_payment_records` | `id` | `bookings`, `accounts` | `payment_status_history` | Customer/provider direct-payment record; not a platform gateway transaction. |
| 40 | `payment_status_history` | `id` | `direct_payment_records`, `accounts` | — | Append-only direct-payment status history. |
| 41 | `commission_rates` | `id` | `accounts` (creator and designated Founder approver) | `commission_records` | Versioned and Founder-approved commission rates. |
| 42 | `commission_records` | `id` | `bookings`, `provider_profiles`, `commission_rates`, `provider_monthly_commissions` (summary optional) | `commission_status_history`, `commission_statement_items`, `commission_invoice_items` | Immutable eligible-liability and rate/amount snapshot. |
| 43 | `commission_status_history` | `id` | `commission_records`, `accounts` (actor optional) | — | Append-only commission-status history. |
| 44 | `provider_monthly_commissions` | `id` | `provider_profiles` | `commission_records`, `commission_statements`, `provider_commission_payments` | Provider/monthly-summary liability and balance. |
| 45 | `commission_statements` | `id` | `provider_profiles`, `provider_monthly_commissions` | `commission_statement_items`, `commission_invoices` | Provider monthly statement. |
| 46 | `commission_statement_items` | `id` | `commission_statements`, `commission_records`, `accounts` (excluder optional) | — | Statement-line snapshot and line-only draft state. |
| 47 | `commission_invoices` | `id` | `provider_profiles`, `commission_statements` | `commission_invoice_items`, `provider_commission_payments` | One authoritative invoice per statement. |
| 48 | `commission_invoice_items` | `id` | `commission_invoices`, `commission_records` | — | Invoice line items sourced from included statement items. |
| 49 | `provider_commission_payments` | `id` | `provider_profiles`, `commission_invoices` (optional), `provider_monthly_commissions` (optional), `accounts` (confirmer optional) | — | Provider-to-WeFix Home full-settlement confirmation record. |
| 50 | `ratings` | `id` | `bookings`, `accounts` (rater and rated party) | `rating_edit_history`, `complaints` | Eligible star rating and mandatory written review. |
| 51 | `rating_edit_history` | `id` | `ratings`, `accounts` | — | Append-only review edit/moderation history. |
| 52 | `chat_threads` | `id` | `bookings` (optional), `quotation_requests` (optional), `accounts`, `provider_profiles` | `chat_messages` | One parent-linked customer/provider chat thread. |
| 53 | `chat_messages` | `id` | `chat_threads`, `accounts`, `storage_files` (optional image) | `chat_message_reports` | Thread messages and optional image metadata. |
| 54 | `chat_message_reports` | `id` | `chat_messages`, `accounts` | — | User reports against chat messages. |
| 55 | `voice_call_records` | `id` | `bookings`, `accounts` (initiator and recipient) | — | Booking-linked call metadata. |
| 56 | `complaints` | `id` | `accounts`, `bookings` (optional), `quotation_requests` (optional), `ratings` (optional) | `complaint_assignments`, `complaint_events` | Case with exactly one supported booking/request parent. |
| 57 | `complaint_assignments` | `id` | `complaints`, `accounts` (assignee and assigner) | — | Case assignment and reassignment history. |
| 58 | `complaint_events` | `id` | `complaints`, `accounts`, `storage_files` (optional evidence) | — | Internal investigation events and explicitly customer-visible updates. |
| 59 | `notifications` | `id` | `accounts` | `notification_outbox` | Recipient-owned in-app notifications. |
| 60 | `notification_outbox` | `id` | `notifications` (optional) | — | Delivery attempts; optional notification link for outbox-only events. |
| 61 | `push_device_tokens` | `id` | `accounts` | — | Account-owned push device registrations. |
| 62 | `storage_files` | `id` | `accounts` | `provider_verification_documents`, `quotation_request_attachments`, `job_evidence`, `chat_messages`, `complaint_events` | Private object metadata; polymorphic owner ID is not a foreign key. |
| 63 | `audit_logs` | `id` | `accounts` (actor optional) | — | Append-oriented audit records; polymorphic target ID is not a foreign key. |

`accounts.auth_user_id` references an external Supabase Auth subject by
identity mapping and uniqueness; Supabase Auth is not an application table
and is intentionally not fabricated as an ERD entity.

## 2. Complete Foreign-Key Relationship Register

This register lists all 143 scalar FK columns in the schema data dictionary.
`N:1` means each source row references at most one target row while a target
may be referenced by multiple source rows; `1:0..1` is used only where a
documented unique/PK constraint limits the source-side reference. `NOT NULL`
and `Nullable` are the source-column nullability. `R` means
`ON DELETE RESTRICT`; `SN` means `ON DELETE SET NULL`. `FK` is a native
PostgreSQL foreign key; `PK/FK` means the FK column is also part of a primary
key. Named composite and trigger enforcement is additionally called out in
Section 3.

### Identity, profiles and provider verification

| Source column | Target column | Cardinality | Nullability | Delete | Enforcement |
|---|---|---|---|---|---|
| `accounts.support_assigned_to_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `role_permissions.role_id` | `roles.id` | N:1 | NOT NULL | R | PK/FK |
| `role_permissions.permission_id` | `permissions.id` | N:1 | NOT NULL | R | PK/FK |
| `account_roles.account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `account_roles.role_id` | `roles.id` | N:1 | NOT NULL | R | FK |
| `account_roles.assigned_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `account_roles.revoked_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `role_assignment_history.target_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `role_assignment_history.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `role_assignment_history.previous_role_id` | `roles.id` | N:1 | Nullable | R | FK |
| `role_assignment_history.new_role_id` | `roles.id` | N:1 | Nullable | R | FK |
| `customer_profiles.account_id` | `accounts.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `provider_profiles.account_id` | `accounts.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `individual_provider_profiles.provider_profile_id` | `provider_profiles.id` | 1:0..1 | NOT NULL | R | PK/FK |
| `registered_business_profiles.provider_profile_id` | `provider_profiles.id` | 1:0..1 | NOT NULL | R | PK/FK |
| `registered_business_profiles.representative_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `provider_verification_applications.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `provider_verification_applications.decision_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `provider_verification_applications.assigned_to_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `provider_verification_events.application_id` | `provider_verification_applications.id` | N:1 | NOT NULL | R | FK |
| `provider_verification_events.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `provider_verification_documents.application_id` | `provider_verification_applications.id` | N:1 | NOT NULL | R | FK + named trigger |
| `provider_verification_documents.storage_file_id` | `storage_files.id` | N:1 | NOT NULL | R | FK + named trigger |
| `provider_verification_documents.reviewed_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK + named trigger |

### Services, addresses and provider coverage

| Source column | Target column | Cardinality | Nullability | Delete | Enforcement |
|---|---|---|---|---|---|
| `services.category_id` | `service_categories.id` | N:1 | NOT NULL | R | FK |
| `provider_services.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | PK/FK |
| `provider_services.service_id` | `services.id` | N:1 | NOT NULL | R | PK/FK |
| `addresses.account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `addresses.pilot_area_id` | `pilot_areas.id` | N:1 | Nullable | R | FK |
| `address_snapshots.source_address_id` | `addresses.id` | N:1 | Nullable | SN | FK |
| `address_snapshots.pilot_area_id` | `pilot_areas.id` | N:1 | Nullable | R | FK |
| `provider_service_areas.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | PK/FK |
| `provider_service_areas.pilot_area_id` | `pilot_areas.id` | N:1 | NOT NULL | R | PK/FK |
| `provider_availability_windows.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `provider_unavailable_dates.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |

### Quotations and bookings

| Source column | Target column | Cardinality | Nullability | Delete | Enforcement |
|---|---|---|---|---|---|
| `quotation_requests.customer_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `quotation_requests.service_id` | `services.id` | N:1 | NOT NULL | R | FK |
| `quotation_requests.address_id` | `addresses.id` | N:1 | NOT NULL | R | FK + composite ownership FK |
| `quotation_requests.address_snapshot_id` | `address_snapshots.id` | N:1 | NOT NULL | R | FK + named trigger |
| `quotation_requests.operations_assigned_to_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `quotation_request_attachments.quotation_request_id` | `quotation_requests.id` | N:1 | NOT NULL | R | FK + named trigger |
| `quotation_request_attachments.storage_file_id` | `storage_files.id` | N:1 | NOT NULL | R | FK + named trigger |
| `quotation_request_providers.quotation_request_id` | `quotation_requests.id` | N:1 | NOT NULL | R | FK |
| `quotation_request_providers.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `quotation_request_providers.quotation_id` | `quotations.id` | 1:0..1 | Nullable | R | FK + composite ownership FK/trigger + unique request/provider routing |
| `quotations.quotation_request_id` | `quotation_requests.id` | N:1 | NOT NULL | R | FK |
| `quotations.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `quotations.current_version_id` | `quotation_versions.id` | 1:0..1 | Nullable | R | FK + named trigger |
| `quotation_versions.quotation_id` | `quotations.id` | N:1 | NOT NULL | R | FK |
| `quotation_versions.submitted_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `quotation_revision_requests.quotation_id` | `quotations.id` | N:1 | NOT NULL | R | FK |
| `quotation_revision_requests.requested_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `quotation_selections.quotation_request_id` | `quotation_requests.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `quotation_selections.quotation_id` | `quotations.id` | N:1 | NOT NULL | R | FK + named trigger |
| `quotation_selections.quotation_version_id` | `quotation_versions.id` | N:1 | NOT NULL | R | FK + composite ownership FK/trigger |
| `quotation_selections.selected_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + named trigger |
| `bookings.customer_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `bookings.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK + composite source FK |
| `bookings.service_id` | `services.id` | N:1 | NOT NULL | R | FK |
| `bookings.address_id` | `addresses.id` | N:1 | NOT NULL | R | FK + composite ownership FK |
| `bookings.address_snapshot_id` | `address_snapshots.id` | N:1 | NOT NULL | R | FK + named trigger |
| `bookings.quotation_selection_id` | `quotation_selections.id` | 1:0..1 | Nullable | R | FK + unique partial index + named trigger |
| `bookings.operations_assigned_to_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `booking_status_history.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `booking_status_history.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `booking_schedule_proposals.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `booking_schedule_proposals.proposed_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `booking_schedule_proposals.responded_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `booking_cancellations.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `booking_cancellations.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `booking_cancellations.responsible_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `booking_no_show_reports.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `booking_no_show_reports.reported_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `booking_no_show_reports.reported_party_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |

### Job, payment and commission relationships

| Source column | Target column | Cardinality | Nullability | Delete | Enforcement |
|---|---|---|---|---|---|
| `job_completions.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `job_completions.submitted_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `job_evidence.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK + named trigger |
| `job_evidence.job_completion_id` | `job_completions.id` | N:1 | Nullable | R | FK + named trigger |
| `job_evidence.rectification_event_id` | `rectification_events.id` | N:1 | Nullable | R | FK + named trigger |
| `job_evidence.storage_file_id` | `storage_files.id` | N:1 | NOT NULL | R | FK + named trigger |
| `job_evidence.captured_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `rectification_requests.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `rectification_requests.requested_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `rectification_events.rectification_request_id` | `rectification_requests.id` | N:1 | NOT NULL | R | FK |
| `rectification_events.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `direct_payment_records.booking_id` | `bookings.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `direct_payment_records.recorded_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `payment_status_history.direct_payment_record_id` | `direct_payment_records.id` | N:1 | NOT NULL | R | FK |
| `payment_status_history.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `commission_rates.created_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `commission_rates.founder_approved_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + Founder-identity trigger |
| `commission_records.booking_id` | `bookings.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE/composite ownership FK |
| `commission_records.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK + composite ownership FK |
| `commission_records.commission_rate_id` | `commission_rates.id` | N:1 | NOT NULL | R | FK + composite rate-snapshot FK |
| `commission_records.monthly_summary_id` | `provider_monthly_commissions.id` | N:1 | Nullable | R | FK + named trigger |
| `commission_status_history.commission_record_id` | `commission_records.id` | N:1 | NOT NULL | R | FK |
| `commission_status_history.actor_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `provider_monthly_commissions.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK + provider/period UNIQUE |
| `commission_statements.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `commission_statements.monthly_summary_id` | `provider_monthly_commissions.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `commission_statement_items.statement_id` | `commission_statements.id` | N:1 | NOT NULL | R | FK |
| `commission_statement_items.commission_record_id` | `commission_records.id` | N:1 | NOT NULL | R | FK + source-integrity trigger |
| `commission_statement_items.excluded_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK |
| `commission_invoices.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `commission_invoices.statement_id` | `commission_statements.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE |
| `commission_invoice_items.invoice_id` | `commission_invoices.id` | N:1 | NOT NULL | R | FK |
| `commission_invoice_items.commission_record_id` | `commission_records.id` | N:1 | NOT NULL | R | FK + source-integrity trigger |
| `provider_commission_payments.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK |
| `provider_commission_payments.invoice_id` | `commission_invoices.id` | N:1 | Nullable | R | FK + confirmed-target uniqueness |
| `provider_commission_payments.monthly_summary_id` | `provider_monthly_commissions.id` | N:1 | Nullable | R | FK + confirmed-target uniqueness |
| `provider_commission_payments.confirmed_by_account_id` | `accounts.id` | N:1 | Nullable | R | FK + named payment-confirmation check |

### Reviews, communication, complaints, notifications and files

| Source column | Target column | Cardinality | Nullability | Delete | Enforcement |
|---|---|---|---|---|---|
| `ratings.booking_id` | `bookings.id` | 1:0..1 | NOT NULL | R | FK + UNIQUE booking/rater and eligibility trigger |
| `ratings.rater_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + eligibility trigger |
| `ratings.rated_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + eligibility trigger |
| `rating_edit_history.rating_id` | `ratings.id` | N:1 | NOT NULL | R | FK |
| `rating_edit_history.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `chat_threads.booking_id` | `bookings.id` | 1:0..1 | Nullable | R | FK + unique partial index + participant trigger |
| `chat_threads.quotation_request_id` | `quotation_requests.id` | 1:0..1 | Nullable | R | FK + unique partial index + participant trigger |
| `chat_threads.customer_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + participant trigger |
| `chat_threads.provider_profile_id` | `provider_profiles.id` | N:1 | NOT NULL | R | FK + participant trigger |
| `chat_messages.thread_id` | `chat_threads.id` | N:1 | NOT NULL | R | FK |
| `chat_messages.sender_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `chat_messages.storage_file_id` | `storage_files.id` | N:1 | Nullable | R | FK + named trigger |
| `chat_message_reports.message_id` | `chat_messages.id` | N:1 | NOT NULL | R | FK |
| `chat_message_reports.reported_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `voice_call_records.booking_id` | `bookings.id` | N:1 | NOT NULL | R | FK |
| `voice_call_records.initiator_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `voice_call_records.recipient_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `complaints.submitter_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + parent/participant trigger |
| `complaints.booking_id` | `bookings.id` | N:1 | Nullable | R | FK + parent XOR/trigger |
| `complaints.quotation_request_id` | `quotation_requests.id` | N:1 | Nullable | R | FK + parent XOR/trigger |
| `complaints.reported_rating_id` | `ratings.id` | N:1 | Nullable | R | FK + composite booking FK |
| `complaint_assignments.complaint_id` | `complaints.id` | N:1 | NOT NULL | R | FK |
| `complaint_assignments.assignee_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + assignment authorization |
| `complaint_assignments.assigned_by_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + assignment authorization |
| `complaint_events.complaint_id` | `complaints.id` | N:1 | NOT NULL | R | FK |
| `complaint_events.actor_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `complaint_events.storage_file_id` | `storage_files.id` | N:1 | Nullable | R | FK + named trigger |
| `notifications.recipient_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `notification_outbox.notification_id` | `notifications.id` | N:1 | Nullable | R | FK |
| `push_device_tokens.account_id` | `accounts.id` | N:1 | NOT NULL | R | FK |
| `storage_files.owner_account_id` | `accounts.id` | N:1 | NOT NULL | R | FK + named storage trigger |
| `audit_logs.actor_account_id` | `accounts.id` | N:1 | Nullable | R | FK |

The register counts 143 scalar FK columns. The seven composite FKs and
cross-row constraints below add integrity checks over those relationships;
they do not represent invented application tables.

## 3. Composite Constraints and Non-FK Integrity

The schema documents seven composite foreign-key constraints:

1. `quotation_requests(address_id, customer_account_id)` →
   `addresses(id, account_id)`.
2. `bookings(address_id, customer_account_id)` →
   `addresses(id, account_id)`.
3. `quotation_request_providers(quotation_id, quotation_request_id,
   provider_profile_id)` → `quotations(id, quotation_request_id,
   provider_profile_id)` when `quotation_id` is not null.
4. `quotation_selections(quotation_version_id, quotation_id)` →
   `quotation_versions(id, quotation_id)`.
5. `commission_records(booking_id, provider_profile_id)` →
   `bookings(id, provider_profile_id)`.
6. `commission_records(commission_rate_id, rate_percentage_snapshot,
   rate_effective_from_snapshot)` → `commission_rates(id, rate_percentage,
   effective_from)`.
7. `complaints(reported_rating_id, booking_id)` →
   `ratings(id, booking_id)` when the rating is reported.

The following documented deferred/transactional checks complement FKs;
they are not represented as foreign-key edges:

| Check | Tables/columns | Integrity enforced |
|---|---|---|
| `ct_quotation_selection_integrity` | `quotation_selections`, parent request/quote/version | Quote belongs to the same request; version belongs to the selected quote; selecting actor is the request customer. |
| `ct_booking_selection_integrity` | `bookings`, `quotation_selections` and parent request/quote/version | Selected booking customer/provider/service agree with the selected request and quotation; instant bookings have no selection. |
| `ct_quotation_current_version_integrity` | `quotations.current_version_id` | Current version belongs to the same quotation. |
| `ct_address_snapshot_owner` | `quotation_requests`, `bookings`, `address_snapshots` | Source address matches the record address and belongs to its customer; snapshot is immutable afterward. |
| `ct_provider_subtype_integrity` | `provider_profiles`, provider subtype tables | Exactly one subtype exists and matches `provider_type` at commit. |
| `ct_provider_verification_document_integrity` | verification documents, application, provider and reviewer | Document provider type and reviewer authorization match the parent application. |
| `ct_chat_participants` | `chat_threads`, booking/request routing | Thread participants match the booking parties or eligible quotation-request participants. |
| `ct_rating_customer_eligibility` | `ratings`, booking, completion, no-show and rectification rows | Only an eligible booking customer rates the provider; required completion conditions hold. |
| `ct_complaint_parent_and_submitter` | `complaints`, booking/request participants and rating | Exactly one supported parent; submitter is a participant; reported rating belongs to the same booking. |
| `ct_job_evidence_owner` | `job_evidence`, booking, completion, rectification event | Purpose records belong to the same booking. |
| `ct_storage_parent_integrity` | `storage_files` and typed attachment/evidence links | File category, uploader, parent, typed link and authorization agree before finalization. |
| `ct_commission_source_integrity` | `commission_records`, booking, rate and monthly summary | Provider, final agreed amount, eligibility timestamp/rate snapshot and assigned summary agree. |
| `ct_commission_rate_approval_integrity` | `commission_rates`, accounts and audit | Rate approval is made by the configured authenticated Founder identity and is audited. |
| `ct_commission_statement_item_integrity` | Statement items, statements and commission records | Included line matches provider, period, amount and explicit MYR source currency. |
| `ct_invoice_source_integrity` | Invoice items, invoices, statements and commission records | Every line comes from an included source statement item and matches the amount, currency and ownership chain. |
`storage_files.owner_entity_type/owner_entity_id`,
`notifications.linked_entity_type/linked_entity_id`, and
`audit_logs.target_entity_type/target_entity_id` are polymorphic references,
not FKs. They must be validated by the documented typed-link/transaction
rules; they cannot prevent orphans through a native FK alone. Complaints do
not use a polymorphic parent: booking/request parent columns are guarded by a
row-level XOR check, two FKs and the named participant trigger.
Complaint assignment authorization uses the documented RLS/backend checks;
the schema does not define an additional named assignment trigger.

## 4. Mermaid ER Diagrams

### 4.1 Identity and authorization

**Purpose:** show account identity, profile extensions and six-role
authorization data. Supabase Auth remains an external identity provider;
`accounts.auth_user_id` is a unique mapping, not a local auth table.

**Included tables:** `accounts`, `customer_profiles`,
`provider_profiles`, `individual_provider_profiles`,
`registered_business_profiles`, `roles`, `permissions`, `role_permissions`,
`account_roles`, `role_assignment_history`.

**Important integrity:** account/profile one-to-one uniqueness; subtype
exactly-one deferred check; role-permission many-to-many; active role
revocation preserves history. The `is_founder_approver` flag is an attribute
on `accounts`; no Founder table or identity is invented.

**Relevant schema sections:** §§4.1, 5, 20 and 22.

```mermaid
erDiagram
  accounts ||--o| customer_profiles : profile
  accounts ||--o| provider_profiles : profile
  provider_profiles ||--o| individual_provider_profiles : subtype
  provider_profiles ||--o| registered_business_profiles : subtype
  accounts o|--o{ registered_business_profiles : representative
  accounts ||--o{ account_roles : assigned
  roles ||--o{ account_roles : grants
  accounts ||--o{ role_assignment_history : target
  accounts ||--o{ role_assignment_history : actor
  roles ||--o{ role_assignment_history : previous_or_new
  roles ||--o{ role_permissions : maps
  permissions ||--o{ role_permissions : maps
  accounts o|--o{ accounts : support_assignee
```

### 4.2 Customer, provider, services and pilot areas

**Purpose:** show service catalogue, provider offerings/coverage and saved
versus snapshotted addresses.

**Included tables:** `accounts`, `customer_profiles`, `provider_profiles`,
`individual_provider_profiles`, `registered_business_profiles`,
`service_categories`, `services`, `provider_services`, `pilot_areas`,
`addresses`, `address_snapshots`, `provider_service_areas`,
`provider_availability_windows`, `provider_unavailable_dates`.

**Important integrity:** provider/service and provider/area are many-to-many
through their composite-key tables; transaction addresses are immutable
snapshots; address ownership is checked by composite FK and trigger.

**Relevant schema sections:** §§4.2–4.3, 5–8, 21 and 22.

```mermaid
erDiagram
  service_categories ||--o{ services : categorizes
  provider_profiles ||--o{ provider_services : offers
  services ||--o{ provider_services : offered_by
  provider_profiles ||--o{ provider_service_areas : covers
  pilot_areas ||--o{ provider_service_areas : covered_by
  accounts ||--o{ addresses : owns
  pilot_areas o|--o{ addresses : located_in
  addresses o|--o{ address_snapshots : source_for
  pilot_areas o|--o{ address_snapshots : snapshot_area
  provider_profiles ||--o{ provider_availability_windows : schedules
  provider_profiles ||--o{ provider_unavailable_dates : blocks
  accounts ||--o| customer_profiles : has
  accounts ||--o| provider_profiles : has
  provider_profiles ||--o| individual_provider_profiles : subtype
  provider_profiles ||--o| registered_business_profiles : subtype
```

### 4.3 Provider verification and private files

**Purpose:** show application review history and typed document attachment.

**Included tables:** `accounts`, `provider_profiles`,
`provider_verification_applications`, `provider_verification_events`,
`provider_verification_documents`, `storage_files`.

**Important integrity:** provider type, reviewer scope, uploader, document
category and application must agree; object bytes are protected separately
from metadata by private Storage policies.

**Relevant schema sections:** §§4.3, 5–8, 21 and 22.

```mermaid
erDiagram
  provider_profiles ||--o{ provider_verification_applications : applies
  accounts o|--o{ provider_verification_applications : assigned_or_decided_by
  provider_verification_applications ||--o{ provider_verification_events : history
  accounts ||--o{ provider_verification_events : acts
  provider_verification_applications ||--o{ provider_verification_documents : requires
  accounts o|--o{ provider_verification_documents : reviews
  storage_files ||--o{ provider_verification_documents : stored_as
  accounts ||--o{ storage_files : uploads
```

### 4.4 Quotation, booking and scheduling

**Purpose:** connect customer requests and provider quotations to a booking
and its operational history.

**Included tables:** `accounts`, `services`, `addresses`,
`address_snapshots`, `quotation_requests`, `quotation_request_attachments`,
`quotation_request_providers`, `quotations`, `quotation_versions`,
`quotation_revision_requests`, `quotation_selections`, `provider_profiles`,
`bookings`, `booking_status_history`, `booking_schedule_proposals`,
`booking_cancellations`, `booking_no_show_reports`, `storage_files`.

**Important integrity:** one selection per request; selected quote/version
must belong to the request; provider routing and quotation ownership are
cross-checked; exactly one valid booking source is enforced; address/customer
ownership uses composite FK plus trigger.

**Relevant schema sections:** §§4.4, 5–8, 20–22.

```mermaid
erDiagram
  accounts ||--o{ quotation_requests : requests
  services ||--o{ quotation_requests : requested_service
  addresses ||--o{ quotation_requests : service_address
  address_snapshots ||--o{ quotation_requests : address_at_request
  quotation_requests ||--o{ quotation_request_attachments : attaches
  storage_files ||--o{ quotation_request_attachments : stores
  quotation_requests ||--o{ quotation_request_providers : routes
  provider_profiles ||--o{ quotation_request_providers : eligible_provider
  quotation_requests ||--o{ quotations : receives
  provider_profiles ||--o{ quotations : submits
  quotation_request_providers o|--o| quotations : linked_submission
  quotations ||--o{ quotation_versions : versions
  accounts ||--o{ quotation_versions : submits
  quotations ||--o{ quotation_revision_requests : revisions
  accounts ||--o{ quotation_revision_requests : requests_revision
  quotation_requests ||--o| quotation_selections : selects_one
  quotations ||--o| quotation_selections : selected_quote
  quotation_versions ||--o| quotation_selections : selected_version
  accounts ||--o{ quotation_selections : selects
  accounts ||--o{ bookings : customer
  provider_profiles ||--o{ bookings : provider
  services ||--o{ bookings : service
  addresses ||--o{ bookings : service_address
  address_snapshots ||--o{ bookings : address_at_booking
  quotation_selections o|--o| bookings : optional_quote_origin
  bookings ||--o{ booking_status_history : status_history
  accounts ||--o{ booking_status_history : changes
  bookings ||--o{ booking_schedule_proposals : scheduling
  accounts ||--o{ booking_schedule_proposals : proposes_or_responds
  bookings ||--o{ booking_cancellations : cancellations
  accounts ||--o{ booking_cancellations : cancellation_actor
  bookings ||--o{ booking_no_show_reports : no_show
  accounts ||--o{ booking_no_show_reports : reporting_parties
```

### 4.5 Completion, rectification and direct customer-provider payment

**Purpose:** show job completion/evidence, rectification and direct-payment
records without implying a platform payment gateway.

**Included tables:** `accounts`, `bookings`, `job_completions`,
`job_evidence`, `rectification_requests`, `rectification_events`,
`storage_files`, `direct_payment_records`, `payment_status_history`.

**Important integrity:** evidence purpose links must point to events for the
same booking. Customer/provider direct-payment records are separate from
commission settlement and do not transfer customer funds through WeFix Home.

**Relevant schema sections:** §§4.4–4.5, 5–8, 9 and 22.

```mermaid
erDiagram
  bookings ||--o{ job_completions : completion_submissions
  accounts ||--o{ job_completions : submits
  bookings ||--o{ job_evidence : evidence
  job_completions o|--o{ job_evidence : completion_evidence
  storage_files ||--o{ job_evidence : stored_as
  accounts ||--o{ job_evidence : captures
  bookings ||--o{ rectification_requests : rectification
  accounts ||--o{ rectification_requests : requests
  rectification_requests ||--o{ rectification_events : history
  accounts ||--o{ rectification_events : acts
  rectification_events o|--o{ job_evidence : rectification_evidence
  bookings ||--o| direct_payment_records : direct_payment_record
  accounts ||--o{ direct_payment_records : records
  direct_payment_records ||--o{ payment_status_history : status_history
  accounts ||--o{ payment_status_history : changes
```

### 4.6 Reviews, chat, voice and complaints

**Purpose:** show publication-eligible reviews, participant chat and
complaint investigation.

**Included tables:** `accounts`, `bookings`, `ratings`,
`rating_edit_history`, `chat_threads`, `chat_messages`,
`chat_message_reports`, `voice_call_records`, `complaints`,
`complaint_assignments`, `complaint_events`, `storage_files`,
`quotation_requests`, `provider_profiles`.

**Important integrity:** reviews require a verified eligible booking
customer, completed booking and written text; complaint parent XOR and
rating/booking match are enforced. Internal complaint notes and customer
updates are separate events; only explicitly safe updates are visible.
Thread parent and participant alignment is trigger-validated.

**Relevant schema sections:** §§4.6–4.7, 5–8, 17, 20–22.

```mermaid
erDiagram
  bookings ||--o| ratings : eligible_review
  accounts ||--o{ ratings : rates_or_is_rated
  ratings ||--o{ rating_edit_history : moderation_history
  accounts ||--o{ rating_edit_history : edits_or_moderates
  bookings o|--o| chat_threads : booking_thread
  quotation_requests o|--o| chat_threads : request_thread
  accounts ||--o{ chat_threads : customer
  provider_profiles ||--o{ chat_threads : provider
  chat_threads ||--o{ chat_messages : contains
  accounts ||--o{ chat_messages : sends
  storage_files o|--o{ chat_messages : optional_image
  chat_messages ||--o{ chat_message_reports : reported
  accounts ||--o{ chat_message_reports : reports
  bookings ||--o{ voice_call_records : call_metadata
  accounts ||--o{ voice_call_records : initiates_or_receives
  accounts ||--o{ complaints : submits
  bookings o|--o{ complaints : optional_booking_parent
  quotation_requests o|--o{ complaints : optional_request_parent
  ratings o|--o{ complaints : optional_reported_rating
  complaints ||--o{ complaint_assignments : assignments
  accounts ||--o{ complaint_assignments : assignee_or_assigner
  complaints ||--o{ complaint_events : investigation_events
  accounts ||--o{ complaint_events : acts
  storage_files o|--o{ complaint_events : optional_evidence
```

### 4.7 Commission, monthly billing, invoice and settlement

**Purpose:** follow eligible booking liability through one authoritative
monthly collection path.

**Included tables:** `accounts`, `bookings`, `provider_profiles`,
`commission_rates`, `commission_records`, `commission_status_history`,
`provider_monthly_commissions`, `commission_statements`,
`commission_statement_items`, `commission_invoices`,
`commission_invoice_items`, `provider_commission_payments`.

**Important integrity:** commission source/provider/rate snapshots are
immutable; explicit `MYR` codes are present on monetary rows; one liability
cannot be collectible through both invoice and monthly balance. Pending,
disputed or under-investigation payments do not settle liability. `CLOSED`
does not erase or waive it.

**Relevant schema sections:** §§4.5, 5–10A, 19, 20 and 22.

```mermaid
erDiagram
  accounts ||--o{ commission_rates : proposes
  accounts ||--o{ commission_rates : founder_approves
  bookings ||--o| commission_records : eligible_source
  provider_profiles ||--o{ commission_records : provider
  commission_rates ||--o{ commission_records : rate_snapshot
  provider_monthly_commissions o|--o{ commission_records : assigned_period
  commission_records ||--o{ commission_status_history : status_history
  accounts o|--o{ commission_status_history : actor
  provider_profiles ||--o{ provider_monthly_commissions : monthly_summary
  provider_monthly_commissions ||--o| commission_statements : statement
  provider_profiles ||--o{ commission_statements : provider
  commission_statements ||--o{ commission_statement_items : lines
  commission_records ||--o{ commission_statement_items : liability
  accounts o|--o{ commission_statement_items : excludes_draft_line
  commission_statements ||--o| commission_invoices : authoritative_invoice
  provider_profiles ||--o{ commission_invoices : provider
  commission_invoices ||--o{ commission_invoice_items : lines
  commission_records ||--o{ commission_invoice_items : liability
  provider_profiles ||--o{ provider_commission_payments : pays
  commission_invoices o|--o{ provider_commission_payments : invoice_attempts
  provider_monthly_commissions o|--o{ provider_commission_payments : balance_attempts
  accounts o|--o{ provider_commission_payments : confirms
```

### 4.8 Notifications, Storage metadata and audit

**Purpose:** show recipient/delivery and shared file/audit ownership without
inventing polymorphic FK targets.

**Included tables:** `accounts`, `notifications`, `notification_outbox`,
`push_device_tokens`, `storage_files`, `audit_logs`, plus typed file-link
tables `provider_verification_documents`, `quotation_request_attachments`,
`job_evidence`, `chat_messages`, and `complaint_events`.

**Important integrity:** outbox attempts are one-to-many from a notification;
storage owner/entity IDs and audit/notification target IDs are polymorphic
non-FKs. Typed-link triggers validate supported parents and authorization.

**Relevant schema sections:** §§4.8, 5–8, 18–22.

```mermaid
erDiagram
  accounts ||--o{ notifications : receives
  notifications o|--o{ notification_outbox : delivery_attempts
  accounts ||--o{ push_device_tokens : registers
  accounts ||--o{ storage_files : uploads
  accounts o|--o{ audit_logs : actor
  storage_files ||--o{ provider_verification_documents : verification_link
  storage_files ||--o{ quotation_request_attachments : request_link
  storage_files ||--o{ job_evidence : job_link
  storage_files o|--o{ chat_messages : image_link
  storage_files o|--o{ complaint_events : evidence_link
```

## 5. Financial Data Flow

**Purpose:** explain how an eligible completed job becomes one fully settled
monthly commission liability. This is a process flow, not an additional
database relationship.

```mermaid
flowchart LR
  B["bookings: eligible completion"] --> C["commission_records: immutable 2% and MYR snapshot"]
  C --> M["provider_monthly_commissions: actual billing period"]
  M --> S["commission_statements: reconciled eligible lines"]
  S --> I["commission_invoices: authoritative if issued"]
  I --> P["provider_commission_payments: full confirmed invoice allocation"]
  M -->|only when no invoice exists| PB["provider_commission_payments: full confirmed monthly-balance allocation"]
  P --> R["Atomic reconciliation: invoice, statement, summary and included records"]
  PB --> RB["Atomic reconciliation: summary and assigned records"]
  R --> F["commission liability PAID"]
  RB --> F
```

The payment path is mutually exclusive for a liability. Invoice allocation
remains authoritative whenever an invoice exists. A `DRAFT` statement is not
made `PAID` by monthly-balance settlement. Partial/split payments are not
supported. A report after confirmed settlement preserves `PAID` /
`CONFIRMED`, is recorded for Founder review, and blocks correction or
additional collection until the pending policy is approved. A status of
`CLOSED` is available only after full settlement under ordinary operations
and is never a synonym for `PAID`.

**Relevant schema sections:** §§8, 10A and 19.

## 6. Identity and Access Flow

**Purpose:** connect external authentication to the application account and
least-privilege staff authorization without creating a Founder or auth table.

```mermaid
flowchart LR
  AUTH["Supabase Auth subject (external)"] -->|unique auth_user_id mapping| A["accounts"]
  A --> CP["customer_profiles"]
  A --> PP["provider_profiles"]
  PP --> IP["individual_provider_profiles"]
  PP --> BP["registered_business_profiles"]
  A --> AR["account_roles"]
  AR --> R["roles"]
  R --> RP["role_permissions"]
  RP --> PM["permissions"]
  A --> RH["role_assignment_history"]
  F["accounts.is_founder_approver = true"] -->|one verified deployment-designated account| A
  CASE["requested record scope (conceptual, not a table)"] --> ASSIGN["parent assignment or complaint_assignments"]
  ASSIGN --> AUTHZ["active role + exact permission + ownership/assignment scope"]
  AR --> AUTHZ
  RP --> AUTHZ
  AUTHZ --> RLS["RLS and trusted backend operation"]
  RLS --> AUDIT["audit_logs"]
```

**Relevant schema sections:** §§4.1, 5, 19–22.

The Founder approver is a configured account, not a hard-coded email or
additional entity. A role title alone never grants access; checks use active
RBAC rows, exact permission codes, current ownership/assignment and audited
server-side operations. Founder commission approval fails closed until the
designated identity is configured and authenticated.

## 7. Relationship Validation and Integrity Notes

- **Table count:** 63 application tables in the schema inventory, detailed
  data dictionary and RLS matrix; each inventory name appears exactly once in
  each of those sections.
- **FK coverage:** all 143 scalar FK columns in the data dictionary are
  represented in Section 2. The seven composite constraints are separately
  listed in Section 3.
- **Delete rules:** all registered FKs are `ON DELETE RESTRICT`, except
  `address_snapshots.source_address_id ON DELETE SET NULL`. No cascade is
  specified or authorized.
- **Many-to-many relationships:** roles/permissions, providers/services and
  providers/pilot areas are represented by their actual composite-key
  mapping tables.
- **Optional relationships:** nullable FKs are marked `Nullable`; optional
  chat and complaint parents have additional XOR/uniqueness/trigger rules.
- **One-to-one relationships:** profile/account uniqueness, subtype PK/FKs,
  unique selection-per-request and selection-to-booking, unique quotation
  routing by request/provider, one eligible review per booking under the
  eligibility trigger, direct-payment-per-booking, commission-per-booking,
  statement-per-summary, invoice-per-statement, and conditional unique
  chat/payment targets are reflected where the schema documents the relevant
  unique key or trigger.
- **Circular quotation pointer:** `quotations.current_version_id` points to a
  version that also references its quotation. The matching-quotation
  constraint trigger is required; the scalar FKs alone do not prove it.
- **Complaint parent:** one row-level XOR check and two supported FKs reject
  missing or dual parents; a trigger validates submitter and reported-rating
  participation. No polymorphic complaint parent is permitted.
- **Polymorphic references:** storage owner, notification linked entity and
  audit target references cannot be validated by ordinary FKs. Typed
  constraints/triggers and restricted write paths are required; orphan
  detection remains an implementation test requirement.
- **Cross-domain edges:** the full FK register is authoritative where an ERD
  domain diagram repeats a table or shows only the principal paths.
- **Concurrency:** the schema calls for row locks, deterministic lock order,
  unique constraints and transaction-scoped validation for selection,
  commission generation, monthly summary creation, invoice issuance and
  payment confirmation. No concurrency control is claimed as implemented.
- **Open implementation prerequisites:** confirm PostgreSQL 17 availability
  and `btree_gist` on the selected Supabase project; implement and test the
  documented constraints, triggers, permissions, RLS and Storage controls.

## 8. Relevant Schema Sections

| ERD content | Source schema sections |
|---|---|
| Table inventory and table structures | §§3–4 |
| Scalar FKs, ownership and composite constraints | §5 |
| Unique constraints and indexes | §§6–7 |
| Cross-table checks, triggers, deletes and transactions | §8 |
| Status and enum definitions | §9 |
| Commission lifecycle, allocation and reconciliation | §10A |
| RBAC and permission codes | §20 |
| Storage metadata and object access | §21 |
| Grants, RLS matrix and policies | §22 |
| Privacy, PostgreSQL version, source ERD overview and unresolved decisions | §§23–25 |

