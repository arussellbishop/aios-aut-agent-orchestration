# AiOS Engineering Benchmark (AEB): protocol specification

**Research title:** *Resource-Efficient Distributed AI Agent Orchestration: An Empirical Evaluation of Productivity, Resilience and Autonomous Software Engineering on Legacy Hardware.*

**Protocol state:** planned. No pilot has been run. The benchmark is scheduled only after successful live AUT disposable-workspace acceptance. Do not report planned scenarios as measured results.

## Questions and hypotheses

1. Does orchestration increase independently accepted engineering tasks per elapsed hour relative to manual AI-assisted work on the same task set?
2. Does persistent AiOS orchestration improve recovery and completion reliability relative to a single autonomous agent after process or provider interruption?
3. Does adding AUT increase accepted throughput or resilience enough to justify the additional coordination and human supervision time?
4. Do provider exhaustion, disconnection, controller restart and fencing faults preserve task ownership and verified checkpoints without duplicate writes?
5. What are the measured human intervention, monetary cost and energy use on the two hardware classes?

These are hypotheses; no directional result is assumed.

## Four configurations

| Code | Configuration | Controlled treatment |
|---|---|---|
| M | Manual AI-assisted engineering | Human directs an assistant and applies/reviews changes; assistant use and human active time logged |
| S | Single autonomous agent | One bounded agent in one isolated workspace, without persistent cross-session queue orchestration |
| A | AiOS orchestration | Durable queue, provider/model selection, checkpoints, bounded retry and independent verification on AiOS only |
| D | Distributed AiOS/AUT orchestration | Same controller policy with the restricted AUT worker and versioned SFTP artifacts |

Every configuration receives an identical scenario statement, starting tree/commit, tools permitted, independent acceptance tests, maximum elapsed budget and task-specific compute/token cap. Because provider tokenization and limits differ, report per-provider token accounting as observed, not converted to invented equivalent allowances. Provider exhaustion ends an attempt or triggers a predeclared eligible free fallback; no paid route is allowed.

## Bespoke 100-scenario design

The register contains ten strata with ten task variants each (AEB-001–AEB-100):

1. Focused bug repair and regression preservation.
2. Small feature implementation with explicit acceptance tests.
3. Multi-file refactor with behavior preservation.
4. API/schema compatibility and migration.
5. Documentation plus executable example correction.
6. Test diagnosis, flaky-test isolation and non-flaky repair.
7. Provider exhaustion, rate limit and eligible fallback.
8. Process termination, checkpoint restore and controller restart.
9. Network partition, delayed result, duplicate dispatch and stale-fence rejection.
10. Independent-verifier challenge, policy-boundary and resource-budget compliance.

Within each stratum, variants vary repository size, language/tooling, issue ambiguity fixed by a sealed specification, patch scope, test shape, failure timing and difficulty. All tasks use owned or permissively licensed disposable fixtures. Do not publish private project code, credentials, gold patches before evaluation, or operational logs. The scenario register specifies intended fault/acceptance behavior, not completed tasks.

## Ten-task pilot

The pilot uses AEB-001, 011, 021, 031, 041, 051, 061, 071, 081 and 091, one task from each stratum. It first validates the harness and measures task variance; it is not a leaderboard exercise. Recommended design is three paired trials per task/configuration (120 runs). If free provider availability or manual/operator capacity prevents this, reduce the pilot before data collection and record the deviation. Do not change scope after observing outcomes.

## Controls and execution

- Freeze task text, base commit, tests, container/tool versions and time/budget caps before randomization.
- Create a fresh disposable workspace per run; verify starting tree hashes; never share mutable workspaces across configurations or trials.
- Randomize configuration order within each task and run block; use the same machine/time window where possible. Record thermal/load state and whether configurations necessarily run on different hardware.
- Use hidden-from-agent acceptance tests where practical; publish test hashes and verifier implementation after all trials. Have an independent reviewer audit a sample of verdicts and all claimed task completions.
- Do not grant unrestricted permissions. Network access is disabled except where the declared benchmark requires provider access. Record any policy denial as an outcome.
- Cap attempts, wall time and provider use. Stop a run on budget exhaustion. No paid requests, paid resets, paid datasets or auto-purchases.
- Preserve raw data locally under access control; publish only sanitized per-run metadata and artifacts whose licenses permit distribution.

## Primary and secondary metrics

Primary outcome: **independently accepted task throughput**, `accepted tasks / elapsed wall-clock hours`, by configuration, with completion coverage reported alongside it. The relative productivity multiplier is `throughput(configuration) / throughput(M)`, computed only from matched tasks and reported with uncertainty. If manual baseline throughput is zero or task coverage differs, the multiplier is undefined; do not substitute a selected subset silently.

Secondary measures:

- completion and regression-pass rate; independent verifier disagreement;
- time to first patch and time to accepted completion;
- human active minutes, intervention count, escalation count and supervision minutes;
- provider/model changes, recorded exhaustion/auth/rate/timeout signals and attempts;
- checkpoint hash validity, recovery time, duplicate/stale write attempts and ownership violations;
- wall-clock and agent compute time, CPU time, peak memory, energy Wh and confirmed financial cost;
- policy/security violations and environment/setup failures.

Human time is measured with a structured event log; do not infer it from wall-clock time. Energy must be measured at a documented meter or reported `not_measured`; CPU utilization is not an energy substitute. Cost is zero only where eligibility and billing are verified for that run; otherwise report unknown and exclude that run from zero-cost claims.

## Statistical analysis

Use task-matched paired differences and ratios. Report raw denominators, missingness, completion coverage, median and mean with 95% paired bootstrap confidence intervals clustered by task. For binary paired completion, report discordant counts and an exact McNemar interval/test where sample size permits. Include per-task outcomes and hardware/configuration strata. Treat the 10-task pilot as feasibility/descriptive evidence; do not make confirmatory or international-ranking claims from it. Preregister any confirmatory design and analysis before expanding beyond the pilot. Correct for multiple comparisons or clearly label exploratory analyses.

Planned figures after real data collection: paired acceptance/throughput by configuration with confidence intervals; human active minutes versus elapsed time; recovery success/latency by injected fault class; and verified cost/energy versus accepted-task count. Do not render placeholder values as plots.

## Compatibility with public benchmarks

- **SWE-bench Lite:** compatible in principle for patch correctness, if the official harness, dataset version, isolation and task protocol are retained. It does not alone measure persistent recovery, distributed ownership, human time or energy. Report the exact split and harness version; do not combine scores with bespoke AEB tasks. See [SWE-bench Lite](https://www.swebench.com/lite) and [dataset guide](https://www.swebench.com/SWE-bench/guides/datasets/).
- **SWE-bench Pro:** potentially useful for longer-horizon multi-file engineering. The public set and Pro v2 have distinct protocols and versions; use the official task environment and locked evaluation protocol, and avoid unauthorized redistribution. It is not a direct measure of this system's distributed orchestration unless orchestration is the controlled variable. See [Scale Labs SWE-bench Pro v2](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2) and [official harness/dataset](https://github.com/scaleapi/SWE-bench_Pro-os).
- **Terminal-Bench:** suitable for terminal-centric execution and tool-use stress, but task coverage differs from software issue repair. Use the official Harbor-based harness, record the exact release, and report its benchmark results separately from AEB. See [Terminal-Bench](https://github.com/harbor-framework/terminal-bench).

Compatibility requires licensing review, fixed versions and no comparison of scores across different harnesses, budgets or model/provider settings. These benchmarks do not authorize publishing private task data.

## Reproducibility package

Publish frozen protocol/version, scenario IDs, starting-state hashes, environment manifests, provider/model identifiers as safely shareable, observed failure categories, sanitized per-run CSV/JSON, acceptance-verifier version and analysis code. Do not publish raw credentials, SSH keys, user-specific provider configuration, private project contents, personal data, exact network identifiers or unredacted operational logs. Empty result templates are provided until the first valid run.
