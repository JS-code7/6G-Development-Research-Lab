# Experiment 00 — Baseline Scheduler Comparison

**Status:** Planned  
**Purpose:** Establish a transparent, non-ML baseline before attempting AI-based resource allocation.

## Hypothesis

Different scheduling policies will make different trade-offs among throughput, latency, and user fairness when offered traffic and channel quality vary. This experiment will measure those trade-offs rather than assuming one policy is universally best.

## Policies

- Round Robin
- Max-CQI
- Proportional Fair

## Planned workflow

1. Define the toy system model and all units.
2. Generate deterministic traffic/channel scenarios with fixed seeds.
3. Run all schedulers against identical scenarios.
4. Validate queue, resource-allocation, and metric calculations.
5. Repeat across multiple seeds.
6. Plot aggregate and per-user results.
7. Record trade-offs and limitations.

## Deliverables

- [ ] `src/` simulator implementation
- [ ] Unit tests for metric calculations and resource constraints
- [ ] Configurable experiment scenarios
- [ ] Notebook for results and plots
- [ ] A concise methods/results report

## Results

No results have been produced in this starter repository. Add results only after the experiment is implemented and executed.
