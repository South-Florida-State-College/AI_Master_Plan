---
description: >-
  Design requirements, environments, request path, identity scopes, knowledge,
  optional agents, interfaces and implementation structure.
---

# Appendix A: Technical architecture

**Current Box 1 reference (December 14):** The tested path is an authorized browser -> Cloudflare Access with SFSC Entra sign-in -> outbound tunnel -> LibreChat on Box 1 -> local Ollama 9B. LibreChat used a separate local MongoDB test store. The model API and database were not published. This is a temporary rehearsal; the diagrams below describe the planning baseline, not the live network, and do not approve a production access route. See the [rehearsal status and roadmap](../delivery/pilot-status-and-roadmap.md).

## A.1 Design requirements and validation status

| Requirement (from the project discussions)   | Design response                                                                                                                                                                                                                                                                                 |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Two independent desktops**                 | Keep a sandbox and a more controlled staff host. The staff host does not depend on the sandbox at run time. The i9, RTX 5070, RAM and NVMe figures are planning inputs pending inventory.                                                                                                       |
| **Small staff cohort and campus access**     | Start with about three to five staff, up to six. Restrict access to the campus network or VPN. Entra SSO is the planned sign-in method. The cohort is a headcount, not a concurrency or throughput estimate.                                                                                    |
| **Personal and shared knowledge**            | Staff work within their private accounts. Public SFSC material can be shared; later, employee, student and department collections can be permission-scoped. Shared publication requires stewardship. Retrieval and reviewed updates improve answers.                                            |
| **Hybrid capability with a local data rule** | The long-term platform can support approved cloud options for currently public material. Private material stays local. The local-only first staff release is the narrower delivery decision; cloud access, user-supplied access and autonomy remain later options.                              |
| **Extensible and free-first**                | Aim for zero additional recurring pilot software cost. Keep the UI replaceable, plan documented APIs, and stage agents, grant research and institutional integrations. A standard-brand sandbox UI and a later SFSC-branded service are proposals subject to license review.                    |
| **Validation status**                        | Ubuntu Server 24.04 LTS, LibreChat, a temporary MongoDB test store, and local Ollama 9B were exercised on Box 1. Durable deployment and the retrieval database remain design choices. The cited guidance checks how those tools and controls work. SFSC still needs configuration review, host tests, data-owner approvals, funding and college policy decisions. |

## A.2 Environments and release path

Figure 1 (Section 4) shows the two desktops and the controlled release path.

**What crosses the boundary.** Pinned images, model digests, reviewed configuration and approved knowledge packages. The package is reviewed and tested before release. User conversations, secrets and raw workspace volumes stay with their environment.

**Operational handoff.** Use the preflight and build runbooks in Appendix B.1–B.3. First prove the OS, GPU and a local model on the sandbox. A second operator reproduces the deployment before it is applied to the staff host.

**First staff release.** Public web research, scheduled agents, record integrations and cloud inference stay outside the staff release. Approved experiments run on the sandbox alongside the pilot.

## A.3 Request path and permission ownership

**Pilot request path.** Staff browser on campus/VPN → HTTPS reverse proxy → authenticated web application → authorized file or knowledge retrieval → local Ollama inference. Application data and the retrieval index stay on local storage. Use PostgreSQL with pgvector if the chosen UI and pinned release support the selected configuration.

**Sandbox path.** A separate deployment of the same baseline. Approved downloads and later source collection go through a controlled outbound path. Only public or fictional material is used. Pinned releases and reviewed knowledge packages move between environments.

**UI proof of concept.** Use the Box 1 LibreChat rehearsal as the starting point. Score identity and revocation, isolation, accessibility, branding and license, extensibility and resource use. Retain Open WebUI and AnythingLLM as alternatives, and a minimal custom UI if SFSC requires a single custom policy API. Verify upstream license terms before rebranding any interface \[29].

**Authoritative checks.** Record the enforcing component for chat and history, upload and download, retrieval and citations, and publishing. In the native-UI pilot candidate, the application owns these decisions and Ollama serves inference only. Exercise each route as an ordinary user and test that backend services are unreachable from user networks. Disable unneeded sharing, plugins, external tools and provider passthrough.

**Future policy service.** A custom FastAPI service remains an option for mature multi-provider and connector workflows. If selected as authoritative, every applicable UI and API path must pass its policy check before release. It must validate trusted identity and authorize retrieval, files and actions before use. A model proxy alone covers only inference routing.

## A.4 Identity and knowledge scopes

The user's identity and current resource permissions are resolved before retrieval. An assistant uses only sources available to the person or approved service running it.

![Figure 3. Identity and authorization determine which sources reach the model.](../.gitbook/assets/fig_scopes.png)

**Figure 3.** Identity and authorization determine which sources reach the model.

**Pilot and future scopes.** The pilot enables college-wide public material for its staff cohort and personal workspaces for approved tests. At expansion, an employee or student may read public information plus any specifically assigned collection. Private staff and department collections require explicit grants.

**Publishing and privileged access.** Users write to their own workspace. Stewards review and publish within assigned collections. A narrowly assigned, time-limited cross-scope role covers approved investigations or administration, with purpose, approver and accesses recorded.

**Authorization evidence.** Use ordinary accounts for retrieval, direct links, citations, history, exports and revocation tests. Carry source permissions into chunks and caches. Define how source removal and membership changes affect those copies.

## A.5 Keeping SFSC knowledge current

Start with manually approved public sources. Once the publication and correction cycle works, test automatic change detection against a short list of official SFSC sources in the sandbox.

![Figure 4. Discovery can propose changes. A steward controls what becomes searchable.](../.gitbook/assets/fig_knowledge.png)

**Figure 4.** Discovery can propose changes. A steward controls what becomes searchable.

**Record the evidence.** Title, canonical URL, source office, applicable term or effective date, date checked, checksum, audience, reviewer and superseded version. Flag conflicting or withdrawn material for the responsible office.

**Verify corrections.** After publication, rebuild or update affected index entries and invalidate stale cached results. Re-run known questions for amended dates, older terms, conflicting material and missing evidence. Keep a rollback record.

**Conversation-derived feedback.** A staff member can explicitly submit a correction for review. It is treated as a suggestion and needs supporting evidence. Any future review of approved, minimized chat excerpts needs separate privacy and records approval. Model fine-tuning is a separate decision.

**Grant research experiment.** With the grants office, test a public-source sandbox digest with eligibility, deadline, match, source and contact owner. It produces drafts for staff review. External submissions require explicit authorization.

## A.6 Local AI and future cloud access

Private college material stays inside SFSC-controlled infrastructure. Approved cloud processing is limited to affirmatively approved, currently public content.

![Figure 5. The first staff release uses the local branch. Cloud is a later, separately approved branch.](../.gitbook/assets/fig_cloud.png)

**Figure 5.** The first staff release uses the local branch. Cloud is a later, separately approved branch.

**Apply the rule to the full payload.** Start with broker-built requests from approved public source IDs and fixed templates. Keep free-text chat, uploads and history local during that trial. Verify provenance outside the model and deny the cloud route when any part of the payload is ineligible.

**Validate cloud access before enabling it.** Evaluate institution-managed accounts, personal API keys and supported subscription connections separately. Review provider terms, billing, retention and telemetry. Use approved credential storage and a centrally controlled provider allowlist. Keep automatic cloud fallback off. Isolate public cloud work in a separate workspace behind a provider broker with explicit egress rules, approved provenance, no private retrieval, and spend controls.

**Test the boundary.** Prove with public and fictional test cases that private content or suspected sensitive text cannot reach the broker or provider, including through indirect search or tools. Review outbound observations and deny the cloud route when eligibility cannot be established. Require separate approval and evidence before expanding cloud inputs or introducing regulated data.

## A.7 Optional agents and operating controls

Most staff can use the assistant as a chat workspace. Staff who want automation can later adopt approved agents with narrowly defined permissions and a clear stop control.

![Figure 6. Every move toward greater autonomy requires a separate operating decision.](../.gitbook/assets/fig_autonomy.png)

**Figure 6.** Every move toward greater autonomy requires a separate operating decision.

**Execution contract.** Record owner, purpose, model, allowed tools and destinations, data scope, schedule, runtime and resource budget, approval rules, expiry and stop switch. Authorize work again when it runs. Read-only tools are the default. Record changes, messages, permission grants, purchases and external submissions need a preview and separate approval.

**Job and resource controls.** Durable queue, leased jobs, bounded retries, idempotent work, deadlines, dead-letter handling and a stop switch for queued and active work. Interactive chat has priority. Decisions and outcomes are recorded without storing private prompts in operational logs.

**Sandbox evaluation.** Start with the SFSC public-source change detector, a grant digest and local file generation from fictional data. Compare a simple worker with explicit workflow tooling. Hermes Agent is a candidate for isolated experimentation if its tool access, storage and egress can be constrained.

**Promotion evidence.** Deleting an agent, revoking owner access or disabling a tool stops future work. Retries do not duplicate actions, and a background job cannot exhaust resources reserved for chat. Publish a small library only after those checks.

## A.8 Interfaces, APIs and integrations

Over time, SFSC can offer a simple SFSC-branded browser experience. Each environment has its own application and internal services; IT clients use the sandbox instance. Documented interfaces let SFSC replace software without rebuilding security and knowledge.

![Figure 7. Interfaces share controlled platform services within each environment.](../.gitbook/assets/fig_interfaces.png)

**Figure 7.** Interfaces share controlled platform services within each environment.

**Supported API contracts.** Version chat, search, file and knowledge-publication APIs as they become necessary. Authenticate callers, authorize each resource and record audit outcomes. A shared model endpoint provides inference and does not grant access to protected records.

**Policy service design.** If adopted, authenticate at the trusted boundary and authorize each record before retrieval or tool use. Store immutable identity, scope, provenance, retention and decisions in the data model. Use constrained application roles and evaluate database row-level security as a second layer. Include retrieval, download, proposal review, approval and revocation in the API contract.

**Files.** For expanded formats, use type and size validation, scanning, quarantine, isolated local parsing and scoped artifact access. Treat text from files and remote systems as untrusted content.

**Register connectors by use case.** For Banner, SharePoint, Teams, Element451 or a future system, identify the source owner, operation, access scope, classification, approval and retention. Support REST, Graph, database views, webhooks or MCP adapters where approved. Prefer delegated access, enforce the user's source permissions, and keep system credentials in an approved secret store.

**Roll out one read-only connector first.** Test initially with synthetic data. Verify grants, revocation, payload minimization, source provenance, request limits and disablement. Keep institutional data in local processing. Writes are a separate review.

## A.9 Implementation structure by environment

These tables carry the implementation diagrams from v0.6. Each row is a lane; the four columns run left to right in sequence.

**Table 14.** Full pilot structure, both desktops

| Lane                        | Step 1                                                                                                                               | Step 2                                                                                                                         | Step 3                                                                                                                                     | Step 4                                                                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **IT / release control**    | **Plan and approve.** Inventory both PCs. Approve hostnames, network access, certificates and recovery targets.                      | **Build in source control.** Keep versioned Compose, proxy settings, test cases, source manifests and deployment instructions. | **Review the release.** Approve image and model digests, settings, sandbox test results and the SFSC knowledge package.                    | **Authorize staff access.** Review isolation, sign-in, GPU capacity, recovery and cited-answer evidence before inviting staff. |
| **Desktop 1 / sandbox**     | **IT sign-in.** Management network or VPN. Sandbox identity and administrator access are scoped separately.                          | **Run the candidate.** Proxy → web app → local retrieval and Ollama. Public sources and fictional files.                       | **Test and package.** Verify GPU load, two-account access, citations, reboot and restore. Export release artifacts for review.             | **Experiment separately.** Try source collection, document generation and optional agents with approved sandbox egress.        |
| **Desktop 2 / staff pilot** | **Deploy approved release.** Apply the reviewed package to the second PC. Initialize its own Entra app, credentials and data stores. | **Staff sign-in.** Campus network or VPN → HTTPS → Entra pilot group → app session. Three to six named staff.                  | **Answer locally.** General Chat uses authorized personal context. SFSC Assistant reads approved shared sources. Ollama generates locally. | **Operate and recover.** Monitor health and queues. Keep separate encrypted off-host backups. Rehearse restore and rollback.   |

_The release package carries software, settings and approved knowledge. Chats, personal uploads, secrets and raw data volumes stay with their host._

**Table 15.** Desktop 1: sandbox from setup to test

| Lane                      | Step 1                                                                                                                                        | Step 2                                                                                                                                      | Step 3                                                                                                                           | Step 4                                                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Build / IT management** | **Host and network.** Verify i9, GPU/VRAM, RAM and disk. Assign sandbox network, DNS, TLS and management access.                              | **Base operating system.** Install approved Ubuntu Server LTS. Patch, encrypt disk, escrow the recovery key and verify restart.             | **GPU and containers.** Install the NVIDIA driver, Docker Engine/Compose and NVIDIA Container Toolkit. Verify GPU access.        | **Start the stack.** Deploy the proxy, candidate web app, local storage and Ollama from pinned config. Initialize sandbox credentials. |
| **Request / knowledge**   | **IT browser.** Campus IT network or VPN → HTTPS → sandbox Entra sign-in or approved isolated test identity.                                  | **Web app / authorization.** Create a test session. Decide which chat, file and knowledge records the account can retrieve.                 | **Local search and generation.** Index approved sources locally. Fetch authorized context and send it to the local Ollama model. | **Response and storage.** Stream answer and citations. Keep sandbox chats, files, indexes and test logs in sandbox storage.            |
| **Test / release**        | **Public collection.** Use approved outbound destinations for package and model pulls and public source discovery. Stage evidence for review. | **Exercise the safeguards.** Use fictional files with two ordinary accounts. Test denial, citations, queueing, reboot, backups and restore. | **Create a release bundle.** Record pinned versions and settings. Attach test evidence and content manifest for review.          | **Promote after approval.** Apply the approved bundle to Desktop 2. Keep sandbox experiments and state on Desktop 1.                   |

_Optional research, document generation and agents can be tested here. Staff access never depends on a running sandbox._

**Table 16.** Desktop 2: staff pilot from setup to support

| Lane                        | Step 1                                                                                                                                          | Step 2                                                                                                                                                              | Step 3                                                                                                                                        | Step 4                                                                                                                                    |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Build / verify**          | **Reproduce baseline.** Apply the reviewed Ubuntu, NVIDIA, Docker/Compose and encryption baseline. Verify this GPU and boot independently.      | **Wire the environment.** Assign staff DNS/TLS and network rules. Limit management SSH. Create an independent Entra registration and secrets.                       | **Deploy the release.** Pin the app and Ollama. Initialize independent storage, backups and reviewed SFSC sources.                            | **Pass the launch gates.** Check sign-in, access removal, file isolation, model performance, network routes and recovery.                 |
| **Live request / response** | **Staff browser.** Campus/VPN → HTTPS → assigned Entra pilot user → app session. Check active-session revocation in the app.                    | **Application access check.** Resolve identity and current access. General Chat can use authorized personal context. SFSC Assistant searches public SFSC knowledge. | **Private service network.** Retrieve permitted excerpts using local embeddings and search. Send the prompt and authorized context to Ollama. | **Response to staff.** Stream the answer, show source citations where used, and save chat state to that user's workspace.                 |
| **Operate / recover**       | **Persistent local state.** Approved database storage for application and index data, plus controlled file storage. Backend ports stay private. | **Maintenance and egress.** Allow approved identity, backup and maintenance destinations. Verify app and Ollama egress from each runtime.                           | **Monitor and back up.** Track GPU memory, queue time, errors and disk. Encrypted off-host backups of app state, files, config and manifests. | **Restore or roll back.** Restrict access on failure. Restore a compatible known-good release and recheck authorization before reopening. |

_The staff pilot is a single host. Design for planned maintenance and tested recovery. High availability is reserved for a later service._

**Table 17.** Future production: campus service (conceptual)

| Lane                                       | Step 1                                                                                                                                               | Step 2                                                                                                                                                     | Step 3                                                                                                                                             | Step 4                                                                                                                                                |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Access / policy**                        | **Employees and students.** Use the SFSC web workspace. Authorized developers can use versioned APIs for approved functions.                         | **Managed access edge.** Campus or VPN at first. Evaluate an approved identity-aware gateway for authorized off-campus access.                             | **Entra ID and application session.** Campus identity policy, role and group mapping, scoped sessions and revocation.                              | **App and policy layer.** Authorize every resource and tool, enforce approved data routes, and log decisions.                                         |
| **Private processing / data**              | **Permission-aware retrieval.** Resolve college-wide, audience, department and personal scopes before search. Carry source permissions into results. | **Local model service.** Run the approved inference and embedding models on dedicated capacity. Queue and bound resource use.                              | **Database and file storage.** Managed college storage for metadata, knowledge index and files, with encrypted backups and controlled restoration. | **Isolated workers / connectors.** Run approved document jobs or agents separately. Scope Banner, SharePoint and other connectors to approved access. |
| **Release / optional egress / operations** | **Controlled rollout.** Sandbox validation, review, staged releases, rollback and an auditable approval record.                                      | **Optional public-only broker.** If approved, the broker builds cloud requests from verified public source IDs and templates. Private content stays local. | **Monitoring and recovery.** Track service health and security, separate operational roles, test restores, and rehearse redundancy and failover.   | **Expansion decision.** Fund server capacity from measured demand and recovery needs. Review staff, departmental and student rollout separately.      |

_Conceptual server architecture after the pilot. Access and data classes expand only after owners approve evidence from the smaller release. The future cloud route is optional and public-only._

## A.10 College-wide roadmap detail

Phases advance by demonstrated outcomes and available staffing. The server decision comes from measured performance, recovery needs and the approved expansion cohort. Weeks for each phase are in Table 10.

![Figure 8. Sandbox experiments can progress while the staff release stays limited.](../.gitbook/assets/fig_gates.png)

**Figure 8.** Sandbox experiments can progress while the staff release stays limited.

**Foundation and pilot (Phase 1).** Platform IT inventories both desktops, proves GPU inference, trials the UI and rehearses restore. Named staff are invited after the launch gates. Quality, queue times, support requests and actual use are reviewed after 30 days.

**First expansion cohort (Phase 2).** Add approved departmental sources, document generation or a public research feature one at a time. Each needs source-owner sign-off, isolation, accessible user workflows, a support owner and a rollback plan. Pilot evidence sets the priority. Add local document parsing and predefined DOCX, XLSX, PDF or PPTX generation after worker isolation and artifact authorization tests, and extend source stewardship and support capacity.

**Workflows and controlled agents (Phase 3).** Start with read-only public research and change monitoring in the sandbox. Consider an approved grant scout, digest or departmental workflow after owner, scope, schedule, approval, audit and stop controls are in place.

**Connectors (Phase 4).** Evaluate read-only Banner, SharePoint/Teams and Element451 integrations by use case. Preserve source permissions and sensitivity, prefer scoped delegated access where supported, and obtain system-owner approval. Write actions come through separately approved workflows.

**College service readiness (Phase 5).** Fund server hardware when the baseline cannot meet agreed latency, capacity or recovery targets. Separate app, database and inference as demand grows, with redundancy, tested failover and support coverage. Review accessibility, identity, data governance, student use and identity-aware off-campus access separately before any student or off-campus expansion.
