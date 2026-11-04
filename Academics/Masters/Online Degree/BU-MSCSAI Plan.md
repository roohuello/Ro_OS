---
tags:
  - academics
  - masters
created: Mon, 02-Nov-2026, 11:54 pm
modified: Mon, 02-Nov-2026, 11:54 pm
---
# BU-MSCSAI Plan

> [!note]
> BU online MSCSAI course plan.

---

BU-MSCSAI plan supporting AI automation work: low-code business solutions + high-code agents (LLM, RAG, MCP). Non-thesis, project-based coursework, hardware-light by design.
Related: GT-OMSCS Plan · ASU-MCS Plan · CUBoulder-MSAI Plan · BU-MSSwEAI Plan · selection criteria · English test · MOC

## Program Rules ([Curriculum Overview](https://www.bu.edu/cs/masters/program/online-csai/curriculum-overview/) · [Online MS in CS & AI](https://www.bu.edu/online/degrees-certificates/ai-programs/online-master-of-science-in-computer-science-artificial-intelligence/) · [Standard Pathway PDF](https://www.bu.edu/cs/files/2026/08/OMCS-Standard-Pathway.pdf) · [Extended Pathway PDF](https://www.bu.edu/cs/files/2026/08/OMCS-Extended-Pathway-1.pdf))

- 30 units = **10 modules × 3 units**: 8 parallel AI/Systems modules + 2 two-semester modules (Industry Speaker Series + Capstone), plus mandatory non-credit **CX 500 Preparatory Bootcamp** (Java & C, GitHub portfolio) completed two weeks before semester 1. Project-based, not exam-based.
- AI track and Systems track taken **in parallel** — one AI module + one Systems module per semester; Industry Series (CX 698) spans Semesters 1–2; Capstone (CX 699) spans Semesters 3–4. Two-semester modules count as 3 units total (1.5+1.5).
- Cohort-based online model: structured asynchronous modules + **live sessions** from BU Virtual Studios; collaborative projects and discussion-based learning.
- Standard Pathway = 4 semesters (≈16 months minimum, typically 4 semesters part-time); Extended Pathway = 8 semesters (one module per semester after bootcamp) — opt-in at admission, may switch to standard after two consecutive semesters with advisor.
- Requires 3.00 GPA to graduate; Fall and Spring starts (Fall 2026: orientation/bootcamp Aug 14, classes Aug 28).
- Diploma/transcript = **Master of Science in Computer Science and Artificial Intelligence**, no online designation.
Why this structure wins: every module is explicitly AI-or-systems-infused (no siloed theory vs AI), and the final year-long capstone — *Build your own LLM from scratch* (Transformer, large-scale preprocessing, GPU/cloud optimization, fine-tuning, evaluation, deployment) — produces a portfolio artifact directly aligned to LLM/RAG/MCP work.

## The 10 Modules (30 units)

All below map to the [Standard Pathway](https://www.bu.edu/cs/files/2026/08/OMCS-Standard-Pathway.pdf). First two are non-credit pre-program; the ten counted modules start at DX 601 / CX 651.

| Module | Block | Why |
| --- | --- | --- |
| **CX 500 Preparatory Bootcamp** | Pre-program (0 cr, required) | Hands-on Java & C foundations (one assignment per language) → working, tested GitHub repos; signals readiness for systems modules. |
| **CX 501 Program Orientation** | Pre-program | Cohort onboarding; faculty, tooling, expectations. |
| **DX 601 Mathematical Foundations of Data Science** | AI 1 (3 cr) | Linear algebra (vectors, matrices, tensors, norms) + probability (random variables, distributions, conditioning) — substrate for all ML/RL. |
| **CX 651 Foundations of Programming and Systems** | Systems 1 (3 cr) | Systems programming foundations for CX 652–654 chain; pairs with DX 601 in Semester 1. |
| **CX 642 Applied Machine Learning** | AI 2 (3 cr) | Classification/regression/clustering, dimensionality reduction, deep RL, generative models; Python / scikit-learn / PyTorch. |
| **CX 652 Cloud Computing** | Systems 2 (3 cr) | Cloud-native patterns for distributing agents/APIs; replaces arch-heavy alternatives. |
| **CX 643 Generative Models** | AI 3 (3 cr) | RNNs, Transformers, LLMs, VAEs, GANs, diffusion — practical implementation, evaluation, deployment + responsible AI. |
| **CX 653 Scalable Data Analytics Systems** | Systems 3 (3 cr) | Analytics pipelines at scale; data-intensive system design — extends data/ETL strength. |
| **CX 644 Systems Deployment and Responsible Innovation** | AI 4 (3 cr) | Deploying AI systems responsibly at scale; ethics/policy embedded in engineering. |
| **CX 654 GPU Computing for Data and Cloud Applications** | Systems 4 (3 cr) | GPU/cloud optimization for data and LLM workloads; hardware-aware but not hardware-heavy (cloud/GPU usage, not chip design). |
| **CX 698 AI in Industry Speaker Series** | Industry (3 cr, Sem 1–2) | Biweekly leader sessions + reflection; interprets production challenges and pathway to deploying intelligent systems. |
| **CX 699 Capstone Project: Build your own LLM from scratch** | Capstone (3 cr, Sem 3–4) | Two-semester, project-driven: Transformer pipeline, large-scale text preprocessing, GPU/cloud optimization, fine-tuning, evaluation, deployment; portfolio artifact. |

Count: DX 601 + CX 642 + CX 643 + CX 644 (12) + CX 651 + CX 652 + CX 653 + CX 654 (12) + CX 698 (3) + CX 699 (3) = 30. All project-based.
No robotics/vision-hardware coursework in this required core — the whole sequence maps to deployable portfolio work (math → ML → GenAI → cloud/scalable data → GPU/cloud → responsible deployment → LLM capstone).

## Sequence (Standard Pathway, 4 Semesters Part-Time)

Follows the official [Standard Pathway PDF](https://www.bu.edu/cs/files/2026/08/OMCS-Standard-Pathway.pdf). Each semester = 2 parallel modules (6 units) except semesters 3–4 where capstone replaces industry series.
1. **Semester 1** — **DX 601** Mathematical Foundations + **CX 651** Foundations of Programming and Systems + **CX 698** Industry Series (first half) + **CX 500/501** bootcamp/orientation (pre-program, two weeks before Aug 28 for Fall 2026). — math + systems ramp.
2. **Semester 2** — **CX 642** Applied Machine Learning + **CX 652** Cloud Computing + **CX 698** Industry Series (second half). — ML + cloud.
3. **Semester 3** — **CX 643** Generative Models + **CX 653** Scalable Data Analytics Systems + **CX 699** Capstone (first half). — GenAI + scalable analytics → LLM pipeline begins.
4. **Semester 4** — **CX 644** Systems Deployment & Responsible Innovation + **CX 654** GPU Computing for Data and Cloud Applications + **CX 699** Capstone (second half, LLM fine-tuning/evaluation/deployment). — deployment + optimization + portfolio finish.
Extended Pathway alternative: one module per semester over 8 semesters — CX 651 → DX 601 → CX 652 → CX 642 → CX 653 → CX 643 → CX 654 → CX 644, with CX 698 spanning semesters 1–2 and CX 699 spanning 7–8. Opt-in at acceptance; may transition to standard after two consecutive semesters.
Verify term offerings each fall/spring via the listed pathway PDFs and [Curriculum Overview](https://www.bu.edu/cs/masters/program/online-csai/curriculum-overview/).

## Swaps

- No general electives — MSCSAI core is fixed. Swaps apply only to **pathway speed** (Standard ↔ Extended) or to the separate **BU-MSSwEAI** if you prefer a software-engineering-heavy route.
- **Extended Pathway** ↔ Standard — choose Extended if one-module-per-semester load better fits Manila/relocation ramp while working; both lead to identical diploma.
- If a module is full, priority is typically DX 601/CX 651 first, then CX 642/CX 652 — follow advisor guidance; all 8 core modules are required eventually, order within tracks is fixed (e.g., CX 642 before CX 643).

## Admission ([How to Apply — Online CS & AI](https://www.bu.edu/cs/masters/program/online-csai/how-to-apply/) · [BU Online](https://www.bu.edu/online/degrees-certificates/ai-programs/online-master-of-science-in-computer-science-artificial-intelligence/))

- Bachelor's degree required from a recognized institution; background expected in **computer science, engineering, mathematics, or physics** (or substantial professional equivalence). BS CpE aligns; GWA 1.55 comfortably meets standing.
- Complete **CX 500 bootcamp** before start — non-credit but expected; yields GitHub repos in Java and C.
- Materials: online application + fee, official transcripts, resume/CV, personal statement — GRE/GMAT **not required**. Two to three letters of recommendation per concentration (check portal for current count).
- International: BU has English proficiency process via Metropolitan College / Graduate Admissions — TOEFL/IELTS tracked in English test; BU's online format is fully online, does not confer F-1 on its own (consistent with OMCS/UMass online).
- Start terms: **Fall and Spring**. Fall 2026 example: orientation/bootcamp Aug 14, semester Aug 28 — apply the preceding spring (final deadline typically mid-summer; Spring entry deadline mid-fall — confirm each cycle on the How to Apply page).
- Consulting note: pre-program bootcamp + cohort model favors part-time-while-working learners; no performance-based auto-admission like CU Boulder — traditional review.

## Cost ([BU Online — CS & AI](https://www.bu.edu/online/degrees-certificates/ai-programs/online-master-of-science-in-computer-science-artificial-intelligence/) · [CS Curriculum Overview](https://www.bu.edu/cs/masters/program/online-csai/curriculum-overview/) · [Tuition & Financial Aid](https://www.bu.edu/cs/masters/program/online-csai/tuition-financial-aid-information/) · [FAQ](https://www.bu.edu/cs/masters/program/online-csai/faqs/) · [Payment Options](https://www.bu.edu/studentfinancials/your-bill/payment-options/))

- **\$25,000 total tuition, fixed-price program** for 30 units (≈ \$833/unit ≈ \$2,500 per 3-unit module × 10 + one 0-credit module at \$0 per [FAQ](https://www.bu.edu/cs/masters/program/online-csai/faqs/)). Same for all residencies; covers cohort learning, live sessions, portfolio support. Books/materials minimal to \$0 in most modules; billed only for direct university charges.
- **Billed per semester — pay-as-you-go by semester, not upfront lump sum, not fully per-course a-la-carte:** cohort-based, you pay for that semester's modules as registered; no independent single-module enrollment outside the pathway.
- **Standard Pathway (4 semesters):** 2.5 modules/semester = **\$6,250/semester × 4 = \$25,000** (2 full 3cr modules + 1.5cr half of CX 698/CX 699). Official sample per [Tuition & Financial Aid](https://www.bu.edu/cs/masters/program/online-csai/tuition-financial-aid-information/): S1 \$6,250 \| S2 \$6,250 \| S3 \$6,250 \| S4 \$6,250.
- **Extended Pathway (8 semesters, opt-in at admission):** ≈ **\$2,500/semester** (1 module/semester) + split CX 698 (sem 1–2) and CX 699 (sem 7–8); same \$25k total, lower per-semester cashflow for working learners; may switch to Standard after 2 consecutive semesters with advisor.
- **How to pay:** via `MyBU Student → Student Account → Nelnet Payment & Payment Plans`; international (Philippines) via `Flywire or Convera` ([Payment Options](https://www.bu.edu/studentfinancials/your-bill/payment-options/)); semester payment plans available via Student Accounting Services/Nelnet to split a semester over months. Federal Unsubsidized Direct Loans listed on tuition page are US-citizen/eligible non-citizen only.
- Compare: GT OMSCS ≈ \$8–10k international (low per-credit + \$212/\$531 per-term fee), UTAustin-MSAI \$10k flat, ASU-MCS \$15k flat, UMass MSCS \~\$25.6k, CUBoulder-MSAI \$15,750 — BU-BU-MSCSAI at parity with UMass and the BU-MSSwEAI sibling, buying a fully cohort-based, project-to-portfolio LLM capstone and dual-track AI+Systems design.

## Open Questions

- Recheck [Standard vs Extended Pathway PDFs](https://www.bu.edu/cs/files/2026/08/OMCS-Standard-Pathway.pdf) each cycle — live-session schedule and portfolio checkpoints may shift; confirm which Industry speakers are lined up for CX 698.
- Capstone scope: CX 699's *Build your own LLM* pipeline assumes GPU/cloud optimization — confirm quota, cloud credits, and on-prem vs cloud expectation before Semester 3.
- Cohort timing: 4-semester standard is intensive (6 units/semester × 4) while working full-time — decide at admission whether to opt into Extended (3 units/semester × 8) and reconcile with Manila relocation timeline.
- Start term: Fall vs Spring — Spring entry follows the January 2027 job-ready milestone with no collision; Fall 2026 would overlap.

## Sources

Official BU pages, retrieved August 2026: [Curriculum Overview](https://www.bu.edu/cs/masters/program/online-csai/curriculum-overview/) · [Standard Pathway PDF](https://www.bu.edu/cs/files/2026/08/OMCS-Standard-Pathway.pdf) · [Extended Pathway PDF](https://www.bu.edu/cs/files/2026/08/OMCS-Extended-Pathway-1.pdf) · [Online MS in CS & AI](https://www.bu.edu/online/degrees-certificates/ai-programs/online-master-of-science-in-computer-science-artificial-intelligence/) · [CS Master's Programs — Online CS & AI](https://www.bu.edu/cs/masters/program/online-csai/)
Related vault sources: [BU Virtual Studios — live + async cohort model](https://www.bu.edu/online/degrees-certificates/ai-programs/online-master-of-science-in-computer-science-artificial-intelligence/), [Request Information](https://www.bu.edu/cs/masters/program/online-csai/request-information/)
