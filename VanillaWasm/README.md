# VanillaWASM

A GitHub Actions-based pipeline for generating, validating, cataloguing, and publishing WebAssembly modules for JavaScript operations.

## What this repository provides

- A reproducible `js2wasm` conversion environment.
- GitHub Actions workflows for remote task processing.
- A documented API dispatch mechanism for submitting conversion tasks.
- Persistent task status and output-path reporting.
- A structured WASM module directory.
- A machine-readable JavaScript reference inventory generated from MDN.

The local looper is a separate project. It retrieves the published inventory, submits text inputs, checks task status, and collects output paths. It does not upload local files or download generated WASM files.

## JavaScript reference source

Start with the [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).

The repository implementation must generate the complete machine-readable inventory from the official [MDN content repository](https://github.com/mdn/content), rather than embedding a manually curated list in this project specification.

The generated inventory must be published at a stable raw-file URL documented here after implementation. The local looper will retrieve that URL. Record the MDN source revision and inventory generation date so consumers can identify which reference snapshot they are using.

The inventory must distinguish:
- Standard ECMAScript built-ins and their members.
- Language syntax, statements, expressions, operators, functions, and classes.
- Browser APIs and other host-provided APIs, which are not automatically part of the JavaScript language itself.

An inventory entry is a discovery record, not a guarantee that it can be compiled to WASM.

## Setup

Follow the repository's converter setup guide after implementation. It must explain:
1. How the selected `js2wasm` source is obtained and pinned.
2. How its dependencies are installed.
3. How to run a local conversion smoke test.
4. How to enable the GitHub Actions workflows.
5. How to configure repository permissions and secrets.
6. How to test a task from the GitHub Actions interface.

The implementation must preserve upstream license notices if the converter is copied or vendored.

## Configure GitHub Actions and credentials

The implementation must provide a step-by-step guide for configuring the dispatch mechanism.

Recommended default:
- Use GitHub's repository dispatch API to trigger the workflow.
- Create a fine-grained PAT restricted to this repository.
- Grant only the permissions required by the documented dispatch and status-query operations.
- Keep the PAT outside the repository and out of workflow payloads and logs.
- Use the Actions-provided `GITHUB_TOKEN` inside the workflow with minimum required permissions.

The exact endpoint, HTTP method, headers, event type, payload, token permissions, and status-query URL must be documented by the implementation. Do not describe repository dispatch as a generic inbound webhook server: it is a GitHub API event trigger.

## Task lifecycle

The documented contract must support this lifecycle:

1. A caller submits one text task with a unique task ID.
2. GitHub accepts the dispatch request.
3. The workflow records the task as `queued` and then `running`.
4. The converter attempts compilation.
5. The workflow validates the output and records a terminal state.
6. The caller queries the persistent task record and reads its `output_paths`.

Required status values:
- `queued`
- `running`
- `success`
- `failed`
- `unsupported`
- `validation_failed`

The API documentation must define how to query status after the Actions run has ended. A successful dispatch response means only that the task was accepted for processing; it does not mean conversion succeeded.

## Output structure

Generated modules must be stored in predictable category/item paths. Each module must have adjacent metadata describing its source, converter version, module interface, validation result, and known limitations.

Task status records must persist independently of transient Actions logs. The caller needs repository-relative output paths only; it does not need the workflow to transfer files to the local machine.

## GitHub Actions behaviour

- Support dispatch-triggered processing and a manual test/recovery trigger.
- Process individual tasks or bounded batches.
- Do not run the complete JavaScript inventory in one long-running job.
- Make processing safe to retry and protect against duplicate submissions.
- Handle timeouts, unsupported syntax, conversion errors, and validation failures explicitly.
- Avoid concurrent commits racing on the same branch.

## Documentation required in this repository

The completed repository must include clear instructions for:
- Converter setup and version updates.
- GitHub Actions enablement.
- PAT creation and minimum permissions.
- Dispatch endpoint and request format.
- Status-query endpoint and response format.
- Task status meanings and retry rules.
- Module output paths and metadata.
- MDN inventory source, published URL, and refresh process.
- Known conversion limitations and compatibility validation.
- Replacing the converter without changing the processing contract.

## Important limitation

JavaScript is dynamic and includes browser/host APIs as well as language built-ins. The project must not claim that every MDN entry can be translated directly into WASM. Unsupported entries must remain visible in the inventory with an explicit classification and status; never silently substitute behaviour that is not equivalent.

## Project documents

- [Idea](idea.md)
- [Architecture](architecture.md)
- [Features](features.md)
- [Roadmap](roadmap.md)
