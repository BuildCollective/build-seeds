# ProteomicsPlatformApp

A modular desktop workbench for functional proteomics analysis.

ProteomicsPlatformApp brings protein annotation, functional analysis, interaction retrieval, structural visualization, literature evidence and project-level reporting into one project-based environment.

## Project Status

<badge color="info">Specification and planning</badge>

This repository currently contains the project specifications and development plan. Implementation status should be updated as development progresses.

## What It Does

Starting with an already identified protein list or FASTA file, the application provides workflows for:

- Protein identity resolution and sequence management.
- Protein properties and functional annotation.
- GO and pathway analysis.
- Subcellular localization and transmembrane prediction.
- Secondary structure, disorder and PTM analysis.
- Protein–protein and protein–ligand interaction retrieval.
- 3D structure retrieval and visualization.
- Literature and disease association.
- Available tissue-expression information.
- Project-level aggregation and scientific reporting.

## Main Interface

The primary dashboard uses a protein-analysis checkerboard.

- Rows represent proteins.
- Columns represent analysis tests.
- Each cell represents an individual protein-test execution.
- Users can run tests and monitor their progress.
- Detailed results are available through individual protein dossiers.

A shared 3D viewer provides structural visualization and annotation overlays.

## Technology Direction

- Tauri desktop application.
- HTML, CSS and JavaScript frontend.
- Three.js structural viewer.
- Local project-based data storage.
- Modular analysis modules and provider adapters.
- Configurable external API integrations.

The application is Windows-first.

## Project Documentation

| Document | Purpose |
|---|---|
| `idea.md` | Project vision, objectives and scientific boundaries. |
| `features.md` | Detailed feature catalogue and release scope. |
| `architecture.md` | Application architecture, data flow, execution and extension design. |
| `roadmap.md` | Development phases and milestones. |
| `README.md` | Project introduction and user-facing overview. |

## Project Workflow

1. Create or open a project folder.
2. Import a protein identifier list or FASTA file.
3. Resolve protein identities and review mappings.
4. Select analysis tests from the checkerboard.
5. Monitor execution and inspect results.
6. Review individual protein dossiers.
7. Explore project-level summaries.
8. Export reports and analysis data.

## Project Data

Each project is designed to be self-contained and portable.

Input files, protein records, analysis results, logs, caches and exports belong to the project directory. Internal references should use relative paths wherever possible.

Previously retrieved results should remain accessible when the application is offline.

## Scientific Boundaries

This application focuses on post-identification functional proteomics.

It does not aim to perform:
- Mass spectrometry data processing.
- Peptide-spectrum matching.
- Protein identification from raw mass spectrometry data.
- Differential expression calculations.
- Molecular dynamics.

## Extensibility

The architecture is designed to support multiple provider types and future external analysis workers.

Custom Dockerized workers and developer-defined JSON extensions are future capabilities, not V1 requirements.

## Development Documentation

See `architecture.md` for technical design and `roadmap.md` for implementation sequencing.

Development instructions, setup requirements and build procedures should be maintained separately from this user-facing README as implementation is established.