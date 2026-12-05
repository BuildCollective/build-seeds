# VanillaWASM Architecture

## 1. High-level components

### A. Converter
- Integrate the selected `js2wasm` project into the repository or install it from its official upstream source.
- Pin a known revision/version; record the upstream URL, license, and local modifications.
- Keep converter-specific logic behind a small adapter so the processing workflow is not tightly coupled to one compiler.
- Do not claim arbitrary JavaScript can be compiled. Report unsupported syntax/features explicitly.

### B. GitHub Actions worker
- Receive task submissions through a documented GitHub API event.
- Validate and normalize the task payload.
- Run conversion, compatibility checks, and output validation.
- Save successful modules and metadata to the repository.
- Persist a terminal status for every task, including failures.
- Keep each task or small batch bounded; do not run the entire JavaScript inventory in one workflow job.

### C. Persistent repository data
Suggested layout (AI may refine it, but must document the final layout):

- `converter/` — vendored or integration files, if licensing permits.
- `.github/workflows/` — dispatch and processing workflows.
- `catalog/` — generated MDN-derived machine-readable inventory.
- `modules/<category>/<item>/<variant>/` — generated WASM and metadata.
- `tasks/<task_id>/` — persistent task request, status, and logs/diagnostics.
- `docs/` — usage, API contract, setup, and compatibility documentation.
- `scripts/` — inventory generation, conversion adapter, validation, and maintenance utilities.

Do not commit secrets, PATs, or other credentials.

## 2. Task submission and status interface

Use GitHub's repository dispatch API as the default submission mechanism unless the implementation documents a better supported option.

- Submission endpoint: `POST https://api.github.com/repos/{owner}/{repo}/dispatches`
- Event type: use a documented stable event name, such as `vanillawasm_convert`.
- Payload: include a unique `task_id`, the input text, optional category/reference metadata, and an optional batch identifier.
- The dispatch request is an API trigger, not a conventional arbitrary HTTP webhook receiver. Document the distinction accurately.
- The API response to a repository dispatch does not itself provide the conversion result. The worker must persist task status separately.

The repository must document:
- Exact submission URL and HTTP method.
- Required headers and accepted content type.
- Required and optional payload fields.
- Authentication and minimum token permissions.
- Success and error responses.
- How the caller obtains the task ID.
- The exact status-query URL and response format.

Use the GitHub Contents API or another documented GitHub API endpoint to retrieve a task's persisted status. The status-query mechanism must work after the Actions run has ended.

## 3. Standard task record

Every task must have a unique, stable `task_id`. Repeated submission of the same task ID must not silently create duplicate output or overwrite a successful result. Define whether a retry requires an explicit attempt/version identifier.

Persist at least:
- `task_id`
- `input`
- `status`
- `attempt`
- `submitted_at`
- `started_at`
- `completed_at`
- `output_paths` (array; empty when no output exists)
- `converter` and converter version
- `error_code` and `error_message` when applicable
- `validation_status`
- `source_reference` when supplied

Use a documented status vocabulary:
- `queued`
- `running`
- `success`
- `failed`
- `unsupported`
- `validation_failed`

Terminal states must be distinguishable from in-progress states. A failed or unsupported task must still have a persistent status record.

## 4. Output layout and metadata

Store each generated module under a predictable path derived from category and item identity. Avoid deriving filesystem paths directly from untrusted input; sanitize names and prevent path traversal.

For each output, store metadata describing:
- Original input and normalized function identity.
- Source/reference URL and relevant MDN page, if applicable.
- Converter name/version and build information.
- WASM path and module interface (exports, imports, input/output conventions).
- Compatibility test summary and known limitations.
- Generation timestamp and task ID.

The local looper does not download output. It only reads the status record and collects `output_paths`, which point to files in this repository.

## 5. MDN-derived reference catalogue

Generate a machine-readable catalogue from the official MDN content source. Use the MDN JavaScript Reference as the scope definition and MDN's content repository as the machine-readable source where appropriate:

- Reference landing page: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference
- Standard built-ins: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects
- MDN content repository: https://github.com/mdn/content

Do not assume that one MDN CDN URL is a complete, stable API for the entire reference. Prefer versioned or pinned source retrieval from the official MDN content repository, and document the source revision and refresh procedure. If a raw/CDN URL is used for distribution, verify it and publish the exact working URL in the README.

The catalogue should identify entries, category, canonical documentation URL, item kind (constructor, static method, instance method, property, statement, operator, syntax feature, etc.), and conversion classification. Include source revision/update date.

Keep ECMAScript built-ins separate from browser APIs and host-provided APIs. Do not classify every language construct as a standalone callable function.

## 6. Security and reliability

- Use least-privilege fine-grained PAT permissions and explain them.
- Never place PATs in workflow payloads, logs, committed config files, or generated artifacts.
- Use GitHub's automatically provided `GITHUB_TOKEN` inside Actions with minimum required permissions.
- Validate input size, task IDs, filenames, and payload schema.
- Use concurrency controls or serialized commits to avoid multiple workers racing to update the same branch.
- Make processing idempotent and safe to retry.
- Set bounded job timeouts and report timeout/failure states.
- Preserve diagnostic logs without exposing secrets.
- Add a manual workflow trigger for testing and recovery.

## 7. Converter replacement

The processing contract must remain converter-independent. A contributor or AI agent should be able to replace `js2wasm` with another compiler or an AI-assisted implementation stage without changing:
- Submission payload contract.
- Task ID and status model.
- Status-query interface.
- Output path reporting.
- Metadata and validation requirements.

Document which parts are converter-specific and which are mandatory repository contract.
