# 03. Fundamental Rights Impact Assessment (EU Charter)
## PROGRESS HR Consultants — Rights-Based Harm & Proportionality Analysis

| Field | Value |
| :--- | :--- |
| **Consulting Practice** | PROGRESS HR Consultants |
| **Target System** | TalentMatch AI Candidate Screening & Ranking Platform |
| **Author** | Devavrat Uday Yadav |
| **Legal Framework** | Charter of Fundamental Rights of the European Union · EU AI Act |

---

## 1. Charter Rights Impact Matrix

| EU Charter Right | Mechanism of Potential Harm | Severity | Required Mitigation Controls |
| :--- | :--- | :---: | :--- |
| **Art. 1 — Human Dignity** | Reducing complex human career histories to a single 0–100 score and automated rank without contextual consideration | **Medium** | Prohibit purely automated rejections; require holistic recruiter review for borderline profiles |
| **Art. 8 — Protection of Personal Data** | Large-scale ingestion and profiling across resumes and 5M historical records without granular transparency to applicants | **Medium** | Enforce GDPR transparency notices, data minimization, purpose limitation, and retention limits |
| **Art. 15 — Freedom to Choose an Occupation & Right to Work** | Qualified candidates systematically excluded from interview shortlists due to model errors, parsing noise, or rigid feature weights | **High** | Calibrate thresholds to minimize false negatives and require structured review outside the top 20 |
| **Art. 21 — Non-Discrimination** | Indirect/proxy discrimination via university prestige, employer lineage, location, and career gaps despite name/photo removal | **High** | Audit proxy correlations, remove/constrain discriminatory proxies, and enforce fairness gates |
| **Art. 47 — Right to an Effective Remedy** | Rejected or deprioritized candidates receive no explanation and have no mechanism to request human reconsideration | **High** | Establish a formal candidate appeal/review workflow backed by Art. 12 immutable decision logs |

---

## 2. Deep-Dive Analysis: Proxy Discrimination & Historical Bias

TalentMatch AI claims its model is unbiased because **names and photographs are stripped** and because it achieves **78% agreement with human recruiters**. From a GRC and statistical standpoint, both claims are flawed:

1. **Why Name/Photo Redaction Fails:** Machine learning models trained on rich text and structured career histories reconstruct protected attributes through correlated proxies:
   * *Educational Institutions & Degrees:* Signal socioeconomic status, nationality, and regional demographics.
   * *Prior Employers & Job Titles:* Reflect historical industry gender and ethnic skews.
   * *Employment Gaps & Tenure:* Penalize caregivers (disproportionately women) and individuals with medical or disability-related absences.
   * *Location & Language Signals:* Correlate with national origin and socioeconomic background.
2. **The Fallacy of 78% Human Agreement:** Training XGBoost on **5 million historical applications and hire outcomes** optimizes the model to replicate past recruiter decisions. If historical hiring favored specific universities, employers, or demographics, a 78% agreement rate codifies and scales historical discrimination across 150+ EU enterprises rather than validating objective job merit.

---

## 3. Proportionality & Affected Population Assessment

* **Scale of Impact:** Deployment across **150+ EU enterprise clients** affects hundreds of thousands of job seekers annually across diverse labor markets.
* **Reversibility of Harm:** Missing an interview shortlist due to an opaque ranking score causes immediate, often irreversible loss of employment opportunity.
* **Proportionality Conclusion:** Efficiency gains for corporate recruiting teams do not justify deploying an uncalibrated scoring model without proxy-bias mitigation, meaningful human review, and candidate recourse.
