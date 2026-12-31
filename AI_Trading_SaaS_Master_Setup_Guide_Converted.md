AI Trading Setup Monitoring SaaS --- Build Master Guide

1.  Project objective

Build a production-oriented, multi-tenant SaaS web platform for traders.

Each customer can connect their own Telegram bot and one or more AI API

providers, teach the platform their trading strategies, approve

structured strategy rules, and receive Telegram alerts when those rules

match live market data.

\*\*This is an alerting and monitoring platform, not an auto-trading

bot.\*\* It must never place, modify, or close trades. It must not claim

that an alert is a guaranteed trading signal. The trader makes the final

decision.

2.  Required technology and deployment • Frontend: Next.js + TypeScript.

• Backend API: Python + FastAPI.

• Database and authentication: Supabase (PostgreSQL + Supabase Auth).

• Background processing: Redis + Celery, or a well-justified

equivalent.

• Market monitoring workers: Python.

• Messaging: Telegram Bot API.

• Hosting: VPS. The web app, API, workers, scheduler, and Redis should

be deployable with Docker Compose.

• Reverse proxy and TLS: Nginx or Caddy with HTTPS.

• File storage: Supabase Storage for user-uploaded screenshots and

strategy learning materials, with private buckets and signed access.

• Secrets: encrypted server-side storage; never expose secrets to the

browser or logs.

Do not replace Supabase with another database. Do not deploy the

monitoring workers as short-lived serverless functions. The VPS must

support continuously running workers.

3.  Multi-tenant accounts and security Implement: - Signup, login,
    logout, password reset, and verified

sessions. - User-owned strategies, alerts, integrations, preferences,

subscriptions, invoices, and uploaded files. - Strict tenant isolation.

Every user-owned record must include an owner/user ID and be authorized

server-side. - Supabase Row Level Security (RLS) policies for user

data. - A server-only admin role and protected admin routes. Never trust

a role supplied by the client. - Secure handling of uploaded files and

signed URLs. - Rate limits, input validation, audit logs, safe error

messages, and protection against IDOR. - Encrypt Telegram bot tokens and

AI provider API keys at rest using a server-side encryption key held

outside the database. Show masked values only. - Never log raw API keys,

bot tokens, authorization headers, or sensitive user content.

4.  AI provider integration --- flexible provider system

Users may use different AI providers. Do not hard-code the product to

Gemini or OpenAI.

Create a provider adapter architecture: - A common internal interface

for listing/validating models where supported, sending chat requests,

and handling structured outputs. - Built-in adapters for popular

providers where feasible. - An OpenAI-compatible API adapter for

providers that support that protocol. - A Custom API configuration

option for other providers, allowing the user to enter a base URL,

endpoint, model name, authentication method, required headers, and

request/response mapping where supported. - Support API-key and

bearer-token authentication initially. Add OAuth or other authentication

only for providers whose documented flow supports it. -

Provider-specific capabilities must be represented honestly. Not every

API supports image input, video input, tool calling, JSON schema output,

or the same context length. - For screenshot analysis, use a

provider/model that supports image input. - For video, do not assume

every provider accepts video URLs or raw video. Where unsupported,

extract permitted frames/audio or ask the user for a supported format,

then clearly disclose the limitation. - Provide a connection test, model

selection, timeout handling, retry policy, rate-limit handling,

usage/error status, and clear diagnostics. - Let the user choose a

default provider/model per task if multiple providers are connected. -

Never promise that literally every API will work. The system should
support common standards and configurable custom APIs, while documenting

unsupported protocols and capabilities. - Keep all provider calls on the

backend. Never send provider secrets to frontend JavaScript.

Suggested internal provider contract: 1. validate_connection 2.

list_models (optional; provider may not support it) 3. chat 4.

chat_with_images (optional capability) 5. generate_structured_output

(native or validated fallback) 6. get_usage (optional capability)

5.  Telegram integration

Each user can connect a Telegram bot using their own bot token.

Implement: - Token validation and connection status. - Secure token

storage and masked display. - A clear onboarding flow explaining how to

create a bot and obtain its token. - Bind the Telegram chat/user

identity to the correct authenticated platform account using a secure

verification code or deep-link flow. - Commands or menu actions for

account status, strategy list, strategy enable/disable, monitoring

enable/disable, and help. - Alerts only for the strategies and markets

the user has enabled. - Prevent one user's bot configuration, chat ID,

alerts, or data from being accessible to another user. - Disconnect and

rotate-token flows. - Telegram delivery retries, deduplication, and

delivery status.

6.  Strategy learning and approval workflow

Users can create multiple named strategies (Strategy 1, Strategy 2,

etc.) and teach the AI using: - Text explanations. - Chart

screenshots/images. - Video files or links, subject to provider

capability and safe processing.

The AI must convert the material into an explicit, versioned,

machine-readable rule specification. The workflow must be:

1.  User provides strategy material.

2.  AI asks targeted questions when rules are ambiguous.

3.  AI drafts a structured rule specification.

4.  User reviews and approves the exact version.

5.  The platform validates whether the rules can be evaluated from

available market data.

6.  Backtesting or historical replay is performed where data is
    available.

7.  Show sample matches, missed matches where measurable, and

limitations.

8.  Only then can the user activate live monitoring.

Do not infer missing entry conditions, timeframes, candle rules,

indicators, or thresholds silently. Do not activate unapproved rules.

Keep version history and allow rollback.

7.  Market data and monitoring engine

Build a market-data provider abstraction. Do not assume one provider

covers every asset or broker.

Requirements: - Start with a configurable market-data integration;

support additional providers through adapters. - Verify licensing, API

terms, rate limits, symbol naming, time zones, candle completeness, and

historical data availability before production. - Allow user selection

of supported symbols/markets and timeframes. - Explain that different

brokers/data vendors may have different prices and candle boundaries. -

Validate the selected data feed against the user's intended broker where

possible. - Workers continuously evaluate active, approved strategies

against market data. - Avoid making an LLM request on every candle. Use

deterministic, testable rule evaluation for monitoring. - Use queues,

batching, caching, and per-provider rate limits. - Handle reconnects,

missing candles, duplicate events, delayed data, worker restarts, and

provider outages. - Record each alert with strategy version, symbol,

timeframe, event time, data source, and reason/rule conditions. - Use

idempotency keys so the same event does not create repeated alerts. -

Provide monitoring health and last-data-update indicators.

The platform must not represent delayed or unavailable data as live.

Show data-source and delay status.

8.  User dashboard

Include: - Overview of monitoring state. - Strategy list and

per-strategy status. - Create/edit/duplicate/archive strategy. -

Approval and version history. - Market, symbol, timeframe, and

monitoring controls. - Telegram connection and test message. - AI

provider/API connections, model selection, and connection tests. - Alert
history and delivery status. - Subscription status and expiry. - Account

and security settings.

9.  Owner-only admin dashboard

Admin must be able to: - Search, view, activate, suspend, or restrict

users. - See registration date and account status. - See whether

Telegram is connected (never reveal raw token). - See AI provider name,

masked key status, and connection health (never reveal raw key). - View

plan, subscription start/end dates, expiry, payment state, and usage

summaries. - Create or change plans, extend subscriptions, grant

time-limited complimentary access, suspend, reactivate, or cancel

access. - Manage invoices and manually verify payments. - Configure

renewal contact information: WhatsApp, Telegram, email, booking/payment

link, and instructions. - View system health, worker status, queue

depth, market-data status, provider errors, and audit logs.

Admin actions must be audited with actor, timestamp, target user, and

change. Admin must not be able to read user API secrets.

10. Subscription and access enforcement

Subscription expiry must be enforced on the backend, not just hidden in

the UI.

When a subscription expires: - Mark it expired automatically using a

scheduled job and server-side checks. - Block paid monitoring, strategy

execution, and new alert delivery. - Keep login available so the user

can see the expired state and renewal instructions. - Do not delete user

strategies or history. - Provide a renewal page with admin-configured

contact links. - Admin can extend, grant complimentary access for a

defined period, change plan, reactivate, or suspend. - Define a clear

policy for whether existing queued alerts are discarded or held; do not

deliver stale alerts after expiry. - Use server-side entitlement checks

on all protected API and worker operations.

11. Payments and invoices

Initial version may use manual payment: - User sees plan and payment

instructions. - User submits payment reference/transaction ID and
relevant details. - Admin reviews and confirms or rejects. - Confirmed

payment activates or extends the subscription. - Store invoice and

payment audit history. - Do not mark payment successful based only on

user submission.

Keep payment gateway integration as a future extension point.

12. Reliability, observability, and testing

Implement: - Structured logs with secret redaction. - Error tracking and

health endpoints. - Worker heartbeat and queue monitoring. - Database

backups and restore procedure. - Automated tests for authentication,

tenant isolation, RLS, subscription expiry, provider adapters, Telegram

ownership, strategy rules, alert deduplication, and admin permissions. -

Load tests for multiple users and active strategies. - Staging

environment separate from production. - Database migrations and

seed/demo data. - Clear deployment and rollback instructions.

13. Build order

Build in phases, but design the database and security boundaries for

multi-tenancy from the beginning:

1.  Repository structure, environment configuration, Docker Compose,

Supabase project connection.

2.  Authentication, profiles, roles, RLS, and protected routes.

3.  User dashboard shell and owner-only admin shell.

4.  Subscription, plans, invoices, and entitlement enforcement.

5.  Telegram connection and secure account linking.

6.  AI provider adapter framework and connection tests.

7.  AI chat and strategy draft/version/approval workflow.

8.  Market-data adapter and historical data validation.

9.  Deterministic strategy rule engine and replay/backtesting.

10. Background workers, scheduling, and live monitoring.

11. Telegram alert delivery, retries, and deduplication.

12. Admin monitoring, audit logs, security review, and production

deployment.

Do not fake completed integrations. Use clearly labelled mock/demo mode

until a real provider is configured and tested. 14. Required
deliverables from the coding agent

Before implementation: - Inspect the environment and available tools. -

Propose a concise architecture and folder structure. - Identify required

Supabase project settings and VPS environment variables. - Identify

unresolved choices without blocking unrelated foundation work.

During implementation: - Build working features in small phases. - Run

tests, lint, type checks, and production builds. - Fix errors before

moving to the next phase. - Keep a README.md, .env.example with

placeholders only, database migrations, and deployment guide. - Never

commit real secrets. - Report exactly what works, what is mocked, and

what remains.

At each milestone, provide: - Files created/changed. - Commands to

run. - Environment variables required. - Tests run and results. - Manual

verification steps.

15. Master prompt to give the cloud coding agent

You are a senior full-stack SaaS architect and implementation engineer.

Build the project described in this guide as a secure, scalable,

multi-tenant AI Trading Setup Monitoring SaaS.

Treat this document as the source of truth. Do not silently change the

product scope or replace the required stack. Use Next.js + TypeScript

for the frontend, FastAPI + Python for the backend, Supabase PostgreSQL

and Supabase Auth for database/authentication, Redis + Celery (or

explain a technically necessary equivalent) for background jobs,

Telegram Bot API for alerts, and Docker Compose deployment on a VPS.

First inspect the available workspace and tools. Then produce the

architecture, folder structure, data model, security model,

implementation phases, and a short list of genuinely blocking questions.

Do not ask me to repeat requirements already present here. Start with

the foundation and implement incrementally. Do not attempt to generate

the entire system in one untested pass.

The system is alert-only and must never execute trades. Enforce

multi-tenant isolation, Supabase RLS, server-side authorization,

encrypted secrets, admin-only controls, subscription expiry checks, and

audit logs. Build the flexible AI provider adapter system described
above: common providers, OpenAI-compatible endpoints, and configurable

custom APIs where technically supported. Clearly document

provider-specific capabilities; never promise universal compatibility.

AI-generated strategies must be explicit, versioned, validated, approved

by the user, and testable before activation. Live monitoring must use

deterministic rule evaluation rather than an LLM call on every candle.

Market data must be licensed and verified; do not scrape websites or

invent API access. Telegram alerts must be isolated by user and

deduplicated.

Do not use fake success states. If credentials or external services are

missing, implement the integration boundary, provide .env.example

placeholders and setup instructions, and mark the feature as pending

configuration. Never expose secrets in frontend code, logs, screenshots,

or admin views.

Work phase by phase. After each phase, run relevant tests, lint, type

checks, and build checks; fix failures; then report the exact completed

status and the next step. Keep the project runnable and maintain

documentation throughout. 
