# atlas-033-scream

**Rasp stage** · Fold a fuzz signal through a drawn transfer curve.

![Atlas 033 Rasp stage CLAP editor with Fuzz, Bite, Filter and Fold controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Cure-Audio/Scream](https://github.com/Cure-Audio/Scream) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Open-source distortion plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-033-scream/releases) page:

- **Linux (`x86_64`)**: `atlas-033-scream-linux-x86_64.clap.tar.gz` — extract `atlas-033-scream.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-033-scream-macos-arm64.clap.tar.gz` — extract `atlas-033-scream.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=33 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_033_scream.so` to `atlas-033-scream.clap`.
On macOS, package `target/release/libatlas_033_scream.dylib` into `atlas-033-scream.clap/Contents/MacOS/atlas-033-scream`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
