# VanillaWASM

## Idea

VanillaWASM is a GitHub-hosted project for building and maintaining a reusable collection of WebAssembly modules generated from JavaScript functions and standard built-in operations.

The repository provides the conversion environment, automated processing workflow, output catalogue, status reporting, and documentation. A separate local looper discovers the JavaScript reference inventory, submits conversion tasks, and monitors their results.

## Problem

JavaScript developers have no simple, curated library of precompiled WebAssembly equivalents for commonly used JavaScript operations. Converting and validating functions individually is repetitive, and a long-running conversion campaign should not depend on one local process or one GitHub Actions job.

## Proposed solution

- Include or retrieve the selected `js2wasm` converter in a reproducible, version-pinned way.
- Provide GitHub Actions workflows that process submitted conversion tasks.
- Expose a documented GitHub API dispatch endpoint that the local looper can call.
- Store generated `.wasm` modules, metadata, test results, and persistent task statuses in predictable repository paths.
- Publish a machine-readable JavaScript reference inventory for the local looper.
- Document how another developer or AI agent can replace or adapt the converter while preserving the input/output contract.

## Reference inventory

Use the MDN JavaScript Reference as the authoritative discovery starting point:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference

The full inventory must be generated from the official MDN content source, not manually embedded in this Build-Seed. The AI implementing the repository must create a repeatable inventory-generation process and publish its output at a stable, documented raw-file URL for the local looper to retrieve.

The inventory should cover the JavaScript language reference and standard built-in objects, while clearly distinguishing ECMAScript built-ins from browser and other host APIs. Each discovered item should be classified for conversion suitability; discovery does not imply that the converter supports it.

## Scope

### Included
- Converter setup/vendor integration and version tracking.
- GitHub Actions processing workflows.
- Submission and status-query interface.
- Persistent task status and conversion metadata.
- Predictable module output directory structure.
- MDN-derived machine-readable reference inventory.
- Usage, webhook setup, API contract, limitations, and contributor documentation.

### Excluded
- A local desktop application or GUI.
- A local controller/looper implementation.
- Uploading local files through the controller.
- Downloading generated WASM files through the controller.
- A promise that every JavaScript feature can be translated to WASM.
- Automatic replacement of JavaScript in arbitrary websites or applications.

## Intended outcome

A developer clones or forks VanillaWASM, configures the repository's GitHub Actions and credentials, and uses a separate local looper to submit text-based tasks. The looper only needs task status and output paths; generated files remain in the GitHub repository.
