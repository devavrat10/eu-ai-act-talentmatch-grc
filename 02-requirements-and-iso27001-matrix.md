# 02. High-Risk Requirements Analysis (Articles 9–15) & ISO/IEC 27001:2022 Mapping
## PROGRESS HR Consultants — Statutory Gap Assessment & Control Matrix

| Field | Value |
| :--- | :--- |
| **Consulting Practice** | PROGRESS HR Consultants |
| **Target System** | TalentMatch AI Candidate Screening & Ranking Platform |
| **Author** | Devavrat Uday Yadav |
| **Standards Baseline** | EU AI Act (Articles 9–15) · ISO/IEC 27001:2022 |

---

## 1. Integrated EU AI Act & ISO/IEC 27001:2022 Control Crosswalk

| EU AI Act Article | Core Statutory Obligation | ISO/IEC 27001:2022 Alignment | Control Objective |
| :--- | :--- | :--- | :--- |
| **Art. 9 — Risk Management** | Continuous lifecycle risk identification, estimation, mitigation, and residual risk evaluation | **Cl. 6.1.2–6.1.3**, **Cl. 8.2–8.3**, **A.5.7** | Embed algorithmic and fundamental-rights risk into the enterprise ISMS risk register |
| **Art. 10 — Data Governance** | Training/validation/test dataset quality, representativeness, provenance, and bias examination | **A.5.10**, **A.8.10**, **A.8.12** | Govern the 5M historical application dataset for data quality, privacy, and proxy bias |
| **Art. 11 — Technical Documentation** | Comprehensive pre-market system documentation demonstrating conformity | **Cl. 7.5**, **A.5.37**, **A.8.25** | Maintain version-controlled architecture, feature schemas, and validation records |
| **Art. 12 — Record-Keeping** | Automatic event logging across system lifetime for traceability | **A.8.15**, **A.8.16**, **A.5.28** | Capture tamper-evident scoring, ranking, model-version, and recruiter override logs |
| **Art. 13 — Transparency** | Clear instructions for use enabling deployers to interpret outputs and manage risks | **A.5.1**, **A.5.23** | Provide deployers with documented capabilities, subgroup metrics, and usage boundaries |
| **Art. 14 — Human Oversight** | Interface and organizational controls preventing automation bias and enabling intervention/halt | **Cl. 5.3**, **A.6.1**, **A.6.3** | Ensure recruiters can interpret uncertainty, override rankings easily, and pause AI scoring |
| **Art. 15 — Accuracy, Robustness & Cyber** | Appropriate accuracy, resilience against errors/drift/adversarial inputs, and security | **A.8.20–A.8.28**, **A.5.24–A.5.26** | Harden NLP/XGBoost pipelines against manipulation, poisoning, and tenant data leakage |

---

## 2. Detailed Article-by-Article Gap & Remediation Tables

### 2.1 Article 9: Risk Management System
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Identification of known/foreseeable risks** | Informal awareness of bias and 78% recruiter agreement | Proxy discrimination, historical label bias, and automation bias are not cataloged in a formal risk register | Establish an AI Risk Register governed under ISO/IEC 27001 Cl. 6.1.2 & A.5.7 |
| **Estimation and evaluation of risks** | Ad-hoc qualitative review | No standardized likelihood/severity scoring methodology for candidate harm | Implement a 5x5 AI Risk Matrix evaluating severity, scale (150+ clients), and reversibility |
| **Risk elimination or reduction measures** | Stripping candidate names and photos | Name/photo redaction leaves strong proxies (universities, employers, location, career gaps) active | Execute proxy feature pruning/re-weighting and enforce UI anti-automation-bias controls |
| **Residual risk assessment** | Undocumented | Residual risk is not quantified or formally accepted prior to client onboarding | Require formal sign-off on residual risk thresholds before production release |
| **Testing and monitoring** | Baseline human-agreement check | Lacks pre-release fairness stress testing and ongoing post-market drift monitoring | Enforce pre-release fairness/robustness gates and monthly drift telemetry reviews |

### 2.2 Article 10: Data and Data Governance
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Data quality criteria** | 5M historical applications ingested | Missing quantitative SLAs for completeness, noise, and EU labor-market representativeness | Define data quality thresholds (completeness, schema validity, regional balance) |
| **Bias examination** | Assumed unbiased after PII redaction | No statistical disparate-impact or proxy-correlation audit on training data or outputs | Run pre- and post-training fairness audits across proxy cohorts |
| **Training/validation/testing datasets** | Historical hire outcomes used | Risk of temporal drift and encoding legacy human hiring bias into ground-truth labels | Segregate holdout validation sets and audit historical hire outcomes for selection skew |
| **Data provenance documentation** | High-level summary only | Incomplete lineage of source ATS feeds, lawful basis, transformations, and retention | Document full data lineage and retention controls aligned with ISO/IEC 27001 A.8.10 & A.8.12 |

### 2.3 Article 11: Technical Documentation
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **General description** | Overview of NLP + XGBoost pipeline & 0–100 score | Lacks regulator-ready Annex IV system specification | Publish structured System Architecture & Intended Purpose File (ISO Cl. 7.5) |
| **Design specifications** | Model family and SHAP availability noted | Missing feature engineering definitions, threshold rules, and UI ranking logic | Document feature dictionaries, hyperparameters, scoring math, and SHAP rules |
| **Development process** | Core ML stack identified | Missing reproducible build logs, experiment tracking, and release sign-offs | Enforce version-controlled ML pipelines under ISO/IEC 27001 A.8.25 & A.8.32 |
| **Monitoring and functioning** | 78% agreement metric reported | Agreement with humans does not measure fairness or subgroup error rates | Define disaggregated accuracy/fairness KPIs and live monitoring runbooks |
| **Risk management documentation** | Fragmented across teams | No unified technical compliance file linking Art. 9 risks to Art. 10–15 evidence | Maintain a consolidated EU AI Act Technical File mapped to ISO 27001 controls |

### 2.4 Article 12: Record-Keeping
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Automatic logging** | Partial application and SHAP telemetry | Incomplete capture of inference inputs, model version, shortlist rank, and recruiter actions | Implement automated structured logging for every scoring, ranking, and override event |
| **Traceability of operations** | Limited audit trail | Cannot reliably reconstruct historical model state for a disputed candidate decision | Attach immutable correlation IDs, model/data version hashes, and tenant IDs to all events |
| **Log retention** | Undefined retention policy | Missing retention schedule aligned with regulatory inspection and candidate appeal windows | Configure tamper-evident log storage and retention aligned with ISO 27001 A.8.15 & A.5.28 |

### 2.5 Article 13: Transparency and Information
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Instructions for use** | Product messaging emphasizes assistance | Lacks formal deployer manual detailing assumptions, limitations, and misuse boundaries | Issue formal Deployer Instructions for Use covering configuration, limits, and safe operation |
| **Capabilities and limitations** | High-level feature overview | Incomplete disclosure of blind spots (non-linear careers, career breaks, niche roles) | Document known model limitations, failure modes, and out-of-scope scenarios |
| **Performance metrics** | Single aggregate metric (78% agreement) | No subgroup performance, false-negative rates, or confidence calibration metrics | Publish disaggregated validation metrics and methodology in deployer documentation |
| **Human oversight measures** | Top-20 shortlist dashboard | Does not instruct deployers on review standards, override workflows, or automation bias | Provide mandatory deployer guidance on review depth, override logging, and escalation |

### 2.6 Article 14: Human Oversight
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Human oversight interface** | Ranked list with top-20 highlight and SHAP | Top-20 anchoring and ~45s decision pace foster acute automation bias | Redesign UI to reduce top-20 tunnel vision, display uncertainty, and prompt active review |
| **Ability to understand system** | SHAP feature attributions displayed | Recruiters lack training on statistical limits and proxy behavior behind SHAP values | Deliver mandatory recruiter training on model limitations and SHAP interpretation |
| **Ability to interpret output** | 0–100 score + rank shown | Absence of prediction confidence intervals or cohort context | Surface confidence/uncertainty bands and score calibration guidance in the UI |
| **Ability to override/intervene** | Non-top-20 profiles accessible | High workflow friction and time pressure discourage overriding AI shortlists | Add one-click shortlist override with structured reason codes |
| **Ability to stop system** | No documented tenant circuit breaker | Inability to rapidly suspend automated ranking for a role or client tenant | Implement tenant- and global-level "Pause AI Ranking" circuit-breaker controls |

### 2.7 Article 15: Accuracy, Robustness, Cybersecurity
| Requirement | Current State | Gap | Remediation |
| :--- | :--- | :--- | :--- |
| **Appropriate accuracy level** | 78% agreement with human recruiters | Human agreement is not objective job performance and hides cohort disparities | Establish task-specific precision/recall/fairness thresholds across candidate cohorts |
| **Robustness against errors** | Unquantified resilience to CV noise | Formatting anomalies, OCR errors, or labor-market drift can distort scores | Execute perturbation, noise, and drift stress tests prior to every release |
| **Cybersecurity measures** | Standard SaaS cloud controls | Lacks AI-specific threat modeling and strict tenant isolation verification | Align security controls with ISO/IEC 27001 A.8.20–A.8.28 and A.5.24–A.5.26 |
| **Protection against manipulation** | Not tested | Vulnerable to resume keyword stuffing, hidden text injection, or model extraction | Harden NLP parser against adversarial text, rate-limit APIs, and alert on anomalous scores |
