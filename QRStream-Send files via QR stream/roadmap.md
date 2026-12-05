# Roadmap

The roadmap is organised into phases so an AI coding agent can build, test and commit a working product incrementally. Do not attempt all platforms and export formats simultaneously.

## Phase 0 — Repository foundation

**Goal:** Establish the shared project and development conventions.

Tasks:
- Create Vite + React + TypeScript project.
- Configure linting, formatting and type checking.
- Create `src/` module structure from `architecture.md`.
- Add unit-test framework.
- Add a build and test script.
- Add README and project documentation.
- Add `.gitignore`.
- Confirm production build works.

Acceptance:
- Clean install and build succeed.
- Lint, type check and tests run from documented commands.
- No platform-specific code in the core protocol modules.

Commit: `chore: establish QRStream project foundation`

## Phase 1 — Protocol proof of concept

**Goal:** Prove header-delimited QR transfer using PNG images before building the full UI.

Tasks:
- Define and document binary header schema.
- Define data-frame envelope.
- Implement stream identifier.
- Implement QR frame generation in binary mode.
- Implement QR decoding from static images.
- Implement header-gated cycle parser.
- Implement repeated terminal header.
- Implement expected frame-count and payload-length validation.
- Implement payload reconstruction.
- Add SHA-256 integrity verification.

Acceptance:
- A test file can be converted into QR PNG frames and reconstructed byte-for-byte.
- Frames before the first header are ignored.
- The next header closes the cycle.
- An incomplete cycle is rejected.
- A complete following loop succeeds.
- No per-data-frame numbering is used.

Commit: `feat: implement cyclic QR transport protocol`

## Phase 2 — Basic Send and Receive UI

**Goal:** Make a usable browser prototype.

Tasks:
- Create home screen with Send and Receive.
- Implement arbitrary file selection.
- Implement QR density presets.
- Calculate bytes per frame and required frame count.
- Generate stream preview.
- Export PNG sequence ZIP.
- Import multiple images.
- Build image sequence organiser with thumbnails, reorder, add and remove.
- Decode selected image sequence.
- Save reconstructed file.

Acceptance:
- User can send and receive a variety of file types.
- Output bytes match input bytes.
- Estimated frame count matches actual generated data frames.
- User can repair sequence order manually.
- UI reports useful errors.

Commit: `feat: add file send receive and PNG sequence workflow`

## Phase 3 — Encryption and key delivery

**Goal:** Add optional authenticated encryption and the three key modes.

Tasks:
- Implement plaintext mode.
- Implement encrypted mode with key in header.
- Implement encrypted mode with separate key.
- Generate keys with a cryptographically secure random source.
- Implement authenticated encryption and decryption.
- Display separate key after generation.
- Add copy-key action.
- Generate a separate QR image containing the key.
- Add receiver key entry and key-QR scanning/import.
- Ensure separate key never enters the stream, ZIP, video or `.lottyfile`.
- Add security explanations in the UI.

Acceptance:
- All three modes round-trip correctly.
- Wrong keys and modified ciphertext are rejected.
- Separate-key exports contain no key.
- No secrets appear in logs or test snapshots.
- UI accurately explains embedded-key limitations.

Commit: `feat: add authenticated encryption and separate key delivery`

## Phase 4 — Video publishing and decoding

**Goal:** Support video as a QR sequence carrier.

Tasks:
- Implement video export adapter.
- Render one QR image per second.
- Include start and terminal header.
- Preserve QR dimensions and contrast.
- Detect supported video codecs/containers.
- Implement local video import.
- Extract/sample frames and pass observations into shared cycle parser.
- Show decoding progress and retry information.
- Add warnings for lossy/transcoded videos.

Acceptance:
- Exported video can be imported and reconstructed on supported target browsers/platforms.
- Video frame cadence is one QR image per second.
- A complete cycle is detected without per-frame numbering.
- Unsupported codec/export paths produce clear errors.

Commit: `feat: add QR sequence video export and import`

## Phase 5 — Standalone HTML `.lottyfile`

**Goal:** Make an offline HTML representation of a QRStream.

Tasks:
- Define `.lottyfile` content convention.
- Generate a self-contained HTML document.
- Embed stream/frame data without external dependencies.
- Add QR sequence playback at one frame per second.
- Add import/reconstruction path.
- Add offline open and validation.
- Treat imported files as untrusted and avoid executing arbitrary embedded code.

Acceptance:
- Exported `.lottyfile` opens offline in supported browsers.
- It can display its QR sequence.
- QRStream can import it and reconstruct the original file.
- Separate decryption key is never embedded in separate-key mode.

Commit: `feat: add standalone lottyfile HTML export`

## Phase 6 — Camera scanning

**Goal:** Receive a live looping QR sequence.

Tasks:
- Add camera permission flow.
- Add camera selection where supported.
- Add live QR detection.
- Implement header-gated capture.
- Ignore pre-header observations.
- Stop a cycle at the next valid header.
- Validate and discard incomplete cycles.
- Retry subsequent loops.
- Add scanning status, cycle count, progress and cancel.
- Test low-light, focus, motion and different QR densities.

Acceptance:
- Scanner can begin at any point in a looping stream.
- It only accepts data after a valid header.
- It completes a valid cycle and reconstructs the original file.
- Incomplete cycles are discarded without corrupting later attempts.

Commit: `feat: add live camera QR receiver`

## Phase 7 — Android and Windows packages

**Goal:** Deliver installable applications with shared UI and core logic.

Tasks:
- Add Capacitor Android wrapper.
- Configure camera and file picker plugins.
- Build and test Android package.
- Add Electron Windows wrapper.
- Configure file dialogs and camera access.
- Build Windows installer/package.
- Test long-running foreground scans and large local files.
- Document platform-specific limitations.

Acceptance:
- Android app can send, export, scan and reconstruct.
- Windows app can send, export, scan and reconstruct.
- Both use the same protocol implementation and shared UI.
- No separate native UI implementation is introduced.

Commit: `feat: package QRStream for Android and Windows`

## Phase 8 — GitHub Pages client-side browser deployment

**Goal:** Publish the browser edition as a static, client-side application. GitHub Pages serves the app assets only; it does not receive or process user files.

Tasks:
- Configure production Vite build.
- Add a GitHub Actions workflow to build the Vite app and deploy `dist/` to GitHub Pages.
- Configure the correct Vite base path for project Pages URLs.
- Ensure all file processing remains local and no file bytes, QR payloads, keys or outputs are uploaded.
- Verify the app works with no backend, API routes, database or cloud storage.
- Test camera and file import on supported browsers.
- Document browser capability differences.
- Add deployment instructions.

Acceptance:
- Browser edition deploys to GitHub Pages as static assets.
- Send/receive works locally in supported browsers.
- Runtime file processing generates no network uploads.
- Multiple concurrent users process files independently in their own browsers.
- GitHub Pages is used only to deliver the application assets; its site delivery limits are not treated as user-file transfer limits.
- Unsupported browser capabilities are detected and explained.

Commit: `feat: deploy client-side browser app to GitHub Pages`

## Phase 9 — Hardening and release

**Goal:** Prepare a reliable initial release.

Tasks:
- Run protocol, encryption and format test matrices.
- Test empty, small, medium and large files.
- Benchmark QR density against real cameras and displays.
- Benchmark video import/export.
- Measure memory use and temporary storage.
- Test malformed QR payloads, malformed headers and hostile ZIPs.
- Test cancellation and cleanup.
- Improve accessibility and error messages.
- Document tested practical file-size limits per platform.
- Prepare release builds and user guide.

Acceptance:
- All critical round-trip tests pass.
- Security tests reject wrong keys and tampered data.
- Tested platform limits are documented honestly.
- No known path silently corrupts output.
- Release artifacts and installation instructions are available.

Commit: `release: prepare QRStream initial release`

## Development rules for AI coding agents

1. Read all five Build-Seeds documents before implementation.
2. Implement one phase at a time.
3. Do not skip acceptance criteria.
4. Run tests and production build after each phase.
5. Update this roadmap with completed tasks and test results.
6. Maintain a `status.md` with current phase, completed work, known issues and next steps.
7. Do not introduce WASM conversion, application bundling, cloud storage or unrequested features.
8. Keep QR protocol and cryptographic logic independent from the UI.
9. Prefer maintained dependencies; document why each dependency is needed.
10. Do not claim a feature works on Android, Windows or a browser until tested there.
11. Commit coherent milestones; do not add an AI co-author identity to commits.
12. Preserve the user's one-frame-per-second requirement unless explicitly changed.
