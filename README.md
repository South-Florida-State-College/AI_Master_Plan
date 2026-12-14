---
description: >-
  SFSC AI Master Plan, version 0.7: a two-desktop staff pilot for cited SFSC
  answers, and a roadmap for college-wide use.
---

# 📘 AI Master Plan

{% hint style="warning" %}
**Status: version 0.7, planning draft (December 8, 2026).** Internal planning draft for discussion and approval. Approval is required before any staff deployment. Prepared by Antonio James, SFSC Information Technology. This is the December 8 planning baseline. A December 14 Box 1 rehearsal subsequently verified protected off-campus sign-in and a response from a local model. See [Ask SFSC: rehearsal status and implementation plan](delivery/pilot-status-and-roadmap.md) for verified results and remaining gates. This is not approval to deploy to staff or students.
{% endhint %}

**SFSC AI: Enterprise AI Platform Master Plan.** A two-desktop staff pilot for cited SFSC answers, and a roadmap for college-wide use.

## Executive summary

**What the pilot is.** Three to six named staff sign in with their SFSC Entra ID account through an approved access path (campus/VPN is the v0.7 baseline; the Box 1 off-campus rehearsal was separate) and use one AI model that runs locally on a college workstation. The main use case is the **SFSC Assistant**, which answers SFSC questions with citations to reviewed public sources such as the academic calendar, catalog, admissions and student services pages. The second workflow turns a public SFSC document into a checklist. A General Chat workspace is available but secondary. Inputs are limited to approved public material and fictional examples. Cloud inference, agents and connections to college systems stay off.

**Why it matters.** The pilot tests whether a college-controlled service can give staff verified, cited answers faster than they find them today, and whether SFSC can run that service safely. It **complements** Microsoft Copilot Chat rather than replacing it: Copilot Chat stays the general-purpose assistant, and this pilot builds the base for cited SFSC knowledge and, later, internal material that should stay on campus.

For the full summary and the pilot-at-a-glance table, see [1. Executive summary and decision requested](overview/executive-summary.md).

## Decision requested

{% hint style="info" %}
**Decision requested**

1. Authorize a scoped sandbox evaluation on Desktop 1 through SFSC's AI review path (Section 8).
2. Name the sponsor, service owner, primary and backup technical owners, and knowledge steward (Table 8).
3. Agree that staff access on Desktop 2 is a separate go/hold decision, made at the end of week 4 after the launch gates in Section 9 pass.
{% endhint %}

## Version history

| Version | Date             | Author        | Summary of changes                                                                                                                                                                                                         |
| ------- | ---------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **0.1** | —                | Antonio James | Original plan.                                                                                                                                                                                                             |
| **0.2** | —                | Antonio James | Narrowed the scope to a staff pilot with desktop runbooks.                                                                                                                                                                 |
| **0.5** | December 8, 2026 | Antonio James | Decision brief, expanded architecture and implementation diagrams.                                                                                                                                                         |
| **0.6** | December 8, 2026 | Antonio James | Added the SFSC approval sequence, records handling and pilot measures.                                                                                                                                                     |
| **0.7** | December 8, 2026 | Antonio James | Restructured into a decision-ready body with technical appendices. Corrected the policy basis and added data classification, costs, risks, monitoring, training, acceptable use and exit sections (see Changes from v0.6). |

## How to read this plan

* **Decision makers:** Sections 1 to 14 are the decision document. Start with [1. Executive summary and decision requested](overview/executive-summary.md), then [8. Governance, roles and approval path](governance-and-compliance/governance.md) for the approval path and [11. Costs](delivery/costs.md) for costs.
* **Technical and operations staff:** The runbooks, diagrams, configurations and test procedures are in the [Appendices](appendices/) (A to G).
* **Returning readers:** [Changes from v0.6](changes-from-v0-6.md) lists what is new since v0.6.
* **Navigation:** Overview, Plan, Governance & Compliance and Delivery group the 14 sections. Table and figure numbers run in one sequence through the whole plan.

{% hint style="warning" %}
Placeholders that still need an owner's input are highlighted, for example <mark style="background-color:yellow;">\[Name TBD]</mark>. Tables and figures are numbered in one sequence through the document.
{% endhint %}

<details>

<summary>Placeholder register (what still needs an owner's input)</summary>

| Placeholder                                                                                         | What it stands for                              | Where it appears                                                                                                            |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| <mark style="background-color:yellow;">\[Name TBD]</mark>                                           | Owner, sponsor, reviewer or contact name        | <p>3. Pilot workflows and success measures<br>8. Governance, roles and approval path<br>9. Testing and acceptance gates</p> |
| <mark style="background-color:yellow;">\[$ TBD – sponsor to confirm]</mark>                         | Dollar amount                                   | <p>1. Executive summary and decision requested<br>11. Costs</p>                                                             |
| <mark style="background-color:yellow;">\[confirm in inventory]</mark>                               | Hardware or asset to confirm by inventory       | <p>1. Executive summary and decision requested<br>11. Costs</p>                                                             |
| <mark style="background-color:yellow;">\[duration TBD]</mark>                                       | Approval lead time                              | <p>1. Executive summary and decision requested<br>10. Timeline and phases</p>                                               |
| <mark style="background-color:yellow;">\[start date TBD – sponsor to confirm]</mark>                | Target start date                               | 10. Timeline and phases                                                                                                     |
| <mark style="background-color:yellow;">\[license status TBD – confirm with IT]</mark>               | Copilot Chat license status                     | 2. Purpose and scope                                                                                                        |
| <mark style="background-color:yellow;">\[alert channel TBD – e.g., IT ticket queue or email]</mark> | Alert channel                                   | 6. Security, access and monitoring                                                                                          |
| <mark style="background-color:yellow;">\[location TBD – confirm with the records officer]</mark>    | Where official copies of pilot records are kept | <p>7. Records and public-records handling<br>14. Exit and decommissioning<br>Appendix E: Staff acceptable-use agreement</p> |
| <mark style="background-color:yellow;">\[support contact TBD]</mark>                                | Staff support contact                           | Appendix E: Staff acceptable-use agreement                                                                                  |
| <mark style="background-color:yellow;">\[verify]</mark>                                             | Entitlement or licensing item to verify         | <p>11. Costs<br>Appendix D: Alternatives comparison and technology options</p>                                              |
| <mark style="background-color:yellow;">\[verify SFSC status]</mark>                                 | SFSC status of a comparison option to verify    | Appendix D: Alternatives comparison and technology options                                                                  |

</details>

## Contents

| Group                                                     | Sections                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | What it covers                                                                                                 |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| [**Overview**](overview/)                                 | <p><a href="overview/executive-summary.md">1. Executive summary and decision requested</a><br><a href="overview/purpose-and-scope.md">2. Purpose and scope</a></p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | What leadership is asked to decide, what the pilot is and is not, and how it fits with existing tools.         |
| [**Plan**](plan/)                                         | <p><a href="plan/pilot-workflows.md">3. Pilot workflows and success measures</a><br><a href="plan/solution-overview.md">4. Solution overview</a></p>                                                                                                                                                                                                                                                                                                                                                                                  | The pilot workflows and success measures, and the solution design.          |
| [**Governance & Compliance**](governance-and-compliance/) | <p><a href="governance-and-compliance/data-classification.md">5. Data classification and compliance</a><br><a href="governance-and-compliance/security-and-monitoring.md">6. Security, access and monitoring</a><br><a href="governance-and-compliance/records.md">7. Records and public-records handling</a><br><a href="governance-and-compliance/governance.md">8. Governance, roles and approval path</a></p>                                                                                                                                                          | Data classes, security and monitoring, records handling, and the roles and approval path.       |
| [**Delivery**](delivery/)                                 | <p><a href="delivery/testing-and-gates.md">9. Testing and acceptance gates</a><br><a href="delivery/timeline.md">10. Timeline and phases</a><br><a href="delivery/costs.md">11. Costs</a><br><a href="delivery/risks.md">12. Risks</a><br><a href="delivery/training.md">13. Training and acceptable use</a><br><a href="delivery/exit-plan.md">14. Exit and decommissioning</a></p>                                                                                                                                                                                                                                                                                                                                                                                                             | Acceptance gates, timeline and phases, costs, risks, training and acceptable use, and the exit plan.                                              |
| [**Appendices**](appendices/)                             | <p><a href="appendices/appendix-a-architecture.md">Appendix A: Technical architecture</a><br><a href="appendices/appendix-b-runbooks.md">Appendix B: Runbooks and operations</a><br><a href="appendices/appendix-c-test-plan.md">Appendix C: Test plan</a><br><a href="appendices/appendix-d-alternatives.md">Appendix D: Alternatives comparison and technology options</a><br><a href="appendices/appendix-e-acceptable-use.md">Appendix E: Staff acceptable-use agreement</a><br><a href="appendices/appendix-f-glossary.md">Appendix F: Glossary</a><br><a href="appendices/appendix-g-references.md">Appendix G: References</a></p> | Architecture, runbooks, test plan, alternatives comparison, acceptable-use agreement, glossary and references. |
| [**Changes from v0.6**](changes-from-v0-6.md)             | [Changes from v0.6](changes-from-v0-6.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | What changed between versions 0.6 and 0.7, area by area.                                                       |
