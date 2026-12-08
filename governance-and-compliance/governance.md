---
description: >-
  Policy basis, the approval sequence, and the roles table with owner
  placeholders.
---

# 8. Governance, roles and approval path

## 8.1 Policy basis

**Board Policy 9.01, Artificial Intelligence Ethics and Integration**, is a one-page policy adopted by the District Board of Trustees on September 25, 2024. It commits SFSC to responsible and ethical AI, states that data privacy and security are paramount, promotes professional development, and makes the **President's Office responsible for implementing it** \[1]. It does not create a tool-approval process.

**State Board of Education Rule 6A-14.0719**, effective October 20, 2026, requires each Florida College System board of trustees to adopt AI policies that cover, among other areas, compliance with FERPA and other state and federal laws, and the approved AI instructional and **business tools, including their approved uses** \[2]\[3]. The pilot is an AI business tool, so the approval path is anchored in this rule.

{% hint style="warning" %}
**Action before submission**

Confirm with the President's Office whether SFSC has adopted an approved AI tool list or intake process under Rule 6A-14.0719. If not, ask how this pilot should be reviewed in the meantime and request that it be considered for the approved list. Owner: <mark style="background-color:yellow;">**\[Name TBD]**</mark>. Target: before week 1.
{% endhint %}

## 8.2 Approval sequence

1. **Confirm the review path** with the President's Office or its designee, including any review needed before software is installed or tested on college equipment.
2. **Submit one scoped pilot package.** The sponsor and technical owner submit the two use cases, the cohort of three to six, campus/VPN access, data limits (Section 5), network and data-flow diagrams, proposed tools, cost assumptions, support and backup owners, trial length, success measures and exit plan, with separate scopes for the sandbox evaluation and the staff release.
3. **Route the specialist reviews.** Security and Identity: access, egress and revocation. Procurement and Security: the exact UI, model artifact, source, license and model origin (Section 4.1), with counsel on s. 112.22. RMLO and custodian designee: records controls. Knowledge steward: sources. Accessibility: staff-facing flows.
4. **Record the sandbox and staff decisions.** Log reviewers, decision dates, approved versions, allowed data, exceptions and the review date. A policy citation, completed checklist or sandbox sign-off does not replace SFSC's designated release decision.
5. **Review at day 30 or on any material change.** Re-enter the review path before adding data classes, enabling cloud inference, admitting students, or changing to a materially different tool or integration.

## 8.3 Roles

**Table 8.** Roles and named owners

| Role                                                 | Responsibilities                                                                                      | Named person                                                  |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Sponsor**                                          | Approves the cohort and workflows, accepts risks, makes the go/hold decision, can suspend the service | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Service owner**                                    | Runs the pilot, support path and day-30 report                                                        | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Primary technical owner (Platform IT)**            | Builds, operates, patches, monitors and restores both hosts                                           | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Backup technical owner**                           | Reproduces the build, covers absences, second recovery contact and alert recipient                    | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Knowledge steward**                                | Approves sources, publishes and corrects content, owns the answer key                                 | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Security and Identity reviewer**                   | Entra configuration, isolation, egress, revocation, failed sign-in alerts                             | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Network IT**                                       | Hostnames, DNS, TLS, firewall rules and VPN access                                                    | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **RMLO (College controller) and custodian designee** | Records designation, retention, preservation and request handling                                     | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Accessibility reviewer**                           | Keyboard and screen-reader tests of critical flows                                                    | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Procurement and counsel**                          | License review, model origin and s. 112.22 question                                                   | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **President's Office designee**                      | Board Policy 9.01 implementation; approved-tool list or intake                                        | <mark style="background-color:yellow;">**\[Name TBD]**</mark> |
| **Plan author**                                      | Maintains this plan and the decision log                                                              | Antonio James, SFSC IT                                        |

**Decision log.** Each decision is recorded with its owner, alternatives, evidence, approval status and review date (Appendix B.6).
