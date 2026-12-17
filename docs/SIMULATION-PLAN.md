# Simulation Plan — AI-Assisted Radio Resource Allocation

## Research question

How do simple scheduling policies compare under changing user traffic and channel-quality conditions, and can an AI-assisted policy improve one objective without unacceptable trade-offs?

## Version 0: Toy system model

Model a set of users competing for a finite number of resource units over discrete time slots. Generate traffic arrivals and channel-quality values using documented synthetic distributions. The simulator should be intentionally simple and transparent.

### Inputs

- Number of users
- Number of resource blocks / abstract resource units
- Number of time slots
- Traffic arrival rate per user
- Queue size or packet size assumptions
- Channel quality per user per slot
- Random seed
- Scheduler policy

### Candidate baseline policies

1. Round Robin.
2. Max-CQI (prioritise current channel quality).
3. Proportional Fair (balance instantaneous channel quality with historical service).

All policies must operate on the same scenario and constraints.

## Metrics and definitions

| Metric | Suggested definition | Important caveat |
|---|---|---|
| Throughput | Successfully served bits divided by measurement duration | State whether aggregate or per-user |
| Latency | Time from packet arrival to service/completion | Report median and tail percentiles, not only mean |
| Packet loss | Dropped packets divided by total generated packets | Define queue overflow / timeout conditions |
| Fairness | Jain's index over per-user throughput or service | State the exact vector being compared |
| Spectral efficiency | Delivered bits per second per Hz | Requires a defined bandwidth/resource model |
| Energy proxy | A documented unitless or model-based resource/energy cost | Do not call it measured energy without a physical model |

## Experiment matrix

Vary one dimension at a time first:

- Low / medium / high offered traffic.
- Homogeneous vs heterogeneous channel quality.
- Small vs larger user populations.
- Different traffic burstiness.

Then test combinations. Repeat each scenario over multiple random seeds and summarise variability.

## Sanity checks

- No user receives more resource units than exist.
- Served bits cannot exceed what the model allows.
- Queue length is non-negative.
- With no traffic, throughput is zero.
- Results are deterministic for a fixed seed/configuration.
- Policy comparisons use identical scenario inputs.
- Metric formulas are unit-tested.

## Version 1: AI extension

Only after the classical baselines are validated, select an ML approach. State the observation/state, action, reward, constraints, training data, evaluation seeds, and baseline comparisons. Avoid training and testing on the same scenarios without a clear split.

## Version 2: Sionna integration

Evaluate Sionna when a more physically grounded propagation, link-level, or system-level model is needed. Choose the appropriate component (RT, PHY, SYS) based on the research question and current software requirements. Do not use the name “6G performance” for toy-model outputs.
