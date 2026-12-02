# Roadmap: PerturbScope

## Execution Principles for Implementation
- Build and verify one milestone at a time in strict sequence (`Milestone 1` -> `Milestone 5`).
- Keep the core engine molecule-agnostic (`SMILES` -> RDKit canonicalization -> deduplication -> [CellGemma](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf) `google/cellgemma-e4b` inference + `ExpressionDecoder` LFC decoding -> uniform charts + CSV/SVG exports + live JSON-hydrated HTML report).
- Never bypass state gates: deduplication must run and be confirmed before the Context Panel or **Run** action unlocks, and any modification to the multiline SMILES text box must reset confirmation (`confirmed = false`) and re-lock them.
- Never hardcode report rows or static chart markup inside exported HTML reports; all report views and charts must render dynamically on page load by parsing the embedded JSON payload (`#perturbscope-report-data`).

---

## Milestone 1: System Readiness Checker, Guided Installer & `PyQt6 + pywebview` Shell
**Goal:** Establish the desktop application window, Python-to-UI bridge, system requirements evaluator, and guided dependency / model / decoder installer.

### Deliverables
- `main.py` and `ui/index.html`, `ui/styles.css`, `ui/app.js` using **PyQt6 + `pywebview`** (with background worker threads and progress/log streaming).
- `backend/setup_manager.py` checking:
  - CUDA GPU & VRAM (minimum 12 GB VRAM; recommended 16 GB+ VRAM; clear messaging if unavailable or CPU-only fallback is attempted)
  - System RAM (minimum 16 GB; recommended 32 GB+)
  - Available disk space (minimum 35 GB free; recommended 50 GB+ free)
  - Python version (`>= 3.10`) and core packages (`PyQt6`, `webview`, `rdkit`, `torch` with CUDA check, `transformers`, `accelerate`, `safetensors`, `huggingface_hub`)
  - Local presence of `google/cellgemma-e4b` weights, `ExpressionDecoder` artifacts, and `mean_delta_global.json`
- Guided installer actions streaming live stdout/stderr and download logs to the UI.

### Verification Gate
- App launches cleanly in a `PyQt6 + pywebview` window without freezing during checks or installs.
- System check displays measured values, minimum thresholds, and `PASS / WARN / MISSING` badges for every item.
- Package installation and artifact download actions stream progress logs and surface non-zero exit or auth/network/disk errors clearly.

---

## Milestone 2: Multiline SMILES Input, RDKit Deduplication, Provenance & Gate Logic
**Goal:** Implement the one-SMILES-per-line input box, RDKit canonicalization, backend provenance mapping, and strict deduplication confirmation gate.

### Deliverables
- Multiline SMILES text area (`textarea`, one SMILES per line) with blank-line handling, sequential `row_id` assignment, and 1-based `line_no` tracking.
- `backend/smiles_engine.py` using **RDKit** (`Chem.MolFromSmiles` and `Chem.MolToSmiles(..., canonical=True)`) to canonicalize valid SMILES, assign `canon_id`, log invalid SMILES with line numbers/reasons, and build `provenance[canon_id]`.
- **Deduplicate** and **Confirm Deduplication** UI flow keeping the Context Panel and **Run** button locked until confirmed, and automatically resetting `confirmed = false` if raw SMILES text is edited.

### Verification Gate
- Pasting duplicate SMILES across different lines produces unique `canon_id` entries while preserving every `row_id`, `line_no`, and raw string in backend provenance.
- Invalid SMILES lines are surfaced without crashing the batch.
- Context Panel and **Run** button remain disabled prior to confirmation and re-lock immediately when raw input text changes.

---

## Milestone 3: Baseline Context Preparation, CellGemma Inference & LFC Decoding
**Goal:** Connect the unlocked Context Panel and **Run** button to `google/cellgemma-e4b` generation and `ExpressionDecoder` log-fold change (LFC) reconstruction.

### Deliverables
- `backend/baseline_prep.py` handling `Source:` (top 1,000 non-zero protein-coding HGNC genes ranked highest to lowest after pseudobulking, library-size normalization, and `log1p`) and `Mean Global prediction:` (`max(0, control + mean_delta_global)` from `mean_delta_global.json`).
- `backend/cellgemma_runner.py` formatting prompts in `<|turn>user\n...\n<|turn>model\n` (`add_special_tokens=False`, no system prompt or `<|think|>`) with `preamble`, perturbation block (`Drug name:`, `Drug SMILES:`, `Concentration:` with units), `Source:`, `Mean Global prediction:`, and `Target:`, running generation (`do_sample=True`, `temperature=0.7`, `max_new_tokens=8192`), and decoding `+GENE` / `-GENE` sequences into LFC values via `ExpressionDecoder`.
- Live batch progress reporting and cancellation support mapped back to `canon_id` and provenance rows.

### Verification Gate
- A confirmed deduplicated SMILES batch runs through CellGemma and `ExpressionDecoder` on CUDA without prompting errors or OOM crashes.
- Decoded LFC records link cleanly to each `canon_id` and its mapped input `row_id`s / `line_no`s.

---

## Milestone 4: Tabbed Results, Four Uniform Charts & Per-Item CSV / SVG Exports
**Goal:** Build the tabbed Results Panel with four standardized visualizations and individual **Download CSV** / **Download SVG** actions.

### Deliverables
- Results tabs (Overview/Hits, Decoded LFC Table, Visualizations, Provenance & Audit).
- **Four uniform chart types** rendered deterministically for every run:
  1. Top Shifted Genes Bar Chart (up/down LFCs)
  2. Gene LFC Shift Distribution Chart (rank/shift scatter)
  3. Molecule x Top Gene LFC Heatmap
  4. Deduplication & Screening Yield Chart
- Individual **Download CSV** button on every table and individual **Download SVG** button on every chart via native file save dialogs.

### Verification Gate
- Every run renders all four uniform chart types accurately from decoded LFC and batch summary data.
- Clicking **Download CSV** on any table saves valid CSV data; clicking **Download SVG** on any chart saves a standalone, valid `.svg` file.

---

## Milestone 5: Standalone Live JSON-Hydrated HTML Report & Domain Workflow Polish
**Goal:** Deliver single-file HTML report export that hydrates dynamically from embedded JSON on startup, and validate end-to-end screening flows (including phytochemical anticancer candidate screening).

### Deliverables
- `backend/exporters.py` generating a self-contained `.html` report embedding the combined run payload inside `<script id="perturbscope-report-data" type="application/json">...</script>`.
- Startup JavaScript inside the exported HTML report that parses `#perturbscope-report-data` on load and renders all tables, filters, and all four uniform SVG charts live—with zero hardcoded report rows or pre-baked static chart markup.
- End-to-end validation across generic SMILES lists and an applied phytochemical anticancer screening test batch.

### Verification Gate
- Opening the exported `.html` report in a standalone browser (with no Python backend running) parses `#perturbscope-report-data` on startup and renders all tables and all four charts dynamically from JSON.
- Editing the embedded JSON in `#perturbscope-report-data` and reloading the `.html` file updates the rendered tables and charts automatically.