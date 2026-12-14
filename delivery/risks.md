---
description: Risk register with ratings, owners and mitigations.
---

# 12. Risks

Initial ratings are the author's planning estimates (L = low, M = medium, H = high) and are reviewed at the gate review and at day 30.

**Table 12.** Risk register

| #      | Risk                                                                       | Likelihood | Impact | Mitigation                                                                                       | Owner                        |
| ------ | -------------------------------------------------------------------------- | ---------- | ------ | ------------------------------------------------------------------------------------------------ | ---------------------------- |
| **1**  | Answers or citations are wrong, or a citation is fabricated                | M          | H      | Steward answer key; 50-question set; zero-fabrication hard gate; human review of every output    | Knowledge steward            |
| **2**  | Staff find the small local model weaker than cloud tools and stop using it | H          | M      | Lead with cited answers; set expectations for General Chat; keep Copilot Chat for general work   | Service owner                |
| **3**  | One user can see another user's content                                    | L          | H      | Two-account isolation tests; ownership checks on every route; blocks release                     | Security/Identity            |
| **4**  | Staff enter nonpublic data                                                 | M          | H      | Acceptable-use agreement; training; public and fictional limit; incident path                    | Service owner                |
| **5**  | Procurement or counsel flags Qwen                                          | M          | M      | Named US-origin fallbacks benchmarked in weeks 1–2; model swap in the release process            | Procurement; technical owner |
| **6**  | No approved-tool list or intake process exists yet                         | M          | M      | Confirm with the President's Office before week 1; ask for interim review                        | Sponsor                      |
| **7**  | Records duties are not met (retention, requests, holds)                    | M          | H      | RMLO involved at design; official copy off the workstation; records rehearsal before invitations | RMLO; service owner          |
| **8**  | Single host fails                                                          | M          | M      | Nightly off-host backups; tested restore; one-business-day recovery target; outage notice        | Primary technical owner      |
| **9**  | Key person unavailable                                                     | M          | M      | Named backup technical owner; second operator reproduces the build; runbooks in Appendix B       | Sponsor                      |
| **10** | GPU memory and response time degrade with larger context and overlapping requests           | M          | M      | Benchmark at 4K and 8K; bounded queue; smaller or fallback model; RAM only after measurement     | Platform IT                  |
| **11** | Prompt injection through uploads or sources                                | M          | M      | Authorization outside the model; tools disabled; benign injection tests                          | Security                     |
| **12** | Knowledge goes stale or superseded versions are cited                      | M          | M      | Knowledge register; effective dates; correction drill; superseded content removed                | Knowledge steward            |
| **13** | Staff time is not available, so the schedule slips                         | M          | M      | Week-based plan starts only when staff are assigned; sponsor confirms hours                      | Sponsor                      |
| **14** | Critical flows are not accessible                                          | L          | M      | WCAG 2.2 AA target; keyboard and screen-reader tests are a gate                                  | Accessibility reviewer       |
| **15** | License terms limit future branding                                        | M          | L      | Keep original branding in the pilot; license review before any college-wide UI decision          | Procurement                  |
