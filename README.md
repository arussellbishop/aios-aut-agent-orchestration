# AiOS/AUT Engineering Research

Research documentation for two related projects:

1. **AiOS/AUT — Resource-Efficient Distributed Autonomous AI Engineering**: system architecture, status and acceptance criteria.
2. **AiOS Engineering Benchmark (AEB)**: a planned controlled evaluation of engineering quality, throughput, resilience, intervention and resource use.

The research title is **Resource-Efficient Distributed AI Agent Orchestration: An Empirical Evaluation of Productivity, Resilience and Autonomous Software Engineering on Legacy Hardware**.

## Evidence labels

- **Implemented**: source code exists.
- **Locally verified**: regression tests or controlled simulations pass on AiOS.
- **Live verified**: acceptance evidence collected on both physical machines.
- **Experimental**: results collected under the AEB protocol.
- **Planned**: specified, not yet executed.

The frozen project baseline is **257 passing local AIOS tests**. The latest operator-verified AUT pre-install baseline is **567 passed in 70.86 seconds**; the historical 566-passed/1-failed run was resolved by correcting an outdated requirement-count assertion after ATU-UM-01 legitimately raised the count from 177 to 178. This does not establish post-install acceptance: a fresh full AUT regression after v1.2.0 installation is mandatory. The v1.2.0 package is staged, not installed. Cross-machine live acceptance remains outstanding; unattended AUT engineering is disabled.

## Documents

- [System architecture and current evidence](AIOS_AUT_ARCHITECTURE.md)
- [AEB methodology and 100-scenario specification](AEB_METHODS.md)
- [100-scenario register](AEB_SCENARIOS.csv)
- [Pilot and study roadmap](RESEARCH_ROADMAP.md)
- [Publication report draft](PUBLICATION_REPORT.md)
- [Machine-readable results templates](RESULTS_SCHEMA.md), [`results_template.csv`](results_template.csv), [`results_template.json`](results_template.json)
- [Privacy and publication review](PUBLICATION_SECURITY_REVIEW.md)

No AEB runs or productivity multipliers are claimed in this repository yet. All result templates are intentionally empty.
