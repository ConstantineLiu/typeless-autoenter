

# Typeless AutoEnter

[![macOS](https://img.shields.io/badge/platform-macOS-lightgrey)](https://www.apple.com/macos/)
[![Objective-C](https://img.shields.io/badge/language-Objective--C-blue)](https://developer.apple.com/documentation/objectivec)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[中文](README_CN.md) | **English**

Automatically presses Enter and/or Tab after [Typeless](https://typeless.com) finishes voice-to-text input on macOS.

## Why

Typeless pastes recognized text via `Cmd+V`, but many workflows still need a follow-up key press. This tool detects that paste event and simulates Enter and/or Tab after a 500ms delay, so your hands can stay off the keyboard entirely.

## Codex workflow

This release adds a Codex-oriented Tab flow:

1. Turn on `AutoTab` with `Ctrl + Shift + Tab`
2. Speak with Typeless
3. After Typeless pastes text, this app sends `Tab` automatically

In Codex UIs/workflows where `Tab` means "queue next command", your new command is pushed behind the currently running task.  
Note: the queue behavior itself is provided by the target app (Codex), while this tool is responsible for sending the key event at the right time.

## What's new (2026-11)

### Features

- The HUD now appears on the display that holds your focused window, instead of whichever screen macOS considers "main"
- Type Out also covers ZCode

### Bug fixes

- Fixed the HUD sometimes not showing up: the shortcut still toggled the state, but the HUD window landed on another Space (e.g. a display showing a full-screen app). The HUD now joins full-screen Spaces too
- Type Out only types text that Typeless itself wrote to the clipboard (marked with `org.nspasteboard.TransientType`). If the clipboard has already been restored to your own content, the original `Cmd+V` goes through untouched instead of typing out your clipboard

## What's new (2026-10)

### Features

- **Type Out (Terminals)**: in VS Code, Cursor, ZCode, Terminal, iTerm2, Ghostty and Warp, the app swallows Typeless's `Cmd+V`, reads the clipboard and types the text in small chunks of synthetic key events. Terminal apps like Claude Code fold pasted input into `[Pasted text #N +X lines]`; typed input is never folded. Toggle it from the menu (on by default)
- While typing, the input source is temporarily switched to an ASCII layout so a Chinese IME cannot swallow the synthetic keys, then restored
- Auto Enter/Tab waits until typing has finished, then fires after the usual 500ms
- All toggles (AutoEnter / AutoTab / Type Out / hotkey listening / UI language) persist across restarts via `NSUserDefaults` (domain `com.user.typeless-autoenter`)
- Hotkey listening can be turned off per shortcut from the menu, without rebuilding

### Bug fixes

- Fixed a HUD being dismissed by the previous HUD's fade-out when shortcuts are pressed in quick succession

## What's new (2026-03)

### Features

- `AutoEnter` and `AutoTab` are independent toggles and can be enabled together
- New global shortcut: `Ctrl + Shift + \`` to show a status snapshot without changing toggle state
- UI language switching is built in (default Chinese, in-app toggle to English)
- Startup language override is supported via `--lang`, `--ui-lang`, and `TYPELESS_UI_LANG`
- Permission UX upgrade: automatically opens the Accessibility page when permission is missing

### Bug fixes

- Fixed accidental `Cmd+Tab` behavior by clearing modifier flags before posting synthetic key events
- Fixed status snapshot highlight logic: Enter and Tab are now independently bright/dim
- Fixed HUD icon alignment: single-icon and dual-status rendering are centered correctly
- Status bar Tab icon now uses a single symbol (`⇥`) for stable cross-device rendering
- Refined status bar spacing and baseline alignment for Enter/Tab icon pairing

## How it works

1. Scans running processes every 30s to find Typeless by name
2. Listens for global `keyDown` events via `CGEvent Tap`
3. Filters by PID — only reacts to `Cmd+V` from the Typeless process
4. Waits 500ms (resets if another `Cmd+V` arrives), then simulates enabled key actions (Enter and/or Tab)
5. With Type Out on and a terminal app in front, the `Cmd+V` is swallowed and the clipboard text is typed instead; step 4 starts after typing ends

## Build

```bash
chmod +x build.sh
./build.sh
```

Requires Xcode Command Line Tools (`xcode-select --install`).

The build script compiles the source, packages it into a `TypelessAutoEnter.app` bundle, and code-signs it. The `.app` bundle ensures macOS reliably remembers the Accessibility permission across restarts.

## Usage

```bash
open TypelessAutoEnter.app
# or run the binary directly:
TypelessAutoEnter.app/Contents/MacOS/typeless-autoenter
```

### UI copy (Chinese / English)

Default UI copy is **Chinese**.

Switch to English UI:

1. Open the menu bar app menu
2. Click `界面语言：中文` once
3. It will become `UI Language: English` and all UI text switches to English

Switch back to Chinese UI:

- Click `UI Language: English`

Start directly in English UI (without manual click):

```bash
# option 1: command argument
TypelessAutoEnter.app/Contents/MacOS/typeless-autoenter --lang en

# option 2: environment variable
TYPELESS_UI_LANG=en open TypelessAutoEnter.app
```

Supported values: `en`, `english`, `zh`, `cn`, `zh-cn`, `chinese`.

On first launch, macOS requires **Accessibility** permission. If permission is missing, the app opens the Accessibility settings page automatically and shows an alert with the binary path.

**Steps to authorize:**

1. Open **System Settings** (or System Preferences on older macOS)
2. Go to **Privacy & Security → Accessibility**
3. Click the **+** button (you may need to unlock with your password first)
4. Navigate to `TypelessAutoEnter.app` and add it
5. Make sure the toggle next to it is **enabled**
6. Relaunch the app

You only need to do this once. The `.app` bundle has a stable `CFBundleIdentifier`, so macOS remembers the permission even after recompiling.

### System UX updates

- Clearer runtime prompts for toggles and status snapshot
- Automatic jump to **Accessibility** settings when permission is missing
- Permission alert now explicitly reminds you to relaunch the app after granting access
- HUD layout tuned for two-key status text, with the same frosted-glass style
- Status snapshot now renders Enter/Tab independently: enabled key is bright, disabled key is dim
- Status bar icon rendering updated to symbol-based `⇥` + tuned spacing/baseline

### Menu bar

A menu bar icon appears (`↩`, `⇥`, or `↩  ⇥`). Click it to toggle `AutoEnter` / `AutoTab`.

- Enabled: icon at full opacity
- Disabled: icon grayed out

### Global shortcut

`Ctrl + Shift + Enter` toggles `AutoEnter`.

`Ctrl + Shift + Tab` toggles `AutoTab`.

`Ctrl + Shift + \`` shows the current state snapshot (`Enter` + `Tab`) without toggling.

A frosted-glass HUD flashes on the display holding your focused window for both toggle and state snapshot actions.

The `Ctrl + Shift + \`` shortcut is matched by physical keycode (`kVK_ANSI_Grave`), so it works regardless of current input method (English/Chinese/etc.).

### Shortcut management (disable / modify)

Disable a shortcut: turn off its "Hotkey Listen" item in the menu bar menu. No rebuild needed; the key then passes through to the app.

Change a shortcut key: edit `g_hotkey_keycodes` near the top of `typeless-autoenter.m`, then rebuild with `./build.sh`. The `Ctrl + Shift` modifier is fixed; the menu labels follow the new key automatically.

Useful constants:

| Flag | Key |
|------|-----|
| `kCGEventFlagMaskControl` | Ctrl |
| `kCGEventFlagMaskShift` | Shift |
| `kCGEventFlagMaskCommand` | Cmd |
| `kCGEventFlagMaskAlternate` | Option |
| `kVK_Return` | Enter |
| `kVK_Tab` | Tab |
| `kVK_ANSI_Grave` | ` (backquote / tilde key) |

### Toggle via script

```bash
./toggle.sh
```

Sends `SIGUSR1` to toggle without touching the menu bar. It reads the PID from `/tmp/typeless-autoenter.pid`.

## Customization

The delay before auto-pressing keys defaults to **500ms**. To change it, edit `DELAY_SEC` in `typeless-autoenter.m`:

```c
static const CFTimeInterval DELAY_SEC = 0.5;  // change to your preferred delay in seconds
```

Then recompile with `./build.sh`.

## Auto-start (launchd)

1. Edit `com.user.typeless-autoenter.plist` — replace the path with the actual path to your `.app` bundle's binary:
   ```
   /path/to/TypelessAutoEnter.app/Contents/MacOS/typeless-autoenter
   ```
2. Copy to LaunchAgents and load:

```bash
cp com.user.typeless-autoenter.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.user.typeless-autoenter.plist
```

## License

This project is licensed under the [MIT License](LICENSE).
