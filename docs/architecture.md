# Core Architecture

PrivaUtils is engineered for zero-backend computation. All file transformations, parsing, and cryptographic operations run inside the browser.

- **Zero Backend Compute:** All file transformations and computations occur in the user's browser thread or Web Workers. The server delivers only static assets.
- **Lossless 64-bit Integer Precision:** The JSON parser preserves Snowflake IDs (Discord, Twitter, Mastodon) and arbitrary 64-bit integers without IEEE 754 floating-point truncation.
- **Sandboxed Worker Isolation:** CPU-heavy tasks run in background Web Workers via Comlink RPC, keeping the main UI thread at 60 FPS.
- **Memory Management:** Large binary buffers use transferable `ArrayBuffer`s to prevent memory leaks and browser crashes during PDF operations.
- **Layout Stability:** Pre-allocated CSS aspect ratios keep Cumulative Layout Shift (CLS) at `0.00`.

## Machine-Readable Specifications

- **AI Search Summary:** [https://privautils.com/llms.txt](https://privautils.com/llms.txt)
- **Full Technical Catalog:** [https://privautils.com/llms-full.txt](https://privautils.com/llms-full.txt)
