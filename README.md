# Harncraft

**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

**Better harnesses. Better agents.**

Turn human knowledge into reliable, portable AI workflows. Harncraft is an open-source, agent-agnostic harness builder for Claude Code and Codex. Bring your documents, describe your goal, and let your existing AI agent design the smallest useful harness.

## Quick start — copy, paste, describe

Open your project in Claude Code or Codex. Copy the following text into its chat:

> Build a Harncraft harness in my current project. Read https://github.com/lucas-explica/harncraft/blob/main/BOOTSTRAP.md and follow its protocol. Obtain the repository in a temporary directory if needed, inspect the source before running it, and do not overwrite my existing files. I will provide my goal and documents. Investigate before asking, make safe reversible decisions autonomously, and ask only about material uncertainty or required approvals. Support Claude Code and Codex by default.

Then describe what you want or attach your documents. The agent handles discovery, clarification, specification, installation and verification. It uses your language, not a fixed interview. If it cannot access GitHub, download the repository and point it to the local `BOOTSTRAP.md`. Review the repository and preferably pin a trusted release or commit before running code. Node.js 20+ is required; no API key, npm install or service account is needed for the CLI itself. Your existing AI plan/tool access still applies. **The GitHub URL is the intended publishing location; the initial source bundle must be published there before this quick start works.**

## Operational efficiency — Lean by default

Harncraft minimizes work, not just response length. Inspired by [Ponytail](https://github.com/DietrichGebert/ponytail), it favors reuse, native features, small complete changes, targeted reads and local deterministic checks. No extra plugin or API key is needed. The default `lean` profile recommends optional specialists only for complex steps; required review, acceptance checks and human approvals remain intact. `balanced` and `deep` allow more discretionary delegation.

Use `node .harncraft/runtime.mjs context` for the current step, `status --compact` for progress, `preflight` for read-only checks, and `efficiency` for local context-size diagnostics. For full audit history use `status`. Run `npm run benchmark -- --efficiency` to plan a paired profile comparison; add `--live` only when ready to use your agent quota. No fixed savings are promised. See [operational efficiency](docs/efficiency.md).

## What is implemented in v0.3?

- Agent-driven discovery, clarification and minimal harness design via the bootstrap protocol.
- Canonical JSON specification, traceable rules, autonomy, portable skills and native specialized subagents for Claude Code and Codex.
- Dependency-free local CLI: dry-run compilation, collision detection, preservation of existing instructions/settings, hashes and verification.
- Native PreToolUse and SessionStart hooks (opt-in through the spec; default for newly initialized native targets). Guard explicit writes to protected artifacts, obvious dangerous shell commands and human-only control commands. No permission escalation.
- Persistent task state, checked-artifact approvals, bounded failed-check retries, and detection of changes to previously approved artifacts.
- Automatic evidence-based evolution proposals at completion or retry exhaustion, from repeated check failures and explicit feedback; candidate hashes and human-controlled application.
- Real CLI benchmark runner: paired baseline vs harness, synthetic tasks, independent artifact scoring, time and process status. Run it only on trusted disposable synthetic projects; it uses your signed-in agent and may consume quota.

The runtime is cooperative, not a security boundary. Hooks must be enabled and trusted in the host; arbitrary shell scripts, MCP calls, alternate tool paths and direct filesystem access can bypass heuristics. Codex inherits parent sandbox/permissions; read-only agent instructions there are not a hard access boundary. No automatic escalation or background scheduler. Semantic reasoning remains host-agent driven. See [security and evolution](docs/security-evolution.md) and [benchmarks](benchmarks/README.md).

## Local development / manual setup

```sh
node bin/harncraft.mjs init --root /path/to/project
# Have your agent fill /path/to/project/.harncraft/spec.json
node bin/harncraft.mjs validate --root /path/to/project
node bin/harncraft.mjs compile --root /path/to/project
node bin/harncraft.mjs compile --apply --root /path/to/project
node bin/harncraft.mjs verify --root /path/to/project
npm test
```

Example: `examples/research.json` is a synthetic, valid canonical spec. Copy it into a scratch project's `.harncraft/spec.json` to test the compiler. Never use private user material as a public test fixture.

In a compiled project, ask your agent: “Run this task using Harncraft: [task].” The generated playbook explains how to start, complete, resume and verify steps. When explicit approval is needed, run `node .harncraft/runtime.mjs approve --step STEP_ID` yourself. `node .harncraft/runtime.mjs status` shows the current task. New tasks require the previous one to finish. A failed check increments the retry counter; the user may reset a blocked step with `retry --step ID`. After a completed run, `evolve` proposes improvements; review the candidate before personally running `evolve-apply`. Restart/reload the host and review native hooks before relying on them. Review generated files before committing them; do not commit private input or operational logs unintentionally.

## Architecture

Human intent → discovery → clarification → canonical specification → compiler → native agent instructions + skills → cooperative runtime → evidence and approval.

The canonical specification belongs to the user. Platform adapters render it; they do not silently weaken rules. The runtime uses local files and built-in checks. See [specification](docs/specification.md) and [roadmap](docs/roadmap.md).

## Contributing

Run `npm test`. Add regression tests for adapter output, conflicts and workflow changes. Keep the core dependency-free unless a dependency has a concrete benefit. Design for minimum complexity, portability and meaningful autonomy. PRs welcome.

License: Apache-2.0.
