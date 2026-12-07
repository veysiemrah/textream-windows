<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" width="96" height="96" alt="Textream icon">
</p>

<h1 align="center">Textream for Windows</h1>

<p align="center">
  <strong>A free Windows teleprompter with real-time word tracking, classic auto-scroll, and voice-activated scrolling.</strong>
</p>

<p align="center">
  Built for streamers, interviewers, presenters, and podcasters.
</p>

<p align="center">
  The Windows port of <a href="https://github.com/f/textream"><strong>Textream</strong></a>
  by <a href="https://fka.dev">Fatih Kadir Akın</a>,
  made by <a href="https://x.com/CRTkafa">CRTkafa</a> and <a href="https://x.com/vebaban_">Emrah</a>
</p>

> 🇹🇷 **Türkçe:** Textream for Windows, [Fatih Kadir Akın](https://github.com/f)'ın
> macOS uygulaması [Textream](https://github.com/f/textream)'in Windows sürümüdür.
> Windows portunu [CRTkafa](https://x.com/CRTkafa), Türkçe konuşma tanımayı
> [Emrah](https://x.com/vebaban_) yaptı; proje artık ikisinin. Sesli takip
> (Word Tracking) modunda Türkçe metinler kelime kelime izlenir.

---

> **v1.3.** All three guidance modes work end to end. Speech recognition
> covers several languages, Turkish included — see
> [Languages](#languages). See [What's new in 1.3](#whats-new-in-13).

<p align="center">
  <img src="docs/screenshots/editor.png" alt="The Textream editor, with a script loaded and the transport dock showing Word Tracking, Classic and Voice-Activated modes" width="700">
</p>

<p align="center">
  <img src="docs/screenshots/prompter.png" alt="The prompter overlay, highlighting the current word and cue while the script scrolls" width="500">
</p>

## The original

[**Textream**](https://github.com/f/textream) is a free, open-source macOS
teleprompter by [Fatih Kadir Akın](https://fka.dev), from an original idea by
[Semih Kışlar](https://x.com/semihdev). It shows your script in a Dynamic
Island–style overlay at the top of the screen, highlights each word as you say
it using on-device speech recognition, and stays invisible to your audience.

**On a Mac? Use the original — it is the more complete app.**
[github.com/f/textream](https://github.com/f/textream)

This project exists because that app is macOS-only, and it is built with the
original author's blessing to use the Textream name and icon.

### Why a separate repository and not a fork

There is no shared code to fork. The macOS app is SwiftUI and AppKit throughout:
the notch overlay, the settings UI, the text layout, and the speech engine are
all Apple frameworks, and none of it compiles anywhere else. A fork would carry
a git history no commit here ever touches, while forks are hidden from
repository search — costing discoverability for nothing in return.

What carries over is the product and the algorithms, reimplemented in Rust.

### What is the same, and what is not

| | macOS Textream | Textream for Windows |
|---|---|---|
| Guidance modes | Word Tracking, Classic, Voice-Activated | same three |
| Cue syntax | `[stage directions]` shown but never spoken | same |
| Privacy | fully on-device | same, deliberately |
| Overlay home | Dynamic Island under the notch | pill on the top edge — see below |
| Speech engine | Apple's recogniser, dozens of languages | sherpa-onnx, a handful of downloadable models |
| Extras | Sidecar, PowerPoint import, remote view, mirror output | out of scope — see below |

## What's new in 1.3

Most of these follow fixes and features from the macOS app's own pull
requests, reimplemented here.

**Following the presenter**

- Jumping to a word or pausing ignores speech from before the jump, so tracking
  no longer snaps back to where you were.
- Skip a sentence and tracking picks you back up further on; re-read a line and
  it follows you back.
- Voice-Activated mode measures speech against the room's noise floor instead
  of a fixed level, so a fan or air conditioning no longer keeps it scrolling.
- A microphone that fails to open is reported, and one that drops out
  mid-take is reopened.
- In Classic and Voice-Activated, the script stays up when the scroll reaches
  the end instead of closing.

**Placements**

| Placement | What it is |
|---|---|
| Top centre | The pill on the top edge, near the webcam |
| Floating window | Move and resize it anywhere, up to 1200 px wide; its place is remembered |
| Fullscreen | Fills the display; text size and side margins are set from the screen and adjustable |
| Strip above the taskbar | Controls only — Stop, Hold/Resume and Mute, with progress. It always takes clicks, whatever the click-through setting |

**Reading**

- The script's own line breaks are kept in the prompter.
- *Reading line* puts the current line a third of the way down or centred.
- Cues can be dimmed or brightened, from dim to bright.
- *Keep the screen awake while prompting* stops the display sleeping mid-take.
- **Ctrl+Enter** in the editor starts a take.

**Opening scripts**

The open dialog takes Markdown (`.md`) and plain text (`.txt`) as well as
`.textream` — see [Script files](#script-files).

## Design decisions

**The overlay sits at the top of the screen, not on the taskbar.** The whole
point of the macOS notch overlay is that your eyes stay near the webcam. On
Windows the camera is above the monitor and the taskbar is pinned to the bottom,
so a bottom-docked prompter would have you reading off your own lap. The taskbar
strip is reserved for transport controls, and the app lives in the system tray.

**Everything stays on the machine.** Speech recognition runs locally. There is no
account, no telemetry, and no cloud speech API — matching the original's promise
rather than quietly trading it away for better accuracy.

**Word tracking is an alignment problem, not a transcription problem.** The
script is already known, so the job is finding how far into it you have got. A
modest on-device recogniser plus a forgiving matcher beats a large model, and it
runs comfortably alongside OBS.

## Architecture

```
crates/prompt-core/     Platform-neutral engine — no OS calls, no audio device
├── text.rs             CJK-aware tokenisation, RTL direction inference
├── alignment.rs        [cue] handling and the commit policy
├── script.rs           Parsed script: words, ranges, progress conversions
├── matcher.rs          Character- + word-level speech alignment
├── vad.rs              Level metering and the hysteretic speech gate
└── scroll.rs           Constant-pace scrolling for Classic / Voice-Activated

src-tauri/              Windows shell
├── window_effects.rs   NOACTIVATE, click-through, exclude-from-capture
├── overlay.rs          Placement and multi-monitor geometry
├── audio.rs            Microphone capture and the speech worker
├── speech.rs           Streaming recogniser over the sherpa-onnx C API
├── model.rs            Model registry and first-run download
├── document.rs         .textream file format — read/write, macOS-compatible
├── backdrop.rs         Mica or blur behind the frameless window
├── settings.rs         Persisted preferences
├── shortcuts.rs        Global shortcuts for hands-free control
├── diagnostics.rs      Crash and background-error logging
├── session.rs          Live session state and the webview-facing DTOs
└── lib.rs              Commands, events, tray icon

src/                    Svelte UI
├── App.svelte          Editor, settings panel and transport dock
├── Chrome.svelte       Title bar and resize grips for the frameless window
├── LiquidStart.svelte  The voice-reactive transport control
├── Overlay.svelte      The prompter pill
└── lib/                Typed command wrappers, spring integrator, file dialogs, toasts
```

The engine deliberately knows nothing about Windows. That keeps it testable
without a microphone and without launching the app.

### Windows specifics

| Concern | Mechanism |
|---|---|
| Never steals focus | `WS_EX_NOACTIVATE`, applied once at startup |
| Out of Alt-Tab | `WS_EX_TOOLWINDOW` |
| Clicks pass through to OBS | `WS_EX_TRANSPARENT` |
| Invisible to screen share | `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)`, needs Windows 10 2004+ |
| Sits above the taskbar | Plain always-on-top window, **not** a registered AppBar — an AppBar shrinks every maximised window and leaves the work area wrong if the app dies |
| Never runs twice | `tauri-plugin-single-instance`, registered first — a second launch just refocuses the first |
| Closing tucks the editor away | `CloseRequested` intercepted on the main window only; the overlay and any running session are untouched |
| Quit during a take | Tray Quit asks for confirmation while a session is active; ordinary idle Quit remains immediate |

### The three guidance modes

| Mode | Driven by | Microphone |
|---|---|---|
| **Word Tracking** | `PromptMatcher` fed transcript windows | Required |
| **Classic** | `PaceScroller`, gate held open | Not needed |
| **Voice-Activated** | `PaceScroller` gated by `VoiceActivityDetector` | Required |

## Speech recognition

Word Tracking runs a streaming Zipformer transducer through sherpa-onnx. The
model is downloaded on first use into the app data directory and never ships in
the installer.

`sherpa-rs` only wraps sherpa-onnx's *offline* recogniser, which decodes a
finished buffer. A teleprompter cannot wait for the presenter to stop talking,
so [`speech.rs`](src-tauri/src/speech.rs) calls the online C API directly.

Audio capture lives in Rust rather than in the webview. Recognition needs raw
PCM, and opening the same input device twice — once for WebAudio metering, once
for the recogniser — fails on exclusive-mode hardware. One capture path feeds
both the level meter and the transcriber.

### Languages

The macOS app asks the operating system which languages it can transcribe and
offers those, which on a Mac is dozens — Apple ships them. Windows cannot be
asked the same question usefully: its own recogniser covers English, French,
German, Japanese, Mandarin and Spanish, and nothing else. Copying the
architecture would mean *fewer* languages, not more.

So the model registry plays that role instead, and a language is available
exactly when somebody has published a streaming model for it:

| | Size |
|---|---|
| English (small) — fastest, the default | 42 MB |
| English, German, French | 71 MB each |
| Spanish | 156 MB |
| Turkish | 73 MB |
| Chinese (Mandarin) | 77 MB |
| Arabic, Indonesian, Japanese, Russian, Thai, Vietnamese (one model) | 339 MB |

Turkish uses [seda-v0.1](https://huggingface.co/atasoglu/seda-v0.1), a
streaming Zipformer2 transducer trained on Common Voice and the ISSAI Turkish
Speech Corpus (Apache-2.0). Its transcripts are lowercase, so the matcher folds
`I`, `İ`, `i` and `ı` together — Unicode's default lowercase gets Turkish wrong,
and a capitalised script line would otherwise never match what was said.

Adding a language is a few lines in [`model.rs`](src-tauri/src/model.rs) and a
published model to point at.

## Script files

`.textream` files are the same format the macOS app writes: a JSON array of
page strings, nothing else. A script saved on one platform opens cleanly on
the other — the format was kept exactly as-is rather than inventing a Windows
one, since there was no reason to diverge from something this simple.

Multi-page scripts are out of scope here (see the roadmap), so opening a file
with more than one page flattens them into the single script this app edits,
each former page separated by a blank line. Nothing is dropped — a script
written on a Mac with several pages still opens here in full, just without the
page boundaries.

Markdown and plain-text files open as scripts too, so a talk kept in a notes
app needs no copying. Markdown keeps what is read aloud and drops the
formatting — heading marks, emphasis, link URLs, images, code blocks, comments
and frontmatter — and a horizontal rule becomes a paragraph break. Plain text
is read as it is. Saving always writes `.textream`.

The script itself is always autosaved as part of your settings, so `.textream`
files are for moving a script between machines or sharing it with someone
else, not the only copy of anything.

## Building

Requires:

- Rust 1.80+ with the MSVC toolchain
- Bun
- WebView2 (preinstalled on Windows 11)
- **LLVM** — `sherpa-rs-sys` generates its bindings with bindgen, which needs
  `libclang.dll`

```bash
winget install LLVM.LLVM
```

The default install location is enough — bindgen finds `libclang.dll` there on
its own, with no environment variable. If yours lives elsewhere, point
`LIBCLANG_PATH` at the directory containing it.

```bash
bun install
```

Run the app in development:

```bash
bun run app
```

Build the installer:

```bash
bun run app:build
```

Build the installer for a release:

```bash
bun run release
```

A binary embeds the absolute paths of what it was compiled from — Rust panic
locations, and `__FILE__` in the sherpa-onnx library this build compiles with
MSVC — and on a developer's machine those paths hold the account name. The
release build therefore runs through two commands of
[wayBetter](https://git.crt.fyi/CRT/waybetter)'s CLI (set `WAYBETTER_CLI` to its
`packages/waybetter/bin/waybetter.mjs`, or have `waybetter` on the `PATH`):
`build-env` builds with those paths remapped or trimmed, and `privacy-scan`
opens the finished installer and fails the release if the account name, or any
name listed in the file `WAYBETTER_FORBIDDEN_TERMS` points at, is still in it.
Reviewed false positives live in `privacy-allowlist.txt`. It needs CMake and
7-Zip, and only an installer that passed is published.

`WAYBETTER_RELEASE_CHECK` names the scanner command when it is not the CLI's
own `privacy-scan`.

Run the test suite:

```bash
cargo test --workspace
```

## Roadmap

- [x] `prompt-core` — engine, cue handling, matcher, VAD, pacing
- [x] Tauri shell: top-centre pill, floating, fullscreen, transport strip
- [x] Hide-from-capture, click-through, non-activating overlay
- [x] System tray
- [x] Classic and Voice-Activated modes end to end
- [x] On-device streaming speech recognition — Word Tracking works
- [x] A model registry covering several languages
- [x] Turkish
- [x] Settings that persist across launches
- [x] Font, size, colour and opacity
- [x] Pause, hold, and mute from the transport dock
- [x] Tap a word to jump; scroll to catch up
- [x] `.textream` files — the same format the macOS app writes
- [x] Global shortcuts — start, hold and mute without leaving the camera
- [x] First-run welcome, and error messages that say what to do
- [x] Closes to the tray instead of quitting; a second launch refocuses it
- [x] A toast when a shortcut-triggered start fails with the window hidden
- [x] A crash log, since a release build has no console to catch one
- [x] Skipped-sentence recovery and re-read follow
- [x] A noise-floor-aware voice gate, and microphone reconnect
- [x] Movable, resizable floating window; adjustable fullscreen
- [x] A taskbar strip of Stop, Hold and Mute controls
- [x] Markdown and plain-text scripts
- [ ] Update check
- [ ] A signed installer

### Deliberately out of scope

The macOS app has years of features this port is not chasing. Skipped on
purpose, not forgotten:

- **Remote connection** — the browser view with QR pairing. If you want your
  script on a phone, the original does it well.
- **PowerPoint notes import**, multi-page scripts, mirror output for prompter
  rigs, and Sidecar-style external display modes.

The goal here is a complete, solid teleprompter on Windows, not feature parity.

## Credits

Textream is [Fatih Kadir Akın](https://fka.dev)'s work, from an original idea by
[Semih Kışlar](https://x.com/semihdev). This port exists because that app is
good enough to want on another platform, and it carries the Textream name and
icon with his blessing. The cue syntax, the three guidance modes, and the
approach to word tracking are all his design.

- Original macOS app: [github.com/f/textream](https://github.com/f/textream)
- Textream for Windows: [CRTkafa](https://x.com/CRTkafa) and
  [Emrah](https://x.com/vebaban_), at
  [git.crt.fyi/CRT/textream-windows](https://git.crt.fyi/CRT/textream-windows)
  - Windows port: [CRTkafa](https://x.com/CRTkafa)
  - Turkish speech recognition: [Emrah](https://x.com/vebaban_) — first
    published in his repository,
    [github.com/veysiemrah/textream-windows](https://github.com/veysiemrah/textream-windows)

Speech recognition uses [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) by
the k2-fsa team, with streaming models published by
[csukuangfj](https://huggingface.co/csukuangfj) and, for Turkish,
[atasoglu](https://huggingface.co/atasoglu).

The dyslexia-friendly typeface is
[OpenDyslexic](https://opendyslexic.org) by Abbie Gonzalez, bundled under the
SIL Open Font License — see
[the licence](src/assets/fonts/OpenDyslexic-OFL.txt).

## License

MIT, matching the original. Portions of the script-alignment, cue-handling and
voice-activity logic are reimplementations of algorithms from
[f/textream](https://github.com/f/textream); see [LICENSE](LICENSE).
