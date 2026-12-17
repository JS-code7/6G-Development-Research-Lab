# Source Code

The first simulator implementation is intentionally not included in this project starter. Before coding, define the system model, units, constraints, metrics, and baseline policies in `docs/SIMULATION-PLAN.md`.

Suggested future layout:

```text
src/
├── models/       # user, traffic, channel, queue models
├── schedulers/   # round-robin, max-CQI, proportional-fair
├── metrics/     # throughput, latency, loss, fairness
├── simulator/   # event/time-slot loop
└── config/      # experiment configurations
```
