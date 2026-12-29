# Notes

## CLAUDE.md

**What I put in:** the everyday commands, four conventions, and a short map of the project. The conventions cover places where Claude could plausibly guess wrong, such as using ES modules, reaching for Jest, or keeping data in a route file instead of `db/store.js`.

**What I left out:** a list of endpoints and user fields, because Claude can read those in the code and the list would go out of date. I also left out style rules that ESLint already checks, setup steps that are in the README, and anything from `.env`. The file loads in every session, so I kept it short.

## Permission rules

- **Allow:** `npm test` and `npm run lint`. They are safe and run often, so approving them each time only slows things down.
- **Ask:** `git push`, because it makes work visible to other people.
- **Deny:** reading `.env`, and force-pushing.

The command rules are listed for both Bash and PowerShell because Claude Code can use either on Windows.

**Without the deny rules:** Claude could read real secrets from `.env` into the conversation, or overwrite commits on the remote with a force-push.

**Known limit:** `git push origin +main` also force-pushes and is not denied. It still triggers the ask rule, which I think is enough because I have to approve it first.

## Verification

- `/memory` and `/permissions` showed the expected setup.
- The PowerShell rules apply: a harmless dry-run force-push through PowerShell was denied.
- Claude answered "How do I run the tests here?" correctly.
