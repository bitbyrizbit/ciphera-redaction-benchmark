# Ciphera Redaction Benchmark

Reproducible evaluation suite, 50-document held-out Indian and bilingual PII corpus, Microsoft Presidio external baseline runner, CPU vs. GPU runtime profiler (against LayoutLMv3), ablation harnesses, and synthetic document generators accompanying the **Ciphera** research manuscript.

Main platform repository: [Sibtain-Nayani/Ciphera](https://github.com/Sibtain-Nayani/Ciphera)

---

## 1. Benchmark Corpus and Evaluation Protocol

### Sealed Held-Out Corpus (`1.0.0-held-out-sealed`)

- **Size**: `50` documents (`51` total pages), `213` ground-truth annotated PII entities across `9` core target classes (`AADHAAR_NUMBER`, `PAN_NUMBER`, `IFSC_CODE`, `BANK_ACCOUNT`, `PASSPORT_NUMBER`, `PHONE_NUMBER`, `EMAIL_ADDRESS`, `DATE_OF_BIRTH`, plus structured/contextual identifiers).
- **Stratification**: `32` **Tier A** documents (native digital PDFs, bilingual English + Devanagari records, and hard-negative clean documents) and `18` **Tier B** documents (realistic mock KYC packets and public government/tax form templates).
- **Clean Hard Negatives**: `8` clean documents containing benign numbers, invoice totals, dates, and form codes to measure Clean-Document False-Alarm Rate and Verifier False-Rejection Rate (FRR).

### Deterministic Matching & Scoring (`Evaluator v1.1`)

All systems are scored identically using `research/held_out_benchmark/evaluation/v1_1/eval_held_out_v1_1.py`:
- **Kuhn-Munkres Bipartite Matching**: Optimal 1-to-1 assignment between ground-truth spans and predicted spans (`matching_v1_1.py`).
- **Span Integrity**: Tracks **Exact-Span Ratio** (exact character boundary match) vs. **Incomplete-Span Ratio** (partial matches leaving residual PII characters exposed).
- **Privacy Outcome Metrics**: Tracks **Detection Document Leak Rate** (documents with >= 1 missed PII entity) and **Post-Redaction Verifier Block Rate** (PII-bearing documents intercepted by the fail-closed verifier).

---

## 2. Evaluated Systems and Pipeline Stages

To isolate the impact of each architectural contribution, three configurations are evaluated on the exact same 50-document corpus:

1. **External Baseline (`Presidio + PyMuPDF`)**: Unmodified Microsoft Presidio (`presidio-analyzer` with `en_core_web_lg`) over standard `PyMuPDF` `page.get_text("text")` extraction, mapped canonically to Ciphera's held-out annotation classes (`run_presidio_baseline.py`).
2. **Ciphera Stage 6 (Pre-Hardening Ensemble)**: Initial four-stage detection ensemble (Regex + Verhoeff-D5/PAN/GSTIN/IFSC checksums, Presidio NLP, `en_core_web_lg` NER, weighted voting consensus, and Type-Lock at `>= 0.80`) prior to spatial, contextual, and fail-closed hardening (`run_stage6_benchmark.py`).
3. **Ciphera Stage 9 (Full Production Pipeline)**: Adds geometric span defragmentation (`theta_x = 0.35`, `theta_y = 0.15`), `ColumnarInferenceEngine` for multi-column tables, `FuzzyOCRChecksumValidator` for OCR typo recovery, `ContextualMLClassifier` false-positive filtering, `PyMuPDF` content-stream excision, 4-layer residual verification (`L1` to `L4`), and fail-closed `REVIEW_REQUIRED` quarantine on raster/scanned PDFs (`run_stage9_benchmark.py`).

---

## 3. Held-Out Accuracy & Baseline Comparison

Results from `PRESIDIO_BASELINE_REPORT.md`, `STAGE_6_HELD_OUT_BENCHMARK_REPORT.md`, and `STAGE_9_HELD_OUT_BENCHMARK_REPORT.md`:

| System / Stage | Micro Precision | Micro Recall | Micro F1 | Core Macro F1 (9 Classes) | Exact-Span Ratio | Incomplete-Span Ratio |
|---|---:|---:|---:|---:|---:|---:|
| **Microsoft Presidio + PyMuPDF** | 0.2585 | 0.5681 | 0.3554 | 0.3468 | 1.0000 | 0.0000 |
| **Ciphera Stage 6 (Pre-Hardening)** | 0.3522 | 0.6995 | 0.4686 | N/A | 1.0000 | 0.0000 |
| **Ciphera Stage 9 (Full Pipeline)** | **0.4784** | **0.7277** | **0.5773** | **0.6583** | **1.0000** | **0.0000** |

### Why Standalone Presidio Breaks on Indian Documents

- **Aadhaar (`AADHAAR_NUMBER`)**: Standalone Presidio scored `0.0000` F1 (`0` TP, `36` FN) on the held-out set, whereas Ciphera Stage 6 reached `0.5283` F1 via Verhoeff-D5 checksum validation and OCR recovery.
- **IFSC (`IFSC_CODE`)**: Standalone Presidio scored `0.0000` F1 (`0` TP, `30` FN), whereas Ciphera Stage 6 reached `0.8136` F1.
- **PAN (`PAN_NUMBER`)**: Standalone Presidio produced `101` false positives (`0.2519` precision, `0.3886` F1), showing why structural regex gating and Type-Lock are required to prevent false alarms and context reclassification.

---

## 4. Runtime Benchmark: Ciphera (CPU) vs. LayoutLMv3 (CPU & GPU)

Steady-state latency measured across all `50` documents (`51` pages) on a `12`-core CPU and `NVIDIA GeForce RTX 4060 Laptop GPU` (`CUDA 13.2`, `timing_benchmark_cpu_gpu.json`):

| Pipeline (Device) | Extraction (ms/page) | NER (ms/page) | Redaction (ms/page) | Verification (ms/page) | Total (ms/page) | Total (ms/doc) |
|---|---:|---:|---:|---:|---:|---:|
| **Ciphera (CPU)** | **1.79** | **21.06** | **4.15** | 516.03 | **543.33** | **543.33** |
| **LayoutLMv3 (GPU, RTX 4060)** | 19.95 | 83.28 | 4.15 | 524.04 | 633.04 | 635.27 |
| **LayoutLMv3 (CPU)** | 22.48 | 579.56 | 4.56 | 465.29 | 1080.41 | 1081.85 |

- **27.5x faster NER on CPU**: Ciphera's CPU NER (`21.06 ms/page`) is `27.5x` faster than LayoutLMv3 on CPU (`579.56 ms/page`) and `3.95x` faster than LayoutLMv3 on an RTX 4060 GPU (`83.28 ms/page`), enabling air-gapped CPU-only hospital and enterprise deployments without GPU hardware.

---

## 5. Evaluation Architecture & Ablation Studies

```mermaid
flowchart TD
    A["50-Doc Held-Out Corpus (32 Tier A + 18 Tier B, 213 Entities)"] --> B["Corpus Integrity Check (validate_corpus.py)"]
    B --> C["External Baseline: Presidio + PyMuPDF (run_presidio_baseline.py)"]
    B --> D["Ciphera Stage 6 & Stage 9 (run_stage6_benchmark.py / run_stage9_benchmark.py)"]
    C --> E["Evaluator v1.1 (Kuhn-Munkres Bipartite Matching)"]
    D --> E
    E --> F["Micro/Macro F1, Exact-Span Ratio, Leak Rate & Clean-Doc FRR"]
    B --> G["Runtime Profiler: CPU vs. RTX 4060 GPU (benchmark_runtime.py)"]
```

### Ablation Harnesses (`research/ablations/`)

| Script | Factor Isolated | Report Output |
|---|---|---|
| `ablation_context_gating.py` | Sentence/newline boundary gating | `reports/r1_1_context_gating.json` |
| `ablation_candidate_resolution.py` | Overlapping span & Type-Lock resolution | `reports/r1_2_candidate_resolution.json` |
| `ablation_spatial_inference.py` | Geometric defragmentation & columnar propagation | `reports/r1_3_spatial_inference.json` |
| `ablation_ocr_normalization.py` | Fuzzy OCR repair (`O`/`0`, `I`/`1`) | `reports/r1_4_ocr_normalization.json` |
| `ablation_independent_checker.py` | Post-redaction 4-layer residual purge verification | `reports/r1_5_independent_checker.json` |
| `benchmark_layout_aware.py` | Tabular and scanned layout recovery | `reports/r2_tabular_scanned.json` |

---

## 6. Repository Structure

```text
ciphera-redaction-benchmark/
├── README.md
├── LICENSE
├── requirements.txt
├── synthetic/
│   ├── feature9_synthetic.py       # Format-valid synthetic Indian PII substitution engine
│   ├── generate_test_docs.py       # Synthetic multi-format document generator
│   └── setup_benchmark_sets.py     # Benchmark set builder
└── research/
    ├── methodology.md
    ├── ablations/                  # 6 ablation scripts + run_all_ablations.py
    ├── benchmark/                  # CPU/GPU runtime profiler, paper timing updater, dev sets
    ├── held_out_benchmark/
    │   ├── corpus/                 # 50-doc sealed corpus, CORPUS_MANIFEST.json, schema & validator
    │   └── evaluation/             # Stage 6/9 runners, Presidio baseline, Evaluator v1.0/v1.1 & unit tests
    └── reports/                    # Presidio, Stage 6, Stage 9, CPU/GPU timing & ablation JSON/MD reports
```

---

## 7. Reproducing the Results

### 1. Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_lg
```

### 2. Validate Corpus & Run Evaluator Unit Tests (Standalone)

```bash
python research/held_out_benchmark/corpus/validate_corpus.py
pytest research/held_out_benchmark/evaluation/test_evaluator.py research/held_out_benchmark/evaluation/v1_1/test_evaluator_v1_1.py -v
```

### 3. Run Microsoft Presidio External Baseline (Standalone)

```bash
python research/held_out_benchmark/evaluation/run_presidio_baseline.py
```

### 4. Run Full Ciphera Stage 9, Ablations & Runtime Benchmarks

Scripts that invoke Ciphera's full inference and excision engine (`run_stage9_benchmark.py`, `benchmark_runtime.py`, and `ablations/`) require `Ciphera/v3/backend` on `PYTHONPATH`:

```bash
export PYTHONPATH="/path/to/Ciphera/v3/backend:$(pwd)"
python research/held_out_benchmark/evaluation/run_stage9_benchmark.py
python research/benchmark/benchmark_runtime.py
python research/ablations/run_all_ablations.py
```

### 5. Generate Synthetic Benchmark Documents

```bash
python synthetic/generate_test_docs.py
```

---

## 8. Reproducibility Checklist Mapping

| Checklist Item | Status | Artifact / Location |
|---|---|---|
| **Deterministic evaluation & matching code** | Included | `research/held_out_benchmark/evaluation/v1_1/matching_v1_1.py` |
| **Evaluator unit & fault-injection tests** | Included | `test_evaluator.py`, `test_evaluator_v1_1.py`, `test_verifier_fault_injection.py` |
| **Sealed held-out corpus & SHA-256 manifest** | Included | `research/held_out_benchmark/corpus/CORPUS_MANIFEST.json` |
| **External baseline comparison script** | Included | `research/held_out_benchmark/evaluation/run_presidio_baseline.py` |
| **CPU vs. GPU timing & hardware spec** | Included | `research/reports/timing_benchmark_cpu_gpu.json` |
| **Ablation study harnesses & raw JSON outputs** | Included | `research/ablations/` & `research/reports/r1_*.json`, `r2_*.json` |
| **Dependency specification** | Included | `requirements.txt` |

### Compute Environment & Software Versions

All timing benchmarks in Section 4 were recorded on the following verified environment (`timing_benchmark_cpu_gpu.json`):
- **CPU**: `12` logical cores
- **GPU**: `NVIDIA GeForce RTX 4060 Laptop GPU` (`CUDA 13.2`)
- **Runtime Stack**: `Python 3.11.18`, `spaCy 3.7.4`, `Tesseract 5.5.0`, `PyTorch 2.15.0+cu132`, `Transformers 5.27.1`

---

## 9. Ethics, Data Privacy & Limitations

- **Zero Real Human PII**: Every document in `research/held_out_benchmark/corpus/documents/` and every record produced by `synthetic/` uses synthetically generated or mock identifiers. No real individuals' personal, financial, or medical records are stored in this repository.
- **Fail-Closed Raster Limitation**: As documented in `STAGE_9_HELD_OUT_BENCHMARK_REPORT.md`, degraded/scanned raster PDFs cannot be mathematically certified leak-free by automated OCR alone and are intentionally quarantined to `REVIEW_REQUIRED` for mandatory human inspection.

---

## 10. Citation

```bibtex
@misc{ciphera2026benchmark,
  title={Ciphera Redaction Benchmark: Held-Out Indian and Bilingual PII Evaluation Suite},
  author={Nayani, Sibtain and Nanavati, Rishit},
  year={2026},
  howpublished={\url{https://github.com/bitbyrizbit/ciphera-redaction-benchmark}}
}
```

