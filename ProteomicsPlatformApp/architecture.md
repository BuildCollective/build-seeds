# ProteomicsPlatformApp — Architecture

## 1. Architectural Objective

Build a modular Windows-first desktop application for functional proteomics analysis.

The architecture must separate:
- User interface.
- Project management.
- Analysis execution.
- Analysis modules.
- External data providers.
- Result normalization.
- Project storage.
- Visualization and reporting.

The application must support future providers and external workers without requiring major changes to the core execution engine.

## 2. Technology Direction

| Layer | Technology direction |
|---|---|
| Desktop shell | Tauri |
| Frontend | HTML, CSS and JavaScript |
| Structural visualization | Three.js |
| Desktop/backend operations | Tauri application layer |
| Project storage | Local project directory and structured metadata |
| External communication | HTTP/REST and provider-specific protocols |
| Future extension interface | JSON manifest and URL-based workers |

The exact backend implementation language and internal libraries should be finalized during technical planning.

Windows is the primary development and distribution target. Cross-platform compatibility should be considered, but must not compromise the initial Windows-first release.

## 3. High-Level Architecture

### Layer 1 — Presentation

Responsible for:
- Main dashboard.
- Protein checkerboard.
- Protein dossier.
- Project selection and management.
- Analysis configuration.
- Execution status and logs.
- Charts and aggregate reports.
- Shared 3D viewer.

The frontend should not directly implement provider-specific scientific logic.

### Layer 2 — Application Core

Responsible for:
- Project lifecycle.
- Input parsing and validation.
- Protein identity management.
- Analysis orchestration.
- Execution controller.
- Progress events.
- Result retrieval.
- File operations.
- Export coordination.

### Layer 3 — Analysis Modules

Each scientific analysis should be an independent module.

Examples:
- Protein properties.
- Functional annotation.
- GO analysis.
- Localization prediction.
- Transmembrane analysis.
- PTM analysis.
- PPI retrieval.
- Structure retrieval.
- Literature retrieval.

Modules should use common execution and result interfaces.

### Layer 4 — Provider Adapters

Providers are separate from scientific analysis modules.

For example, PPI analysis should not be tightly coupled to STRING, BioGRID or IntAct.

A provider adapter handles:
- Provider-specific input requirements.
- Authentication.
- Request construction.
- Rate limits.
- Submission and polling.
- Response parsing.
- Error interpretation.
- Raw response preservation.

The analysis module consumes normalized provider results.

### Layer 5 — Project Storage

All project-specific data should be stored inside the selected project directory.

Use relative internal paths. Avoid hardcoded absolute paths.

## 4. Project Directory

Suggested structure:

    Project/
    ├── project.json
    ├── input/
    │   ├── proteins.csv
    │   ├── proteins.fasta
    │   └── original_identification_list.csv
    ├── proteins/
    │   └── <internal-protein-id>/
    │       ├── protein.json
    │       ├── annotation/
    │       ├── functional/
    │       ├── interactions/
    │       ├── structures/
    │       └── literature/
    ├── results/
    │   ├── normalized/
    │   └── exports/
    ├── cache/
    │   ├── api_responses/
    │   └── temporary/
    ├── logs/
    │   ├── execution/
    │   └── errors/
    └── reports/

The actual directory structure may evolve, but the project must remain self-contained and relocatable.

### Project manifest

The project manifest should record:
- Project UUID.
- Project name.
- Creation and modification timestamps.
- Application and schema versions.
- Organism and taxonomy information.
- Input file references.
- Protein identifiers and mappings.
- Enabled analysis modules.
- Provider configuration references.
- Execution history references.

Avoid storing secrets or API credentials directly in the project manifest.

### Protein identity

Use an internal canonical protein ID for storage.

Keep separate records for:
- Original input identifier.
- Resolved external identifiers.
- Accepted identifier mappings.
- Original sequence.
- Retrieved reference sequences.
- Sequence version and checksum.

Never discard original input identity or sequence.

## 5. Project Relocation

Users should be able to select a project folder when opening or creating a project.

If the project location is changed, the application should:
1. Validate the destination.
2. Check available storage and permissions.
3. Copy the project contents.
4. Verify essential files and project manifest.
5. Update the active project location.
6. Remove the original only after successful verification, if the user chooses to do so.

A failed move must not leave the project in an inconsistent state.

## 6. Checkerboard and Execution Controller

The checkerboard is the primary analysis control panel.

- Rows represent proteins.
- Columns represent analysis tests.
- Cells represent individual protein-test executions.

### Execution states

Support at least:
- Not started.
- Running.
- Completed with results.
- Completed with no data.
- Failed.
- Skipped.

A successful request returning no biological data is a completed execution, not a failure.

### Execution controller responsibilities

The central controller owns:
- Sequential execution.
- Queue management.
- Duplicate execution prevention.
- Progress events.
- Cancellation where supported.
- Retry.
- Logs.
- Result persistence.
- Restart recovery.

V1 allows one active analysis execution at a time.

While one test is running, disable other play buttons. Future versions may introduce controlled parallel execution.

### Cell interaction

- Not started: show play action.
- Running: show stage-by-stage progress.
- Running cell selected: open execution log.
- Completed: show success status.
- Completed cell selected: open its results.
- Failed: show failure status and retry option.

When rerunning a completed test, preserve the previous successful result until the new execution succeeds.

## 7. Analysis Module Contract

Each analysis module should define:
- Unique module identifier.
- Display name.
- Version.
- Input requirements.
- Supported organism or sequence types.
- Provider dependencies.
- Execution method.
- Result schema.
- Output location.
- Error handling.
- Optional configuration parameters.

Modules should not directly manipulate the checkerboard UI.

The application core communicates execution events to the presentation layer.

## 8. Provider Architecture

Separate analysis logic from data-source integrations.

A provider adapter should define:
- Provider identity and version.
- Supported operations.
- Accepted identifier types.
- Accepted sequence or structure inputs.
- Organism compatibility.
- Authentication requirements.
- Rate limits.
- Submission method.
- Status-checking method.
- Result retrieval.
- Error mapping.

Provider selection should be configurable where multiple providers support the same analysis.

### Evidence preservation

Preserve provider-specific evidence rather than forcing all sources into one interpretation.

Examples include:
- Experimental interaction evidence.
- Computationally predicted interactions.
- Curated annotations.
- Predicted residue-level scores.
- Structure-derived observations.

Keep the original response where appropriate, along with the normalized representation.

## 9. Shared Result and Provenance Model

All modules should produce normalized results that can be consumed by:
- Protein dossiers.
- Project-level analysis.
- Reports.
- Structural visualization.
- Export functions.

Each result should record, where applicable:
- Protein internal ID.
- Original and resolved identifiers.
- Sequence checksum/version.
- Analysis module and version.
- Provider and provider version.
- Execution timestamp.
- Parameters.
- Result status.
- Evidence category.
- Source identifiers.
- Raw response reference.
- Normalized result reference.

Predicted, curated and experimentally observed evidence must remain distinguishable.

## 10. Shared 3D Viewer

Use one Three.js-based viewer.

The viewer should consume normalized structural and residue-annotation data rather than provider-specific raw responses.

### Annotation layers

Potential layers include:
- Protein domains.
- Binding sites.
- Transmembrane regions.
- PTMs.
- Disorder regions.
- Secondary structure.
- Functional sites.
- Predicted binding pockets.
- Ligand positions.

Each layer should support visibility and appropriate provider selection.

### Residue mapping

Implement an explicit sequence-to-structure mapping service.

It must handle missing residues, chain differences, isoforms, partial coverage and numbering differences.

### Exports

Support:
- GLB export.
- PNG export at user-selected resolution.

The exported scene should preserve the visible structural representation and annotation layers as far as the selected export format allows.

## 11. Project-Level Analysis

Project-level analysis must be distinct from per-protein tests.

Examples:
- GO aggregation.
- Pathway aggregation.
- Protein counts per pathway.
- Summary reports.
- Future CD-HIT clustering.

Do not force project-level operations into individual checkerboard cells.

## 12. External Extension Architecture

### Objective

Design the core so that external analysis services can be connected in future releases without embedding their implementation into the desktop application.

**Custom Dockerized workers and developer extensions are not V1 deliverables.**

### Future extension types

The architecture should anticipate:
- Existing REST APIs.
- Webhook-based services.
- Remote asynchronous workers.
- Local worker processes.
- Dockerized services.
- Developer-defined JSON-based plugins.

### Developer extension manifest

A future extension should provide a machine-readable manifest describing:

- Extension name and unique identifier.
- Version.
- Description.
- Developer information.
- Supported operations.
- Accepted input schema.
- Expected output schema.
- Endpoint configuration.
- Authentication requirements.
- Execution mode.
- Timeout and resource requirements.
- Compatibility information.

### Input contract

The extension interface should support standardized inputs such as:
- Protein identifiers.
- Organism and taxonomy.
- Amino acid sequences.
- Sequence metadata.
- Structure references or files.
- Residue annotations.
- Analysis parameters.
- Project context where explicitly permitted.

Extensions should declare exactly which input types they accept.

### Output contract

The interface should support:
- Structured result data.
- Normalized annotations.
- Residue-level results.
- Scores and confidence values.
- Evidence and source metadata.
- Output file references.
- Execution status.
- Error information.

Outputs should identify the sequence or structure version to which they apply.

### Worker execution model

The future worker interface should support:
- Job submission.
- Job identifier.
- Status retrieval.
- Progress reporting.
- Result retrieval.
- Error reporting.
- Optional cancellation.

Both synchronous and asynchronous execution should be supported where appropriate.

### Security and validation

Future extensions must be treated as external services.

The core should validate:
- Manifest schema.
- Input schema.
- Output schema.
- Endpoint configuration.
- Authentication handling.
- Timeouts.
- Returned file references.
- Result provenance.

Do not execute arbitrary extension code inside the core application.

### V1 requirement

V1 should establish clean internal boundaries between modules, providers and the execution controller. The developer extension registry, manifest loader and external worker runtime can be implemented later.

## 13. Reliability and Recovery

The application should:
- Persist execution state.
- Preserve previous successful results during retries.
- Handle provider timeouts and failures.
- Distinguish empty results from failed requests.
- Record errors with actionable details.
- Avoid duplicate submissions where possible.
- Recover project state after application restart.
- Preserve raw responses when appropriate.

## 14. Offline and Network Behaviour

Project data and previously retrieved results should remain accessible without an active internet connection.

Network-dependent analyses should clearly indicate when a provider cannot be reached.

Caching should reduce unnecessary repeated requests while preserving the ability to refresh results.

Do not imply that remote prediction services can run offline.

## 15. Architecture Constraints

- Windows-first.
- Tauri desktop application.
- HTML/CSS/JavaScript presentation.
- Three.js shared viewer.
- Modular scientific analysis.
- Provider-independent execution.
- Project-contained data.
- Relative internal paths.
- No embedded Docker worker requirement in V1.
- No AI extraction requirement in V1.
- Extensible provider and result contracts.
- Explicit provenance and evidence types.