# ConfigExe — Roadmap and Implementation Plan

## 1. Roadmap rules

- Implement in phases with explicit acceptance gates.
- The first public milestone is a real CLI-built Windows EXE.
- Do not start the visual editor before the CLI/compiler/runtime boundary works.
- Do not start Full EXE programming mode before the visual designer and component lifecycle are stable.
- Keep a `status.md` in the working repository and update it at each phase boundary.
- Each phase must include tests, a working demonstration, and a documented known-issues list.
- Do not mark a phase complete based only on source code being written.
- Do not change the single-EXE requirement without explicit approval.

## 2. Phase 0 — Repository inspection and technical proof

### Objectives
Confirm the project constraints and choose a feasible Windows implementation stack.

### Tasks
1. Inspect the repository, existing tooling, and development environment.
2. Compare candidate Windows UI/runtime technologies.
3. Investigate embedded HTML viewer deployment.
4. Investigate single-EXE packaging with embedded assets.
5. Test writing Windows EXE icon and version metadata.
6. Determine how runtime resources can be embedded and extracted safely if necessary.
7. Record executable size, startup time, and clean-machine requirements.
8. Create architecture decision records for major choices.

### Acceptance criteria
- A minimal proof-of-concept creates a Windows window.
- A local HTML page can be displayed.
- An image can be embedded and loaded.
- A single EXE can be generated and launched on a clean test machine.
- Runtime prerequisites and any limitations are documented.
- The selected stack is justified, not assumed.

Do not build the full component system in this phase.

## 3. Phase 1 — Config schema and CLI foundation

### Objectives
Create a reliable configuration parser, schema, validator, and command-line interface.

### Tasks
1. Define the initial schema version.
2. Define application metadata and window settings.
3. Define screens and component identity.
4. Define component properties and defaults.
5. Define events and action-list structure.
6. Define asset references and project-root rules.
7. Implement JSON parsing.
8. Accept `.txt` as an extension alias only if content is valid JSON.
9. Implement validation with precise error locations.
10. Implement CLI help, version, validate, input, and output options.
11. Define exit codes and diagnostic format.

### Acceptance criteria
- Valid sample configurations parse.
- Invalid JSON reports a useful location.
- Unknown component/action types are rejected.
- Invalid properties and missing assets are reported.
- Relative assets resolve against the configuration directory.
- Path traversal outside the project root is rejected by default.
- `--validate` does not generate an EXE.
- CLI help and version work.
- Automated tests cover valid and invalid cases.

## 4. Phase 2 — Minimal runtime and first generated EXE

### Objectives
Generate a working single-EXE application from a minimal Config Project.

### Initial supported functionality
- Application window.
- Window title and dimensions.
- Application icon and metadata where feasible.
- Text label.
- Button.
- Button click event.
- A small initial action set, such as open URL, show popup, and switch screen.
- Embedded image resource.

### Tasks
1. Implement the runtime host.
2. Implement embedded project-data loading.
3. Implement component instantiation.
4. Implement event dispatch.
5. Implement the initial action registry.
6. Implement asset packaging.
7. Generate the EXE.
8. Verify it runs without the original configuration or assets.
9. Verify clean-machine behaviour.

### Acceptance criteria
- A sample project builds to one EXE.
- The EXE runs independently of the builder and source project.
- The EXE displays its configured title and components.
- A button performs its configured action.
- The EXE contains its icon and supported Windows metadata.
- No companion asset or configuration files are required.
- The generated EXE is launched and tested automatically or through a reproducible test procedure.

## 5. Phase 3 — Core visual and media components

### Objectives
Deliver a coherent Config mode component set.

### Suggested implementation order
1. Panel/container.
2. Text label.
3. Button.
4. Image viewer.
5. Image overlay/layer.
6. Hotspot.
7. Tabs and screens.
8. Popup.
9. Audio player/actions.
10. HTML viewer.
11. Video player.
12. Document viewer only after a dependable rendering approach is selected.

### Tasks
- Define component properties and defaults.
- Define supported events per component.
- Define sizing, positioning, z-order, and visibility.
- Define how overlays align with their base image.
- Define local media packaging.
- Define audio playback and stop/pause behaviour.
- Define viewer targeting and navigation.
- Define error handling for missing or unsupported media.

### Acceptance criteria
- Each implemented component has schema tests and runtime tests.
- Components render correctly at configured positions and sizes.
- Image overlays align to their configured coordinate system.
- Hotspots support click and hover behaviour.
- Local audio plays from embedded assets.
- HTMLViewer loads packaged local HTML and relative resources.
- Remote URL behaviour is documented as requiring connectivity.
- All supported actions are validated and tested.

Do not implement every component merely to satisfy a list. Prefer a small, complete, tested library.

## 6. Phase 4 — Action and navigation completeness

### Objectives
Make Config mode useful for real small-company utilities without adding programming logic.

### Tasks
- Finalise the fixed action registry.
- Support ordered action sequences.
- Support screen and tab navigation.
- Support show/hide/toggle for approved components.
- Support popup display and dismissal.
- Support audio/video playback controls.
- Support opening local files and URLs under explicit rules.
- Support application launch only with safe, well-defined parameters.
- Add runtime diagnostics for failed actions.

### Acceptance criteria
- One event can execute multiple predefined actions in order.
- Invalid targets are caught during build when possible.
- Runtime failures produce useful messages.
- No arbitrary code, expressions, loops, or formulas can be placed in Config mode.
- Sample applications demonstrate the intended scope.

## 7. Phase 5 — Packaging, branding, and release hardening

### Objectives
Make the output professional and dependable.

### Tasks
- Embed all declared assets.
- Embed the project representation.
- Apply EXE icon.
- Apply Windows version metadata.
- Implement splash screen.
- Handle embedded runtime resources.
- Add build manifest and reproducibility checks.
- Test clean-machine execution.
- Measure executable size and startup time.
- Document any unavoidable OS-level prerequisites.
- Add optional code-signing support only as a separate feature.

### Acceptance criteria
- Output is exactly one distributable EXE.
- No portable-folder option exists.
- No source config or asset folder is required after compilation.
- All declared local assets are present in the EXE.
- Branding appears correctly.
- Missing or incompatible assets fail the build with actionable errors.
- Clean-machine test results are documented.

## 8. Phase 6 — Sample projects and CLI release

### Objectives
Prove ConfigExe can produce useful utilities.

### Required examples
1. Company resource launcher.
2. Product/image catalogue.
3. Soundboard with tabs.
4. Interactive map with hotspots and image layers.
5. Local HTML manual viewer.
6. Training or presentation kiosk.

Each example must include:
- Source configuration.
- Local assets.
- Build instructions.
- Expected behaviour.
- Test/verification notes.

### Acceptance criteria
- All sample projects validate.
- All sample projects build.
- All generated EXEs launch and pass their expected behaviour checks.
- Documentation explains CLI usage, configuration, asset paths, and limitations.
- A Windows release artifact is produced through a reproducible build process.

## 9. Phase 7 — Visual Config Builder

### Objectives
Create a VB6-inspired GUI that authors Config Projects without requiring manual JSON editing.

### Workspace
- Toolbox.
- Design surface/form designer.
- Project explorer.
- Properties panel.
- Events/actions panel.
- Preview.
- Build/output panel.

### Tasks
1. Load and save the same versioned project model.
2. Drag components onto a design surface.
3. Draw, move, resize, align, and delete components.
4. Select components and edit properties.
5. Display valid events for the selected component.
6. Choose predefined actions from dropdowns.
7. Show action-specific parameter editors.
8. Select local assets through file dialogs.
9. Preview the application.
10. Invoke the same compiler used by the CLI.

### Acceptance criteria
- A user can create a supported sample without hand-editing JSON.
- Save and reopen preserve all component properties and actions.
- The GUI and CLI produce equivalent runtime behaviour from the same project model.
- GUI validation errors identify the affected component/property.
- The GUI does not implement a second compiler.

## 10. Phase 8 — Full EXE project foundation

### Objectives
Introduce the separate programmable project type only after Config mode is stable.

### Tasks
1. Add project type selection: Config or Full.
2. Extend the project model with code modules.
3. Define application-level and component-level event handlers.
4. Define component lifecycle and public API.
5. Define variable and function scope.
6. Select JavaScript runtime strategy.
7. Select embedded Python runtime strategy.
8. Define a typed cross-language messaging protocol.
9. Define error propagation and logging.
10. Define trusted-code and security expectations.

### Acceptance criteria
- Config projects continue to build unchanged.
- Full projects are explicitly identified and validated.
- Code modules are associated with stable component IDs or application modules.
- JavaScript and Python do not share unrestricted runtime internals.
- A minimal JS-to-Python and Python-to-UI demonstration works.
- Build dependency checks detect unsupported Python packages.

## 11. Phase 9 — Full programming environment

### Future features
- Component event code editor.
- Application modules.
- Variables and functions.
- JavaScript editor.
- Python editor.
- Syntax highlighting.
- Basic autocomplete where practical.
- Debug console.
- Event tracing.
- Runtime errors.
- Breakpoints and variable inspection.
- Dependency manager.
- Single-EXE build pipeline for Full projects.

### Acceptance criteria
- A sample application can respond to a component event with JavaScript.
- A sample application can call Python processing code.
- Python can send a typed update to a UI component.
- All runtimes and declared dependencies are packaged or explicitly rejected.
- Generated Full EXE runs without a developer Python/Node installation.
- Debugging and error reporting are usable.

## 12. Phase gates and scope protection

Do not skip gates:
- No visual editor before the CLI can build and test real EXEs.
- No broad component expansion before the component/action model is stable.
- No Full mode before Config mode is reliable.
- No Python integration before the runtime and packaging proof succeeds.
- No public claim of standalone operation before clean-machine tests.
- No code signing claim without a real signing certificate and verification.

## 13. Ongoing engineering hygiene

Maintain:
- `status.md` with current phase and verified progress.
- `CHANGELOG.md`.
- Architecture decision records for major stack/runtime decisions.
- Automated tests.
- Sample projects.
- Reproducible build instructions.
- Known limitations and dependency list.

Use small, phase-aligned commits. Do not add AI co-author attribution to commits. Keep generated build outputs out of source control unless a release process explicitly requires them.
