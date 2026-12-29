# atlas-047-sfizz-ui

**Zone player** · Map SFZ instruments and velocity zones.

![Atlas 047 Zone player Rational Hi-Fi CLAP editor with Velocity, Start, Tune and Decay controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [sfztools/sfizz-ui](https://github.com/sfztools/sfizz-ui) (BSD-2-Clause) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Rational Hi-Fi UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Official sfizz SFZ sample-instrument plugin frontend

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-047-sfizz-ui/releases) page:

- **Linux (`x86_64`)**: `atlas-047-sfizz-ui-linux-x86_64.clap.tar.gz` — extract `atlas-047-sfizz-ui.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-047-sfizz-ui-macos-arm64.clap.tar.gz` — extract `atlas-047-sfizz-ui.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Rational Hi-Fi** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
