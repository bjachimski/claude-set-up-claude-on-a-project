# Notes

## CLAUDE.md

**What I put in:** the commands used most often, four conventions, and a short map of the project. The conventions are the places where Claude could plausibly guess wrong: using ES modules instead of CommonJS, reaching for Jest instead of `node:test`, returning errors in a different shape, or keeping data in a route file instead of going through `db/store.js`. I also noted why `server.js` only listens when run directly, because changing that would affect the tests.

**What I left out:** a list of endpoints and the user fields, since Claude can read those in the code and the list would go out of date. I also left out style rules that ESLint already checks, setup steps that are in the README, one-off tasks, and anything from `.env`. The file loads in every session, so each line should be worth reading every time.

## Permission rules

- **Allow:** `npm test` and `npm run lint`. They are safe and run often, so approving them each time only slows things down.
- **Ask:** `git push`, because it makes work visible to other people.
- **Deny:** reading `.env`, and force-pushing.

The command rules are listed for both Bash and PowerShell because Claude Code can use either on Windows.

**Without the deny rules:** Claude could read real secrets from `.env` into the conversation, and from there they could end up in code, logs or a commit. A force-push could overwrite commits on the remote, including someone else's work.

**Known limit:** the force-push rule only matches when the flag comes straight after `git push`. `git push origin main --force` is not denied, but it still triggers the ask rule.

## .gitignore fix

The entries after `node_modules/` were indented, and Git treats leading spaces as part of the name, so `.env` and `.claude/settings.local.json` were not actually ignored. I removed the spaces and confirmed both are ignored now with `git check-ignore`.

## Verification

### `/memory`

  ❯ Auto-memory  on
    for every project on this computer that has no setting of its own

  ❯ Project instructions   Checked in at ./CLAUDE.md
    User instructions      Saved in ~/.claude/CLAUDE.md
    Open auto-memory folder

### `/permissions`

`/permissions` showed these rules, matching `.claude/settings.json`, each listed for both Bash and PowerShell except the `Read` rule:

- **Allow:** `npm test:*`, `npm run lint:*`
- **Ask:** `git push:*`
- **Deny:** `Read(./.env)`, `git push --force:*`, `git push -f:*`

### "How do I run the tests here?"

Run all the tests from the project root:

npm test

To run a single test file:

node --test tests/users.test.js

If you haven't installed the dependencies yet, run npm install first. You don't need to start the server, because the tests import app directly.

CI also runs the linter on every push, so it's worth running npm run lint before you push.