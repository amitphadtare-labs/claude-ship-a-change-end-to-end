# Notes: PUT /users/:id

## Plan

The goal was to add an endpoint that updates an existing user. I planned it first, in read-only plan mode, and only started coding after the plan was approved.

The approach touches two files and adds no new packages:

- **`db/store.js`** gets a new `updateUser(id, { name, email })` function. The store had no update function before. It reuses the existing `getUserById`. If no user has that id, it returns `undefined`. Otherwise it replaces the user's name and email and returns the updated user.
- **`routes/users.js`** gets a new `PUT /users/:id` route that follows the style of the existing POST and GET routes:
  1. Convert the id from the URL to a number.
  2. **Validate the input.** Both `name` and `email` must be present and non-empty. If not, respond with **400** and `{"error":"name and email are required"}`. This is the same rule POST already uses. The check runs before the user lookup, so a bad body returns 400 even for an id that does not exist.
  3. **Look up and update the user** through `store.updateUser`. All data access goes through `db/store.js`.
  4. If the store returns nothing, respond with **404** and `{"error":"User not found"}`, the same message GET uses.
  5. Otherwise respond with **200** and the updated user.

I did not add extra checks such as string types or email format. POST does not have them, and they were outside the requirements.

## Model

Claude Sonnet 5.5 (`claude-sonnet-5-5`) was selected for the implementation.

## Commit split

Two commits on the branch `feature/update-user`:

1. **Feature implementation:** `db/store.js` and `routes/users.js`.
2. **Project notes:** `NOTES.md`.

No test files are part of either commit. They were not modified.

## Review findings

The first full `npm test` run after the implementation passed all three tests in `tests/update-user.test.js` and all the existing application tests (health, list users, get user, create user). Two tests in `tests/notes.test.js` failed, because `NOTES.md` did not exist yet. My plan had missed that this file was required. This was identified during the test review, and this file is the fix.

Lint (`npm run lint`) reported no problems, and `git diff --stat main -- tests/` showed that no test files had changed.
