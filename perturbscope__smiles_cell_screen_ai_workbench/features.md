# Features: PerturbScope

## 1. System Readiness Checker & Guided Dependency / CellGemma Installer

### 1.1 Minimum vs. Recommended Requirements Check
PerturbScope provides a dedicated **System & Setup** view/panel that audits the host machine on startup and on manual re-check:
- **GPU & VRAM:** Checks whether an NVIDIA CUDA GPU is detected and reports total/free VRAM. Flags **Meets Minimum** when CUDA VRAM is at least 12 GB (with **Recommended** noted for 16 GB+ VRAM such as an RTX 5080) and flags **Below Minimum** if no CUDA GPU or insufficient VRAM is found, while clearly distinguishing whether CPU-only fallback is possible or discouraged for batch runs.
- **System RAM:** Reports total and available host memory; flags **Meets Minimum** at >= 16 GB RAM (**Recommended** >= 32 GB RAM).
- **Free Disk Space:** Checks available disk space on the target drive(s) for Python packages, model weights, and decoder/report files; flags **Meets Minimum** at >= 35 GB free (**Recommended** >= 50 GB free).
- **Python & Core Packages:** Checks Python version (`>= 3.10`) and importability/version of `PyQt6`, `webview` (`pywebview`), `rdkit`, `torch` (plus `torch.cuda.is_available()`), `transformers`, `accelerate`, `safetensors`, and `huggingface_hub`.
- **Model & Decoder Artifacts:** Checks local presence of [CellGemma](https://huggingface.co/google/cellgemma-e4b) (`google/cellgemma-e4b`) weights and assay-matched `ExpressionDecoder` artifacts + `mean_delta_global.json`.

Every check item displays:
- Check name & measured value
- Required minimum threshold
- Status badge (`PASS / MEETS MINIMUM`, `WARN / BELOW MINIMUM`, or `MISSING`)

### 1.2 Guided Installer & Artifact Downloader
- **Python Package Installation:** Allows installing/upgrading required packages via `pip` inside the active Python environment, streaming stdout/stderr line-by-line to a live log console and returning structured pass/fail per package.
- **CellGemma & Decoder Download:** Downloads `google/cellgemma-e4b` and required decoder/baseline files (`ExpressionDecoder`, `mean_delta_global.json`, and selected baseline `Source:` gene sets) into a configurable local cache/assets directory, supporting Hugging Face authentication token (`HF_TOKEN`) input when needed, progress/log streaming, and re-verification after completion.
- **Safety & Error Handling:** Never silently swallows install/download errors; surfaces non-zero exit codes, missing CUDA wheels, network/auth errors, or disk-full errors clearly in the setup log.

---

## 2. Multiline SMILES Input & Provenance-Preserving Deduplication

### 2.1 Multiline SMILES Input Box
- The primary input control is a **large multiline text box** (`textarea`) where the user enters **one SMILES string per line**.
- Optional support for loading a plain-text/CSV file directly into the same multiline box (one SMILES per line) or clearing/loading sample SMILES strings.
- **Line indexing & blank lines:** Each non-empty line receives a 1-based `line_no` and a unique `row_id` (e.g., `row_0001`). Whitespace-only/blank lines are ignored without breaking original line numbering.

### 2.2 RDKit Canonicalization & Backend Provenance Mapping
When the user clicks **Deduplicate**:
- Every non-empty line is parsed using **RDKit** (`Chem.MolFromSmiles(raw_smiles)`).
- **Valid SMILES:** Converted to canonical SMILES (`Chem.MolToSmiles(mol, canonical=True)`). Lines sharing the same canonical SMILES are grouped under a single deterministic `canon_id` (e.g., `canon_001`).
- **Invalid SMILES:** Lines that fail RDKit parsing (`mol is None`) are recorded as invalid (`is_valid = False`, with parse error reason) so the user sees them clearly instead of losing them silently.
- **Backend Provenance Store:** Even though deduplication collapses identical canonical SMILES into one `canon_id` for inference, the backend retains the full mapping:
  - `canon_id` -> `canonical_smiles`, `occurrence_count`, `row_ids`, `line_numbers`, and `raw_smiles_variants`.
- **UI Summary:** Displays total non-empty lines parsed, valid canonical molecules count, duplicate merges count, and invalid lines count (with line numbers).

### 2.3 Explicit Deduplication Confirmation Gate
- **Lock rule:** Before deduplication is run—and after **Deduplicate** runs but **before** the user clicks **Confirm Deduplication**—the **Context Panel** and **Run** button remain **disabled/locked**.
- **Unlock rule:** Clicking **Confirm Deduplication** locks in the deduplicated set and enables the **Context Panel** and **Run** button.
- **Re-lock rule:** Any edit to the multiline SMILES text box after deduplication or confirmation immediately resets deduplication confirmation (`confirmed = false`) and re-locks the **Context Panel** and **Run** button until the user re-runs **Deduplicate** and confirms again.

---

## 3. Context Panel & Batch Inference Run

### 3.1 Context Panel Controls (Unlocked Only After Confirmation)
- **Baseline Cellular Context (`Source:`):** Select a prepared baseline profile containing the ranked top expressed HGNC protein-coding genes (`Source:`) and the baseline `Mean Global prediction:` (`max(0, control + mean_delta_global)`), or inspect its metadata (cell/tissue context, gene count, normalization/baseline provenance).
- **Assay Decoder & Baseline Delta:** Select the `ExpressionDecoder` checkpoint/module and matching `mean_delta_global.json` file for the target assay/context.
- **Concentration(s):** Specify target perturbation concentration(s) with explicit units (e.g., `1 uM`, `10 uM`) so every prompt includes a clear concentration value.
- **Inference Parameters:** Expose key generation controls (`temperature`, `max_new_tokens`, batch/device selection) with sensible defaults (`temperature=0.7`, `max_new_tokens=8192`, `do_sample=True`).

### 3.2 Batch Run Execution & Progress
- Clicking **Run** executes CellGemma inference across **deduplicated valid `canon_id` entries** (and selected concentrations/contexts) rather than repeating redundant work on duplicate rows.
- Streams real-time progress updates to the UI: current molecule index/total, `canon_id`, canonical SMILES, elapsed/estimated time, and status (`running`, `completed`, `failed`).
- Supports cancelling an in-progress batch cleanly while preserving already-completed per-molecule decoded results.
- Maps decoded log-fold change (LFC) outputs back to `canon_id` so every associated `row_id` and `line_no` inherits the canonical molecule's prediction in provenance-aware views and exports.

---

## 4. Tabbed Results, Uniform Charts, and Individual CSV / SVG Exports

### 4.1 Tabbed Results Workspace
Once results exist (partial or complete), the **Results Panel** provides clear tabs—for example:
1. **Overview & Top Shifts:** Summary KPIs, filterable/searchable top upregulated and downregulated genes per molecule, and quick molecule selector.
2. **Decoded LFC Table:** Full tabular view of decoded gene shifts (`canon_id`, canonical SMILES, mapped input line count/lines, concentration, gene symbol, predicted LFC, shift rank/direction) with sorting, search, and filtering.
3. **Visualizations:** Renders the **four uniform chart types** deterministically defined for every PerturbScope run.
4. **Provenance & Audit:** Inspects `canon_id` to `row_id` / `line_no` / `raw_smiles` mappings, invalid SMILES log, and run parameters.

### 4.2 Four Uniform Visualization Types Per Result
Every run renders the exact same four chart types (both in the app UI and in the exported HTML report):
1. **Top Shifted Genes Bar Chart:** Horizontal or vertical bar chart showing the top positive (upregulated) and negative (downregulated) predicted LFC genes for the active molecule/concentration selection.
2. **Gene LFC Shift Distribution Chart:** Scatter/rank plot of predicted LFC values across decoded genes for the selected molecule, highlighting magnitude and direction of shifts.
3. **Molecule x Top Gene LFC Heatmap:** Matrix heatmap comparing decoded LFC values across deduplicated molecules (`canon_id`) and the top shifting genes across the batch.
4. **Deduplication & Screening Yield Chart:** Summary bar/breakdown chart showing raw input lines, valid unique `canon_id`s, invalid lines, and decoded gene counts for the run.

### 4.3 Per-Table CSV & Per-Chart SVG Exports
- **Every data table** has its own **Download CSV** button that serializes the table's rows (respecting active filters or full table state clearly) into a properly escaped `.csv` file via native save dialog.
- **Every visualization** has its own **Download SVG** button that serializes that chart's clean `<svg>` element (with explicit XML namespace and styling) into a `.svg` file via native save dialog.

---

## 5. Standalone Live JSON-Hydrated HTML Report Export

### 5.1 Self-Contained Single-File Output
- PerturbScope provides an **Export HTML Report** action that writes a standalone `.html` file containing:
  - Self-contained CSS and vanilla JavaScript (no dependency on a running Python server or external network calls to render).
  - The combined run dataset serialized inside a dedicated JSON script tag:
    `<script id="perturbscope-report-data" type="application/json">...</script>`

### 5.2 Live Startup Hydration (Zero Hardcoded Report Data)
- When the exported `.html` file is opened in any browser:
  - Its startup JavaScript reads and `JSON.parse`s the contents of `#perturbscope-report-data`.
  - All report summary cards, interactive filters/molecule selectors, data tables, and **all four uniform SVG charts** are constructed **dynamically from that parsed JSON at load time**.
  - Report tables and chart series must **never** be hardcoded into static HTML markup or pre-baked static chart elements inside the template.