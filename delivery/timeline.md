---
description: >-
  Week-based roadmap from approvals through the day-30 review, and the phase
  plan.
---

# 10. Timeline and phases

**Current checkpoint:** A Box 1 browser rehearsal passed for an allowed member. The week numbers below are planning estimates and have not started a formal staff pilot clock. First complete campus reachability, access denial and chat isolation, durable uptime and restore, public citations and load testing. Confirm the decision owner and dates before advancing. See [current work and dependencies](pilot-status-and-roadmap.md).

Week 1 starts when approvals, equipment and named staff are in place. The plan allows four weeks for setup and validation (planning range two to four). If setup finishes early, later weeks move forward by up to two weeks; the 30-day pilot length does not change. Target start date: <mark style="background-color:yellow;">**\[start date TBD – sponsor to confirm]**</mark>. Figure 2 shows the same plan as a chart.

**Table 10.** Roadmap

| Phase                                           | Weeks                                                                           | Main activities                                                                                                                                            | Exit criteria                                                |
| ----------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **0 Approvals and preflight**                   | Before week 1 <mark style="background-color:yellow;">**\[duration TBD]**</mark> | Confirm the review path; submit the package; inventory both PCs; request network and identity changes; name owners                                         | Approvals, equipment and staff in place                      |
| **1a Sandbox build**                            | Weeks 1–2                                                                       | OS, GPU, runtime and stack; benchmark at 4K and 8K; UI proof of concept; fallback model test                                                               | A second operator reproduces the sandbox; benchmark recorded |
| **1b Staff host and gates**                     | Weeks 3–4                                                                       | Baseline on Desktop 2; Entra app; promote release; backup and restore; records rehearsal; gate tests; training                                             | All launch gates pass; go/hold at end of week 4              |
| **1c Staff pilot**                              | Weeks 5–8                                                                       | 30-day pilot with three to six staff; weekly check-ins; timed tasks                                                                                        | Evidence collected                                           |
| **Day-30 review**                               | Week 9                                                                          | Results and owner recommendation to leadership                                                                                                             | Continue, narrow and retest, or close                        |
| **2 Staff expansion and department workspaces** | Week 10 or later                                                                | Approved internal sources (first: IT procedures); departmental sharing; local parsing; predefined DOCX, XLSX, PDF or PPTX generation after isolation tests | Separate approval                                            |
| **3 Workflows and controlled agents**           | After the Phase 2 review                                                        | Read-only public research and change monitoring in the sandbox; grant scout or departmental workflow with owner, scope, approval, audit and stop controls  | Separate approval                                            |
| **4 Connectors to college systems**             | After the Phase 3 review                                                        | Read-only Banner, SharePoint/Teams or Element451 by use case, with system-owner approval; writes reviewed separately                                       | Separate approval                                            |
| **5 Server service and broader access**         | When measured demand justifies it                                               | Server infrastructure; separated app, database and inference; tested failover; student and off-campus access reviewed separately                           | Separate approval and funding                                |

![Figure 2. Pilot roadmap in weeks.](../.gitbook/assets/fig_timeline.png)

**Figure 2.** Pilot roadmap in weeks.
