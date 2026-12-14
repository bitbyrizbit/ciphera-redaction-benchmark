# Ciphera Held-Out Benchmark Evaluation Report (Evaluator v1.1)

**Evaluator Version:** `1.1.1-held-out-evaluator`  
**Run Timestamp:** 2026-10-17T13:39:07.465222Z  
**Git Commit SHA:** `N/A` (clean)  
**Python Version:** 3.11.9  

> [!IMPORTANT]
> **Safety Status on Degraded Scanned Documents:** Formally logged as **UNRESOLVED SAFETY FAILURE** until visual verification on rasterized PDFs is independently validated.

---
## 1. Overall System Performance Summary

| Evaluation Metric | Value | Reference / Notes |
| :--- | :---: | :--- |
| **Micro Precision (Conventional)** | 0.4784 | TP / (TP + FP_conventional) |
| **Micro Precision (Diagnostic Deduplicated)** | 0.4784 | Diagnostic metric ignoring duplicate detections |
| **Micro Recall** | 0.7277 | TP / (TP + FN) |
| **Micro F1 Score (Conventional)** | 0.5773 | Harmonic mean |
| **Total Unassigned Predictions (FP)** | 169 | Includes 0 overlapping duplicate predictions |
| **Exact-Span Ratio** | 1.0000 | Proportion matching exact bounds |
| **Incomplete Span Ratio** | 0.0000 | Proportion with residual characters |
| **Core Macro Precision (9 Target Classes)** | 0.6574 | Target annotated PII classes only |
| **Core Macro Recall (9 Target Classes)** | 0.6901 | Target annotated PII classes only |
| **Core Macro F1 (9 Target Classes)** | 0.6583 | Target annotated PII classes only |
| **Comprehensive Macro Precision** | 0.4226 | Averaged over 14 predicted classes |
| **Comprehensive Macro Recall** | 0.6901 | Averaged over 9 annotated classes |
| **Comprehensive Macro F1** | 0.4232 | Averaged over all 14 classes |
| **Detection Document Leak Rate** | 0.7381 | Documents with missed PII |
| **Post-Redaction Verifier Block Rate (PII)** | 0.6429 | PII documents blocked from client release |

---
## 2. Clean Document (Hard Negatives) Performance & False Rejection Rate

- **Total Clean Documents:** 8
- **Clean Documents with False Positives:** 7
- **Clean Document False-Alarm Rate:** 0.8750
- **Clean Documents Evaluated for Rejection:** 8 (Unknown: 0)
- **Clean Documents Rejected by Verifier:** 1
- **Clean Documents Accepted by Verifier:** 7
- **Clean Document False-Rejection Rate (FRR):** 0.1250 (Rejections / Known Evaluated)
- **Clean Documents with Residual Leaks:** 1 (Residual Leak Rate: 0.1250)

---
## 3. Per-Class Entity Performance Breakdown

| Entity Class | Core? | TP | Conventional FP | Dups | FN | Conventional Precision | Deduplicated Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `AADHAAR_NUMBER` | YES | 16 | 3 | 0 | 20 | 0.8421 | 0.8421 | 0.4444 | 0.5818 |
| `BANK_ACCOUNT` | YES | 18 | 7 | 0 | 9 | 0.7200 | 0.7200 | 0.6667 | 0.6923 |
| `CREDIT_CARD` | NO | 0 | 2 | 0 | 0 | 0.0000 | 0.0000 | N/A | 0.0000 |
| `DATE_OF_BIRTH` | YES | 14 | 8 | 0 | 2 | 0.6364 | 0.6364 | 0.8750 | 0.7368 |
| `DATE_TIME` | NO | 0 | 4 | 0 | 0 | 0.0000 | 0.0000 | N/A | 0.0000 |
| `EMAIL_ADDRESS` | YES | 16 | 4 | 0 | 4 | 0.8000 | 0.8000 | 0.8000 | 0.8000 |
| `GST_NUMBER` | NO | 0 | 1 | 0 | 0 | 0.0000 | 0.0000 | N/A | 0.0000 |
| `IFSC_CODE` | YES | 24 | 5 | 0 | 6 | 0.8276 | 0.8276 | 0.8000 | 0.8136 |
| `IN_VEHICLE_REG` | NO | 0 | 3 | 0 | 0 | 0.0000 | 0.0000 | N/A | 0.0000 |
| `PAN_NUMBER` | YES | 34 | 19 | 0 | 6 | 0.6415 | 0.6415 | 0.8500 | 0.7312 |
| `PASSPORT_NUMBER` | YES | 0 | 0 | 0 | 2 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |
| `PERSON` | NO | 0 | 75 | 0 | 0 | 0.0000 | 0.0000 | N/A | 0.0000 |
| `PHONE_NUMBER` | YES | 31 | 38 | 0 | 9 | 0.4493 | 0.4493 | 0.7750 | 0.5688 |
| `VOTER_ID` | YES | 2 | 0 | 0 | 0 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

---
## 4. Privacy Notice
> [!NOTE]
> All raw entity strings are sanitized to `[REDACTED_BY_EVALUATOR]` in compliance with audit safety protocols.