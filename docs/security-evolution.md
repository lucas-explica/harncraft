# Security, specialists and evolution

## Native integration

`agents` is an optional list of `{id, description, role, instructions}`. Assign `agentIds` on relevant workflow steps. Claude uses `.claude/agents/<id>.md` (read-only specialists get Read, Grep, Glob); Codex uses `.codex/agents/<id>.toml` (inherits host access; read-only is an instruction, not enforcement). Models inherit host defaults. The parent delegates only when justified; a generated definition does not prove delegation occurred.

`security: {"hooks":true,"protectedPaths":["private"]}` installs PreToolUse and SessionStart command hooks in `.claude/settings.json` and `.codex/hooks.json`. Existing unrelated settings are preserved on first compilation; later manual edits to managed settings block recompilation. Hook trust is a separate host action. Restart/reload, inspect `/hooks` and approve only trusted definitions. Do not bypass hook trust. Start from the project or a descendant; hook commands locate the nearest compiled runtime. Generic cannot provide native hooks and fails validation if hooks are required. Host versions, shell portability and live behavior require real-client tests.

PreToolUse protects managed files, policy/state, explicitly protected paths, and pending/approved checked artifacts from recognized write tools. It blocks obvious human-only control commands and common destructive shell patterns. SessionStart reports integrity and status. It does not grant permissions. Shell pattern matching is heuristic, not a parser or sandbox: scripts, obfuscated commands, alternative tools, symlinks, MCP or direct edits can bypass it. Keep host sandbox and permissions enabled. Do not expose sensitive files to an agent merely because a hook exists. There is no cryptographic human authentication. Runtime approvals are local cooperative control.

## Bounded retries

`complete --evidence ...` runs built-in checks; failed completion submissions are recorded and count towards `maxRepairAttempts`. After the limit, the step is blocked. The user can run `retry --step ID` to reset the counter. This does not count internal LLM attempts. Approved checked files remain hash-bound across subsequent steps. If an approved file changes, reconcile manually; do not forge state.

## Automatic evolution

The runtime automatically writes a proposal when a task completes or a step reaches its failed-check limit. The agent can also run `evolve` on demand. It scans current and archived check-failure events. Two or more failures for a still-existing check add a preflight reminder to the relevant step. It also consumes feedback recorded with:

```sh
node .harncraft/runtime.mjs feedback --step report --file report.md --contains Sources --evidence "The sources section was missing."
node .harncraft/runtime.mjs evolve
```

The feedback command supports file existence and literal content checks, not arbitrary commands. Only record checks grounded in real feedback. The proposal contains the base and candidate hashes, complete candidate and changes. Inspect `.harncraft/evolution/proposal.json`. If appropriate, personally run `node .harncraft/runtime.mjs evolve-apply` after the active task is completed. This recomputes the proposal, checks the hashes, dry-runs compilation, archives the old specification and recompiles. It never removes gates, relaxes permissions or installs dependencies. No silent auto-apply. Application is local, not a multi-file transaction; back up or commit the project before applying. The existing manifest detects partial/drifted installs. Semantic improvements beyond these deterministic patterns remain agent-proposed and human-reviewed.

## Official references

- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/hooks
- https://developers.openai.com/codex/subagents
- https://developers.openai.com/codex/hooks
