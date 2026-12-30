# Stealth Teleprompter

A teleprompter for Windows that **you can see but your screen recording can't**.

Paste your (AI-written) script, put the window at the top of your screen right under the webcam, and hit record. OBS, Zoom, Teams, Google Meet, Loom, the Xbox Game Bar and the Snipping Tool capture whatever is *behind* the window, so your audience never sees the script, even when you share your whole screen.

## How it works

The app calls the Windows API `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)` through Electron's `win.setContentProtection(true)`. Windows composites the window for your physical monitor only and leaves it out of every capture path: screen capture, window capture and remote desktop.

| Windows version | Result in recordings |
| --- | --- |
| Windows 10 version 2004 (build 19041) and later, Windows 11 | **Fully invisible** |
| Older Windows 10 | Shown as a black box (the app warns you) |

> Always do a 5-second test recording first. The **Hide from capture** checkbox turns the protection off so you can compare.

## Features

- Paste a script or open a `.txt` / `.md` file. Markdown (`#`, `**bold**`, bullets) is cleaned up automatically.
- `[Bracketed cues]` such as `[pause]` or `[smile]` are highlighted in yellow.
- Smooth auto-scroll with a reading line, a 3-2-1 countdown and a progress bar.
- Adjustable speed and font size, a window opacity slider and mirror mode (for beam-splitter glass).
- Always on top, frameless, resizable. It opens at the top-centre of the screen, near your webcam.
- **Global hotkeys** work while OBS or Zoom has focus.
- **Click-through mode** lets clicks pass through the window to the app underneath.
- The script and settings are saved automatically.
- Shows the word count and an estimated read time (about 140 words per minute).

## Shortcuts

**Global** (work from any app):

| Keys | Action |
| --- | --- |
| `Ctrl+Alt+Space` | Play / pause (also switches to prompt mode) |
| `Ctrl+Alt+↑` / `↓` | Faster / slower |
| `Ctrl+Shift+↑` / `↓` | Scroll the script up / down one line (hold to keep scrolling). Active only in prompting mode, so the shortcut still selects text in other apps while you're editing. |
| `Ctrl+Alt+←` / `→` | Jump back / forward 3 lines |
| `Ctrl+Alt+R` | Back to the top |
| `Ctrl+Alt+T` | Toggle click-through |
| `Ctrl+Alt+H` | Hide / show the window |

**In the window:** `Space` play/pause · `↑`/`↓` speed · `←`/`→` or `PgUp`/`PgDn` jump · `Home` restart · `M` mirror · `Ctrl +`/`Ctrl −` font size · `Ctrl+Enter` or `Esc` switch between edit and prompt mode · `Ctrl+O` open a file · mouse wheel scrolls by hand · click the text to pause.

## Run it

Requires [Node.js](https://nodejs.org) 18 or later.

```bash
npm install
npm start
```

## Build a Windows `.exe`

```bash
npm run dist
```

This creates an installer and a portable `.exe` in `dist/`.

### CI/CD (GitHub Actions)

`.github/workflows/build.yml` runs automatically:

| Trigger | What happens |
| --- | --- |
| Push to `main` or a pull request | Checks the code, then builds the installer and portable `.exe` on Windows. Download them from the run's **Artifacts** (`StealthTeleprompter-windows`). |
| Push a tag such as `v1.0.1` | Builds with that version number and publishes a **GitHub Release** with both `.exe` files attached. |
| *Run workflow* button (Actions tab) | Same as a push to `main`. |

To publish a release:

```bash
git tag v1.0.1
git push origin v1.0.1
```

> The `.exe` is not code-signed, so Windows SmartScreen may warn on first launch. Click *More info → Run anyway*.

## The capture badge

The badge in the title bar shows what **Windows reports**, not just what the app requested:

| Badge | Meaning |
| --- | --- |
| 🟢 **Hidden from capture ✓** | Windows confirmed `WDA_EXCLUDEFROMCAPTURE`, so recordings show what's behind the window. |
| 🔴 **Shows as black box** | Windows 10 older than version 2004. Recordings show a black rectangle. |
| 🔴 **NOT hidden** | Windows refused the request. Restart the app. |
| 🔴 **VISIBLE in capture** | You turned off *Hide from capture*. |

The app re-applies the protection whenever the window is shown, restored or has its opacity changed, and re-checks it every 2 seconds.

## Limitations

- **Phone or external camera pointed at the screen:** OS-level hiding can't help when a camera films the monitor itself.
- **macOS:** the same code hides the window from most recorders. Some ScreenCaptureKit-based apps on macOS 15+ ignore it, so test first.
- **Linux:** the OS provides no capture-exclusion API, so the window will be visible in recordings.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
