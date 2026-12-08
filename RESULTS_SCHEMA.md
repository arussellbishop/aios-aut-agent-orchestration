# AEB results schema

One CSV/JSON record represents one configuration run for one task/trial. Repeated records share `scenario_id` and `trial_id`. Missing values are null/empty and must carry a reason in `notes`; never impute zero cost, energy or intervention.

Primary binary outcome is `independent_acceptance_pass`. Record regression status separately. Preserve `starting_tree_sha256` and `result_patch_sha256` for reproducibility. Publish only sanitised artifacts whose license permits publication.

Provider/model values identify the route/version, not credentials. `free_status` is one of `confirmed_free`, `confirmed_not_free`, `unknown`; unknown is not eligible for zero-cost claims. Cost is a measured/verified amount in `cost_usd`, or null. Energy is measured Wh or null.

See [`results_template.csv`](results_template.csv) and [`results_template.json`](results_template.json). Both contain schema fields only and no experimental results.
