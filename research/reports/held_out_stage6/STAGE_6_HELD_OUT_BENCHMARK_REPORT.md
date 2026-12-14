# Ciphera Held-Out Benchmark Evaluation Report

**Run Timestamp:** 2026-10-13T15:34:05.118287Z  
**Git Commit SHA:** `f77567d3d7b5106895305f64a1aee6aeed635692` (dirty)  
**Python Version:** 3.11.9  
**Pipeline Variant:** Production V3.6  

---
## 1. Overall System Performance Summary

| Evaluation Level | Metric | Value | Reference / Target |
| :--- | :--- | :--- | :--- |
| **Entity Micro** | Precision | 0.3522 | Target > 0.85 |
| **Entity Micro** | Recall | 0.6995 | Target > 0.90 |
| **Entity Micro** | F1 Score | 0.4686 | Target > 0.85 |
| **Entity Micro** | Exact-Span Ratio | 1.0000 | Proportion matching exact bounds |
| **Entity Micro** | Incomplete Span Ratio | 0.0000 | Proportion leaving residual chars |
| **Entity Macro** | Macro Precision | 0.2818 | Unweighted class average |
| **Entity Macro** | Macro Recall | 0.6715 | Unweighted class average |
| **Entity Macro** | Macro F1 | 0.2653 | Unweighted class average |
| **Privacy Outcome** | Detection Document Leak Rate | 0.7619 | Target = 0.0000 |
| **Privacy Outcome** | Artifact Residual Leak Rate | 0.7381 | Target = 0.0000 |

---
## 2. Clean Document (Hard Negatives) Performance

- **Total Clean Documents Evaluated:** 8
- **Clean Docs with False Alarms:** 7
- **Total False Positives in Clean Docs:** 15
- **Clean Document False-Alarm Rate:** 0.8750

---
## 3. Per-Class Entity Breakdown

| Entity Class | TP | FP | FN | Exact TP | Incomplete TP | Precision | Recall | F1 Score | Exact Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `AADHAAR_NUMBER` | 14 | 3 | 22 | 14 | 0 | 0.8235 | 0.3889 | 0.5283 | 1.0000 |
| `BANK_ACCOUNT` | 17 | 6 | 10 | 17 | 0 | 0.7391 | 0.6296 | 0.6800 | 1.0000 |
| `CREDIT_CARD` | 0 | 2 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `DATE_OF_BIRTH` | 14 | 8 | 2 | 14 | 0 | 0.6364 | 0.8750 | 0.7368 | 1.0000 |
| `DATE_TIME` | 0 | 4 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `EMAIL_ADDRESS` | 16 | 4 | 4 | 16 | 0 | 0.8000 | 0.8000 | 0.8000 | 1.0000 |
| `GST_NUMBER` | 0 | 1 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `IFSC_CODE` | 24 | 5 | 6 | 24 | 0 | 0.8276 | 0.8000 | 0.8136 | 1.0000 |
| `INFERRED_AADHAAR_NUMBER` | 0 | 1 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_BANK_ACCOUNT` | 0 | 2 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_DATE_OF_BIRTH` | 0 | 7 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_IFSC_CODE` | 0 | 3 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_IN_VEHICLE_REG` | 0 | 1 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_PAN_NUMBER` | 0 | 19 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_PERSON` | 0 | 63 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `INFERRED_PHONE_NUMBER` | 0 | 22 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `IN_VEHICLE_REG` | 0 | 3 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `PAN_NUMBER` | 34 | 18 | 6 | 34 | 0 | 0.6538 | 0.8500 | 0.7391 | 1.0000 |
| `PASSPORT_NUMBER` | 0 | 0 | 2 | 0 | 0 | N/A | 0.0000 | 0.0000 | N/A |
| `PERSON` | 0 | 66 | 0 | 0 | 0 | 0.0000 | N/A | 0.0000 | N/A |
| `PHONE_NUMBER` | 28 | 36 | 12 | 28 | 0 | 0.4375 | 0.7000 | 0.5385 | 1.0000 |
| `VOTER_ID` | 2 | 0 | 0 | 2 | 0 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

---
## 4. Privacy Notice & Sanitization Guarantee
> [!NOTE]
> All raw entity values and surrounding text strings in this report are scrubbed and replaced with `[REDACTED_BY_EVALUATOR]`. Diagnostic logs refer strictly to entity types, offsets, and failure taxonomy codes to prevent evaluation artifacts from leaking sensitive identifiers.
