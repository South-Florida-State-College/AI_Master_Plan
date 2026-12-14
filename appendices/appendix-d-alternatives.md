---
description: >-
  How the local pilot compares with Copilot Chat, ChatGPT Edu and Gemini for
  Education, and how to decide among options.
---

# Appendix D: Alternatives comparison and technology options

The comparison uses only published vendor information as of December 2026. SFSC's own licenses, agreements and settings would determine the actual terms.

**Table 19.** Local pilot compared with hosted education AI services

| Factor                    | Local pilot (this plan)                                                                                                       | Microsoft Copilot Chat                                                                                                                                                                                  | ChatGPT Edu                                                                                                           | Gemini for Education                                                                                                               |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Data location**         | SFSC workstation on campus; nothing leaves SFSC infrastructure                                                                | Processed within the Microsoft 365 service boundary; prompts and responses logged in Exchange for audit and eDiscovery; web-grounding queries go to Bing without user or tenant IDs \[18]               | OpenAI-hosted institutional workspace with admin controls \[21]                                                       | Google-hosted; admins set retention rules in the Admin console \[24]                                                               |
| **Cost model**            | $0 software licensing; SFSC hardware, power and staff time (Section 11)                                                       | No additional cost with Microsoft 365 A1, A3 or A5; agents are pay-as-you-go; Microsoft 365 Copilot is a paid add-on \[17]                                                                              | Pricing is not public; plans are arranged through the OpenAI account team (credit-based Edu, Edu Plus, Edu Pro) \[21] | No cost for institutions that sign up for Google for Education; Google AI Pro for Education is a paid add-on \[24]                 |
| **Training on SFSC data** | None; the model runs locally                                                                                                  | Prompts and responses are not used to train foundation models \[19]                                                                                                                                     | Edu inputs and outputs are not used to train models by default \[22]                                                  | Not human-reviewed or used to train models \[24]                                                                                   |
| **FERPA terms**           | No third party; SFSC is directly responsible                                                                                  | Covered by the Microsoft DPA and Product Terms; Microsoft's DPA designates it a FERPA school official for in-scope services \[19]\[20]                                                                  | Student Data Privacy Agreement designates OpenAI a school official \[23]                                              | Google states it supports compliance with FERPA \[24]                                                                              |
| **Fit for SFSC**          | Cited answers from steward-controlled SFSC sources; base for later internal content kept on campus; weaker at open-ended chat | Best fit for general drafting and summarizing; likely already licensed <mark style="background-color:yellow;">**\[verify]**</mark>; not grounded in SFSC content unless users add it or use paid agents | Strong general assistant; needs a new contract and budget                                                             | Strong general assistant; needs Google for Education setup <mark style="background-color:yellow;">**\[verify SFSC status]**</mark> |

**Reading the comparison.** The hosted services are stronger general assistants. Only the local pilot gives SFSC control of the model, sources, data location and retention, so it focuses on cited SFSC answers and complements Copilot Chat. Answer quality is the main trade-off, and the pilot measures it.

## D.2 Technology options and how to decide

Keep the first build reproducible and test one change at a time. Product names are candidates; confirm versions, licenses and support before selecting.

![Figure 9. Record each decision with the requirement, evidence, owner and review date.](../.gitbook/assets/fig_decide.png)

**Figure 9.** Record each decision with the requirement, evidence, owner and review date.

**User interface.** LibreChat is the tested Box 1 starting point; retain Open WebUI and AnythingLLM as alternatives if a requirement fails. A custom UI adds control but more maintenance. Compare Entra and revocation, route-level permissions, accessibility, customization terms and upkeep.

**Inference and retrieval.** Benchmark a pinned Qwen 3.5 9B candidate with Ollama on both PCs, plus the fallback models. Test a smaller build if needed. Compare llama.cpp when runtime footprint matters and vLLM later for server throughput. Validate application storage and local embedding choices before adding PostgreSQL/pgvector complexity.

**Search, files and workflows.** Compare allowlisted source collection with a separately vetted search service. Evaluate local parsers such as Docling or Tika on approved samples, predefined templates in isolated workers for artifacts, and a simple queue before workflow orchestration tools.

**Selection record.** Suggested weighting: security 30%, licensing and branding 20%, identity 15%, extensibility 15%, usability and accessibility 10%, and resource footprint 10%. Gaps in isolation, required access control or permitted use are blockers.

**Brand ownership.** Use an SFSC-approved branding approach that the chosen license permits. Keep brand assets and settings separate from core code. This document's dark blue, orange and white palette follows Board Policy 2.16 \[51]; coordinate the official logo, seal and any public rollout with the responsible campus office.
