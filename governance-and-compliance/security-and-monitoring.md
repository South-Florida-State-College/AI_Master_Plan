---
description: >-
  Identity, roles, isolation, network, logging, backup and recovery, plus
  monitoring and alerting basics.
---

# 6. Security, access and monitoring

**Rehearsal exception:** A group-gated browser route was tested on Box 1 without publishing the database or model API. This does not change the campus/VPN decision baseline below. Treat any persistent off-campus access as a separately reviewed deployment decision. See the [current rehearsal status](../delivery/pilot-status-and-roadmap.md).

* **Identity.** Each host has its own single-tenant Entra app registration with required assignment, the named pilot group, an exact HTTPS callback and approved MFA/Conditional Access \[40]. Nonmembers are denied. Removing a user ends an already-open session within an agreed maximum interval, timed on an open browser \[41].
* **Roles and privilege.** Pilot user, knowledge steward, platform operator and security reviewer, with separate least-privilege service credentials. Administrator visibility into chats, logs, backups and file storage is documented and minimized. Incident access uses recorded, time-limited approvals.
* **Isolation.** Chats and uploads are private to each account. Search, file links, history, exports and citations respect ownership. Only designated stewards can publish shared knowledge.
* **Network.** Campus network or VPN only, with no public ingress. Only the HTTPS proxy is published; backend, data and Ollama ports stay unpublished, tested from outside the host because Docker port rules can bypass the host firewall \[36]. Outbound traffic goes only to approved destinations (identity, updates, backup, monitoring). Telemetry and external providers are disabled and verified by network observation.
* **Logging.** Operations and denials are logged without prompt bodies, attachments or bearer credentials.
* **Untrusted content.** Uploads, source pages and retrieved text are treated as untrusted input. Authorization is enforced outside the model, before retrieval and again when returning files or sources \[46]\[47].
* **Backup, recovery and releases.** Proposed standard: nightly encrypted off-host backups, a 24-hour recovery point and a one-business-day recovery target, with restores rehearsed in an isolated environment. Releases use protected source control, digest-pinned images and models, and a release manifest (Appendix B.4).

## 6.1 Monitoring and alerting

Start with existing SFSC monitoring tools where practical. Thresholds below are proposals to confirm in the sandbox. Alerts go to <mark style="background-color:yellow;">**\[alert channel TBD – e.g., IT ticket queue or email]**</mark>.

**Table 7.** Monitoring and alerting basics

| Signal                       | Check (proposed)                                                                       | Alert goes to                                                  | First response                                                                 |
| ---------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **GPU health**               | GPU memory, temperature and driver errors each minute; out-of-memory events            | Primary technical owner; backup technical owner                | Check queue and model placement; restart the model service if needed           |
| **Disk health and capacity** | Daily SMART status; usage warning at 80%, critical at 90%                              | Primary and backup technical owners                            | Free space or extend storage; replace a failing drive from backup              |
| **Service uptime**           | HTTPS health check every 5 minutes from the campus network; container status           | Technical owners; service owner if down more than 1 hour       | Restore service; send the staff outage notice; point staff to the support path |
| **Failed sign-ins**          | Entra sign-in logs and application denials; repeated failures or any nonmember attempt | Security/Identity reviewer; primary technical owner            | Review the account; block if needed; record as a security event                |
| **Backup success**           | Nightly job result and verified off-host copy; monthly test restore                    | Technical owners; service owner after two consecutive failures | Rerun the backup; fix before the next scheduled run                            |
| **Latency and queue**        | p95 time to first token, queue wait and errors                                         | Primary technical owner (weekly review)                        | Tune context or concurrency; record against capacity targets                   |
| **Outbound traffic**         | Blocked or unexpected outbound connections                                             | Security/Identity reviewer                                     | Investigate; unexplained egress blocks the release                             |
