<div align="center">
  <a href="https://ko-fi.com/axlgmr9215">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="ko-fi" />
  </a>
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/313d80cd-7b4b-42f6-98dc-fe7e47346ec7" alt="AniWay logo" style="background: transparent; border: none; box-shadow: none;" />

  **Animated stickers for your Wayland desktop**

  ![Version](https://img.shields.io/badge/version-0.2.0-555?style=for-the-badge)
  ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
  ![GTK4](https://img.shields.io/badge/GTK4-4A86CF?style=for-the-badge&logo=gtk&logoColor=white)
  ![Wayland](https://img.shields.io/badge/Wayland-FFBC00?style=for-the-badge&logo=wayland&logoColor=black)
  ![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)
</div>

---

## Previews

|  |  |
| :---: | :---: |
| ![Stickers on the desktop](assets/preview1.gif) | ![Stickers on the desktop](assets/preview2.gif) |

<p align="center">
  <img src="assets/editor.webp" alt="AniWay editor with the monitor map" width="100%">
  <br><sub>The editor: place each sticker on a map of your monitors and tune its scale, opacity, speed and layer.</sub>
</p>

---

## Description

Animated stickers for your Wayland desktop. Videos, GIFs, APNG, WebP and images become click-through overlays on any of your monitors. Place them on a map of your screens, group them in scenes with their own shortcuts, and choose for each one whether it stays above fullscreen apps or under your windows.

A small background service (`aniwayd`) draws them with libmpv and hardware decoding; the editor (`aniway-editor`) and the command line (`aniway`) only control it, so the overlays keep running with the editor closed.

---

## Quick Start

```bash
git clone https://github.com/Axl-STD/AniWay.git && cd AniWay && ./install.sh
```

The script checks the dependencies (and tells you the command to install any that are missing), builds AniWay, installs it into `~/.local` with a launcher entry, adds `~/.local/bin` to your PATH if needed, and starts it: the editor opens and the tray icon controls the service.

To start it with your session: `aniway autostart on`. To update: `git pull && ./install.sh` (the running version is replaced). To remove it: `./install.sh --uninstall`, or `--purge` to also delete settings and scenes.

---

## Features

- Anything mpv can open: video (with transparency too), GIF, APNG, animated WebP and still images.
- Editor with a map of your monitors: drag, anchor to 9 points, scale, opacity, speed and layer (above everything, above windows, below windows, desktop background).
- Overflow: lets up to half of an overlay go past the monitor edge, to hide transparent margins of the media.
- Scenes stored as TOML, each with its own keyboard shortcut on Hyprland.
- Optimized copies of media that is drawn much smaller than its size, and a per-overlay frame rate limit.
- Tray icon, pause or hide everything for a while, optional start at login.
- Seven themes; English and Spanish interface.

---

## Compatibility

| Compositor | Status |
| :--- | :--- |
| Hyprland | Tested on 0.57. Every feature. |
| Other compositors with `wlr-layer-shell` (Sway, river, Wayfire, labwc, niri, KDE Plasma, COSMIC) | Should work, untested. No scene shortcuts or window-class rules. |
| GNOME, X11 | Not supported (no layer-shell). |

---

## Building by Hand

Requirements: Rust (stable), libmpv 2.0+, GTK 4.14+, libadwaita 1.8+, gettext and ffmpeg (`ffprobe` for media information and thumbnails, `ffmpeg` for optimized copies).

```bash
cargo build --release --workspace --bins
target/release/aniway daemon &
target/release/aniway-editor
```

---

## Command Line

```bash
aniway add ~/sticker.gif --anchor bottom-right --scale 0.5
aniway list
aniway scene load night
aniway --help
```

Settings and scenes live in `~/.config/aniway/`.

---

## License

[GPL-3.0](LICENSE).
