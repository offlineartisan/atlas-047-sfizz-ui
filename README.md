# atlas-047-sfizz-ui

**Zone player** · Map SFZ instruments and velocity zones.

![Atlas 047 Zone player CLAP editor with Velocity, Start, Tune and Decay controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sfztools/sfizz-ui](https://github.com/sfztools/sfizz-ui) (BSD-2-Clause) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Official sfizz SFZ sample-instrument plugin frontend

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-047-sfizz-ui/releases) page:

- **Linux (`x86_64`)**: `atlas-047-sfizz-ui-linux-x86_64.clap.tar.gz` — extract `atlas-047-sfizz-ui.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-047-sfizz-ui-macos-arm64.clap.tar.gz` — extract `atlas-047-sfizz-ui.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=47 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_047_sfizz_ui.so` to `atlas-047-sfizz-ui.clap`.
On macOS, package `target/release/libatlas_047_sfizz_ui.dylib` into `atlas-047-sfizz-ui.clap/Contents/MacOS/atlas-047-sfizz-ui`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
