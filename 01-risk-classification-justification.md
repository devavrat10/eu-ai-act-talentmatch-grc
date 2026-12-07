# 01. Risk Classification Justification Memo
## PROGRESS HR Consultants — EU AI Act Classification Assessment

| Field | Value |
| :--- | :--- |
| **Organization** | PROGRESS HR Consultants (Assessed Client: TalentMatch AI) |
| **AI System Name** | TalentMatch AI Candidate Screening & Ranking Engine |
| **Author** | Devavrat Uday Yadav |
| **Regulatory Basis** | EU AI Act — Article 6 & Annex III, Section 4(a) |
| **Version** | 1.0 |

---

## 1. System Scope & Technical Profile

TalentMatch AI operates an enterprise B2B SaaS platform headquartered in **Amsterdam** serving **150+ enterprise customers** across the European Union. The system automates early- and mid-funnel recruitment workflows:

| Component | Technical Specification |
| :--- | :--- |
| **Model Architecture** | Transformer-based NLP (entity/skill extraction) + **XGBoost** scoring model |
| **Training Corpus** | 5,000,000 historical job applications paired with historical hiring decisions |
| **Extracted Features** | Skills, years of experience, educational institutions, job titles, prior employer names, and location signals |
| **System Outputs** | Job-fit score (0–100), ordered candidate ranking, highlighted interview shortlist (top 20), and individual SHAP explanations |
| **Operational Context** | Integrated into enterprise recruiter dashboards and ATS workflows across EU member states |

---

## 2. Four-Tier EU AI Act Classification Matrix

| Risk Tier | Statutory Threshold | Applicable | Determination |
| :--- | :--- | :---: | :--- |
| **Unacceptable Risk (Prohibited)** | Social scoring, manipulative techniques, or prohibited biometric categorization | [ ] | Not applicable based on documented system purpose |
| **High Risk** | Systems listed in **Annex III** posing material risks to health, safety, or fundamental rights | [x] | **CONFIRMED HIGH RISK** under Annex III, Section 4(a) |
| **Limited Risk** | Specific transparency obligations (e.g., chatbots, synthetic media) | [ ] | Subsumed by High-Risk compliance regime |
| **Minimal Risk** | Low-impact operational tools (e.g., spam filters, inventory optimization) | [ ] | Inapplicable; candidate screening directly affects livelihoods |

---

## 3. Annex III Domain Mapping

| Annex III Domain | Applicable | Regulatory Reasoning |
| :--- | :---: | :--- |
| 1. Biometric identification & categorization | [ ] | Not deployed for biometric identification |
| 2. Critical infrastructure | [ ] | Not deployed in critical infrastructure safety components |
| 3. Education & vocational training | [ ] | Corporate recruitment use case rather than academic admissions |
| **4. Employment, workers management & access to self-employment** | [x] | **Section 4(a):** Explicitly covers AI systems intended to be used for recruitment or selection of natural persons, notably analyzing and filtering job applications and evaluating candidates |
| 5. Access to essential private/public services | [ ] | Not a credit, insurance, or public benefit eligibility tool |
| 6. Law enforcement | [ ] | Commercial HR domain |
| 7. Migration, asylum & border control | [ ] | Commercial HR domain |
| 8. Administration of justice & democratic processes | [ ] | Commercial HR domain |

---

## 4. Rebuttal of "Decision-Support Exemption" Claims

Management asserts that TalentMatch AI is merely an assistive tool because human recruiters make final interview selections. Under **Article 6** and **Annex III, Section 4(a)**, this argument does not remove High-Risk status:
1. **Substantive Filtering Effect:** Generating a 0–100 score, ranking applicants, and highlighting a top-20 shortlist materially structures recruiter attention and determines who receives meaningful human review.
2. **Operational Reliance:** Empirical workflow metrics show recruiters spend an average of **45 seconds** per decision and rarely inspect candidates outside the top-20 cohort, meaning the model's ranking functions as a de facto gatekeeper.
3. **Statutory Trigger:** Annex III, Section 4(a) applies to systems *intended* for analyzing, filtering, and evaluating job applications regardless of whether a human clicks the final approval button.
