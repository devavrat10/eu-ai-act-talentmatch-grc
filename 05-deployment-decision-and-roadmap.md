# 05. Deployment Decision & Governance Roadmap
## PROGRESS HR Consultants — Final Assurance Determination & Monitoring Plan

| Field | Value |
| :--- | :--- |
| **Consulting Practice** | PROGRESS HR Consultants |
| **Target System** | TalentMatch AI Candidate Screening & Ranking Platform |
| **Author** | Devavrat Uday Yadav |
| **Decision Date** | December 7, 2026 |

---

## 1. Weighted Deployment Decision Matrix

*Scoring Rubric: 1 = Severe Risk / Non-Compliant, 2 = Major Gaps, 3 = Partial / Moderate, 4 = Strong / Controlled, 5 = Regulator-Ready*

| Evaluation Pillar | Assessment Summary | Weight | Score (1–5) | Weighted Score |
| :--- | :--- | :---: | :---: | :---: |
| **Technical Compliance (Art. 11–12, 15)** | Core ML pipeline built, but lacks immutable logging, Annex IV docs, and adversarial hardening | 20% | 2.5 | 0.50 |
| **Fundamental Rights Protection** | High proxy discrimination and lack of candidate appeal create severe Art. 21 & 47 exposure | 25% | 2.0 | 0.50 |
| **Human Oversight Effectiveness (Art. 14)** | 45s review window and top-20 anchoring create acute automation bias | 25% | 2.0 | 0.50 |
| **Bias & Data Governance (Art. 10)** | Name/photo redaction is insufficient; 5M historical records carry unmitigated proxy skew | 20% | 2.0 | 0.40 |
| **Business Benefit** | High operational efficiency and candidate triage scale across 150+ EU enterprise clients | 10% | 4.0 | 0.40 |
| **TOTAL SCORE** | **Conditional Remediation Required Prior to General EU Production Rollout** | **100%** | — | **2.30 / 5.00** |

---

## 2. Formal Assurance Recommendation

**Selected Decision:**
- [ ] APPROVE for deployment
- [x] **APPROVE with conditions** *(Conditional Gate: Release restricted until Mandatory Conditions 1–3 below are verified; **DO NOT APPROVE** for unmitigated production use)*
- [ ] DO NOT APPROVE until remediated
- [ ] PROHIBIT

---

## 3. Mandatory Pre-Deployment Conditions (Release Gates)

1. **Gate 1 — Bias & Proxy Remediation (Art. 9 & Art. 10):**
   * Complete a documented proxy-feature and disparate-impact audit across the 5M training dataset and XGBoost feature set.
   * Remove or constrain unjustifiable proxy features (institution prestige, location signals, raw tenure/gap penalties) and pass pre-release counterfactual and subgroup parity thresholds.
2. **Gate 2 — Meaningful Human Oversight & Candidate Recourse (Art. 13, Art. 14 & Charter Art. 47):**
   * Redesign the recruiter dashboard to display model confidence/uncertainty, surface qualified non-top-20 candidates, and require one-click override reason codes.
   * Deliver mandatory deployer/recruiter training on model limitations and deploy a documented candidate review/appeal mechanism.
3. **Gate 3 — Immutable Logging, Technical File & ISO/IEC 27001 Alignment (Art. 11, Art. 12, Art. 15 & ISO 27001):**
   * Enable automated, tamper-evident logging of all scoring, ranking, model-version, and override events (ISO 27001 A.8.15).
   * Complete the Annex IV Technical Documentation file (ISO 27001 Cl. 7.5), implement tenant-level circuit breakers ("Pause AI Ranking"), and verify adversarial NLP hardening and tenant isolation.

---

## 4. Post-Deployment Governance & Monitoring Cadence

| Cadence | Governance & Technical Activities | Owner | ISO/IEC 27001 & AI Act Link |
| :--- | :--- | :--- | :--- |
| **Continuous / Real-Time** | Automated logging of inference, scores, ranks, and recruiter overrides; anomaly/adversarial input alerting | Platform Engineering & SecOps | EU AI Act Art. 12, 15 · ISO 27001 A.8.15, A.8.16 |
| **Monthly** | Review oversight telemetry (review time distribution, top-20 reliance, override rates) and data/score drift | AI Product & GRC Lead | EU AI Act Art. 9, 14 · ISO 27001 Cl. 9.1 |
| **Quarterly & Per Release** | Full fairness/disparate-impact re-audit, fundamental rights review, technical doc update, and ISMS audit | PROGRESS HR Consultants / AI Ethics & Legal | EU AI Act Art. 9–11 · ISO 27001 Cl. 9.2, 9.3 |
| **Ad-Hoc / Incident** | Immediate circuit-breaker suspension and regulatory/client escalation upon bias spike or security incident | Incident Commander & DPO | EU AI Act Art. 73 · ISO 27001 A.5.24–A.5.26 |

---

## 5. Governance Sign-Off Block

| Role | Name | Date | Status |
| :--- | :--- | :--- | :--- |
| **Lead Consultant / Author** | Devavrat Uday Yadav | December 7, 2026 | *Submitted — PROGRESS HR Consultants* |
| **AI Ethics Lead** | | | `[Pending Gate Verification]` |
| **Legal / Compliance** | | | `[Pending Gate Verification]` |
| **Technical Lead** | | | `[Pending Gate Verification]` |
| **Business Owner** | | | `[Pending Gate Verification]` |
