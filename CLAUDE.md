# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A small Express JSON API (users + health check) used as the starter project for a Claude Code course. Later course projects build on this repo.
    
## Commands

- `npm run dev` - start the API on http://localhost:3000 with auto-reload (`node --watch`)
- `npm test` - run all tests with Node's built-in runner (`node --test`)
- `node --test tests/users.test.js` - run one test file
- `node --test --test-name-pattern="404"` - run tests whose name matches a pattern
- `npm run lint` - ESLint (`eslint:recommended`)

CI (`.github/workflows/ci.yml`) runs `npm install`, `npm run lint`, `npm test` on Node 22 for every push and PR. Both must pass.

## Architecture

- `server.js` builds the Express app, mounts one router per resource (`/users`, `/health`), and exports `app`. It only calls `listen()` when run directly (`require.main === module`), so tests import `app` without opening a port.
- `routes/<resource>.js` - one `express.Router()` per resource. Routes handle validation and HTTP status codes only.
- `db/store.js` - the only data layer. An in-memory array behind `getAllUsers`, `getUserById`, `createUser`. Data resets on restart, and module state is shared across all tests in a run.
- `tests/*.test.js` - `node:test` + `node:assert` + `supertest` against the exported `app`.

## Conventions

- CommonJS only: `require` / `module.exports`, not `import` / `export` (ESLint is set to `sourceType: "script"`).
- Routes never touch the data directly; add a function to `db/store.js` and call it from the route.
- Errors are JSON `{ "error": "<message>" }` with the right status (400 for bad input, 404 for missing). Successful creates return 201.
- Route params arrive as strings; convert ids with `Number(req.params.id)` before calling the store.
- New resources get their own file in `routes/` and a matching `app.use("/<resource>", ...)` line in `server.js`.
- Tests use `node:test` and `supertest`, not Jest or Mocha.

## Working with me

- I'm new to coding (coming from vibecoding). Before changing any file, explain in plain language what you'll change and why.
- After running a command, briefly explain what the output means.
- Define technical terms the first time you use them.

## Scope

- Don't modify app code (`server.js`, `routes/`, `db/`) unless I explicitly ask. This repo is for practicing Claude Code setup, not changing the app.
- After any change, run `npm test` and `npm run lint` and show me whether they pass.