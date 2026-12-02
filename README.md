# Nets Up

Nets Up helps people discover sports and gives recreation organizations tools to manage registrations, schedules, and payments. I’m John Clark, the founder and product developer. I built and released the mobile app and built the public registration and staff tools using an AI-assisted development workflow.

[Download Nets Up on the App Store](https://apps.apple.com/us/app/nets-up/id6790268025) · [Visit the Nets Up website](https://netsupapp.com/)

## Architecture

The mobile app, public registration pages, and staff tools share an API and data model. That lets staff manage programs and schedules while participants discover and register for them through separate interfaces.

```mermaid
flowchart LR
    Mobile["Mobile app · React Native / Expo"] --> API["Shared API · Node.js / Express"]
    Web["Public registration and staff tools · Next.js"] --> API
    API --> DB["PostgreSQL · Prisma / Cloud SQL"]
    API --> Stripe["Stripe Connect · checkout and refunds"]
    Stripe -->|Signed payment events| API
```

The web app and API run on Google Cloud Run, with separate staging and production environments. Google Cloud Identity Platform handles sign-in, and Cloud SQL hosts PostgreSQL.

## Stripe payment recovery

**Scenario.** A participant pays for a registration, then closes the app or loses connectivity before the confirmation screen loads. The payment may have succeeded even though the participant never saw the result.

1. **Start checkout.** Nets Up connects the registration to Stripe Connect checkout so the payment can be matched to the original registration.
2. **Confirm on the server.** The shared API processes signed Stripe webhooks. Payment confirmation can reach the backend even if the participant never returns to the confirmation screen.
3. **Recover the registration.** When checkout is interrupted, the recovery workflow reconciles the payment and registration records. The goal is to resolve the original registration without asking the participant to pay again.

I used integration tests, browser testing, and physical iPhone testing to validate releases. I’m happy to walk through the tradeoffs behind the payment flow and how I tested the interrupted checkout path.
