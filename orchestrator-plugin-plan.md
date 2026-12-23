# Claude Code `orchestrator` Plugin — Implementation Plan

Status: **Revised Plan (post-review, not yet built)**
Target harness: Claude Code `2.1.357`

## 1. Phase 0: Eval Gate (Run Before Building Full Plugin)

Opus 5.6 ($4/$20 per MTok) vs. Sonnet 5.6 ($2/$10) caps raw savings at ≤50% of the delegated portion *before* paying for briefs, executor cold-cache re-reading, and Opus review. Validate whether the split actually beats plain Opus on cost, latency, or quality/clean-context focus before investing in hooks, toggle scripts, tests, and marketplace packaging.

### Throwaway Setup

Keep outside chezmoi-managed `~/.claude/` (e.g., `/tmp/orch-eval` or a subfolder of this scratch workspace) and load via `claude --plugin-dir <eval-dir>`:

- Minimal `.claude-plugin/plugin.json`
- `agents/executor.md` (`model: sonnet`, `disallowedTools: [Agent]`)
- Draft `protocol.md` passed via `--append-system-prompt-file <eval-dir>/protocol.md` (explicitly telling Opus to pass `model: "haiku"` when calling `Explore`)

### Safety & Isolation

Global `CLAUDE.md` grants standing permission to commit and push, and each task runs at least four times across arms:

- Run every single eval run in a **fresh throwaway clone with its git remote removed**:
  `git clone <src> <run-dir> && git -C <run-dir> remote remove origin`
- **Prepare each clone before timing it:** install required dependencies and copy any needed non-secret untracked files (e.g., local config templates), leaving out any credentials for live services.
- Give **both arms the same commit rule:** *"commit locally, don't push or add a remote"* (overrides standing push rules in `CLAUDE.md` and `protocol.md` so neither arm wastes turns or tokens on failed pushes).
- Exclude tasks that touch Jira, Teams, GitHub PRs, chezmoi, or any other live external service.

### Benchmark & Gate

- Run **3–5 real multi-step tasks** (edit + test/debug loops), including **at least two long tasks** sized to push past auto-compaction (~367,000 tokens in recent sessions), comparing:
  1. Plain Opus
  2. Opus + `orchestrator:executor` (Sonnet) + built-in `Explore` (`model: "haiku"`)
- Run both arms with `claude -p --output-format json` so the reported cost total includes subagents and lists each model's usage separately.
- Write each task's **acceptance checks before the first run**.
- Start both arms from the **exact same git commit** (prepared throwaway clone) and run each task **at least twice per arm** to account for run-to-run variance.
- Record for each arm: total cost and per-model token usage, wall-clock time, context health / compactions, acceptance checks passed, and **how much work Opus actually delegated vs. edited directly** (Phase 0 has no edit guard, so a "no difference" result without delegation data is invalid).
- **Gate (evaluated on totals across all tasks and runs):** proceed to Phase 1 only if the quality floor holds **and** either Path 1 or Path 2 passes:
  - **Quality floor (both paths):** the delegated arm passes at least as many of the tasks' acceptance checks as plain Opus.
  - **Path 1 — Cost:** at least **25% cheaper** than plain Opus.
  - **Path 2 — Speed or context:** costs **at most 10% more** than plain Opus, and at least one of:
    - At least **20% faster in total**, and faster on most tasks.
    - Plain Opus had to compact on a long task and the delegated arm didn't (if plain Opus doesn't hit auto-compaction on either long task, treat this branch as untested and judge the gate on cost and speed only).

---

## 2. Goal & Locked Decisions (Phase 1 Full Plugin)

Build an opt-in Claude Code plugin (`orchestrator`) giving Claude Code an Antigravity-style planner→executor workflow: **Opus** plans and reviews on the main thread, **Sonnet** (`orchestrator:executor`) handles edits, verification, and commits/pushes, and Claude Code's built-in **`Explore`** subagent handles read-only reconnaissance.

### Locked Decisions

- **Repository & home (`1A`):**
  - GitHub repo: `thisisbernat/orchestrator` (`--public`, matching `garage` so `hidrogen` and `fluor` can fetch the plugin without GitHub auth)
  - Local path: `/Users/bernat/Projects/thisisbernat/orchestrator`
  - License: `MIT`, Author: `Bernat Escarrà`
  - Self-hosted marketplace: `orchestrator-marketplace` (matching `thisisbernat/garage`)
- **Default activation (`2A`):**
  - Opt-in (`defaultActive: false`) so it never interferes with T3 Code delegated Claude sessions or quick one-off CLI runs.
  - Per-session toggle via `/orchestrate on|off`.
  - Global default toggle via `/orchestrate default on|off`.
  - One-command startup override via `CLAUDE_ORCHESTRATE=1 claude --model opus`.
- **Additive overlay only (no `--agent` profile):**
  - `agents/orchestrator.md` is dropped so Claude Code's default system prompt is never replaced by a thin 60–80 line file.
  - `protocol.md` is the single additive source injected via `SessionStart` (and read immediately by `/orchestrate on`).
- **Built-in `Explore` instead of custom `scout`:**
  - Use Claude Code's built-in `Explore` subagent for broad codebase and log searches, with `protocol.md` instructing Opus to pass `model: "haiku"` (without it, `Explore` inherits Opus in an Opus session on `2.1.357`).
  - Note: `Explore` uses `Bash` with no `Grep`/`Glob` on `2.1.357` and is read-only only by instruction—we still prefer it over a custom `scout` to avoid shipping an extra always-loaded custom subagent description.
- **Main-thread guardrail (`3A`):**
  - `PreToolUse` hook denies `Edit|Write|NotebookEdit` on the main thread when active—**except** Plan Mode writes under `$HOME/.claude/plans/` and `<cwd>/.claude/plans/`.
  - Main-thread `Bash` stays unblocked by hook and read-only by protocol (avoids regex false positives on pipes/subshells and lets Opus run `git diff`, `git log`, `rg`, checks, `gh`, and `chezmoi managed`).
  - The denial message also reminds Opus not to work around the guard by editing files through `Bash`.
- **Model IDs (`4A`):**
  - Rolling alias `sonnet` in `agents/executor.md` so the plugin tracks newer releases automatically without edits.
- **Single-executor linear flow in v0.1:**
  - No parallel worktree fan-out in v0.1 (avoids unowned merges and conflicts; revisit only if linear orchestration proves worthwhile).
- **Commit & push ownership:**
  - Opus records `git status --short` before delegating so pre-existing dirty/untracked files stay out of scope.
  - If a task needs to edit a file that is already modified in `git status --short`, Opus asks the user before delegating (since exact-path `git add` still stages the whole file, including pre-existing uncommitted hunks).
  - `orchestrator:executor` owns `git commit`, `git push`, and chezmoi apply/sync steps **after** Opus reviews `git status` / `git diff` on the main thread, staging only the files it changed by exact path (never `git add -A` or `git add .`).
- **Chezmoi-safe installation:**
  - Edit `/Users/bernat/.local/share/chezmoi/private_dot_claude/settings.json.tmpl` (mirroring `garage`), commit and push chezmoi `main`, and run `chezmoi apply ~/.claude/settings.json`.
  - When Claude pushes `thisisbernat/dotfiles`, `~/.claude/hooks/sync-fleet` automatically runs `chezmoi-sync` on `hidrogen` and `fluor`; run `ssh <host> ~/.local/bin/chezmoi-sync` manually only if pushing outside Claude Code.
  - Never run `claude plugin install` in place against `~/.claude/settings.json` (it breaks chezmoi's 15-minute sync).
- **`dear-agent` compliance:**
  - `/orchestrate` sets `disable-model-invocation: true` for zero idle context load.
  - `protocol.md`, `agents/executor.md`, and `skills/orchestrate/SKILL.md` are checked against `dear-agent` (`SKILL.md` and `SKILL-MECHANICS.md`) before completion.

---

## 3. Directory Structure

```text
/Users/bernat/Projects/thisisbernat/orchestrator/
├── .claude-plugin/
│   ├── plugin.json           # Plugin manifest (schema, metadata; auto-discovers standard dirs)
│   └── marketplace.json      # Self-hosted marketplace (orchestrator-marketplace -> source "./")
├── agents/
│   └── executor.md           # Sonnet worker (model: sonnet, disallowedTools: Agent)
├── skills/
│   └── orchestrate/
│       └── SKILL.md          # User-invoked toggle (/orchestrate [on|off|status|default on|default off])
├── hooks/
│   └── hooks.json            # SessionStart (all sources) + PreToolUse (Edit|Write|NotebookEdit)
├── scripts/
│   ├── orch-ctl.sh           # State CLI over explicit CLAUDE_PLUGIN_DATA (no silent fallback)
│   ├── session-start.sh      # Materializes CLAUDE_ORCHESTRATE=1 (source: "env") if no state file exists, unsets it for child Bash shells, refreshes mtime, prunes stale files, injects protocol.md when active (or a 1-line fork retraction when a forked session starts inactive)
│   └── guard-main.sh         # Passes subagents, inactive sessions, and plans dirs; denies main-thread edits when active
├── tests/
│   └── hooks.test.sh         # Deterministic unit tests piping JSON payloads to all scripts
├── protocol.md               # Canonical additive orchestrator protocol (~60–80 lines, < 9,000 chars)
├── .gitignore
├── LICENSE                   # MIT
└── README.md                 # Human install, usage, and architecture guide
```

> Note: Only `plugin.json` and `marketplace.json` sit inside `.claude-plugin/`. All component directories live at the plugin root so Claude Code auto-discovers them cleanly.

---

## 4. Exact File Specifications

### 4.1 `.claude-plugin/plugin.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-plugin-manifest.json",
  "name": "orchestrator",
  "version": "0.1.0",
  "description": "Opt-in Opus planner / Sonnet executor orchestration mode for Claude Code with per-session toggling and a main-thread edit guardrail.",
  "author": {
    "name": "Bernat Escarrà"
  },
  "homepage": "https://github.com/thisisbernat/orchestrator",
  "repository": "https://github.com/thisisbernat/orchestrator",
  "license": "MIT",
  "keywords": [
    "orchestrator",
    "planner",
    "executor",
    "subagents",
    "hooks",
    "claude-code"
  ]
}
```

- Plugin name `"orchestrator"` avoids reserved words (`claude`, `anthropic`).

### 4.2 `.claude-plugin/marketplace.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-marketplace.json",
  "name": "orchestrator-marketplace",
  "description": "Self-hosted marketplace for the Claude Code orchestrator plugin.",
  "owner": {
    "name": "Bernat Escarrà"
  },
  "plugins": [
    {
      "name": "orchestrator",
      "source": "./",
      "description": "Opt-in Opus planner / Sonnet executor orchestration mode for Claude Code with per-session toggling and a main-thread edit guardrail.",
      "version": "0.1.0"
    }
  ]
}
```

### 4.3 Runtime State (`${CLAUDE_PLUGIN_DATA}` — No Silent Fallback)

- `orch-ctl.sh` accepts `--data-dir <dir>` or reads `$CLAUDE_PLUGIN_DATA`, and **exits non-zero with a clear stderr error if neither is set** (no silent fallback to `~/.local/state`).
- `skills/orchestrate/SKILL.md` passes `--data-dir "${CLAUDE_PLUGIN_DATA}"` explicitly to `orch-ctl.sh` because Claude Code substitutes `${CLAUDE_PLUGIN_DATA}` in skill text even though Bash tool subprocesses do not receive `CLAUDE_PLUGIN_DATA` in their environment (verified on `2.1.357`).
- `config.json`:
  ```json
  { "defaultActive": false }
  ```
- `sessions/<sanitized_session_id>.json`:
  ```json
  { "active": true, "source": "session", "updatedAt": "2026-12-23T20:00:00Z" }
  ```
  - `source` is `"session"` (written by `/orchestrate on|off`) or `"env"` (materialized once by `session-start.sh` from `CLAUDE_ORCHESTRATE=1`).
  - Written atomically via `mktemp` in the target directory + `mv`.
  - Sanitize `session_id` to `[A-Za-z0-9._-]` (reject empty or path-traversal values).
- Resolution order in `orch-ctl.sh is-active <sid>` (reads **only** state files, never `$CLAUDE_ORCHESTRATE` directly, so hooks and Bash-invoked `/orchestrate status` always agree even after `unset CLAUDE_ORCHESTRATE`):
  1. Per-session file `sessions/<sid>.json` (`.active == true` → exit `0`, `false` → exit `1`) — covers both `/orchestrate on|off` (`source: "session"`) and `CLAUDE_ORCHESTRATE=1` materialized by `session-start.sh` (`source: "env"`).
  2. Global `config.json` `.defaultActive` (`true` → exit `0`, `false` → exit `1`).
  3. Default inactive (exit `1`).
- `/clear` and `/fork` semantics: both create new session IDs. Without `CLAUDE_ORCHESTRATE=1`, `/clear` resets a per-session `on` override (inheriting `defaultActive`). Under `CLAUDE_ORCHESTRATE=1`, the parent Claude Code process still passes the env var to its own `SessionStart` hooks so fresh `/clear` and `/fork` session IDs materialize `active: true, source: "env"`; meanwhile `/orchestrate off` writes `active: false, source: "session"`, which `session-start.sh` never overwrites on `resume`/`compact`. When a `fork` starts inactive, `session-start.sh` emits a 1-line retraction so prior protocol text in the forked transcript doesn't leave the session "half on".
- Refresh & pruning: `session-start.sh` calls `orch-ctl.sh touch "$session_id"` (updates mtime when a session file already exists so long-lived resumed sessions don't expire) and opportunistically runs `orch-ctl.sh prune` to delete session files older than 30 days (`find ... -type f -name '*.json' -mtime +30 -delete`).

### 4.4 `hooks/hooks.json`

- `${CLAUDE_PLUGIN_ROOT}` **must be quoted** inside command strings so `claude plugin validate --strict` passes (verified on `2.1.357`).
- `SessionStart` omits a narrow matcher so **all** sources (`startup`, `resume`, `compact`, `clear`, `fork`) trigger it.

```json
{
  "description": "Inject orchestrator protocol on active sessions and block direct main-thread edits while active.",
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/session-start.sh\"",
            "timeout": 10
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/guard-main.sh\"",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

### 4.5 Scripts (`scripts/*.sh`, all `chmod +x`)

Convention: `#!/usr/bin/env bash` + `jq`, matching `~/.claude/hooks/guard-chezmoi`.

- **`scripts/orch-ctl.sh`:**
  - Accepts `--data-dir <dir>` (falling back to `$CLAUDE_PLUGIN_DATA`); fails non-zero if unset or if `jq` is missing.
  - Subcommands:
    - `on <sid>` — writes `sessions/<sid>.json` with `active: true, source: "session"`
    - `off <sid>` — writes `sessions/<sid>.json` with `active: false, source: "session"`
    - `init-env <sid>` — if `sessions/<sid>.json` does not exist yet, writes `active: true, source: "env"` atomically; if it already exists, leaves it untouched
    - `status [sid]` — reads `sessions/<sid>.json` (reporting `session override` or `env` from `.source`) then `config.json` (`global default`)—never checks `$CLAUDE_ORCHESTRATE` directly—and prints effective state (`active` / `inactive`), source, session ID, and `defaultActive` value
    - `default on|off` — updates `config.json` atomically
    - `is-active <sid>` — reads only `sessions/<sid>.json` then `config.json`; exit `0` if active, exit `1` if inactive (no stdout)
    - `touch <sid>` — if `sessions/<sid>.json` exists, refreshes its mtime with `touch`
    - `prune` — deletes session files older than 30 days
- **`scripts/session-start.sh`:**
  - Fails open (`exit 0`, empty stdout) if `jq` is missing, `CLAUDE_PLUGIN_DATA` is unset, or stdin JSON is malformed.
  - Reads `.session_id` and `.source` from stdin JSON.
  - When `CLAUDE_ORCHESTRATE` is `1` or `true`:
    1. If `CLAUDE_ENV_FILE` is non-empty, appends `unset CLAUDE_ORCHESTRATE` to `$CLAUDE_ENV_FILE` so Bash-spawned child processes (`claude -p`, scripts) never inherit it.
    2. Calls `orch-ctl.sh init-env "$session_id"` (materializes `active: true, source: "env"` if no state file exists yet; leaves existing `/orchestrate off` overrides intact).
  - Calls `orch-ctl.sh touch "$session_id" >/dev/null 2>&1 || true` and `orch-ctl.sh prune >/dev/null 2>&1 || true`.
  - Checks `orch-ctl.sh is-active "$session_id"`:
    - If inactive and `.source == "fork"`, emits:
      ```json
      {
        "hookSpecificOutput": {
          "hookEventName": "SessionStart",
          "additionalContext": "Orchestrator mode is OFF in this forked session; any earlier orchestrator delegation rules in conversation history no longer apply."
        }
      }
      ```
    - If inactive and `.source != "fork"`, exits `0` with empty stdout (zero idle context cost).
  - If active, reads `${CLAUDE_PLUGIN_ROOT}/protocol.md` and emits:
    ```json
    {
      "hookSpecificOutput": {
        "hookEventName": "SessionStart",
        "additionalContext": "<contents of protocol.md>"
      }
    }
    ```
  - Does **not** check `.model` here (absent from `SessionStart` payloads in `2.1.357`).
- **`scripts/guard-main.sh`:**
  - Fails open (`exit 0`, empty stdout) if `jq` is missing, `CLAUDE_PLUGIN_DATA` is unset, or stdin JSON is malformed.
  - Reads `.agent_id`, `.session_id`, `.model`, `.cwd`, and target path (`.tool_input.file_path // .tool_input.notebook_path // empty`) from stdin JSON.
  - If `agent_id` is non-null and non-empty → subagent call → exits `0` (allows; existing `~/.claude/hooks/guard-chezmoi` still guards chezmoi-managed files inside subagents).
  - If `session_id` is empty or `orch-ctl.sh is-active "$session_id"` returns non-zero → exits `0` (allows).
  - **Plan Mode allowlist:** Resolve target path (prefixing `.cwd/` when relative; normalizing path traversal segments such as `..`). If it falls under `$HOME/.claude/plans/` or `<cwd>/.claude/plans/`, exit `0` so Plan Mode can write plan files.
  - Otherwise build `permissionDecisionReason`:
    - Instruct Opus to delegate edits to `orchestrator:executor` (or resume an active executor with `SendMessage`),
    - Explicitly state **not to work around this guard by editing files through Bash either**,
    - Note `/orchestrate off` to disable orchestrator mode,
    - If `.model` is non-empty and does not contain `opus` (case-insensitive), append: `Note: this session is running on <model>; switch to /model opus for Opus planning.`
  - Emit:
    ```json
    {
      "hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",
        "permissionDecisionReason": "<reason>"
      }
    }
    ```

### 4.6 Agent (`agents/executor.md`)

> Platform constraint: Do **not** put `permissionMode` or `hooks` in plugin agent frontmatter—Claude Code ignores `permissionMode` on plugin agents, and hooks belong in `hooks/hooks.json`. Global `defaultMode: "auto"` in `~/.claude/settings.json` governs permissions.

- Frontmatter:
  - `name: executor`
  - `description`: `"Only invoke when orchestrator mode is active. Implementation, verification, and commit worker on Sonnet dispatched by the orchestrator."` (scoped so Claude does not pick it in normal sessions)
  - `model: sonnet`
  - `disallowedTools: [Agent]` (keeps topology strictly 2-level; no nested spawning)
- Retains full edit tools, `Bash`, `Skill`, and MCP access.
- Body:
  - Follow the brief's ordered steps and run its verification commands.
  - Bounded retry loop: up to **2 retries** on obvious local check failures.
  - Stop immediately and report back (without improvising) on any `Re-plan if:` trigger, missing decision, or unexpected environment mismatch.
  - Own `git commit`, `git push`, and chezmoi apply/sync when instructed after Opus reviews the diff; stage only the files changed for the task by exact path (`git add <file1> <file2>`)—never `git add -A` or `git add .`—so pre-existing uncommitted work is never swept in.
  - Return a tight summary: files changed, verification commands + outcomes, and any blockers or decisions needed.

### 4.7 Protocol (`protocol.md`, ~60–80 lines, < 9,000 chars, Additive Overlay)

Single source of truth injected on active `SessionStart` and read immediately on `/orchestrate on`. Must stay strictly under **9,000 characters** (headroom below Claude Code's 10,000-character `additionalContext` cap, enforced by a unit test):

- **Main-thread boundary:** Direct file edits are blocked out-of-band by `guard-main.sh` (except Plan Mode writes under `.claude/plans/`). Keep main-thread `Bash` strictly read-only (`git status`, `git diff`, `git log`, `rg`, checks, `gh`, `chezmoi managed`) and never edit files through `Bash`.
- **Direct answers stay direct:** Questions, explanations, reviews, and discussions are answered on the main thread without spawning subagents.
- **Reconnaissance via built-in `Explore`:** Dispatch Claude Code's built-in `Explore` subagent with `model: "haiku"` for broad codebase or log searches (omitting `model` causes `Explore` to inherit Opus); read targeted files directly only once narrowed.
- **Pre-delegation working-tree check:** Run `git status --short` before delegating and list any pre-existing dirty or untracked files in the brief so they stay excluded from diffs and commits. If the task needs to edit any file that is already modified in `git status --short`, **ask the user before delegating** so pre-existing hunks aren't swept into the commit when staging by exact path.
- **Brief depth matched to task size:**
  - Trivial follow-up (rerun a check, apply an already-agreed tweak): 2–3 line `SendMessage` to the existing `orchestrator:executor`.
  - Multi-step work: structured brief covering ordered steps, exact files/symbols/changes, skills or MCP tools to apply, verification commands + expected output, known pitfalls, and explicit `Re-plan if:` triggers.
- **Single-executor continuity & async waiting:** Reuse one `orchestrator:executor` per task via `SendMessage` to keep context and prompt cache warm (no parallel worktree fan-out in v0.1). **Both** the initial `orchestrator:executor` dispatch (which can run in the background) and `SendMessage` follow-ups to a finished agent can return immediately and deliver results asynchronously—end the turn and wait for the reply rather than polling or assuming completion.
- **Review & commit handoff:** When `orchestrator:executor` reports back, inspect `git status` / `git diff` (and targeted reads) on the main thread. Send targeted fixes back via `SendMessage`, capped at **2 review rounds** before escalating remaining issues to the user. Once verified, instruct `orchestrator:executor` to commit/push (staging only the files it changed by exact path) and run chezmoi apply/sync when applicable.

### 4.8 Toggle Skill (`skills/orchestrate/SKILL.md`)

- Frontmatter:
  - `name: orchestrate`
  - `description`: `"Toggle Opus planner / Sonnet executor orchestrator mode for this session or globally."` (one-line human-facing summary)
  - `disable-model-invocation: true` (zero idle context cost)
  - `argument-hint: "[on|off|status|default on|default off]"`
- Behavior:
  - Runs `"${CLAUDE_PLUGIN_ROOT}/scripts/orch-ctl.sh" --data-dir "${CLAUDE_PLUGIN_DATA}" <subcommand> "${CLAUDE_SESSION_ID}"` (plain `${CLAUDE_SESSION_ID}`—Claude Code does not substitute bash default-value expressions like `${CLAUDE_SESSION_ID:-...}` in skill text).
  - On `on`: enables the session override, reads `${CLAUDE_PLUGIN_ROOT}/protocol.md` so rules take effect immediately without waiting for restart or `/compact`, reminds the user to run `/model opus` if not currently on Opus, and notes that per-session `on` resets on `/clear`, `/fork`, or `/orchestrate off`.
  - On `off`: disables the session override **and explicitly states that the orchestrator delegation rules no longer apply for this session—resume handling edits and tasks directly on the main thread** (since prior injected context remains visible in history).
  - On `status` / empty args: prints `orch-ctl.sh status` output concisely.
  - On `default on|off`: updates `config.json` for future sessions.

---

## 5. Build Order (Phase 1 — Only After Phase 0 Passes)

1. Initialize `/Users/bernat/Projects/thisisbernat/orchestrator` (`git init -b main`, MIT `LICENSE`, `.gitignore`), then write `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
2. Implement `scripts/orch-ctl.sh`, `scripts/session-start.sh`, `scripts/guard-main.sh` (`chmod +x`), and `hooks/hooks.json` (with quoted `${CLAUDE_PLUGIN_ROOT}`).
3. Write `protocol.md`, `agents/executor.md`, and `skills/orchestrate/SKILL.md`, then review all three against `dear-agent` (`SKILL.md` + `SKILL-MECHANICS.md`).
4. Write `tests/hooks.test.sh` and `README.md`.
5. Run all static checks, automated unit tests, and live `--plugin-dir` smoke tests (Section 6).
6. Commit on `main`, create `thisisbernat/orchestrator` on GitHub via `gh repo create --public` (matching `garage`), push `main`, and tag `orchestrator--v0.1.0` via `claude plugin tag`.
7. Install cleanly via chezmoi: add `orchestrator-marketplace` to `extraKnownMarketplaces` and `"orchestrator@orchestrator-marketplace": true` to `enabledPlugins` in `/Users/bernat/.local/share/chezmoi/private_dot_claude/settings.json.tmpl`, commit & push chezmoi `main`, and run `chezmoi apply ~/.claude/settings.json`. When Claude pushes `thisisbernat/dotfiles`, `~/.claude/hooks/sync-fleet` syncs `hidrogen` and `fluor` automatically; run `ssh hidrogen ~/.local/bin/chezmoi-sync` and `ssh fluor ~/.local/bin/chezmoi-sync` manually only if pushing outside Claude Code.

---

## 6. Verification Plan

### 6.1 Static Manifest & Syntax Checks

- `claude plugin validate --strict /Users/bernat/Projects/thisisbernat/orchestrator` (passes with quoted `${CLAUDE_PLUGIN_ROOT}`)
- `jq empty .claude-plugin/plugin.json .claude-plugin/marketplace.json hooks/hooks.json`
- `bash -n scripts/*.sh tests/*.sh`
- `shellcheck scripts/*.sh tests/*.sh` (if installed)

### 6.2 Automated Unit Tests (`tests/hooks.test.sh`)

Run against a temp data dir passed via `--data-dir` / `CLAUDE_PLUGIN_DATA`:

1. Missing `--data-dir` and unset `CLAUDE_PLUGIN_DATA` → `orch-ctl.sh` exits non-zero (no silent `~/.local/state` fallback); `session-start.sh` and `guard-main.sh` fail open (`exit 0`, empty stdout).
2. Default-off session → `session-start.sh` prints empty stdout; `guard-main.sh` allows.
3. Active session → `session-start.sh` emits valid `SessionStart` JSON containing `protocol.md`; `guard-main.sh` denies main-thread `Edit`, `Write`, and `NotebookEdit` with valid `PreToolUse` JSON mentioning the no-Bash-edit rule.
4. Plan Mode writes (`$HOME/.claude/plans/foo.md` and `<cwd>/.claude/plans/foo.md`) on an active session → `guard-main.sh` allows.
5. Non-Opus `.model` on denied `PreToolUse` → denial reason appends the `/model opus` note; Opus `.model` → omits it.
6. Subagent call (`agent_id` set) on active session → `guard-main.sh` allows.
7. `CLAUDE_ORCHESTRATE=1` causes `session-start.sh` to append `unset CLAUDE_ORCHESTRATE` to `$CLAUDE_ENV_FILE` and materialize `sessions/<sid>.json` (`active: true, source: "env"`); with `CLAUDE_ORCHESTRATE` unset afterwards, `orch-ctl.sh is-active` and `status` both report active (`env`); `orch-ctl.sh off` writes `active: false, source: "session"` and a subsequent `session-start.sh` with `CLAUDE_ORCHESTRATE=1` preserves `active: false`; per-session `off` also overrides `default on`.
8. Per-session isolation (session A `on` does not affect session B).
9. All `SessionStart` sources (`startup`, `resume`, `compact`, `clear`, `fork`): active sessions inject `protocol.md`; `/clear` and `/fork` with fresh session IDs inherit `defaultActive`; `source: "fork"` when inactive emits the 1-line fork retraction `additionalContext`, while `startup`/`resume`/`compact`/`clear` when inactive still emit empty stdout.
10. Mtime refresh + pruning: `session-start.sh` refreshes an existing session file's mtime on `resume` so it survives pruning, while untouched files >30 days old are removed.
11. Malformed JSON or missing `session_id` fails open cleanly (`exit 0`, empty stdout).
12. `protocol.md` character count is strictly `< 9000` (stays below Claude Code's 10,000-char `additionalContext` truncation cap).

### 6.3 Live Claude Code Smoke Tests

Using `claude --plugin-dir /Users/bernat/Projects/thisisbernat/orchestrator`:

1. `claude plugin details` confirms minimal idle token cost (only 1 subagent description, `/orchestrate` hidden from model invocation, zero `SessionStart` output when off).
2. `/orchestrate status` reports inactive (`global default: off`).
3. `/orchestrate on` → confirm state file is created inside real `${CLAUDE_PLUGIN_DATA}` (not `~/.local/state`), main-thread edit is denied (with no-Bash-edit reminder), Plan Mode write to `~/.claude/plans/` succeeds, `Explore` runs on Haiku when passed `model: "haiku"`, Opus delegates to `orchestrator:executor`, async dispatch and `SendMessage` follow-ups wait for replies, pre-existing dirty working-tree files remain unstaged after executor commits by exact path, and `/orchestrate off` retracts the protocol and restores direct edits immediately.
4. `/clear` while `default on` still injects `protocol.md` (all `SessionStart` sources matched).
5. `CLAUDE_ORCHESTRATE=1 claude --plugin-dir /Users/bernat/Projects/thisisbernat/orchestrator --model opus` starts active with Claude Code's full default system prompt intact, `/orchestrate status` reports active (`env`), and a nested `claude -p` does not inherit `CLAUDE_ORCHESTRATE`.
6. Existing `~/.claude/hooks/guard-chezmoi` still blocks edits to chezmoi-managed files inside `orchestrator:executor`.

---

## 7. Known Pitfalls & Verified `2.1.357` Behavior

- **Bash tool lacks `CLAUDE_PLUGIN_DATA`:** Commands executed by the Bash tool don't inherit `CLAUDE_PLUGIN_DATA`. Always substitute and pass `--data-dir "${CLAUDE_PLUGIN_DATA}"` from `SKILL.md` and avoid silent `~/.local/state` fallbacks.
- **`/clear` and `/fork` emit new session IDs:** Both fire `SessionStart` with sources `clear` and `fork`, so omit narrow `SessionStart` matchers and let new sessions inherit `CLAUDE_ORCHESTRATE` / `defaultActive`.
- **Plan Mode writes hit `PreToolUse`:** Writing a plan triggers main-thread `Write`; allowlist `$HOME/.claude/plans/` and `<cwd>/.claude/plans/` in `guard-main.sh`.
- **Strict manifest validation:** `claude plugin validate --strict` rejects unquoted `${CLAUDE_PLUGIN_ROOT}` in `hooks/hooks.json`; wrap the command path in escaped double quotes.
- **Chezmoi-managed `settings.json`:** `~/.claude/settings.json` comes from `/Users/bernat/.local/share/chezmoi/private_dot_claude/settings.json.tmpl`; running `claude plugin install` edits it in place and stops the 15-minute sync across machines.
- **Additive vs. replacement system prompt:** Dropping `--agent orchestrator:orchestrator` preserves Claude Code's full default system prompt in every mode.
- **`model` field placement:** Absent in `SessionStart` payloads (headless tests even with `--model`), present in `PreToolUse`—emit the non-Opus reminder in `guard-main.sh` denials and `/orchestrate on`.
- **Skill variable substitution:** Claude Code does not substitute bash default-value expressions like `${CLAUDE_SESSION_ID:-...}` in skill text—use plain `${CLAUDE_SESSION_ID}`.
- **Async dispatch & `SendMessage`:** Both the initial `orchestrator:executor` dispatch (which can run in the background) and `SendMessage` follow-ups to a finished subagent can return immediately and deliver results later; end the turn and wait for the reply instead of polling or assuming completion.
- **Forks carrying stale protocol text:** Forking after `/orchestrate on` keeps prior protocol text in the conversation history under a new unguarded session ID (and the hook input omits the parent session ID). `session-start.sh` injects a 1-line retraction whenever `source == "fork"` starts inactive.
- **`CLAUDE_ORCHESTRATE=1` inheritance & split-brain status:** Do **not** check `CLAUDE_CODE_CHILD_SESSION`—hooks see it as `1` even in normal top-level sessions on `2.1.357`. Appending `unset CLAUDE_ORCHESTRATE` to `$CLAUDE_ENV_FILE` is sufficient to stop nested `claude -p` sessions from inheriting it; materializing `active: true, source: "env"` into `sessions/<sid>.json` keeps `guard-main.sh`, `is-active`, and Bash-invoked `/orchestrate status` in sync.
- **10,000-character `additionalContext` cap:** Claude Code truncates `additionalContext` above 10,000 characters, replacing it with a file path and short preview. Keep `protocol.md` strictly `< 9,000` characters (enforced by Unit Test #12).
- **Same-file pre-existing edits:** Staging by exact path still stages the whole file, including uncommitted hunks. Opus asks before delegating edits to any file that already shows as modified in `git status --short`.
- **`Explore` model & tools:** Built-in `Explore` inherits Opus unless `model: "haiku"` is passed explicitly; on `2.1.357` it has `Bash` with no `Grep`/`Glob` and is read-only only by instruction. We still prefer it over a custom `scout` to avoid shipping an extra always-loaded custom subagent description.
- **Ignored frontmatter in plugin agents:** `permissionMode` is ignored on plugin subagents; rely on session `defaultMode` (`auto` in `~/.claude/settings.json`) and root `hooks/hooks.json`.
- **30-day session pruning:** Refresh mtime on `SessionStart` (`touch`) so resumed long-lived sessions don't lose their override.
- **Cost economics:** Opus 5.6 vs. Sonnet 5.6 is a ~2× ratio—run Phase 0 first to confirm real net savings or quality wins before building Phase 1.
