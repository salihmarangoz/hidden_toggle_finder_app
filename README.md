<img src="icon/icon.png" width="128" alt="Hidden Toggle icon">

# Hidden Toggle

[![Build](https://github.com/salihmarangoz/hidden_toggle_finder_app/actions/workflows/build.yml/badge.svg)](https://github.com/salihmarangoz/hidden_toggle_finder_app/actions/workflows/build.yml)

A tiny macOS menu bar app that shows or hides hidden files in Finder with one click.

> [!WARNING]
> This project is completely vibecoded. It was written by AI and hasn't been carefully reviewed. Use it at your own risk.

## Features

- **Click** the eye icon in the menu bar to show or hide hidden files (dotfiles, `~/Library`, and so on).
- The icon shows the current state: an open eye means hidden files are visible, and a crossed-out eye means they're hidden.
- **Right-click** the icon for options:
  - **Open at Login**
  - **Quit**
- Starts automatically at login. It registers itself on first launch.
- No Dock icon and no windows.
- Needs no permissions.

Finder restarts after each toggle so it picks up the change. Its windows close and reopen.

## Install

Requires macOS 13 or later. The app runs on both Apple Silicon and Intel Macs.

1. Download `HiddenToggle.zip` from the [latest release](https://github.com/salihmarangoz/hidden_toggle_finder_app/releases/latest) and unzip it.
2. Move `HiddenToggle.app` to your **Applications** folder.
3. The app isn't signed with an Apple Developer ID, so macOS blocks it on first open. Unblock it in one of two ways:
   - **Terminal:** run `xattr -dr com.apple.quarantine /Applications/HiddenToggle.app`, then open the app.
   - **System Settings:** open the app and click **Done** on the warning. Then go to System Settings → Privacy & Security, scroll down, click **Open Anyway** next to the HiddenToggle message, and confirm.
4. Click the eye icon in the menu bar.

### Updating

Quit the app, replace it in Applications, and repeat step 3.

Version 1.1.0 and older could use the Accessibility permission. It isn't needed anymore, so you can remove **HiddenToggle** from System Settings → Privacy & Security → Accessibility.

### Build from source

Requires Xcode or the Xcode Command Line Tools.

```sh
git clone https://github.com/salihmarangoz/hidden_toggle_finder_app.git
cd hidden_toggle_finder_app
make install
```

This builds the app, copies it to `/Applications`, and launches it. Apps you build yourself aren't blocked by macOS, so skip step 3.

### Versions and releases

The app's version comes from git tags. A build of tag `v1.2.0` is version `1.2.0`. A build from a later commit gets a suffix, like `1.2.0-3-gabc1234`. The version appears in the icon's right-click menu.

To publish a release, push a tag like `v1.2.0`. GitHub Actions builds the app and attaches `HiddenToggle.zip` to a new release. Every other push to `main` also builds the app and keeps the zip as a download on the workflow run.

## Uninstall

1. Right-click the icon and uncheck **Open at Login**.
2. Run `make uninstall`.

## How it works

The whole app is [`main.swift`](main.swift). A click flips Finder's `AppleShowAllFiles` setting and relaunches Finder, which is equivalent to running:

```sh
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder
```

Launch at login uses `SMAppService`.

## License

[MIT](LICENSE)
