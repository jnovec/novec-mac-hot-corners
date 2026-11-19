[Čeština](README.md) | **English**

# Rohy

Rohy is a native macOS app. Version **2.0 alpha** lets each corner run an ordered action sequence, reorderable by drag and drop. The searchable keyboard-shortcut catalog contains **1,858 combinations** of supported keys and modifiers; custom shortcuts can also be entered manually.

![NOVEC Mac Hot Corners v0.2 – graphical settings for all four hot corners](docs/images/novec-hot-corners-gui-v0.2.webp)

*Settings preview in v0.2 — choose a different action for each corner.*

## App languages

The application follows the preferred language from macOS: **Czech, English, or German**, with English as the fallback. Users can override the language per app in **System Settings → General → Language & Region → Applications**, then restart the app. Translations are bundled in the app and work offline.

## Four corners — your rules

Choose an action separately for each screen corner in **Rohy → Hot Corner Settings…** in the menu bar. Each corner can run an ordered sequence; drag actions to reorder them.

- Mission Control, show application windows, or show desktop (native macOS actions)
- Screenshot toolbar, system-wide Dictation using **Fn + D**, or Enter
- A searchable catalog of 1,858 supported key/modifier combinations, or a manually entered shortcut such as `cmd+shift+5`, `ctrl+up`, or `fn+d`
- A command executed visibly in macOS Terminal
- An installed application selected with the file chooser
- Disable a corner individually

The settings GUI includes a visual screen diagram, enable switches and adjustable hover delay. Actions are saved locally and apply immediately. The physical MacBook **F5 microphone key is not changed**.

The default mapping remains:

| Corner | Default |
|---|---|
| Top-left | Mission Control |
| Top-right | macOS Dictation (Fn + D) |
| Bottom-left | Screenshot |
| Bottom-right | Return / Enter |

## Install

1. Open [GitHub Actions](https://github.com/jnovec/novec-mac-hot-corners/actions/workflows/build-release.yml) and select a successful run from `feature/rohy-v2-alpha`.
2. Download its **Rohy-macOS-universal** artifact, extract it, then open `install.command` next to `Rohy.app`.
3. Allow Rohy in System Settings → Privacy & Security → Accessibility, and enable Dictation in Keyboard settings.
4. Open settings from the Rohy menu-bar icon.

The installer backs up any previous version, installs into `~/Applications`, starts the app and registers quiet autostart on GUI login. No n8n server, Docker or administrator access is required.

**Security and permissions:** The public CI release is ad-hoc signed, not signed with an Apple Developer ID and not notarized. On download macOS may require **Open Anyway** after you review and trust the package. Updates may require re-approving Accessibility. The optional Terminal action executes **only the command you explicitly enter**, with your current user permissions, and macOS may request permission to automate Terminal. Avoid untrusted commands.

## Building from source

```sh
xcrun swiftc -O Sources/*.swift -o novec-hot-corners
./novec-hot-corners --self-test
```

The [GitHub Actions workflow](https://github.com/jnovec/novec-mac-hot-corners/actions/workflows/build-release.yml) builds and tests for Apple Silicon (`arm64`) and Intel (`x86_64`) on GitHub's macOS runners, combines a universal binary, creates a local ad-hoc app signature, and attaches a ZIP and SHA-256 checksum to each `v*` GitHub Release.

## Implementation

- Native SwiftUI settings UI plus menu bar status item (AppKit)
- Preferences stored locally using UserDefaults
- Custom corner polling: 350 ms default hover dwell, one activation per visit, 2-second cooldown
- Multimonitor detection via `NSScreen`
- Local keyboard events using macOS Accessibility / CGEvent APIs
- Native desktop/workspace actions controlled through macOS Dock hot corners
- Log: `~/Library/Logs/NOVEC-HotCorners.log`

CI verifies compilation, architecture, signature and corner mapping but cannot simulate macOS GUI approval or external application behavior. Practical GUI and Terminal/Automation permissions should be validated on the target Mac.

This repository contains only the standalone NOVEC Mac Hot Corners app.
