# Public documentation privacy review

## Scope

This review covers only the curated research documents and empty result templates in `docs/research/`. It does not approve publishing the AiOS/AUT source tree, recovery archives, benchmark logs, configuration, local project registry or operational evidence.

## Exclusions applied

- No API keys, passwords, tokens, private SSH keys or SSH public-key material.
- No hostnames, IP addresses, ports, SFTP paths, usernames, local absolute paths or exact network topology.
- No personal data, customer/project source, operational logs, raw prompts from private projects or provider account identifiers.
- No private configuration, local state, source snapshots, deployment archives or unredacted test reports.
- No measured cost, energy, availability, productivity multiplier or provider allowance unless collected and independently reviewed.

## Publicly stated technical details

The documents describe architecture at a high level. The AUT CPU class and approximate memory are explicitly labelled user-reported and pending live recheck; they do not identify a machine. The AiOS hardware specification is left for measurement rather than guessed. The 257-test AiOS result is explicitly local regression evidence. The AUT result is labelled operator-verified pre-install baseline (567 passed in 70.86 seconds), with a fresh post-install run still required.

## Release gate

The dedicated public repository `arussellbishop/aios-aut-agent-orchestration` (branch `main`) is the publication target. Publish only: `README.md` (copied from the sanitized research README), `AIOS_AUT_ARCHITECTURE.md`, `AEB_METHODS.md`, `AEB_SCENARIOS.csv`, `RESEARCH_ROADMAP.md`, `PUBLICATION_REPORT.md`, `PUBLICATION_SECURITY_REVIEW.md`, `RESULTS_SCHEMA.md`, `results_template.csv` and `results_template.json`. Exclude the local task register, AUT operator procedure, all source, state, logs, evidence, recovery and deployment files. Do not publish the existing working tree wholesale or mirror unrelated files. Repository publication is a documentation release only; it does not indicate AUT installation or live acceptance.
