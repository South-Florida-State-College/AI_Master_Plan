---
description: >-
  Two-desktop design, pilot components, environments and release path, and model
  choice with a US-origin fallback.
---

# 4. Solution overview

The two-host design uses a versioned software baseline. Only Box 1 has run this documented rehearsal; Box 2 is not deployed. The **sandbox** (Desktop 1) is where IT tries new models, interfaces and workflows with public or fictional data. The **staff pilot host** (Desktop 2) serves only the approved pilot capabilities and does not depend on the sandbox at run time. Only a reviewed release package moves between them (Figure 1).

**Table 4.** Pilot components (proposed; each choice is validated in the sandbox)

| Layer                   | Pilot choice                                                                                            | Notes                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Hardware**            | Box 1 sandbox: Intel Core Ultra 9 285K, RTX 5070 Ti (16 GB VRAM), 32 GB RAM, and 2 TB NVMe. Box 2 capacity remains a separate decision. | Confirm by inventory. Consider 64 GB RAM or more storage only after inventory and measurements.           |
| **Operating system**    | Ubuntu Server 24.04 LTS                                                                                 | Encrypted storage with escrowed recovery keys; Secure Boot where supported.                               |
| **Containers**          | Docker Engine with the Compose plugin, NVIDIA driver and NVIDIA Container Toolkit                       | Pinned images; backend ports unpublished.                                                                 |
| **Web application**     | LibreChat (tested on Box 1; not a production approval)                                                 | Alternatives: Open WebUI, AnythingLLM or a minimal custom UI. License terms checked before any rebranding. |
| **Model runtime**       | Ollama in local-only mode                                                                               | llama.cpp if footprint matters; vLLM later for server throughput.                                         |
| **Chat model**          | Qwen 3.5 9B, Q4\_K\_M quantization (6.6 GB artifact) \[25]                                              | US-origin fallbacks named in Section 4.1.                                                                 |
| **Retrieval**           | Local embeddings and search index                                                                       | Application storage first; PostgreSQL with pgvector if the chosen UI and pinned release support it.       |
| **Identity and access** | Microsoft Entra ID single sign-on, one app registration per host                                        | Campus/VPN is the baseline; Box 1 separately rehearsed a group-gated browser route authorized for the rehearsal. Only HTTPS is exposed at the edge, not the origin, model API or database.                            |

![Figure 1. Environments, release path and the staff request path. Details are in Appendix A.](../.gitbook/assets/fig_overview.png)

**Figure 1.** Environments, release path and the staff request path. Details are in Appendix A.

## 4.1 Model choice and US-origin fallback

Qwen 3.5 is published by Alibaba's Qwen team under the Apache 2.0 license \[25]\[26]. **No enacted Florida law bans Qwen.** It is not on the Department of Management Services prohibited-applications list maintained under s. 112.22, F.S. (April 30, 2026), which does list DeepSeek and Kimi \[9]\[10]. Public employers must also evaluate unlisted applications against the statute's criteria \[10]. Section 287.138, F.S. restricts contracts that give entities of foreign countries of concern access to personal identifying information \[11]; the pilot involves no contract with the model publisher. A 2026 bill that would have restricted AI contracts with such entities (SB 482) did not pass \[12]. **Counsel should confirm whether a model run locally, with no network connection to its publisher, counts as an “application” under s. 112.22.** If procurement or counsel flags Qwen, the pilot switches to a US-origin model that has passed the same sandbox benchmark (Table 5).

**Table 5.** Primary and fallback models

| Model                      | Publisher (origin)        | License            | Ollama artifact                   | Box 1 VRAM and concurrency fit (to be measured)                                                                             |
| -------------------------- | ------------------------- | ------------------ | --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Qwen 3.5 9B (Q4\_K\_M)** | Alibaba Qwen team (China) | Apache 2.0         | 6.6 GB \[25]                      | Primary candidate. Artifact size is not a VRAM requirement; measure at 4K and 8K context.                   |
| **Gemma 3 12B**            | Google (US)               | Gemma Terms of Use | 8.2 GB, 128K context window \[27] | Named fallback. Leaves less headroom for context and embeddings; must pass 8K and two overlapping requests. |
| **Granite 4 tiny-h (7B)**  | IBM (US)                  | Apache 2.0         | 4.2 GB \[28]                      | Second fallback with more headroom; check answer quality, including Spanish.                                |
