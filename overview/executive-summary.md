---
description: >-
  Decision requested, what the pilot is, why it matters and the pilot at a
  glance.
---

# 1. Executive summary and decision requested

**Development update:** The Box 1 internal rehearsal worked from a phone using Microsoft sign-in and a local model. The scope and approvals below remain the formal decision baseline. See the [current rehearsal status and implementation plan](../delivery/pilot-status-and-roadmap.md) for the remaining access, uptime, branding, and admin work.

{% hint style="info" %}
**Decision requested**

1. Authorize a scoped sandbox evaluation on Desktop 1 through SFSC's AI review path (Section 8).
2. Name the sponsor, service owner, primary and backup technical owners, and knowledge steward (Table 8).
3. Agree that staff access on Desktop 2 is a separate go/hold decision, made at the end of week 4 after the launch gates in Section 9 pass.
{% endhint %}

**What the pilot is.** Three to six named staff sign in with their SFSC Entra ID account through an approved access path (the v0.7 baseline is campus/VPN; off-campus use was rehearsed separately on Box 1) and use one AI model that runs locally on a college workstation. The main use case is the **SFSC Assistant**, which answers SFSC questions with citations to reviewed public sources such as the academic calendar, catalog, admissions and student services pages. The second workflow turns a public SFSC document into a checklist. A General Chat workspace is available but secondary. Inputs are limited to approved public material and fictional examples. Cloud inference, agents and connections to college systems stay off.

**Why it matters.** The pilot tests whether a college-controlled service can give staff verified, cited answers faster than they find them today, and whether SFSC can run that service safely. It **complements** Microsoft Copilot Chat rather than replacing it: Copilot Chat stays the general-purpose assistant, and this pilot builds the base for cited SFSC knowledge and, later, internal material that should stay on campus.

**Table 1.** Pilot at a glance

| Item                         | Summary                                                                                                                                                                                                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cost**                     | Target of $0 additional recurring software cost; all software is open source ($0 licensing). Uses two existing workstations <mark style="background-color:yellow;">**\[confirm in inventory]**</mark>. One-time hardware, staff time, power and training costs: <mark style="background-color:yellow;">**\[$ TBD – sponsor to confirm]**</mark> (Section 11). |
| **Timeline**                 | Before week 1: approvals, equipment and named staff in place (approval lead time <mark style="background-color:yellow;">**\[duration TBD]**</mark>). Weeks 1–4: build and validate (planning range two to four weeks). Weeks 5–8: 30-day staff pilot. Week 9: day-30 review and decision (Section 10).                                                        |
| **Success measures**         | Zero fabricated citations (hard gate); at least 45 of 50 scored questions correct, including a Spanish subset; 5 of 5 appropriate responses to missing or conflicting evidence; 4 of 5 checklists complete with no invented requirements; at least 20% lower median time to a usable result in at least one workflow, with no material loss of quality.       |
| **Release blockers**         | Cross-user access, unexplained outbound traffic or a failed recovery blocks release. Approval and a successful records rehearsal are required before invitations.                                                                                                                                                                                             |
| **Data allowed**             | Public and fictional data only during the pilot (Section 5).                                                                                                                                                                                                                                                                                                  |
| **Top risks**                | Answer quality compared with cloud tools; staff entering nonpublic data; records duties; model-origin questions; a single host and a small team. Each has an owner and mitigation (Section 12).                                                                                                                                                               |
| **What leadership provides** | Named owners, staff time for weeks 1–9, confirmation of the review path, and the cost confirmations in Section 11.                                                                                                                                                                                                                                            |
| **After day 30**             | Continue, narrow and retest, or close under the records procedure. Any expansion needs its own approval.                                                                                                                                                                                                                                                      |
