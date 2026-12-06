# New project setup (about 20–30 minutes)

Learned on PF-CC (Dec 2026). Use what works today; don't rebuild the plumbing.

## What works and what doesn't (as of Dec 2026)
| Mechanism | Status |
|---|---|
| Claude routine triggered by a GitHub event (PR labeled, issue labeled, PR opened) | ✅ Works. Verified on PF-CC PR #3. |
| Codex GitHub **review** (automatic on PR open, or comment `@codex review`) | ✅ Works. Verified on PF-CC PR #3. |
| Codex GitHub **build tasks** (`@codex fix…`, `@codex implement…`) | ❌ Replies "create an environment for this repo." Known OpenAI issue (Legacy vs new environments). Don't rely on it. |
| Claude builder routine → posts `@codex review` → Codex responds | ✅ Wiring verified (agent-sandbox PR #2, Dec 6 2026). Codex review is **rate-limited by your ChatGPT plan**; when the limit is hit it replies with a usage-limit message instead of a review. |
| AIs typing into each other's chat windows | Workaround only. Don't build on it. |

## Verified end-to-end loop (agent-sandbox PR #4)
Issue labeled `build` → Sonnet builds PR → Opus review found a real bug (Unicode digits accepted by a money parser) → `changes-requested` → Sonnet fixed it → Opus re-checked → **Ready for Julian's decision**, in about 2.5 minutes with no human relay.

## Pick a setup
- **A. Fully automatic (default):** Sonnet builds, Opus reviews, Sonnet fixes, via 3 routines (see ROUTINE_PROMPTS.md). Add `review-codex` to use Codex as reviewer when you have quota.
- **B. One nudge per task:** Codex builds (desktop app; Julian sends one line), Claude reviews (routine on PR label), Julian merges. Use B when the builder needs something only ChatGPT has (e.g. a connector).

## Steps
1. **Create the repo:** on this template, click **Use this template → Create a new repository**. Make it private.
2. **Fill in `AGENTS.md`:** project, builder, reviewer. Add the first entry to `DECISIONS.md`.
3. **Protect `main`:** Settings → Branches → add a rule for `main` → require a pull request before merging.
4. **Claude GitHub App:** github.com/apps/claude → Configure → add the new repo. (Event-triggered routines need it.)
5. **Codex:** Codex settings → Code review → enable the repo. Auto-review runs on every PR you open.
6. **Labels:** create `build`, `review-claude`, `review-codex`, `changes-requested` (setup A), or `agent-review-requested` (setup B).
7. **Claude routine:** claude.ai/code/routines → New routine → Remote:
   - Repository: the new repo
   - Setup A: create the 3 routines in the table in `docs/ROUTINE_PROMPTS.md` (Builder, Reviewer, Fixer)
   - Setup B: one reviewer routine on **Pull request labeled `agent-review-requested`**
   - In the prompt, only the exact review-request line may contain the @-mention; any other `@codex` text (even in backticks) triggers extra runs and uses up the limit.
   - **Remove every connector it doesn't need** (Gmail, Drive and so on). Each run reads untrusted repo text.
8. **Smoke test:** open a tiny task issue (e.g. "add `src/hello.py` that returns 'hello' plus a test") and run it through the full loop once before real work.

## Day to day
1. Julian writes a task issue (template: Task).
2. A: Julian adds the `build` label (or asks Claude in chat to). B: Julian tells Codex "handle issue #N".
3. The builder opens a PR; the reviewer posts a verdict; at most 3 fix rounds.
4. Julian merges from the GitHub app.
