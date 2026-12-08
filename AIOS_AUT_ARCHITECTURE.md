# AiOS/AUT — Resource-Efficient Distributed Autonomous AI Engineering

## Objective

Coordinate bounded software-engineering tasks across two independently operated legacy Intel iMacs. Keep engineering work free-only, preserve each machine's provider authentication and operational services, and require reproducible acceptance evidence before treating work as complete.

## Architecture

AiOS is the single authoritative controller. It stores the durable task queue, leases, monotonic fencing generations, retry and reconciliation state. AUT is a restricted worker. SSH carries allowlisted task/control requests and authenticated status; SFTP carries versioned task inputs, checkpoints and result artifacts. The machines do not share a filesystem or assume that SFTP is an atomic database.

On network loss, AiOS retains ownership of an uncertain AUT task. A heartbeat timeout alone does not permit reassignment. On reconnect, the controller checks the same task ID and fence, retrieves the content-addressed result artifact, and resumes the same mission/checkpoint where safe. Stale fences and duplicate submissions are rejected.

The restricted dispatcher uses an SSH forced command and fixed operation allowlist. It validates canonical project paths, task IDs, staged input identity, fences, timeouts and bounded output. No general remote shell, private credential transfer, paid route, reboot, firewall or SSH server configuration change is part of the design.

## Model-independent agent orchestration

The worker reuses the existing mission engine and provider/model discovery. It checks locally available models through provider APIs, filters on machine suitability and free-only policy, and records installed, authenticated, available, inference-verified and engineering-capable as different states. The system must not infer provider allowance. An unknown billing state is ineligible.

The durable agent loop selects explicitly queued work, resumes missions from persisted records, bounds attempts/time, backs off on transient errors, opens a circuit after repeated no-progress outcomes and suspends if no eligible free provider is confirmed. Provider failures are typed (quota/exhaustion, authentication, model unavailable, rate limit and timeout). Alternative selection is constrained by the same free-only checks on each machine.

## Ownership, verification and recovery

The task ID and fencing token bind the controller record, staged input, AUT worker record and result artifact. Independent verification is required before the controller accepts a terminal result. The current remote acceptance path runs a separate restricted regression process; live acceptance must additionally prove that the disposable project changed as requested and that its specific independent acceptance tests pass.

Checkpoints and handovers preserve task objective, source-change list, provider attempts, tests, constraints and outstanding requirements. On controller restart, in-flight remote work remains owned until an authenticated terminal result is reconciled. Local process death is bounded by controller-lifetime handling; restart uses durable mission state and a fresh local fence.

## Hardware and compatibility

The system targets two legacy Intel iMacs. The AUT model has been reported as Core 2 Duo E7600, x86_64, approximately 12 GB RAM, without SSE4.2, POPCNT, AVX or AVX2; this is user-reported and must be rechecked during live acceptance. OpenCode previously failed on that CPU and must not be selected there. Exact AiOS CPU/RAM/OS measurements are to be captured during the benchmark run and are not asserted here.

Model selection must use each machine's actual capabilities, available memory and provider discovery. A small CPU-only model is not automatically engineering-capable. No model speed, provider allowance or hardware energy figure is inferred.

## Status as of 2026-12-08

| Capability | Status | Evidence and boundary |
|---|---|---|
| Durable queue, leases, fencing and controller restart reconciliation | Implemented; locally verified | AIOS regression suite and controlled simulations; physical cross-machine acceptance outstanding |
| Restricted SSH/SFTP dispatcher and artifact integrity | Implemented; staged | v1.2.0 package staged to AUT inbound and retrieved with matching SHA256; not installed |
| Provider/model discovery and free-only selection | Implemented; locally verified | Tests cover discovery, rejection and policy; per-provider live inference on AUT remains to be accepted |
| Persistent bounded loops, resume, backoff and circuit handling | Implemented; locally verified | Full AIOS regression: 257 passed |
| AUT project regression | Operator-verified pre-install baseline | 567 passed in 70.86 seconds; a fresh full run after v1.2.0 installation is mandatory |
| Independent result verification | Implemented in controller; live end-to-end check outstanding | Must verify attributable diff and task-specific tests during disposable-workspace acceptance |
| Production unattended engineering on AUT | Disabled | Keep AUT timer inactive until every mandatory live acceptance criterion passes |
| AEB pilot and published empirical results | Planned | No pilot results or productivity multipliers exist yet |

## Limitations

The 257 passing tests are local AiOS evidence and include simulations. They are not a substitute for live AUT deployment, actual provider inference, partition/restart acceptance or a measured AEB experiment. A provider shown as installed or authenticated is not thereby proven free, reachable or capable. Human intervention and energy measurements require direct study instrumentation.
