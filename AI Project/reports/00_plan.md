# Phase 1 — Project Plan

**Problem Statement:**
We want to automate extraction of handwritten and printed fields from scanned forms for business users and data-entry teams so that manual review and data-entry time is greatly reduced, by building a model that detects, recognizes, and structurally extracts form fields (text and digits) into a machine-readable CSV/JSON output.

**Success Metrics:**
- **Technical — Form-level accuracy:** 95% of forms correctly extracted end-to-end (all required fields correct).
- **Technical — Field-level accuracy:** > 98% character-level OCR accuracy on printed text; > 95% on handwritten text.
- **Technical — Latency:** Inference time < 200 ms per form on target inference hardware (GPU/CPU budget to be defined).
- **Technical — Model size & deployability:** Model package < 150 MB; supports containerized deployment.
- **Business goal:** 95% of incoming forms processed without human intervention, reducing human review workload and turnaround time by at least 80%.

**Data Needs:**
- **Sources:** In-house scanned forms (primary), public handwriting datasets for augmentation (e.g., IAM Handwriting Database, RVL-CDIP for documents), and synthetic data generated from form templates.
- **Format:** High-resolution images (TIFF/JPEG/PNG) plus structured annotations: bounding boxes or polygon regions for fields, and text transcriptions in CSV/JSON (COCO-style or custom simple schema). Include a small sample manifest linking image → annotation.
- **Volume:** Target minimum labeled set: 20,000 forms (mix of printed and handwritten). If limited, aim for 5–10k labeled + 50k synthetic/augmented examples. For validation: 3,000 held-out forms; for test: 3,000 forms representative of production.
- **Metadata:** Capture form type, scan resolution, source, anonymization flags, and labeler notes.
- **Licensing & Privacy:** Public datasets used must permit commercial use (or be approved). In-house data must be anonymized and comply with applicable data protection rules; obtain consent or legal sign-off if needed.

**Risks & Mitigations:**
1. **Overfitting to templates:** If the model sees only a few layouts it may overfit. Mitigation: diversify training with multiple form templates, heavy augmentation (scaling, rotation, noise), and synthetic layout generation.
2. **Messy or illegible handwriting:** Handwriting variability reduces OCR accuracy. Mitigation: collect representative handwriting samples, use specialized handwriting recognition modules, and route low-confidence fields to human review with active-learning labeling.
3. **Confusable digits/characters (e.g., 0 vs O, 1 vs l):** Mitigation: incorporate language and field-specific validation rules (checksums, value ranges), and post-processing using context-aware models or heuristics.
4. **Class imbalance for rare fields:** Some fields may be rare or optional. Mitigation: oversample rare classes, use loss weighting, and create synthetic examples for rare cases.
5. **Privacy/licensing issues with data:** Mitigation: document dataset licenses, anonymize PII before use, and get legal approval for any sensitive data.

**Deliverables for Phase 1 (end of planning):**
- One-page project plan (this document).
- Data inventory and sampling plan (sources, quantities, sample manifests).
- Initial success metric baseline and evaluation protocols.
- Risk register with mitigations and required approvals.

**Next Steps:**
- Gather a sample of 200–500 labeled forms from production for early prototyping.
- Prepare annotation guidelines and tooling for labelers.
- Start a small proof-of-concept training run using a subset of data and notebook `notebooks/01_train.ipynb`.

Prepared by: Project Team — Phase 1 planning

