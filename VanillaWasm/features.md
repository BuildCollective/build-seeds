# VanillaWASM Features

## 1. Converter integration
- Integrate the selected `js2wasm` upstream project.
- Pin and document its version/revision.
- Preserve upstream licensing and notices.
- Provide a converter adapter and clear diagnostics.
- Detect unsupported JavaScript features instead of silently changing their behaviour.

## 2. GitHub Actions automation
- Process tasks submitted through the documented dispatch API.
- Support a manual workflow trigger for testing and recovery.
- Process tasks independently or in bounded batches.
- Avoid a single workflow job for the entire catalogue.
- Validate generated files before accepting a task as successful.
- Commit or otherwise persist outputs and task records reliably.

## 3. Webhook/API contract
- Document the exact submission URL, method, headers, token permissions, event name, payload schema, and response.
- Provide a persistent status-query endpoint.
- Return a unique task ID for every accepted request.
- Support idempotent submission and explicit retry behaviour.
- Clearly distinguish dispatch acceptance from conversion completion.

## 4. Task status and output reporting
- Persist queued, running, success, failed, unsupported, and validation_failed states.
- Record timestamps, attempt count, converter version, diagnostics, and validation result.
- Record output paths as repository-relative paths.
- Keep status available after the workflow run ends.
- Ensure failures also produce status records.

## 5. WASM module catalogue
- Store generated modules in a predictable category/item directory tree.
- Store metadata alongside each module.
- Record module exports/imports and calling conventions.
- Record compatibility test outcomes and known limitations.
- Prevent unsafe or colliding output paths.

## 6. MDN reference inventory
- Generate a comprehensive machine-readable JavaScript reference catalogue from the official MDN content source.
- Cover the JavaScript Reference scope, including standard built-ins and language-reference sections.
- Keep browser/host APIs distinct from ECMAScript language features.
- Include canonical MDN URLs and item types.
- Classify conversion suitability and support status separately.
- Publish the generated catalogue at a stable URL that the independent local looper can retrieve.
- Document how to refresh the catalogue when MDN content changes.

## 7. Documentation
Provide documentation for:
- Repository setup and converter installation.
- GitHub Actions enablement and permissions.
- Creating/configuring the PAT.
- Enabling and testing the dispatch workflow.
- Exact submission and status-query requests.
- Input and output schemas.
- Status meanings and retry behaviour.
- Output directory structure.
- MDN inventory source and refresh process.
- Converter limitations and compatibility testing.
- Replacing the converter while preserving the contract.

## 8. Explicit non-features
- No local CLI/looper implementation in this repository.
- No GUI.
- No local file upload/download feature.
- No promise that every JavaScript function or language feature can be compiled.
- No automatic rewriting of arbitrary application source code.
