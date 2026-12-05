# Architecture

## 1. Architectural goals

- One shared TypeScript implementation for browser, Android and Windows.
- Local-first processing; no required upload to a server.
- Any input file is treated as opaque bytes.
- A single protocol implementation shared by camera, video and image-sequence receivers.
- Header-delimited cyclic capture with no per-data-frame numbering.
- Export to video, PNG sequence ZIP and standalone HTML (`.lottyfile`).
- Optional authenticated encryption.
- Fixed one QR image per second.

## 2. Recommended technology

| Layer | Recommended technology | Notes |
|---|---|---|
| Language | TypeScript | Shared application and protocol |
| UI | React + Vite | Browser-first UI and build |
| QR generation | Maintained QR encoder library | Must support binary byte mode and explicit version/error correction |
| QR decoding | Maintained browser QR decoder | Evaluate camera and still-image performance |
| Image processing | Canvas / OffscreenCanvas where supported | Feature-detect; provide fallback |
| ZIP | Maintained JS ZIP library | Streaming support preferred for large exports |
| Video | Browser MediaRecorder where suitable; platform-specific adapter as needed | Codec/container support varies |
| Cryptography | Web Crypto API or maintained audited library | AES-GCM is a practical baseline |
| Android | Capacitor | Shared web code in Android wrapper |
| Windows | Electron | Shared web code in desktop wrapper |
| Hosting | GitHub Pages static deployment | Client-side app; no server-side file transfer required |

Do not add server endpoints for file contents. Node.js is used only during local/CI build tooling. GitHub Pages serves the compiled static assets; it is not part of the transfer data path.

## 3. Application modules

Suggested source layout:

```text
src/
  app/
    routes/
    state/
    components/
  core/
    file-input/
    package-metadata/
    crypto/
    protocol/
    qr/
    capture/
    reconstruction/
    validation/
  encoders/
    png-sequence/
    video/
    lottyfile/
  decoders/
    camera/
    video/
    image-sequence/
    lottyfile/
  features/
    send/
    receive/
    sequence-organiser/
    key-management/
  platform/
    browser/
    android/
    windows/
  workers/
  utils/
```

Keep protocol and cryptographic logic independent of React components and platform wrappers.

## 4. File-to-stream pipeline

### Sender

1. Read the selected file as bytes. Prefer streaming/chunked reads where supported.
2. Record filename, original byte length and MIME type if available.
3. If encryption is enabled, generate a cryptographically secure key and encrypt the file using authenticated encryption.
4. If the selected mode is key-in-header, place the key in the header. If separate-key mode is selected, retain the key for display/export to the user but omit it from the stream header.
5. Calculate usable binary payload capacity for the selected QR version, error-correction level and protocol envelope.
6. Split the encoded/encrypted bytes into ordered data payloads.
7. Generate the header, data QR frames and repeated terminal header.
8. Render previews and calculate frame count/duration.
9. Export the selected representation.

For very large files, avoid reading the complete file and holding every rendered frame in memory simultaneously. Use streaming processing, temporary storage or incremental generation where the platform supports it.

### Receiver

1. Obtain QR observations from a camera, video decoder or image sequence.
2. Ignore observations until a valid header is found.
3. Start a new cycle using the header's stream identifier and metadata.
4. Append valid data payloads in observation order.
5. When the next valid header is detected, close the cycle.
6. Validate expected data-frame count, total encoded length, stream identifier and structural metadata.
7. If invalid, discard the cycle and retry on the next available loop.
8. If valid, reconstruct the encrypted or plaintext payload.
9. If separate-key encryption is declared, request the key.
10. Authenticate/decrypt, then verify original file length and SHA-256.
11. Offer a save operation with the original filename.

Do not decrypt individual data frames independently. The baseline design authenticates the complete encrypted payload before releasing the original file.

## 5. QR frame protocol

The protocol is custom and must be versioned. The following is a conceptual field list; the implementation team should define a compact, binary, documented schema.

### Header fields

- Magic/protocol marker
- Protocol version
- Header type
- Random stream identifier
- QR version/density
- Error-correction level
- Expected data-frame count
- Encoded payload byte length
- Original file byte length
- Original filename and MIME type, if included
- Encryption enabled flag
- Encryption algorithm identifier
- Key delivery mode: none / embedded / separate
- Nonce/IV and authentication parameters as required
- Compression flag, initially false unless compression is explicitly implemented
- Optional payload hash or integrity metadata
- Header integrity/authentication data

Avoid putting a private key in a separate-key header. If a key is embedded, clearly warn that anyone with the complete stream can obtain it.

### Data frame fields

- Compact data-frame marker/type
- Stream identifier
- Payload bytes

There is deliberately no sequence number in the baseline data frame. Preserve frame order during capture. A data frame should not be mistaken for a header.

### Cycle semantics

`HEADER → DATA × N → HEADER`

The second header terminates the current cycle. It also serves as the beginning marker for the next loop. The scanner can begin observing at any point in the animation and wait for the next valid header.

A complete cycle is accepted only when the expected count and lengths match and the reconstructed payload passes integrity/authentication checks.

Potential protocol concern: a duplicated data frame can preserve the expected frame count. Cryptographic authentication/hash validation must catch altered order or content. The scanner must not accept a cycle based only on frame count.

## 6. QR density and capacity

QR Code versions range from Version 1 to Version 40. Binary capacity varies by version and error-correction level. The protocol must calculate capacity using the actual encoded QR payload, including its own envelope and byte-mode overhead.

The UI's QR size setting should map to a QR version or a small set of tested presets. Higher versions carry more data but are harder to scan when displayed at a fixed physical size.

Keep rendered pixel dimensions separate from QR version/density:
- QR version determines module count and capacity.
- Render dimensions determine how large the symbol appears in pixels.
- Physical screen/print size and camera resolution affect real-world scan reliability.

Use a quiet zone around each QR code. Preserve square pixels, high contrast and crisp module edges. Do not resize with smoothing.

Error correction should be configurable internally and may be exposed as an advanced option later. Choose a sensible default through testing.

## 7. Encryption design

Use authenticated encryption, not a home-grown algorithm.

Suggested baseline: AES-256-GCM with a fresh cryptographically random key and unique nonce per encrypted package. A maintained library or Web Crypto API may be used. Define nonce handling and authentication tag placement carefully.

Modes:
- `none`: plaintext payload.
- `embedded-key`: encrypted payload; key is carried in header.
- `separate-key`: encrypted payload; header carries algorithm and nonce metadata but not the key.

For separate-key mode:
- Show the key once the package is generated.
- Provide copy-key and save-key-as-QR-image actions.
- Do not include the key in video, PNG ZIP, `.lottyfile`, or logs.
- Receiver requests the key after complete capture.
- Support text paste and key QR scanning/import.
- Explain that secure delivery of the key is the publisher's responsibility.

For embedded-key mode, explain that encryption does not provide secrecy from a person who captures the complete stream.

If password-derived keys are introduced later, use a standard password KDF with a per-package salt and documented parameters. Do not use a raw password directly as an AES key.

## 8. Export formats

### 8.1 PNG sequence ZIP

- One PNG per QR frame.
- Header appears as first and final frame.
- Zero-padded filenames preserve intended order.
- Include a manifest with protocol version, stream ID, frame count, frame dimensions, QR version, error correction and frame duration.
- Do not include a separate private key in separate-key mode.
- ZIP creation must avoid unnecessary memory duplication for large sequences.

### 8.2 Video

- Exactly one QR image per second.
- Include the first header and repeated header at the end.
- Use a lossless or high-quality encoding profile suitable for QR decoding.
- Prefer no scaling, no overlays and no transitions.
- Preserve exact frame duration and order.
- The video importer should sample frames at the intended cadence but also tolerate container timestamp variation.
- Warn that social platforms may transcode, resize, alter frame rate or otherwise damage QR readability.

Browser video encoding support differs. Implement a video-export adapter and report supported formats per platform. Do not promise a particular codec until tested on target browsers and wrappers.

### 8.3 `.lottyfile` HTML

- Generate a valid standalone HTML document.
- Embed the stream data and a small local player/decoder implementation.
- No external CDN dependencies.
- No network access required for playback/import after export.
- Use the HTML file as a self-contained visual stream or importable container.
- `.lottyfile` is a custom extension for HTML content, not a browser-recognised standard MIME type.
- Provide an explicit open/import action in QRStream.
- Avoid automatically executing arbitrary embedded scripts from untrusted `.lottyfile` files. Validate the container and render only trusted application code.

Clarify in implementation whether the HTML export displays the QR sequence, contains an embedded frame sequence for decoding, or supports both. Prefer supporting both display and import without duplicating large payloads unnecessarily.

## 9. Receive inputs

### Camera
- Request camera permission only after user action.
- Offer camera selection where supported.
- Decode QR observations continuously.
- Ignore data until a valid header.
- Do not assume camera frame rate equals QR observation rate.
- Keep scanning until one complete valid cycle is obtained or the user cancels.

### Video
- Read local video using a file picker.
- Decode frames using supported browser/platform APIs.
- Sample at one-second intervals initially.
- If timestamps or frame cadence are irregular, inspect nearby frames as needed.
- Pass decoded QR payloads to the shared cycle parser.

### Image sequence
- Accept multiple image files or a ZIP.
- Display a sequence organiser.
- Allow reorder, remove and add.
- Detect valid headers and show candidate cycle boundaries.
- Preserve user order unless the user explicitly changes it.
- Provide clear diagnostics for unreadable images or invalid cycles.

## 10. File-size and performance limitations

There is no single QR protocol maximum file size. The actual limits are determined by implementation and platform resources.

Key constraints:

1. **Frame count:** Larger files require proportionally more frames. At one frame per second, 10,000 frames require approximately 2 hours 47 minutes for one cycle, plus header overhead.
2. **QR capacity:** Higher QR versions carry more bytes but are harder to scan at small display sizes.
3. **Browser memory:** Holding the original file, encrypted copy, all rendered PNGs, ZIP buffers and video buffers simultaneously can multiply memory usage.
4. **Video export:** Browser MediaRecorder and codec support vary. Some browsers may not support the required lossless codec or long recordings.
5. **Video import:** Decoding long videos can consume substantial CPU, memory and temporary disk space.
6. **ZIP export/import:** A ZIP of tens of thousands of PNGs can become large and expensive to create/extract.
7. **Android limits:** Available RAM, storage, background execution and file-provider behaviour vary by device.
8. **Windows limits:** Desktop memory is usually more generous, but video and ZIP processing still need streaming/incremental design.
9. **GitHub Pages:** Static hosting does not impose a per-file transfer limit on locally processed files because user files are never uploaded to GitHub Pages. GitHub Pages limits and fair-use policies apply to repository/site publishing and delivery of application assets. They do not become a limit on the size of a file selected and processed locally in the browser. Do not add a backend, GitHub API upload, serverless function or cloud storage path for transfer contents.

### Required implementation strategy

- Process input files in chunks where possible.
- Generate/export frames incrementally.
- Avoid keeping every PNG as a decoded bitmap.
- Use workers for CPU-heavy QR generation/decoding where supported.
- Revoke object URLs and release image/video resources.
- Provide configurable safety limits and a clear estimated output size.
- Test representative devices before setting published maximums.

### Initial product limits

Do not claim a universal maximum in the UI. Start with conservative configurable limits, measure real device behaviour, and document tested limits by platform. Include a warning when estimated frame count or memory use is high.

## 11. Platform architecture

### Shared web application
React + TypeScript + Vite. Core protocol, QR logic, encryption and UI are shared.

### Android
Capacitor wrapper. Use maintained plugins for camera and file operations. Test foreground operation for long scans; do not assume the OS will allow uninterrupted background capture.

### Windows
Electron wrapper. Use the same renderer application and core TypeScript modules. Use native file dialogs and suitable media APIs.

### GitHub Pages (primary web deployment)
Deploy the Vite production build as a static site using a GitHub Actions workflow and publish the generated `dist/` directory to GitHub Pages. Configure the Vite `base` path correctly for the repository URL (or use `/` for a custom domain). The deployment must not require a server, API routes, functions, database, cloud storage or file-upload endpoint.

The browser application must perform all file operations locally: file selection, chunk reading, encryption, QR generation, QR decoding, reconstruction, decryption and export/save. Do not send file bytes, QR payloads, encryption keys or reconstructed files to GitHub. The only network requests at runtime should be for loading the static application assets, unless a future feature is separately approved.

Use HTTPS Pages hosting for camera APIs and other secure-context browser features. Test direct navigation and refresh behaviour for the chosen Vite routing strategy; prefer hash routing or configure static fallback behaviour appropriately.

Concurrent visitors each run an independent copy of the application in their own browser. Their file processing does not consume shared GitHub Actions runners or server compute. Traffic to load the app does consume GitHub Pages delivery resources and remains subject to GitHub Pages limits and fair-use policies.

### Other static hosts (optional)
The same static build may be hosted on Vercel or another static host, but GitHub Pages is the default deployment target. Do not add host-specific backend functionality.

## 12. Testing strategy

### Protocol tests
- Header parsing and validation.
- Correct data-frame count.
- Correct total byte length.
- Correct cycle boundaries.
- Ignore frames before first header.
- Stop at next header.
- Reject incomplete cycles.
- Reject mixed stream IDs.
- Reject duplicated, reordered or corrupted payloads through final integrity/authentication checks.
- Correctly retry subsequent loops.

### Encryption tests
- Plaintext round trip.
- Embedded-key round trip.
- Separate-key round trip.
- Wrong key rejection.
- Modified ciphertext rejection.
- Missing/corrupted authentication data rejection.
- Confirm key is absent from all separate-key exports.

### Format tests
- PNG ZIP round trip.
- Video round trip on supported platform/codecs.
- `.lottyfile` offline open/import round trip.
- Images manually reordered in organiser.
- ZIP with missing/extra images.

### File tests
Test empty files, tiny files, text, PDF, JPEG, PNG, MP3, MP4, ZIP, executable binaries and large files. Compare output bytes exactly using SHA-256 and byte length.

### Device tests
Test Android devices with different camera quality and RAM, Windows webcam capture, desktop browsers and mobile browsers.

## 13. Operational and security rules

- No analytics containing filenames, file contents, QR payloads or keys.
- No automatic upload of selected files.
- No automatic execution of received files.
- Do not trust MIME type or filename as proof of content.
- Treat imported HTML and `.lottyfile` as untrusted.
- Validate ZIP entries against path traversal and archive expansion attacks.
- Apply image dimension and frame-count limits before allocation.
- Clear temporary keys and buffers when practical.
- Use explicit user consent for camera and file access.
