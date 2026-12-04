# Operational efficiency — Lean by default

Inspired by [Ponytail](https://github.com/DietrichGebert/ponytail)'s philosophy of avoiding unnecessary work, Harncraft applies an independently written policy to coding and non-coding workflows. No third-party skill is installed. Save work, not just prose: reuse, minimize complexity, load context on demand, delegate only when useful, and prefer objective local checks. Do not omit requested features or quality/safety gates. The host agent interprets the policy; the runtime cannot guarantee its adherence or a fixed token bill.

## Routing

`efficiency.profile` defaults to `lean`, including older v1 specifications. `workflow[].agentIds` identifies required specialists; `optionalAgentIds` identifies discretionary specialists. `complexity` defaults to `normal`.

| Profile | Optional specialists recommended |
|---|---|
| lean | Complex steps only |
| balanced | Normal and complex steps |
| deep | All steps |

Required specialists are never filtered. An agent may invoke an optional specialist when a concrete unresolved need warrants it, subject to host permissions. If required review is unavailable, report the blocker; do not claim it happened. Profiles change recommendations, not model selection or approval/check requirements. No API keys or dependencies added.

## Context and audit

- `node .harncraft/runtime.mjs context`: objective, current step, acceptance, checks, applicable rules, assumptions, pending approval and routing. All rules remain global unless explicitly scoped; `ask` and `deny` cannot be scoped. Read source evidence as necessary.
- `node .harncraft/runtime.mjs status --compact`: small state summary without the full history. `start`, `complete`, `approve` and `retry` accept `--compact` for output only; persistence and validation are unchanged. Only users may approve/retry.
- `node .harncraft/runtime.mjs preflight`: runs current-step deterministic checks without consuming a repair attempt or changing state. It does not replace the final checks or semantic review.
- `node .harncraft/runtime.mjs efficiency`: measures UTF-8 bytes of full and compact state, current context, spec and playbook. These are local payload sizes, not model tokens or costs.
- `status` without flags preserves full audit history. All previous approvals and evidence remain available. Do not repeatedly read the whole spec or transcript if the current context is sufficient.

## Evaluate actual savings

`npm run benchmark -- --efficiency` plans a balanced vs lean comparison. `npm run benchmark -- --efficiency --live --target codex --repeats 3` runs it with the installed CLI. Both variants have the same task, artifact checks and approval gates; optional delegation recommendations differ. Record actual usage, cost when available, elapsed time, completion and quality together. Raw usage is provider-specific (cache fields differ); do not convert bytes into billed tokens or compare incompatible token counters. This comparison isolates profile recommendations, not the overall improvement from v0.2. The ordinary baseline vs harness benchmark is still available. No live savings have been measured in the development environment.

## Upgrade

Finish the current task first, back up existing files, review the new release and run the new distribution's compiler in dry-run mode, then apply and verify. The compiler updates its own managed entry block without touching surrounding user text and refuses modified managed files. The same v1 spec is accepted; add optional efficiency/scoping fields only after reviewing their effect. Keep required reviews and mandatory rules intact.
