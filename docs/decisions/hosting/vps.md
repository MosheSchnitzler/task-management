# Host on one small VPS

**Current decision:** A new VPS on the US East Coast runs a long-running Next.js server, a background worker and PostgreSQL. A test copy runs on the same server with its own database, port, address and keys, limited memory and processor, fake data only, not public. The live address is `tasks.yiddish.software`.

## Why

The app has a login, daily use and background jobs (grouped email, due date reminders). Serverless functions start slowly and do not suit this. A new server keeps it apart from other services.

## Rejected

- Vercel or Cloudflare Workers: cloud functions.
- The existing server that runs other tools: the owner wants a separate one.
- A hosted database: extra cost, not needed at this size.

## Rules

- HTTPS with automatic renewal. Firewall opens only needed ports. Database not open to the internet.
- SSH with keys only, automatic security updates, automatic restart.
- Uptime check from outside, alerts by email.
- Daily encrypted backup to Google Drive (database and uploaded files), tested restore, backup before each migration.
- PostHog for crash and audit logs. No passwords, secrets or sensitive personal data.

## Deploy commands

To be added by the first team.

## Changes

- 2026-12-27: first decision.
