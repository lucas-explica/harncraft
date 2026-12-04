# Real-agent benchmarks

The runner launches the installed **Claude Code and Codex CLIs**, not a simulated model. A run requires a working local CLI, authentication and quota. No API key is introduced by Harncraft. Synthetic inputs only; never run on sensitive workspaces. Review host permissions, installed global plugins and settings before using `--live`. The runner never bypasses hook trust, sandbox or approvals. For Windows, use an environment where `claude` and `codex` are directly executable by Node (e.g. WSL or native binaries; npm `.cmd` shims are not supported by this runner).

```sh
npm run benchmark
npm run benchmark -- --live --target codex --repeats 3 --out benchmark-results/codex.json
npm run benchmark -- --live --target claude --repeats 3 --out benchmark-results/claude.json
```

Default is a cost-free plan and version probe, no agent task execution. Each live repetition runs baseline and precompiled Harncraft against three identical synthetic briefs in separate temporary directories. The order alternates by repetition. The scoring code independently checks artifacts, exact JSON and preservation of inputs; the harness additionally checks workflow state and absence of self-approval. It records elapsed wall time, process status, and usage if the host reports it. No prompts or raw agent output are written to the report; temporary workspaces are deleted. Results are descriptive, not statistically conclusive. Authentication errors and timeouts are recorded as failed processes, not counted as successful executions. The runner does not force-trust generated hooks; this benchmark does not establish hook enforcement or actual subagent delegation. It also does not measure discovery or clarification quality because the candidate is precompiled. Use repeated trials and publish host versions and limitations. Claude Code and Codex were not installed in the initial development environment; no live performance results are claimed.

References: https://developers.openai.com/blog/eval-skills and https://code.claude.com/docs/en/cli-reference.

## Efficiency comparison (v0.3)

```sh
npm run benchmark -- --efficiency
npm run benchmark -- --efficiency --live --target codex --repeats 3
npm run benchmark -- --efficiency --live --target claude --repeats 3
```

Compares balanced vs lean profile recommendations using the same task, artifact checks and gates. The reviewer is discretionary for non-approval fixtures in both variants; the approval fixture keeps required review. Both use the same compact runtime. Compare success rate, elapsed time and raw host usage together. This is not a v0.2 vs v0.3 comparison and does not establish a savings percentage without live runs. The report preserves provider-specific usage fields and counts completed runs with usage available. Cache semantics differ across hosts.
