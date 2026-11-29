<p align="center">
  <img src="docs/assets/app-icon.png" width="110" height="110" alt="Skim Deck Icon" />
</p>

<h1 align="center">Skim Deck</h1>

<p align="center">
  <strong>Fast native macOS browser, skimmer & auditor for Apple Motion & Final Cut Pro templates</strong><br/>
  <code>.moti</code> · <code>.motn</code> · <code>.moef</code> · <code>.motr</code>
</p>

<p align="center">
  <a href="https://weznovskii.github.io/skim-deck/"><strong>🌐 Website</strong></a> ·
  <a href="https://github.com/Weznovskii/skim-deck/releases/latest"><strong>↓ Download Free (.dmg)</strong></a> ·
  <a href="https://github.com/Weznovskii/skim-deck/issues"><strong>🐛 Feedback & Issues</strong></a> ·
  <a href="https://vvptools.vista.page"><strong>☕ Support (VVP Tools)</strong></a>
</p>

---

## Why Skim Deck?

Once you accumulate thousands of Titles, Generators, Effects, and Transitions in `Motion Templates.localized`, finding the right asset, auditing missing fonts/FxPlugs, and keeping 50–150 GB off your internal Mac SSD quickly becomes a headache.

**Skim Deck** is a 100% native **Swift 6 + SwiftUI** Universal macOS app (**Apple Silicon & Intel, macOS 13+ Ventura** — zero Electron, zero Python, built-in **Sparkle 2** auto-updates):

- **⚡ Instant Library Scanner:** Scans 8,000+ templates (including `.localized` UUID folders) in ~2.5 seconds.
- **▶ 0ms Skimming & 30fps Spacebar Playback:** Scrub across cards or the right Inspector with synchronized FCP-style skimmer lines, or press `Space` for smooth Loop playback.
- **🔍 Deep `ozml` XML Audit (No Motion Required):** Instantly flags **Clean Apple Motion** vs **3rd-Party FxPlug** dependencies, checks **missing macOS fonts** via CoreText, and lists published FCP controls & media assets.
- **💾 External SSD & NAS (SMB) Vaults:** Store huge template libraries on external drives or network shares. Pull individual templates or entire packs into local `Motion Templates.localized` via **Copy** or **Symlink**, or safely **Relocate** local packs off your internal SSD.
- **🎞 Ultra-Light Preview Cache:** Render single templates via Apple Compressor (`ProRes Proxy 1-Pass`, `HEVC Hardware 1-Pass`, or Custom `.compressorsetting`) into compact HEIC sprite sheets + HEVC clips.
- **⭐ Favorites & Bilingual Help (`⌘?`):** Star favorite templates and whole packs across all 4 types, plus a built-in interactive EN / RU Help Center.

---

## Quick Installation (macOS 13+ Ventura · Universal: Apple Silicon & Intel)

1. Download **`Skim-Deck-v0.3.1-macOS.dmg`** from [**Releases**](https://github.com/Weznovskii/skim-deck/releases/latest).
2. Drag **`Skim Deck.app`** into your **`Applications`** folder.
3. Because this early Community Edition is not yet Apple-notarized, run this command once in Terminal if macOS Gatekeeper warns about an unidentified developer:

```bash
xattr -cr "/Applications/Skim Deck.app"
```

4. Launch **Skim Deck** and press **`⌘?`** anytime for the interactive Help Center (EN / RU). Future updates arrive automatically via **Sparkle 2** (`Skim Deck → Check for Updates…`).

---

## Roadmap

- **Now (`v0.3.1` Community Edition):** Universal macOS 13+ binary, off-Main-Thread browsing & thumbnail decoding, skimming & Spacebar Loop, FxPlug & missing font audit, External SSD/SMB Vaults & Symlinks, single-template Compressor render, Sparkle 2 auto-updates, Live Render Log (`⌘L`).
- **Coming Next:**
  - ⚡ **FCPX Express Pack Render** — render entire packs (30–200 templates) in ~1 minute via native FCPX Metal timeline (no Compressor needed).
  - 🤖 **Built-in Native MCP Server** — AI automation for editing Motion XML, cloning layers, and building custom packs.
  - 🎨 **Brand Kit Studio (User Templates)** — swap fonts, color palettes & logos locally without opening Motion.
  - 🧹 **FCP Library Cleaner** — reclaim gigabytes of Render / Proxy / Optimized media from `.fcpbundle`.
  - 🔎 **Local AI Visual Search** — 100% on-device Apple Vision & CoreML search.

---

## Feedback & Support

- Found a bug or have a feature request? Open an issue in [**Issues**](https://github.com/Weznovskii/skim-deck/issues).
- If Skim Deck saves you editing time, you can support ongoing development at [**vvptools.vista.page**](https://vvptools.vista.page).
