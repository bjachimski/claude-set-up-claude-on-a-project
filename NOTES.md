# Notes

## CLAUDE.md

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

showed the expected setup

### `/permissions`

showed the expected setup

### "How do I run the tests here?"

Run all the tests from the project root:

npm test

To run a single test file:

node --test tests/users.test.js

If you haven't installed the dependencies yet, run npm install first. You don't need to start the server, because the tests import app directly.