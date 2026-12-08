# AEB research roadmap

| Stage | Work | Gate | State |
|---|---|---|---|
| R0 | Freeze AiOS v1.2.0 and preserve current uncommitted changes | Current 257-test AiOS regression remains passing | Complete locally |
| R1 | Install v1.2.0 as `arb` on AUT using the release procedure | Package SHA256, local AUT regression and service/security checks pass | Pending operator |
| R2 | Live disposable-workspace mission, actual patch, independent tests, restricted artifacts and rollback rehearsal | Evidence from both machines; no unrelated project/service changes | Pending live acceptance |
| R3 | Provider exhaustion and eligible free failover, same-fence checkpoint recovery and controller restart | Only verified free routes; no artificial quota consumption; all outcomes recorded | Pending R2 |
| R4 | Freeze AEB tasks, tests, budgets, versions, randomization and analysis | Protocol reviewed before outcomes are observed | Planned |
| R5 | Run ten-task pilot across M/S/A/D | Harness acceptance; controlled starting states; repeated paired trials; zero additional spend | Planned after R2/R3 |
| R6 | Analyze, review and publish sanitized results | Independent review; denominators and uncertainty; no unsupported ranking | Planned |
| R7 | Expand to the 100-scenario study and public-benchmark adapters | Pilot feasibility and separate dataset/license review | Planned |

No benchmark workload should displace the current engineering release acceptance. Do not install extra frameworks or datasets before a specific cost-free compatibility decision. No benchmark task executes against production projects.
