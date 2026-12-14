---
description: >-
  Preflight, sandbox and staff host runbooks, identity and release engineering,
  knowledge operations and handoff.
---

# Appendix B: Runbooks and operations

**Rehearsal versus operating baseline:** The Linux-hosted browser rehearsal ran without the Windows workstation after setup. It used bounded services and a disposable chat store; reboot persistence, approved storage, backups, restore, monitoring and rollback still require testing before a staff pilot. Use the [roadmap](../delivery/pilot-status-and-roadmap.md) to decide what to test next; keep tenant, host and credential details in SFSC's approved internal runbooks.

## B.1 Preflight and host assignments

<details>

<summary>Hardware inventory (Platform IT)</summary>

Record each asset tag, exact CPU, GPU and VRAM, RAM, usable NVMe, NIC, PSU, cooling, firmware, console access and power protection. Box 1's current configuration is documented in the solution overview; confirm the actual configuration of any additional machine separately. Consider 64 GB RAM or more storage only after inventory and measurements.

</details>

<details>

<summary>Sandbox (Platform IT)</summary>

Assign the first workstation to experiments, model evaluation, source staging and release rehearsal. Restrict access to IT and designated testers. Plan approved egress for updates, image and model acquisition and later source collection.

</details>

<details>

<summary>Staff pilot host (Platform IT)</summary>

Use the second workstation for vetted releases. Agree on campus/VPN access, maintenance hours, physical placement, recovery access and service owner. It has its own encrypted storage, backup set, service accounts, credentials and Entra app registration.

</details>

<details>

<summary>Network handoff (Network IT and Identity)</summary>

Reserve independent hostnames and IPs and a TLS certificate method. Document campus/VPN HTTPS, IT management SSH, DNS and time, identity, backup, monitoring and maintenance destinations. Keep public ingress closed. Allow the Entra sign-in endpoints the app needs while restricting private workload traffic and external providers.

</details>

<details>

<summary>Readiness evidence</summary>

Record the signed inventory, approved network rules, names of responsible staff, backups and recovery location, and Linux support expectations. Verify remote or physical console access, key escrow and an authorized change window before reimaging either computer.

</details>

## B.2 Runbook: build the sandbox

{% stepper %}
{% step %}
**Prepare the host.** Back up any existing workstation data under SFSC procedures. After reimage approval, install Ubuntu Server 24.04 LTS from verified media \[33]\[34]. Apply updates, use encrypted storage with escrowed recovery material, enable Secure Boot where supported, and verify boot and console recovery.
{% endstep %}

{% step %}
**Configure host access.** Set hostname, IP, DNS and time sync. Restrict SSH to management. Publish only the app proxy over HTTPS. Docker port rules can bypass uncomplicated firewall (UFW) settings \[36]; verify denied backend access from outside the host and test the approved path with Network IT.
{% endstep %}

{% step %}
**Install the runtime.** Install the Ubuntu-supported NVIDIA driver, Docker Engine with the Compose plugin \[35], and the NVIDIA Container Toolkit \[38]. Reboot and confirm the GPU on the host and inside an approved pinned test container. Verification commands include nvidia-smi, docker version, docker compose version and ss -lntup.

Verification commands:

```bash
nvidia-smi
docker version
docker compose version
ss -lntup
```
{% endstep %}

{% step %}
**Deploy the local stack.** Deploy the pinned proxy, application, data services, Ollama and local embeddings. Leave backend ports unpublished and give data and inference services private networks \[37]. Restrict outbound traffic, including for the app that contacts Entra. Keep separate secrets and persist application data, files and indexes.
{% endstep %}

{% step %}
**Verify local inference.** Record the model tag, digest, quantization and license. Confirm GPU placement, local embedding and memory headroom. Set Ollama local-only mode and verify it after restart \[39]. Run local chat, file retrieval and two-account tests before staff access.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
**Done when.** A second IT operator can reproduce the sandbox from the release record. Boot, GPU, network and smoke-test evidence is saved, with rollback notes. Table 15 shows the sandbox structure and request flow.
{% endhint %}

## B.3 Runbook: prepare the staff pilot host

{% stepper %}
{% step %}
**Repeat the baseline.** Apply the proven OS, driver, runtime and hardening to the second workstation. Verify its GPU and storage independently. Create separate encrypted state, backups and service identities. Use the same pinned Compose definition with environment-specific configuration.
{% endstep %}

{% step %}
**Configure sign-in.** Use a separate single-tenant Entra app with required assignment, the named pilot group, exact HTTPS callback and approved MFA/Conditional Access \[40]. Test sign-in denial for nonmembers. Document and time application-session revocation on an open browser as well as blocking new sign-in \[41].
{% endstep %}

{% step %}
**Promote the candidate.** Promote reviewed image digests, model hashes, configuration and the approved SFSC knowledge package. Use fresh application state and secrets. Record the release manifest, ownership and rollback instructions.
{% endstep %}

{% step %}
**Rehearse operations.** Verify TLS, SSH and blocked backend ports from the relevant networks. Confirm GPU use and application restart after reboot. Back up application data, files and config, then restore into a separate isolated recovery environment and repeat the authorization checks.
{% endstep %}

{% step %}
**Open the pilot.** Complete the launch gates (Table 8) and the records rehearsal, capture signatures or ticket approvals, then invite the named group with the quick-start guide. Run a first-user walkthrough and schedule the day-30 review of adoption, quality and capacity.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Rollback.** Restrict pilot ingress if isolation or data handling fails. Revert to the last tested release with its compatible database state, review access after restore, and reopen only after the failed gate passes. Direct staff to the established support path during outages. Table 16 shows the staff host structure and request flow.
{% endhint %}

## B.4 Identity, privacy, backup and release engineering

<details>

<summary>Roles</summary>

Define pilot user, knowledge steward, platform operator and security reviewer. Use separate least-privilege service credentials. Document production administrator visibility into chats, logs, backups and file storage. Minimize privileged content access and use recorded, time-limited approvals for incident access.

</details>

<details>

<summary>Personal data path</summary>

Check ownership for every list, download, retrieval, history, export and citation path. Keep embeddings scoped to the source. Verify delete behavior across originals, extracted text, index, cached results and backup expiry. Make access removal and deletion timelines explicit.

</details>

<details>

<summary>Network and logging</summary>

Give the proxy only the required endpoints. Restrict inference, parsing and retrieval services to approved internal dependencies. Disable telemetry and external providers where possible and verify with network observations. Log operations and denials without recording prompt bodies, attachments or bearer credentials.

</details>

<details>

<summary>Backup standard (proposal for review)</summary>

Nightly encrypted off-host backups with a 24-hour recovery point objective (RPO) and a one-business-day recovery time objective (RTO). Capture database, originals, app config and release manifests. Pair a supported database backup method with consistent file and configuration capture \[42]. Restore in an isolated environment, record elapsed time and data loss, test chat-to-file references and access, and verify files and permission boundaries before reopening. Review backup retention and escrow with the responsible campus owners.

</details>

<details>

<summary>Release engineering</summary>

Protected source control, reviews, digest-pinned images and models, separate migration and runtime permissions, dependency and image checks, and a restore point before schema changes. Keep a release manifest with versions and approved content. Assign ownership for patches, vulnerabilities and service notices.

</details>

## B.5 Shared SFSC knowledge operations

<details>

<summary>Start small</summary>

Seed a curated set of official calendar, catalog, admissions and student services pages. Ask each source owner to confirm the authoritative URL, applicable terms or effective dates, and known exceptions. Use the academic calendar as the first demonstration set.

</details>

<details>

<summary>Knowledge register</summary>

For each item record title, source URL, owning office, published and effective dates, date checked, checksum or version, audience, approval and superseded version. Attach searchable excerpts to the source record with headings and page references. Give staff a correction path.

</details>

<details>

<summary>Publish and correct</summary>

The steward reviews the source and approves a version. Publish it, embed locally, verify citations, and remove superseded content from default retrieval. Preserve historical versions only under the retention schedule. Rerun representative queries and keep rollback evidence.

</details>

<details>

<summary>Sandbox discovery</summary>

After manual publishing works, test a read-only collector on allowlisted public sources. Compare changes and stage the evidence for review. Limit network destinations and redirects, apply size and time limits, and treat retrieved content as source material. Expand scope only after provenance and citation quality are demonstrated.

</details>

<details>

<summary>First correction drill</summary>

Stage an update using a fictional or documented historical example. Have a steward publish it, then verify both pilot roles see the expected current answer and source. Ask a question without evidence and record the assistant's response.

</details>

## B.6 Operating evidence and handoff

Maintain one college-owned record of what was agreed, what was measured, and when a capability is eligible to expand.

<details>

<summary>Release and recovery record</summary>

Inventory, network approvals, verified image and model hashes, rollback instructions, test evidence and the restore log. Track who can revoke sessions, disable a provider or agent, and isolate an affected host. Test recovery on an isolated system.

</details>

<details>

<summary>Administration and monitoring</summary>

Begin with existing SFSC monitoring where practical (Table 7). Track GPU memory and temperature, latency, queues, disk, service faults, backups, access denials and published knowledge changes. Expand to an admin console for policy toggles, agent jobs, approvals and service status as capabilities grow.

</details>

<details>

<summary>Data and accessibility reviews</summary>

Name owners for information security, privacy and records, accessibility and applicable departments. Before adding internal or regulated data, verify approval, storage and retention constraints, incident handling and access review. Test the full browser workflow and any generated documents used in the rollout.

</details>

<details>

<summary>Platform and network decisions</summary>

Inventory both PCs, choose a supported OS and drivers, request network and identity changes, approve the backup target, and document RPO and RTO. Confirm TLS issuance and renewal and the operator access process. The 12 GB GPU scenario and the 24.04 baseline are candidates pending validation.

</details>

<details>

<summary>UI and policy decision</summary>

Time-box the sandbox proof of concept. Approve the UI, pinned build, authorization owner, group and session-removal behavior, and applicable license. User-facing rebranding, cloud providers, personal agents and institutional connectors stay deferred decisions.

</details>

<details>

<summary>Decision log</summary>

For each decision, record the owner, decision, alternatives, test evidence, approval status and review date. This covers the host and UI, authentication and revocation, supported content, external providers, connectors, funding and student access. Before expanding data classes, the designated IT, information security, records and privacy, accessibility, academic and student services owners review the applicable obligations, incident roles, limits on high-impact uses and human-review expectations. Raw conversations stay out of institutional learning by default. The sponsor confirms who accepts risks and who can suspend the service.

</details>

<details>

<summary>Handoff packet</summary>

Keep the asset inventory, network matrix, architecture decisions, release manifests, license notes, model benchmark, content register, test evidence, restore record and approvals together under college ownership. Add the staff quick-start guide, escalation path and decision log before inviting users.

</details>
