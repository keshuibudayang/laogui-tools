<p align="center">
  <a href="https://tools.dormouse.top/?lang=en">
    <img src="./screenshots-en/cover.png" alt="Laogui Tools - Offline Privacy-First Developer & Productivity Toolbox" width="760" />
  </a>
</p>

<h1 align="center">Laogui Tools (老鬼工具箱)</h1>

<p align="center">
  <b>160+ Privacy-First, 100% Local Browser Tools for Developers, Designers & Engineers</b><br/>
  Zero Data Upload · No Ads · No Login · 7 Languages (with RTL) · Wide & Focus Modes · Offline PWA · Powered by WebAssembly & Web APIs
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <b>English</b> · <a href="./TOOLS.md">Full Tool Directory (160+)</a> · <a href="https://tools.dormouse.top/llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://tools.dormouse.top/?lang=en"><img src="https://img.shields.io/badge/Live%20App-tools.dormouse.top-0ea5e9?style=for-the-badge" alt="Live App" /></a>
  <a href="./TOOLS.md"><img src="https://img.shields.io/badge/Tools-160%2B-6366f1?style=for-the-badge" alt="160+ Tools" /></a>
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local-10b981?style=for-the-badge" alt="100% Local" />
  <img src="https://img.shields.io/badge/i18n-7%20Languages%20%2B%20RTL-f59e0b?style=for-the-badge" alt="7 Languages" />
  <img src="https://img.shields.io/badge/Offline-PWA%20Ready-8b5cf6?style=for-the-badge" alt="PWA Ready" />
</p>

---

## ✨ Why Laogui Tools?

Developers and engineers constantly jump between dozens of ad-heavy websites just to format JSON, inspect a JWT, compress a PDF, or open a SQLite database—risking leaks of sensitive API payloads, contracts, keys, and logs to third-party servers.

**Laogui Tools** packs **160+ everyday utilities** into a single, fast, zero-tracking static PWA:

- 🔒 **100% Client-Side Privacy**: JSON, PDF compression/unlocking, SQLite (WASM), libsodium crypto, Zstd, Biome formatting, Tree-sitter AST, Clash/sing-box/Xray subscription conversion, whiteboard, and mind mapping all run locally in your browser.
- ⚡ **Instant & Offline-First**: SWR/cache-first PWA with lazy-loaded modules—works seamlessly even without an internet connection, with autocomplete & hot suggestions across 12 search inputs.
- 🖥️ **Wide & Focus Fullscreen Modes**: Maximize input/output workspace on widescreen displays with a slide-out sidebar drawer toggleable anytime from the sticky header or `Esc`.
- 🌍 **7 Languages + RTL Layout**: Native UI support for English, 简体中文, 日本語, 한국어, Español, Français, and العربية (RTL).
- 🔧 **Hardware & Deep Dev Power**: Built-in Web Serial debugger (AT / Modbus CRC16 / NMEA GPS), Globalping multi-region Ping/Traceroute/MTR, 329 Linux commands cheatsheet, display/keyboard/audio/gamepad hardware tester, and screenshot pixel ruler.
- 🎨 **Customizable Workspace**: 9 built-in themes (including glassmorphism), custom tool grouping, and optional end-to-end AES-256-GCM encrypted cross-device settings sync.

> 👉 **Try it now**: [https://tools.dormouse.top/?lang=en](https://tools.dormouse.top/?lang=en)

---

## 📸 Screenshots

| Home & Custom Workspace | Hand-Drawn Infinite Whiteboard (RoughJS) |
| :---: | :---: |
| [![Home](./screenshots-en-ui/home.png)](https://tools.dormouse.top/?lang=en) | [![Whiteboard](./screenshots-en-ui/whiteboard.png)](https://tools.dormouse.top/tool/whiteboard?lang=en) |

| Web Serial Debugger | Linux 329 Commands Reference |
| :---: | :---: |
| [![Web Serial](./screenshots-en-ui/serial.png)](https://tools.dormouse.top/tool/serial-debug?lang=en) | [![Linux Commands](./screenshots-en-ui/linux-cmd.png)](https://tools.dormouse.top/tool/linux-cmd?lang=en) |

---

## 🧰 Featured Tools by Category

### 1. 💻 [Developer & Debugging](https://tools.dormouse.top/category/code)
- [JSON Formatter & Validator](https://tools.dormouse.top/tool/json-format) · [JSON Diff](https://tools.dormouse.top/tool/json-diff) · [JSONPath & Truncated JSON Repair](https://tools.dormouse.top/tool/jsonpath-repair)
- [Biome Formatter & Linter (WASM)](https://tools.dormouse.top/tool/biome-fmt) · [Multi-Language AST Explorer (Tree-sitter WASM)](https://tools.dormouse.top/tool/ast-explorer)
- [SQLite Browser (WASM)](https://tools.dormouse.top/tool/sqlite) · [SQL Formatter](https://tools.dormouse.top/tool/sql-format) · [MyBatis Log to SQL](https://tools.dormouse.top/tool/sql-mybatis)
- [Web Serial Debugger (AT / Modbus CRC16 / GPS)](https://tools.dormouse.top/tool/serial-debug) · [WebSocket Tester](https://tools.dormouse.top/tool/websocket-test)
- [RegExp Tester + SVG Railroad Diagram](https://tools.dormouse.top/tool/regexp) · [Cron Expression Parser](https://tools.dormouse.top/tool/crontab) · [JWT Local Decoder](https://tools.dormouse.top/tool/jwt-parse)
- [libsodium Modern Crypto (Argon2id / ChaCha20 / Ed25519)](https://tools.dormouse.top/tool/sodium-crypto) · [Linux 329 Commands Cheatsheet](https://tools.dormouse.top/tool/linux-cmd)

### 2. 🔄 [Encoding & Config Converters](https://tools.dormouse.top/category/convert)
- [Subscription Converter (Clash / Mihomo YAML, sing-box 1.12+/1.14+ JSON & Xray JSON)](https://tools.dormouse.top/tool/sub-to-clash)
- [Unix Timestamp Converter (s/ms/µs/ns + Multi-Timezone)](https://tools.dormouse.top/tool/timestamp)
- [Config Converter (.env / INI / TOML / YAML / JSON / CSV→SQL)](https://tools.dormouse.top/tool/config-convert)
- [Zstd Compression (.zst WASM)](https://tools.dormouse.top/tool/zstd-compress) · [Full CRC-8/16/24/32/64 & Base58](https://tools.dormouse.top/tool/crc-base58)
- [URL / Base64 / Unicode / Hex Encoder](https://tools.dormouse.top/tool/en-decode) · [Color Converter (HEX/RGB/HSL)](https://tools.dormouse.top/tool/trans-color)

### 3. 🎨 [Image, PDF & Visual Tools](https://tools.dormouse.top/category/media)
- [Smart Background Removal (Browser-Local AI Cutout, Box-Targeted Subject Cutout, Cumulative Magic Wand, Erase/Restore Brushes, Edge Shrink & Auto-Trim)](https://tools.dormouse.top/tool/image-cutout)
- [Video Studio Workbench (WebCodecs GPU + FFmpeg.wasm Trim, Compress, Live Watermark Preview, Subtitles & Palette GIF)](https://tools.dormouse.top/tool/video-tools)
- [Infinite Hand-Drawn Whiteboard (RoughJS)](https://tools.dormouse.top/tool/whiteboard) · [Mind Map (XMind Shortcuts + Markdown)](https://tools.dormouse.top/tool/naotu)
- [Local PDF Toolbox (Merge / Split / Scan Effect)](https://tools.dormouse.top/tool/pdf-tools) · [Local PDF Compress / Unlock / Office-to-PDF / Watermark](https://tools.dormouse.top/tool/doc-convert)
- [QR Code Generator & Local Decoder](https://tools.dormouse.top/tool/qr-code) · [Image Compress / Resize / Cutout / EXIF](https://tools.dormouse.top/tool/image-studio)

### 4. ⚡ [Productivity & Office](https://tools.dormouse.top/category/eff)
- [Local Document to Markdown (.docx / .xlsx / .pdf / .html)](https://tools.dormouse.top/tool/doc2md)
- [Markdown Live Preview & HTML-to-MD](https://tools.dormouse.top/tool/html2markdown) · [Text Diff](https://tools.dormouse.top/tool/text-diff) · [Excel to JSON/SQL](https://tools.dormouse.top/tool/excel2json)
- [ZIP Viewer / Extractor / Packer](https://tools.dormouse.top/tool/zip-tools) · [Code Screenshot Beautifier](https://tools.dormouse.top/tool/code-snapshot)

### 5. 🧮 [Generators & Calculators](https://tools.dormouse.top/category/calc)
- [Grade 1–6 Math Worksheet Generator & Printable A4 / Maze / Grid Paper / 301 Redirects](https://tools.dormouse.top/tool/creative-gen)
- [Mock Data Generator (Custom Schema, Presets, Seeded PRNG & JSON/CSV/SQL/Markdown Export)](https://tools.dormouse.top/tool/mock-data)
- [Strong Password Generator](https://tools.dormouse.top/tool/password) · [UUID v4/v7 & ULID](https://tools.dormouse.top/tool/uuid) · [MD5 / SHA / HMAC](https://tools.dormouse.top/tool/hash)
- [Statistics & Charts](https://tools.dormouse.top/tool/stats-calc) · [Finance / Compound Interest / Loan Calculator](https://tools.dormouse.top/tool/finance-calc)

### 6. 🔧 [Network, Hardware & Diagnostics](https://tools.dormouse.top/category/more)
- [Global Multi-Region Ping / Traceroute / MTR / Port Probe](https://tools.dormouse.top/tool/net-probe)
- [Screenshot Pixel Ruler & Responsive Breakpoint Monitor](https://tools.dormouse.top/tool/grid-ruler)
- [Display Dead-Pixel & NKRO Keyboard Tester](https://tools.dormouse.top/tool/hw-tester) · [Audio / Mic / Camera / Gamepad Tester](https://tools.dormouse.top/tool/av-hw-test)
- [CPU / GPU Browser Benchmark](https://tools.dormouse.top/tool/perf-bench) · [DNS DoH / WHOIS / SSL Checker](https://tools.dormouse.top/tool/dns-lookup)

👉 See the full list of all 160+ tools in [TOOLS.md](./TOOLS.md) or AI-ready [llms.txt](https://tools.dormouse.top/llms.txt).

---

## 💬 Feedback & Feature Requests

- Click the floating feedback button on [https://tools.dormouse.top/?lang=en](https://tools.dormouse.top/?lang=en), or open an Issue in this repository.
- If you find **Laogui Tools** useful, please give it a ⭐ **Star**!
