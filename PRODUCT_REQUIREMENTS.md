# Product requirements
Scope is equivalent publicly documented functionality of SuperProfile, not exact visual replication. All features below are backlog unless explicitly marked in PROJECT_STATUS.md.

## Public website
Home, automation, store, products, courses, communities, webinars, bookings, lead magnets, smart links, AI, pricing, partners, blog, help, sign-up/login, privacy/terms, early access. Original design, accessible/mobile-first, clear proposed versus live features.

## Core account and workspace
Email registration/verification, creator onboarding (niche, goals, profile), sessions, multi-tenant workspace, owner/member roles, account settings, plan entitlements, account deletion, consent records, Instagram connection and disconnect. Admin role isolated from creator roles.

## Automation (first production milestone)
Official Instagram professional-account OAuth; retrieve eligible posts/reels; configurable specific/all/next post triggers when supported; comments, incoming keyword messages, story replies/mentions, live comments; included/excluded keywords; text, approved rich message types, links/buttons, variables; public comment replies; follow prompts/checks where supported; email opt-in; eligible follow-up messages; DM menu, icebreakers; multiple linked accounts; Messenger extension; draft/publish/pause/edit; delivery logs and analytics.
Require explicit eligibility and platform rules per event, deduplication, idempotency, retry with backoff, queue health, error reasons, pause control, messaging-window enforcement, token rotation/revocation, no cold outreach. Follow checks and messaging capabilities must be validated against current official API support.
MVP acceptance: creator signs in, connects an eligible test account, configures one keyword rule for an owned reel, verifies authorized event processing and one eligible reply, views truthful logs, pauses rule, disconnects account. Test mismatches, duplicates, expired tokens and account isolation.

## Creator storefront and audience
Custom public profile URL, ordered links and product cards, profile photo/bio/theme, responsive rendering, preview/publish, click analytics; smart short links and appropriate in-app link handling; lead magnets with opt-in forms/download delivery; contacts, tags, segments, export, deletion; email campaign and automated email tools with unsubscribe and consent.

## Monetization
Digital downloads, secure post-purchase delivery, locked content, payment links, product bundles and checkout upsells; one-time and recurring plans; order history and receipts; refunds and reconciliation.
Courses: modules, lessons, drip schedules, quizzes, assignments, certificates, live classes.
Events: free/paid registrations, tickets, check-in, reminders, Zoom or meeting links.
Bookings: availability/time zones, calendar sync, rescheduling/cancellation and meeting links.
Telegram/Discord memberships: grant/remove access based on valid subscriptions with provider permissions.
Payment provider supports INR/UPI/cards as available, verified webhooks and idempotent reconciliation. Marketplace payouts/creator KYC and settlement subject to provider approvals. Do not hold customer funds directly by default.

## Social management and AI
Instagram feed photos, carousels, Reels and Stories scheduling; calendar/grid preview, caption templates, first comments, supported collaborators and accessibility metadata; attach eligible automation to scheduled post; Facebook Page and LinkedIn scheduling later.
Comment moderation with reviewable rules; brand collaboration inbox and qualification; AI assistant for drafts, captions, analytics and creator tasks; lead qualifier with creator-defined criteria, consent and manual takeover; MCP integration with scoped permissions and confirmation for external changes.
Agency/brand workspace, delegated creator authorization, campaigns and performance.

## Admin, reliability, and growth
Founder dashboard: creators, plans, subscriptions, MRR, account connection status, automation health, support, transaction reconciliation, referral commissions, errors and usage. Avoid unnecessary exposure of private messages/PII.
Referral/affiliate links and commission ledger, plan gating, truthful analytics, notification settings.
Accessibility, tenant isolation, audit logs, backups, rollback, monitoring, data retention/deletion and privacy requirements.

## Commercial assumptions
Proposed pricing experiments only: free core tier, Creator around ₹299/month, agency around ₹999–1499/month. No final pricing or limits approved. Validate infrastructure economics and willingness to pay; no promised unlimited capacity or guaranteed results.
