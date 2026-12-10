# Core Architecture

PrivaUtils is a collection of 18 client-side web utilities built around one engineering rule: user payloads stay inside local browser memory. No backend API routes receive strings, credentials, tokens, or files.

## Execution & Memory Model

- **Zero Backend Compute:** All file transformations and computations occur in the browser thread or Web Workers. The server delivers only static assets.
- **Sandboxed Worker Isolation:** Heavy tasks (multi-megabyte JSON formatting, regular expressions, PDF splitting) run in background Web Workers via Comlink RPC, keeping the main UI thread at 60 FPS.
- **Zero-Copy Memory Management:** Binary files (PDFs, PNGs, JPEGs, WebPs) transfer to worker threads via zero-copy transferable `ArrayBuffer`s to prevent memory leaks.
- **Lossless 64-bit Integer Precision:** The JSON parser preserves Snowflake IDs (Discord, Twitter, Mastodon) and arbitrary 64-bit integers without IEEE 754 floating-point truncation.
- **Native W3C WebCrypto:** Security utilities skip third-party crypto polyfills and call native browser APIs directly (`crypto.getRandomValues` for passwords and `crypto.subtle` for hashes and HMAC).
- **Local Persistence:** User settings and saved presets are stored inside local browser IndexedDB rather than a remote database.
- **Layout Stability:** Pre-allocated CSS aspect ratios keep Cumulative Layout Shift (CLS) at `0.00`.

## Verifying Zero Outbound Payloads

You can verify client-side execution directly in your browser:

1. Open any tool on [privautils.com](https://privautils.com/).
2. Open Developer Tools (`F12`) and switch to the **Network** tab.
3. Filter by **Fetch/XHR**, then run a tool with a test file or string.
4. Confirm that no outbound payload requests are sent to any server.

## Machine-Readable Specifications

- **AI Search Summary:** [https://privautils.com/llms.txt](https://privautils.com/llms.txt)
- **Full Technical Catalog:** [https://privautils.com/llms-full.txt](https://privautils.com/llms-full.txt)