# Idea: QRStream

## 1. Product concept

QRStream is a cross-platform utility for transferring arbitrary files through cyclic sequences of QR codes.

A sender turns a file into a sequence of QR images. The sequence can be shown on a screen, saved as a video, exported as a collection of PNG images, or packaged as a standalone HTML file. A receiver reconstructs the original file by scanning the sequence with a camera or decoding previously recorded media.

The product treats QR codes as a visual data transport rather than as URL containers.

## 2. The user experience

The home screen has two primary actions:

- **Send**
- **Receive**

### Send flow

1. Select any file using the platform file picker.
2. Show the selected filename and size.
3. Choose QR image size/density.
4. Choose encryption mode.
5. Generate the stream.
6. Preview the QR sequence and estimated frame count/duration.
7. Export one or more supported formats:
   - Video
   - PNG sequence in ZIP
   - Standalone HTML player with `.lottyfile` extension

The QR image size setting means QR density/version or data capacity per QR, not merely output pixel dimensions. The export resolution is a separate technical setting or automatically selected render dimension.

### Receive flow

Offer three input paths:

- **Camera:** Scan a live, looping QR sequence.
- **Video:** Select a video and decode its frames.
- **Images:** Select multiple images or a ZIP of images. Open an image-sequence organiser before decoding.

The scanner waits for a valid header. It ignores all QR frames before that header, collects data frames, and ends the capture when the next valid header is detected. It compares the captured frame count and payload length with the header. Invalid or incomplete cycles are discarded; the receiver can continue scanning and try another loop.

For an imported image sequence, the user can inspect, reorder, remove or add images before starting reconstruction. The organiser must not silently invent missing frames.

## 3. Header-delimited cyclic protocol

The baseline stream is:

`HEADER → DATA → DATA → ... → DATA → HEADER`

The repeated header marks the end of one cycle and the beginning of the next. The scanner can begin at any point in the loop. It starts accepting frames only after detecting a valid header.

There is no per-data-frame sequence number in the baseline protocol. The scanner preserves capture order. The header declares the expected number of data frames and expected total payload length.

If a cycle has missing, unreadable or duplicated frames, validation should fail and the cycle should be discarded. The next complete loop can be captured. The design intentionally favours simple whole-cycle retry over packet-level recovery.

A header should be distinguishable from data frames through a protocol marker, version, stream identifier and authenticated/validated header structure. A random data frame must not be mistaken for a header.

## 4. QR density and frame count

The sender chooses QR size/density. A higher-capacity QR can carry more bytes per frame and therefore reduces the number of frames. A lower-capacity QR is physically easier to scan but increases frame count and total transfer duration.

The application calculates the required number of data frames automatically after accounting for:

- QR version and error-correction level
- Binary payload capacity
- Header and per-frame protocol overhead
- Encryption overhead, if enabled
- Any selected padding or framing overhead

The user should see an estimate before export:

- QR version/density
- Approximate bytes per data frame
- Number of data frames
- Total frames including the two header appearances
- Playback duration at one frame per second

The playback rate is fixed at **one QR image per second** in the initial product. Do not add a frame-rate selector in V1.

## 5. Encryption choices

Encryption is optional at the product level, but enabled by default.

Provide three clearly explained choices:

### A. No encryption

The file is split into QR payloads without encryption. Anyone who captures a complete stream can reconstruct the file.

### B. Encryption with key in header

The payload is encrypted, and the decryption key is included in the header. This allows a receiver to reconstruct and decrypt without separately exchanging a key. It does not protect confidentiality from someone who captures the complete stream, because the key travels with it.

### C. Encryption with separate key

The payload is encrypted, but the decryption key is not included in the header. The sender is shown the key after generation and can save it as a separate QR-code image. The key must be delivered to the intended receiver through another channel.

The receiver must be able to enter or scan the separate key after collecting a complete stream.

Use authenticated encryption. The application must not release decrypted output until authentication succeeds. Never claim that fragmentation or a missing frame makes encryption unbreakable.

## 6. Publishing formats

### Video

Render the cyclic QR sequence as a video with one QR image per second. The video repeats the header at the end of the cycle. Prefer lossless or very high-quality output for reliable decoding. Warn that social/video platforms may resize, recompress or alter frame timing.

### PNG sequence ZIP

Export individual QR frames as PNG files in a ZIP archive. Use deterministic filenames for ordering, such as `frame-000001.png`. Include a small manifest describing the stream and intended order. The manifest is an aid for the image organiser, not a substitute for the QR header.

### `.lottyfile` HTML

Export a standalone HTML document that contains the stream/player data and the decoding logic needed to present or process the QR sequence. The `.lottyfile` extension is an HTML-based container intended to open in a browser or QRStream-compatible viewer. It is not a new browser-native file type; provide an explicit Open with QRStream/import workflow and a safe preview.

The HTML export should be self-contained and work offline after it has been saved, subject to browser support and memory constraints.

## 7. Target platforms

- Android application
- Windows application
- Client-side browser edition deployable to GitHub Pages as a static site

Use one shared TypeScript/web codebase. The browser edition is a client-side application: GitHub Pages serves only the static build, while all file operations and QR processing happen on the user’s device. Prefer Capacitor for Android and Electron for Windows so the UI and core logic are shared and native application development is minimised. GitHub Pages provides the public browser edition without a backend. Platform wrappers still require packaging and signing; the project is avoiding separate native implementations, not eliminating all binary packaging.

## 8. Non-goals

- No compiling JavaScript or HTML to WASM.
- No application bundling or CDN dependency resolution.
- No execution of received HTML applications as part of the core product.
- No cloud relay or server-side storage requirement.
- No packet numbering or fountain-code recovery in the baseline protocol.
- No live network transfer protocol.
- No claim of unbreakable or mathematically absolute privacy.
- No user accounts required for local file transfer.

## 9. Product principles

- Local-first: files remain on the user's device unless the user explicitly exports or shares them.
- Any file in, same file out.
- Simple Send / Receive home screen.
- Transparent estimates before a potentially long transfer.
- One frame per second.
- Whole-cycle retry for incomplete capture.
- Clear distinction between convenience encryption and separate-key confidentiality.
- Never silently discard or reorder user-selected images.
