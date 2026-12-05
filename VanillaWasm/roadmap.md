# VanillaWASM Roadmap

## Phase 1 — Repository foundation
- Establish repository structure and project documentation.
- Select and pin the `js2wasm` upstream revision.
- Review its license and determine whether it can be vendored or should be installed during workflow setup.
- Create a converter adapter boundary.
- Document known compiler constraints.

**Completion criteria:** A clean checkout can prepare the documented conversion environment reproducibly.

## Phase 2 — Processing contract
- Define task submission payload and validation rules.
- Define task IDs, idempotency, retry semantics, and status vocabulary.
- Define persistent task record format.
- Define output path and metadata conventions.
- Define status-query mechanism.

**Completion criteria:** A caller can submit a test task, obtain its task ID, and retrieve a persistent terminal status and any output paths.

## Phase 3 — GitHub Actions
- Add repository dispatch workflow.
- Add manual workflow trigger.
- Implement bounded task execution, timeout handling, and concurrency protection.
- Run conversion and validation.
- Persist success and failure records.
- Test recovery after failed/interrupted jobs.

**Completion criteria:** Tasks can be processed independently without relying on one long-running inventory loop.

## Phase 4 — MDN reference catalogue
- Retrieve the official MDN content source.
- Build an automated extractor for the JavaScript Reference scope.
- Generate a machine-readable inventory; do not hand-maintain a hardcoded function list.
- Separate built-ins, syntax/language features, and host APIs.
- Add item type, canonical URL, source revision, and conversion classification.
- Publish the inventory at a stable raw-file URL for the local looper.
- Document refresh and provenance.

**Completion criteria:** The local looper can retrieve a complete, versioned inventory from the published URL.

## Phase 5 — Validation and documentation
- Add representative conversion tests.
- Compare generated module behaviour with JavaScript reference behaviour where practical.
- Record unsupported cases distinctly.
- Test duplicate submissions, retries, malformed inputs, timeouts, and concurrent runs.
- Complete setup, webhook, API, output, and troubleshooting documentation.

**Completion criteria:** A new user can fork the repository, configure GitHub Actions and credentials, submit a task, and retrieve its status and output paths using the documented contract.

## Phase 6 — Future improvements
- Expand supported JavaScript coverage as the converter improves.
- Consider optional AI-assisted implementation for unsupported entries, always separately labelled and subjected to the same compatibility tests.
- Add scheduled MDN inventory refresh and change reporting.
- Consider alternative WASM compilers through the converter adapter.

Future improvements must not break the submission/status contract without an explicit versioned API change.
