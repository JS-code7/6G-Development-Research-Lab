# Project Charter

## Working title

AI-Assisted Radio Resource Allocation for IMT-2030-Inspired Network Scenarios

## Motivation

Future wireless systems are expected to support demanding combinations of immersive communication, reliability, low latency, massive connectivity, ubiquitous coverage, AI-native operation, and integrated sensing and communication. Network resources must be allocated under changing traffic and channel conditions. This project will study one small, measurable part of that challenge.

## Research question

Under a documented simplified simulation model, how do selected scheduling strategies compare in throughput, latency, fairness, and resource/energy proxy as traffic load and channel quality change?

## Objectives

1. Understand the relevant IMT-2030 use cases and wireless-network fundamentals.
2. Build a transparent simulator before attempting complex AI models.
3. Implement and compare at least two or three rule-based baselines.
4. Define metrics precisely and test the simulator.
5. Evaluate whether an ML-based policy provides measurable benefit over baselines.
6. Connect later experiments to Sionna and NVIDIA AI Aerial where practical.

## Scope for the first version

**In scope:** synthetic users, traffic arrivals, simplified channel-quality values, resource blocks/time slots, simple schedulers, repeatable scenarios, plots, and a results report.

**Out of scope for v1:** real radio hardware, commercial-network integration, over-the-air transmission, standards certification, a full 3GPP-compliant stack, and claims of real 6G service performance.

## Baselines to consider

- Round Robin scheduling.
- Max-CQI / best-channel scheduling.
- Proportional Fair scheduling.

Implement definitions and assumptions clearly. A baseline should be tested before adding reinforcement learning or deep learning.

## Success criteria

- A reader can reproduce the same scenario from the documented configuration.
- The simulator passes basic sanity checks.
- Baselines are compared on identical traffic/channel scenarios.
- Metrics and units are defined and correctly calculated.
- Results include trade-offs, confidence/variability where appropriate, and limitations.
- A report explains what the experiment can and cannot establish.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Overclaiming “6G” results | Describe it as an IMT-2030-inspired educational simulation; state assumptions prominently |
| Advanced toolchain / GPU constraints | Begin with NumPy-based toy simulation; introduce Sionna later after checking requirements |
| No access to gated NVIDIA programme resources | Use publicly available ITU/NVIDIA documentation and open-source Sionna in the meantime |
| Unclear metric definitions | Define formula, unit, sampling window, and edge cases before experiments |
| ML appears better only due to an unfair setup | Compare policies with the same seeds, workloads, and constraints; retain simple baselines |
