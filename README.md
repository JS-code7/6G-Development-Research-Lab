# 6G Development & Research Lab

> A student-led learning and simulation workspace exploring IMT-2030 / 6G concepts, AI-native radio access networks, wireless communications, and reproducible research experiments.

**Owner:** Jeet Soni  
**Focus:** 6G / IMT-2030 · AI-RAN · Wireless simulation · Machine learning  
**Status:** Research foundation and project planning

---

## Project vision

Build a technically grounded portfolio that moves from understanding 6G architecture to running small, measurable wireless-network simulations. The aim is to learn the communication system fundamentals, study current research directions, and evaluate a clearly scoped AI-assisted network-control problem.

This repository is an **educational research and simulation project**. It is not a standards-compliant 6G implementation, commercial network, over-the-air testbed, or claim of deploying a 6G system.

## First proposed research project

### AI-assisted radio resource allocation under dynamic traffic and channel conditions

**Research question:** Can an AI-assisted scheduling policy improve a selected network objective—such as latency or energy efficiency—without creating unacceptable losses in throughput or user fairness, compared with simple scheduling baselines?

The first phase will be a transparent, simplified simulator using synthetic traffic and channel conditions. It will compare baseline policies before introducing machine learning. The exact model, assumptions, and metrics will be documented, so results are reproducible and not presented as real-world 6G performance.

### Initial metrics

- Throughput (e.g. Mbps)
- Latency (mean and tail/percentile)
- Packet delivery / loss rate
- Spectral efficiency (bit/s/Hz), where the model supports it
- Jain's fairness index
- Energy or resource-use proxy, with its assumptions stated

### Planned progression

1. Read the ITU IMT-2030 framework and build a 5G-to-6G concept map.
2. Learn wireless-channel, OFDM, MIMO, beamforming, and RAN fundamentals.
3. Implement a small baseline simulator with synthetic data.
4. Add repeatable scenarios and meaningful performance metrics.
5. Study AI-assisted scheduling / resource allocation and compare against baselines.
6. Introduce NVIDIA Sionna for radio-propagation, link-level, or system-level experiments where the local hardware and software environment support it.
7. Explore NVIDIA AI Aerial and Aerial Omniverse Digital Twin resources if program access is approved and available.
8. Write a research-style report including limitations and reproducibility instructions.

## What is 6G / IMT-2030?

The ITU uses **IMT-2030** for the future mobile-communications framework associated with 6G. The framework identifies six usage scenarios: immersive communication; hyper-reliable and low-latency communication; massive communication; ubiquitous connectivity; AI and communication; and integrated sensing and communication. It also highlights principles including sustainability, security and resilience, connecting the unconnected, and ubiquitous intelligence.

Reference: [ITU — IMT towards 2030 and beyond](https://www.itu.int/en/itu-r/study-groups/rsg5/rwp5d/imt-2030/pages/default.aspx) and [Recommendation ITU-R M.2160-0](https://www.itu.int/rec/R-REC-M.2160/en).

## NVIDIA 6G Developer Program context

NVIDIA's 6G Developer Program provides learning resources, technical training, software-release updates, and access to NVIDIA AI Aerial resources. NVIDIA's official joining instructions require an NVIDIA Developer account, an application using an **organisation email address** (personal email addresses are not accepted), and an approval email before access to the member portal. Aerial Omniverse Digital Twin access is described as part of the programme.

Official page: [NVIDIA 6G Developer Program](https://developer.nvidia.com/6g-program/).

Important distinction: the open-source Sionna repository and documentation can be explored independently. Do not imply that membership has been approved or that gated programme tools are available until access is actually granted.

## NVIDIA AI Aerial and Sionna

NVIDIA describes AI Aerial as a suite of accelerated-computing platforms, software libraries, and tools for building, training, simulating, and deploying AI-native wireless networks for 5G and 6G.

Sionna is an open-source Python library for communication-systems research. Its components include:

- **Sionna RT:** radio-propagation ray tracing.
- **Sionna PHY:** link-level simulation for wireless and optical communications.
- **Sionna SYS:** system-level simulation based on physical-layer abstraction.

Check current installation and hardware requirements before setting up the environment.

## Repository structure

```text
6G-Development-Research-Lab/
├── README.md
├── GITHUB-SETUP.md
├── PROJECT-CHARTER.md
├── ROADMAP.md
├── requirements-core.txt
├── requirements-sionna.txt
├── .gitignore
├── LICENSE
├── docs/
│   ├── IMT-2030-OVERVIEW.md
│   ├── NVIDIA-6G-DEVELOPER-PROGRAM.md
│   ├── AI-RAN-ARCHITECTURE.md
│   └── SIMULATION-PLAN.md
├── research/
│   ├── LITERATURE-REVIEW-TEMPLATE.md
│   └── RESEARCH-QUESTIONS.md
├── experiments/
│   ├── EXPERIMENT-00-BASELINE.md
│   └── EXPERIMENT-LOG-TEMPLATE.md
├── notebooks/
│   └── README.md
├── src/
│   └── README.md
├── data/
│   └── README.md
└── references/
    └── REFERENCES.md
```

## Research integrity

- Distinguish published standards/frameworks, research proposals, vendor tooling, and my own hypotheses.
- Record software versions, hardware, configuration, random seeds, channel/traffic assumptions, and experiment parameters.
- Compare against baselines and state limitations.
- Do not invent performance numbers or label a simplified simulation as a real 6G test.
- Cite papers, standards, datasets, and software used.
