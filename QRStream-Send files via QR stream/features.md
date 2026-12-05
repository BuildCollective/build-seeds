# Features

This document defines the product requirements. Features are grouped by workflow and priority.

## 1. Home screen

### F-001: Send entry point — P0
Display a prominent **Send** action on launch.

### F-002: Receive entry point — P0
Display a prominent **Receive** action on launch.

### F-003: Recent activity — P2
Optionally show recent local transfers, with filename, date, direction and status. Do not retain file contents or keys unless the user explicitly saves an export.

## 2. Sending files

### F-010: Arbitrary file selection — P0
Use the platform file picker to select any file type. Do not restrict extensions. Display filename, file size and detected MIME type when available.

### F-011: QR density selection — P0
Allow the sender to choose QR size/density. The control represents QR capacity/density (QR version or a clear preset mapped to a version), not rendered pixel dimensions.

Provide sensible presets such as:
- Easy to scan: lower QR density, more frames.
- Balanced: medium density.
- Compact: higher QR density, fewer frames.

The exact QR version mapping must be validated experimentally. Do not label a preset with a capacity that the encoder cannot achieve.

### F-012: Automatic frame calculation — P0
Calculate the data-frame count from the actual encoded payload capacity after protocol overhead and encryption overhead. Show the count before generation.

### F-013: Fixed playback rate — P0
Use exactly one QR image per second for the initial implementation. Include the initial header and repeated terminating header in the sequence duration.

### F-014: Encryption default — P0
Encryption is enabled by default. Present three modes:
1. No encryption.
2. Encryption with key included in header.
3. Encryption with key supplied separately.

Explain the security difference in plain language.

### F-015: Separate key display — P0
For separate-key mode, display the generated key after encryption. Provide copy and save-key-QR actions. The key QR must be a separate image/file and must not be embedded in the data stream or `.lottyfile`.

Do not log keys, include them in analytics, or persist them without an explicit user action.

### F-016: Header generation — P0
Generate a header containing the protocol metadata required to interpret the stream. In separate-key mode, omit the decryption key. In key-in-header mode, include it. In plaintext mode, declare that encryption is disabled.

### F-017: Stream preview — P0
Preview the header and representative data frames. Show:
- Selected QR density/version
- Error-correction level
- Bytes per data frame
- Data-frame count
- Total frame count
- Estimated playback duration
- Encryption mode

### F-018: Generation progress — P0
Show progress and allow cancellation during long file processing. Clean up temporary resources on cancellation.

## 3. Publishing/export

### F-020: Video export — P1
Render the QR sequence as a video at one frame per second. Include the header at the start and end. Preserve QR edges and contrast. Prefer a lossless codec/container where supported. If the selected platform cannot create a suitable video, report the limitation rather than silently producing a fragile file.

### F-021: PNG sequence ZIP export — P0
Export each frame as a PNG in a ZIP. Use stable zero-padded filenames and include a manifest with frame order, dimensions, protocol version and stream identifier. Do not include the private decryption key in the ZIP in separate-key mode.

### F-022: `.lottyfile` HTML export — P1
Generate a standalone HTML file with embedded stream data and the player/decoder interface. It should be offline-capable and not require a hosted service. Use `.lottyfile` as the exported extension, while retaining valid HTML document content. Provide a way to open/import it in QRStream.

### F-023: Export integrity — P0
After generating an export, verify its frame count and metadata before reporting success.

## 4. Receiving

### F-030: Camera scanning — P1
Use the device camera to scan a live cyclic stream. Support rear/front camera selection where available, torch where supported, camera permission handling and a clear scanning status.

### F-031: Video import — P1
Allow a user to select a video. Decode frames at the required temporal positions, detect QR symbols, and feed them into the same header-delimited cycle parser used by live scanning.

### F-032: Image sequence import — P0
Allow multiple PNG/JPEG images or a ZIP containing images. Open the sequence organiser before reconstruction.

### F-033: `.lottyfile` import — P1
Open a QRStream HTML export and recover its embedded stream or launch its player/decoder.

### F-034: Header-gated capture — P0
Ignore QR data until a valid stream header is detected. Begin collecting after the header. Stop the current cycle when the next valid header is detected.

### F-035: Cycle validation — P0
Compare observed data-frame count, total payload length and stream metadata with the header. If incomplete, malformed or invalid, discard that cycle and wait for/try another complete cycle.

### F-036: Repeated-cycle handling — P0
For camera and video inputs, support repeated loops. A failed cycle must not corrupt the next attempt. Display cycle attempts and successful capture status.

### F-037: Decryption key input — P0
If the header indicates separate-key encryption, prompt for the key after a complete cycle has been reconstructed. Accept text entry, paste and scanning/importing a saved key QR.

### F-038: Decrypt and verify — P0
Authenticate and decrypt the complete payload. Verify the reconstructed file hash and byte length before offering it for saving. If authentication fails, explain that the key or data may be incorrect or corrupted.

### F-039: Save reconstructed file — P0
Save the original file with its original filename and extension where available. Do not execute or open the file automatically.

## 5. Image sequence organiser

### F-040: Visual thumbnail grid — P0
Show imported images as thumbnails with filename and position.

### F-041: Reorder — P0
Allow drag-and-drop or accessible move controls to change order.

### F-042: Remove/add images — P0
Allow removal of an incorrect image and addition of missing images.

### F-043: Header identification — P0
Visually identify images that contain a valid QRStream header. Make the first and repeated header positions apparent.

### F-044: Sequence validation — P1
Warn about duplicate-looking images, missing/unreadable QR codes, multiple stream identifiers and inconsistent dimensions. Do not automatically remove potentially valid images.

### F-045: Decode selected sequence — P0
Pass the ordered images into the shared cycle parser. Report exactly why a sequence fails validation.

## 6. Protocol and security

### F-050: Protocol version — P0
Every header must declare a protocol version. Reject unsupported versions with a useful error.

### F-051: Stream identifier — P0
Include a random stream identifier in the header and data-frame envelope so unrelated QR codes cannot be accidentally mixed.

### F-052: Header integrity — P0
Validate header structure and integrity before treating a QR as a start/end marker. Avoid accidental header detection from arbitrary QR content.

### F-053: Authenticated encryption — P0
Use a well-reviewed authenticated encryption algorithm such as AES-256-GCM or ChaCha20-Poly1305, through a maintained cryptographic library or platform Web Crypto API where suitable. Use cryptographically secure random keys and nonces. Never invent a cipher.

### F-054: Key-in-header warning — P0
Explain that embedding the key in the header makes the complete captured stream decryptable by anyone who obtains it.

### F-055: No key leakage — P0
Do not write secret keys to logs, telemetry, crash reports, filenames or ordinary manifests. Clear in-memory key material when practical after use.

### F-056: Resource limits — P0
Set configurable safety limits for file size, image dimensions, frame count, archive expansion and memory use. Present a clear error when a limit is exceeded.

## 7. Platform and usability

### F-060: Shared UI/core — P0
Use a shared TypeScript codebase for browser, Android and Windows.

### F-061: Android packaging — P1
Package the shared application with Capacitor. Integrate camera and file selection using maintained plugins.

### F-062: Windows packaging — P1
Package the shared application with Electron. Use native file dialogs and camera access through supported web APIs.

### F-063: GitHub Pages client-side deployment — P1
Provide a browser build deployable to GitHub Pages as a static site through GitHub Actions. All file handling and transfer processing must occur locally in the browser. No user file, QR payload, encryption key or reconstructed file may be uploaded to GitHub or any application server. The app must not require a backend, API route, database or cloud storage. Optional deployment to other static hosts may be documented, but GitHub Pages is the primary target.

### F-064: Responsive UI — P0
Support desktop and mobile layouts. The interface should be compact, functional and clear rather than resembling a generic marketing website.

### F-065: Accessibility — P1
Keyboard-operable controls, visible focus, accessible labels, sufficient contrast and non-colour-only status indicators.

## 8. Explicitly out of scope

- WASM conversion of user files or application code.
- HTML/JavaScript application bundling.
- CDN dependency resolution.
- Running received files automatically.
- Cloud accounts, cloud storage or relay servers.
- Per-frame sequence numbering in the baseline protocol.
- Fountain-code or packet-level recovery in V1.
- Frame rates above one QR image per second.
- Native Android or Windows UI implementations separate from the shared web UI.
