<img src="docs/img/luna-icon.png" alt="Luna" width="96">

# Luna

**A quiet browser for Windows, designed to make room for the web.**

Luna brings together a flexible workspace, considered visual details and built-in tools for designers. Its native Windows interface is written in Rust; websites run on Microsoft Edge WebView2 (Chromium).

[**Download Luna for Windows**](https://github.com/lavi-design-studio/luna-releases/releases/latest/download/LunaBrowser-win-Setup.exe) · [Release notes](https://github.com/lavi-design-studio/luna-releases/releases/latest) · [Portable ZIP](https://github.com/lavi-design-studio/luna-releases/releases/latest/download/Luna-win-x64.zip) · [macOS](https://github.com/lavi-design-studio/luna-mac-releases)

![Luna with a dark frame and vertical tabs, displaying a page about the Moon](docs/img/hero-liquid-glass-dark.jpg)

> **Luna 2.0.0 is here.** The Windows application has been rebuilt in Rust and no longer needs the .NET desktop runtime. If you're upgrading from 1.x, please read the [password and migration notes](#upgrading-from-1x) before switching.

[Install](#install) · [What's new](#whats-new-in-200) · [Why Luna](#why-luna) · [Figma](#figma) · [Keyboard](#keyboard) · [Known limits](#known-limits)

## Install

### Windows

| Package | Description |
| --- | --- |
| [LunaBrowser-win-Setup.exe](https://github.com/lavi-design-studio/luna-releases/releases/latest/download/LunaBrowser-win-Setup.exe) | Recommended installer with integrated updates |
| [Luna-win-x64.zip](https://github.com/lavi-design-studio/luna-releases/releases/latest/download/Luna-win-x64.zip) | Portable application; extract before launching |

1. Download the installer from the [latest release](https://github.com/lavi-design-studio/luna-releases/releases/latest).
2. Run Setup. Luna installs for your Windows user under `%LOCALAPPDATA%\LunaBrowser` and adds a Start menu entry.
3. Open Luna and make the workspace yours.

Prefer the portable edition? Extract the ZIP to a folder of your choice and run Luna from there.

### Requirements

- 64-bit Windows 10 or Windows 11.
- Microsoft Edge WebView2 Runtime. Windows 11 normally includes it; if missing, get the [Evergreen Runtime from Microsoft](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).
- No .NET runtime is required for Luna 2.0.0.

Luna does not yet have a Windows publisher certificate, so SmartScreen may display a warning when you run Setup. Download packages from this repository and refer to the [release notes](https://github.com/lavi-design-studio/luna-releases/releases/latest).

### Upgrading from 1.x

Existing 1.x installations with automatic updates enabled are eligible for the Rust upgrade. The release is designed to carry across existing sessions, tabs, spaces, bookmarks, history, extensions and settings. Before the first launch, Luna creates a backup of settings, sessions, history and bookmarks in `%LOCALAPPDATA%\Luna\backup-before-2.0.0`.

> [!IMPORTANT]
> Luna 2.0.0 no longer includes built-in password saving or password autofill. Previously saved passwords are not deleted by this change, but Luna will no longer fill them. Use a password-manager extension for future password autofill. Address and other form autofill are still available; existing website sign-ins are intended to carry over.

If the new version is unsuitable for your PC, the previous [Luna 1.1.1 release](https://github.com/lavi-design-studio/luna-releases/releases/tag/v1.1.1) remains available.

## What's new in 2.0.0

| Area | Changes |
| --- | --- |
| Native interface | Rebuilt in Rust, with no dependency on .NET |
| Windows & tabs | Multiple windows, move tabs and folders between them, recent-tab switching and improved split-view resizing |
| Downloads | A download engine with parallel connections, a queue, speed limits and optional SHA-256 verification |
| Web apps | Install a website as an app with its own window and Start menu entry |
| Privacy | Known cookie banners can be rejected and hidden; extension updates ask before granting new permissions |
| Design tools | Side-by-side viewport scrolling and a reset action for the Design system panel |
| Optional AI | Page questions, summaries and tab-title organisation; off until enabled |
| Accessibility | Keyboard navigation, focus indicators and controls labelled for screen readers |

Read the complete [2.0.0 release notes](https://github.com/lavi-design-studio/luna-releases/releases/tag/v2.0.0).

## Why Luna

### A workspace that follows your work

Choose vertical tabs or a horizontal tab strip. Arrange pages into Spaces and folders, pin what matters, and switch between recent tabs without losing your place. Hide the sidebar when you want more room for a page.

![The sidebar moving from folded to open](docs/img/sidebar-peek-frames.png)

Luna supports multiple windows, side-by-side browsing and a reading mode for long articles. Background tab management is designed to reduce unnecessary resource use; actual memory and CPU consumption depend on the pages you load, the runtime and your settings.

![Two pages in split view](docs/img/split-view.jpg)

### Light that belongs to your page

Ambience takes colour from the current page and brings it into the frame. Choose a light or dark appearance and the styles of glass and accent that suit your workspace.

![Light and dark appearances influenced by the page's colour](docs/img/ambient.jpg)

![Light Luna interface with vertical tabs](docs/img/glass-light.jpg)

### One field, less friction

Open the address field with `Ctrl+L`. Search the web or your history, jump to an open tab, enter an address, use search shortcuts or type `>` to discover commands.

![Luna's address and command field](docs/img/the-field.png)

Find previous pages in History, organise Bookmarks into folders, and browse without adding more panels than you need.

![Bookmarks organised into folders](docs/img/bookmarks-folders.jpg)

### Built for designers

Inspect a website's layout, spacing, typography and colour directly in Luna. Compare page sizes together and return the design panel to the original page state when you're done.

- **Design system** — discover colours, contrast, type and layout.
- **Grid and Inspect** — see element geometry and measure distances on the page.
- **Responsive views** — compare layouts at different viewport sizes.
- **Figma snapshot** — capture a rendered page into editable design layers; see [Figma](#figma) for the available routes.

![Design system and inspect tools](docs/img/design-system-and-inspect.png)

![Measuring spacing between elements](docs/img/inspect-distances.jpg)

### Privacy and control

Luna includes Shield for ad and tracker blocking, per-site controls, private tabs and Chrome Web Store extension support. You can bring over bookmarks and history from supported browsers without importing their saved passwords. Optional AI features are off by default and can be configured with your own key or a local model.

## Figma

![A Luna webpage alongside the corresponding Figma reconstruction](docs/img/page-in-luna-and-in-figma.jpg)

Luna's snapshot tools turn a rendered webpage into a design you can edit.

| Route | Result |
| --- | --- |
| Paste directly onto the Figma canvas | Editable text and layers; no embedded pictures |
| Paste through the Luna import plugin | Layers with supported images, icons, SVG and layout |
| Open a saved snapshot | Import the captured folder and pictures, or use the generated Figma HTML file |

To capture a page, find the snapshot command in Luna's field (`>`) or Settings > Keyboard. Use the binding displayed by your installed version.

### Install the Luna plugin

1. Download the [plugin ZIP](luna-import-figma-plugin.zip) from this repository and extract it, or use the files in [`figma-plugin/`](figma-plugin/).
2. In the Figma desktop app, choose **Plugins > Development > Import plugin from manifest**.
3. Select `manifest.json`. Open the plugin and paste Luna's snapshot or choose its saved folder according to the [plugin guide](figma-plugin/README.md).

A snapshot captures one page at one size. It is not a live connection to the website. Fonts, complex layouts, images and unsupported effects may differ from the source.

## Keyboard

| Shortcut | Action |
| --- | --- |
| `Ctrl+L` | Address, search and commands (`>`) |
| `Ctrl+T` / `Ctrl+W` | New tab / close tab |
| `Ctrl+Shift+T` | Reopen a closed tab or window |
| `Ctrl+N` | New window |
| `Ctrl+Tab` | Switch through recent tabs |
| `Ctrl+S` | Toggle sidebar |
| `Ctrl+\` | Split view |
| `Ctrl+H` / `Ctrl+J` | History / downloads |
| `Ctrl+Shift+O` | Bookmarks |
| `Ctrl+,` | Settings |
| `F6` | Move between interface regions |
| `F11` | Full screen |
| `Esc` | Dismiss the current overlay |

See **Settings > Keyboard** for the complete list and current design-tool bindings.

## Updates

This repository hosts Luna's Windows release packages and update metadata. Updates are authenticated using Luna's release key; this is separate from Windows publisher signing. Settings provides control over automatic updates.

See [Releases](https://github.com/lavi-design-studio/luna-releases/releases) for version history, packages and release-specific notes.

## Known limits

- **Performance:** the Rust rebuild uses the WebView2 engine. Memory and CPU include both Luna and the runtime's child processes. Older Luna 1.x measurements are not benchmarks for 2.0.0; no universal Chrome or Edge performance advantage is claimed.
- **Web compatibility:** WebView2 and Chrome do not expose identical browser APIs. Some extension actions, authentication flows and media features may behave differently.
- **Protected media:** playback quality and capture are subject to the runtime, DRM and service restrictions; 4K/HDR and service-specific playback are not guaranteed.
- **Passwords:** Luna no longer saves or fills passwords, and does not import them from other browsers. See [upgrading from 1.x](#upgrading-from-1x).
- **Figma:** snapshots have limited fidelity for video, WebGL, fonts and complex effects.
- **Screenshots:** the images on this page illustrate Luna's design across earlier releases. They may not reflect every detail of the current build. They depict Wikipedia, [Lavi Design Studio](https://lavidesign.studio) and Luna's own screens.

If you encounter an issue, include the Luna version, Windows version, WebView2 Runtime version and steps to reproduce it.

## The film

[![A still from Luna's earlier product film](docs/img/luna-film-teaser.webp)](https://github.com/lavi-design-studio/luna-releases/releases/download/v0.13.5/luna-film-40s.mp4)

[40-second film](https://github.com/lavi-design-studio/luna-releases/releases/download/v0.13.5/luna-film-40s.mp4) · [30-second film](https://github.com/lavi-design-studio/luna-releases/releases/download/v0.13.5/luna-film-30s.mp4)

## Credits

Luna follows the structure of [Search](https://officecommun.com/search) by Office Commun (MIT), whose pieces it borrows; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). It learns from the principles of [Mercury OS](https://www.mercuryos.com/) by Jason Yuan without copying its look.

Pages run on the Microsoft Edge **WebView2** runtime. Updates use [Velopack](https://velopack.io). Shield's host list draws on [EasyList and EasyPrivacy](https://easylist.to/), under CC BY-SA 3.0. Luna is set in ABC Areal by Dinamo where installed, with Segoe UI Variable as the fallback.

---

Made by [Lavi Design Studio](https://lavidesign.studio).
