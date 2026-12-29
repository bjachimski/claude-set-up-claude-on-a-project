# Notes

## CLAUDE.md

**What I put in:** the everyday commands, four conventions, and a short map of the project. The conventions cover places where Claude could plausibly guess wrong, such as using ES modules, reaching for Jest, or keeping data in a route file instead of `db/store.js`.

**What I left out:** a list of endpoints and user fields, because Claude can read those in the code and the list would go out of date. I also left out style rules that ESLint already checks, setup steps that are in the README, and anything from `.env`. The file loads in every session, so I kept it short.

## Permission rules

- **Allow:** `npm test` and `npm run lint`. They are safe and run often, so approving them each time only slows things down.
- **Ask:** `git push`, because it makes work visible to other people.
- **Deny:** reading `.env`, and force-pushing.

The command rules are listed for both Bash and PowerShell because Claude Code can use either on Windows.

**Without the deny rules:** Claude could read real secrets from `.env` into the conversation, and from there they could end up in code, logs or a commit. A force-push could overwrite commits on the remote, including someone else's work.

**Force-push coverage:** the deny rules match `--force` or `-f` anywhere after `git push`, so `git push origin main --force` is denied too. They also block the safer `--force-with-lease`.

**Known limit:** the rules match command text, so other ways to force-push, such as `git push origin +main`, are not denied. That one still triggers the ask rule.

## Verification

### `/memory`

showed the expected setup

### `/permissions`

showed the expected setup, including the PowerShell rules and the broader force-push rules

### "How do I run the tests here?"

Run all the tests from the project root:

npm test

To run a single test file:

node --test tests/users.test.js

If you haven't installed the dependencies yet, run npm install first. You don't need to start the server, because the tests import app directly.