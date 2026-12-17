# Learning and Research Roadmap

This roadmap is staged. Finish the foundations before adding complex ML or digital-twin components.

## Stage 1 — Understand the standards and 6G context

- [ ] Read ITU Recommendation ITU-R M.2160-0.
- [ ] Summarise the six IMT-2030 usage scenarios.
- [ ] Explain the difference between 5G / IMT-2020 and the 6G research direction.
- [ ] Build a glossary: UE, gNB, RAN, CU, DU, RU, core network, spectrum, bandwidth, latency, throughput.
- [ ] Separate framework objectives from candidate technologies and implementation claims.

## Stage 2 — Wireless communication foundations

- [ ] Frequency, wavelength, bandwidth, spectrum, path loss
- [ ] Link budget, noise, SNR, SINR, interference
- [ ] Multipath, fading, shadowing, Doppler, channel models
- [ ] Modulation, coding, BER, BLER
- [ ] OFDM / OFDMA and resource blocks
- [ ] MIMO, massive MIMO, beamforming
- [ ] mmWave / sub-THz research context

## Stage 3 — Mobile network and RAN architecture

- [ ] 5G NR high-level architecture and protocol stack
- [ ] gNB, CU / DU / RU functional split
- [ ] RAN scheduling and radio resource management
- [ ] Network slicing and QoS concepts
- [ ] O-RAN architecture, open interfaces, RIC concepts
- [ ] Edge computing and non-terrestrial networks

## Stage 4 — 6G research themes

- [ ] AI-native / AI-assisted RAN
- [ ] Integrated sensing and communication (ISAC)
- [ ] Reconfigurable intelligent surfaces (RIS)
- [ ] Digital twins for wireless-network planning
- [ ] Energy efficiency and sustainability
- [ ] Security, resilience, privacy, and trust
- [ ] Ubiquitous connectivity and non-terrestrial integration

## Stage 5 — Build a classical baseline simulator

- [ ] Define user, traffic, channel, and resource models
- [ ] Implement round-robin scheduler
- [ ] Implement max-CQI scheduler
- [ ] Implement proportional-fair scheduler
- [ ] Calculate throughput, latency, packet loss, and fairness
- [ ] Add repeatable random seeds and experiment configuration
- [ ] Test edge cases and write a methodology note

## Stage 6 — Apply machine learning carefully

- [ ] Establish a baseline result first
- [ ] Define a state, action, reward, and constraints if using reinforcement learning
- [ ] Avoid data leakage and unfair comparison
- [ ] Compare against baseline policies across multiple random seeds
- [ ] Report trade-offs and failure cases, not only the best metric

## Stage 7 — NVIDIA research stack

- [ ] Explore the public NVIDIA AI Aerial overview
- [ ] Read Sionna RT / PHY / SYS documentation
- [ ] Check current Python, PyTorch, GPU, CUDA, and platform requirements
- [ ] Run a small public Sionna tutorial before designing a larger experiment
- [ ] Apply for programme access with an organisation email if eligible
- [ ] Use Aerial Omniverse Digital Twin only when approved access is available

## Stage 8 — Research publication quality

- [ ] Maintain a literature review with citation details
- [ ] Publish experiment configuration and reproducibility steps
- [ ] Include results with uncertainty / variability
- [ ] Document limitations, ethical concerns, and future work
- [ ] Prepare a research poster or concise technical report
