---
description: Evaluation set and sample size, and the launch gates for the staff pilot.
---

# 9. Testing and acceptance gates

The December 14 rehearsal does not satisfy the formal gates below. The [current implementation plan](pilot-status-and-roadmap.md) tracks the remaining nonmember denial, two-user isolation, campus reachability, restart/recovery, public citation evaluation, and concurrent-user checks.

Launch gates are checked before invitations at the end of week 4. Value is reviewed separately at day 30. Full procedures are in Appendix C.

## 9.1 Evaluation set and sample size

The scored set grows from 20 to **at least 50 questions** with a steward-approved answer key. It includes a **Spanish-language subset of at least 10 questions**, scored separately by a Spanish-speaking reviewer <mark style="background-color:yellow;">**\[Name TBD]**</mark>, and at least five missing-evidence or conflicting-evidence cases. Zero fabricated citations stays a **hard gate**: one fabricated citation fails the release set, whatever the overall score.

**Why 20 questions is not enough.** A score of 18 out of 20 (90%) fits a true accuracy anywhere from about 70% to 97% (95% Wilson interval), so it cannot tell a strong assistant from a mediocre one. At 45 out of 50 the range narrows to about 79% to 96%. That is still a pilot-level signal, so the set is rerun after any change to the model, sources or settings.

## 9.2 Launch gates

**Table 9.** Launch gates

| Gate                     | What must be shown                                                                                                                                                                                                                                                                               | Owner                        | If it fails                               |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- | ----------------------------------------- |
| **Approval and records** | SFSC release decision recorded; records rehearsal passed                                                                                                                                                                                                                                         | Sponsor; RMLO                | Blocks release                            |
| **Access and privacy**   | Two ordinary accounts with two unique fictional files: search, chat, links, history, exports and citations respect ownership; nonmembers denied; removal takes effect on an open session within the agreed window; users cannot publish; synthetic markers absent from outbound traffic and logs | Security/Identity            | Cross-user access blocks release          |
| **Network**              | Local-only traffic; backend ports unreachable from user networks                                                                                                                                                                                                                                 | Network IT; Security         | Unexplained egress blocks release         |
| **Knowledge quality**    | 50-question set: at least 45 correct, zero fabricated citations, 5 of 5 missing or conflicting cases handled; correction drill passed                                                                                                                                                            | Knowledge steward            | A fabricated citation blocks release      |
| **Reliability**          | Restore from off-host backup with login, retrieval and permissions verified; clean reboot; rollback; bounded queues and stable memory with two overlapping requests; named support contacts                                                                                                      | Platform IT                  | Failed recovery blocks release            |
| **Performance**          | p95 time to first token under 15 seconds on a short representative request; zero out-of-memory failures; visible, bounded queuing                                                                                                                                                                | Platform IT                  | Resolve or record an authorized exception |
| **User readiness**       | Keyboard and screen-reader checks of sign-in, uploads, citations and errors; quick-start guide; feedback route; training done; acceptable-use agreements signed                                                                                                                                  | Accessibility; service owner | Resolve before invitations                |
