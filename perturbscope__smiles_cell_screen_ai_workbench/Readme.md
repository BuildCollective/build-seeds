# PerturbScope

A local-first desktop workbench for running molecule-agnostic chemical perturbation screens with **CellGemma** (`google/cellgemma-e4b`), wrapped in a **PyQt6 + `pywebview`** desktop shell and backed by a local Python inference and decoding engine.

## What PerturbScope Does

PerturbScope turns a plain-text list of SMILES strings (one per line) into reproducible *in silico* transcriptional perturbation predictions and visual reports:

1. **System Readiness & Setup Manager:** Checks whether the host machine meets minimum hardware and software requirements and provides guided installation/download actions for Python dependencies, RDKit, PyTorch (CUDA), and [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) plus assay-matched `ExpressionDecoder` and `mean_delta_global.json` artifacts.
2. **Multiline SMILES Input & Provenance-Preserving Deduplication:** Accepts one SMILES per line in a large text box, canonicalizes valid structures via **RDKit**, deduplicates canonical structures before inference to save GPU compute, and preserves full backend mappings from canonical IDs (`canon_id`) to every raw input line (`row_id`, `line_no`, `raw_smiles`).
3. **Gated Context & Batch Execution:** Keeps the Context Panel and **Run** action locked until deduplication is explicitly confirmed. Once unlocked, users select a baseline cellular context (`Source:` top 1,000 expressed HGNC genes and `Mean Global prediction:`), screening concentration(s) with explicit units (e.g., `1 uM`, `10 uM`), and decoder artifacts, then run batch inference.
4. **Tabbed Results & Exports:** Displays results across tabs with structured tables and **four uniform chart types** per run. Each table includes a **Download CSV** button, each chart includes a **Download SVG** button, and the batch can be exported as a single self-contained `.html` report.
5. **Live JSON-Hydrated HTML Report:** Exported `.html` reports embed the combined run dataset inside a `<script id="perturbscope-report-data" type="application/json">` tag and render all tables and SVG visualizations dynamically on page load in JavaScript—never relying on hardcoded report rows or pre-baked static chart markup.

## Core Stack

- **Desktop Shell & Frontend:** Python, `PyQt6`, `pywebview`, HTML5, CSS3, and vanilla JavaScript (with SVG rendering).
- **Chemistry & Inference Engine:** `rdkit`, `torch` (CUDA), `transformers`, `accelerate`, `safetensors`, `huggingface_hub`, **CellGemma** (`google/cellgemma-e4b`), and an assay-matched `ExpressionDecoder` (`mean_delta_global.json`).

## Domain Scope

- **Generic molecule engine:** Core ingestion, RDKit canonicalization, deduplication, provenance tracking, CellGemma inference, LFC decoding, charts, CSV/SVG exports, and JSON-driven HTML reports are molecule-agnostic.
- **Applied use case:** Screening plant-derived small molecules (phytochemicals) for anticancer activity is supported as a downstream analytical focus via chosen cellular contexts and hit inspection—not baked into the core engine.

## Project Documentation (`build-seeds`)

- `README.md` — Project overview, workflow summary, stack, and scope.
- `idea.md` — Problem statement, design principles, user workflows, and scope boundaries.
- `architecture.md` — System topology, PyQt6 + `pywebview` bridge, CellGemma prompt/preprocessing/decoding rules, data/JSON schemas, and report architecture.
- `features.md` — Detailed functional specifications, thresholds, UI gates, table/chart rules, and export contracts.
- `roadmap.md` — Phased implementation plan, milestones, and verification criteria.