# Nguyen Dat

Student working where AI meets security: attacking and defending language models, and tools that find and fix flaws in code.

**Interests:** AI red teaming, application security, DevSecOps

## Education

- **RMIT University**, Computer Science, first year. Focus: AI and cybersecurity
- **Vietnam Aviation Academy (VAA)**, Information Technology, second year. Focus: software and AI

## AI security

- **[Red-team report](https://github.com/shorekeeper-like-bread/multilingual-llm-safety-benchmark/blob/main/reports/2026-12-red-team/README.md)**: 22 attacks in three languages on a local model. My firewall cut successful attacks from 35 to 11 of 65, and the report covers what still gets through.
- **[Cross-lingual LLM firewall](https://github.com/shorekeeper-like-bread/cross-lingual-llm-firewall)**: a local proxy that scans every prompt and blocks injection attempts, including ones in low-resource languages or encoded in Base64.
- **[Multilingual LLM safety benchmark](https://github.com/shorekeeper-like-bread/multilingual-llm-safety-benchmark)**: measures whether a model keeps its rules equally well in seven languages, and how many gaps a firewall closes.
- **[AEGIS-SWARM](https://github.com/shorekeeper-like-bread/aegis-swarm)**: agents look for flaws in a repository. A flaw counts only after a script has reproduced it in a locked-down container.

## Application and data security

- **[AI Security Auditor](https://github.com/shorekeeper-like-bread/ai-security-auditor)**: static analysis with explained findings and patches that can be undone.
- **[Enterprise DLP](https://github.com/shorekeeper-like-bread/enterprise-dlp-endpoint-monitor)**: management server, Windows agent and browser extension, with Rust.
- **[VN Data Guard](https://github.com/shorekeeper-like-bread/vn-data-guard)**: finds Vietnamese personal data in documents and databases on Windows, without sending anything to the Internet.

## 3D simulations you can open now

| [VECTRA-3D](https://github.com/shorekeeper-like-bread/vectra-3d) | [AEROFORGE-3D](https://github.com/shorekeeper-like-bread/aeroforge-3d) |
|---|---|
| [![A drone over the simulated city](https://raw.githubusercontent.com/shorekeeper-like-bread/vectra-3d/main/docs/images/city.webp)](https://shorekeeper-like-bread.github.io/vectra-3d/) | [![A quadcopter on the workbench](https://raw.githubusercontent.com/shorekeeper-like-bread/aeroforge-3d/main/docs/images/workbench.webp)](https://shorekeeper-like-bread.github.io/aeroforge-3d/) |
| A deterministic 3D city with autonomous drones and road traffic. Physics, collision and path planning without a physics library. | Build a drone, wire it, write its firmware and fly it. |
| **[Open the demo](https://shorekeeper-like-bread.github.io/vectra-3d/)** | **[Open the demo](https://shorekeeper-like-bread.github.io/aeroforge-3d/)** |

## Computer vision

- **[Fight detection](https://github.com/shorekeeper-like-bread/fight-detection-security-monitor)**: works from body keypoints and never saves the original video.
- **[Fall detection](https://github.com/shorekeeper-like-bread/fall-detection-stroke-warning)**: detects falls from body pose and sounds an alarm. Tested on two public datasets, with the misses reported.
- **[Trajectory and collision warning](https://github.com/shorekeeper-like-bread/trajectory-collision-warning)**: predicts paths from a camera.
- **[Vietnamese licence plate recognition](https://github.com/shorekeeper-like-bread/alpr-ihanoi)**: runs locally on traffic camera pictures.

## How I work

I use AI coding assistants heavily and say so. The projects come with automated tests, and their READMEs state measured results
and known limits.
