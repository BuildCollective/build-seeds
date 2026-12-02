


# Architecture: PerturbScope

## 1. System Topology & Desktop Shell
PerturbScope is a local-first desktop application using **PyQt6 + `pywebview`** for the desktop shell and UI, paired with a local Python core that performs system readiness checks, package/model setup, RDKit molecule canonicalization/deduplication, CellGemma (`google/cellgemma-e4b`) inference, `ExpressionDecoder` LFC reconstruction, and report export.

### Top-Level Components
1. **Desktop Host (`PyQt6` + `webview`):**
   - Launches a desktop window hosting the single-page HTML/CSS/JS workbench via `pywebview`.
   - Exposes a controlled Python API bridge (`js_api` / exposed Python controller methods) and native file save/open dialogs (`create_file_dialog` / `save_file` / `open_file`).
   - Runs long-running tasks (system check, package install, model/decoder download, and batch CellGemma inference) on worker threads so the `pywebview` UI loop and PyQt6 event loop never freeze, pushing progress/log events back to JS.
2. **Frontend Workbench (HTML + CSS + Vanilla JS):**
   - Renders the **System & Setup** view, the **Multiline SMILES Input** (`textarea`, one SMILES per line) + **Deduplicate** / **Confirm Deduplication** gate, the gated **Context Panel** + **Run** button, and the **Results Panel** (tabbed tables, four uniform SVG charts, per-table **Download CSV**, per-chart **Download SVG**, and **Export HTML Report**).
   - Enforces the deduplication confirmation lock: if raw SMILES text changes after deduplication or confirmation, `dedup.confirmed` resets to `false` and the Context Panel + **Run** button lock again.
3. **System & Setup Manager (`setup_manager.py`):**
   - Evaluates system readiness against minimum and recommended thresholds (CUDA GPU & VRAM, system RAM, available disk space, Python version, required Python packages, and local model/decoder files).
   - Executes `pip` installation and Hugging Face artifact downloads (`google/cellgemma-e4b`, assay-specific `ExpressionDecoder` artifacts, and `mean_delta_global.json`), streaming line-by-line logs to the UI.
4. **Molecule Canonicalizer & Provenance Store (`smiles_engine.py`):**
   - Splits multiline text by newline (`\r\n` or `\n`), assigns 1-based `line_no` and sequential `row_id` (`row_0001`, ...) to every non-empty trimmed/raw line, and skips blank lines.
   - Uses **RDKit** (`Chem.MolFromSmiles` and `Chem.MolToSmiles(..., canonical=True)`) to validate and canonicalize molecules.
   - Groups identical canonical SMILES under a deterministic `canon_id` (`canon_001`, ...) while maintaining the complete backend provenance index linking each `canon_id` back to all contributing `row_id`s, `line_no`s, and `raw_smiles` strings.
5. **CellGemma Inference & Expression Decoder (`cellgemma_runner.py`):**
   - Loads `google/cellgemma-e4b` (on CUDA when available) and the selected assay-matched `ExpressionDecoder` + `mean_delta_global.json`.
   - Builds prompts in the exact non-conversational CellGemma format and decodes `+GENE` / `-GENE` token sequences into continuous log-fold change (LFC) values.
6. **Exporters & Live JSON HTML Report Builder (`exporters.py`):**
   - Exports individual table views to `.csv` and individual `<svg>` visualizations to `.svg`.
   - Generates a standalone `.html` report containing a combined JSON payload inside `<script id="perturbscope-report-data" type="application/json">...</script>` and inline JavaScript that parses that JSON on load to render all tables and charts live.

---

## 2. Suggested Repository Structure

```text
perturbscope/
├── README.md
├── idea.md
├── architecture.md
├── features.md
├── roadmap.md
├── main.py                     # PyQt6 + pywebview entry point & window lifecycle
├── backend/
│   ├── __init__.py
│   ├── bridge.py               # Exposed pywebview API methods & event emitter
│   ├── setup_manager.py        # Hardware/software check, pip installer, HF downloader
│   ├── smiles_engine.py        # Multiline parser, RDKit canonicalizer, provenance map
│   ├── baseline_prep.py        # Baseline expression helpers ("Source:" & "Mean Global prediction:")
│   ├── cellgemma_runner.py     # Prompt builder, CellGemma generation, ExpressionDecoder LFCs
│   └── exporters.py            # CSV serializer, SVG cleaner/exporter, live-JSON HTML report builder
├── assets/
│   ├── contexts/               # Precomputed baseline profiles (top 1,000 genes + control vectors)
│   └── decoders/               # Assay decoders & mean_delta_global.json (e.g., tahoe/)
└── ui/
    ├── index.html              # Desktop workbench UI layout
    ├── styles.css              # Workbench styling
    └── app.js                  # State machine, gates, tables, 4 uniform SVG charts, exports

```

---

## 3. CellGemma Inference, Preprocessing & Decoding Contract

PerturbScope must strictly follow CellGemma's model contract rather than treating it as a general chat assistant:

1. **Non-Conversational Prompt & Turn Format:**
* Wrap prompts in Gemma 4 turns: `<|turn>user\n{prompt}\n<|turn>model\n` and tokenize with `add_special_tokens=False`.
* Keep sections in exact order with exact labels:
`preamble` -> `perturbation description` -> `Source:` -> `Mean Global prediction:` -> `Target:`
* Do **not** prepend a system prompt, inject `<|think|>`, or append conversational chatter.


2. **Small-Molecule Perturbation Fields:**
* Format small molecules with explicit fields and concentration units, e.g.:
`Drug name: <name_or_canon_id>`
`Drug SMILES: <canonical_smiles>`
`Concentration: <value_and_unit>` (e.g., `1 uM` or `10 uM`)


3. **Baseline Expression Preprocessing (`Source:` and `Mean Global prediction:`):**
* Baseline expression follows pseudobulking, subsetting to protein-coding genes, library-size normalization, and `log1p` with uppercase HGNC gene symbols.
* `Source:` lists the top 1,000 genes with expression above zero, ranked from highest to lowest.
* `Mean Global prediction:` is computed as `max(0, control + mean_delta_global)` using the `mean_delta_global.json` belonging to the active decoder, then ranked for its top 1,000 positive genes from highest to lowest.


4. **Sampling & Output Decoding:**
* Use sampling parameters `do_sample=True`, `temperature=0.7`, `max_new_tokens=8192` (configurable in UI while defaulting to these values).
* Parse the generated `+GENE` / `-GENE` token list and reconstruct continuous expression and log-fold change (LFC) vectors via the dataset-matched `ExpressionDecoder` (e.g., `tahoe` for single-cell cancer drug screens). Keep core inference/decoding assay-agnostic while recording selected decoder/context metadata.



---

## 4. Core JSON Schemas

### 4.1 Backend State & Deduplication Provenance Schema

```json
{
  "run_id": "run_20261203_001",
  "raw_input_text": "CCO\nCC(=O)O\nCCO\n",
  "raw_rows": [
    { "row_id": "row_0001", "line_no": 1, "raw_smiles": "CCO" },
    { "row_id": "row_0002", "line_no": 2, "raw_smiles": "CC(=O)O" },
    { "row_id": "row_0003", "line_no": 3, "raw_smiles": "CCO" }
  ],
  "dedup": {
    "confirmed": false,
    "summary": {
      "total_non_empty_lines": 3,
      "valid_count": 3,
      "unique_canonical_count": 2,
      "duplicate_merged_count": 1,
      "invalid_count": 0
    },
    "canonical_molecules": [
      {
        "canon_id": "canon_001",
        "canonical_smiles": "CCO",
        "occurrence_count": 2,
        "row_ids": ["row_0001", "row_0003"],
        "line_numbers": [1, 3],
        "raw_smiles_variants": ["CCO"]
      }
    ],
    "invalid_entries": []
  },
  "context": {
    "profile_id": "tumor_baseline_01",
    "decoder_id": "tahoe",
    "concentration": "10 uM",
    "temperature": 0.7,
    "max_new_tokens": 8192
  },
  "results": {
    "molecules": [
      {
        "canon_id": "canon_001",
        "canonical_smiles": "CCO",
        "concentration": "10 uM",
        "gene_shifts": [
          { "gene": "TP53", "lfc": 1.42, "direction": "up", "rank": 1 }
        ]
      }
    ]
  }
}

```

### 4.2 Standalone HTML Report Embedded JSON Schema (`#perturbscope-report-data`)

The exported `.html` report embeds a single JSON object inside `<script id="perturbscope-report-data" type="application/json">...</script>`:

```json
{
  "report_version": "1.0",
  "generated_at": "2026-12-03T03:30:00Z",
  "meta": {
    "run_id": "run_20261203_001",
    "model_id": "google/cellgemma-e4b",
    "decoder_id": "tahoe",
    "context_profile": "tumor_baseline_01",
    "concentration": "10 uM"
  },
  "summary": {
    "raw_lines": 3,
    "unique_molecules": 2,
    "invalid_lines": 0,
    "decoded_records": 2
  },
  "deduplication": {
    "canonical_molecules": [],
    "invalid_entries": []
  },
  "lfc_rows": [
    {
      "canon_id": "canon_001",
      "canonical_smiles": "CCO",
      "concentration": "10 uM",
      "mapped_lines": "1, 3",
      "mapped_count": 2,
      "gene": "TP53",
      "lfc": 1.42,
      "direction": "up"
    }
  ],
  "charts": {
    "top_shifted_genes": [],
    "lfc_distribution": [],
    "molecule_gene_heatmap": { "molecules": [], "genes": [], "matrix": [] },
    "dedup_yield": []
  }
}

```

---

## 5. Uniform Visualization & Live HTML Report Contract

* **Four Uniform Chart Types:** Every run and every exported report renders the same four visualizations: (1) Top Shifted Genes Bar Chart, (2) Gene LFC Shift Distribution Chart, (3) Molecule x Top Gene LFC Heatmap, and (4) Deduplication & Screening Yield Chart.
* **Live Hydration Only:** Exported `.html` files must never bake static result rows or pre-rendered chart paths into HTML. On page load, the report's JavaScript reads `#perturbscope-report-data` and dynamically builds all tables and SVG charts from that JSON data.

```

---

<ElicitationsGroup message="Ready for the final build-seed file?">
  <Elicitation label="Generate elaborated roadmap.md next" query="Write the full, detailed roadmap.md file for PerturbScope with milestones, deliverables, and verification gates."/>
</ElicitationsGroup>

