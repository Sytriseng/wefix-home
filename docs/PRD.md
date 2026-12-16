# WeFix Home — Product Requirements Document

## 1. Document Control

| Field | Value |
|---|---|
| Product | WeFix Home |
| Document | Product Requirements Document (PRD) |
| Version | 1.5 |
| Status | Draft — Pending Technical Review and Founder Approval |
| Last updated | 16 December 2026 |
| Founder and Product Owner | Danial |
| Scope | MVP through controlled pilot; public-launch readiness |

The decisions in the Founder Decision Register (Section 20) were approved by
Founder and Product Owner Danial on 11 December 2026. They are authoritative
product decisions and may not be changed without separate Founder approval.
Remaining items in Section 20 include technical design, deployment
prerequisites and explicitly pending Founder decisions; none changes the
approved decisions above. Any item that requires Founder approval remains
unresolved and must be approved before its dependent behaviour is enabled.
Requirements describe intended behaviour; they do not assert that any feature
has been implemented or tested. This document revision and its proposed
technical permission and file-control defaults remain subject to technical
review and Founder approval.

### Revision History

| Version | Change Summary |
|---|---|
| 1.4 | Coordinated remediation of commission liability, reviews, complaints, staff permissions, Founder approval, MYR, database access, storage and PostgreSQL-version requirements. |
| 1.5 | Aligned post-settlement dispute handling with the fail-closed commission model and made its Founder dependency explicit. |
Priority meanings: **Must Have** is required for the initial pilot,
**Should Have** is important but may be deferred only with explicit Founder
approval, and **Could Have** is optional.

## 2. Executive Summary

WeFix Home is a home-services marketplace connecting customers with independent
home-service professionals and service businesses. It is intended to manage
the service journey—not merely list contractors—from service discovery and
booking or quotation through scheduling, progress, completion, feedback, and support.
Customer accounts complete account verification. Providers submit additional
onboarding details and documents and require Admin approval before they can
receive bookings. Native in-app chat is the primary communication channel and
is linked to a booking or quotation request.

The initial pilot is limited to Jenjarom and Banting, Selangor, and five
categories: Plumbing, Electrical, Air Conditioning, Cleaning, and Handyman.
The MVP combines instant booking for standard, sufficiently specified
services with quotation requests when inspection, assessment, or custom
pricing is needed. Customers pay providers directly. Separately, providers
pay WeFix Home a 2% commission monthly; this is not a fixed provider
subscription. WeFix Home does not hold customer funds or provide escrow.

Five interfaces are in scope: Customer Mobile App, Customer Website, Provider
Mobile App, Admin Website, and a restricted staff-only Admin Mobile App. They
use one shared backend and database. The agreed direction is a modular
monolith using React/Vite/TypeScript for responsive web, React Native/Expo
for Android and iOS, Node.js/Express/TypeScript for the backend,
PostgreSQL/Supabase, Supabase Auth and Storage, Google Maps Platform, Firebase
Cloud Messaging, and a private GitHub monorepo.

## 3. Product Vision

**Vision:** Make it easier for people in the launch communities to find and
work with suitable home-service providers through a clear, accountable digital
service journey.

The product should:

- Make service options, provider coverage, and quoted or listed prices easier
  to understand before a customer commits.
- Give customers and providers a shared record of requests, decisions,
  schedules, progress, and completion evidence.
- Give providers a practical way to represent their services and manage
  requests without implying that WeFix Home employs them.
- Give platform operations staff controlled tools to verify providers, assist
  users, monitor marketplace activity, and handle complaints.
- Build trust through transparent information, permission boundaries,
  appropriate records, and clear escalation paths—not through unsupported
  guarantees about service quality or safety.

## 4. Business Objectives

1. Validate whether a two-sided home-services marketplace can operate in
   Jenjarom and Banting.
2. Provide usable discovery, instant-booking, quotation, scheduling,
   completion, review, and support workflows for the initial categories.
3. Run a controlled 4–8 week pilot in Jenjarom and Banting with 10–20
   providers and 30–50 customers, covering all five initial categories.
4. Make customer-to-provider payment direct and distinguish it from the
   providers' monthly commission payment to WeFix Home; do not hold customer
   funds or operate escrow.
5. Give operations staff auditable tools to manage accounts, provider
   verification, bookings, and complaints.
6. Use pilot evidence to inform a separate post-pilot evaluation; any
   expansion requires explicit Founder approval.

**Approved pilot KPI categories:**

- Provider verification rate.
- Booking acceptance rate.
- Job completion rate.
- Customer satisfaction.
- Provider satisfaction.
- Complaint rate.
- Repeat booking rate.

No numerical success thresholds are set in this PRD. The approved pilot cohort
and duration remain 10–20 providers, 30–50 customers, and 4–8 weeks; KPI
definitions, denominators, and collection windows are implementation details
to document before pilot measurement.

## 5. Business Model

### Confirmed MVP decisions

- Customer platform charge: **RM0**.
- No fixed provider subscription.
- MVP provider commission: **2%**, settled monthly by providers to WeFix Home.
- Calculate commission on the final agreed job amount; exclude tips and
  separately recorded expenses outside the agreed service price.
- Super Admin manages commission rate configuration; any rate change requires
  Founder approval.
- Each commission record preserves an immutable snapshot of the applied rate,
  calculation basis, commission amount, and effective date. Historical
  commission records are never recalculated when the rate changes.
- The monthly billing cutoff is the last calendar day of each month at
  11:59:59 PM Malaysia Time (MYT, UTC+8). Eligible commission liabilities
  must be accounted for before a monthly statement or invoice is issued.
- A liability becoming eligible after a month's cutoff belongs to the next
  billing cycle. Its original `eligible_at`, rate snapshot and amount remain
  unchanged; eligibility date and actual billing period are distinct.
- A liability discovered after issuance may be carried forward only if it is
  not included in an issued invoice and has not already been fully settled by
  confirmed monthly-balance payment. It must remain outstanding and traceable
  until billed; it must never be collectible through two invoices.
- A pre-invoice commission dispute delays invoice issuance until resolution;
  the liability is neither silently excluded nor treated as paid. A
  post-invoice dispute leaves the invoice and its liability linkage immutable;
  after resolution, collection resumes through that original invoice.
- Customers and providers arrange service payment directly with one another.
- WeFix Home does not collect or hold customer payments or offer escrow in the
  MVP.
- No in-app payment gateway, FPX, QR payment, wallet, or escrow is included in
  the MVP.
- The product must not represent a booking, quote, or completion record as
  proof that payment was made.
- Instant booking is for standard services with a sufficiently predictable
  scope and price; inspection-dependent or custom-priced work uses a
  quotation request. Admin can configure each service as Instant Booking,
  Request Quotation, or Hybrid.
- A quotation request is not a confirmed booking and does not trigger a charge.
- Emergency services are not part of the MVP. Any future inclusion requires
  separate evaluation and explicit Founder approval.

### Possible future revenue (not MVP scope)

Advertising, sponsored listings, brand partnerships, affiliate partnerships,
and B2B partnerships may be evaluated after the pilot only with separate
evaluation and explicit Founder approval. The approved 2% monthly provider
commission is part of the MVP; other revenue models remain subject to separate
Founder approval.

## 6. Target Users and Personas

| Persona | Needs and context | Primary success |
|---|---|---|
| Customer | A resident or property decision-maker seeking one of the initial services in a supported area. May know the job scope or need a provider to assess it. | Find a suitable provider, understand the next step and any stated price/quote, coordinate the service, and retain a useful record. |
| Individual provider | An independent professional offering one or more eligible services, managing their own availability and customer arrangements. | Present accurate services and coverage, respond to opportunities, manage jobs, and communicate clearly. |
| Provider business | A registered service business representing its business details and service offering. The MVP does not assume multiple employee accounts unless approved. | Maintain an accurate business presence and manage requests through an authorised account. |
| Platform operations staff | WeFix Home personnel assigned an administrative role. Admin means platform operations, not a service provider. | Perform only permitted operational duties with traceable decisions and appropriate access to personal information. |

Personas and operating assumptions require validation with pilot users.

## 7. Product Scope

The product covers the digital marketplace journey: discovery, service
requests, booking and quotation coordination, communication, job progress,
completion records, reviews, complaints, and platform operations. It does not
make WeFix Home the service provider, determine the parties' private payment
arrangement, or guarantee a provider's work.

### Confirmed product boundaries

- Pilot geography: Jenjarom and Banting, Selangor.
- Initial categories: Plumbing, Electrical, Air Conditioning, Cleaning, and
  Handyman.
- Five interfaces use the same backend and database.
- Customer payments remain direct between customer and provider; WeFix Home
  does not hold customer funds or operate escrow.
- Providers pay WeFix Home a 2% commission monthly. This is not a fixed
  provider subscription.
- A quotation request is not a confirmed booking and does not trigger a charge.
- Provider Admin approval is required before an Individual Provider or
  Registered Business can receive bookings.
- All cancellations, rescheduling, no-shows, and booking status changes are
  recorded. Complaints are handled through the Complaint Management System.
- The MVP has no automatic refunds or automatic financial penalties.
- Native in-app chat is the primary communication channel and is linked to
  bookings or quotation requests.
- The controlled pilot targets 10–20 providers, 30–50 customers, and 4–8
  weeks in Jenjarom and Banting across the five MVP categories.
- The Admin Mobile App is restricted to staff and is not public-facing.
- Production deployment, including hotfixes and emergency deployments,
  requires Founder Danial's approval.
- No emergency-service commitment is included. Post-pilot expansion requires
  separate evaluation and explicit Founder approval.

### Out of scope unless separately approved

- Mandatory future categories, nationwide availability, or expansion beyond
  the two pilot locations.
- In-app customer payment processing, payment gateway, FPX, QR payment,
  wallet, escrow, platform-held customer funds, or platform refunds.
- Advertising, paid/sponsored ranking, affiliate monetisation, or B2B revenue.
- Guarantees of provider licensing, insurance, workmanship, response time, or
  service outcomes that have not been independently established.
- Any legal-compliance certification or claim not reviewed and approved by
  qualified advisers.

## 8. Service Categories

### MVP categories

Plumbing; Electrical; Air Conditioning; Cleaning; Handyman.

The catalogue must allow platform-authorised staff to maintain category and
service descriptions. Category membership alone does not establish that a
provider has a particular credential or qualification; any such claim must be
supported by a defined verification process.

### Future expansion (not mandatory MVP)

Painting, Roofing, Pest Control, Landscaping, Renovation, and Moving Services.
Adding a category requires separate operational, safety, and scope review.

## 9. Platform Interfaces

| Interface | Intended users | MVP responsibilities |
|---|---|---|
| Customer Mobile App | Customers | Account and addresses, discovery, booking/quotation, communication, progress, history, reviews, complaints, notifications. |
| Customer Website | Customers | Core customer journey in a responsive website; supports modern Chrome, Edge, and Safari. |
| Provider Mobile App | Individual providers and provider businesses | Profile and verification submission, services, coverage, availability, requests, quotations, schedules, job updates, evidence, history, notifications on Android and iOS. |
| Admin Website | Platform operations roles | Account/provider administration, verification, service configuration, booking oversight, complaints, reports, and audit review according to permissions; supports modern Chrome, Edge, and Safari. |
| Admin Mobile App | Authorised staff only | Restricted staff-only application for booking, complaint, and verification alerts; monitoring and limited approved actions under authentication and RBAC. It is not public-facing. |

All interfaces use the shared backend and database. Customer and provider
mobile applications support Android and iOS. User role and record ownership,
not merely which interface is used, determine access.

## 10. User Roles and Permissions Overview

RBAC applies to backend operations and data access as well as interface
navigation. Permissions are granular, least-privilege, and auditable.
Super Admin has full system control and is the only role that assigns,
changes, or revokes staff roles. Staff cannot grant permissions to themselves.
Sensitive actions must be recorded in audit logs.

| Role | Responsibility and permission boundary |
|---|---|
| Super Admin | Full system control, including assigning/changing/revoking staff roles and managing platform configuration. May access all operational and financial records for an authorized purpose; sensitive access and actions are audited. Cannot approve a commission-rate change unless authenticated as the separately configured Founder identity. At initial launch Danial is Super Admin and personally covers customer support, provider verification, complaint investigation/resolution, booking monitoring, operations monitoring, account management, and platform administration. |
| Admin | Receives only explicit permission-code grants from Super Admin; no access follows from authentication or the role name alone. May perform permitted account, catalogue and operational actions within the granted resource scope. No default access to internal complaint notes, verification documents, financial records, staff-role administration or Founder approval. |
| Customer Support Officer | Read minimum customer/provider and booking context for assigned support accounts; record support interactions and customer-facing complaint updates. No default access to internal investigation notes, private evidence, commission data, verification decisions or role administration. |
| Verification Officer | Review assigned Individual Provider or Registered Business verification applications and documents, and record an approval decision and reason. No default access to unrelated cases, financial records or role administration. |
| Complaint Officer | When assigned, review assigned complaints and relevant private evidence, create internal investigation notes, and record permitted investigation and resolution actions. At initial launch, Danial as Super Admin handles all complaints and investigations. |
| Operations Officer | Monitor assigned marketplace operations and bookings; perform only explicitly permitted booking/service-area operational actions. No default access to verification documents, internal complaint notes, financial records or role administration. |

The following is the proposed least-privilege permission baseline. A role is
not a permission: grants are stored as explicit role-permission mappings, and
every row-level operation also requires the indicated ownership or assignment
scope. The baseline must be approved before permissions are seeded or
activated.

| Resource / permission family | Super Admin | Admin | Customer Support Officer | Verification Officer | Complaint Officer | Operations Officer |
|---|---|---|---|---|---|---|
| Staff-role and permission administration | Assign/change/revoke; audited | None | None | None | None | None |
| Case/work-item assignment | All; audited | Only explicit `staff.assignment.manage` grant | No assignment authority | No assignment authority | No assignment authority | No assignment authority |
| Customer/provider support fields | All, audited | Only explicitly granted fields | Assigned accounts; minimum fields | None by default | Assigned-case context only | None by default |
| Provider verification and private documents | All, audited | Only explicitly granted | None | Assigned applications only | Case-linked evidence only when assigned and authorized | None |
| Catalogue and service-area operations | All, audited | Explicit catalogue grants | None | None | None | Assigned operational scope and explicit catalogue grants |
| Booking/request operations | All, audited | Explicit permission and scope | Assigned support context, read-only by default | None | Linked assigned-case context | Assigned booking/request scope |
| Complaint status and customer-facing updates | All, audited | Explicit permission and scope | Assigned cases; customer-facing updates only | None | Assigned cases | None by default |
| Complaint internal notes and private evidence | All, audited | No default grant; explicit case assignment and permission required | No default grant | Only verification evidence within assigned application | Assigned cases only | None |
| Review moderation | All, audited | Explicit moderation permission and assigned scope | None | None | Assigned moderation cases only | None |
| Commission, invoice and provider-payment data/actions | Explicit financial permissions; Founder approval is separate | None by default | None | None | None | None |
| Audit-log read | All, read-only | Explicit audit permission | None | None | Assigned-case audit context only | None |

These are role ceilings, not blanket table grants. Super Admin access remains
subject to immutable-history, financial lifecycle and Founder-approval
controls. Admin receives no implicit access beyond explicitly assigned
permissions. Until this proposed matrix is approved, permission grants fail
closed.

Future staff roles are assigned by Super Admin when personnel are hired. Until
then, Danial personally performs the initial Super Admin operating
responsibilities listed above.

Customers access their own account, addresses, requests, bookings, and related
records. Providers access their own profile, services, requests, jobs, and
records. Provider accounts and platform staff roles are distinct; a provider
must not gain platform-admin permissions by virtue of being a provider. All
staff-role changes are controlled by Super Admin, cannot be self-granted, and
are recorded in audit logs.

## 11. Booking and Quotation Workflows

### 11.1 Instant booking

1. Admin configures each service as Instant Booking, Request Quotation, or
   Hybrid. Customer selects an eligible service, address, and provider/service
   option.
2. Customer reviews the stated scope, price basis, and request details and
   submits a request.
3. Provider receives the request and accepts or rejects it. Acceptance permits
   scheduling but does not confirm the booking.
4. The parties confirm the service schedule; only then does the booking become
   confirmed.
5. Provider updates permitted job statuses and may add relevant evidence.
6. Provider submits completion; customer can confirm completion or raise an
   issue. Completion and customer response are recorded; complaints proceed
   through the Complaint Management System.
7. Customer may submit a review after the service record reaches the approved
   review-eligible state.

### 11.2 Request quotation

1. Customer describes the job, location, preferred timing, and relevant
   details; attachments are optional where supported.
2. The request is routed to eligible, Admin-approved providers based on
   configured category and service coverage.
3. Eligible providers submit quotations. Each quotation is valid for 14
   calendar days by default; a provider may withdraw it before customer
   acceptance.
4. Customer compares the quotations' stated scope, price, availability, and
   terms. The platform does not calculate or guarantee a final job cost.
5. Customer selects only one quotation for the request. The request moves to
   **Quotation Selected**, then **Schedule Confirmation Pending**. It is not
   yet a confirmed booking.
6. The selected provider confirms the schedule. The record moves to
   **Schedule Confirmed**, then **Booking Confirmed**. Booking confirmation
   occurs only after schedule confirmation.
7. The service proceeds through progress and completion. The parties arrange
   payment directly. A quotation request is never a confirmed booking and
   triggers no charge.
8. Changes to agreed pricing or scope require both parties' confirmation;
   every status change is recorded.

### 11.3 Booking states and exceptions

The lifecycle distinguishes quotation requests from confirmed bookings.
Quotation requests and quotations have separate submission, response,
selection, withdrawal, and expiry states. A quotation defaults to 14 calendar
days' validity and may be withdrawn by its provider before customer
acceptance. A customer can select only one quotation per request. The quote
workflow records **Quotation Selected → Schedule Confirmation Pending →
Schedule Confirmed → Booking Confirmed**; booking confirmation occurs only
after the selected provider confirms the schedule. A quotation request is
never itself a confirmed booking. Confirmed bookings then proceed through
**In Progress → Completion Submitted → Completed**, or applicable
**Cancelled** and no-show records. Every status change is recorded with its
actor and timestamp. Exact transition representation and timestamp/timezone
handling are technical design items.

All cancellations, rescheduling, and no-shows are recorded and complaints are
handled through the Complaint Management System. There are no automatic
refunds or automatic financial penalties in the MVP. Payment disagreements
must not be represented as platform-managed payments; customers and providers
arrange payment directly. Each cancellation, rescheduling, or no-show record
captures the relevant booking, responsible party/actor, reason, date and
time, and related status transition; these records are auditable. Changes to
agreed scope or price require both parties' confirmation.

### 11.4 Communication, evidence and reviews

Native in-app chat is the primary customer-provider communication channel.
Every chat thread is linked to a booking or quotation request and supports
text, image sharing, and reporting. Admin access to conversations is
controlled by authorisation and logged. Retention and deletion rules must be
defined before launch. Job photos/files are limited to authorised
participants and staff. Reviews are linked to an eligible service record and
subject to the configured moderation/reporting process.

## 12. Functional Requirements

Each requirement below is individually identifiable and testable. Priorities
are proposed for the MVP and must be confirmed by Danial as Product Owner
before delivery planning. Acceptance criteria describe expected behaviour,
not completed implementation.

### 12.1 Accounts and customer profiles

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-AUTH-001 | Registration and account verification | Register a customer using basic information and complete account verification; register a provider account before provider onboarding. | Customer, Provider | Must Have | Customer registration accepts the approved basic information and exposes the account-verification journey; verification status is recorded. Provider registration creates no booking eligibility until onboarding and Admin verification are approved. Invalid or duplicate input is rejected without disclosing account existence. |
| FR-AUTH-002 | Sign-in and sign-out | Authenticate and end a user session. | Customer, Provider, Admin | Must Have | Valid credentials establish a session; invalid credentials do not disclose whether an account exists; sign-out invalidates the session on the active interface. |
| FR-AUTH-003 | Password recovery | Allow an eligible user to initiate account recovery. | Customer, Provider, Admin | Must Have | A recovery request follows Supabase Auth's configured flow; the interface does not reveal account existence; invalid/expired recovery attempts fail safely. |
| FR-AUTH-004 | Role-aware access | Enforce role and ownership permissions on protected operations. | All roles | Must Have | Unauthenticated requests are denied; authenticated users cannot access another user's protected records or actions without an explicit permission. |
| FR-AUTH-005 | Account state | Represent account verification, activation, suspension, or closure status. | Customer, Provider, Admin | Must Have | Account verification and provider approval states are distinct and visible to the account holder; an Individual Provider or Registered Business cannot receive bookings until Admin approval; authorised state changes record actor, reason, and time. |
| FR-AUTH-006 | Staff role administration | Assign, change, and revoke platform staff roles. | Super Admin | Must Have | Only Super Admin can change staff roles; staff cannot grant permissions to themselves; each change records the acting Super Admin, affected account, prior/new role, time, and outcome in the audit log. |
| FR-CUS-001 | Customer profile | View and update permitted profile fields. | Customer | Must Have | A customer can update only their own editable fields; validated changes persist and are reflected on reload. |
| FR-CUS-002 | Saved addresses | Create, view, edit, and remove customer service addresses. | Customer | Must Have | Customers can manage only their own addresses; required address fields are validated and selected location details remain associated with the address. |
| FR-CUS-003 | Customer history | View the customer's own requests, bookings, and status history. | Customer | Must Have | Each listed record belongs to the signed-in customer; status and timestamps correspond to recorded events and empty states are clear. |

### 12.2 Provider registration, verification and services

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-PRO-001 | Provider profile | Create and maintain an individual or registered-business profile. | Provider | Must Have | The provider selects the supported profile type and can edit permitted fields; the system distinguishes submitted claims from platform-verified information. |
| FR-PRO-002 | Verification submission | Collect the minimum onboarding information and evidence separately for Individual Providers and Registered Businesses. | Provider | Must Have | Individual Provider submission includes identity verification, contact details, service information, service coverage, and relevant competency or licence documents where applicable. Registered Business submission includes SSM registration information, verification of the authorised company representative, business contact details, service categories, service coverage, and relevant licences/certificates where applicable. Submissions are private and status is visible to the provider. |
| FR-PRO-003 | Verification decision | Require Admin approval before either provider type may receive bookings; record approve, reject, or request-more-information outcomes. | Admin, Verification Officer, Super Admin | Must Have | Only authorised Admin roles can decide; at initial launch Danial as Super Admin performs provider verification. The outcome, actor, timestamp, and reason are recorded; neither provider type can receive bookings before approval. A Verified badge states that specified information/documents were checked and is not a service-quality guarantee. |
| FR-PRO-004 | Provider categories | Select supported categories and service descriptions. | Provider | Must Have | Providers can select only active MVP categories; unapproved categories cannot be published; changes are reflected in discovery after any required review. |
| FR-PRO-005 | Provider service areas | Configure service coverage within supported pilot locations. | Provider, Operations Officer | Must Have | Coverage is stored and used by discovery/routing; unsupported or invalid locations are rejected or flagged for review. |
| FR-PRO-006 | Availability | Set and update provider availability for requests and scheduling. | Provider | Must Have | The provider can view and change their own availability; unavailable periods are not offered as confirmed slots; conflicts are surfaced before confirmation. |
| FR-PRO-007 | Service and pricing information | Publish descriptions and applicable pricing for services eligible for instant booking. | Provider | Must Have | Required scope and price fields are present before publication; quotation-based services are not presented as fixed-price instant bookings unless explicitly configured. |
| FR-PRO-008 | Provider history | View the provider's own requests, quotations, bookings, and job history. | Provider | Must Have | Only records associated with that provider are shown; each record includes current status and its relevant event history. |

### 12.3 Catalogue, search and location

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-SVC-001 | Category catalogue | Display active MVP categories and their available services. | Customer, Provider, Admin | Must Have | The five initial categories can be browsed; inactive services are not offered for new requests; catalogue changes are restricted to authorised staff. |
| FR-SVC-002 | Provider discovery | Find providers matching category and service location. | Customer | Must Have | Results satisfy configured category and coverage criteria; no provider outside the supported launch area is represented as available for that request. |
| FR-SVC-003 | Provider profile display | Show provider's published profile, service scope, coverage, stated prices, and approved trust indicators. | Customer | Must Have | Only public, approved fields are displayed; private contact/verification evidence is excluded; unverified claims are not labelled as verified. |
| FR-SVC-004 | Search filters | Filter results using available category, location, availability, and other approved attributes. | Customer | Should Have | Applying or clearing a filter updates results consistently; unavailable filter values do not produce misleading results. |
| FR-LOC-001 | Address/location selection | Search/select and store a service location using the approved Maps integration. | Customer, Provider | Must Have | A selected address/location is associated with the correct user's record; map-provider errors allow the user to retry or enter supported address details without false success. |
| FR-LOC-002 | Service-area validation | Check whether a requested address falls within configured coverage. | Customer, Operations Officer | Must Have | An in-area request can proceed; an out-of-area request is clearly blocked or labelled unavailable and is not silently routed. |
| FR-LOC-003 | Location privacy | Restrict precise customer location to roles and records that need it. | Customer, Provider, Admin | Must Have | A provider receives location detail only for an eligible request/booking and staff access is permission-checked and auditable where sensitive. |

### 12.4 Booking and quotation

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-BOOK-001 | Service booking configuration | Let Admin configure each service as Instant Booking, Request Quotation, or Hybrid. | Admin, Super Admin | Must Have | Only authorised staff can set a mode; customers see only the enabled flow(s); changes are audited and affect new requests without silently changing existing requests. |
| FR-BOOK-002 | Instant-booking request | Create a request for a configured instant-booking service with scope, address, and timing details. | Customer | Must Have | Required fields are validated; only Admin-approved providers are eligible; the request records displayed scope/price; submission creates a pending request; provider acceptance permits scheduling but the booking is not confirmed until schedule confirmation. |
| FR-BOOK-003 | Provider response | Accept or reject an eligible instant-booking request. | Provider | Must Have | Only the addressed, Admin-approved provider can respond; the response is recorded once under valid state rules; the customer sees the updated state. |
| FR-BOOK-004 | Quotation request | Submit a job description and location for assessment/custom pricing. | Customer | Must Have | Required details are validated; the request is visible only to eligible parties and authorised staff; the customer can track its status; the request is not a confirmed booking and triggers no charge. |
| FR-BOOK-005 | Quotation submission | Submit a quotation with proposed scope, price, availability, and applicable terms. | Provider | Must Have | Only an Admin-approved eligible provider can respond; the quote is stored with author and timestamp, is valid for 14 calendar days by default, and can be withdrawn by the provider before customer acceptance. |
| FR-BOOK-006 | Quote comparison | Review quotations for the same request. | Customer | Must Have | Quotes are presented as separate provider offers with comparable scope, price, availability, and terms; only one quote can be selected for that request; the interface does not declare a best quote or guarantee a final cost. |
| FR-BOOK-007 | Quote selection | Record the customer's single selected quotation and begin schedule confirmation. | Customer, Provider | Must Have | Only one unexpired, unwithdrawn quote belonging to the request can be selected; selection changes the request to Quotation Selected and Schedule Confirmation Pending; no booking is confirmed at this stage. |
| FR-BOOK-008 | Schedule and booking confirmation | Record provider schedule confirmation and confirm the booking only after the schedule is confirmed. | Provider, Customer | Must Have | For a selected quotation, the selected provider confirms the schedule; an accepted instant-booking request also awaits schedule confirmation. The state sequence is Schedule Confirmation Pending → Schedule Confirmed → Booking Confirmed; the customer and provider can see the confirmation and schedule. |
| FR-BOOK-009 | Booking status | Display and record all booking status changes and valid transitions. | Customer, Provider, Operations Officer, Admin | Must Have | Invalid transitions are rejected; every status change records actor and timestamp; the customer and provider see a consistent status history. |
| FR-BOOK-010 | Cancellation, rescheduling, and no-show | Record each event and direct complaints to case management. | Customer, Provider, Operations Officer, Admin | Must Have | Each record captures the relevant booking, responsible party/actor, reason, date and time, and related status transition; records are auditable and complaints use the Complaint Management System; no automatic refund or automatic financial penalty is applied. |
| FR-BOOK-011 | Booking history/details | View booking scope, parties, schedule, status events, and linked evidence/complaint entry points. | Customer, Provider | Must Have | Each party sees only their own associated booking; displayed events match the stored history; private data is not exposed to the other party. |
| FR-BOOK-012 | Agreed scope and pricing changes | Record changes to an agreed quotation or booking scope/price. | Customer, Provider | Must Have | A change is not applied until both parties confirm it; both confirmations, the prior and updated terms, actor, and time are recorded and shown to the parties. |

### 12.5 Job management and communication

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-JOB-001 | Job progress | Let the provider update an accepted/scheduled job through approved progress states. | Provider | Must Have | Only the assigned provider can make permitted changes; invalid or out-of-order states are rejected and recorded. |
| FR-JOB-002 | Completion submission | Submit completion details and any required evidence for customer review. | Provider | Must Have | Completion is linked to the booking; required information is validated; the customer is notified and can view the submission. |
| FR-JOB-003 | Customer completion response | Record customer confirmation or issue raised against a completion submission. | Customer | Must Have | Only the booking customer can respond; the response and timestamp are recorded; disputed/uncertain outcomes are not automatically represented as resolved. |
| FR-COMM-001 | Native in-app chat | Provide the primary customer-provider communication channel, linked to a booking or quotation request. | Customer, Provider | Must Have | The relevant parties can exchange text and image messages only in an authorised linked thread; each message is associated with its booking/request and ordered; unrelated users cannot view it. |
| FR-COMM-002 | Chat reporting and controlled admin access | Let users report chat content and allow authorised admin review. | Customer, Provider, authorised Admin | Must Have | Users can report a message/thread; only authorised admins can access conversation content; each admin conversation access is recorded in the audit log with actor, target, time, and purpose/reason. |

### 12.6 Notifications and files

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-NOT-001 | Booking notifications | Notify relevant parties of material request, response, quote, schedule, and completion events. | Customer, Provider | Must Have | A notification is generated for each configured event; recipient and linked record are correct; delivery failure is surfaced to operational logs and does not undo the underlying event. |
| FR-NOT-002 | Push notifications | Deliver push notifications through Firebase Cloud Messaging where permission and device configuration allow. | Customer, Provider, Admin | Should Have | Opted-in supported devices receive the configured notification; denied permission or delivery failure does not block in-app access to the event. |
| FR-NOT-003 | In-app notification history | View and mark notifications read. | Customer, Provider, Admin | Should Have | Users see only their own notifications; read-state changes persist; links open only records they are authorised to access. |
| FR-FILE-001 | Evidence upload | Upload permitted job/verification evidence to Supabase Storage. | Customer, Provider | Must Have | File type/size rules are enforced; uploads remain private and quarantined until ownership, content type, size and malware checks pass; upload success is confirmed only after storage and metadata are recorded; failures are actionable and do not create success-shaped records. |
| FR-FILE-002 | Evidence access | View or download evidence for an authorised request, booking, or verification case. | Customer, Provider, Verification Officer, Complaint Officer | Must Have | Access is checked for role and record relationship; unauthorised access is denied; verification documents are not exposed as public provider-profile content. |
| FR-FILE-003 | Evidence lifecycle | Remove or restrict files according to an approved retention and case-preservation policy. | Authorised Admin | Must Have | An authorised action is logged; deletion/restriction follows approved retention rules; evidence under a preservation hold cannot be silently removed. |

### 12.7 Reviews, complaints and support

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-REV-001 | Review submission | Submit a rating and written review for an eligible service record. | Customer | Must Have | The booking customer may submit one review per booking only after the booking is `COMPLETED` and its latest completion submission is `CONFIRMED` or `ADMIN_CONFIRMED`; cancelled, no-show, incomplete or otherwise invalid bookings are rejected. Until a Founder rule is approved, an unresolved no-show report or rectification request also blocks review submission. Score is 1–5 and non-empty written text is mandatory. The customer cannot edit an existing review until an edit policy is approved. |
| FR-REV-002 | Review display | Show published reviews and ratings on the relevant provider profile. | Customer, Provider | Must Have | Authenticated customers can read published reviews by other customers through a safe read projection. Only `PUBLISHED` reviews are exposed; drafts/hidden/rejected content remains unavailable to the public and providers. The provider cannot create, edit, delete or moderate customer reviews. |
| FR-REV-003 | Review moderation | Review reports and moderate content under the approved policy. | Complaint Officer, Admin | Should Have | Only a Complaint Officer assigned to the moderation case or an explicitly permissioned Admin/Super Admin may publish or hide a review. Each action records actor, reason and time; moderation uses existing `HIDDEN`/`PUBLISHED` values only. |
| FR-SUP-001 | Complaint submission | Submit a complaint linked to a booking or quotation request. | Customer, Provider | Must Have | Each complaint references exactly one supported parent (`booking` or `quotation_request`); the submitter must be a participant in that parent. A rating-related complaint must reference the same booking as the reported review. |
| FR-SUP-002 | Complaint investigation and resolution | Record complaint ownership, investigation, evidence, actions, internal notes and resolution. | Super Admin (initially Danial); Complaint Officer (when assigned) | Must Have | At initial launch, Danial as Super Admin can access and handle all complaints and investigations; future Complaint Officers act only when assigned. Internal notes are staff-only and assignment/permission-scoped; customer-facing updates are separately marked and exposed without internal notes or private evidence metadata. |
| FR-SUP-003 | Complaint evidence | Attach and review relevant case evidence with restricted access. | Customer, Provider, Super Admin, assigned Complaint Officer | Must Have | Attachments follow file controls; only case participants and authorised staff can access them; case access is auditable. |
| FR-SUP-004 | Case escalation | Escalate and resolve complaints through the approved Complaint Management System. | Super Admin, assigned Complaint Officer | Must Have | Case actions, investigation findings, escalation, and resolution are recorded; unresolved cases remain visibly open; no automatic refund or financial penalty is applied. |

### 12.8 Administration, reporting and audit

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-ADM-001 | Admin dashboard | Summarise operational accounts, provider reviews, bookings, and open complaints. | Admin, Operations Officer, Super Admin | Must Have | Dashboard data respects role permissions and uses defined status/count rules; at initial launch Danial personally monitors booking/operations and manages complaint cases; empty or unavailable data is distinguished from zero. |
| FR-ADM-002 | User and staff management | Search permitted customer/provider details and administer staff roles. | Admin, Customer Support Officer, Super Admin | Must Have | At initial launch Danial handles account management and customer support; access is role-limited; only Super Admin can assign/change/revoke staff roles; staff cannot grant permissions to themselves; state and role changes are audited. |
| FR-ADM-003 | Provider management | Review provider profile, category, coverage, verification state, and operational status. | Admin, Verification Officer, Operations Officer, Super Admin | Must Have | At initial launch Danial performs provider verification; each role sees only authorised fields/actions; separate provider-type standards apply; neither type receives bookings before Admin approval; sensitive evidence is restricted. |
| FR-ADM-004 | Catalogue and coverage administration | Manage active categories, service definitions, and launch service areas. | Admin, Operations Officer, Super Admin | Must Have | Danial handles platform administration at initial launch; only authorised staff can change published catalogue/coverage; changes are validated and recorded; unsupported future categories are not enabled by default. |
| FR-ADM-005 | Booking oversight | Find and review bookings and perform only approved interventions. | Operations Officer, Admin, Super Admin | Must Have | Danial monitors bookings and marketplace operations at initial launch; search results are permission-filtered; intervention requires an allowed action and reason; parties can see relevant changes. |
| FR-ADM-006 | Restricted Admin Mobile operations | Provide booking, complaint, and provider-verification alerts, monitoring, and limited approved actions in a staff-only app. | Authorised staff | Must Have | The app is restricted to authorised staff and is not public-facing; authentication and RBAC are enforced; only approved actions are available and each write action is audited. |
| FR-REP-001 | Operational reports | Show basic counts/trends for requests, bookings, provider coverage, and cases. | Admin, Operations Officer, Super Admin | Should Have | Report definitions, date range, and filters are visible; results respect role access; exported data, if enabled, follows approved privacy controls. |
| FR-REP-002 | Report consistency | Reconcile displayed totals with the underlying eligible records. | Admin, Operations Officer | Must Have | For a fixed filter and snapshot, dashboard/report totals match the defined query population; excluded states are documented. |
| FR-AUD-001 | Admin audit events | Record sensitive administrative actions, staff-role changes, and admin access to chat. | Super Admin, authorised auditors | Must Have | Events include actor, action, target, time, outcome, and reason where required; role changes and conversation access are recorded; ordinary users cannot alter audit events; access to audit records is restricted. |
| FR-AUD-002 | Audit review | Search and inspect audit events for authorised operational review. | Super Admin, Admin explicitly authorised | Should Have | Filters return only permitted records; audit data is read-only to reviewers; retention and export follow approved policy. |

### 12.9 Provider commission and monthly settlement

The monthly billing cutoff is 11:59:59 PM MYT (UTC+8) on the last calendar
day of each month. Before issuing a statement or invoice, the platform must
account for all eligible liabilities assigned to that billing period.
Eligibility time (`eligible_at`) records when the liability became eligible;
the billing period records when it is actually billed and may be later.
Neither the original eligibility timestamp nor the commission rate/amount
snapshot may be changed to fit a later billing period.

A liability becoming eligible after cutoff is assigned to the next billing
cycle. A previously eligible liability discovered after issuance may be
carried forward only when it has not been included in an issued invoice and
has not already been fully settled by confirmed monthly-balance payment.
Carry-forward preserves its original eligibility date and immutable financial
snapshot, records the actual billing period, and uses one collectible invoice
at most. Issued statement and invoice contents are not amended.

Before invoice issuance, a disputed commission blocks issuance until resolved;
it must not be silently excluded or treated as paid. A dispute after invoice
issuance does not cancel or replace the invoice, change its contents, or move
the liability to another period. Once resolved, collection resumes through
the original invoice, without a duplicate invoice. Full confirmed settlement
remains required for PAID; CLOSED does not waive an outstanding liability.
Ordinary invoice cancellation or replacement is disabled unless and until the
Founder approves a complete replacement policy and its database integrity
controls. A cancelled invoice cannot unlock monthly-balance settlement or
leave an outstanding liability without an authoritative collection path.

A dispute reported after full confirmed settlement does not, by itself,
reverse or reopen the settlement. The conservative proposed handling is to
preserve the commission as `PAID`, the payment as `CONFIRMED`, and all settled
records and totals; record the report for Founder review and block any
correction or additional collection until a post-settlement dispute policy is
approved. This proposed hold does not authorize an adjustment, waiver, refund,
or new financial mechanism and is not yet a Founder-approved dispute outcome.
Only fully settled statements and monthly summaries may be closed in ordinary
operations. Any future Founder-approved exception allowing closure with an
outstanding amount must preserve the liability as recorded, traceable and
recoverable; closure is never a synonym for `PAID`.

| ID | Feature | Description | User role | Priority | Acceptance criteria |
|---|---|---|---|---|---|
| FR-FIN-001 | Commission rate configuration | Allow Super Admin to manage the MVP commission rate configuration. | Super Admin | Must Have | The MVP rate is 2%; a rate change cannot take effect without Founder approval, and the approved rate and effective date are recorded. |
| FR-FIN-002 | Monthly provider commission records | Record monthly provider commission obligations separately from direct customer-provider service payments. | Super Admin | Must Have | Calculate 2% on the final agreed job amount, excluding tips and separately recorded expenses outside the service price; each commission record preserves its original eligibility time and immutable rate, basis and amount snapshots; billing period is recorded separately; historical records are never recalculated; monthly totals reconcile to assigned liabilities. |
| FR-FIN-003 | Monthly billing finalization and disputes | Finalize monthly commission liabilities and handle disputes before and after invoice issuance or settlement. | Super Admin | Must Have | Cutoff is the last calendar day at 11:59:59 PM MYT (UTC+8); late-eligible liabilities enter the next cycle; only un-invoiced liabilities may carry forward; pre-invoice disputes block issuance; post-invoice disputes preserve the original invoice and resume collection through it after resolution; post-settlement reports preserve PAID/CONFIRMED and block correction pending Founder policy; no liability is collectible twice. |

Commission eligibility is recorded only when an eligible booking reaches
`COMPLETED` following customer confirmation or authorized Admin confirmation
of its latest completion submission. The database-generated `eligible_at` is
stored as UTC `TIMESTAMPTZ`, is immutable, and is distinct from the actual
monthly billing period. A provider completion submission alone, a customer-
provider direct-payment record, or a no-show report does not establish
commission eligibility. The commission amount and effective rate snapshot are
captured once from the final agreed service amount at that eligibility event.
Cancellation (including after work), no-show, incomplete and rectification
outcomes remain unresolved and create no collectible liability until a
separate Founder-approved rule applies.

All MVP financial records and reconciliations use MYR. Direct payment,
commission, statement, invoice, monthly summary and provider commission
payment amounts must not be interpreted or confirmed in another currency.

The storage limits below are technical MVP recommendations, not new
Founder-approved product decisions: provider identity/business/competency
documents allow JPEG, PNG or PDF up to 10 MiB each; job, quotation-request and
complaint evidence allow JPEG, PNG, WebP or PDF up to 20 MiB each; chat images
allow JPEG, PNG or WebP up to 10 MiB each. SVG, HTML, XML, archives, macro-
enabled documents, executables and other active content are prohibited. The
backend must inspect file bytes rather than trust the client MIME header,
scan content before finalization, and keep uploads private if scanning fails.
Signed download URLs should expire within five minutes and require a fresh
parent/assignment authorization check.

## 13. Non-Functional Requirements

The security, privacy, platform-support, monitoring, backup, and deployment
requirements below are approved. Detailed performance, availability, recovery
point objective (RPO), and recovery time objective (RTO) targets are not set
here; they must be defined during technical design. Other measurable
implementation thresholds should be recorded in the technical design and
approved by the Founder before they become release gates.

| ID | Area | Requirement / target status |
|---|---|---|
| NFR-SEC-001 | Security — confirmed | Enforce authentication, server-side authorization, RBAC, and record ownership for protected operations; do not rely on hidden UI controls as access control. |
| NFR-SEC-002 | Security — confirmed | Encrypt data in transit and at rest; use least privilege for staff and service credentials; keep secrets out of source control and client bundles; restrict storage access with server-enforced policies. |
| NFR-SEC-003 | Security — confirmed | Validate and safely handle user input and uploads; protect sessions and sensitive administrative actions; return errors that do not expose credentials or internal secrets. |
| NFR-PRIV-001 | Privacy — confirmed | Apply data minimisation, secure storage, RBAC, encryption in transit and at rest, and audit logging. Identity and business documents must never be publicly displayed; only authorised staff may access them. Define retention/deletion and account-deletion handling before launch. |
| NFR-PRIV-002 | Privacy — confirmed | Define incident response procedures and obtain appropriate privacy/legal review before public launch, including applicable Malaysian requirements. This PRD does not claim legal compliance. |
| NFR-PERF-001 | Performance — confirmed direction; targets in technical design | Optimise performance for supported Android/iOS applications and responsive websites. Define measurable performance targets, test profile, and acceptance thresholds during technical design; no numerical target is approved here. |
| NFR-SCALE-001 | Scalability — confirmed direction | Keep application modules and shared services separable within the modular monolith; support adding categories/areas without duplicating core customer/provider/booking data. Initial capacity threshold is undecided. |
| NFR-AVAIL-001 | Availability — target in technical design | Define availability target, measurement window, exclusions, and monitoring during technical design; no numeric availability commitment is made by this PRD. |
| NFR-REL-001 | Reliability — confirmed | Persist each accepted state change consistently; prevent duplicate submissions from creating duplicate bookings or quotes where a request can be safely made idempotent; make external-service failures visible and retryable where safe. |
| NFR-MAINT-001 | Maintainability — confirmed | Use TypeScript across agreed application/backend code, clear module boundaries, documented APIs, automated checks, and reviewable migrations. |
| NFR-ACCESS-001 | Accessibility and readability — technical design | Provide a clear and readable interface with understandable content, labels, and controls on web and mobile; confirm the accessibility target and test coverage during technical design. |
| NFR-RESP-001 | Responsive design and platform support — confirmed | Support Android, iOS, and responsive websites; support modern Chrome, Edge, and Safari. Define exact OS/browser versions and screen-size test matrix during technical design. |
| NFR-BACKUP-001 | Backup/recovery — confirmed direction; targets in technical design | Run automated database backups and maintain documented recovery procedures. Define backup frequency, restore-test approach, RPO, and RTO during technical design; no numeric recovery target is approved here. |
| NFR-AUD-001 | Auditability — confirmed | Record actor, target, action, timestamp, and outcome for sensitive admin/security actions, role changes, and authorised admin access to chat. Restrict audit-log access and define retention before launch. |
| NFR-ERR-001 | Error handling — confirmed | Provide actionable user-facing errors, preserve entered data where safe, log diagnostic context without secrets, and never report success when persistence or delivery failed. |
| NFR-OBS-001 | Operations — confirmed direction | Provide monitoring and alerts. Define health checks, alert thresholds, ownership, severity, and response coverage during technical/operational design. |

## 14. User Journeys

The journeys below describe the approved MVP behaviour. Technical edge-case
handling is specified during design without changing the approved policies.
At initial launch, Danial as Super Admin personally covers customer support,
provider verification, complaint investigation/resolution, booking and
operations monitoring, account management, and platform administration.
Super Admin assigns future staff roles when personnel are hired.

### 14.1 New customer registration

1. Customer opens the website or mobile app and selects registration.
2. Customer supplies basic information and accepts the displayed privacy/terms
   notices.
3. Supabase Auth validates the registration; errors are shown without exposing
   whether another person's account exists.
4. Customer completes account verification and can see the recorded
   verification state.
5. Customer may add an address; access to the account and address is limited
   to the customer and authorised operational needs.

### 14.2 Customer instant booking

1. Customer chooses an initial category/service and service address.
2. Platform checks configured pilot coverage and lists eligible provider
   options.
3. Customer reviews the provider, scope, stated price basis, and available
   timing, then submits a request.
4. Only an Admin-approved provider can receive and accept/reject the request;
   the request remains pending until a response.
5. On acceptance, the parties confirm a schedule; the booking is not confirmed
   until the schedule is confirmed, and both can view status history.
6. Provider records progress and submits completion/evidence.
7. Customer confirms completion or raises an issue, then may review if
   eligible.

### 14.3 Customer quotation request

1. Customer selects a service requiring assessment and describes the work,
   address, and preferred timing.
2. Platform validates required details and routes the request to eligible,
   Admin-approved providers.
3. Customer tracks responses and may clarify details through native in-app
   chat linked to the quotation request.
4. Admin-approved providers submit separate quotations valid for 14 calendar
   days by default; customer receives an alert. The request itself is not a
   confirmed booking and triggers no charge.

### 14.4 Customer quotation comparison and confirmation

1. Customer opens the request and compares each available provider's stated
   scope, price, availability, and terms.
2. Customer selects only one quotation for that request. The state becomes
   **Quotation Selected**, then **Schedule Confirmation Pending**; the
   quotation request is not a confirmed booking.
3. The selected provider confirms the schedule. The state becomes
   **Schedule Confirmed**, then **Booking Confirmed**. Booking confirmation
   occurs only after schedule confirmation.
4. Changes to agreed scope or pricing require both parties' recorded
   confirmation. The confirmed booking follows job-progress and completion
   workflows.

### 14.5 Provider registration and verification

1. Provider registers and chooses Individual Provider or Registered Business.
2. An Individual Provider supplies identity verification, contact details,
   service information, service coverage, and relevant competency or licence
   documents where applicable. A Registered Business supplies SSM registration
   information, authorised company representative verification, business
   contact details, service categories, service coverage, and relevant
   licences/certificates where applicable.
3. Provider reviews and submits the information; private evidence is stored
   with restricted access.
4. At initial launch Danial as Super Admin performs provider verification;
   authorised Admin roles record approval, rejection, or request for more
   information.
5. Provider sees the status and next step. Neither provider type receives
   bookings before Admin approval. A Verified badge describes only the
   information/documents checked and does not guarantee service quality.

### 14.6 Provider accepting a booking

1. Admin-approved provider receives a booking request notification.
2. Provider reviews the service, location context, requested timing, and
   customer-provided details.
3. Provider accepts or rejects; the action is recorded and the customer is
   notified.
4. If accepted, provider and customer confirm the schedule; the booking is
   confirmed only after schedule confirmation. Native in-app chat is linked
   to the booking/request.

### 14.7 Provider submitting a quotation

1. Provider opens an eligible quotation request and reviews its details.
2. Provider asks for clarification or prepares a quote with scope, price,
   availability, and terms.
3. Provider submits; the quotation is recorded with its default 14-calendar-
   day validity and is visible to the requesting customer. Provider may
   withdraw it before acceptance.
4. Provider is notified when the customer selects one quotation or it is
   withdrawn/expired. Changes to agreed price or scope require both parties'
   confirmation.

### 14.8 Provider completing a job

1. Provider opens an accepted/scheduled booking and records permitted progress
   updates.
2. Provider uploads allowed completion evidence if required by the service or
   approved policy.
3. Provider submits completion; customer is notified.
4. Customer confirms completion or raises an issue; all status changes are
   recorded and complaints follow the Complaint Management System. Customer
   payment remains direct between customer and provider; WeFix Home does not
   collect or confirm that service payment.

### 14.9 Customer submitting a review

1. Customer opens an eligible completed service record.
2. Customer submits a rating and written feedback within configured
   validation limits.
3. Review is stored against the booking/provider and enters the approved
   publication/moderation process.
4. Customer can see the submitted/published status; a report or moderation
   decision follows the approved policy.

### 14.10 Customer submitting a complaint

1. Customer selects a booking or marketplace interaction and submits a
   complaint category, description, and optional evidence.
2. Platform creates a restricted case reference and confirms receipt.
3. At initial launch, Danial as Super Admin handles all complaints and
   investigations; he records actions and outcome. Complaint Officers may be
   assigned when staff are hired.
4. Customer sees permitted status updates; unresolved issues can be escalated
   under the approved process.

### 14.11 Admin verifying a provider

1. At initial launch Danial as Super Admin opens a pending Individual Provider
   or Registered Business submission from the review queue.
2. He reviews the applicable provider-type information/evidence and records
   approve, reject, or request-more-information with reason.
3. The action is audited; provider status and notification are updated.
4. Public profile reflects only fields and claims approved for publication.

### 14.12 Admin managing a complaint

1. At initial launch, Danial as Super Admin opens the complaint and checks
   role-authorised booking, chat, and evidence context. A Complaint Officer
   handles cases only after being assigned in future.
2. Officer records notes, requests information, and escalates if required.
3. Officer records the outcome and rationale; relevant users receive an
   approved update.
4. Case is closed only under the approved resolution rule; audit history
   remains available according to retention policy.

## 15. MVP Scope

### A. MVP — mandatory for initial pilot

- Customer registration using basic information and completion of account
  verification; profile and address management.
- Individual Provider and Registered Business onboarding using separate
  verification standards; Admin approval is mandatory before either type can
  receive bookings. The Verified badge identifies information/documents
  checked and does not guarantee service quality.
- Customer discovery for the five initial categories and the two pilot areas.
- Admin configuration of each service as Instant Booking, Request Quotation,
  or Hybrid.
- Instant-booking request/response for configured services.
- Quotation request, provider quotation (14-calendar-day default validity and
  withdrawal before acceptance), comparison, single-quote selection per
  request, and schedule coordination.
- Recording of all booking status changes, cancellations, rescheduling,
  no-shows, agreed pricing/scope changes, job progress, completion, and
  evidence. Changes to agreed price or scope require both parties' confirmation.
- Native in-app chat with text/image sharing, linked to bookings or
  quotation requests; reporting; controlled, authorised, logged admin access;
  retention/deletion rules defined before launch.
- Customer reviews and Complaint Management System. At initial launch Danial
  as Super Admin handles all complaints/investigations; Complaint Officers
  may be assigned when staff are hired. No automatic refunds or automatic
  financial penalties.
- Admin web workflows for user/provider management, verification, catalogue,
  booking oversight, complaints, basic reports, and audit logs.
- Restricted staff-only Admin Mobile App for booking, complaint, and
  verification alerts, monitoring, and limited approved actions.
- RBAC with Super Admin role control, no staff self-grant, audit logs for
  sensitive actions, privacy/data-protection controls, encrypted transport
  and storage, monitoring/alerts, automated database backups, and documented
  recovery procedures.
- Controlled pilot in Jenjarom and Banting: 10–20 providers, 30–50 customers,
  4–8 weeks, and all five initial categories.
- Android, iOS, responsive websites, and modern Chrome, Edge, and Safari
  support.
- Production release only after Founder Danial's approval, including hotfixes
  and emergency deployments.
- No customer platform charge, fixed provider subscription, customer payment
  collection/custody, or escrow. Providers pay WeFix Home a 2% commission
  monthly. No in-app payment gateway, FPX, QR payment, or wallet is included.

### B. Post-MVP — only after pilot validation and approval

- Improve provider matching, availability recommendations, and service
  discovery using observed pilot needs, subject to Founder approval.
- Expand self-service reporting, operational analytics, and support tools.
- Refine communication and notification controls based on user feedback.
- Add workflow automation only where it is safe, explainable, and approved.
- Any post-pilot expansion requires separate evaluation and explicit Founder
  approval. This includes in-app customer payment integration, emergency
  services, additional categories, new geographical coverage, and new revenue
  models.

### C. Future expansion — separate evaluation and explicit Founder approval

- New categories: Painting, Roofing, Pest Control, Landscaping, Renovation,
  and Moving Services.
- Geographic expansion beyond Jenjarom and Banting.
- Advertising, sponsored listings, brand partnerships, affiliate partnerships,
  or B2B partnerships.
- In-app customer payment integration or any change to the approved initial
  MVP business model. No change is made without separate Founder approval.
- Emergency-service requests.

## 16. Post-MVP Roadmap

Roadmap ordering is indicative. Every post-pilot expansion requires separate
evaluation and explicit Founder approval:

1. Review pilot metrics, user interviews, complaints, and operational load.
2. Resolve high-impact usability, reliability, and trust gaps.
3. Improve matching, provider availability visibility, and category-specific
   booking/quotation flows.
4. Evaluate expansion to new locations or categories only after provider
   coverage and support readiness are demonstrated.
5. Evaluate in-app customer payment integration, emergency services, additional
   categories, new geographies, and other revenue models separately. Preserve
   the approved initial MVP business model unless the Founder separately
   approves a change.

No dates, staffing commitments, or revenue outcomes are established here.

## 17. Acceptance Criteria

The MVP is ready for controlled pilot only when all approved Must Have
requirements pass the following gates. Evidence should be retained in the
project's approved test/release process; this draft does not claim that any
gate has passed.

| Gate | Measurable acceptance criteria |
|---|---|
| Functional completion | Every approved Must Have requirement has a passing test or documented UAT result; no required journey ends in an unhandled state. |
| Booking/quotation workflow | Verify service-mode configuration; test valid/invalid instant-booking and quotation paths; confirm quotation requests are not bookings and trigger no charge; verify 14-calendar-day quote validity, withdrawal before acceptance, and one selected quote per request. Confirm the sequence Quotation Selected → Schedule Confirmation Pending → Schedule Confirmed → Booking Confirmed, and that booking confirmation follows schedule confirmation only. Test two-party confirmation for agreed price/scope changes and record all status changes. |
| Provider commission | Verify the 2% MVP rate, Super Admin-only rate configuration, authenticated designated-Founder approval before any rate change, immutable eligibility/rate/basis/amount snapshots, MYR-only amounts, the last-calendar-day 11:59:59 PM MYT cutoff, distinct actual billing period, next-cycle late eligibility, carry-forward only for un-invoiced/unsettled liabilities, invoice immutability, blocked ordinary cancellation/replacement, pre-/post-invoice dispute rules, full confirmed settlement, no duplicate collection, monthly reconciliation and direct customer-provider payments without an in-app gateway/FPX/QR/wallet/escrow. |
| Cancellation, rescheduling, and no-show | Verify each event records the booking, responsible party/actor, reason, date and time, and related status transition; confirm records are auditable, complaints use the Complaint Management System, and no automatic refunds or financial penalties occur. |
| Provider onboarding | Test both provider types against the required minimum information: Individual Provider identity verification, contact details, service information, service coverage, and relevant competency/licence documents where applicable; Registered Business SSM registration information, authorised representative verification, business contact details, service categories, service coverage, and relevant licences/certificates where applicable. Neither provider type receives bookings before Admin approval; verify badge wording communicates only what was checked. |
| Security and permissions | Test unauthenticated access, cross-customer/provider access, all six staff roles against the approved permission-code matrix, assignment boundaries, Super Admin-only role changes, denied self-grant, Founder-only rate approval, and audit logging; no permission is granted by authentication or role name alone. |
| Reviews, chat and complaints | Verify eligible booking-customer-only review submission with required written text, one review per booking, published-review visibility to other customers, hidden-review confidentiality, provider immutability, assigned moderation, exactly one valid complaint parent, private internal notes, separate customer-facing updates, assigned-case restrictions, and audit history. |
| Privacy and files | Verify data minimisation, encryption in transit/at rest, identity/business documents are never public, private upload staging, parent ownership checks, category MIME/size limits, malware-scan fail-closed behavior, five-minute maximum signed URL lifetime, staff-restricted evidence, account deletion handling and approved retention/deletion rules. |
| Error and exception handling | Exercise validation errors, unavailable maps/notification services, network interruption, and failed persistence; users receive recoverable guidance and no false success is shown. |
| Mobile/web usability | Complete the agreed Android and iOS device matrix; verify responsive websites and essential tasks in modern Chrome, Edge, and Safari. Record the detailed supported versions and accessibility checks in technical design. |
| Pilot readiness and KPIs | Confirm the controlled pilot plan targets 10–20 providers, 30–50 customers, 4–8 weeks, both Jenjarom and Banting, and all five MVP categories; record the seven approved KPI categories: provider verification rate, booking acceptance rate, job completion rate, customer satisfaction, provider satisfaction, complaint rate, and repeat booking rate. Do not infer numerical thresholds. |
| Operational readiness | Verify Danial as initial Super Admin can perform customer support, provider verification, complaint investigation/resolution, booking and operations monitoring, account management, and platform administration; verify future roles remain Super Admin-assigned. Test the restricted staff-only Admin Mobile App and RBAC. |
| Backup and recovery | Verify automated database backups run and documented recovery procedures are exercised; record the approved technical design for RPO/RTO without inventing numerical targets in this PRD. |
| Production deployment | Verify local development and staging/testing precede production; obtain and record Danial's approval for every production deployment, including hotfixes and emergency deployments. |
| UAT | Representative customer, provider, and admin participants complete agreed end-to-end scenarios; unresolved severity/blocker criteria are defined and approved before UAT starts. |
| Release decision | Danial records approval to enter pilot after test evidence, pilot cohort readiness, risks, provider/category/location coverage, and operational contacts are reviewed. |

Before testing, Danial as Product Owner must define severity levels, detailed
supported-device/version matrix, UAT participant/sample expectations, and what
constitutes a launch-blocking defect. Detailed performance, availability, RPO,
and RTO targets are set during technical design.

## 18. Risks and Assumptions

| Type | Risk or assumption | Mitigation / decision needed |
|---|---|---|
| Business risk | Providers may confuse their direct customer payment arrangements with the separate monthly commission payable to WeFix Home. | Clearly distinguish customer-provider service payments from the approved 2% monthly provider commission in provider-facing information. |
| Operational risk | At initial launch Danial as Super Admin personally covers customer support, provider verification, complaint investigation/resolution, booking monitoring, operations monitoring, account management, and platform administration; workload may exceed available capacity. | Monitor operational workload during the controlled pilot; Super Admin assigns future staff roles when personnel are hired. |
| Provider availability risk | Coverage may be insufficient by category, location, or time despite the 10–20 provider pilot target. | Recruit and validate coverage across all five categories and both locations before pilot onboarding. |
| Customer trust risk | Users may interpret profile badges, reviews, or booking states as a guarantee. | Use the approved Verified badge meaning, precise labels, and a documented review-moderation process; do not imply guarantees. |
| Fraud/misuse risk | Fake profiles, misleading quotes, abusive communication, or evidence misuse. | Apply identity/business review appropriate to the approved policy, reporting, access controls, and auditable enforcement. |
| Technical risk | External mapping, authentication, storage, or messaging services may fail or change. | Define graceful failure paths, monitoring, vendor limits, and recovery procedures. |
| Privacy risk | Addresses, contact details, identity documents, and job photos are sensitive. | Minimise collection, apply least privilege, define retention/deletion and incident procedures, and obtain qualified review. |
| Launch risk | Provider coverage, policies, support, or testing may be incomplete at release. | Use explicit pilot and go/no-go gates; do not equate deployment with operational readiness. |
| Confirmed decision | Native in-app chat is the primary communication channel; retention/deletion rules must be defined before launch. | Design controlled access, reporting, and retention/deletion implementation; ensure admin conversation access is authorised and logged. |
| Confirmed decision | Verified badge indicates only that specified information/documents were checked, not service quality. | Use precise badge wording and restrict its display to approved provider verification status. |
| Confirmed decision | Controlled pilot targets 10–20 providers, 30–50 customers, 4–8 weeks, Jenjarom and Banting, and five initial categories. | Track cohort, duration, coverage, feedback, and operational workload against this approved plan. |

## 19. Dependencies and Integrations

| Dependency | Intended use | Product dependency / consideration |
|---|---|---|
| GitHub Private Monorepo | Source control and coordinated applications/packages. | Danial is the Founder and Product Owner with final scope and release authority; detailed repository access and review workflow are recorded in technical planning. |
| React, Vite, TypeScript | Customer/admin web interfaces. | Web responsibilities include responsive customer and admin experiences. |
| React Native, Expo | Customer, provider, and admin mobile applications. | Customer/provider apps support Android and iOS. Admin Mobile is restricted to authorised staff; exact OS versions and distribution method are technical design items. |
| Node.js, Express, TypeScript | Shared backend API and modular-monolith modules. | All clients must enforce authorization through the shared backend, not UI-only controls. |
| PostgreSQL / Supabase | Shared relational data platform. | Schema, migrations, backups, RLS, environment separation, and access policy require implementation and verification. |
| Supabase Auth | User authentication. | Account recovery, session lifecycle, and role/profile mapping need defined configuration. |
| Supabase Storage | Verification and job files/evidence. | Design and test bucket access, signed access where applicable, size/type controls, and the approved retention/deletion policy; identity and business documents are never public. |
| Google Maps Platform | Address search, map selection, and location/service-area workflows. | API keys, billing, quotas, privacy, and third-party failure behaviour need configuration. |
| Firebase Cloud Messaging | Push notifications. | Delivery is best-effort and depends on device permissions/configuration; in-app records remain the source of event history. |

No additional technology is introduced by this PRD. Vendor terms, costs,
regional availability, data handling, and quotas must be reviewed before
production use.

## 20. Founder Decision Register and Remaining Technical Design Questions

The founder decisions below are authoritative product decisions. FD-01–FD-15
were approved by Founder and Product Owner Danial on **11 December 2026**;
FD-16 was approved on **16 December 2026**. FD-17 below records the
Founder-approved commission billing policy. Implementation details below
remain to be specified in technical design and must not be used to change
these approved decisions.

| ID | Founder decision | Status | Approved by | Approval date |
|---|---|---|---|---|
| FD-01 | Danial is Founder and Product Owner with final authority over product scope, business decisions, priorities, and release approval. | APPROVED | Danial | 11 December 2026 |
| FD-02 | Customers register using basic information and complete account verification. Providers complete verification before receiving bookings; additional provider information and documents are collected during onboarding. | APPROVED | Danial | 11 December 2026 |
| FD-03 | Individual Providers and Registered Businesses have separate verification standards. Admin approval is mandatory before either type receives bookings. The Verified badge means specified information/documents were checked, not that service quality is guaranteed. | APPROVED | Danial | 11 December 2026 |
| FD-04 | Admin configures each service as Instant Booking, Request Quotation, or Hybrid. A quotation request is not a confirmed booking and does not trigger a charge. | APPROVED | Danial | 11 December 2026 |
| FD-05 | Implement the approved Instant Booking and Request Quotation workflows. A customer selects only one quotation per request; default quotation validity is 14 calendar days; providers may withdraw before acceptance; changes to agreed pricing or scope require both parties' confirmation; all booking status changes are recorded. | APPROVED | Danial | 11 December 2026 |
| FD-06 | Record cancellations, rescheduling, and no-shows and handle complaints through the Complaint Management System. There are no automatic refunds or automatic financial penalties in the MVP. | APPROVED | Danial | 11 December 2026 |
| FD-07 | Native in-app chat is the primary customer-provider channel, linked to bookings or quotation requests, with text and image sharing, reporting, and controlled admin access. Admin conversation access must be authorised and logged; retention and deletion rules must be defined before launch. | APPROVED | Danial | 11 December 2026 |
| FD-08 | Use the six roles Super Admin, Admin, Customer Support Officer, Verification Officer, Complaint Officer, and Operations Officer. Super Admin has full system control and assigns, changes, and revokes staff roles. Staff cannot grant permissions to themselves. Sensitive actions are recorded in audit logs. | APPROVED | Danial | 11 December 2026 |
| FD-09 | At initial launch Danial as Super Admin handles all complaints and investigations. Complaint Officers are assigned when staff are hired. Complaint records, evidence, investigation, and resolution are recorded. | APPROVED | Danial | 11 December 2026 |
| FD-10 | Apply data minimisation, secure storage, RBAC, encryption in transit and at rest, audit logs, retention/deletion policies, account-deletion handling, and incident response. Identity and business documents are never public and only authorised staff can access them. Obtain appropriate privacy/legal review before public launch, including applicable Malaysian requirements. | APPROVED | Danial | 11 December 2026 |
| FD-11 | Controlled pilot targets: Jenjarom and Banting; 10–20 providers; 30–50 customers; 4–8 weeks; Plumbing, Electrical, Air Conditioning, Cleaning, and Handyman. | APPROVED | Danial | 11 December 2026 |
| FD-12 | Support Android, iOS, responsive websites, and modern Chrome, Edge, and Safari. Include secure authentication, optimised performance, monitoring, alerts, automated database backups, and documented recovery procedures. Define detailed performance, availability, RPO, and RTO targets during technical design. | APPROVED | Danial | 11 December 2026 |
| FD-13 | Production deployment requires Danial's approval, including hotfixes and emergency deployments. Use local development, staging/testing, then Founder approval before production release. | APPROVED | Danial | 11 December 2026 |
| FD-14 | Admin Mobile is restricted to staff, not public-facing. It includes booking, complaint, and provider-verification alerts, monitoring, and limited approved actions, protected by authentication and RBAC. | APPROVED | Danial | 11 December 2026 |
| FD-15 | Any post-pilot expansion requires separate evaluation and explicit Founder approval, including in-app customer payment integration, emergency services, additional service categories, new geographical coverage, and new revenue models. Do not change the approved initial MVP business model without separate Founder approval. | APPROVED | Danial | 11 December 2026 |
| FD-16 | The MVP commission rate is 2%, settled monthly by providers to WeFix Home. Customers pay providers directly. There is no fixed provider subscription or in-app payment gateway, FPX, QR payment, wallet, or escrow. Super Admin manages commission rate configuration; every rate change requires Founder approval. Each commission record immutably snapshots the applied rate, calculation basis, commission amount, and effective date; historical records are never recalculated when rates change. | APPROVED | Danial | 16 December 2026 |
| FD-17 | Monthly commission billing cutoff is the last calendar day at 11:59:59 PM MYT (UTC+8); eligible liabilities must be accounted for before issuance. Eligibility date and actual billing period are distinct; original `eligible_at`, rate and amount snapshots are immutable. After-cutoff eligibility enters the next cycle. Pre-invoice disputes delay issuance; post-invoice disputes preserve the original invoice and liability link, with collection resuming through that invoice after resolution. Carry forward only liabilities not included in an issued invoice, and never make one liability collectible twice. | APPROVED | Danial | 16 December 2026 |

### Remaining technical design questions

The permission map and file-control limits are proposed technical baselines,
not Founder-approved decisions. Resolve approval-dependent items before
seeding/activating access or production file uploads; complete the remaining
implementation details in technical planning:

1. Define registration field schemas, account-verification mechanism, and
   recovery/session behaviour while preserving the approved customer and
   provider onboarding requirements.
2. Implement distinct onboarding forms and review workflows that collect the
   minimum information and evidence specified for Individual Providers and
   Registered Businesses in FR-PRO-002.
3. Specify service-mode configuration, eligibility/routing behaviour, quote
   expiry timestamp/timezone handling, and state-transition representation;
   preserve the 14-calendar-day default, one selected quote per request, and
   pre-acceptance withdrawal rule.
4. Define chat storage/access design, image controls, report handling,
   retention/deletion schedule, and audit-event schema before launch.
5. Obtain Founder approval of the proposed six-role permission matrix before
   seeding or activating any permission grants; then implement and test the
   permission-code, assignment, sensitive-field and audit boundaries.
6. Document the encryption/storage controls, account-deletion workflow,
   retention/deletion schedule, and incident-response implementation.
7. Record supported Android/iOS versions, responsive breakpoints, browser
   versions, and the readability/accessibility test approach.
8. Define measurable performance, availability, and capacity targets; load
   profile; monitoring/alert thresholds and ownership; backup cadence and
   restore-test procedure; RPO; and RTO.
9. Document local-to-staging/testing promotion, the evidence used to record
   Danial's production approval, and rollback/hotfix/emergency release steps.
   No production deployment proceeds without his approval.
10. Define detailed UAT scenarios, defect severity criteria, and operational
    procedures for the approved pilot cohort and duration.
11. Configure exactly one designated Founder-approver account through the
    privileged deployment process; rate changes remain disabled until its
    identity is verified and authenticated approval is tested.
12. Obtain Founder approval for category MIME/size limits, malware scanning
    and private file-finalization controls before enabling production uploads.
13. Resolve invoice replacement and the next available billing-period rule
    before allowing invoice cancellation or reassignment of a liability when
    its nominal next billing period has already been issued. Until resolved,
    block the operation and retain the outstanding liability.
14. Confirm the unresolved commission eligibility outcomes for cancellation,
    no-show, incomplete and rectification cases before generating commission
    for those cases.
15. Verify PostgreSQL 17 and required extension support on the selected
    Supabase project before deployment; this is a target recommendation, not
    a claim about a provisioned project.
16. Founder decision on the permitted outcome and evidence requirements for a
    commission dispute raised after full confirmed settlement. Until approved,
    retain PAID/CONFIRMED, preserve all settled totals, record the report for
    review, and block reversal, adjustment, waiver, refund, reopening or
    additional collection.
17. Whether any separate Founder-approved policy may permit administrative
    closure while a commission amount remains outstanding. Until approved,
    only fully settled statements and monthly summaries may close; any future
    exception must preserve the liability as recorded, traceable and
    recoverable, and must not treat closure as PAID.