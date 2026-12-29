# atlas-103-kings-into-clowns

**Breath cloud** · Freeze and scatter grains of a reed tone.

![Atlas 103 Breath cloud CLAP editor with Breath, Reed, Body and Scatter controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [mtyas/Kings-into-Clowns](https://github.com/mtyas/Kings-into-Clowns) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Poetic resonator & cloud instrument fusing breath, body physical modeling & ethereal clouds

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-103-kings-into-clowns/releases) page:

- **Linux (`x86_64`)**: `atlas-103-kings-into-clowns-linux-x86_64.clap.tar.gz` — extract `atlas-103-kings-into-clowns.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-103-kings-into-clowns-macos-arm64.clap.tar.gz` — extract `atlas-103-kings-into-clowns.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=103 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_103_kings_into_clowns.so` to `atlas-103-kings-into-clowns.clap`.
On macOS, package `target/release/libatlas_103_kings_into_clowns.dylib` into `atlas-103-kings-into-clowns.clap/Contents/MacOS/atlas-103-kings-into-clowns`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
