---
description: >-
  Which data classes are allowed in each phase, with the FERPA, GLBA, HIPAA and
  public-records anchors.
---

# 5. Data classification and compliance

Each phase allows only the data classes shown below. **The pilot allows public and fictional data only.** Moving any class into a later phase requires the named reviews and re-entry into the approval path (Section 8). Regulated data never goes to a cloud route.

**Table 6.** Data classes allowed by phase

| Class                     | Examples                                                                                                                                | Governing rules                                        | Phase 1 pilot              | Phase 2                                      | Phases 3–5                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------- | -------------------------------------------- | -------------------------------------------------------------------------- |
| **Public**                | Published calendar, catalog, admissions and student services pages                                                                      | Accuracy; copyright                                    | Allowed (steward-approved) | Allowed                                      | Allowed; only class eligible for any future cloud route                    |
| **Fictional / synthetic** | Invented test files, synthetic markers                                                                                                  | None                                                   | Allowed                    | Allowed                                      | Allowed                                                                    |
| **Internal**              | IT procedures, internal guidance, routine operational documents                                                                         | SFSC policy; Ch. 119 may still apply                   | Not allowed                | Allowed with data-owner approval; local only | Per approval; local only                                                   |
| **Confidential**          | Personnel matters, security configurations, unpublished budgets, legal matters, records exempt under Ch. 119                            | Ch. 119 exemptions \[8]; SFSC security policy          | Not allowed                | Not allowed                                  | Only after security, records and counsel approval; local only              |
| **Regulated: FERPA**      | Student education records, including grades, enrollment, advising notes, accommodations, and student health records held by the college | FERPA, 34 CFR Part 99 \[13]; Rule 6A-14.0719 \[2]      | Not allowed                | Not allowed                                  | Only after privacy review and data-owner approval; local only; never cloud |
| **Regulated: GLBA**       | Financial aid and student financial information                                                                                         | GLBA Safeguards Rule, 16 CFR 314 \[14]\[15]            | Not allowed                | Not allowed                                  | Same as FERPA                                                              |
| **Regulated: other**      | Social Security numbers; health information of non-students; payment card data                                                          | s. 119.071, F.S. \[8]; HIPAA where it applies; PCI DSS | Not allowed                | Not allowed                                  | Same as FERPA                                                              |

{% hint style="info" %}
**Compliance notes.** Student health records held by the college are FERPA education or treatment records, not HIPAA records. HIPAA can apply to non-student patients \[16]. Title IV institutions must meet the GLBA Safeguards Rule, which includes a written security program, a qualified individual, risk assessment, MFA, encryption and vendor oversight \[14]\[15]. During the pilot, staff may not paste or upload anything outside the allowed classes (Appendix E). A suspected entry of nonpublic data is reported and handled as an incident.
{% endhint %}

**Other anchors:** Rule 6A-14.0719 \[2]; Board Policy 9.01 \[1]; s. 112.22, F.S.; Chapter 119, F.S. with Procedures 2150 and 2220; WCAG 2.2 AA \[48]; the NIST AI RMF and Generative AI Profile \[43]\[44]; and the OWASP GenAI Security Project \[45].
