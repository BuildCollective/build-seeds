# ConfigExe — Architecture

## 1. Architectural goals

The architecture must support three evolutionary stages without requiring a rewrite:

1. CLI compiler for Config Projects.
2. VB6-inspired visual editor for Config Projects.
3. Full EXE Builder with JavaScript/Python programming.

The first stage must remain small. Future extensibility is achieved through clear boundaries and a stable project model, not by implementing future features prematurely.

### Mandatory constraints
- Initial target: Windows desktop.
- Generated application: one EXE.
- No mandatory external configuration or asset files at runtime.
- No Python or Node.js installation required on the end user's machine.
- Config mode has no arbitrary user code.
- GUI editor and CLI use the same schema/compiler.
- Full-code mode is a separate project type.
- Build failures must be explicit and diagnosable.

## 2. High-level architecture

```text
                    AUTHORING
        ┌───────────────────────────────┐
        │ CLI input (JSON)              │
        │ Future visual editor          │
        │ Future code editor            │
        └───────────────┬───────────────┘
                        │
                        ▼
              PROJECT MODEL / IR
        ┌───────────────────────────────┐
        │ Project metadata              │
        │ Screens and layout             │
        │ Components and properties      │
        │ Events and actions              │
        │ Asset references                │
        │ Project type and code modules   │
        └───────────────┬───────────────┘
                        │
                        ▼
                 VALIDATION
        ┌───────────────────────────────┐
        │ Schema validation              │
        │ Component registry validation  │
        │ Action registry validation     │
        │ Reference and asset validation │
        │ Packaging/security checks      │
        └───────────────┬───────────────┘
                        │
                        ▼
                  COMPILER
        ┌───────────────────────────────┐
        │ Resource processing            │
        │ Internal representation        │
        │ Runtime and resource packaging │
        │ Windows executable generation  │
        └───────────────┬───────────────┘
                        │
                        ▼
                  SINGLE EXE
        ┌───────────────────────────────┐
        │ Application host               │
        │ Embedded project data          │
        │ Embedded assets                │
        │ Required runtime resources     │
        │ Windows metadata and icon      │
        └───────────────────────────────┘
```

## 3. Recommended subsystem boundaries

### 3.1 CLI frontend

Responsibilities:
- Parse command-line arguments.
- Read the input JSON file.
- Resolve paths relative to the configuration file.
- Select the output path.
- Invoke validation and compilation.
- Report success or actionable errors.
- Return meaningful process exit codes.

Initial commands:
- `configexe --input config.json --output MyApp.exe`
- `configexe --validate config.json`
- `configexe --version`
- `configexe --help`

Accept `.txt` as an alternate extension only if its contents are valid JSON. The parser and schema must be identical.

Do not add an interactive terminal editor, scripting shell, or project wizard to the first CLI release.

### 3.2 Project schema and internal representation

The project model is the most important long-term architectural boundary.

The JSON file is the initial serialized representation of a Config Project. The future visual editor should construct the same model in memory and save it as JSON. The compiler consumes the model, not a text-specific implementation.

The model should support:
- Schema version.
- Project type (`config` or future `full`).
- Application metadata.
- Window settings.
- Screens.
- Component definitions.
- Stable component IDs and human-readable names.
- Component type and properties.
- Event definitions.
- Ordered action lists.
- Asset references.
- Viewer configuration.
- Optional future code modules, explicitly rejected in Config mode.

Use stable IDs for references. Names are for readability and can be changed without breaking references. Enforce unique names within a documented scope.

Version the schema from the first release. Include migration/version policy before changing incompatible structures.

### 3.3 Component registry

A registry defines each supported component:
- Type identifier.
- Display name.
- Allowed properties.
- Property types and defaults.
- Required properties.
- Supported events.
- Asset types accepted.
- Runtime implementation mapping.
- Validation rules.

The CLI must reject unknown component types and invalid properties. Do not silently ignore misspelled properties.

Initial component candidates:
- Window/application surface.
- Screen.
- Panel.
- Tab container and tab.
- Button.
- Text label.
- Image viewer.
- Image overlay/layer.
- Hotspot.
- Popup.
- Audio player.
- Video player.
- HTML viewer.

Implement only the components needed for a coherent first release. Do not attempt to deliver the entire candidate list at once.

### 3.4 Event and action registries

Events describe when an interaction occurs. Actions describe the fixed operation performed.

Initial event candidates:
- `click`
- `double_click`
- `mouse_enter`
- `mouse_leave`
- `change`
- `load`
- `startup`

Initial Config-mode action candidates:
- `play_audio`
- `pause_audio`
- `stop_audio`
- `play_video`
- `load_image`
- `show_layer`
- `hide_layer`
- `toggle_layer`
- `show_popup`
- `close_popup`
- `load_html`
- `open_url`
- `open_file`
- `launch_app`
- `switch_tab`
- `navigate_screen`
- `close_app`

Keep the action list small and safe. Add an action only when its target semantics, parameters, error handling, and security implications are defined.

An event may contain an ordered list of predefined actions. This allows a button to play audio and then show a popup without introducing general-purpose programming.

Do not implement arbitrary conditional expressions, loops, formulas, user-defined functions, or code execution in Config mode.

### 3.5 Asset manager

Responsibilities:
- Resolve asset paths relative to the project/config file.
- Validate that files exist and are readable.
- Detect unsupported file types.
- Avoid duplicate resource inclusion where practical.
- Assign stable internal resource IDs.
- Package resources into the output.
- Preserve required relative relationships for HTML/CSS/JS resource references.
- Produce a build manifest for diagnostics and reproducibility.

Security:
- Reject path traversal outside the project root by default.
- Provide an explicit, documented external-resource policy if needed.
- Never silently include arbitrary files from parent directories.
- Treat remote URLs as external online resources, not local embedded assets.
- Avoid executing HTML scripts in a privileged host context.

### 3.6 Runtime

The runtime renders the compiled project and executes the fixed Config action registry.

Responsibilities:
- Create the application window.
- Load embedded project data.
- Instantiate screens and components.
- Apply properties and layout.
- Dispatch component events.
- Execute predefined actions.
- Load embedded resources.
- Handle application shutdown and runtime errors.

The runtime must not require the original JSON file. It must not expose a built-in project editor.

Keep the runtime independent from the CLI. The CLI builds applications; the runtime executes them.

## 4. Single-EXE packaging strategy

The generated application must be a single distributable EXE. No companion asset directory, config file, or portable folder is permitted.

The engineering implementation may use an embedded-resource archive or executable resource section. If runtime files must be extracted for a framework to load them, extraction must happen automatically into a controlled temporary/cache location. This does not create a user-managed portable-folder distribution.

### Runtime dependency challenge

A single EXE does not automatically eliminate operating-system runtime requirements.

Investigate and document:
- The selected Windows UI framework's deployment model.
- WebView2 availability and fixed-runtime packaging options.
- Whether a fixed WebView2 runtime can be embedded and extracted.
- The size impact of embedded runtime files.
- Native library dependencies.
- Antivirus/SmartScreen implications.
- Temporary extraction permissions and cleanup.

Do not assume the WebView2 Evergreen Runtime is installed. Do not silently download it at application startup. If a self-contained fixed runtime is too large or impractical, present the trade-off clearly before changing the single-EXE requirement.

### Packaging requirements
- One output EXE.
- Embedded project representation.
- Embedded declared assets.
- Embedded runtime dependencies where technically feasible.
- Application icon.
- Windows version resources: product name, file description, company, author where supported, version, copyright.
- Optional Authenticode signing support as a separate release feature.
- No editable configuration exposed beside the EXE.

The runtime may use a per-user data directory for future writable application data. Such data is not part of the required application package.

## 5. Branding and splash screen

Project metadata should include:
- `name`
- `author`
- `company`
- `description`
- `version`
- `copyright`
- `icon`
- `splash`
- `window_title`
- `startup_screen`
- `theme`

Validate icon and splash file formats. Define splash sizing, scaling, transparency, and display duration. Avoid blocking application startup indefinitely.

Do not conflate author/company metadata with verified publisher identity. Signing requires a certificate.

## 6. HTML viewer architecture

HTMLViewer is a first-class component because it allows users to display richer interfaces and content without expanding the native component library indefinitely.

Viewer modes:
1. Full-window viewer.
2. Embedded rectangular panel.
3. Floating viewer, if supported by the selected window architecture.

Configuration properties:
- Component ID/name.
- Bounds or layout constraints.
- Local HTML entry file or remote URL.
- Initial visibility.
- Z-order/layering where applicable.
- Background and border.
- Navigation policy.
- Allowed host bridge capabilities.

Buttons may invoke `load_html` or `open_url` targeting a viewer ID. Define whether loading a new page replaces the current page or creates a new viewer.

### Web security
- Do not expose unrestricted native filesystem or process-launch functions to page JavaScript.
- Use an explicit allowlisted host bridge.
- Distinguish trusted packaged local HTML from remote websites.
- Restrict navigation and external protocol handling.
- Treat HTML/JS supplied by a project author as executable content.
- Document that remote URLs require connectivity.
- Do not claim that remote web content is offline or embedded.

WebView2 is a candidate for Windows HTML rendering. Validate its deployment and licensing requirements before finalising the stack.

## 7. Future visual editor

The visual editor is a later frontend to the same project model and compiler.

VB6-inspired workspace:
- Toolbox.
- Design surface/form designer.
- Project explorer.
- Properties panel.
- Events/actions panel.
- Build/preview controls.
- Output and diagnostics.

Config mode interactions:
- Drag a component from Toolbox to the design surface.
- Draw or resize its bounds.
- Select it to edit properties.
- Choose an event.
- Choose a predefined action from a dropdown.
- Fill in action-specific parameters.
- Save the project model as JSON.
- Preview and build using the common compiler.

Do not make the editor a separate compiler. Do not create a second project schema for the GUI.

## 8. Future Full EXE Builder architecture

Full mode uses the same project model, visual designer, component registry, and compiler pipeline, with additional code modules and runtimes.

### Language responsibilities

| Technology | Intended responsibility |
|---|---|
| HTML | Web-based component structure and content |
| CSS | Web component styling |
| JavaScript | UI interaction, browser-side events and state |
| Python | Host-side processing, file operations, data work and computation |
| Native host | Windows window lifecycle, component hosting and OS integration |

These are deliberate defaults, not restrictions preventing later language support.

### Runtime separation

Do not attempt to run Python inside the WebView JavaScript context.

Recommended conceptual separation:
- Native application host.
- WebView-based UI and JavaScript runtime.
- Managed embedded Python runtime.
- Typed message bridge.
- Component/event dispatcher.

Python and JavaScript communicate through explicit messages and exposed capabilities, not arbitrary direct access to each other's runtime internals.

Example message envelope:

```json
{
  "type": "component.update",
  "source": "python",
  "target": "status_label",
  "payload": {
    "text": "Report ready"
  }
}
```

This is illustrative protocol structure, not a requirement to expose this exact message format to Config-mode users.

### Full-mode programming model

Future Full Projects may support:
- Component event handlers.
- Application modules.
- Variables and shared state.
- Functions.
- JavaScript and Python source modules.
- Calls from JS to approved Python functions.
- Events/messages from Python to UI components.
- Logging and debugging.
- Breakpoints and variable inspection in a later milestone.

Define a stable event lifecycle and component API before enabling user code.

### Python packaging

A Python-enabled EXE must include an appropriate Python runtime and selected dependencies. Do not assume Python installed on the user's computer.

Requirements:
- Define a supported Python version.
- Include only declared dependencies.
- Provide dependency locking.
- Support native wheels and their DLL dependencies where feasible.
- Detect unsupported packages at build time.
- Do not promise compatibility with every Python package.
- Avoid requiring network downloads on the end-user's machine.
- Explain executable-size impact.

### JavaScript packaging

JavaScript should run in the selected WebView/browser engine or another explicitly selected engine. Avoid adding multiple JS runtimes without a use case.

The build must package local HTML/CSS/JS resources and preserve their relative references. Remote URLs remain remote.

## 9. Security and trust model

Config mode is intentionally constrained, but actions still have security implications.

- `launch_app` and `open_file` must have explicit parameter rules.
- Avoid arbitrary command-line strings or shell execution.
- Validate local paths and document permitted scope.
- Treat URLs as untrusted input.
- Do not expose unrestricted file-system access to HTML.
- Do not execute arbitrary scripts in Config mode.
- Full-mode user code is intentionally executable and must be treated as trusted developer code, not sandboxed code.
- Explain that packaging code into an EXE does not make it safe.
- Do not store credentials or secrets directly in the project configuration.
- Avoid telemetry and network calls unless explicitly approved as a product feature.

## 10. Technology selection process

Do not blindly commit to a stack before validating the hard constraints.

The chosen stack must be assessed against:
- Windows-only initial target.
- Single-EXE output.
- Embedded HTML viewer.
- Custom component rendering.
- Good visual designer ergonomics.
- Runtime startup speed.
- Executable size.
- Python embedding feasibility.
- JS/Python bridge feasibility.
- Native Windows metadata and icon support.
- Licensing and redistribution requirements.
- Build reproducibility and CI support.

Produce a short architecture decision record comparing realistic candidates. Prefer the smallest stack that can satisfy the requirements. Do not introduce Rust, Tauri, Electron, Qt, or another framework merely because it is familiar; justify the choice with a working packaging proof.

## 11. Testing architecture

Test each boundary independently:
- Schema parsing and versioning.
- Component property validation.
- Event validation.
- Action validation.
- Asset resolution and path security.
- HTML local resource loading.
- Runtime component creation.
- Event dispatch.
- Action execution.
- EXE metadata and icon.
- Single-file packaging.
- Execution on a clean Windows environment without development tools.
- No dependency on the source config or asset directory after build.
- Startup and cleanup when embedded resources are extracted.

A successful compiler exit code is not sufficient proof. Launch the generated EXE and verify representative functionality.
