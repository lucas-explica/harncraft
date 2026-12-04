# Specification v1

Canonical file: `.harncraft/spec.json`. All generated platform instructions are derived from it. The agent writes it after discovery; the CLI validates and compiles it without an LLM or network call.

| Field | Meaning |
|---|---|
| schemaVersion | Integer 1 |
| name | Lowercase slug, 1–64 characters |
| objective | User's desired outcome |
| targets | Unique subset of `claude`, `codex`, `generic` |
| efficiency | Optional `{ "profile": "lean" }` (default), `balanced`, or `deep` |
| rules[].scope | Optional `global` (default) or `step`; only allow/assume can be scoped, and a step reference is required |
| workflow[].complexity | Optional `simple`, `normal` (default), or `complex` |
| workflow[].optionalAgentIds | Optional discretionary specialists; distinct from required `agentIds` |
| autonomy | `mode` = autonomous/balanced/guided; `maxRepairAttempts` = integer 1–5 (runtime counts failed completion checks; not all agent attempts) |
| rules | Objects with unique lowercase `id`, `text`, `source`, `policy` (allow/assume/ask/deny) |
| workflow | Ordered steps: `id`, `description`, `acceptance`, `approval` boolean, `ruleIds` array, `checks` array |
| skills | Optional reusable skills, each with `id`, `description` (single line, <=240 characters), `instructions` |
| agents | Optional list of `id`, `description`, `instructions`, `role` (`read-only` or `worker`) |
| workflow[].agentIds | Optional list of specialist IDs |
| security | Optional `{ "hooks": true, "protectedPaths": [] }`; generic target cannot provide required native hooks |
| assumptions | Array of explicit reversible assumptions |
| openQuestions | Objects with `question` and `severity` (blocking/nonblocking); blocking questions prevent compilation |

Checks are local and non-executable: `{"type":"file-exists","path":"out.md"}`, `{"type":"json-valid","path":"out.json"}`, `{"type":"max-chars","path":"title.txt","max":40}`, `{"type":"contains","path":"out.md","text":"Sources"}`. Paths must be relative to the project, not symlinks. These check artifacts, not truth or semantic correctness. A successful check does not prove all acceptance criteria. Semantic acceptance and rule compliance are reviewed by the agent; use independent review where the host permits it.

The runtime records one active workflow per project. `complete` requires evidence and passing checks. Approval steps remain pending until an explicit `approve --step ID`; checked artifacts are hashed and rechecked before approval. This is a cooperative local gate, not a security boundary or human identity verification. The user should issue approval themselves. If checked artifacts change while pending, approval fails; v0.1 requires manual recovery (preserve state and reconcile with the user). The runtime has no shell command executor or external service integration. Manual filesystem changes or other agent tools can bypass the gate; configure host sandboxing separately. Do not store credentials or sensitive source contents in state or commit them without review.

The builder recommends new skills and workflows from context; it does not infer them deterministically. The user’s existing host agent provides intelligence. Additional platform adapters can be added to the registry in `bin/harncraft.mjs`; generic uses the AGENTS.md and Agent Skills conventions, not a claim of universal support.

For security, repair limits and evolution see [security-evolution.md](security-evolution.md). Native specialist definitions are optional; Codex specialists inherit host permissions. Existing v1 specs without the new fields remain valid.

See [operational efficiency](efficiency.md) for scoped context, compact output and routing.
