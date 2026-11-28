<p align="center">
  <img src="docs/icon.png" alt="BrewDock icon: a waving coffee mug" width="128" height="128">
</p>

<h1 align="center">BrewDock</h1>

<p align="center">
  <strong>Homebrew in your menu bar.</strong><br>
  A free, open-source Homebrew GUI for macOS. Browse, install, update and remove your Mac apps and tools without opening the Terminal.
</p>

<p align="center">
  <a href="https://github.com/RossNicholson/brewdock/releases/latest"><img src="https://img.shields.io/github/v/release/RossNicholson/brewdock?label=release&color=C3C7F6&labelColor=232428" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-F6E2A4?labelColor=232428" alt="macOS 13 or later">
  <img src="https://img.shields.io/badge/Swift-6-F6C3B4?labelColor=232428" alt="Swift 6">
  <img src="https://img.shields.io/badge/signed%20%26%20notarized-yes-C2E6D6?labelColor=232428" alt="Signed and notarized">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-DCD2F0?labelColor=232428" alt="GPL-3.0 licence"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
    <img src="docs/screenshot-light.png" alt="BrewDock's panel: an Updates ready banner above a list of installed apps with their icons" width="380">
  </picture>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#keyboard">Keyboard</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#build-from-source">Build</a> ·
  <a href="https://rossnicholson.dev/brewdock">Website</a>
</p>

---

## Install

```bash
brew tap RossNicholson/tap
brew trust --cask rossnicholson/tap/brewdock
brew install --cask brewdock
```

Homebrew 7 asks you to trust casks from other taps before installing them. On older versions of Homebrew, skip the `brew trust` line.

Then click the mug in your menu bar, or press **⌥⌘B** from any app.

**Requirements:** macOS 13 Ventura or later · [Homebrew](https://brew.sh) · Apple Silicon or Intel

### Updating

BrewDock checks for new versions of itself. Open **Settings → Check for updates → Update BrewDock**, and it quits, updates and reopens on its own. You can also run `brew upgrade --cask brewdock` in Terminal.

> **On BrewDock 1.2 or earlier with Homebrew 7?** If *Update BrewDock* fails, update once from Terminal. 1.3 and later handle this themselves:
> ```bash
> brew upgrade --cask rossnicholson/tap/brewdock
> ```

---

## Features

### Your apps and tools
- **Apps:** every Homebrew cask, with its real icon. Click to open; hover or right-click to update, show in Finder or uninstall.
- **Tools:** the formulae you installed come first. Dependencies Homebrew added for you are folded away below. Click a tool to open it in Terminal or iTerm2.
- **Services:** start, stop and restart Homebrew services like PostgreSQL and Redis.

### Updates
- **Background checks:** BrewDock refreshes Homebrew's package list every few hours. An orange dot on the menu bar icon means updates are waiting.
- **Update alerts:** optional notifications when new versions come out. Each update is announced once.
- **Update all,** or one at a time, with live progress ("Downloading…", "Unpacking…") instead of a bare spinner.
- **Auto-update:** off by default. Turn it on in Settings and BrewDock updates all your apps and tools every 10 minutes. Apps that are open wait until you quit them, and held packages are skipped.
- **Don't update:** right-click to hold a package at its current version. Tools use `brew pin`, so Terminal's `brew upgrade` respects it too.
- **Self-updating apps:** optionally include apps like Chrome and Slack, which Homebrew normally leaves out of updates.

### Discover
- **230+ hand-picked apps and tools** in 10 categories: browsers, development, AI, databases, DevOps, design, productivity, communication, security and utilities.
- **Search all of Homebrew:** type two or more letters and BrewDock also searches Homebrew's full catalogue.
- **One-click install,** with live progress.
- **From the maker of BrewDock:** [Mop Up](https://rossnicholson.dev/mopup) (a free Mac cleaner), [ClawdBar](https://rossnicholson.dev/clawdbar) (Claude Code usage in the menu bar) and [KeyBar](https://rossnicholson.dev/keybar) (API keys for Claude Code, kept in your Keychain) are listed first.

### Your apps on every Mac
- **Remember my apps:** BrewDock offers to keep a list of the apps and tools you installed in your iCloud Drive (or turn it on in Settings). Install BrewDock on a new Mac and it says **Welcome back**, with what your other Macs have that this one doesn't. One click shows them in Discover, under "From <your Mac's name>", with one-click install or Install all.
- Nothing installs without you asking. Right-click anything you don't want on this Mac and choose "Don't suggest this on this Mac".
- Uninstalling on one Mac never removes anything from the others.

### Housekeeping
- **Brewfile:** back up your setup, restore it on a new Mac, see what's missing, or remove anything not in the file.
- **Free up space:** see how much room old versions and cached downloads take, and clear them in one click.
- **Homebrew 7 trusted taps:** if Homebrew refuses a package from a tap you haven't trusted, BrewDock tells you which one, and asks before trusting it.

### Native and light
100% SwiftUI, with no Electron. It has light and dark mode, VoiceOver support, and a small mug who waves hello. Want more room? Drag the grip in the panel's bottom-right corner to make it bigger; BrewDock remembers the size.

<table>
  <tr>
    <td align="center"><img src="docs/tools.png" alt="Tools tab: your tools listed above folded dependencies" width="190"><br><sub><b>Tools</b></sub></td>
    <td align="center"><img src="docs/services.png" alt="Services tab: PostgreSQL and Redis started, nginx stopped, MySQL in error" width="190"><br><sub><b>Services</b></sub></td>
    <td align="center"><img src="docs/discover.png" alt="Discover tab: curated apps with install buttons" width="190"><br><sub><b>Discover</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/settings.png" alt="Settings: update alerts, auto-update, self-updating apps, remember my apps, shortcut, launch at login, free up space" width="150"><br><sub><b>Settings</b></sub></td>
    <td align="center"><img src="docs/brewfile.png" alt="Brewfile: export, install, what's missing, remove unlisted" width="150"><br><sub><b>Brewfile</b></sub></td>
    <td align="center"><img src="docs/screenshot-dark.png" alt="BrewDock in dark mode" width="190"><br><sub><b>Dark mode</b></sub></td>
  </tr>
</table>

---

## Keyboard

| Keys | What it does |
|---|---|
| **⌥⌘B** | Open BrewDock from any app, with the cursor in search (turn off in Settings) |
| **Esc** | Close the panel |
| **Right-click** a row | Open, Update, Show in Finder, Don't update, Uninstall… |

---

## Privacy

BrewDock collects nothing: no analytics, no accounts, no tracking. It runs the `brew` command on your Mac, and Homebrew does the downloading. The icons in Discover ship with the app, so browsing it makes no network requests.

If you turn on **Remember my apps**, BrewDock saves the names of your installed apps and tools, and your Mac's name, to `iCloud Drive/BrewDock/Macs/` in your own iCloud Drive. Apple syncs that folder between your Macs; nothing goes anywhere else. Turning it off deletes this Mac's list. While it's off, BrewDock only looks in that folder, to offer your other Macs' apps on a new Mac; it saves nothing until you say yes.

---

## FAQ

**Is BrewDock a Cakebrew alternative?**
Yes. Like Cakebrew, it's a free Homebrew GUI for the Mac. BrewDock lives in the menu bar rather than a window, and it also manages casks, Homebrew services, Brewfiles and Homebrew 7's trusted taps.

**Homebrew says it's "refusing to load" a cask from an untrusted tap.**
Homebrew 7 needs you to trust casks from taps other than its own. BrewDock shows a *Trust needed* banner naming the cask and its tap. Click **Trust** to allow it, and BrewDock retries whatever was refused.

**Chrome, Slack or Zoom never show an update.**
Those apps update themselves, so Homebrew skips them by default. Turn on **Settings → Self-updating apps** to include them.

**Can BrewDock keep everything updated automatically?**
Yes. Turn on **Settings → Auto-update** (it's off by default) and BrewDock runs `brew update` and upgrades all your apps and tools every 10 minutes. Apps that are open are updated once you quit them, and anything set to **Don't update** is left alone.

**macOS says "BrewDock was prevented from modifying apps on your Mac".**
macOS's App Management setting stops apps changing other apps unless you allow it. Updates still install, but Homebrew has to delete and reinstall each app to do it, and that can reset the app's notification settings or its place in the Dock. BrewDock shows a *Let BrewDock update apps* card when this happens: click **Open**, then turn on BrewDock in **System Settings → Privacy & Security → App Management**.

**An update or install failed.**
The message at the bottom of the panel includes Homebrew's reason. If BrewDock's own update fails, its log is at `~/Library/Application Support/BrewDock/brewdock-self-upgrade.log`.

**How do I uninstall BrewDock?**
Right-click it in the Apps tab, or run `brew uninstall --cask brewdock`. Add `--zap` to remove its settings too.

---

## Build from source

```bash
brew install xcodegen
git clone https://github.com/RossNicholson/brewdock.git
cd brewdock
xcodegen generate
open BrewDock.xcodeproj   # then press ⌘R
```

The `.xcodeproj` is generated from `project.yml`, so re-run `xcodegen generate` after editing that file or adding files.

| Command | What it does |
|---|---|
| `make test` | Run the unit tests |
| `make check-catalog` | Check the Discover catalog against Homebrew for renamed or retired packages (also runs weekly in CI) |
| `make discover-icons` | Download icons for new Discover entries into the app (it ships them, so Discover needs no network) |
| `make screenshots` | Render the panel and popovers with sample packages into `build/screenshots` |
| `make release VERSION=x.y.z` | Ship a release; see [RELEASING.md](RELEASING.md) |

Bug reports, feature ideas and pull requests are welcome. [Open an issue](https://github.com/RossNicholson/brewdock/issues) to start.

---

## Support

BrewDock is made by [Ross Nicholson](https://rossnicholson.dev). For help, see the [support page](https://rossnicholson.dev/support) or email support@rossnicholson.dev.

If BrewDock saves you time, you can [buy me a coffee](https://buymeacoffee.com/rossnicholson) ☕

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Ross-F6E2A4?logo=buy-me-a-coffee&labelColor=232428)](https://buymeacoffee.com/rossnicholson)

---

## License

GPL-3.0. See [LICENSE](LICENSE).

The look and the menu bar panel come from [HouseStyle](https://github.com/RossNicholson/mac-house-style) (MIT), shared with my other Mac apps, ClawdBar, Mop Up, KeyBar, Repo Radar, MacPing, Taurine and Dr. Mac. Its bundled fonts, Barlow Condensed and Geist Mono, are under the SIL Open Font License. Homebrew is a separate project and isn't affiliated with BrewDock.
