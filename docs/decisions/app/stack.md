# Stack

**Current decision:** TypeScript, React 19, Next.js (API routes), shadcn/ui, Tailwind, react-hook-form, TanStack Query, PostgreSQL with Prisma. A small Node worker handles email and reminders. Use the latest stable versions with no known security problem.

Rich text is stored as structured JSON, not raw HTML. Text blocks and fields use automatic text direction for right-to-left languages. Uploaded files are stored outside the web root and served only to signed-in people.

## Why

One language from screen to database, and a long-running server is already planned.

## Rejected

- A separate Express server: not needed until the Next.js API limits us.
- Plain JavaScript.

## Changes

- 2026-12-27: first decision.
