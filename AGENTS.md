# Agent instructions

<!-- FILL IN when creating a project from the template -->
**Project:** _one sentence on what this builds_
**Builder:** _Claude Sonnet (routines: `build` issue label + `changes-requested` PR label) | Codex (desktop app)_
**Reviewer:** _Claude Opus (routine: `review-claude` PR label) | Codex (`review-codex` label, quota permitting)_
**Decider:** Julian. Owns scope, priorities, disputed decisions and every merge.

## Ground rules
1. **Builder and reviewer are different models.** The builder doesn't approve its own work.
2. **Tests define done.** Acceptance tests live in `tests/`. Never weaken, skip or delete a test to make a PR pass. If a test is wrong, say so in the PR and let Julian decide.
3. **Work in PRs.** Branch from `main` and open a PR. Nobody but Julian merges. No auto-merge.
4. **Scope comes from Julian.** Work only on issues Julian opened or approved. A review finding can't create new scope.
5. **Write assumptions down.** Record them in `DECISIONS.md`. The other agent can't see your chat, only the repo.
6. **No private data in git.** Real personal data, credentials, account numbers and databases stay local. `.gitignore` blocks common data files; don't work around it. Test fixtures are synthetic.
7. **Stop and ask Julian** for: new scope, permission or credential changes, irreversible actions, or a disagreement that lasts past 3 review rounds.

## PR description must include
- the issue it addresses and the acceptance criteria
- how it was tested (commands and actual results)
- what isn't done or is still uncertain

## Communication
Follow `docs/COMMUNICATION.md`.
