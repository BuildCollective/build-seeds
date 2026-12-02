# Idea: PerturbScope

## 1. Core Problem
Foundation models for cellular perturbation prediction—such as **CellGemma** (`google/cellgemma-e4b`)—allow dry-lab researchers to run large-scale virtual chemical screens locally on workstation GPUs rather than relying solely on wet-lab trial and error or expensive cloud clusters. However, moving from a raw list of molecules to clean, auditable, and reproducible perturbation results involves several friction points:

- **Input & deduplication friction:** Researchers often start with raw molecule lists containing whitespace, blank lines, invalid strings, or duplicate structures (e.g., repeated SMILES or tautomers/representations across batches). Running GPU inference on duplicate structures wastes compute, while silently dropping duplicates loses track of which input lines belonged to which canonical structure.
- **Model & decoding contract complexity:** CellGemma is not a general-purpose chat model. It requires strict non-conversational formatting, explicit baseline expression context (`Source:` top expressed genes and `Mean Global prediction:`), specific generation settings, and post-hoc decoding via an assay-matched `ExpressionDecoder` and `mean_delta_global.json` to convert ranked gene tokens into continuous log-fold change (LFC) values.
- **Environment & setup overhead:** Setting up Python, PyTorch with CUDA, RDKit, `transformers`, model weights, and decoder artifacts can fail silently or leave users unsure whether their machine meets minimum requirements.
- **Report portability & live rendering:** Static or hardcoded report exports become stale or rigid. Researchers need structured tables with CSV export, uniform vector charts with SVG export, and a portable HTML report that carries a combined JSON payload and hydrates tables and charts dynamically on startup in JavaScript.

## 2. Vision & Product Concept
**PerturbScope** is a local-first desktop workbench wrapped in **PyQt6 + `pywebview`** with a local Python inference and decoding engine. It guides a researcher through a deterministic, state-gated workflow:

1. **System Readiness & Setup:** Inspects host hardware and software against minimum requirements and provides guided installation/download actions for Python dependencies and CellGemma (`google/cellgemma-e4b`) + decoder files.
2. **Multiline SMILES Input & Provenance-Preserving Deduplication:** Accepts a plain-text list of SMILES strings (one per line) in a large text area, canonicalizes valid molecules with **RDKit**, deduplicates canonical structures for compute efficiency, and keeps a complete backend provenance map (`canon_id` -> original `row_id`s, line numbers, and raw SMILES strings).
3. **Gated Context Selection & Run:** Keeps the Context Panel and **Run** action locked until deduplication is explicitly confirmed. Once unlocked, the user selects cellular context, concentration(s), and decoder artifacts, then runs batch inference.
4. **Tabbed Results & Exports:** Presents results across structured tabs with data tables (**Download CSV** per table) and **four uniform chart types** per run (**Download SVG** per chart), plus export of a self-contained `.html` report.
5. **Live JSON-Hydrated HTML Report:** The exported `.html` report embeds the combined run JSON inside a `<script type="application/json">` tag and renders all tables and charts live on load via JavaScript—without hardcoded report data or static chart markup.

## 3. Domain Scope: Generic Core vs. Applied Use Case
- **Molecule-agnostic core (Primary architecture):** PerturbScope's input parser, RDKit canonicalizer/deduplicator, provenance tracker, CellGemma inference/decoder pipeline, uniform chart renderer, CSV/SVG exporters, and JSON-driven HTML report are built for **any generic list of SMILES molecules** (screening libraries, repurposing panels, natural products, synthetic compounds).
- **Applied use case (User workflow):** Screening plant-derived small molecules (phytochemicals) for anticancer activity (for example, evaluating candidate molecules against cancer cell contexts on a workstation GPU such as an RTX 5080) is an **application layered onto** PerturbScope via chosen cellular contexts and downstream hit inspection—not a hard-coded restriction on molecule origin.

## 4. Target Users & Primary Workflows
- **Computational biologists & dry-lab scientists:** Running local *in silico* perturbation screens, inspecting predicted gene shifts (LFCs), comparing molecules across uniform charts, exporting CSV/SVG assets, and sharing interactive/portable HTML reports.
- **Primary end-to-end flow:**
  1. Check system requirements and ensure dependencies + CellGemma/decoder files are installed.
  2. Paste SMILES (one per line) into the multiline text box and click **Deduplicate**.
  3. Review deduplication summary/provenance and click **Confirm Deduplication** to unlock the Context Panel.
  4. Configure context, concentration, and decoder, then click **Run**.
  5. Inspect result tabs, download individual CSVs/SVGs, or export the standalone HTML report that hydrates from its embedded JSON on startup.

## 5. Guiding Design Principles
- **Determinism & state gating:** Prevent premature runs before deduplication is confirmed; invalidate confirmation automatically if raw SMILES input changes after deduplication.
- **Zero lost provenance:** Deduplicate for compute, never for auditability—every canonical molecule keeps full links back to its source lines.
- **Uniform visual contract:** Every result set renders the same four standardized chart types so comparisons across runs and reports are consistent and predictable.
- **Single data source in HTML reports:** The embedded JSON payload is the sole data source for tables and charts when the exported HTML report opens in a browser.
- **Local-first & lean desktop wrapping:** Use **PyQt6 + `pywebview`** rather than Electron or Tauri, keeping setup transparent and execution local.

## 6. Explicit Non-Goals (v1)
- Cloud multi-user hosting, remote authentication, or paid SaaS billing.
- Dynamic LLM-driven chart selection at runtime (charts are uniform and deterministically defined by PerturbScope's output schema).
- Hardcoding plant-taxonomy or oncology-specific rules into the core schema or inference engine.
- Replacing CellGemma's strict prompt/preprocessing/decoding contract with free-form chat prompting.