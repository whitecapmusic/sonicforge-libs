# sonicforge-libs

Public release artifacts for [SonicForge](https://github.com/whitecapmusic/sonicforge) desktop app.

This repository hosts only release artifacts (Python libs blob, manifest) so the SonicForge desktop sidecar can pull them anonymously. The source code lives in the private repo.

## Releases

- **v3.6.0 libs blobs** — current lazy-libs blobs (cp313, win_x64):
  - CPU blob (`python_libs_v3.6.0_win_x64_cp313.tar.gz`, ~982 MB) — GitHub Release asset in this repo.
  - GPU blob (`python_libs_gpu_v3.6.0_win_x64_cp313.tar.gz`, cu126) — hosted on the [Hugging Face dataset `whitecapmusic/sonicforge-libs`](https://huggingface.co/datasets/whitecapmusic/sonicforge-libs) (exceeds GitHub's 2 GiB asset cap).
  - Includes `pyloudnorm` (blob-staleness fix, 2026-07-14) and the re-based `onnx-weekly` pin.
- **v3.1.0-pre-79uat** — Phase 79 UAT lazy-libs blob (cp313, win_x64, ~969 MB). Legacy.

The authoritative download URLs + SHA-256 checksums live in `libs_manifest.json` inside the app bundle — the sidecar's lazy installer verifies every download against it.
