# NVIDIA 6G Developer Program — Understanding and Access

## What the programme is

NVIDIA describes the 6G Developer Program as a route for developers and researchers to receive learning resources, technical training, software-release updates, event information, and access to NVIDIA AI Aerial resources. NVIDIA Aerial Omniverse Digital Twin software is also described as available through the programme.

Official programme page: https://developer.nvidia.com/6g-program/

## Official joining sequence

1. Register for an NVIDIA Developer account.
2. Complete the 6G Developer Program request form.
3. Use an **organisation email address**. The official NVIDIA page says personal email applications will not be accepted.
4. Wait for an approval / welcome email.
5. Follow the member-portal link supplied in the welcome email to access member resources.
6. Add NVIDIA email domains to safe senders so the approval message is not missed.

## What this means for this project

- The GitHub repository can be started before programme approval.
- Public ITU standards/framework material and public Sionna resources are enough to begin the foundations.
- Do not say that membership is approved until the welcome email arrives.
- Do not claim access to Aerial Omniverse or other member-only resources before access is actually granted.
- Do not commit private member downloads, credentials, access tokens, or restricted programme materials to a public repository.

## NVIDIA AI Aerial — high-level tool map

NVIDIA describes AI Aerial as a platform/tool suite for building, training, simulating, and deploying AI-native wireless networks for 5G and 6G.

- **Sionna:** open-source communication-systems research library.
- **Aerial Framework:** Python-oriented toolchain for CUDA-accelerated 5G/6G pipelines and runtime on supported Aerial platforms.
- **Aerial CUDA-Accelerated RAN (ACAR):** software for RAN development on supported NVIDIA-accelerated platforms.
- **Aerial Omniverse Digital Twin (AODT):** wireless-network digital-twin simulation environment; complete access is programme-linked.

Official overview: https://developer.nvidia.com/topics/telecommunications/ai-aerial

## Sionna software components

| Component | Main purpose | Possible learning use |
|---|---|---|
| Sionna RT | Ray tracing for radio propagation | Explore geometry, materials, radio paths, coverage |
| Sionna PHY | Link-level communication simulation | Study modulation, coding, channel effects, BER/BLER |
| Sionna SYS | System-level simulation using physical-layer abstraction | Explore network-level/system-level performance questions |

Official repository: https://github.com/NVlabs/sionna  
Documentation: https://nvlabs.github.io/sionna/

## Environment note

The current Sionna README states that Sionna PHY and Sionna SYS require Python 3.11+ and PyTorch 2.9+, and recommends Ubuntu 24.04. Hardware, CUDA, driver, and Sionna RT dependencies should be checked against the current official installation page before setup. Requirements may change across releases.
