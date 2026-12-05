# QRStream

**Universal file transfer through cyclic QR image sequences.**

QRStream converts any file into a sequence of QR frames and reconstructs the original file on another device. A transfer can be published as a video, a PNG image sequence, or a self-contained HTML player (`.lottyfile`). The receiver can scan live from a camera or decode existing media.

QRStream is intended for Android and Windows, with a browser-based edition hosted as a static site on GitHub Pages.

## Core idea

A sender selects a file, chooses QR density and encryption settings, and exports a cyclic QR stream. The first frame is a stream header. Data frames follow. The header appears again at the end of the cycle.

A receiver does not need to start at a particular time. It waits for a valid header, collects the following frames, and treats the next valid header as the end of that cycle. If the cycle is incomplete or invalid, it discards that attempt and tries the next loop.

There is no per-frame numbering in the baseline protocol.

## Main capabilities

- Send and receive arbitrary files.
- Capture a stream using a camera.
- Decode a video file.
- Import a folder or ZIP containing a PNG frame sequence.
- Organise and reorder imported images before decoding.
- Export a video, PNG sequence ZIP, or `.lottyfile` HTML.
- Select QR size/density; calculate the required frame count automatically.
- Run transmission at one QR image per second.
- Optional encryption, with a separate-key mode for private distribution.
- Verify reconstructed data before offering the output file.

## Publishing and encryption modes

1. **No encryption:** Data is transported as plaintext.
2. **Encrypted, key in header:** The stream is encrypted, but the header carries the decryption key. This is convenient obfuscation/packaging, not confidentiality from someone who captures the complete stream.
3. **Encrypted, separate key:** The stream is encrypted and the key is omitted from the header. QRStream displays the key and allows it to be saved as a separate QR image. The sender must deliver that key independently.

Encryption should be enabled by default. The sender must make the security implications of each mode clear.

## Platforms

- **Android:** Shared web application packaged with Capacitor; use Android camera and file-picker capabilities through supported plugins.
- **Windows:** Shared web application packaged with Electron, avoiding a separate native UI implementation.
- **Web:** Client-side browser edition, built as static files and deployed to GitHub Pages using GitHub Actions. All file reading, QR generation, encryption, scanning, reconstruction and saving happen on the user’s device. Browser capabilities vary by browser and operating system.

The web edition is a client-side application, not a file-transfer service. GitHub Pages only delivers the static application assets; selected files and generated transfer data must never be uploaded to GitHub. Concurrent users process their own files independently in their own browsers. GitHub Pages bandwidth and static-site service limits still apply to delivery of the application assets, not to the size of a locally selected file. The browser edition must not be assumed to have identical camera, filesystem, background-processing or practical file-size capabilities to the desktop/mobile packages.

## Repository status

This document set defines the product and implementation plan. It is not an implementation. The coding agent should follow `idea.md`, `features.md`, `architecture.md` and `roadmap.md` as the project specification.

## Suggested first milestone

Deliver a working browser prototype that can:

1. Select a file.
2. Generate a cyclic QR sequence with a header at the beginning and end.
3. Export a PNG sequence ZIP.
4. Import and organise a PNG sequence.
5. Reconstruct and verify the original file.

Then add video, HTML player, camera scanning, encryption modes, and platform packaging.

## Important limitations

QRStream has no universal fixed maximum file size. Practical limits depend on available memory, storage, QR density, image dimensions, video processing, device performance and the time required to scan a complete cycle. See `architecture.md` for implementation constraints and testing requirements.

QRStream must never describe its encryption as unbreakable. Use established authenticated encryption, secure random key generation and clear key-handling UX.
