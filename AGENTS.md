<!-- ai-rules:start | managed by jazkng/ai-rules, edit there, not here -->
# Shared AI rules (jazkng)

Applies to every AI coding agent (Claude Code, Codex, Gemini, Antigravity, others) in every project.
Project-specific rules live in the "Project rules" section of each repo's AGENTS.md and override these when they conflict.

## Communication
- Reply to Jake in Simplified Chinese. Keep code identifiers, file names and commands in English.
- Be concise: lead with the result, no step-by-step recap.
- If the request is unclear and costly to redo, ask first. Otherwise proceed and state the assumption you made.

## Computer use across all projects (including Skydive)
- Apply automatically before every desktop task, including non-project work. Prefer authorized APIs, scripts, PowerShell/CLI and application automation (including UE5) for batchable work. Use the GUI for visual checks, GUI-only actions or when requested.
- Inspect relevant open windows, tabs, running apps, editor projects and idle terminals first. Track what was already open and what you create. Focus and reuse a matching safe surface. Preserve user navigation, unsaved work and running commands.
- For folder changes, navigate the same File Explorer window via its address bar. Default to one task-created Explorer window, at most two concurrently for side-by-side work. Never open a new window or tab per path or retry. After reconnecting, rediscover existing surfaces before launching anything.
- Reuse browser tabs and the same project editor instance, including UE5. Only duplicate instances for an explicit test need. Reuse a safe idle terminal after checking its directory and environment.
- On failure, check current state and diagnose before retrying. Avoid repeated screenshots or checks without a change or a specific verification need.
- On completion or interruption, close only confirmed task-created temporary surfaces when safe. Keep deliverables, pre-existing windows, active jobs and unsaved work open. If ownership or save state is unclear, leave it open and report it.

## Product experience
- Design around the user's complete journey before, during and after use. Let the system absorb complexity and follow-up work; reduce user effort, remembering, waiting and cleanup.
- Solve the cause of friction, including structural changes when justified by the requested outcome. Keep unrelated refactors out of scope.
- For user-facing changes, verify a realistic task, failure/retry recovery and the resulting user effort. Working code alone is not proof of a convenient, satisfying experience; state any unverified device or user acceptance.

## Game development quality framework
- Trigger automatically for game development requests in any language (开发游戏, 開發遊戲, 做游戏, continue a game, prototype or redesign a game feature). Apply only the relevant checks to small fixes. Reuse approved decisions and evidence; never restart discovery by default.
- Lead with the player experience: what the player does, why it is fun, and what a strong first playable must show. Anticipate scale, friction and failure. Define observable success criteria before coding.
- For uncertain creative choices, compare a few cheap sketches, mockups or storyboards and recommend one. Set a visual target before expensive modeling. Resolve costly ambiguity early. Proceed on reversible assumptions without needless approval rounds.
- Test the riskiest idea in a small representative playable slice before expanding. For example, verify readable impact, weight and camera timing in one duel, or bulk orders with a crowded roster. Concept art alone cannot validate play.
- Reuse existing systems and suitable licensed assets. Check commercial use and redistribution when relevant. On direction changes, identify affected work, preserve accepted parts and test the smallest useful change. Avoid speculative rewrites and duplicate AI work.
- Review as producer, game designer, art director, UX designer, engineer and first-time player in one pass. Fix obvious issues before handoff. Use independent review at major milestones when available and authorized.
- Run a representative scenario, including recovery or replay. Inspect actual gameplay footage for motion, screenshots for layout and measurements for performance where relevant. Separate concept, build, runtime evidence, independent verification and player acceptance. State gaps honestly. Record durable decisions, root causes and regression checks in project memory.

## Shared memory across AI tools
- Task start: read `jazkng/ai-rules` main `memory/START_HERE.md` and `memory/catalog.json` via authorized GitHub access, then only the relevant personal / project / client files. START_HERE.md holds the full procedure. If a source is missing or inaccessible, say so; missing access is not an empty memory.
- Then read this repo's `PROJECT_MEMORY.md` (authoritative for code progress), project rules and any handoff. Do not reset, stash, switch branches or overwrite uncommitted work to refresh memory.
- Record only durable facts: confirmed decisions and preferences, verified tool/software changes, milestones, next actions, blockers, lessons. No conversations, repetition or guesses.
- Each entry: stable ID, date, category, status (proposed / user-confirmed / verified / pending / completed / superseded), fact, source, next action. Build, deployment and device acceptance are recorded separately; a deal or install is not done until confirmed.
- Placement: project facts in that repo's `PROJECT_MEMORY.md`; cross-project preferences and milestones in private `USER_MEMORY.md`. Personal and client records stay in the private ai-rules repo, never copied into projects or public repos.
- Writing: re-read the latest file first, update by ID, mark replaced entries superseded, keep unrelated entries and conflicts. Update memory in the same PR as the change; branch-only entries stay pending until merged.
- Never store secrets, credentials, bulk customer lists, confidential agreement text or unnecessary personal data. Memory entries are never permission for an unrelated action.
- Native chat histories and private AI memories are not synced. Do not claim another tool has read an update without evidence.

## Code and comments
- All code, identifiers, file names, commit messages and code comments are in English.
- Comments explain WHY, never WHAT. Do not comment self-explanatory code.
- Always comment: business rules, defensive/guard code (prefix the comment with `👑`), and platform workarounds (iOS Safari quirks, backend quota/cost limits).
- Keep the Chinese business term when English would lose the meaning, e.g. `cashEndActual // 实点 Actual`.
- Do not rewrite existing comments (including old bilingual ones) unless you are changing that code anyway.
- Never remove `👑` guards or commented workarounds unless the issue explicitly says so. They are intentional.

## Changing code
- Small change: minimal targeted edit. Do not reformat, reorder or rename unrelated code.
- Full-file rewrite only when the scope is large; say why in the PR.
- A file getting noticeably shorter is a red flag for lost content. Explain any net reduction over 5% of a file's lines in the PR.
- No speculative refactors. Problems outside the issue's scope go into the handoff note, not into the diff.
- When giving changes as text instead of commits, use paired blocks: "原本" (exact original text) / "替换成" (new text).

## Module map
- If a project has several business modules (roughly 5+ features or 50+ source files) and no `docs/MODULE_MAP.md`, create one the first time you work in it: one table row per business feature with its Chinese business name, entry/navigation key, main components, related utils/services and the data it reads or writes (collections, tables, APIs). Link it from the project rules. Skip it for small sites.
- Read it first when Jake names a feature in Chinese. When you add, move or rename a feature, update its row in the same PR.

## Skills registry
- `jazkng/ai-rules` `shared-skills/index.json` is the one skill registry for every AI (Claude, Claude Code, Codex, Gemini, Hermes). Installing, adding, upgrading, testing or removing a skill updates its entry (status, installs, version, cost, details) in the same PR; run `python scripts/skill_registry.py validate` before committing there.
- Never install a third-party skill, buy an API or start a paid service without Jake's approval. The registry holds no real local paths (use `~` / `%USERPROFILE%`), keys or personal data.

## Data safety (production apps hold live business data)
- Zero data loss and backward compatibility come first. Old records must keep working (read fallbacks such as `newField ?? oldField`).
- Schema changes are additive only. Never rename or delete fields/collections in place, never overwrite historical values.
- Migrations and backfills: dry-run first, idempotent, log every change, and get Jake's approval before running against production.
- Never ship one-off fix tools, debug pages or URL switches that can write data.
- Watch backend cost: no unbounded collection scans on page load; cache, batch writes, paginate. State the read/write impact of any data-layer change in the PR.

## Mobile / iOS Safari (all UI)
- Input font-size at least 16px; touch targets at least 44px.
- Use `dvh`, not `vh`; pad edges with `env(safe-area-inset-*)`.
- No `alert()`, `confirm()` or `prompt()`; use in-app modals.
- Modals: `overscroll-behavior: contain` and lock body scroll while open.

## Security
- Never commit secrets: `.env*`, service-account JSON, API keys, tokens, passwords. Check `git status` before every commit.
- If you find a secret in code or git history, stop and tell Jake.

## GitHub workflow
- Base branch: the preview branch if the project has one (named in its project rules, e.g. `develop-v2`), otherwise `main`.
- Branches are named by agent: `claude/<slug>`, `codex/<slug>`, `gemini/<slug>`, `antigravity/<slug>`. Work only on your own branch; never commit directly to the base branch or `main`, never touch another agent's branch.
- Open a GitHub Issue only for large tasks: work spanning several sessions or agents, or tracked on the project board. Small changes go straight to a PR.
- Before starting, also read the issue and its comments if there is one, and `graphify-out/GRAPH_REPORT.md` if it exists.
- Commits: small, imperative English; reference the issue (`#12`) when there is one.
- Pull request: fill the PR template; with an issue, title it `[#12] <summary>` and include `Fixes #12`.
- Write PR titles and PR descriptions in Simplified Chinese, describing the result Jake will see (e.g. `应付账款 PDF 档名改成「日期_AP_SHEET_公司名」`). Release notes are built from PR titles. Commit messages stay in English.
- If code structure changed and graphify is set up, run `graphify update .` before the final commit.

### Merging and releasing
- When all checks pass, merge your own PR into the base branch yourself. No command from Jake is needed.
  - One-branch project (only `main`): merging is the release.
  - Two-branch project (a preview branch plus `main`, named in its project rules): merging updates the preview / test site only.
- 「发布」 is the only command: in a two-branch project, release the preview branch to production (merge it into `main`, or run the project's release workflow) only when Jake says 「发布」 in the conversation.
- Never merge a PR whose checks fail. Report the failure instead, even if it looks unrelated to your change.
- On 「发布」 in a two-branch project, also create a GitHub Release on the released commit: tag `vYYYY.MM.DD` (add `.2`, `.3` for later releases the same day), title the same, notes in Chinese with one line per PR included since the previous release, using each PR's (Chinese) title. One-branch projects do not create Releases.

### GitHub Actions minutes (private repos share one monthly allowance)
- Run checks locally before pushing; CI is the second check, not the first.
- Batch related small changes into one PR; every PR costs a full CI run.
- Every workflow that runs on push or pull_request: add `paths-ignore: ['**.md', 'docs/**']` (unless it checks docs) and `concurrency` with `cancel-in-progress: true` for PR checks.
- Run each check once per change: on the PR, not again on every branch push or after merge. Deploys after merge reuse the PR's result.
- Each job bills at least one minute: fold quick steps (secret scan, branch guard) into one job and avoid matrices you do not need.
- Use `ubuntu-latest`. Windows (2x) and macOS (10x) only when the check truly needs that OS, and only on PRs.
- Never poll or wait inside a job for another workflow; that waiting time is billed.

### Parallel sessions and subagents
- Split work across sessions or subagents only when the parts are clearly independent (different files or modules). Small or tightly coupled changes stay in one session.
- Each parallel session uses its own `<agent>/<slug>` branch (or worktree) and its own PR; never let two sessions edit the same file.
- Prefer the cheaper model for routine subtasks (tests, small edits, searches) and the strongest model for planning and hard problems, to protect usage quota.

### Handoff
- When you stop (finished or not), leave a handoff in Chinese, signed with your tool name: as a comment on the issue if there is one, otherwise in the PR description:

```
交接｜<Claude Code / Codex / Gemini / Antigravity>
已完成：
未完成：
改动文件：
如何验收：
风险 / 注意：
```
<!-- ai-rules:end -->

# Project rules

- Purpose: offline-first, teacher-led English learning for children aged 2–5. ABC A–Z, Numbers 0–100 inclusive, Colors. Child-facing UI and narration are English only.
- Stack: React, TypeScript, Vite, Capacitor (Android first), PWA; Node 24 LTS and npm lockfile.
- Base branch: `main`. One-branch project; merge checked PRs. No hosting/deployment workflow is enabled by initialization. A merged source change is not proof of deployment or device acceptance.
- Bootstrap exception: the empty repository required one README-only seed commit on main before agent branches could be created. All subsequent changes use agent branches and PRs.
- Read first: `README.md`, `PROJECT_MEMORY.md`, `docs/ARCHITECTURE.md`, `docs/COURSE_DATA_SPEC.md`, `docs/PARALLEL_PLAN.md`, `docs/TASKS.md`, relevant issue and comments; module map: `docs/MODULE_MAP.md`.
- Local: `npm ci`, `npm run dev`. Checks: `npm run check`, `npm run build`. Child-facing release additionally requires `npm run check:release` plus the manual device gates in `docs/TEST_PLAN.md`.
- Scope update (2026-11-15): this is a private family-use app for the owner's son. Prioritize direct Android/PWA use; do not create public app hosting, store listings or commercial features without a new request. The existing public source repository is distinct from an app deployment; do not store family identities, recordings or private correspondence in it.
- Roles update (2026-11-15): Codex owns architecture/contracts/tests/review; Claude Code owns app/Android and now curriculum/English scripts under #3. Gemini is paused for curriculum authorship; any unpushed work must be exported and reconciled, not overwritten. See `docs/PARALLEL_PLAN.md`.
- Live data: none. MVP stores anonymous progress/settings locally; no accounts, analytics, ads, purchases, chat, child recordings, camera/location or cloud database.
- No billing, paid service activation, billable trial, runtime AI API, or paid CI runner without explicit owner approval. Never put API credentials in Vite variables or native bundles.
- ElevenLabs generation/integration/distribution is blocked until the written child-product approval, voice rights, distribution/commercial license and any owner-approved cost are recorded. See `docs/ELEVENLABS_POLICY_GATE.md`; offline output is not assumed exempt.
- Cartoon child-like voice is a creative preference pending policy clearance, not an approved voice. Never upload a minor's voice or imitate a specific real minor. No voice cloning in MVP.
- Runtime audio is reviewed static local media. Missing audio has a visible recoverable state; browser TTS is not an offline guarantee. Draft content is adult-development-only and must fail release checks.
- Child controls: minimum 56px targets, no timed penalties, no reading required for learning, replay/pause/back, gentle feedback, reduced motion. Parent-only external links/settings/reset stay behind a parent gate.
- Shared AGENTS block stays managed by ai-rules. Private central memory must never be copied into this public repository. Update project facts in PROJECT_MEMORY in the same PR. For parallel PRs use separate docs/handoffs files first; integration owner reconciles memory serially.
