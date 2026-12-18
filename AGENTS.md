# math-board: a chalkboard a terminal tutor draws on

A view-only blackboard in the browser that a terminal agent draws on while it teaches. It is an
extension for pi, and the same tools run as an MCP server for other clients. There is also a
macOS viewer app. `README.md` is the user guide; `docs/design.md` has the reasons.

This repository is public. Keep this file free of anything private.

## Where context lives

- `CONTRIBUTING.md`: the working rules. `CHANGELOG.md`: what changed and when.
  `SECURITY.md`: the threat model.
- The maintainer's status notes live in a private knowledge base (gbrain: search "math-board").
  Outside contributors can ignore that.

## Layout

- `tools.mjs`: the one implementation of tool schemas, descriptions and handlers.
- `index.ts` (pi) and `mcp/server.mjs` (MCP): thin adapters over `tools.mjs`.
- `server.mjs`: the local board server. `browser/` is the page source; `public/` is built output.
- `app/`: the macOS viewer. `test/`: unit, browser and load suites.

## Run and test

```sh
npm ci
npm test
npm run test:browser
npm run test:load
npm run typecheck
```

CI runs the same three suites. Run them before opening a PR.

## Rules

- Tests before features: write the failing test first. A bug fix comes with its test.
- One implementation: change tools in `tools.mjs`; keep both adapters thin and in step.
- Keep the safety rules in `CONTRIBUTING.md`: the page stays view-only, the server stays on
  loopback with its token, Host and Origin checks, and model input stays data (no `eval`, no
  `innerHTML`).
- `.data/` holds local boards and is ignored. Never commit it.
- Releases follow `CONTRIBUTING.md` ("Mac app releases"). Do not tag or publish without the
  maintainer.
