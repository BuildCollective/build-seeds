# ConfigExe — Visual Executable Builder

**Build Seed:** `ConfigExe-Visual-Executable-Builder`  
**Product:** ConfigExe  
**Category:** Windows desktop application builder  
**Initial delivery:** Command-line configuration-to-EXE compiler  
**Long-term direction:** VB6-inspired visual builder with optional full-code programming

## 1. Product summary

ConfigExe is a Windows desktop application builder for creating small, purpose-built utilities without requiring users to learn conventional software development.

Its first release accepts a declarative JSON configuration and produces a **single standalone Windows executable**. The configuration describes application metadata, screens, components, visual properties, assets, and a restricted set of predefined actions. The generated application embeds its configuration and required assets; end users do not receive or edit a separate configuration file.

The next major stage adds a visual, VB6-inspired editor. Users draw and position components, select them, edit properties, and assign predefined actions through dropdowns. The editor saves the same project model consumed by the compiler.

The long-term stage adds a second project type: a full-code executable project with component event handlers, application variables, functions, JavaScript, Python, HTML/CSS, debugging, and a controlled communication bridge between runtimes.

## 2. Core product promise

> Describe or visually assemble a small desktop utility, then build it into one branded Windows EXE.

ConfigExe is deliberately not intended to be a universal replacement for Visual Studio, VB6, Excel, database systems, or complex business software. Its strength is small, visual, event-driven applications that load and present content, navigate screens, play media, display HTML, and launch approved actions.

## 3. Product modes

### Mode A — Config Project

A no-code project mode using:
- A fixed component library.
- Predefined actions only.
- Property editing.
- Event-to-action assignment.
- No user-authored algorithms, formulas, loops, functions, or scripts.
- Single-EXE output.

The first CLI release implements this mode. The later visual editor provides the primary authoring experience.

### Mode B — Full EXE Project

A future programming mode using:
- The same visual designer and component model.
- Component-level event code.
- Application-level modules, variables, and functions.
- JavaScript and Python support.
- HTML/CSS/JavaScript content.
- Cross-runtime messaging through a documented bridge.
- Debugging and runtime diagnostics.
- Single-EXE output.

Mode B is a later product milestone. Do not implement it as part of the initial CLI release.

## 4. Non-negotiable product decisions

1. **Single EXE output only.** Do not offer a portable-folder distribution mode.
2. **No editable project configuration in the generated application.** The generated EXE embeds the compiled project representation and required assets.
3. **No sidecar assets required at runtime.** Images, audio, video, HTML, CSS, JavaScript snippets, icons, splash images, and other declared resources must be packaged into the EXE.
4. **Windows is the initial target.** Do not dilute the first release with cross-platform requirements.
5. **CLI/compiler first; visual editor later.**
6. **The visual editor and CLI must share one project schema and compiler.**
7. **Config mode is not a scripting environment.** Its actions come from a predefined registry.
8. **Full-code mode is a separate project type**, not an implicit expansion of Config mode.
9. **Do not make users write JSON to use the eventual visual editor.** JSON is the interchange/build representation, not the intended primary authoring interface.
10. **Do not claim that bundling an EXE guarantees publisher identity.** Authenticode signing is a separate optional release concern.

## 5. Initial CLI usage

Canonical command:

```text
configexe --input config.json --output MyApp.exe
```

`config.txt` may be accepted as an alternate filename, but its contents must still follow the same JSON syntax. Do not invent a second free-form text language.

Recommended initial commands:

```text
configexe --input config.json --output MyApp.exe
configexe --validate config.json
configexe --version
configexe --help
```

Add preview and inspection commands only when they have a clear implementation and test plan. Do not advertise unsupported commands.

## 6. Initial use cases

- Company information and resource launcher.
- Interactive product catalogue.
- Digital brochure and presentation kiosk.
- Employee information terminal.
- Training and onboarding application.
- Offline manual and documentation browser.
- Restaurant menu or simple product selector.
- Audio soundboard and announcement panel.
- Interactive map with image hotspots.
- Scientific illustration or educational viewer.
- Image-layer and before/after viewer.
- Local HTML dashboard or report viewer.
- Department, document, or website launcher.

These examples are content-centric utilities. ConfigExe does not supply their business algorithms or database backends.

## 7. Build principles

- Prefer a compact, dependable runtime over a broad framework.
- Keep the component registry, action registry, project schema, compiler, and runtime boundaries explicit.
- Validate all project input before packaging.
- Provide actionable errors with JSON path and line/column information where possible.
- Package resources deterministically and verify that every referenced asset is included.
- Keep the final application independent of the builder installation.
- Never require Python or Node.js to be installed on the end-user's computer.
- Do not silently download missing dependencies at application launch.
- Explain any operating-system runtime prerequisites honestly; the preferred target is self-contained execution.
- Treat external URLs as online resources, not embedded offline content.
- Keep the application runtime read-only with respect to its embedded project. Runtime user data, if later supported, must be stored separately in an application data directory.

## 8. Documentation map

- `idea.md` — product motivation, boundaries, users, and use cases.
- `architecture.md` — project model, compiler, packaging, runtime, and future editor/programming architecture.
- `roadmap.md` — phased implementation sequence, milestones, gates, and acceptance criteria.
- `features.md` — functional requirements and explicit exclusions.

## 9. Instructions to an AI development agent

Treat these files as the authoritative product brief. Before implementation:

1. Read all five Build Seed documents.
2. Inspect the repository and report its current state.
3. Identify existing code, constraints, and platform assumptions.
4. Propose a phased implementation plan aligned with `roadmap.md`.
5. Do not silently change the product's single-EXE requirement or two project modes.
6. Implement only the current approved phase. Do not start the future visual editor or full-code mode early.
7. Maintain a status document with completed work, current phase, known issues, tests, and next steps.
8. Add tests for schema validation, action validation, asset resolution, packaging, and generated-application behaviour.
9. Never claim a feature is complete without a reproducible test or documented verification.
10. Ask before making a product-level decision that conflicts with these documents.

The initial milestone is a working CLI compiler for Config Projects, not a mock-up, schema-only prototype, or generic GUI framework.
