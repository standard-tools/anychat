# Vendored Silero VAD + Smart Turn + ONNX Runtime Web assets

Lazy-loaded same-origin assets for Phone Call Mode VAD and end-of-turn detection.
They are never bundled or service-worker precached (`vad/**` is excluded in
`workboxOptions.js`).

## Smart Turn v3.2 CPU (`smart-turn-v3.2-cpu.onnx`)

- Source: https://huggingface.co/pipecat-ai/smart-turn-v3 (commit `f766f81`)
- File: `smart-turn-v3.2-cpu.onnx` (INT8 quantized, Whisper-Tiny encoder + linear head)
- Size: 8,679,182 bytes
- SHA-256: `2bb026316b14a660486a75b1733cd3fbab8c2fd0314dc9af7be49f8cca967e4f`
- Input: `input_features` float32 `[batch, 80, 800]`; output: `logits` float32
  `[batch, 1]` (sigmoid probability P(turn complete), threshold 0.5)
- License: BSD-2-Clause (`LICENSE-smart-turn.txt`); backbone derives from OpenAI
  Whisper Tiny (MIT, `NOTICE-whisper.txt`).

## Silero VAD v6.3 (`silero_vad_16k_op15.onnx`)

- Source: https://github.com/snakers4/silero-vad
- Commit: `446da2ad95fc90d67a3b12e12ea3f5410b9b3ec4`
- Path: `src/silero_vad/data/silero_vad_16k_op15.onnx`
- Size: 1,250,932 bytes
- SHA-256: `59892301a48e373121ff29ef512598b4e5ff7ebba1a461e05d490fb3c21b354b`
- License: MIT (`LICENSE-silero.txt`)

## ONNX Runtime Web 1.22.0

- Package: `onnxruntime-web@1.22.0` (dist files from jsDelivr / npm)
- License: MIT (`LICENSE-ort.txt`, from microsoft/onnxruntime tag `v1.22.0`)
- Files:
  - `ort.wasm.bundle.min.mjs` — 48,273 bytes
    SHA-256 `e53392ea5f0e654acf1866c16564b340661ed5d238f692c3c2bd40b940f924a2`
  - `ort-wasm-simd-threaded.mjs` — 20,856 bytes
    SHA-256 `30dd851d9c00622940500f71ddd2ff8820c5cb65270816080175b958705385a8`
  - `ort-wasm-simd-threaded.wasm` — 11,210,254 bytes
    SHA-256 `71aef04959c5c1b6de461b6538e2058e306610034a85aad2742d0c7fd4533fe4`

The worker sets `ort.env.wasm.numThreads = 1` and `proxy = false`. Verified in
headless Chrome with `crossOriginIsolated === false` and no `SharedArrayBuffer`:
the runtime initializes and runs the model inside a Web Worker without COOP/COEP.
The runtime `.mjs` is fetched and imported via a `blob:` module URL so Vite dev
serving of `public/` assets does not intercept the module import.
