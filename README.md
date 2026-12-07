# EU AI Act & ISO/IEC 27001 High-Risk AI Governance Assessment
## PROGRESS HR Consultants — TalentMatch AI Candidate Screening & Ranking Platform

| Document Control Field | Specification |
| :--- | :--- |
| **Consulting Practice** | PROGRESS HR Consultants — AI Governance, Risk & Compliance (GRC) Advisory |
| **Client / Target System** | TalentMatch AI — AI-Powered Candidate Screening & Ranking SaaS (Amsterdam HQ; 150+ EU Enterprise Clients) |
| **Author / Lead Consultant** | Devavrat Uday Yadav |
| **Regulatory & Standards Scope** | EU AI Act (High-Risk / Annex III, Section 4(a); Articles 6, 9–15) · EU Charter of Fundamental Rights · ISO/IEC 27001:2022 |
| **Engagement Status** | Regulator-Ready Pre-Deployment Assurance & Remediation Blueprint (v1.0) |

---

## Executive Summary

TalentMatch AI's candidate screening and ranking platform—which ingests job descriptions, resumes, and 5 million historical hiring records to generate job-fit scores (0–100), candidate rankings, and interview shortlists—is classified as **HIGH RISK** under **Article 6** and **Annex III, Section 4(a)** of the EU AI Act. While executive leadership contends that human recruiters retain final decision authority and that removing names and photographs removes bias, operational telemetry indicates a **45-second average review window**, a **top-20 shortlist bias**, **no candidate appeal mechanism**, and **proxy discrimination vectors** embedded in education history, employer lineage, location data, and historical hiring outcomes. Coupled with gaps in ISO/IEC 27001-aligned logging, change management, and bias verification, current human oversight operates closer to **symbolic/performative oversight** than meaningful regulatory control.

**Deployment Recommendation:**
- [ ] APPROVE for deployment
- [x] **APPROVE with conditions** *(Conditional Gate: Pre-production remediation of high-severity bias, logging, and oversight controls required prior to general EU production rollout; **DO NOT APPROVE** for unrestricted deployment in current state)*
- [ ] DO NOT APPROVE until remediated
- [ ] PROHIBIT (fundamental rights concerns)

---

## Repository Structure

```text
eu-ai-act-talentmatch-grc/
├── README.md                                  # Executive overview, architecture & governance summary
├── docs/
│   ├── 01-risk-classification-justification.md  # Art. 6 & Annex III Section 4(a) determination
│   ├── 02-requirements-and-iso27001-matrix.md   # Art. 9-15 gap analysis & ISO/IEC 27001 mapping
│   ├── 03-fundamental-rights-impact-assmt.md  # EU Charter rights, proxy risks & mitigations
│   ├── 04-human-oversight-and-bias-audit.md   # Oversight evaluation & fairness testing plan
│   └── 05-deployment-decision-and-roadmap.md  # Conditional approval gates & monitoring cadence
├── templates/
│   └── ai-assessment-template.md              # Reusable high-risk AI assessment template
└── diagrams/
    └── governance-and-pipeline-flows.md       # ASCII & Mermaid architecture & decision diagrams
```

---

## Dual-Framework Governance Architecture (EU AI Act + ISO/IEC 27001:2022)

At **PROGRESS HR Consultants**, EU AI Act obligations are anchored onto an **ISO/IEC 27001:2022 Information Security Management System (ISMS)** so risk treatment, access governance, immutable audit logging, and continual improvement operate as one auditable management system.

```text
+--------------------------------------------------------------------------------------------------+
|                        PROGRESS HR CONSULTANTS: DUAL-FRAMEWORK GOVERNANCE MODEL                  |
+--------------------------------------------------------------------------------------------------+
|                                                                                                  |
|   +--------------------------------------------+     +-----------------------------------------+ |
|   |        EU AI ACT (HIGH-RISK / ART. 9-15)     |     |      ISO/IEC 27001:2022 ISMS ALIGNMENT  | |
|   +--------------------------------------------+     +-----------------------------------------+ |
|   | Art. 9  : Continuous Risk Management       | <---> | Cl. 6.1 / 8.2 / 8.3 : Risk Assmt & Trmt | |
|   | Art. 10 : Data Governance & Bias Controls  | <---> | A.5.7 / A.8.10 / A.8.12 : Info & Data   | |
|   | Art. 11 : Technical Documentation          | <---> | Cl. 7.5 / A.5.1 / A.8.25 : Doc & SDLC   | |
|   | Art. 12 : Automatic Event Logging          | <---> | A.8.15 / A.8.16 : Logging & Monitoring  | |
|   | Art. 13 : Deployer Transparency            | <---> | A.5.1 / A.5.23 : Policies & Cloud/SaaS  | |
|   | Art. 14 : Meaningful Human Oversight       | <---> | Cl. 5.3 / A.5.2 / A.6.1 : Roles & Comps | |
|   | Art. 15 : Accuracy, Robustness & Cybersec  | <---> | A.8.20-A.8.28 : Net, App & Secure Eng   | |
|   +--------------------------------------------+     +-----------------------------------------+ |
|                                      |                                 |                         |
|                                      +----------------+----------------+                         |
|                                                       |                                          |
|                                                       v                                          |
|                   +-----------------------------------------------------------------------+      |
|                   |         PROGRESS HR CONSULTANTS ASSURANCE GATE (DEPLOY / HOLD)        |      |
|                   +-----------------------------------------------------------------------+      |
+--------------------------------------------------------------------------------------------------+
```

---

## Summary of Findings & Conditional Gates

1. **High-Risk Classification (Art. 6 & Annex III, Section 4(a)):** Candidate scoring, ranking, and shortlisting directly govern recruitment selection across 150+ EU enterprise deployers. See `docs/01-risk-classification-justification.md`.
2. **Statutory & ISMS Control Gaps (Art. 9–15 & ISO/IEC 27001):** Name/photo redaction does not satisfy Art. 10 bias governance; logging (Art. 12 / A.8.15) and technical files (Art. 11 / Cl. 7.5) require formalization. See `docs/02-requirements-and-iso27001-matrix.md`.
3. **Fundamental Rights Exposure (EU Charter):** High severity impacts identified on **Art. 21 (Non-discrimination)**, **Art. 15 (Right to work)**, and **Art. 47 (Effective remedy)**. See `docs/03-fundamental-rights-impact-assmt.md`.
4. **Human Oversight & Proxy Bias:** A 45-second decision pace and top-20 visual framing create acute automation bias; education, employer, and location features act as protected-attribute proxies. See `docs/04-human-oversight-and-bias-audit.md`.
5. **Conditional Approval Roadmap:** Deployment is gated on three mandatory pre-production controls and a continuous/monthly/quarterly governance cadence. See `docs/05-deployment-decision-and-roadmap.md`.
