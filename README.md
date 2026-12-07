# OpenCode Crew

English | [简体中文](README.zh-CN.md)

An OpenCode V2 plugin with file-based roles and delegation on demand. Root retains normal execution capabilities: do simple work directly, divide complex work as needed, and check results according to risk.

## Role design and workflow

![Role collaboration: Root can do simple work directly; specialists join on demand](docs/role-collaboration.en.png)

Editable source: [`docs/role-collaboration.en.svg`](docs/role-collaboration.en.svg).

Root completes and verifies simple, clear tasks directly. For complex tasks, it delegates to specialists as needed, checks the results and delivers the outcome. The four specialists are not a fixed pipeline and do not all need to participate in every task.

Writing an Approach in an engineer task is not a reason to dispatch architect. Architect is only used when a citable `plans/` contract is needed; do not start every user message with a planning stage. Root can answer questions directly, and small follow-ups with the steps already decided get a short Approach and go to engineer. Plans written to `plans/` should say when to replan, as material for Root; they do not automatically reopen architect.

When a long plan continues in a new session (including after a provider interruption), resume from existing `plans/` and evidence; do not treat it as a new goal and reopen architect. Only the three replan gates reopen architect or change the plan. This is not idle auto-resume and does not add a state machine or automatic re-injection. After Root has already dispatched architect, architect explores the repo first and only asks, through Root, for irreversible owner decisions the repo cannot answer; this does not change when architect is dispatched.

### Parallel execution

Root's policy allows only one writer in the same cwd at a time; Root and engineer must not modify it simultaneously, and independent review follows completion of writes. Parallelism is considered only for independent tasks in different directories.

For lightweight GPT vs Claude prompt-style notes (optional role appendices + short runtime hints, not dual-track presets), see [`docs/model-family-prompts.md`](docs/model-family-prompts.md).
For Ticket/Session/Assignment mapping and structured `Report` statuses borrowed from dsh (without Source/Eval/Policy), see [`docs/dsh-mapping.md`](docs/dsh-mapping.md).
For the read-only session-page Crew sidebar (Alerts / Delegations / Subagents), see [`docs/sidebar-ui.md`](docs/sidebar-ui.md). The package exports `opencode-crew/tui` (`dist/tui.js`) for the host TUI; Alerts cover crew_task permission requests plus `waiting` / `blocked` / `failed`, sorted failed → blocked → permission → waiting. A fault in the Crew claim is isolated behind a visible fallback with bounded auto-retry, rather than clearing the slot.
Role permission merge semantics, the `external_directory` inheritance fix, and the recorded `webfetch` risk are in [`docs/role-permissions-review.md`](docs/role-permissions-review.md); that page also records the current product decision that Root keeps `permissions: []`, so "only the four specialists" is a prompt rule, not a parent `subagent` allowlist. Host-upgrade checks are in [`docs/role-permissions-host-checks.md`](docs/role-permissions-host-checks.md).

Native delegation remains host-controlled and is not automatically isolated. Separately, the explicit `crew_task_*` tools bind a manually prepared worktree to an independent engineer session with a limited local ledger and lock; they are not a scheduler, DAG, or automatic worktree manager. Two real engineer tasks have run in a private host, but their execution overlap was not verified.

## Installation and configuration

The plugin SDK dependency baseline is `@opencode/plugin` **2.3.0**. The running host baseline is OpenCode **v2.4.2** (2026-11-27); the checks in [`docs/role-permissions-host-checks.md`](docs/role-permissions-host-checks.md) have not been re-run on 2.4.2. For the distinction between the plugin SDK dependency, the running host version, and historical validation versions, see [`docs/host-versions.md`](docs/host-versions.md). Stage 1 private-host validation used **2.2.5**; stage 2 S1–S3 have local tests, S4 ran a private 2.2.5 fixture turnover with CLI evidence, and S5 ran a private two-task serial-integration fixture trial; none touched the real ledger. No manual role copying or installation script is required.

### Install from GitHub (recommended)

```sh
opencode plugin add github:bioShaun/opencode-crew
```

A full Git URL also works:

```sh
opencode plugin add git+https://github.com/bioShaun/opencode-crew.git
```

After installation, find the Crew plugin entry added by the command in your existing `opencode.json(c)` and change it to the object form below to configure models. **Replace that entry; do not append a second copy.** The repository includes a prebuilt entry point; users do not need to create roles or run a build manually. Its `package.json` intentionally declares no npm lifecycle scripts (`build`, `prepare`, `prepack`, `install`, `postinstall`, `preinstall`) and no `workspaces` field: npm runs a git-dependency preparation step when any of them is present, and on some compiled OpenCode binaries that step re-executes the OpenCode CLI and fails with `git dep preparation failed`. `dist/` is committed, so no install-time build is needed.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "github:bioShaun/opencode-crew",
      "options": {
        "models": {
          "root": "provider/root-model#high",
          "architect": "provider/architect-model#high",
          "engineer": "provider/implementation-model#medium",
          "explorer": "provider/fast-model",
          "reviewer": "provider/review-model#high"
        },
        "steps": { "engineer": 80, "reviewer": 30 },
        "engineerInstructions": [
          "Keep temporary and intermediate files inside the project; do not use /tmp, including for child processes.",
          "For heavy jobs, run the project's resource preflight and submit through its scheduler."
        ],
        "modelDisplay": "inline",
        "modelAliases": { "provider/model": "h4-lite" },
        "reviewGate": { "mode": "remind", "maxFiles": 5, "maxReminders": 2 }
      }
    }
  ],
  "default_agent": "root"
}
```

Aliases and `modelDisplay` belong to plugin options only, not profile files; they stay in effect while a profile is active. The server part reads them and pushes them to the sidebar over RPC (`opencode-crew-display`). This was observed on OpenCode v2.4.1, which does not forward `plugins[].options` to a plugin's TUI part; the v2.4.2 release notes do not announce a change, so the RPC is retained. If that RPC is unavailable, the sidebar falls back to the options of the same package in `cli.json`, so an entry there with `modelAliases` / `modelDisplay` also works. Either way they take effect only after the TUI is reopened; they do not hot-update. `modelAliases` accepts at most 64 entries; keys are `provider/model` (no variant), and values are 1–12 characters.

`reviewGate` defaults to `{ "mode": "off" }`. `mode` is `off`, `remind` or `enforce`. It looks at the Root working directory and each active `crew_task` worktree, and hits when a change set exceeds `maxFiles` files, deletes or renames a test, touches a sensitive path (default `**/AGENTS.md`), changes several files for work that references a `plans/*.md` plan, leaves a task's scope, or could not be listed completely. On a hit the plugin injects one `[crew-review-gate]` message into the Root session; answer it by delegating a reviewer, or reply with one line `Review-Skip: <reason>` (at least 10 characters), which is recorded and stops that reminder. `remind` sends each change set once (session total capped at 5 × `maxReminders`); `enforce` re-sends on every finished Root turn until `maxReminders` per change set, then lets it pass. Covered means a reviewer child session started at or after the newest changed file; it does not prove the review passed. The reminder never blocks a turn and does not change the stop → close order of `crew_task`. Other keys: `planMinFiles` (0 disables that rule), `testGlobs`, `sensitiveGlobs`, `ignoreGlobs`. With any mode other than `off` the plugin also registers a read-only `crew_review_gate` tool that reports what the gate currently sees; it never advances the baseline or consumes a reminder. The current living semantics, limits, rollout state, and `enforce` evidence gap are in [`docs/review-gate.md`](docs/review-gate.md).

These models are placeholders to replace. Providers, credentials and model availability come from the target machine's configuration; the package contains no keys or concrete model defaults. Roles may be omitted from `models`: omission follows native OpenCode model inheritance, not the string `inherit`. Subagents inherit the parent session model; the primary session keeps its selected model. `/crew` explicitly selects the configured Root model, or retains the current session model if none is configured. `crew_task_start` refuses with `MODEL_NOT_CONFIGURED` before any ledger write or session create when neither `models.engineer` nor the calling Root session provides a model; a same-key replay of an existing record does not need the check.

`engineerInstructions` is optional. A non-empty array is appended once to the **engineer role system** as a `## 项目补充规则` section, after the shared body and any model-family appendix. It is deliberately not injected into the `crew_task_start` task package, so native engineer sessions and worktree engineers receive the same project rules without duplication. The default is `[]`: without configuration, neither the engineer system nor the task package mentions `slot` or prohibits `/tmp`. Values must be single-line non-empty strings after trimming (at most 32 items, 2000 characters each, 8000 characters in total); items containing `\r` or `\n` are rejected before registration so a multi-line value cannot break the section structure. The plugin treats them as trusted project prompt text: it does not parse or execute them, grant permissions, or install dependencies. The configurer must make sure the tools and permissions they mention actually exist on the target machine. In particular, the default engineer role denies `execute`, so adding slot wording alone does not grant execution capability.

Do not overwrite your complete existing configuration; retain providers and other plugins. Do not also define Crew's five identically named roles in `agents` configuration or auto-discovered `agents/*.md`: host merge rules may override models or prompts or append permissions. Users migrating from the old planner-only setup should back up and move out the old role files, then remove their configuration blocks; do not enable both orchestration packages together.

You can pin a branch, tag or full commit, for example `github:bioShaun/opencode-crew#main`. For production, consider pinning a verified full commit. Use `opencode plugin check` / `opencode plugin update` to inspect or update; a plugin pinned to a full commit does not follow branch updates.

### Local directory / offline distribution

You can place the complete repository at any fixed location and set `package` to its absolute path (for example `/home/you/opencode/opencode-crew`). The plugin does not depend on a particular installation path.

A tgz generated by `npm pack` can be distributed and extracted to a fixed directory on the target machine, then loaded by local path. `plugin add` does not accept a tgz target. Both the archive and Git repository include `dist/index.js` with the YAML parser bundled; no separate parser installation is required. After modifying source, run `bun install && bun run compile` before distributing. Runtime still depends on the host OpenCode V2 plugin SDK. The package is not currently published to npm; do not install it from npm by bare package name.

### Run copy and releases

Do not keep using the development directory as the live plugin directory: the host reloads it whenever files change, and a failed load removes all five roles. The current live install tracks `github:bioShaun/opencode-crew#main` (verified 2026-11-25: after a main push the host reported an update, then automatically switched the cached entrypoint within a few minutes, with all five roles still present). For production, consider pinning a verified full commit; a plugin pinned to a full commit does not follow branch updates. Switching from a local path to a GitHub package can leave a brief window where Crew roles are missing unless the plugin cache is prewarmed. The previous run-copy (`git clone` into a fixed directory such as `/project/glx/scripts/opencode-crew-live`, then point `package` at it and publish with ff-only merge + `/reload`) is retained as a rollback/backup path only. Full manual and evidence: [`docs/run-copy-release.md`](docs/run-copy-release.md), [`plans/evidence/github-install-switch-2026-11-25.md`](plans/evidence/github-install-switch-2026-11-25.md).

## Usage

- `/crew`: switch to Root and the configured Root model, without sending an empty model request.
- `/crew <task>`: switch and submit a task, preserving attachments, skills and delivery mode.
- `default_agent: root` applies to new sessions without a selected agent; it does not forcibly change existing sessions. Use `/crew` in an existing session.
- Change models/steps/engineerInstructions in plugin options; OpenCode's configuration hot reload mechanism applies them without restarting the service. Hot updates take effect on the next provider request: session systems are not creation-time snapshots, so a running engineer's following turn is also composed under the new configuration. If rules must stay stable for an in-flight task, change them only after it ends.
- Sending a message to an already archived session (on the Crew side this triggers `session.prompt` / `session.synthetic`, for example `/crew`, review-gate reminders, or `crew_task` follow-up) may be automatically unarchived by the host. Whether `session.interrupt` also unarchives has not been confirmed in the 2.4.2 typings or release notes.

### Crew profiles

A profile is a small JSON file that replaces the five roles' `models`, `steps` and `engineerInstructions` as a whole, so you can switch model sets without editing `opencode.json(c)`. Profiles are optional: with no directory or no `active` pointer, the plugin behaves exactly as configured in options.

- Directory: `$OPENCODE_CREW_PROFILES_DIR` when set (an empty value disables profiles entirely), otherwise `${XDG_CONFIG_HOME:-~/.config}/opencode/crew-profiles`.
- Profile file: `<name>.json`, where the file stem is the name (`fast.json` → `/crew-profile fast`). Names allow lowercase `a-z`, digits, `.`, `_` and `-` only, with no path separator.
- Active pointer: the file `active` in the same directory holding one name line. Editing or deleting it by hand is supported; the plugin never rewrites a profile file.

```json
{
  "models": {
    "root": "provider/model#high",
    "architect": "provider/model",
    "engineer": "provider/model#medium",
    "explorer": "provider/model",
    "reviewer": "provider/model#high"
  },
  "steps": { "engineer": 40 },
  "engineerInstructions": [
    "Keep temporary and intermediate files inside the project; do not use /tmp, including for child processes."
  ]
}
```

All three fields are optional, and `{}` is a valid profile. Values are placeholders: the package ships no profile files and no concrete provider or model defaults. Profile files use the same `models` / `steps` / `engineerInstructions` rules as plugin options, but they do not accept `modelDisplay` or `modelAliases`. A broken file is reported by name without blocking the other profiles or the plugin.

Commands (TUI only; there is no server-side command because a server command cannot report success or a broken file):

- `/crew-profile`: pick a profile from a panel (`Enter` switches, `Esc` cancels); the last entry closes profiles.
- `/crew-profile <name>`: switch directly.
- `/crew-profile list`: show the directory, the profiles, the current one and any per-file error.
- `/crew-profile off`: return to the options configuration.

Replacement semantics are whole-profile, not a merge: a field missing from the profile is cleared rather than inherited from `opencode.json`. In particular, while a profile is active, `engineerInstructions` from plugin options are **not** appended. Missing `models.<role>` means native inheritance (subagents follow the parent session model, Root keeps the session's selected model); missing `steps.<role>` falls back to the role Markdown frontmatter. Nothing outside these three fields is touched: providers, permissions, descriptions, role bodies, other agents and other plugins stay as they are.

Timing: `/crew` and `crew_task_start` read the pointer on every call, so the next command already uses the new profile. Role systems, steps and models follow the plugin's `agent.reload()` after a switch; if the host reload fails, the switch still succeeds with a warning and the definitions align on the next host reload. Hand-editing a profile file does not itself trigger `agent.reload()`; run the host `/reload` (or switch to another profile and back) when the role systems/steps must update immediately. A running engineer session keeps its model. While a profile is active the sidebar footer shows `profile: <name>`, or `profile: off ⚠` with the fallback reason; with no profile and no error nothing is rendered.

Failures never block loading: a missing, unreadable or broken profile, an illegal pointer or an unreadable directory all fall back to the options configuration with a readable reason in `list` and the footer, so `/crew-profile off` stays available. See `docs/crew-profiles.md` for the file format details, error codes and the distinction between the profile directory and `opencode.json`.

### Explicit worktree tasks

From the Root session in the **primary worktree root**, call `crew_task_start` with `{key, directory, baseline, scope, goal, acceptance, check}`; `scope` is an array of exact relative paths or directory prefixes ending in `/`, not globs. `crew_task_status` takes `{taskID?}` and `crew_task_stop` takes `{taskID}`. These are plugin-managed independent sessions, not native subagent isolation or automatic isolation of every delegation.

Prepare a sibling detached worktree manually, with both worktrees clean and at the same full commit OID (do not run this example in a dirty primary):

```sh
git status --porcelain
baseline=$(git rev-parse HEAD)
git worktree add --detach ../crew-task "$baseline"
git -C ../crew-task status --porcelain
git -C ../crew-task rev-parse HEAD
# Use the absolute path of ../crew-task as directory and $baseline as baseline.
```

At most two unresolved write reservations are held; there is no release or cleanup interface. Idle, error and stop do not release them. The ledger is under `<git-common-dir>/opencode-crew-stage1`; a crash lock is never automatically stolen. Do not treat manual ledger deletion as normal operation. Same key, owner and input replay returns the record without redelivery or resumption, including when that record is already closed. A retry is a new Assignment and must use a new key; a closed key is never reused for a new delivery. Managed retry is disabled, not an automatic resume mechanism. Stop sends at most one interrupt request and cannot prove the process tree stopped; process safety remains `unconfirmed`. Worktrees and scope are not OS sandboxes. Review actual changes and independently establish safety before any manual integration; preserve uncertain workspaces and reservations. To free capacity after close, use the offline `plan`/`apply` maintenance flow described below; never delete the registry or its lock.

A tool refusal returns a stable `error.code`, a short `message`, and an actionable `nextAction` (plus sanitized `details` where a comparison failed); follow that action instead of blindly retrying. `stop` never releases a reservation. The full calling contract is in each tool's description.

### Registry v2 and offline maintenance (stage 2 S1–S3)

The v2 registry keeps closed tasks as permanent idempotency tombstones, so capacity can be released without deleting key, owner, baseline or cwd history. The three online tools keep their inputs: a closed key replay returns the original closed record with zero create/prompt/interrupt; `crew_task_status` without `taskID` still lists only active tasks, while an explicit `taskID` may return that owner's closed record; `crew_task_stop` on a closed record does not interrupt; the retry hook still disables retry for historical bindings. Closed records cannot re-enter transitions. v1 is never migrated implicitly: v1 keeps its original behavior, and older readers reject v2 rather than treating it as an empty ledger.

Offline maintenance is a local operator entry, not an online tool. There are no new model-facing release or cleanup tools:

```sh
bun src/maintenance-cli.ts plan  operation.json
bun src/maintenance-cli.ts apply plan.json
```

The operations are `migrate`, `close` and `open-period`. `plan` is read-only and binds the request to the current generation, registry digest, expected changes and evidence closure. `apply` requires the frozen authorization and evidence bundle, re-checks the plan and evidence, writes a backup and immutable archive, and then changes the registry in one atomic commit; a lost response is replayed from the stored operation ID without a second write. **First-time `close` requires the authoritative active record to already be in `stop_requested` or `stop_unconfirmed`** (`verifyClose` rejects other states such as `submitted` with insufficient evidence). Call `crew_task_stop` first, then prepare the evidence bundle and run offline close; stop still sends at most one interrupt and does not prove the process tree stopped or free the reservation. `close` only moves a reservation into history: it does not prove the process stopped, does not clean up or merge, and leaves the worktree bytes untouched. `open-period` requires zero active tasks and a valid, clean new baseline. Missing evidence, authorization or drain proof stays blocked and keeps the reservation.

The CLI writes exactly one machine JSON object to stdout and a short Chinese summary to stderr. Exit codes are `0` success, `1` refusal/blocked and `2` usage or malformed input. The bounded read-only review listing (`src/tasks-review.ts`) is consumed as close evidence; no online review tool is registered. Only one registry write is the commit point. Backups and archives are audit data, not alternate authorities; never delete the registry or its lock to regain capacity.

## Roles

| Role | Purpose | Permission boundary |
|---|---|---|
| root | Goals, decisions, coordination and acceptance; may directly perform and verify clear local tasks | No planner-only tool prohibition; still subject to host and session policies |
| architect | Design complex plans, interfaces and verification contracts as needed | Can write only cwd `plans/`; no shell or Code Mode |
| engineer | Implement within scope and self-verify | No recursive delegation; default 80 steps |
| explorer | Read-only searches, logs and call-chain summaries | No writes or command execution |
| reviewer | Independent risk-based review | No writes; shell limited to five fixed read-only Git commands |

When Root's Markdown permission list is empty, Crew leaves the host-provided Root permissions unchanged; it does not add a wildcard allow or bypass existing ask/deny rules. Nonempty Root rules replace that list. Session and other host policies still apply.

Only Root can dispatch the native `engineer` subagent. Other callers are denied with: `Crew：engineer 只能由 Root 派发（调用者：<agent>）。请用 /crew 切到 Root，或改派 explorer / architect / reviewer。` Root's host decision remains in force. The execution-layer Root restriction on `crew_task_*` is existing behavior.

Engineer retains the host-provided rules in order and appends its Markdown denials for `subagent`, `question`, and `execute`. Architect, explorer, and reviewer retain the host prefix and append a filtered role block, not a replacement policy. Their Markdown deny-all remains the local guard policy; the host block excludes action patterns matching `external_directory`, and adds explicit denials for known actions before the role whitelist. An already present complete contiguous block is not appended again.

For `external_directory` the guard leaves the decision entirely to the host: the tested default allows, while a user's global ask/deny is respected. Other actions do not simply inherit all global rules: the guard evaluates each resource against the local last match and takes the stricter result with the host. Explicit agent identity wins over session fallback; an unidentifiable caller is denied for non-external actions. The roles allow skills; `.env` and `.env.*` reads ask and `.env.example` is allowed locally, subject to stricter host rules. Architect and explorer retain unrestricted `webfetch`/`websearch` (a recorded risk). Web fetch Always allow now applies only to that site (existing approvals are unchanged): architect and explorer already have `webfetch: * allow` and usually will not hit Always allow; Root's permission list is empty and inherits the host, so clicking Always allow on Root narrows the scope. This does not change the existing decision to leave webfetch unrestricted. Registering the permission hook must succeed. A controlled v2.3.0 setup failure after hook and transform registration showed neither registration taking effect in subsequent assembly or reload; it does not prove rollback of already executed side effects or safety for every setup failure (evidence: `/project/tmp/opencode-crew-read-policy-s3/setup-cleanup/summary.md`). A later plugin can change the effect again, and paths bypassing the permission hook are not covered. `plans/` matching is lexical, not a symlink-safe sandbox; do not rely on it for untrusted filesystem layouts.

The source implementation has passed automated permission evaluation and six external read tool end-to-end cases. **R0 remains blocked**: real write/shell and other A1/A2 tool coverage remains incomplete, and TUI external and sensitive-read ask confirmation is pending. That verification used an isolated build; at the time, main's `dist` was deliberately left unchanged and the shared service was not restarted. Main `dist` has since been updated (from `84a935c` onward) with later features such as the review gate and display RPC; that does not complete R0 or imply the shared service was redeployed or the host-check matrix was rerun on current main. Releases are a separate process described in [the run-copy manual](docs/run-copy-release.md). See the [host checks](docs/role-permissions-host-checks.md) for evidence and remaining steps.

This is not a fixed pipeline. Root may work directly when it already has context, the remaining changes and necessary verification are clear and local, and no further investigation, test design or independent review is needed; otherwise it prefers delegation. Use `plans/` as needed for long tasks. Only one writer may modify a cwd at a time; direct work still requires acceptance checks.

## Roles as files

```text
opencode-crew/
├── package.json
├── src/index.ts             # parse configuration, load roles, register /crew
├── src/config.ts            # options/profile validation and error labels
├── src/profiles.ts          # profile directory, profile files, active pointer
├── src/profile-state.ts     # effective config and switch orchestration
├── src/profile-rpc.ts       # profile RPC contract shared with the TUI
├── src/tasks-review.ts      # bounded read-only review listing
├── src/tasks-maintenance.ts # offline plan/apply for the registry
├── src/maintenance-cli.ts   # local maintenance entry
├── dist/index.js            # distribution entry, includes YAML parser
├── dist/tui.js              # TUI sidebar entry (`opencode-crew/tui`)
├── docs/                    # role diagram, dsh mapping, model-family, sidebar UI, profiles, role permissions
└── agents/
    ├── root.md
    ├── architect.md
    ├── engineer.md
    ├── explorer.md
    └── reviewer.md
```

Role prompts, permissions and default steps live only in Markdown; plugin source does not maintain a second copy. Frontmatter supports `description`, `mode`, `steps` and `permissions`; the body is the system prompt. Models are set through plugin options, and an active Crew profile can override them. Invalid fields, roles or model formats fail immediately; all input is validated before registration.

After changing packaged Markdown, use OpenCode `/reload` to force a full reload and reread roles; automatic host watching of all nested package files is not guaranteed. Package upgrades may overwrite customized Markdown, so preserve custom files before upgrading. There is currently no separate custom directory/alias mechanism, to avoid duplicate definitions.

## Verification and limitations

Run `bun test` after `bun install`; default discovery is restricted to `test/`. Tests cover role configuration, the limited task tools, v1/v2 compatibility, closed-history behavior, the read-only listing, offline maintenance plan/apply including replay, evidence limits and failure atomicity, and crew profiles (loading, switching, RPC and the TUI projections). The suite is isolated from a developer machine's real profile directory by `test/setup.ts` plus the `[test] preload` entry in `bunfig.toml`. Local tests do not prove the complete host acceptance matrix.

A private host exercised the stage 1 real Root tool calls and two independent engineer marker tasks, including replay, capacity and stop status. Stage 2 S1–S3 have local red/green and regression evidence; S4 completed a private 2.2.5 fixture turnover (v1→v2 migration, three evidence-backed closes, zero-write closed replay, different-owner conflict, a new period and a new task); S5 ran two real behavior tasks from one baseline through engineer sub-sessions, serially integrated them with per-step and full regression, and completed integrated closeouts, a new-period turnover, closed replay and a different-owner conflict in a private fixture; the two behavior changes were subsequently ported to the source workspace. None of these touched the real ledger. The stage 1 results do not prove overlapping execution, real permission-denial prompts or process-tree termination. Runner and verification limitations are recorded in `plans/worktree-stage1-results.md` in the source workspace. Results also depend on provider, global/session permissions and project instructions. Path permissions are not an operating-system sandbox; untrusted projects require additional isolation.

To uninstall, remove the Crew plugin entry and `default_agent: root` from configuration (or restore the previous default); remove the local package yourself when no longer used. After removal, do not continue using root in existing sessions; select build or the restored planner instead. Roll back only configuration items involved in the migration to avoid overwriting unrelated later changes.

The review gate is advisory, so these are **known limitations, not failures**: an incomplete child-session listing suppresses the reminder and the acknowledgement for that turn (`crew_review_gate` reports `REVIEWER_LIST_INCOMPLETE` in `notes`); task coverage time is the newest mtime among files that still exist in the worktree, falling back to first observation for pure deletions or unreadable paths, which errs toward reminding again; native changes are measured over the Root working directory, so your own concurrent edits are counted too. In those cases reply with one line `Review-Skip: <reason>` (for example "manual edits made outside the model"); the reason is a record for humans, and no code change is needed to silence the reminder.
