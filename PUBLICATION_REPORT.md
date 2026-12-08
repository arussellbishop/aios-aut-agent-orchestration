# Resource-Efficient Distributed AI Agent Orchestration: An Empirical Evaluation of Productivity, Resilience and Autonomous Software Engineering on Legacy Hardware

**Manuscript status: protocol and system description only. No AEB results have been collected.**

## Abstract

This work describes AiOS/AUT, a model-independent, free-only engineering orchestration system designed for two independently operated legacy Intel iMacs. AiOS acts as the sole task and fencing authority; AUT accepts bounded work through a restricted SSH dispatcher, while SFTP transports immutable inputs and versioned results. The implementation includes dynamic provider/model discovery, persistent task queues, resumable missions, provider failure handling, checkpoint recovery and independent verification gates. The frozen local AiOS suite baseline is 257 passing tests. This is local evidence, not live cross-machine acceptance. The latest operator-verified AUT pre-install baseline is 567 passing tests in 70.86 seconds. The historical 566-passed/1-failed result was resolved manually after correcting an outdated requirement-count assertion: ATU-UM-01 legitimately raised the count from 177 to 178. A fresh complete AUT regression after v1.2.0 installation remains a mandatory release gate. An empirical evaluation is planned using 100 bespoke scenarios and an initial ten-task pilot comparing manual AI-assisted work, a single autonomous agent, AiOS orchestration and distributed AiOS/AUT orchestration. Productivity, resilience, human intervention, costs and energy will be measured using predeclared controls and independent acceptance tests. No benchmark run, productivity multiplier or ranking is claimed here.

## System and status

The architecture, evidence labels, hardware caveats and outstanding live acceptance items are documented in [AIOS_AUT_ARCHITECTURE.md](AIOS_AUT_ARCHITECTURE.md). The AUT v1.2.0 package has been staged and checksum-round-trip verified; it has not been installed. Reported AUT legacy hardware details require a live recheck. Unattended engineering remains disabled. See the operator's copy-and-paste acceptance procedure before installation or any live mission.

## Planned evaluation

The protocol, hypotheses, 100-scenario register, ten-task pilot, four configurations, matched budgets, primary throughput measure, human-time accounting, resilience tests and statistical analysis are specified in [AEB_METHODS.md](AEB_METHODS.md). Data collection begins only after successful live AUT acceptance. Templates are empty and contain no fabricated observations.

## Limitations and reporting policy

The 257-test result is a software regression result, not a productivity measurement. Synthetic failure tests cannot establish actual provider failover, inter-machine availability, cost or energy performance. Public benchmark scores will not be compared unless task split, harness, model/provider and resource budgets match and the benchmark owner permits the evaluation. The pilot is descriptive and cannot substantiate international rankings.
