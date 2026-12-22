# Fixes

## Bug 1: Missing comma in ServiceRequest schema
- File: src/models/ServiceRequest.js
- Why it happened: The `priority` field definition was missing a trailing comma before `status`, causing a syntax error on startup, tests, and linting.
- Fix: Added the missing comma at the end of the `priority` property.

## Bug 2: Assignment instead of comparison in `requireAdmin`
- File: src/middleware/auth.js
- Why it happened: `if (req.user.role = 'admin')` used `=` instead of `===`, which overwrote every logged-in user's role to `'admin'` and bypassed admin authorization.
- Fix: Changed the assignment operator `=` to strict equality `===`.

## Bug 3: Missing ownership check on `GET /api/requests/:id`
- File: src/routes/requests.js
- Why it happened: The `GET /:id` route returned any found request without calling `isOwnerOrAdmin`, allowing students to read other students' requests.
- Fix: Added an `isOwnerOrAdmin(req.user, request)` check that returns `403` when a student tries to view someone else's request.

## Bug 4: Workflow allowed skipping status steps
- File: src/utils/workflow.js
- Why it happened: `canTransition` returned `next > current`, allowing a request to jump across multiple stages instead of moving forward one step at a time.
- Fix: Changed the condition to `next === current + 1`.

## Bug 5: Unresolved stats included `Closed` requests
- File: src/routes/requests.js
- Why it happened: `GET /api/requests/stats/unresolved-by-category` matched `{ status: { $ne: 'Resolved' } }`, which only excluded `Resolved` and wrongly counted `Closed` requests as open.
- Fix: Updated the `$match` filter to `{ status: { $nin: ['Resolved', 'Closed'] } }` so both finished statuses are excluded.

## Bug 6: Password hash exposed in user responses
- File: src/models/User.js
- Why it happened: User documents serialized to JSON included the `password` field, leaking the bcrypt hash in `/api/auth/register`, `/api/auth/login`, and `/api/auth/me`.
- Fix: Added a `toJSON` transform on `userSchema` that deletes `ret.password` before sending user objects in responses.

## Bug 7: Error handler leaked stack traces and returned 500 on invalid IDs
- File: src/middleware/errorHandler.js
- Why it happened: The error middleware always sent `stack: err.stack` (and raw 500 messages) in JSON responses, and did not handle Mongoose `CastError` or `ValidationError` as `400`.
- Fix: Returned `400` for `CastError` and `ValidationError`, removed `stack` from responses, and returned a generic `'Internal server error'` message for `500` errors.

## Warning 1: Duplicate Mongoose index on `email`
- File: src/models/User.js
- Why it happened: `email` had `unique: true` in the schema definition and was also indexed again with `userSchema.index({ email: 1 }, { unique: true })`, triggering a Mongoose duplicate schema index warning.
- Fix: Removed the redundant `userSchema.index({ email: 1 }, { unique: true })` call.
