# Governance & Technical Pipeline Diagrams
## PROGRESS HR Consultants — Visual Architecture Artifacts

### 1. TalentMatch AI End-to-End Processing & Oversight Pipeline (Mermaid)

```mermaid
flowchart TD
    A[Job Descriptions] --> D[Stage 1: Ingestion & Name/Photo Redaction]
    B[Candidate Resumes] --> D
    C[5M Historical Hire Records] --> E[Offline Model Training & Calibration]
    D --> F[Stage 2: Transformer NLP Skill & Entity Extraction]
    E --> G[Stage 3: XGBoost Job-Fit Scoring 0-100 + SHAP]
    F --> G
    G --> H[Stage 4: Ranking Engine & Top-20 Shortlist Highlight]
    H --> I[Stage 5: Recruiter Dashboard ~45s Avg Review]
    I --> J{Human Oversight Gate}
    J -->|Shortlisted| K[Interview Invitation]
    J -->|Filtered Out| L[Candidate Appeal & Review Workflow]
    G -.-> M[(Art. 12 / ISO 27001 A.8.15 Immutable Audit Log)]
    I -.-> M
```

---

### 2. EU AI Act & ISO/IEC 27001:2022 Assurance Gate Flow (Mermaid)

```mermaid
flowchart LR
    S[AI Use Case Intake] --> C{Annex III High-Risk?}
    C -->|Yes: Sec 4a Employment| G1[Gate 1: Art. 10 Proxy & Fairness Audit]
    G1 --> G2[Gate 2: Art. 14 Oversight & Recourse Controls]
    G2 --> G3[Gate 3: Art. 11-12 Docs, Logging & ISO 27001]
    G3 --> D{All Gates Verified?}
    D -->|Yes| P[Conditional Production Deployment + Monthly/Quarterly Monitoring]
    D -->|No| H[HOLD: Do Not Deploy Until Remediated]
```
