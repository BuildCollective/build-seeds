# ConfigExe — Idea and Product Definition

## 1. The idea

ConfigExe is a builder for small Windows desktop utilities. It turns a declarative project into one branded, self-contained executable. The first release is intentionally narrow: users supply a JSON configuration describing a window, components, assets, and predefined actions; the CLI validates and compiles it into a single EXE.

A later VB6-inspired visual editor will let users draw controls, change properties, choose events, and assign actions without manually writing JSON. A still later full-code project mode will let developers attach JavaScript or Python code to components and create larger event-driven applications.

The product is therefore a **visual executable builder with two project modes**, not merely a JSON wrapper and not initially a general-purpose IDE.

## 2. The problem being solved

Small organisations often need simple internal or customer-facing utilities:
- A launcher for company resources.
- A product catalogue.
- A digital manual.
- A training kiosk.
- A soundboard.
- A visual selector.
- An interactive map.
- A desktop front end for local HTML content.

Building and distributing a conventional Windows application for each small task can require disproportionate development effort. ConfigExe should make the visual and interaction layer configurable, package it professionally, and avoid requiring users to learn a programming language for straightforward use cases.

## 3. Target users

### Primary users for Config mode
- Small-company owners and operations staff.
- Administrative and training teams.
- People who need a simple kiosk, launcher, catalogue, manual, or information panel.
- Technically capable users who can edit JSON but do not want to write application code.

### Future users for the visual editor
- Non-programmers who prefer drawing and property panels.
- Office and operations staff creating small internal utilities.
- Designers assembling interactive information applications.

### Future users for Full EXE mode
- Developers and technically advanced users.
- Users who need custom event logic, variables, data processing, and integration.
- Developers who want visual component placement combined with scripting.

## 4. Two explicit project types

The user chooses a project type at project creation. The type determines the available authoring features, validation rules, runtime capabilities, and compiler behaviour.

### 4.1 Config Project

Purpose: create a small application by assembling components and assigning built-in actions.

Allowed:
- Components from the supported registry.
- Component properties.
- Event definitions.
- Predefined actions and their parameters.
- Screen and tab navigation.
- Media and HTML loading.
- Visibility changes and popups.
- App branding and metadata.

Not allowed:
- Arbitrary source code.
- User-defined functions.
- Variables used as a general programming facility.
- Mathematical expressions or formulas.
- Loops, branches, or general conditional logic.
- User-defined algorithms.

A Config Project can still have rich interactions because a component event may trigger a short sequence of predefined actions. This is not equivalent to exposing a programming language.

### 4.2 Full EXE Project

Purpose: create a programmable desktop application using the same visual designer and component system.

Future capabilities:
- Component-specific event handlers.
- Application-level modules and functions.
- Variables and shared state.
- JavaScript and Python.
- HTML, CSS, and JavaScript snippets.
- A typed bridge for communication between UI JavaScript and Python.
- Debugging, logs, and error inspection.
- Optional reusable components or extensions.

The full-code mode must not be treated as a requirement for the first release. It is a future expansion that depends on a stable project model, component lifecycle, event model, packaging strategy, and runtime bridge.

## 5. Product philosophy

### 5.1 Components are visual building blocks

A component is an item that can be placed, configured, and interacted with. Examples include:
- Button.
- Text label.
- Image viewer.
- Image overlay.
- Hotspot.
- Tab container.
- Panel.
- Popup.
- Audio player.
- Video player.
- HTML viewer.
- Document viewer, if a reliable embedded implementation is selected.
- Basic toggle, slider, or dropdown where the control is useful for a simple interaction.

Do not inflate the component library with specialised widgets before the core model is stable.

### 5.2 Events and actions are separate

An event describes when something happens: click, hover, mouse enter, mouse leave, change, load, or application startup.

An action describes what Config mode does in response: play audio, load HTML, open a URL, switch tabs, show an image, or display a popup.

This separation keeps the action system reusable across component types.

### 5.3 HTML is a first-class content component

A button may load a local HTML page in an embedded HTML viewer. A viewer may be full-window, embedded in a defined rectangle, or floating if the implementation supports it.

HTML provides an escape hatch for content and interfaces that would be cumbersome to reproduce with native components. However:
- HTML is not a substitute for the component model.
- The embedded browser must not expose unrestricted access to the host.
- Local HTML and its declared resources must be packaged.
- Remote URLs require internet access.
- WebView runtime requirements must be handled and documented.

### 5.4 Single-EXE distribution is a product requirement

The output is one Windows EXE. No user-facing portable folder, external config file, or asset directory is required.

This does not mean the application can never use external data. It means the application itself and its declared build-time assets are embedded in the EXE. If a future feature needs writable databases, user documents, or generated files, those belong in a documented per-user data location, not beside the EXE as mandatory runtime dependencies.

A self-contained EXE may need to extract embedded runtime resources to a controlled temporary or application cache directory at launch. Such extraction is an implementation detail and must not require the user to distribute or manage a companion folder.

## 6. Branding and professional output

A project may define:
- Application name.
- Author.
- Company.
- Description.
- Version.
- Copyright.
- EXE icon.
- Splash-screen image.
- Window title.
- Initial window dimensions.
- Startup screen.
- Theme and basic appearance.

Where supported, metadata should be written to Windows executable version resources. The EXE icon must be applied to the actual executable.

Author and company fields are informational metadata, not cryptographic proof of publisher identity. Authenticode code signing is a separate optional process requiring a certificate and should not be falsely implied by metadata.

## 7. Example applications

ConfigExe should prioritise applications whose primary purpose is displaying content, navigating, or triggering predefined operations.

| Application | Typical composition |
|---|---|
| Company launcher | Tabs, buttons, icons, URLs, local files |
| Product catalogue | Image viewers, text, category tabs, popups |
| Interactive manual | HTML viewer, navigation buttons, images |
| Soundboard | Tabbed button grids, local audio playback |
| Interactive map | Base image, overlays, hotspots, popups |
| Training kiosk | Screens, images, audio, HTML lessons |
| Restaurant menu | Category tabs, product images, descriptions |
| Employee information terminal | Search may be delegated to a local HTML page; native logic is not assumed |
| Scientific illustration viewer | Image layers, hotspots, explanatory popups |
| Presentation launcher | Buttons opening slides, documents, or web resources |
| Resource dashboard | Embedded local HTML reports and links |
| Product selector | Base image and selectable image layers |

These are examples, not promises that Config mode implements databases, authentication, inventory calculations, payment processing, or other business logic.

## 8. Long-term differentiator

The long-term differentiator is the combination of:
- A visual designer familiar to VB6 users.
- A simple no-code project mode.
- A full-code project mode for advanced users.
- Reusable components and event definitions.
- JavaScript for UI-side interactions.
- Python for computation and host-side tasks.
- A controlled bridge between the two.
- One-EXE distribution.

The same designer and component model should serve both project types. The compiler should consume a structured internal project representation, not depend on the user manually writing JSON.

## 9. What ConfigExe is not

ConfigExe is not initially:
- A general-purpose programming language.
- A spreadsheet or database system.
- A replacement for Visual Studio.
- A full website builder.
- A workflow automation platform with arbitrary branching.
- A universal wrapper for every existing desktop application.
- A promise that any Python package or native dependency can be embedded automatically.
- A no-code solution for complex business processes.

The product should stay useful by having a disciplined scope.
