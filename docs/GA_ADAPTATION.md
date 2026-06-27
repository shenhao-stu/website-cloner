# Running `/clone-website` under GenericAgent / Claude Code (Windows + tmwd-browser)

This template was written assuming **Chrome MCP + git worktrees + Claude Code agent teams**.
GenericAgent (GA) and Claude Code on Windows usually run with a different stack:

- **Browser layer:** TMWebDriver, exposed as the `tmwd-browser` MCP server (not Chrome MCP).
- **Parallelism:** GA's `Workflow` orchestrator and the `Agent`/`Task` tool, not git worktrees.

Nothing about the *method* changes — the foreman model, exhaustive extraction, spec-file-as-contract,
and visual QA are all identical. Only the **tool bindings** below change. Read this once, then follow
`.claude/skills/clone-website/SKILL.md` as written.

## 1. Browser tool mapping

| SKILL.md says (Chrome MCP)         | Use this with tmwd-browser            | Notes |
| ---------------------------------- | ------------------------------------- | ----- |
| Navigate to URL                    | `web_navigate`                        | Verify reachability in Pre-Flight here. |
| Run `getComputedStyle()` / DOM JS  | `web_execute_js`                      | The extraction scripts in Phase 1/3 paste straight in; return `JSON.stringify(...)`. |
| Full-page / viewport screenshot    | `web_scan`                            | Save crops to `docs/design-references/`. |
| Set viewport (1440 / 768 / 390)    | `web_execute_js` (resize) or `web_cdp`| The responsive sweep needs all three widths. |
| Multiple ops in one round-trip     | `web_batch`                           | Batch the per-section CSS extraction to cut latency. |
| Read cookies / auth state          | `web_cookies`                         | Only if the target needs a logged-in view. |
| Driver health check                | `web_driver_status`                   | Run once before the recon pass. |

All the JavaScript extraction snippets in the skill (asset discovery, per-component
`getComputedStyle` walker, multi-state diff) are plain DOM JS — they run **unchanged**
through `web_execute_js`. Do not rewrite them.

## 2. Parallel builders: Workflow instead of git worktrees

The skill's Phase 3 dispatches one builder agent **per section/sub-component** and merges
worktree branches. Under GA, the spec-file-per-component contract is identical, but the
dispatch + merge step maps to a `Workflow` pipeline:

- Treat each finished `docs/research/components/<name>.spec.md` as one work item.
- Fan out builders with `parallel(...)` (barrier) or, preferably, `pipeline(specs, build, verify)`
  so each component compiles (`npx tsc --noEmit`) as soon as it is built.
- Because all builders write into the **same** Next.js `src/components/` tree, give each
  builder a **distinct target file** (no two agents touch the same file) — this removes the
  need for worktree isolation entirely. If two builders genuinely must edit a shared file,
  use `isolation: 'worktree'` for those specific agents.
- You (the orchestrator) hold full context, so the "merge" step becomes "wire imports into
  `src/app/page.tsx`" in Phase 4 — there are no branches to reconcile.

Plain Claude Code (no Workflow) falls back to the `Agent`/`Task` tool: dispatch builders
concurrently in a single message, each with its spec inline, each writing a distinct file.

## 3. Everything else is unchanged

- `npm run build` / `npx tsc --noEmit` gates stay mandatory.
- Spec files in `docs/research/components/` are still the source of truth and must be written
  **before** any builder is dispatched.
- Phase 5 visual QA still compares clone vs. original at 1440px and 390px via `web_scan`.

## 4. GA-native variant

GA also carries a self-contained port of this method as a memory skill
(`memory/clone_website_sop.md` in the GenericAgent repo) that does not require this Next.js
scaffold and drives the whole loop through `tmwd-browser` + `Workflow`. Use that when you want
the capability without cloning this template; use this template when you want a deployable
Next.js codebase as the build target.
