---
description: Terms used in the plan.
---

# Appendix F: Glossary

| Term                         | Meaning in this plan                                                                                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agent**                    | AI software that carries out multi-step tasks or scheduled work with tools. Out of scope for the pilot.                                               |
| **Artifact (model)**         | The downloadable model file, such as the 6.6 GB Qwen 3.5 9B Q4\_K\_M package.                                                                         |
| **Citation**                 | A link from an answer to its supporting source passage. A fabricated citation points to a source that does not exist or does not say what is claimed. |
| **Connector**                | An integration that lets the platform read from or write to another system, such as Banner or SharePoint.                                             |
| **Context window**           | The text, in tokens, a model considers at once (instructions, excerpts, question and answer). The pilot tests 4K and 8K.                              |
| **Digest-pinned**            | Referring to a container image or model by its exact cryptographic hash, so the same build is deployed every time.                                    |
| **Docker / Compose**         | Software that runs applications in isolated containers; Compose defines a multi-container stack in one file.                                          |
| **Egress / ingress**         | Outbound / inbound network traffic. The pilot allows only approved outbound destinations and no public inbound access.                                |
| **Embedding**                | A numeric representation of text used to find relevant passages for retrieval.                                                                        |
| **Entra ID**                 | Microsoft's identity service (formerly Azure Active Directory), used for SFSC single sign-on.                                                         |
| **FERPA / GLBA**             | Federal laws protecting student education records (FERPA) and customer financial information, including financial aid (GLBA).                         |
| **General Chat**             | The pilot's secondary workspace for private, open-ended chat with approved public or fictional uploads.                                               |
| **Hallucination**            | Model output that sounds plausible but is false or unsupported.                                                                                       |
| **Knowledge steward**        | The person who approves, publishes and corrects shared SFSC sources and owns the answer key.                                                          |
| **LLM**                      | Large language model: an AI model that generates text from a prompt.                                                                                  |
| **MFA / Conditional Access** | Multi-factor authentication and Entra rules that decide when and from where sign-in is allowed.                                                       |
| **Ollama**                   | Open-source software that runs language models locally and serves them to the application.                                                            |
| **Open WebUI**               | Open-source web chat application; an alternative considered in the v0.7 baseline.                                                                         |
| **p50 / p95**                | The median and 95th-percentile values of a measurement, such as response time.                                                                        |
| **pgvector**                 | A PostgreSQL extension that stores embeddings for search.                                                                                             |
| **Prompt injection**         | Text in an upload or source that tries to make the model ignore its instructions or misuse tools.                                                     |
| **Quantization (Q4\_K\_M)**  | Compressing a model's numbers to fewer bits so it fits in less memory, with some loss of quality.                                                     |
| **RAG**                      | Retrieval-augmented generation: the system finds relevant source passages and gives them to the model, so the answer can cite them.                   |
| **Reverse proxy / TLS**      | The front-end server that receives HTTPS (TLS-encrypted) traffic and passes it to the application.                                                    |
| **RMLO**                     | Records Management Liaison Officer; at SFSC, the College controller (Procedure 2150).                                                                 |
| **RPO / RTO**                | Recovery point objective (data loss allowed, here 24 hours) and recovery time objective (restore time, here one business day).                        |
| **Sandbox**                  | Desktop 1, the IT test environment for experiments with public or fictional data.                                                                     |
| **SFSC Assistant**           | The pilot's primary assistant, which answers SFSC questions with citations from reviewed sources.                                                     |
| **Staff pilot host**         | Desktop 2, the controlled workstation that serves the approved pilot release to named staff.                                                          |
| **Time to first token**      | How long after a question the first word of the answer appears.                                                                                       |
| **Token**                    | A small unit of text (roughly three-quarters of an English word) that models read and write.                                                          |
| **VRAM**                     | Graphics-card memory; the model, context and buffers must fit in it (12 GB in the planning scenario).                                                 |
| **vLLM / llama.cpp**         | Alternative inference engines: vLLM for high-throughput servers, llama.cpp for a small footprint.                                                     |
| **Wilson interval**          | A standard range estimate of true accuracy from a small-sample test score.                                                                            |
