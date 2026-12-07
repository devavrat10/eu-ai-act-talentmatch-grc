# 04. Human Oversight Evaluation & Fairness Audit Protocol
## PROGRESS HR Consultants — Operational Oversight & Algorithmic Bias Assurance

| Field | Value |
| :--- | :--- |
| **Consulting Practice** | PROGRESS HR Consultants |
| **Target System** | TalentMatch AI Candidate Screening & Ranking Platform |
| **Author** | Devavrat Uday Yadav |
| **Regulatory Reference** | EU AI Act Articles 10 & 14 · ISO/IEC 27001:2022 Cl. 5.3 & A.6.1 |

---

## 1. Human Oversight Evaluation: Meaningful vs. Symbolic

### 1.1 Current Operational Baseline
* Recruiters view a ranked candidate queue with the **top 20 candidates highlighted** for interview shortlisting.
* While lower-ranked candidates remain accessible in the interface, recruiters rarely inspect beyond the top 20.
* Average decision time is **45 seconds per candidate**, with no visibility into prediction uncertainty or why lower-ranked candidates were penalized.

### 1.2 Six-Factor Oversight Effectiveness Assessment

| Oversight Factor | Rating | Operational Evidence & Consulting Finding |
| :--- | :---: | :--- |
| **1. Human reviews all outputs** | **Partial / No** | Attention concentrates heavily on the AI-highlighted top 20; lower-ranked applicants are rarely reviewed |
| **2. Human can easily override** | **Partial** | Manual overrides are technically possible, but time pressure and top-20 framing create high friction |
| **3. Human has sufficient time** | **No** | **45 seconds** per candidate is inadequate for independent verification of complex resumes |
| **4. Human sees uncertainty/confidence** | **No** | Deterministic-looking 0–100 scores and local SHAP bars omit confidence intervals and edge-case warnings |
| **5. Human trained on limitations** | **No** | Recruiters lack structured training on proxy bias, error rates, and SHAP misinterpretation risks |
| **6. Appeals process exists** | **No** | No candidate-facing feedback or secondary human review workflow exists |

**Overall Oversight Verdict:**
- [ ] Meaningful oversight
- [x] **Partially meaningful** *(Degrades into **symbolic/performative oversight** under high-volume screening unless workflow friction, UI anchoring, and training controls are remediated)*
- [ ] Symbolic only

---

## 2. Protected Characteristics & Proxy Risk Matrix

| Protected Characteristic | Indirect Inference / Proxy Vectors in Resume Data | Risk Level | Control Action |
| :--- | :--- | :---: | :--- |
| **Gender** | Career breaks/gaps, industry/role concentration, gendered organizations or awards | **High** | Audit gap penalties; test subgroup selection parity |
| **Race / Ethnicity** | Postal location, university demographics, prior employer composition, language cues | **High** | Remove/constrain geographic and institutional proxies |
| **Age** | Graduation year, cumulative years of experience, career timeline length | **High** | Cap/normalize raw tenure features; test age-band parity |
| **Disability** | Non-linear career paths, employment gaps, specialized support program references | **Medium–High** | Neutralize gap penalties; flag non-standard profiles for human review |
| **Religion** | Cultural/community affiliations, institution names, regional clustering | **Medium** | Strip non-skill organizational entities during NLP extraction |
| **Sexual Orientation** | Affinity groups, advocacy roles, urban geographic signals | **Low–Medium** | Exclude extracurricular/affinity tokens from scoring features |
| **Socioeconomic Status** | University prestige/tier, unpaid internships, secondary school type, postal code | **High** | Deprecate university/employer prestige weights in favor of verified skills |

---

## 3. Pre-Release & Ongoing Fairness Testing Protocol

Before general EU production deployment and prior to any model retraining, TalentMatch AI must execute and document the following tests:
1. **Proxy Correlation Audit:** Measure statistical correlation between model features (education, employer, location, tenure) and demographic/proxy cohorts; remove or regularize high-proxy features lacking validated predictive validity.
2. **Disparate Impact & Parity Testing:** Evaluate selection rates (top-20 inclusion), false-negative rates, and score calibration across proxy cohorts (age bands, inferred gender/regional groups, non-traditional career paths).
3. **Perturbation & Counterfactual Testing:** Verify that swapping candidate names, locations, universities, or non-relevant formatting does not materially alter job-fit scores when skills and experience remain constant.
4. **Oversight Telemetry Audit:** Track actual recruiter override rates, non-top-20 selection rates, and median review duration across enterprise tenants to confirm oversight remains active rather than symbolic.
