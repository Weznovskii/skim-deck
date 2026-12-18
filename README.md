



<p align="center">
  <img src="docs/assets/app-icon.png" width="110" height="110" alt="Skim Deck Icon" />
</p>

<h1 align="center">Skim Deck</h1>

<p align="center">
  <strong>Fast native macOS browser, skimmer &amp; auditor for Apple Motion &amp; Final Cut Pro templates</strong><br/>
  <code>.moti</code> · <code>.motn</code> · <code>.moef</code> · <code>.motr</code>
</p>

<p align="center">
  <a href="https://weznovskii.github.io/skim-deck/"><strong>🌐 Website</strong></a> ·
  <a href="https://github.com/Weznovskii/skim-deck/releases/latest"><strong>↓ Download Free v0.4.0 (.dmg)</strong></a> ·
  <a href="https://github.com/Weznovskii/skim-deck/issues"><strong>🐛 Feedback &amp; Issues</strong></a> ·
  <a href="https://vvptools.vista.page"><strong>☕ Support (VVP Tools)</strong></a>
</p>

https://github.com/user-attachments/assets/c53df3b3-ffef-4109-a758-6505580b9239

---

## Why Skim Deck?

Once you accumulate thousands of Titles, Generators, Effects, and Transitions in `Motion Templates.localized`, finding the right asset, auditing missing fonts/FxPlugs, and keeping 50–150 GB off your internal Mac SSD quickly becomes a headache.

**Skim Deck** is a 100% native **Swift 6 + SwiftUI** Universal macOS app (**Apple Silicon & Intel, macOS 13+ Ventura** — zero Electron, zero Python, built-in auto-updates):

- **⚡ Live GPU Skimming (Zero Pre-Rendering):** Hover over any `.moti`, `.motn`, `.moef`, or `.motr` template to skim it live in real time on your Metal GPU — plus a 1-click **Compressor** button right in the Inspector whenever a complex 3rd-party plugin needs Apple Compressor.
- **▶ Live Hover-Preview & 30fps Spacebar Playback:** Hovering any card in the grid updates the large Inspector preview live, or press `Space` for smooth Loop playback.
- **💾 External SSD, SMB Vaults & 6-Level Drilldown:** Connect external SSDs, SMB shares, or deeply nested pack folders (up to 6 levels deep). Pull packs into FCP on demand via APFS Copy, or relocate your entire `Motion Templates.localized` folder off your internal SSD with a verified root symlink.
- **📂 FCP-Style `<theme>` Subcategories & Sorting:** Automatically groups packs into clean FCP subcategories (*Calls*, *Players*, *2D/3D Titles*) and sorts by Name, Date Modified, or Category off the main thread.
- **🏷 2-Way macOS Finder Tags & Multi-Selection:** Assign or remove 7 macOS color tags right in the Inspector or in Finder with live two-way sync and crisp card dots. Use `⌘+Click`, `⇧+Click`, and `⌘A` for bulk actions.
- **🔍 Deep `ozml` XML Audit & Utility Detection:** Instantly flags **Clean Apple Motion** vs **3rd-Party FxPlug** dependencies, checks **missing macOS fonts** via CoreText, and auto-detects **Utility / No-Visual** assets.
- **💾 External SSD, SMB Vaults & Root Symlink Relocation:** Connect external SSDs, SMB shares, or standalone flat pack folders. Pull packs into FCP on demand via APFS Copy, or relocate your entire `Motion Templates.localized` folder off your internal SSD with a verified root symlink.
- **🎞 Ultra-Light Preview Cache:** Render selected templates via Apple Compressor (`ProRes Proxy 1-Pass` with Intel Mac compatibility, `HEVC Hardware 1-Pass`, or Custom `.compressorsetting`) into compact HEIC sprite sheets + HEVC clips.
- **🌍 8 Built-in Languages:** English, Русский, Deutsch, Español, Français, 日本語, 简体中文, and 한국어 — live in **Settings (`⌘,`)** and inside the **Help Center (`⌘?`)**.

---

## Quick Installation (macOS 13+ Ventura · Universal: Apple Silicon & Intel)

1. Download **`Skim-Deck-v0.4.0-macOS.dmg`** from [**Releases**](https://github.com/Weznovskii/skim-deck/releases/latest).
2. Drag **`Skim Deck.app`** into your **`Applications`** folder.
3. Because this Community Edition is not yet Apple-notarized, run this command once in Terminal if macOS Gatekeeper warns about an unidentified developer:

```bash
xattr -cr "/Applications/Skim Deck.app"
```

4. Launch **Skim Deck** and press **`⌘?`** anytime for the interactive Help Center in 8 languages. Future updates arrive automatically via `Skim Deck → Check for Updates…`.

---

## Feedback & Support

- Found a bug or have a feature request? Open an issue in [**Issues**](https://github.com/Weznovskii/skim-deck/issues).
- If Skim Deck saves you editing time, you can support ongoing development at [**vvptools.vista.page**](https://vvptools.vista.page).

> **Community & Future Pro:** Skim Deck Community is free forever. A paid one-time Pro edition (no subscription) with advanced features is planned for v1.0 to fund Apple notarization and ongoing development. Everyone who donates early gets a free Pro license at launch.
