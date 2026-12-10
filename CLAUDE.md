# CLAUDE.md

## Commands
- install: `npm ci`
- test: `npm test` (must pass before you open a PR)
- lint: `npm run lint`

## Rules
- Semicolons everywhere, enforced by eslint. Don't argue with the linter.
- Don't edit existing tests to make them pass. Add new ones.
- Touch only files under `src/` unless the task says otherwise.

## Where things are
- `src/api/` HTTP handlers, `src/core/` logic, `test/` tests
