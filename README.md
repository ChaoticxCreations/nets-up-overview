# Nets Up

### Sports discovery, public registration, and staff operations—connected.

I’m **John Clark**, founder and product developer of Nets Up. I built and released the mobile app and developed the public registration portal, staff web tool, and shared backend using an AI-assisted development workflow. This portfolio explains the product, the engineering decisions behind it, and the problems I worked through.

[Explore Nets Up](https://netsupapp.com/) · [iPhone app](https://apps.apple.com/us/app/nets-up/id6790268025) · [My profile](https://github.com/ChaoticxCreations)

## The problem

Finding somewhere to play and participating in an organized program often happen in separate systems. A player needs a nearby activity, a parent needs a registration and schedule, and staff need reliable capacity, payments, and check-in records. Nets Up connects those experiences around shared organization, location, participant, and schedule data.

I grew up in public and private youth sports programs and now volunteer with a high school varsity football program. Those experiences inform the product. Conversations with prospective operators also shape what I build: for example, feedback about one-time registrations and team communication led to more emphasis on program discovery, rosters, shared schedules, and team chat.

## Three connected experiences

| Surface | What it does |
| --- | --- |
| **Mobile app** | Separate public-sports and organization maps; sport filters; nearby programs and activities; friends, invitations, direct and group messages; organization updates; team rosters and shared schedules; separate friend and check-in QR codes. |
| **Public registration portal** | Program and activity discovery, guest registration, booking workflows, checkout, persistent confirmations, receipts, and a QR code participants can present without installing the app. |
| **Staff web tool** | Organization and staff administration; facilities and spaces; programs, activities, memberships, reservations, POS and check-in; teams, guardians, leagues, recurring schedules, staff-entered results, reports, record imports/exports, and audit history. |

**Product stage:** Nets Up is an early-stage product seeking its first organization client. Demo organizations are fictional. This is a portfolio overview, not a claim of paid customer deployments or production payment volume. Payment scenarios below were validated in Stripe test mode.

## Architecture

```mermaid
flowchart LR
  Mobile["Mobile app · React Native / Expo"] --> API["Shared API · Node.js / Express"]
  Public["Public registration · Next.js / React"] --> API
  Staff["Staff web tool · Next.js / React"] --> API
  API --> DB["PostgreSQL · Prisma / Cloud SQL"]
  API --> Identity["Google Cloud Identity Platform"]
  API --> Stripe["Stripe Connect"]
  Stripe -->|Signed webhooks| API
  API --> Email["Resend · confirmations and receipts"]
```

The web tool and API are deployed on **Google Cloud Run**, with separate staging and production environments. **Secret Manager** and service-account permissions control access to credentials. **Cloud Logging, Monitoring, and Scheduler** support diagnostics, alerts, and recovery jobs.

| Area | Technologies |
| --- | --- |
| Languages | TypeScript, JavaScript, SQL, CSS |
| Mobile | React Native, Expo, React Navigation, React Native Maps, Expo Camera, Reanimated |
| Web | React, Next.js, Tailwind CSS, Leaflet, Stripe.js |
| API and data | Node.js, Express, REST APIs, PostgreSQL, Prisma ORM |
| Integrations | Stripe Connect and signed webhooks, Google Cloud Identity Platform, Resend |
| Delivery | Google Cloud Run, Cloud SQL, Secret Manager, IAM, Docker, PowerShell, Google Cloud CLI, Expo EAS Build/Submit |

## Engineering examples

### 1. Recovering a payment when the confirmation never loads

**Scenario:** A participant completes payment, then closes the browser or loses connectivity before seeing confirmation. A client-side error must not trigger a second charge or leave staff with an unexplained payment.

- Connect checkout to the original registration or booking record.
- Verify Stripe webhook signatures and resolve payment state on the server.
- Reconcile interrupted checkout through recovery workflows rather than assuming a failed screen means a failed payment.
- Use duplicate-submission protection and preserve receipt/refund history.

**Validation:** Stripe sandbox checkout, declines, successful 3D Secure authentication, refunds, receipt delivery, refreshed confirmations, browser testing, and physical iPhone/Safari checks. These checks exercise specific paths; they do not establish production payment volume.

### 2. Scheduling one practice series across staff and mobile

**Scenario:** Staff create four weekly practices, move one session, and cancel another. The coach should see the same schedule on an iPhone without four independent records to maintain manually.

- Support daily, weekly, bi-weekly, and monthly practices and meetings.
- Preview conflicts before saving.
- Let staff change or cancel one occurrence or all future occurrences.
- Share schedule data with the mobile app; league games reference both teams and reserve the selected space on the staff calendar.

**Validation:** Created a recurring series in staging and checked all four dates on a physical iPhone, then verified that a single-session time change and cancellation did not alter unrelated occurrences.

### 3. Protecting organization boundaries and operational records

**Scenario:** Two requests compete for the last program seat or the same facility slot, while different staff roles have different access.

- Scope data and staff actions to the organization and current role.
- Use database transactions and duplicate-request handling for competing writes.
- Preview imports, identify repeat source records, and preserve audit history for sensitive record changes.
- Retain valid on-screen records through transient connection failures and reject stale-workspace responses.

**Validation:** Integration tests against real staging PostgreSQL covered competing registrations/bookings, staff deactivation and role changes, foreign-organization denial, repeated imports, paginated exports, and persisted audit events. Disposable test organizations were removed afterward.

### 4. Operating and recovering the deployed system

- Separate readiness and liveness checks.
- Verify a new Cloud Run revision before routing traffic to it.
- Test alert delivery through an actual inbox confirmation.
- Run a point-in-time restore drill on a temporary Cloud SQL instance, compare the restored staging schema and representative record counts, and remove the temporary instance afterward.

**Scope:** The restore exercise verified recovery of the inspected staging data. It was not a production cutover or a guarantee of a customer-specific recovery objective. Municipal finance integrations, purchasing requirements, and independent accessibility acceptance remain organization-specific work.

## My role and development process

I own product direction, requirements, interface decisions, integration setup, test scenarios, release decisions, and troubleshooting. I use AI coding tools to implement and iterate, then validate behavior through focused automated checks, deployed browser exercises, and physical-device testing.

The FDE work I’m interested in is the same loop: understand an operator’s workflow, map it into a usable solution, connect the necessary systems, test failure paths, and explain the tradeoffs clearly. I’m happy to walk through these examples, including what is implemented, what was verified, and what still needs work.

## About this repository

This repository is a public product and engineering case study. The application source and operational configuration are maintained separately. It contains no customer records, credentials, or private deployment details.
