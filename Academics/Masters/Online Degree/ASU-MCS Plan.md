---
tags:
  - academics
  - masters
created: Mon, 02-Nov-2026, 11:54 pm
modified: Mon, 02-Nov-2026, 11:54 pm
---
# ASU-MCS Plan

> [!note]
> ASU online MCS course plan.

---

MCS plan supporting AI automation work: low-code business solutions + high-code agents (LLM, RAG, MCP). Non-thesis, coursework-only, hardware-light by design.
Related: GT-OMSCS Plan · course database · UTAustin-MSAI Plan · selection criteria · English test · MOC

## Program Rules ([Degree Search](https://degrees.asu.edu/masters-phd/major/ASU00/ESCOMSCMCS/computer-science-mcs) · [Handbook 2026-2027](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf) · [ASU Online](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/) · [iPOS Help](https://sites.google.com/asu.edu/mcso-ipos-help/))

- 30 hrs = 10 courses × 3 hrs: **1 Foundations + 1 Systems + 1 Applications** (9 hrs core) + **7 electives** = General MCS. No thesis, no single high-stakes capstone — coursework only.
- Concentrations exist (Big Data Systems, Cybersecurity) but narrow electives (12 hrs / 6 hrs): **General MCS** keeps maximal flexibility for the agent/automation stack.
- iPOS filed before end of first semester; ≥24 hrs must be CSE 5XX at ASU; ≤6 hrs of 400-level allowed; all 30 hrs formal coursework (CSE 591/594/598 allowed, CSE 590 never). Core courses cannot double-count; elective may be any course from any area list not already used as core/concentration.
- 7.5 weeks per class; A/B sessions in fall/spring/summer; typically one course per 7.5-week session while working.
- 3.0 GPA in 1) all 500+ work 2) iPOS 3) overall post-baccalaureate; continuous fall+spring enrollment; LOA max 2 semesters; max 4 years to finish (6-year clock on older pre-admission credits if applied).
- Max 6 credits per 7.5-week session (12/semester); overload after first semester in good standing by petition.
Why this track: General MCS lets you treat the 10 as an AI/data + cloud + software-engineering portfolio — every project can be deployed (APIs, n8n, RAG, dashboards) vs a domain-locked concentration.

## Specialization: General MCS (Recommended)

[Degree Search](https://degrees.asu.edu/masters-phd/major/ASU00/ESCOMSCMCS/computer-science-mcs): General = 9 hrs core + 21 hrs electives (any approved CSE 5XX). Alternate maps:
- **Big Data Systems**: core 9 + CSE 511 Data Processing at Scale + CSE 575 Statistical Machine Learning + CSE 578 Data Visualization + 6 hrs restricted (CSE 572 Data Mining / CSE 540 Blockchain) + 6 hrs electives — strong if you want the data-systems signal formally on transcript.
- **Cybersecurity**: core 9 + CSE 543 Information Assurance and Security + choose 2 of CSE 539 / 545 / 548 + 12 hrs electives — only pick if security is the product angle.
This plan uses General; Big Data courses are included as electives without locking the concentration.

## The 10 Courses

Ordered **core → electives**, nearest-to-farthest from the agent/automation goal. Verify each term against the [Planned Course Rotation & Area List](https://sites.google.com/asu.edu/mcso-ipos-help/) — all below are on the Area Lists and regularly online.

| Course | Block | Why |
| --- | --- | --- |
| **CSE 575 Statistical Machine Learning** | Applications core | Statistical foundation of modern AI; PyTorch/ML pipeline substrate. |
| **CSE 569 Fundamentals of Statistical Learning and Pattern Recognition** | Foundations core | Theory + hands-on learning foundations; complements 575 without overlap. |
| **CSE 546 Cloud Computing** | Systems core | Cloud-native patterns for deploying agents/APIs; replaces arch-heavy alternatives. |
| **CSE 571 Artificial Intelligence** | Elective (Applications) | Search, reasoning, planning — classical substrate of agent architectures. |
| **CSE 576 Topics in Natural Language Processing** | Elective (Applications) | Transformers, retrieval, dialogue — direct theory base for LLM/RAG. |
| **CSE 574 Planning and Learning Methods in AI** | Elective (Applications) | Planning + learning loop for agentic systems; pairs with 571/575. |
| **CSE 572 Data Mining** | Elective (Applications) | Pattern discovery at scale; complements data-engineering strength. |
| **CSE 511 Data Processing at Scale** | Elective (Applications) | ETL/pipelines at scale; big-data layer for automation workloads. |
| **CSE 578 Data Visualization** | Elective (Applications) | Analytics storytelling and dashboarding; extends data + DVA strength. |
| **CSE 565 Software Verification, Validation and Testing** | Elective (Systems) | Process discipline for shipping reliable automation; alternates: CSE 564 Software Design / CSE 566 Process & Quality. |

No robotics/vision/graphics/GPU-hardware coursework. Every pick maps to deployable portfolio work (models → pipelines → cloud → verification).

**If **CSE 569** is unavailable online in your admit year, swap Foundations core to **CSE 551 Foundations of Algorithms** or **CSE 550 Combinatorial Algorithms** — same block, more theory-heavy. If **CSE 546** is full, **CSE 534 Advanced Computer Networks** or **CSE 543 Information Assurance** fills the Systems core without derailing the plan.**

## Sequence (\~2.5–3 Years Part-Time, 1 Course / 7.5 Weeks)

One course per session meets continuous-enrollment and keeps workload sane while working. Double any two sessions to compress toward 18–24 months.
1. **CSE 571 Artificial Intelligence** → 2. **CSE 575 Statistical Machine Learning** → 3. **CSE 569 Fundamentals of Statistical Learning** — core AI/ML foundation early; all count toward iPOS.
2. **CSE 576 NLP** → 5. **CSE 574 Planning & Learning** → 6. **CSE 546 Cloud Computing** — LLM/planning/cloud deployment stack.
3. **CSE 572 Data Mining** → 8. **CSE 511 Data Processing at Scale** → 9. **CSE 578 Data Visualization** — data pipeline → analytics.
4. **CSE 565 Verification/Validation/Testing** — engineering cap near the end.
File iPOS before end of semester 1 (list the 3 cores + any 7 electives as above). Courses numbered above can be taken in any order — core order above is suggestion, not prerequisite chain.
Verify offerings each A/B registration cycle via [iPOS Help — Planned Course Rotation](https://sites.google.com/asu.edu/mcso-ipos-help/).

## Swaps

- **CSE 579 Knowledge Representation and Reasoning** (logic/neuro-symbolic) ↔ **CSE 574** if you prefer the KR angle over planning.
- **CSE 573 Semantic Web Mining** ↔ **CSE 572 Data Mining** if graph/semantic retrieval fits your RAG work better.
- **CSE 564 Software Design / CSE 566 Process & Quality** ↔ **CSE 565** — choose one software-engineering elective; keep at least one.
- **CSE 534 / CSE 543 / CSE 545 / CSE 548** ↔ **CSE 546** for Systems core if cloud seats are tight.
- **CSE 551 / CSE 550 / CSE 552 Randomized and Approximation Algorithms** ↔ Foundations core (CSE 569) if you want more algorithms depth.
- **Concentration switch**: declare **Big Data Systems** to formalize 511+575+578 on transcript — costs 15 hrs locked vs current 9 hrs free; only if credential signal outweighs flexibility.
- **Cybersecurity concentration** — struck for this goal (narrowing); revisit only if product is security-centric.
- **CSE 520 Computer Architecture II / CSE 522 Real-Time / CSE 531 Distributed OS** — struck — replaced by cloud certs + portfolio per Work Roadmap.
- **CSE 510 Database Management System Implementation / CSE 512 Distributed Database Systems** — struck — overlaps with your SQL strength and 511/572 coverage.

## Admission ([Handbook §V](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf) · [ASU Online](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/) · [Degree Search](https://degrees.asu.edu/masters-phd/major/ASU00/ESCOMSCMCS/computer-science-mcs))

- BS CpE qualifies as closely related field; **GWA 1.55 meets the 3.0 in last 60 hrs** preferred profile; no GRE.
- **Math gate**: 2 semesters / 6 hrs Calculus I+II with C or better required before applying; Discrete Math required prior to admission per Handbook 2026-2027.
- **CS prerequisites** ([deficiencies](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf)): CSE 230 Computer Organization & Assembly + CSE 310 Data Structures & Algorithms + CSE 330 Operating Systems + CSE 340 Principles of Programming Languages *or* CSE 355 Theory of Computation. At least one must be satisfied before applying; up to three may be assigned at admission. Each assigned deficiency has 3 clearance paths: re-evaluation petition (new syllabus evidence, first two sessions only), **competency exam via Career Catalyst** (\$99/attempt, max 2 attempts, deadline = before start of next A/B session per admit session table), or enroll and earn C or better within one year. No waivers for a B in a later graduate course.
- **English proficiency**: if all degrees outside US, demonstrate via TOEFL iBT 80 (before 2026-01-21) / 4 (on or after 2026-01-21), IELTS 6.5, or Duolingo 105 per Graduate College ([Handbook D](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf)). **ASU Online MCS page** advertises higher MCS threshold: TOEFL 90, IELTS 7, PTE 65, Duolingo 115 — plan for the higher figure and confirm with `mcsonline@asu.edu`. **Nondegree pathway clears it**: complete any three 500-level MCS courses as nondegree with 3.0 GPA after first attempt → 9 hrs count toward MCS and demonstrate proficiency; up to 12 hrs with B or better apply if admitted within 3 years.
- **Materials**: online application + fee, official transcripts, statement of purpose *or* CV, proof of English proficiency if needed.
- **Cycles**: multiple starts per year — Fall A (late July, Intl \~July 9), Fall B (mid-Sept, Intl \~Sept 2), Spring A (mid-Dec, Intl \~Nov 30), Spring B (mid-Feb, Intl \~Feb 1), Summer C (mid-April, Intl \~Apr 5) per [Handbook C](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf). A **Spring or Fall 2028** start follows the January 2027 job-ready milestone without collision; earlier possible if bandwidth allows.
- International: ASU degree search warns **no F1/STEM-OPT** via online format — aligns with part-time-while-working plan, not a relocation visa.

## Cost ([ASU Online FAQ](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/) · [ASU Online — What It Costs](https://asuonline.asu.edu/what-it-costs/) · [MCS Handbook 2026-2027](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf))

- **\$15,000 total = \$1,500 per 3-credit course × 10** (30 hrs), flat regardless of residency. **No textbooks required, no additional fees — you’ll only be billed for the courses you’re enrolled in** per [ASU Online FAQ](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/).
- **Billed per 7.5-week session — pay-as-you-go, no upfront \$15k:** *You only have to pay for the courses you are enrolled in* ([ASU Online FAQ](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/)). So **1 course/session = \$1,500 that session**; 2 courses doubled in one A/B session = \$3,000/session. 7.5 weeks per class; max 6cr/session (12/semester) per Handbook — typically 1 course per session while working.
- **How to pay:** bill displayed in `my.asu.edu` portal; payment deadlines per academic calendar. Options: online card/debit, eCheck, mail, or **Flywire for international**; **ASU Payment Plan** splits eligible charges over 3 installments within the semester (\$50–\$200 to enroll) per [What It Costs](https://asuonline.asu.edu/what-it-costs/).
- Calculator: [Tuition estimator](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/) via program page; financial aid available but plan on full \$15k for budgeting.
- Compare: GT OMSCS ≈ \$8k–10k international (low per-credit but + \$212/\$531 per-term fee), UTAustin-MSAI \$10k flat (\$1k/course) — ASU sits mid-pack with the simplest flat pay-as-you-go at 1.5× UT.

## Open Questions

- Confirm each of the 10 against the live [Planned Course Rotation](https://sites.google.com/asu.edu/mcso-ipos-help/) for your admit term — especially CSE 569/546/576/574 which rotate; keep CSE 551/534 as fallback cores.
- Foundations core choice: CSE 569 (ML-aligned) vs CSE 551 (algorithms) — depends on whether you want pattern-learning depth or combinatorial rigor.
- Systems core: CSE 546 (cloud deployment for agents) vs CSE 543 (security) — choose by portfolio gap.
- Start term vs Manila relocation timeline — any 2028 A/B/C entry works; no single gate like GT's foundational 12-month rule, but continuous fall+spring enrollment still required.

## Sources

Official ASU pages, retrieved April–August 2026: [ASU Online MCS](https://asuonline.asu.edu/online-degree-programs/graduate/computer-science-mcs/) · [Degree Search ESCOMSCMCS](https://degrees.asu.edu/masters-phd/major/ASU00/ESCOMSCMCS/computer-science-mcs) · [MCS Handbook 2026-2027 PDF](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2026/06/MCS-CS-Handbook-2026-2027.pdf) · [iPOS Help & Planned Rotation](https://sites.google.com/asu.edu/mcso-ipos-help/) · [CS Area Course List Matrix](https://scai.engineering.asu.edu/wp-content/uploads/sites/31/2023/04/List-of-CS-Area-Courses-Matrix.pdf)
Related vault sources: [Planned rotation PDFs](https://drive.google.com/file/d/11ma0lOoM2McVGWUKBKV4yOWz8expIAtw/view?usp=drive_link) (General Fall-2025+), [Career Catalyst competency exams](https://careercatalyst.asu.edu/programs/?college=Computer%20Science%20Graduate%20Programs)
