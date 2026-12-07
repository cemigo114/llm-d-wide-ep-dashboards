# GLM-5.2-FP8 — Interactivity vs Throughput

Interactive Pareto view of GLM-5.2-FP8 disaggregated serving on vLLM 0.23.1, plotting
interactivity (output tok/s/user) against throughput (tok/s per decode GPU).

Shows the **top 6 of 18 deploy configurations** — the ones on the Pareto frontier.
Dominated deploys are dropped, and drill-down detail is kept for the on-frontier
operating points. Dark/light toggle, per-metric small multiples, and a sortable
summary table with p50/p99 latency.

Live: https://cemigo114.github.io/interactivity-vs-throughput/
