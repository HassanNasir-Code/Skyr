<!-- Fictional example. TaskFlow, its commits and its test results are invented. -->

# Project Handoff

> **Receiving agent:** check this document against the project before changing anything. Where they disagree, trust the project. Then continue from the first item in Recommended Next Steps.

## Project Overview

- Project name: TaskFlow
- Final goal: A web application that lets users create, organise and track tasks.
- Current development stage: MVP development
- Written on, and by which agent: 21 December 2026, Claude Code. Handing over to Codex.

## Repository State

- Branch and latest commit: `task-editing` at `4f1c2ab` ("Add task editor form")
- Uncommitted changes, and why: `server/routes/tasks.ts` has a half-written `PATCH /tasks/:id` route. It compiles but does not save yet.
- Open pull requests or issues: None

## Completed Tasks

- Created the dashboard interface.
- Implemented task creation and deletion.
- Set up the SQLite database and connected the frontend to the API.

## Current Tasks

- Task: Edit an existing task
- Done so far: The form in `TaskEditor.tsx` opens with the task's current values.
- Still missing: The Save button sends a request, but the server does not write it to the database.

## Pending Tasks

- Implement user authentication.
- Add task filtering and sorting.
- Improve mobile responsiveness.
- Prepare deployment documentation.

## Technical Decisions

- Decision: Use SQLite.
- Reasoning: It needs no setup for local development. The user is happy to revisit this before launch.
- Decision: Keep the frontend and backend separate.
- Reasoning: The user plans to add a mobile app that uses the same API.

## Failed Attempts

- Tried: Saving the completion status in the browser with `localStorage`.
- Why it did not work: The status was lost on other devices, so it has to be stored in the database.

## Known Issues and Blockers

- A task's completion status is lost when the page is refreshed. The cause is the same missing database write as the editing problem.

## Relevant Files

- `src/components/TaskEditor.tsx`: the editing form
- `server/routes/tasks.ts`: the unfinished `PATCH` route
- `server/database.ts`: `createTask` shows the pattern to follow for writing to the database

## Testing Status

- Command to run the tests: None yet. Start the app with `npm run dev`.
- Verified this session: Creating and deleting a task both survive a page refresh. Completing a task does not.
- Assumed or not tested: Mobile layout.

## Recommended Next Steps

1. In `server/database.ts`, add `updateTask`, following `createTask`. Call it from the `PATCH` route in `server/routes/tasks.ts`. It works when an edited title is still there after a refresh.
2. Send the completion checkbox through the same route. It works when a completed task stays completed after a refresh.
3. Add automated tests for creating, editing, completing and deleting a task before starting authentication.

## Additional Context and Guidance

- The user prefers small commits, one per feature.
- `SESSION_SECRET` in `.env` is already set for the authentication work. Ask the user for its value if you need it.
