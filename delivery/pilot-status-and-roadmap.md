# Ask SFSC: rehearsal status and implementation plan

**Evidence date: December 14, 2026.** This is a development update to the v0.7 planning baseline, not approval for staff or student deployment. The v0.7 PDF remains a historical planning snapshot. The release decision remains with SFSC's approval owners.

## What worked on Box 1

| Area | Evidence | What that does not establish |
| --- | --- | --- |
| User interface and model | LibreChat on the Linux sandbox reached local Ollama and the 9B model. An SFSC tester signed in from a phone, received a reply, and reported good responsiveness. | No measured multi-user service level; approved public citations were not part of that browser test. |
| Off-campus browser access | The restricted Cloudflare Access rehearsal used SFSC Microsoft Entra sign-in and a designated test group. Anonymous requests to the login page and API were redirected; an allowed account reached a protected test page. Cloudflare forwards authorized HTTPS traffic; inference and the application database stay on Box 1. | An Internet-reachable, SSO-gated hostname is not a public launch or an approved replacement for the v0.7 campus/VPN baseline. A fresh nonmember denial and two-user isolation test are still open. Chat traffic traverses the proxy even though inference and storage are local. |
| Availability | The app and connector ran as separate temporary Linux services independent of the Windows workstation. | The rehearsal is time-limited and is not a durable, restart-on-boot deployment. Campus DNS did not resolve the temporary name on the first workstation tests. |
| Environment boundary | Box 1 is development and sandbox testing. Box 2 is reserved for a future approved deployment decision. | No Box 2 promotion, college-wide authorization, or use of student records was established. |

Use fictional examples or approved public SFSC material only. Do not submit identifiers, grades, passwords, financial details, or other restricted information. Do not publish internal hostnames, credentials, account rosters, or administrative runbooks for active systems in this public repository.

## What to build next

1. **Pilot acceptance and continuity.** Record an ordinary member's browser sign-in and 9B reply, a nonmember's rejection in a fresh session, and two separate accounts unable to view or export each other's chats. Confirm the campus DNS path from a second workstation. Confirm the edge and API reject unsigned traffic, and that the database and model API remain private. Review and stage restart-on-boot services, backup/restore, monitoring, rollback, and credential rotation. Time a reboot and restore rehearsal before promising service availability.
2. **Cited answers and load.** Connect the reviewed public-source index, verify correct citations and source dates on representative calendar, advising, and student-services questions, and confirm the assistant declines unsupported or record-specific answers. Score a documented evaluation set, including updates and withdrawals. Benchmark one, three, and five simulated simultaneous users on comparable prompts, recording time to first text, total latency, and failures. Compare results with the existing acceptance gates before inviting more testers.
3. **SFSC-branded LibreChat preview.** Prototype the sign-in page and chat landing page on an isolated copy. Use approved brand assets, readable contrast, keyboard navigation, and mobile layouts. Add an Internal Pilot indicator, a public-data notice, and clear starters for advising, the academic calendar, and Panther Central help. Prefer supported branding settings; document any code customizations and upgrade cost. Do not change the working pilot until the preview is reviewed.
4. **Admin Command Center prototype.** Design a separate administrative interface behind Entra SSO; a dedicated hostname is an option, not authorization. Begin with synthetic usage and audit data: active users, requests, selected model, latency, failures, citations, and access events. Provide filters by date, account, model, and outcome. Add a synthetic transcript-review view; record who viewed or exported a transcript, when, and why. Use the existing test group only for a synthetic demo; actual reviewers must be individually authorized through an appropriately narrow role. Do not give ordinary pilot members bulk visibility, transcript search, or export rights.
5. **Records design before real transcript capture.** Define which events and records are needed, the authoritative storage location, access and export controls, and the user notice. Treat user-visible deletion and any authorized preservation copy as separate policy decisions; prototype deletion, legal hold, redaction, authorized export, and disposal using synthetic data. Confirm these with the records, privacy, and security owners before collecting real transcripts or setting retention. Keep operational metrics free of prompt or response bodies. Do not enable indefinite or undisclosed retention.
6. **Formal staff pilot and later work.** Preserve the existing institutional approval path and acceptance gates. Start with a small named staff group only after sign-off. Document approved URLs and certificates separately before any production deployment. Keep personal memory, internal knowledge collections, and agent features as separate approvals and tests; no automatic promotion of user chats to shared knowledge.

## Later capabilities: scope and promotion rules

These are separate build and approval tracks. They are not deployed capabilities or permission to collect transcripts.

| Knowledge scope | Intended audience | How it changes |
| --- | --- | --- |
| Reviewed public SFSC knowledge | All approved app users | Index approved public material with authoritative URLs, source owners and effective or retrieval dates. Treat partner, news and social sources as discovery unless validated for the answer. |
| Approved student guidance | Student users and explicitly authorized staff | Publish approved guidance only. No student records, grades, holds or individualized data. |
| Approved faculty and staff guidance | Authorized staff and faculty only | Enforce a separate scope before retrieval; deny student access. |
| Personal account context | Its owning user through normal chat and retrieval | Test optional memory for low-risk preferences. Never copy a private chat or learned preference into shared or other users' knowledge. Any authorized transcript review is a separate, audited administrative purpose. |

- **Authorization:** Resolve identity and access before retrieval, not from the prompt. Use fictional data to verify permitted and denied access across users, roles, uploads, exports, and administrative tools.
- **Freshness and promotion:** Prototype scheduled source checks and a review feed for additions, changes, stale sources and withdrawals. Start with weekly review and quicker checks for time-sensitive pages. A steward approves changes to shared knowledge. Private chats are not a source for that feed.
- **Agent work:** Evaluate Hermes and OpenBot in separate, restricted Box 1 experiments. They are not established components of the live chat path. Start with a synthetic, narrowly scoped job and measure reliability and effects on interactive inference. Agents can propose reusable prompts or skills for review, but must not auto-publish skills or grant themselves tools, privileges, or schedules.
- **Operator surfaces:** Keep the Command Center separate from normal chat. The current SSO test cohort can be used with fictional data; real transcript access requires a narrow reviewer role and approved notice, retention, and export rules.

## Related plan sections

- [Solution overview](../plan/solution-overview.md): LibreChat was the tested Box 1 choice; retain alternative products as options, not an implementation claim.
- [Security and monitoring](../governance-and-compliance/security-and-monitoring.md): distinguish a controlled off-campus rehearsal from the separate production network decision.
- [Records](../governance-and-compliance/records.md): extend the existing controls to the synthetic admin prototype and explicit transcript lifecycle decisions.
- [Acceptance gates](testing-and-gates.md) and [timeline](timeline.md): use measured evidence and approvals, not a successful smoke test, to advance phases.
