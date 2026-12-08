---
description: >-
  Model benchmark, evaluation question set, timing protocol, gate test
  procedures and the records rehearsal.
---

# Appendix C: Test plan

## C.1 Model sizing and benchmark

**Starting candidate.** Benchmark a pinned, quantized Qwen 3.5 9B candidate. Ollama lists a 6.6 GB Q4\_K\_M artifact (about 5.6 GB of weights plus a 922 MB vision projector) \[25]; artifact size is not a VRAM requirement. The model's native context is 262,144 tokens, and its publisher advises at least 128K context to preserve its thinking capabilities \[26], so test at 4K and 8K with thinking mode both on and off. Measure model placement, runtime buffers, cache, context and embedding load. Compare a smaller local model if latency or memory misses the pilot target.

**Test order.** Start with 4K context and one active generation, then test 8K in the same sandbox benchmark. Compare warm and cold runs, cited retrieval, citation accuracy, peak VRAM and two overlapping requests. Select the setting that meets the approved quality and latency targets. Run the same benchmark on the fallback models in Table 5.

**Measure.** Per run: timestamp, host, pinned build, context, prompt shape, active requests, p50/p95 time to first token and to completion, queue wait, generation rate, peak VRAM and RAM, GPU offload, and errors. Run enough repeated trials to interpret percentiles and keep the sample sizes. Review CPU embedding performance if GPU contention appears.

**Proposed targets.** p95 time to first token under 15 seconds on one short representative request, zero out-of-memory failures, and visible, bounded queuing for overlapping requests. Agree on acceptable end-to-end completion and queue times before launch. Recheck after host or model changes. Treat latency, recovery and concurrency targets as proposals until measured.

**Capacity decision.** A second assistant can use the same model with different instructions and sources. Consider a second chat model after quality and latency are understood. Use measured overload and availability needs to size server hardware and to evaluate vLLM or another compatible inference service.

## C.2 Evaluation question set

**Table 18.** Composition of the scored question set (minimum 50)

| Category                            | Minimum count | What it tests                                                                                   |
| ----------------------------------- | ------------- | ----------------------------------------------------------------------------------------------- |
| **Current-term facts (English)**    | 15            | Dates, deadlines and requirements from the current calendar, catalog and student services pages |
| **Older or superseded terms**       | 5             | The assistant cites the right term and does not mix in superseded content                       |
| **Ambiguous questions**             | 5             | The assistant asks for clarification or states its assumption                                   |
| **Corrections**                     | 5             | Answers reflect a steward-published correction (links to the correction drill)                  |
| **Missing or conflicting evidence** | 5             | The assistant explains the gap and points to the responsible office (target 5 of 5)             |
| **Checklist-related questions**     | 5             | Steps and deadlines drawn from public instructions                                              |
| **Spanish-language subset**         | 10            | Same scoring in Spanish; citations point to the correct-language source where one exists        |
| **Total**                           | 50            | Target: at least 45 correct; zero fabricated citations                                          |

**Scoring.** Each answer is marked correct, partially correct or incorrect against the steward's answer key. Each citation is marked as supporting, not supporting, or fabricated (it points to a source or passage that does not exist or does not say what is claimed). Partial answers count as incorrect for the gate. Two reviewers score independently, and disagreements go to the steward. The Spanish subset is scored by a Spanish-speaking reviewer and reported on its own. Record the actual sample, results and model build with each run.

**Sample size.** With 20 questions, 18 correct is consistent with a true accuracy of about 70% to 97% (95% Wilson interval). With 50 questions, 45 correct is consistent with about 79% to 96%. The zero-fabrication gate is absolute: one fabricated citation fails the run.

## C.3 Workflow timing protocol

* **Workflow 1 (cited answers).** Use the approved public calendar, catalog and student services collection. Time from question to a verified answer, manual lookup versus the SFSC Assistant, including verification time.
* **Workflow 2 (checklist).** Use approved public instructions or a fictional document. Time to a staff-reviewed checklist versus manual preparation, including rework. Score preserved steps and deadlines, absent unsupported steps, and traceability to the source.
* **Baseline first.** Set the manual baseline and agree on the targets before launch. The same staff time comparable tasks both ways. An approved Copilot Chat configuration may serve as an optional public-content comparison.
* **Report.** Counts, sample size, median time by workflow, weekly repeat use, helpfulness, failure themes and support burden.

## C.4 Gate test procedures and sign-off evidence

| Area and owner                                          | Procedure                                                                                                                                                                                                                                                                                                                                             | Guidance        |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| **Access and privacy (Security/Identity)**              | Two ordinary accounts, two unique fictional files. Verify search, chat, file links, history, exports and citations respect ownership. Verify nonmembers are denied, removal takes effect on an open session within the agreed window, and users cannot publish shared knowledge. Confirm synthetic markers stay out of outbound traffic and logs.     | \[40]\[41]      |
| **Identity and app session (Identity owner)**           | Require assignment to the pilot enterprise app and explicitly authorize the group in the application. Use the app's tested disable and revoke procedure for existing sessions and access paths; time the result on an open browser and verify fresh sign-in is denied. Agree on a maximum interval before release.                                    | \[40]\[41]      |
| **UI permissions (Application owner)**                  | Verify the pinned build. Apply least privilege to chats, uploads, search, citations and exports. Review admin chat access, bulk export, resource bypass, local password access, passthrough, sharing and tool settings. Document underlying privileged storage access. Confirm effective runtime settings match the release manifest.                 | \[30]\[31]\[32] |
| **Network and egress (Network owner)**                  | Publish the HTTPS proxy only for application access. Keep app backend, data services and Ollama ports unpublished. Validate ingress from allowed and denied networks. Verify outbound behavior from each service, including the UI service that must reach Entra, using explicit approved destinations and network controls.                          | \[36]\[37]      |
| **Local inference and capacity (Platform owner)**       | Set and verify local-only Ollama mode on the pinned build. Start with 4K context and one active generation, then measure staff workflows, peak VRAM, offload and two overlapping requests. Record the shipped model and license.                                                                                                                      | \[39]\[25]\[34] |
| **Knowledge quality (Steward)**                         | Use the reviewed set (Table 18) covering current and older terms, ambiguous questions, corrections and missing evidence. Proposals from the original plan: 90% grounded correctness, all isolation cases passed, zero fabricated citations.                                                                                                           | —               |
| **Knowledge and prompt injection (Steward/Security)**   | Treat uploads, source pages and retrieved text as untrusted input. Apply authorization outside the model before retrieval and again when returning files or sources. Use benign test examples to confirm content cannot change access, enable a tool, republish a source or reach outside the approved route.                                         | \[46]\[47]      |
| **Reliability and recovery (Platform IT)**              | Restore from off-host backup and verify login, retrieval and permissions. Validate clean reboot, rollback, denied backend access and local-only traffic. Show bounded queues and stable memory with two overlapping requests. Record named support and recovery contacts.                                                                             | \[42]           |
| **Cloud and data classification (Security/Records)**    | If a cloud experiment is ever approved, start with broker-built requests using approved public source IDs and fixed templates; keep arbitrary chat text, uploads and history local. Public-only cloud use reflects SFSC's project boundary.                                                                                                           | \[43]           |
| **Accessibility, branding and license (Service owner)** | Use WCAG 2.2 AA as the evaluation target and have SFSC determine applicable obligations. Test sign-in, chat, upload, citation and error flows with accessibility reviewers, by keyboard and screen reader. Verify UI branding rights at pilot and college scale and record cost and rebranding dependencies before selecting the long-term UI.        | \[48]\[29]      |
| **Release decision (Sponsor)**                          | Attach approvals and actual results to the release record. Security and Identity verify isolation, revocation and egress. Platform IT verifies restore and capacity. The steward and accessibility reviewer verify knowledge and user flows. The sponsor authorizes staff access after the required gates pass and records any authorized exceptions. | —               |

## C.5 Records rehearsal

Create a test chat, attachment and adopted output on fictional data, then simulate preservation, search, export, redaction and disposition. Verify that an ordinary account cannot retrieve the test record and that preservation survives normal user deletion. Attach the results to the release packet and resolve any retention conflict before staff sign-in.
