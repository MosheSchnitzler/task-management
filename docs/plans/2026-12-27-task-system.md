# Plan: team task system

## Goal

A task system that a team of about 5 people uses every day, at `tasks.yiddish.software`.

## Users and access

- Invite only. No public sign-up. Sign-in with email and password.
- Admin: invites and removes people, and does everything a member does.
- Member: does everything with projects and tasks.
- Everyone sees all tasks.
- A removed person loses access at once. Their past tasks and comments stay. Their open tasks show that they need a new person.

## Tasks

- Tasks belong to projects. Views: list and board. Statuses: To do, In progress, Done.
- A task has a title, status, due date, several assignees, followers, attachments and comments.
- Description: rich text with headings, paragraphs, bold, italic, ordered lists, unordered lists and checklists.
- The list and board show checklist progress (for example "3 of 5 done"). People can tick items there without opening the task.
- Attachments: files and pictures on tasks and comments, 10 MB each.
- Comments can mention teammates.

## Notifications

- Channels: a notification bar in the app, and email.
- Automatic followers: creator, assignees, commenters and mentioned people. Each person can unfollow.
- A mention notifies the mentioned person.
- Followers are told about: new comment, status change, due date change, assignee change, description edit.
- A checkbox tick sends nothing. People are never told about their own actions.
- Email: changes to one task are grouped over about 5 minutes. Each person has one switch that turns all email off. In-app notifications stay on.
- Due date reminders go to assignees the day before and on the day.

## Language and look

- Screens are in English. Typed Yiddish or Hebrew text shows right to left, per paragraph and field.
- Look "A": calm, compact, dense list. White main area, light grey sidebar, thin dividers, indigo accent (about `#4F55C4`), task panel on the right.
- Works on desktop and phone width.
- No logo.

## Hosting

- A new small VPS on the US East Coast, with a live copy and a test copy.
- PostgreSQL on the same server.
- Encrypted daily backup to Google Drive.
- Crash logs and audit logs in PostHog.
- Alerts (app down, crashes) go by email to the admin.

## Data and connections

- No data to import.
- Services: an email sending service, PostHog, Google Drive (backups), an uptime check.

## Items

1. People can be invited, sign in and be removed (app skeleton, roles, look A shell, first deploy, backups, alerts, test environment).
2. People can make projects and tasks, with status, due date and assignees, in a grouped list and a task panel.
3. People can see and move tasks on a board.
4. Task descriptions take rich text and checklists, with progress and ticking from the list and board.
5. People can attach files to tasks.
6. People can comment, attach files to comments and mention teammates.
7. People can follow tasks and see notifications in the app.
8. People get email notifications and due date reminders, and can turn email off.

Each item depends on the one before it. One team works at a time.

## Out of scope

Phone app, data import, outside connections, sharing with people without an account, health information, Yiddish screens.
