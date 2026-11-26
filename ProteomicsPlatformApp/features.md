# ProteomicsPlatformApp — Feature Specification

## 1. Scope and terminology

The application analyses already identified proteins. Each feature below is classified by its intended implementation phase.

- **V1:** Included in the initial release.
- **Optional V1:** Supported but disabled by default or dependent on provider availability.
- **Later:** Reserved for a subsequent release.

Provider names are candidates, not guarantees of integration. Availability, API access, terms of use, organism compatibility and service limits must be checked before implementation.

---

## A. Protein Identification and Annotation

| ID | Feature | Scope | Phase |
|---|---|---|---|
| A.1 | Protein identity and resolution | Resolve supplied identifiers using selected databases and BLAST candidates. User confirms mappings. | V1 |
| A.2 | Sequence management | Import identifier lists or multi-FASTA; preserve original headers and sequences; allow editing. | V1 |
| A.3 | Protein properties | Calculate length, molecular weight, theoretical pI, amino acid composition, instability index, aliphatic index, GRAVY, charged residues and aromaticity. | V1 |
| A.4 | Functional annotation | Retrieve UniProt functional annotations when a UniProt accession is supplied or accepted by the user. | V1 |
| A.5 | Protein family | Retrieve family information through the selected annotation authority, including UniProt where applicable. | V1 |
| A.6 | Domain architecture | Retrieve existing annotations or submit sequences to InterProScan. | V1 |
| A.7 | Promoter analysis | Manual checklist or user-supplied promoter sequence. Automatic promoter retrieval is deferred. | Later |
| A.8 | Enzyme and pathway annotation | EC numbers, KEGG enzyme identifiers and pathway associations. Support project-level aggregation and KGML Studio export. | V1 |
| A.9a | Homology analysis | Compare against a user-selected organism with configurable coverage and domain requirements. | Later |
| A.9b | Sequence redundancy | Project-level CD-HIT clustering with configurable identity and coverage thresholds. Retain all original proteins. | Later |
| A.9c | Orthology analysis | Evolutionary orthology identification using suitable resources. | Later |

### A.1 Identity resolution rules

- Preserve the original identifier as the primary input identity.
- Do not automatically replace it with a UniProt accession.
- Retain multiple candidate matches.
- Allow users to accept, reject or manually replace candidates.
- Record the mapping and its source.
- Only use a mapped UniProt accession for downstream UniProt annotation after user acceptance.

Potential resources include NCBI BLAST, UniProt and organism-specific databases such as TAIR.

### A.2 Sequence handling

Two input modes:

1. Identifier list through CSV, TSV or Excel.
2. Multi-FASTA import.

Preserve original headers and sequences. Keep retrieved reference sequences separate from original input sequences because isoforms, variants, partial coverage and database versions can differ.

Allow individual sequence editing in the protein dossier.

### A.3 Protein properties

Calculate properties from the selected sequence version. Store the sequence checksum and calculation provenance.

### A.6 Domain architecture

Support two acquisition methods:

- Existing UniProt domain annotations.
- Sequence-based InterProScan analysis.

Distinguish InterPro annotation retrieval from an actual InterProScan sequence submission. Retain domain accessions, boundaries, source and overlapping annotations.

### A.8 Pathway annotation

Store individual protein enzyme and pathway associations. Provide project-level aggregation and prepare pathway-mapping data for the user's KGML Studio companion application.

Expression values, if imported, may be used to classify proteins as upregulated, downregulated, mixed or unavailable for pathway colouring. The application does not calculate differential expression.

---

## B. Functional and Biological Analysis

| ID | Feature | Scope | Phase |
|---|---|---|---|
| B.1 | GO analysis | Direct and homolog-derived GO annotations; project-level distribution and protein lookup. | V1 |
| B.2 | Pathway mapping | Individual protein associations and project-level pathway aggregation. | V1 |
| B.3 | Subcellular localization | Multiple selectable predictors; retain individual predictions and scores. | V1 |
| B.4 | Transmembrane analysis | Multiple selectable predictors, configurable consensus and structural visualization. | V1 |
| B.5 | Secondary structure | Predicted residue-level secondary structure; structure-derived observations kept separate. | V1 |
| B.6 | Disorder analysis | Residue-level disorder scores and regions from selected resources. | V1 |
| B.7 | PTM analysis | Curated and predicted post-translational modifications. | V1 |
| B.8 | Protein family | Covered by A.5; no duplicate analysis module. | Covered |
| B.9 | Functional sites and binding pockets | Known binding-site retrieval and optional predicted pocket analysis. | Optional V1 |

### B.1 GO analysis

Support:
- Direct GO annotations from UniProt or the selected source.
- GO annotations derived from BLAST-related homolog proteins.

Preserve GO ID, term, ontology category (BP/MF/CC), evidence code, source, associated accession and direct-versus-homolog provenance.

Project-level views:
- GO term counts and percentages.
- BP, MF and CC distributions.
- GO-level selection.
- Pie and bar charts.
- Selecting a term displays associated proteins.

This is descriptive annotation distribution, not statistical GO enrichment analysis.

### B.2 Pathway mapping

Provide individual protein pathway associations and project-level aggregation.

A protein may belong to multiple pathways. Pathway protein counts therefore need not sum to the total protein count.

Avoid duplicating the pathway data retrieval already performed under A.8.

### B.3 Subcellular localization

Use organism-appropriate predictors. Candidate services include LOCALIZER, Plant-mSubP, WoLF PSORT, DeepLoc, TargetP, PSORTb and CELLO, subject to compatibility and availability.

Retain each predictor's native result and score semantics. Do not force a unified verdict in V1.

Provide:
- Comprehensive Excel report.
- HTML report with predictor selection.
- Individual protein results.

A unified consensus protocol is deferred.

### B.4 Transmembrane analysis

Candidate providers include DeepTMHMM, Phobius, TOPCONS and CCTOP.

Support:
- Individual server results.
- Configurable consensus threshold.
- Transmembrane region boundaries.
- Topology and orientation where available.
- Separate signal peptide annotations.
- Provider-specific structural visualization.

Do not assume sequence residue positions equal structure residue numbering. Use sequence-to-structure mapping.

### B.5 Secondary structure

Use an external prediction service initially. JPred is the first candidate; PSIPRED may be added after integration validation.

Output residue position, amino acid, predicted helix/strand/coil state and provider scores where available.

Structure-derived secondary structure must be labelled separately from predictions.

### B.6 Disorder analysis

Candidate providers:
- IUPred3 and ANCHOR2.
- MobiDB.
- flDPnn.

Retain continuous scores, predicted regions and evidence provenance. Predicted disorder must not be presented as experimentally confirmed disorder.

### B.7 PTM analysis

Support two distinct evidence categories:

1. Curated or experimentally reported PTMs from UniProt and selected databases.
2. Predicted PTM sites from selectable prediction services.

NetPhos is a candidate phosphorylation predictor. Other PTM predictors should be added only after verifying service availability and access conditions.

Store modification type, residue, position, prediction score, evidence type, source and sequence version.

Predicted and experimentally reported PTMs must remain distinguishable.

### B.9 Functional sites and binding pockets

Optional and disabled by default.

Support:
- Known binding-site annotations from suitable structure and protein resources.
- Predicted binding pockets using a local tool such as P2Rank.
- Pocket ranking, scores and lining residues.
- Visualization of experimentally observed ligand locations separately from predicted pockets.

A predicted pocket is not evidence that a particular ligand binds there.

---

## C. Protein Interactions

| ID | Feature | Scope | Phase |
|---|---|---|---|
| C.1 | PPI network retrieval | Selectable interaction-network providers. | V1 |
| C.2 | PPI query methods | Query by protein identifier or FASTA submission, according to provider support. | V1 |
| C.3 | Protein complex formation | Homodimer prediction through an external server submission. | V1 |
| C.4 | Protein–ligand interaction | Existing servers and structure submission through supported external services. | V1 |
| C.5 | Additional interaction analysis | Other interaction-analysis methods. | Later |
| C.6 | Protein–metabolite interaction | Small-molecule interaction information. | V1 |

### C.1–C.2 PPI

Provide a configurable server list so users can select the interaction resource.

Candidate providers may include STRING, BioGRID and IntAct, subject to supported query types and access conditions.

Preserve:
- Interaction partners.
- Evidence source and experimental method.
- Confidence or provider score.
- Organism.
- Original provider response and identifiers.

Do not homogenize fundamentally different evidence types into a single unsupported confidence scale.

### C.3 Homodimer prediction

Allow protein sequence or identifier submission to a compatible external prediction server.

Retain server identity, submission parameters, status and returned results.

### C.4 Protein–ligand interaction

Support existing compatible servers and structure submission.

A future Dockerized docking service may be connected through the extension interface, but custom Docker workers are not part of V1.

### C.6 Protein–metabolite interaction

Metabolites refer to small molecules. Preserve the distinction between known database-supported associations and predicted interactions.

---

## D. Structural Analysis

| ID | Feature | Scope | Phase |
|---|---|---|---|
| D.1 | 3D structure retrieval | Retrieve structures through UniProt-to-PDB mapping and AlphaFold. | V1 |
| D.2 | Shared 3D viewer | Common interactive viewer for structural and residue annotations. | V1 |
| D.3 | Structure metadata | Retrieve and display structure metadata. | V1 |
| D.4 | Structural coverage | Overlay coverage in viewer and provide a per-protein table. | V1 |
| D.5 | Ligand-bound structures | Retrieve and display ligand-bound structures. | V1 |
| D.6 | Binding-site information | Show binding sites alongside domains and identify their intersections. | V1 |
| D.7 | Structural visualization | Structural annotation layers and export. | V1 |

### Shared 3D viewer requirements

Use one shared viewer component rather than separate viewers for individual tests.

Support:
- Structure selection through a base-model dropdown.
- Structure loading and chain selection.
- Residue hover and selection.
- Multiple annotation layers.
- Layer visibility and opacity.
- Provider-specific annotation selection.
- Domain and binding-site visualization.
- Transmembrane regions, PTMs, disorder and secondary structure.
- Pocket surfaces and lining residues.
- GLB export.
- PNG export at a selected resolution.

### Residue mapping

Implement sequence-to-structure alignment and explicit residue mapping.

Handle:
- Missing residues.
- Multiple chains.
- Isoforms.
- Partial structural coverage.
- Different residue numbering conventions.

Never assume sequence position and PDB residue numbering are interchangeable.

### Structural coverage

Provide both:
- Visual coverage overlay in the 3D viewer.
- Tabular coverage information for each protein and structure.

### Binding sites and domains

Display binding-site regions and domain boundaries together. Allow users to inspect whether a binding site overlaps a domain, lies at a domain boundary or is outside annotated domains.

---

## E. Literature and Disease Association

| ID | Feature | Scope | Phase |
|---|---|---|---|
| E.1 | Publication search | Search publications; investigate Open Targets as an additional source. | V1 |
| E.2 | Publication metadata | Retrieve metadata through DOI and PubMed ID. | V1 |
| E.3 | Abstract retrieval | Retrieve abstracts through DOI and PubMed ID routing. | V1 |
| E.4 | Functional evidence extraction | AI-based extraction from literature. | Later |
| E.5 | Disease association | Human proteins only; retrieve existing database associations. | V1 |
| E.6 | Patent search | Integrate existing handlers if suitable. | Conditional V1 |

### E.1–E.3 Literature

Support publication discovery and retrieval of metadata and abstracts.

Use DOI and PubMed ID as supported lookup routes. Preserve identifiers and source provenance.

Investigate the Open Targets Platform as an additional publication-discovery and evidence resource, not as a replacement for dedicated publication metadata providers.

### E.4 Functional evidence extraction

Deferred.

Future AI-based extraction should identify functional claims and supporting evidence from papers. The architecture should allow an external extraction worker to be connected through a URL-based integration.

### E.5 Disease association

Human proteins only.

V1 should retrieve available disease associations from existing resources, including Open Targets Platform.

Direct AI-based extraction of disease associations from publications is deferred.

### E.6 Patent search

Include only if suitable existing APIs or integration handlers can be implemented reliably. Otherwise defer.

---

## F. Expression Information

| ID | Feature | Scope | Phase |
|---|---|---|---|
| F.1 | Tissue expression | Retrieve tissue-expression information from UniProt where available. | V1 |

No general expression-analysis or differential expression calculation is included.

---

## G. Project-Level Analysis

Project-level operations work across multiple proteins rather than individual checkerboard cells.

V1 should support:
- GO distribution and protein lookup.
- Pathway aggregation.
- Pathway export for KGML Studio.
- Summary statistics across proteins.
- Analysis completion and failure summaries.
- Exportable aggregate reports.

Later features may include CD-HIT clustering, broader homology analysis and additional cross-protein analyses.

---

## H. Data Management and Reporting

V1 should support:
- Project-contained input and output data.
- CSV and Excel exports where appropriate.
- HTML reports for interactive results.
- PNG and GLB structural exports.
- Execution history and logs.
- Provider and software provenance.
- Raw response retention where appropriate.
- Reproducible analysis parameters.
- Local caching of retrieved data.
- Recovery of project state after application restart.

PDF export and additional report formats can be added where they provide practical value.

---

## 2. V1 exclusions

The following are explicitly outside V1:

- Differential expression calculations.
- Mass spectrometry processing and protein identification.
- Promoter sequence retrieval and automated promoter analysis.
- Homology and orthology analysis.
- CD-HIT clustering.
- Unified localization consensus.
- AI-based functional evidence extraction.
- AI-based disease evidence extraction.
- Custom Dockerized analysis workers.
- Developer-defined external extensions.
- Additional interaction methods beyond the defined V1 scope.

The architecture should nevertheless anticipate future integrations.