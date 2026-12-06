# Nookorgni Notch

A free, original notch overlay for MacBook that turns the camera housing into a
small, useful part of macOS — an iPhone-style Dynamic Island for your desktop.

Nookorgni Notch stays invisible and click-through until it has something worth
showing. When music plays, when the volume or brightness changes, when a timer
runs or when the screen locks, a compact shape appears in the notch band and
goes away again on its own. Hover over the notch and it opens into a small
panel with music controls, system stats, timers, notes, tasks, clipboard
history and a file shelf.

Everything happens locally: no account, no license, no telemetry, no network
access.

Nookorgni Notch is an independent project written from scratch. It is not a
copy of, and is not affiliated with, any commercial notch app.

---

## The idea

A MacBook notch is dead space: a black cutout you can't use. Nookorgni Notch
treats it as a screen edge display.

- Nothing is drawn until an activity needs attention.
- Everything it draws stays inside the menu bar band, flush with the physical
  notch — nothing hangs below it or covers your windows.
- The overlay never activates or steals focus from the app you are using.
- When idle, the overlay is fully click-through, so menus and desktop icons
  work exactly as before.

---

## What you see

| Moment | What appears |
| --- | --- |
| **Idle** | Nothing. A tiny invisible hot zone sits exactly over the notch. |
| **Media playing** | A wide pill beside the notch: album art on the left, a live equalizer on the right — the iPhone compact-island look. |
| **Countdown running** | A timer peek with a timer icon, time remaining and a progress bar. |
| **Volume change** | A HUD with a speaker icon, the percentage in large type, and segmented level bars. |
| **Brightness change** | A HUD with a sun icon and a long slider showing the new level. |
| **Screen locked** | A small lock glyph in the island, like an iPhone lock screen. |
| **Hover the notch** | The panel drops down, with up to seven tabs. |
| **Pointer leaves** | The panel slides back into the notch. |

The HUDs hide again after about 1.5 seconds. The lock glyph disappears on the
next activity or when the screen unlocks.

## The panel

Hover over the notch to open it. Tabs are chosen from the icon strip; each tab
shows its name when selected.

- **Music** — artwork, title and artist, elapsed and remaining time, a progress
  line, and previous / play-pause / next controls. Works with Apple Music,
  Spotify, browsers, podcasts — anything that reports Now Playing information.
- **System** — live CPU load with a sparkline, memory used versus installed,
  network download and upload rates with sparklines, battery, and free disk
  space.
- **Timers** — countdown with 5 / 10 / 25 minute presets, play-pause and reset;
  an independent stopwatch; and a focus bar for a 25-minute work / 5-minute
  break Pomodoro cycle. Focus mode can optionally keep the Mac awake for the
  session. Finishing plays a short sound and pins the panel open.
- **Notes** — quick notes stored locally, with copy and delete.
- **Tasks** — a lightweight to-do list with an open counter, per-item toggle,
  delete, and "clear completed".
- **Clipboard** — recent text history with search, pin, copy and delete.
  Captures text only, skips transient and concealed pasteboard types, and keeps
  everything in memory — nothing is written to disk.
- **Shelf** — drag files onto it to hold them temporarily; open, reveal, copy
  the path, remove, or send one file (or all of them) via AirDrop.

When nothing is playing, the panel shows a clock and battery instead.

## Install

Download **Nookorgni Notch.dmg**, open it, and drag **Nookorgni Notch** onto the
Applications shortcut.

The app is ad-hoc signed rather than notarized, so the first launch may need
right-click → Open. After that it launches normally.

Nookorgni Notch has no Dock icon; it lives in the menu bar.

## Using it

- **Open the panel:** hover over the notch, or choose "Show Panel" from the
  menu bar icon. Move the pointer away to close it, or click the panel
  background to dismiss.
- **Hide the overlay:** choose "Hide Nookorgni Notch" in the menu bar menu to
  remove the overlay and its hover hot zone completely. "Show Nookorgni Notch"
  brings it back. The choice is remembered between launches.
- **Settings:** hover-to-expand, haptics, which modules are visible, the default
  countdown length, and the timer sound.
- **Launch at Login:** installs a user LaunchAgent. Enable it only when the app
  lives in `/Applications`.
- **Quit** from the menu bar menu.

### URL commands

The app registers the `nookorgni://` scheme:

```bash
open "nookorgni://timer?minutes=10"     # start a countdown and show Timers
open "nookorgni://break"                # start the 5-minute break phase
open "nookorgni://note?text=Buy%20milk" # add a note and show Notes
```

Each command expands and pins the panel so you can see the result. This makes
Nookorgni Notch easy to drive from Shortcuts, scripts, or other apps.

## How it works

Nookorgni Notch is a single small AppKit + SwiftUI app. The interesting parts:

- **Overlay.** A borderless, non-activating `NSPanel` sits above the menu bar,
  sized from the screen's safe-area insets so it matches the physical notch.
  Pointer hover is detected by polling against the panel frame, which keeps
  working while the window resizes. Expansion animates the window frame. While
  collapsed, the panel ignores mouse events, so clicks pass through to whatever
  is underneath.
- **Activity engine.** `ActivityEngine` owns the feature services and derives
  the compact peek from live state, with this priority: volume/brightness HUD >
  countdown > lock > media > idle. The compact value is computed rather than
  stored, so the window always sizes itself to the content it is drawing.
- **Media.** A small bridge loads the system MediaRemote framework into a
  `/usr/bin/perl` host process and streams Now Playing metadata and artwork
  without requiring permissions or entitlements. Playback commands go the same
  way. Artwork is downsampled and cached.
- **Volume and brightness.** A 0.2 s poll reads the output volume with
  CoreAudio and the built-in display brightness through DisplayServices, with
  an IOKit fallback. Any change shows the HUD, so keys, Control Center,
  sliders and hardware controls all work.
- **System stats.** Per-core CPU tick deltas, VM statistics for memory, and
  interface byte counters from the route table, sampled every 1.5 s using
  public APIs only.
- **Timers.** Wall-clock deadlines so a delayed tick never drifts. The ticker
  only runs while a countdown or stopwatch is active.
- **Storage.** Notes and tasks live in UserDefaults. Clipboard history is
  memory-only and cleared on quit. Shelf items are file URLs held in memory.

## Requirements

- macOS 14 or later
- Xcode — only needed to build from source

## Build from source

```bash
bash build-and-make-dmg.sh
```

The script builds a Release app, ad-hoc signs it, verifies the signature, and
writes **Nookorgni Notch.dmg** at the project root.

To run straight from Xcode, open `MacBookNotchApp.xcodeproj` and press Cmd+R.

## Source layout

- `MacBookNotchApp/NotchView.swift` — visuals, tabs, cards, animations
- `MacBookNotchApp/ModulesView.swift` — Notes, Tasks, Clipboard and Shelf panels
- `MacBookNotchApp/Productivity.swift` — notes, tasks, clipboard and shelf
  stores, plus the panel focus helper
- `MacBookNotchApp/NotchController.swift` — panel placement, hover tracking,
  menu bar item, hide/show, launch at login, display changes, URL commands
- `MacBookNotchApp/ActivityEngine.swift` — module host and compact-peek
  derivation
- `MacBookNotchApp/LockAndHUD.swift` — lock-state monitor and volume/brightness
  HUD polling
- `MacBookNotchApp/SystemMonitor.swift` — CPU, memory and network sampling
- `MacBookNotchApp/TimerService.swift` — countdown, stopwatch and Pomodoro
- `MacBookNotchApp/Preferences.swift` — persisted settings
- `MacBookNotchApp/SettingsWindow.swift` — settings form
- `MacBookNotchApp/NowPlaying.swift` — media bridge client and artwork cache
- `MacBookNotchApp/Battery.swift` — battery readings
- `Media/` — the MediaRemote bridge (`NotchMediaBridge.framework` + Perl host
  script); the build copies and signs it into the app bundle

## Known limitations

- **Lock glyph.** macOS usually keeps the login shield above every window, so
  the island — and its lock glyph — may not be visible while the screen is
  actually locked. The glyph is drawn as best effort.
- **MediaRemote is private.** If a future macOS changes it, music information
  may stop updating while the notch, panel, battery and HUDs keep working. A
  small rebuild would fix it.
- **Built-in display only.** The overlay is designed for the internal notched
  display. On external displays it falls back to a floating pill below the
  menu bar.
- **Not notarized.** Ad-hoc signing means Gatekeeper asks for confirmation on
  first launch on a fresh Mac.

## Privacy

Nookorgni Notch makes no network requests, has no accounts, no analytics and no
update mechanism. Notes, tasks and preferences stay on your Mac; clipboard
history is never written to disk.

## License

Do whatever you want with this code — it's yours. Built as an original work
for personal use.
