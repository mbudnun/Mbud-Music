# 🎵 MBUD MUSIC

\<p align="center">
&#x20; \<b>A modern, lightweight music player for Windows.\</b>
&#x20; \<br>
&#x20; Designed for music lovers. Built with Rust.
\</p>

\<p align="center">
&#x20; \<img src="assets/preview\.png" width="100%" alt="Mbud Music Application Preview">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/VERSION-1.1.0-white?style=for-the-badge](https://img.shields.io/badge/VERSION-1.0.0-white?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/PLATFORM-Windows-blue?style=for-the-badge](https://img.shields.io/badge/PLATFORM-Windows-blue?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/BUILT%20WITH-Rust-orange?style=for-the-badge&logo=rust](https://img.shields.io/badge/BUILT%20WITH-Rust-orange?style=for-the-badge\&logo=rust)">
&#x20; \<img src="[https://img.shields.io/badge/UI-egui-black?style=for-the-badge](https://img.shields.io/badge/UI-egui-black?style=for-the-badge)">
\</p>

\<p align="center">
&#x20; \<a href="#-features">Features\</a> •
&#x20; \<a href="#-screenshots">Screenshots\</a> •
&#x20; \<a href="#-installation">Installation\</a> •
&#x20; \<a href="#-build-from-source">Build\</a> •
&#x20; \<a href="#-keyboard-shortcuts">Shortcuts\</a>
\</p>

---

## ✦ About

**Mbud Music** is a modern desktop music player developed with Rust, featuring a clean interface, lightweight architecture, and a distraction-free listening experience.

Designed around simplicity and functionality, Mbud Music brings your personal music collection together with an intuitive library, playback controls, playlists, and audio customization.

No unnecessary clutter. Just your music.

## ✦ Features

### 🎧 Music Experience

- Personal music library.
- Music browsing and discovery interface.
- Album and artist organization.
- Playlist creation and management.
- Queue management.
- Shuffle and repeat playback.
- Gapless playback and crossfade.
- Mini player.
- Playback progress and volume controls.

### 🎼 Audio & Customization

- 10-band graphic equalizer.
- Adjustable audio volume.
- Sleep timer.
- Album artwork support.
- Black and white album artwork option.
- Local lyrics support (`.lrc`).
- Synchronized lyrics display.

### ⚙️ Application

- Modern dark and light themes.
- English and Indonesian languages.
- Windows system tray integration.
- Keyboard media controls.
- Custom desktop interface.
- Persistent application settings.

## ✦ Supported Audio Formats

Mbud Music supports the following local audio formats:

| Format | Extension |
| ------ | --------- |
| MP3    | `.mp3`    |
| FLAC   | `.flac`   |
| WAV    | `.wav`    |
| OGG    | `.ogg`    |
| AAC    | `.aac`    |
| M4A    | `.m4a`    |
| MP4    | `.mp4`    |
| M4B    | `.m4b`    |

## ✦ Screenshots

\<p align="center">   \<img src="assets/preview\.png" width="100%" alt="Mbud Music Main Interface">   \<br>   \<i>Main application interface\</i> \</p>

## ✦ Keyboard Shortcuts

| Shortcut         | Action                  |
| ---------------- | ----------------------- |
| `Space`          | Play / Pause            |
| `←`              | Seek backward 5 seconds |
| `→`              | Seek forward 5 seconds  |
| `Ctrl + ←`       | Previous track          |
| `Ctrl + →`       | Next track              |
| Media Play/Pause | Toggle playback         |
| Media Next       | Next track              |
| Media Previous   | Previous track          |

## ✦ Lyrics Support

Mbud Music supports local `.lrc` lyric files.

To display lyrics:

1. Prepare an `.lrc` file.
2. Give it the same filename as your audio file.
3. Place both files in the same directory.
4. Play the corresponding track and open the Lyrics section.

Example:

```text
Music/
├── My Song.mp3
└── My Song.lrc
```

## ✦ Installation

Mbud Music supports Windows 10 and Windows 11.

Available build packages:

| Package                      | Platform        |
| ---------------------------- | --------------- |
| `MbudMusic-Setup-x64.exe`    | Windows 64-bit  |
| `MbudMusic-Setup-x86.exe`    | Windows 32-bit  |
| `MbudMusic-Portable-x64.zip` | Portable 64-bit |
| `MbudMusic-Portable-x86.zip` | Portable 32-bit |

### Portable Version

1. Download the portable ZIP package.
2. Extract the archive.
3. Open the extracted folder.
4. Run `mbud-music.exe`.

> **Windows SmartScreen:** The application is not digitally signed. Windows may display an unknown publisher warning when launching it.

## ✦ Build From Source

Mbud Music is built using Rust and Cargo.

### Requirements

- Rust toolchain
- Cargo
- Visual Studio Build Tools (Windows MSVC)
- Git Bash (for the Windows build script)
- `zip` utility

### Clone Repository

```bash
git clone git clone https://github.com/mbun/mbud-music.git
cd mbud-music
```

### Install Windows Targets

```bash
rustup target add x86_64-pc-windows-msvc i686-pc-windows-msvc
```

### Build

Run the build script using Git Bash:

```bash
TOOLCHAIN=msvc ./build.sh
```

Build artifacts will be generated inside:

```text
dist/
```

For Linux cross-compilation, install `mingw-w64`, the corresponding Rust Windows GNU targets, and `zip`, then run:

```bash
./build.sh
```

## ✦ Project Structure

```text
mbud-music/
│
├── app/
│   └── src/
│       ├── app.rs
│       ├── audio.rs
│       ├── covers.rs
│       ├── eq.rs
│       ├── library.rs
│       ├── lyrics.rs
│       ├── player_bar.rs
│       ├── store.rs
│       ├── system.rs
│       └── views.rs
│
├── ui/
│   └── src/
│       ├── icons.rs
│       ├── platform.rs
│       ├── theme.rs
│       ├── widgets.rs
│       └── window.rs
│
├── setup/
│   └── src/
│       ├── install.rs
│       └── main.rs
│
├── assets/
│   ├── logo.png
│   ├── logo.svg
│   ├── logo.ico
│   └── Inter-LICENSE.txt
│
├── Cargo.toml
├── Cargo.lock
├── build.sh
└── README.md
```

## ✦ Technology Stack

| Technology    | Purpose                          |
| ------------- | -------------------------------- |
| Rust          | Core application development     |
| egui / eframe | Desktop user interface           |
| rodio         | Audio playback                   |
| Symphonia     | Audio format decoding            |
| Lofty         | Audio metadata                   |
| Serde         | Data serialization               |
| image         | Image and album artwork handling |

## ✦ Development Status

Mbud Music is an actively developed project.

Some planned features are not implemented yet:

- Online music sources and internet radio.
- Playlist import and export.
- Audio visualizer.
- Automatic updates.
- OPUS audio support.
- SQLite-based music library indexing.
- System media controls integration (SMTC).

## ✦ License

The repository includes the Inter font license in `assets/Inter-LICENSE.txt`.

A separate license for the application source code should be specified by the repository owner.

---

\<p align="center">
&#x20; \<b>MBUD MUSIC\</b>
&#x20; \<br>
&#x20; A better way to enjoy your music.
&#x20; \<br>\<br>
&#x20; \<sub>Built with Rust. Designed for music lovers.\</sub>
\</p>
