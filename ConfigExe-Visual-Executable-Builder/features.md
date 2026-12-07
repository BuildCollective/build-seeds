# ConfigExe — Feature Specification

This document distinguishes initial-release requirements from future capabilities. A feature marked **Future** must not be implemented in the initial CLI milestone unless explicitly promoted.

## 1. Priority definitions

- **P0 — Initial CLI:** Required for the first useful CLI compiler release.
- **P1 — Config expansion:** Required for a complete Config mode.
- **P2 — Visual Config Builder:** Required for the later visual editor.
- **P3 — Full EXE Builder:** Future programmable project mode.
- **Deferred:** Not currently planned.

## 2. Project and build features

| Feature | Priority | Requirement |
|---|---:|---|
| JSON configuration input | P0 | Parse a versioned JSON project |
| `.txt` JSON alias | P0 | Accept only if content is valid JSON |
| CLI input/output arguments | P0 | Build a named output EXE |
| Validation-only command | P0 | Validate without building |
| Actionable diagnostics | P0 | Show path and location where possible |
| Stable project schema | P0 | Include schema version |
| Project type field | P0 | Distinguish `config` and future `full` |
| Visual project creation | P2 | Build projects without hand-writing JSON |
| Full project code modules | P3 | Store and compile code modules |
| Single EXE output | P0 | No companion distribution folder |
| Embedded configuration | P0 | Runtime loads project data from EXE |
| Embedded local assets | P0/P1 | No mandatory sidecar asset files |
| Build manifest | P1 | Record included resources and build details |
| Reproducible build process | P1 | Document and test compiler output |
| Code signing | Deferred | Optional certificate-based signing |

## 3. Branding and window features

| Feature | Priority | Requirement |
|---|---:|---|
| Application name | P0 | Used in title and metadata |
| Author | P0 | Informational metadata |
| Company | P0 | Informational metadata |
| Description | P0 | Application description |
| Version | P0 | Version string |
| Copyright | P0 | Copyright metadata |
| EXE icon | P0 | Apply to generated executable |
| Window title | P0 | Configurable title |
| Initial window size | P0 | Configurable width and height |
| Startup screen | P1 | Select initial screen |
| Splash screen | P1 | Display configured image during startup |
| Theme | P1 | Small set of supported appearance presets |
| Custom publisher identity | Deferred | Requires actual code signing, not metadata alone |

## 4. Component features

### 4.1 Initial/core components

| Component | Priority | Description |
|---|---:|---|
| Window/application surface | P0 | Main desktop window |
| Screen | P0/P1 | Navigable application surface |
| Panel | P1 | Group and position components |
| Text label | P0 | Display static text |
| Button | P0 | Trigger configured event actions |
| Image viewer | P1 | Display local image |
| Popup | P1 | Display configured message/content |
| Tab container | P1 | Organise screens or content groups |
| HTML viewer | P1 | Display local HTML or remote URL |
| Image overlay/layer | P1 | Position an image over a base image |
| Hotspot | P1 | Invisible or visible interactive region |
| Audio player | P1 | Play, pause, stop audio |
| Video player | P1 | Play local/remote video where supported |
| Document viewer | Deferred | Add only after rendering approach is validated |
| Dropdown | P2 | Visual control; Config mode use must be explicitly defined |
| Toggle | P2 | Simple state control |
| Slider | P2 | Simple numeric control; no formula engine implied |

### 4.2 Component identity and properties

Every component must have:
- Stable ID.
- Human-readable name.
- Type identifier.
- Position and dimensions or a documented layout rule.
- Component-specific properties.
- Supported event list.
- Optional visibility state.
- Optional z-order/layer order.

Names must be unique in a documented scope. Stable IDs must survive rename and save/reopen operations.

### 4.3 Positioning and layout

Initial layout should support reliable absolute positioning:
- X and Y.
- Width and height.
- Z-order.
- Visibility.
- Parent/container relationship.

Define the coordinate system and scaling behaviour. Support high-DPI Windows displays. Do not assume that pixel coordinates will look identical at every DPI without a scaling policy.

Responsive/anchored layout may be added later if needed. Do not overbuild a web-style layout engine in the first release.

## 5. Events

Events are triggers, not code blocks in Config mode.

| Event | Priority | Typical components |
|---|---:|---|
| click | P0 | Button, hotspot |
| double_click | P1 | Image, button, hotspot |
| mouse_enter | P1 | Button, image, hotspot |
| mouse_leave | P1 | Button, image, hotspot |
| change | P1 | Toggle, dropdown, slider |
| load | P1 | Viewer, screen |
| startup | P1 | Application |

Only expose events that the component can genuinely produce.

## 6. Config-mode actions

Actions are predefined operations. Each action must have a defined parameter schema, supported target types, validation rules, runtime behaviour, and error behaviour.

| Action | Priority | Purpose |
|---|---:|---|
| play_audio | P1 | Play local or remote audio |
| pause_audio | P1 | Pause playback |
| stop_audio | P1 | Stop playback |
| play_video | P1 | Start video playback |
| load_image | P1 | Change image source in a viewer |
| show_layer | P1 | Show an image/component layer |
| hide_layer | P1 | Hide a layer |
| toggle_layer | P1 | Toggle layer visibility |
| show_popup | P1 | Display a configured popup |
| close_popup | P1 | Dismiss popup |
| load_html | P1 | Load HTML into a named viewer |
| open_url | P0/P1 | Open URL in default browser or configured viewer |
| open_file | P1 | Open a permitted local file |
| launch_app | P1 | Launch an explicitly configured executable |
| switch_tab | P1 | Activate a tab |
| navigate_screen | P1 | Navigate to another screen |
| close_app | P1 | Close application |

### Action rules
- Config mode supports only registered actions.
- Action parameters are declarative values, not executable expressions.
- An event may contain an ordered list of actions.
- The builder validates action parameters and targets.
- Unknown actions fail validation.
- Do not add generic shell/command execution.
- Do not add arbitrary filesystem access.
- Do not add conditionals, loops, formulas, or general scripting to Config mode.

## 7. Image layers and hotspots

This is a key ConfigExe use case.

### Image layers
- A base image can have multiple overlay images.
- Overlays use a documented coordinate space.
- Overlays can be shown, hidden, or toggled.
- Overlays may have their own events.
- The base image and overlay scaling must remain aligned.
- Support transparent image formats such as PNG.

### Hotspots
- Rectangular hotspot initially; circle/polygon may be added later.
- Can be invisible or visibly outlined in preview/editor.
- Supports hover and click events.
- Can show popup, play audio, switch image/layer, or navigate.
- Must support precise placement over an image.

## 8. HTML viewer

HTMLViewer is a major component, not merely an external browser shortcut.

Required properties:
- Name/ID.
- Bounds or parent container.
- Local HTML entry file or remote URL.
- Initial visibility.
- Background and border.
- Navigation policy.
- Optional viewer title.

Required behaviour:
- Load a packaged local HTML file.
- Preserve local relative CSS, JS, image, and font references.
- Load a remote URL when internet access is available.
- Accept a `load_html` action from a button.
- Accept `open_url` only according to configured navigation policy.
- Handle missing local files and navigation errors.

Security requirements:
- Do not expose unrestricted native APIs to page JavaScript.
- Restrict local-file access and host bridge capabilities.
- Treat remote pages as untrusted.
- Clearly distinguish local packaged content from remote content.

WebView2 is a candidate implementation. Verify its runtime packaging requirements and do not assume the Evergreen Runtime exists on every target PC.

## 9. Asset and packaging features

| Feature | Priority | Requirement |
|---|---:|---|
| Relative asset paths | P0 | Resolve relative to project root |
| Missing asset detection | P0 | Fail validation/build |
| Embedded images | P1 | Package image resources |
| Embedded audio | P1 | Package audio resources |
| Embedded video | P1 | Package supported video resources |
| Embedded HTML bundle | P1 | Include HTML and local dependencies |
| Duplicate asset handling | P1 | Avoid needless duplication where practical |
| Path traversal protection | P0 | Reject paths escaping project root by default |
| Single EXE | P0 | All required app resources embedded |
| Runtime extraction | P1 | Automatic internal extraction if framework requires it |
| User-managed companion folder | Not allowed | No portable-folder output |

## 10. CLI features

Initial:
- `--input`
- `--output`
- `--validate`
- `--help`
- `--version`

Requirements:
- Predictable exit codes.
- Useful diagnostics.
- No silent fallback for invalid settings.
- Output path handling.
- Clear distinction between validation and compilation.
- No GUI dependency.

Future:
- `--preview` only if a useful preview implementation exists.
- Additional inspection commands only when specified and tested.

## 11. Visual Config Builder features

Future P2 requirements:
- VB6-inspired desktop layout.
- Toolbox with component categories.
- Design surface.
- Drag-and-drop component placement.
- Draw-to-create controls where practical.
- Selection, move, resize, align, delete.
- Project explorer.
- Properties inspector.
- Event selector.
- Action dropdown.
- Dynamic action parameter editor.
- Asset picker.
- Preview.
- Save/open project.
- Build through shared compiler.
- JSON import/export.

The editor must not maintain a separate private project format that the CLI cannot consume.

## 12. Full EXE Builder features

Future P3 requirements:
- Explicit Full Project type.
- Component-level event code.
- Application-level modules.
- Variables and shared state.
- Functions.
- JavaScript editor/runtime.
- Python editor/runtime.
- HTML/CSS/JS snippets.
- Typed JS/Python communication bridge.
- Component API.
- Logging and runtime diagnostics.
- Debug console.
- Dependency collection and packaging.
- Syntax highlighting.
- Breakpoints and variable inspection as later enhancements.

Full-mode code is trusted executable developer code. Do not claim it is sandboxed merely because it is packaged into an EXE.

### Language responsibilities
- JavaScript: UI events, UI state, browser-side component behaviour.
- Python: host-side processing, file operations, data work, computation.
- HTML/CSS: web component structure and styling.
- Native host: window lifecycle, operating-system integration, component hosting.

### Cross-language bridge
Use explicit typed messages and allowlisted calls. Do not expose arbitrary runtime internals.

Example conceptual operations:
- JavaScript calls an approved Python function.
- Python emits a message to update a component.
- Host dispatches a component event.
- Runtime reports errors to the output console.

## 13. Quality and reliability features

- Schema validation.
- Component property validation.
- Action parameter validation.
- Asset validation.
- Build diagnostics.
- Runtime error handling.
- Clean-machine testing.
- High-DPI testing.
- Window resize testing.
- Resource cleanup.
- Stable project IDs.
- Schema version migration policy.
- Reproducible sample builds.

## 14. Explicit exclusions

Unless separately approved, do not implement:
- General-purpose spreadsheet engine.
- Database designer or database server.
- Authentication/user-management backend.
- Payment processing.
- Arbitrary command shell.
- General-purpose formula engine.
- General-purpose workflow language.
- User scripting in Config mode.
- Full code editor in initial CLI.
- Visual designer in initial CLI milestone.
- Full Python/JavaScript runtime in initial CLI milestone.
- Portable-folder output.
- Mandatory internet access for local Config Projects.
- Automatic downloading of runtime dependencies on the end user's machine.
- Cross-platform builds in the initial product.
