# 🎵 MBUD MUSIC

### A modern, lightweight music player for Windows.

Discover, organize, and enjoy your music in one place.

![Mbud Music Preview](assets/preview.png)

![Version](https://img.shields.io/badge/Version-1.0.0-white?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)
![Language](https://img.shields.io/badge/Built%20With-Rust-orange?style=flat-square&logo=rust)
![UI](https://img.shields.io/badge/UI-egui-black?style=flat-square)

---

## ✦ About

**Mbud Music** is a modern desktop music player developed with Rust.

Designed with a clean interface, lightweight architecture, and a distraction-free listening experience.

No unnecessary clutter. Just your music.

## ✦ Features

### 🎧 Music Experience
- Personal music library.
- Music discovery and browsing.
- Album and artist organization.
- Playlist management.
- Playback queue.
- Shuffle and repeat.
- Mini player.
- Playback progress and volume controls.

### 🎼 Audio & Customization
- 10-band graphic equalizer.
- Sleep timer.
- Album artwork support.
- Local `.lrc` lyrics support.
- Synchronized lyrics.
- Audio customization.

### ⚙️ Application
- Dark and light themes.
- English and Indonesian languages.
- Windows system tray integration.
- Keyboard media controls.
- Persistent application settings.

## ✦ Supported Audio Formats

| Format | Extension |
|:---:|:---:|
| MP3 | `.mp3` |
| FLAC | `.flac` |
| WAV | `.wav` |
| OGG | `.ogg` |
| AAC | `.aac` |
| M4A | `.m4a` |
| MP4 | `.mp4` |
| M4B | `.m4b` |

## ✦ Screenshots

![Main Interface](assets/preview.png)

*Explore — Main application interface.*

## ✦ Keyboard Shortcuts

| Shortcut | Action |
|:---|:---|
| `Space` | Play / Pause |
| `←` | Seek backward 5 seconds |
| `→` | Seek forward 5 seconds |
| `Ctrl + ←` | Previous track |
| `Ctrl + →` | Next track |
| `Media Play/Pause` | Toggle playback |
| `Media Next` | Next track |
| `Media Previous` | Previous track |

## ✦ Lyrics Support

Mbud Music supports local `.lrc` lyric files.

Place the lyrics file in the same directory as its corresponding audio file.

```text
Music/
├── My Song.mp3
└── My Song.lrc
```

## ✦ Installation

Mbud Music is designed for Windows 10 and Windows 11.

1. Download the application package.
2. Extract the portable archive or run the installer.
3. Launch Mbud Music.
4. Start enjoying your music.

## ✦ Build From Source

### Requirements
- Rust
- Cargo
- Visual Studio Build Tools (MSVC)
- Git Bash
- ZIP utility

### Clone Repository

```bash
git clone https://github.com/mbudnun/Mbud-Music.git
cd mbud-music
```

### Install Windows Targets

```bash
rustup target add x86_64-pc-windows-msvc i686-pc-windows-msvc
```

### Build

```bash
TOOLCHAIN=msvc ./build.sh
```

Build output will be generated in the `dist/` directory.

## ✦ Technology Stack

| Technology | Purpose |
|:---|:---|
| Rust | Core application |
| egui / eframe | Desktop interface |
| rodio | Audio playback |
| Symphonia | Audio decoding |
| Lofty | Audio metadata |
| Serde | Data serialization |

## ✦ Project Structure

```text
Mbud-Music/
├── app/
│   └── src/
├── ui/
│   └── src/
├── setup/
│   └── src/
├── assets/
├── Cargo.toml
├── Cargo.lock
├── build.sh
└── README.md
```

## ✦ Development Status

Mbud Music is continuously evolving.

Planned improvements include:

- Online music sources.
- Playlist import and export.
- Audio visualizer.
- Automatic updates.
- OPUS audio support.
- SQLite music library indexing.

## ✦ License

The Inter font license is included in `assets/Inter-LICENSE.txt`.

Please refer to the repository for application licensing information.

---

### MBUD MUSIC

*Built with Rust. Designed for music lovers.*
