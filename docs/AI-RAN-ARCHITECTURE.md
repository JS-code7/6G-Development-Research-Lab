# AI-RAN Architecture — Learning Notes

This document is a conceptual orientation, not a full 3GPP or O-RAN specification.

## Simplified network view

```text
User Equipment (UE)
        |
        v
Radio Unit (RU)  <--- radio transmission / reception
        |
        v
Distributed Unit (DU) <--- time-critical RAN processing
        |
        v
Central Unit (CU) <--- higher-layer RAN functions
        |
        v
5G Core / Network Services
```

Actual deployments vary in functional split, topology, interfaces, and implementation.

## What makes AI-RAN interesting?

AI can be used to help monitor, predict, optimise, or control network behaviour. Research questions include traffic prediction, resource allocation, beam management, mobility management, energy optimisation, anomaly detection, and network digital twins.

AI should not be treated as automatically superior to conventional algorithms. A good experiment defines an objective, constraints, a baseline, data/model assumptions, and an evaluation procedure.

## Terms to learn

- **RAN:** Radio Access Network; connects user equipment to the core network.
- **UE:** User Equipment, such as a handset or connected device.
- **gNB:** 5G New Radio base station.
- **RU / DU / CU:** Radio Unit / Distributed Unit / Central Unit.
- **RIC:** RAN Intelligent Controller; O-RAN defines near-real-time and non-real-time control concepts.
- **RRM:** Radio Resource Management.
- **QoS:** Quality of Service.
- **SINR:** Signal-to-Interference-plus-Noise Ratio.
- **Network slicing:** logical network partitioning to support different service requirements.

## Research direction for this repository

Start with a simplified resource scheduler outside a full telecom stack. Once the assumptions and metrics are stable, evaluate whether a Sionna PHY/SYS model or another supported simulator is appropriate for the next experiment.

## Official reading

- [NVIDIA AI Aerial overview](https://developer.nvidia.com/topics/telecommunications/ai-aerial)
- [NVIDIA Aerial documentation](https://docs.nvidia.com/aerial/index.html)
- [ITU IMT-2030 framework](https://www.itu.int/rec/R-REC-M.2160/en)
