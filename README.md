<div align="center">

<img src="assets/icon.png" width="120" alt="Lumina icon" />

# Lumina

**Kinetic synced lyrics and a real-time audio visualizer for whatever you're playing on Windows.**

No login. No API keys. Just play a song.

### [⬇ Download the latest version](../../releases/latest)

</div>

---

Lumina is a free desktop companion for Spotify (and most other music players). It reads what's playing straight from Windows' media controls, fetches time-synced lyrics, and turns them into big, animated typography that reacts to the music.

## Features

### Lyric scenes
Switch scenes from the dock, with the number keys, or with `S`.

| Scene | What it does |
| --- | --- |
| **Kinetic** | One big line at a time with per-word entrance animations (rise, zoom, 3D flip, slide, pop). The longest word glows in your album's accent colour, the text tilts toward your cursor, and everything pulses on the beat. Click the faint previous / next lines to jump. |
| **Lens** | One huge word at a time on a vertical reel with motion-blur trails, plus contextual icons (↓ for "down", ♪ for "song", a clock for "time"…). Fully customisable in the **Lens Studio** (see below). |
| **Classic** | Smooth karaoke-style scrolling lyrics next to the album art. Click any line to seek. |
| **Visualizer** | Full-screen audio visualizer with four styles: **Radial** (a spinning vinyl-style ring), **Orb**, **Bars** (with reflection) and **Wave**. Beat shockwaves and particles, the current lyric as a caption, and a **Pop out** button to open it in its own window. |
| **Player** | A big "now playing" hero with a 3D tilting album card. |

### Lens Studio (`L`)
A tabbed panel with live controls and one-click presets (**Needle, Cinematic, Neon, Editorial, Zigzag, Tilted, Minimal**), plus your own saved presets and a 🎲 Randomize button.

- **Optics**: aperture / bokeh blur, focal-plane frame (circle, scanline, column), chromatic aberration, motion trail
- **Motion**: focus-pull speed, easing (snappy / smooth / dreamy / bounce), zoom pop, depth parallax
- **Type**: focused font (sans / serif / mono), weights, italic, text case, 1–3 word grouping, previous / next line visibility, word icons
- **Color**: glow amount and what it reacts to (beat / loudness / bass), custom colours for in-focus, upcoming and already-sung words
- **Layout**: **Tilt** (words zigzag left and right of the middle, with a distance slider), rotation, vertical spacing, position

### Everywhere
- **Cinematic backdrop** built from the album art: colour blobs that swell with the bass, a cursor spotlight and subtle film grain
- **Cinema mode**: the interface fades away when you stop moving the mouse
- **Lyric sync control**: nudge timing earlier / later in 50 ms steps if a track is slightly off
- **Accent colours** pulled automatically from the album cover
- Settings are saved between launches

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `←` / `→` | Seek −5 s / +5 s |
| `1`–`5` | Kinetic · Classic · Lens · Visualizer · Player |
| `S` | Next scene |
| `L` | Open the Lens Studio |
| `V` | Next visualizer style (in the Visualizer) |
| `[` / `]` | Lyrics later / earlier (50 ms) |
| `F` or double-click | Toggle full screen |
| `Esc` | Close a panel / leave full screen |

## Install

1. Download `Lumina_x.y.z_x64-setup.exe` from the [latest release](../../releases/latest).
2. Run it. It installs per-user, so no administrator rights are needed.
3. Start your music (Spotify desktop or web, or any player that shows up in the Windows media overlay) and open Lumina.

**Requirements:** Windows 10 or 11 (64-bit). The Microsoft Edge WebView2 runtime is built into Windows 11 and is installed automatically on Windows 10.

> **"Windows protected your PC"?** The installer isn't code-signed yet, so SmartScreen may warn about an unknown publisher. Choose **More info → Run anyway**.

## How it works

- **Now playing**: Lumina reads the Windows *System Media Transport Controls* (the same source as the volume-flyout media card), so track, artist, album art, position and play/pause/next/previous all work with **no Spotify login or API key**.
- **Lyrics**: time-synced lyrics come from the community database [LRCLIB](https://lrclib.net). LRCLIB provides one timestamp per *line*, so Lumina spreads each line's words across the time it is sung to drive the word-by-word Lens view; that timing is an approximation, not true word-level sync.
- **Visualizer**: Lumina listens to the audio your PC is playing (WASAPI loopback of the default output device), runs an FFT, and drives the visuals from the result. It follows your default output device, so plugging in headphones just works.

## Privacy

- Audio is analysed **in memory only**. It is never recorded, saved or sent anywhere, and the microphone is never used.
- The only network requests Lumina makes are lyric lookups to `lrclib.net`, which receive the track title, artist, album and duration of the song you're playing. Fetched lyrics are cached in memory only while the app runs.
- There are no accounts, analytics or telemetry. Settings live in the app's local storage on your PC.

## Troubleshooting

- **No lyrics for a track**: LRCLIB is community-sourced and doesn't have every song. Very new or obscure tracks may be missing.
- **Lyrics slightly early or late**: use `[` and `]` (or the sync slider in the settings panel).
- **Visualizer looks flat**: make sure audio is playing through your *default* output device; Lumina captures that device.
- **Nothing is detected as playing**: check that your player appears in the Windows volume / media overlay. If it doesn't, it doesn't publish media info to Windows.

## Feedback & bugs

Found a bug or have an idea? [Open an issue](../../issues/new/choose). For lyric problems, include the song title and artist.

## Coming soon

- System tray with quick controls and close-to-tray
- Multi-monitor mode (a different scene on each display)
- Global hotkeys and a small always-on-top lyrics overlay
- Auto-update

## Credits & disclaimer

- Lyrics are provided by the [LRCLIB](https://lrclib.net) community. All lyrics remain the property of their respective owners; Lumina does not store them.
- The Lens scene is inspired by the one-word-at-a-time lyric style of apps like Needle for macOS.
- Lumina is an independent project and is **not affiliated with or endorsed by Spotify**.

## License

Lumina is free to use for personal, non-commercial/commercial purposes. The source code is not public. See [LICENSE](LICENSE) for the full terms.
