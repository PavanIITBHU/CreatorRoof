# Proposed production architecture
This is a recommendation, not an existing implementation. Validate framework/hosting choices before committing; keep architecture manageable for a non-technical founder.

- Frontend: TypeScript + Next.js, React, Tailwind, original accessible UI.
- Backend: Node.js modular API (NestJS or simpler Next.js API if appropriate), separate worker as needed.
- Database and identity: PostgreSQL/Supabase, migrations, role-based access and tenant-aware policies; server-side authorization for all access.
- Async jobs: Redis/BullMQ or managed equivalent, idempotent event processing and dead-letter handling.
- Integrations: Meta Instagram Login and official APIs, later Messenger, supported publishing and other providers. Verify current API docs and app review before connecting external creators.
- Storage: managed object storage, signed downloads, upload restrictions and per-tenant authorization.
- Payments: Razorpay or other approved provider, provider-hosted checkout, validated callbacks and ledger; marketplace payouts need separate approval.
- AI: OpenAI API with usage budget, creator-controlled context, consent, data minimization and approval for publishing.
- Hosting: Vercel/Railway/Supabase or suitable alternatives, separate staging/production. DNS and custom domains pending.
- Observability: structured redacted logs, Sentry or equivalent, uptime checks, metrics, alerts, backup testing and CI.

Conceptual entities: users, workspaces, memberships, connected_accounts, encrypted_token_refs, automation_rules, rule_versions, inbound_events, jobs, delivery_attempts, contacts, consents, links, products, assets, orders, payments, subscriptions, courses, lessons, appointments, events, membership_grants, referrals, audit_events.
Use unique keys for provider event deduplication and logical send idempotency. Scope records and queries by workspace. Avoid logging secrets or message bodies unnecessarily.

Core flow: authorized webhook -> verify authenticity -> durable event record -> queue -> resolve correct workspace/account -> evaluate active rule and messaging eligibility -> authorized API request -> delivery result and analytics. Handle retries, rate limits and irreversible external effects carefully.

Deployment: private repo, reviewed changes, automated tests, staging smoke tests, versioned production deployment, rollback. Never treat the existing static demo as production.
