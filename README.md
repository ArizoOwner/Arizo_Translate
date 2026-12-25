<div align="center">

<a href="https://github.com/ArizoOwner/Arizo_Translate/releases/latest"><img src="docs/assets/readme/hero-en.svg" width="100%" alt="Arizo Translate"></a>

<a href="https://arizoteam.ir"><img src="docs/arizo-team.svg" height="76" alt="A project by Arizo Team"></a>

[![Latest release](https://img.shields.io/github/v/release/ArizoOwner/Arizo_Translate?style=for-the-badge&labelColor=0b1222&color=38bdf8&label=release)](https://github.com/ArizoOwner/Arizo_Translate/releases/latest)
![platform: Windows 10 | 11](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-38bdf8?style=for-the-badge&labelColor=0b1222)
![built with: Electron](https://img.shields.io/badge/built%20with-Electron-38bdf8?style=for-the-badge&labelColor=0b1222&logo=electron&logoColor=white)
[![license: MIT](https://img.shields.io/badge/license-MIT-38bdf8?style=for-the-badge&labelColor=0b1222)](LICENSE)

**English** · [فارسی](README.fa.md)

**An AI translation island for Windows that works inside any app.**

<a href="https://github.com/ArizoOwner/Arizo_Translate/releases/latest"><img src="docs/assets/readme/button-en.svg" height="56" alt="Get Arizo Translate"></a>

</div>

## About

Switching back and forth between browser tabs, translation portals, and workspace windows creates cognitive friction, slows down typing speed, and breaks deep work focus.

**Arizo Translate** solves this natively on Windows. Inspired by the sleek **Dynamic Island** concept, it hovers gently at the top of your screen, never steals focus involuntarily, and is ready on a single keystroke or mouse right-click to translate and replace text right inside the field you are working in.

## See it in action

<img src="docs/assets/arizo-island-hero.svg" width="100%" alt="Arizo Translate island">

<img src="docs/assets/arizo-features-showcase.svg" width="100%" alt="Three ways to translate">

## Features

| Feature | What it does |
|:---|:---|
| **Dynamic Island** | Floats at the top of the screen and never takes focus on its own; collapses into a capsule |
| **In-place translation** | `Alt + Shift + D` swaps your text for its translation inside any app |
| **Floating bubble** | Select text and right-click for a quick-translate button; your clipboard stays untouched |
| **Two engines** | Google Instant for quick text, Arizo AI for nuance and tone |
| **Themes and languages** | Dark, light or follow Windows; full Persian and English interface |
| **Mochi** | An animated companion that follows your cursor |

<details>
<summary><b>Feature details</b></summary>

### 1. Floating Dynamic Island (Solid Matte Finish)
- **Zero Shadow Clipping:** Configured with native DWM frameless optimization (`thickFrame: false` & `hasShadow: false`) to completely eliminate rectangular shadow artifacts and border cutoffs on Windows.
- **Solid Non-Transparent Backdrop:** High-opacity matte dark and light cards so underlying background windows and open apps never leak through.
- **Fluid Elastic Animations:** Expanding and collapsing smoothly between compact pill capsule mode (`Ctrl + M`) and full island mode.

### 2. Instant In-Place Translation (`Alt + Shift + D`)
- Translate directly inside any input box in **Telegram, Discord, Microsoft Word, WhatsApp, Web Forms, Notepad, or IDEs**.
- Simply type your text, press **`Alt + Shift + D`**, and watch it automatically transform into natural, fluent English or Persian without opening any auxiliary window!

### 3. Smart Contextual Floating Bubble
- Highlight text anywhere on your screen and right-click; a compact floating quick-translate button appears gently next to your cursor.
- **Zero False Triggers:** The bubble **only appears when actual text is highlighted**. Standard right-clicks on empty desktop areas or app menus remain completely untouched.
- **Zero Clipboard Leak:** Built with an asynchronous sentinel isolation buffer that guarantees your original clipboard contents are never polluted or overwritten.

### 4. Meet Mochi – Animated Interactive Mascot

  <div align="center"><img src="docs/assets/mochi-mascot.svg" width="180" alt="Mochi"></div>

- Vector-animated cartoon companion rendered in the top corner of the Dynamic Island.
- Dynamically moves eyes and body kinematics based on your cursor location.
- Winks, blushes, smiles, and celebrates when you copy or clean text.

</details>

<details>
<summary><b>Themes and interface language</b></summary>

Choose between **Dark Mode**, **Light Mode**, or **Follow Windows System Theme** with zero color clash or readability defects:

<img src="docs/assets/theme-showcase.svg" width="100%" alt="Day and night themes">

- **Dark Theme (Default):** Deep midnight slate (`#0c0e17`) with violet/indigo accents and crisp white typography.
- **Light Theme:** Clean matte alpine (`#ffffff` / `#f8fafc`) with deep navy text (`#0f172a`) and high contrast ratio conforming to WCAG standards.
- **Follow System:** Automatically detects Windows 10/11 system dark/light mode switches in real time.

Arizo Translate supports full bilingual UI localization:
- **فارسی (Persian):** Full RTL layout with native Vazirmatn typography.
- **English:** Full LTR layout with modern Plus Jakarta Sans typography.
- Switch instantly inside **Settings (`Ctrl + ,`)** with live immediate re-rendering.

</details>

<details>
<summary><b>Translation engines and AI providers</b></summary>

| Engine | Characteristics | Best For |
| :--- | :--- | :--- |
| **Google Instant** | Under 150ms latency, zero API key required, 100% free, unlimited queries. | Daily web browsing, quick chats, short phrases. |
| **Arizo AI (Aphra)** | Agentic multi-step reasoning (Analyze → Context → Translate → Critique → Refine), cultural nuance breakdown, tone adjustment. | Literary texts, slang, idioms, software code, formal emails. |

### Supported AI Providers
- **Google Gemini** (`gemini-3.8-flash`, `gemini-3.8-pro`, `gemini-3.5-flash`)
- **DeepSeek** (`deepseek-chat`)
- **OpenRouter** (All top models)
- **Groq** (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`)
- **OpenAI** (`gpt-4o-mini`, `gpt-4o`)
- **Ollama / Local LLMs** (Offline, completely private, no API key required)

</details>

## Get started

You can download prebuilt production binaries directly from [GitHub Releases](https://github.com/ArizoOwner/Arizo_Translate/releases/latest):

| Package | Format | File Name | Description |
| :--- | :--- | :--- | :--- |
| **Windows Installer** | NSIS `.exe` | `Arizo.Translate.Setup.2.0.0.exe` | Standard Windows setup with desktop and start menu shortcuts |
| **Windows Portable** | Portable `.exe` | `Arizo.Translate-Portable-2.0.0.exe` | Standalone portable executable requiring zero installation |

## Keyboard shortcuts

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| **`Alt + D`** | **Toggle Island** | Opens or hides the top Dynamic Island anywhere in Windows |
| **`Alt + Shift + D`** | **In-Place Translate** | Translates text directly in Telegram, Word, browser inputs |
| **`Ctrl + Tab`** | **Switch Engine** | Toggles between Instant Google and Smart Aphra AI |
| **`Ctrl + S`** | **Swap Languages** | Reverses language direction (e.g., EN ⇄ FA) |
| **`Ctrl + M`** | **Capsule Mode** | Collapses the island into a discreet floating mini capsule |
| **`Enter`** | **Copy & Hide** | Copies the translated text and smoothly hides the island |
| **`Ctrl + Enter`** | **Replace in App** | Pastes the translation directly back into your previous active app |
| **`Esc`** | **Close / Dismiss** | Closes modals or hides the island to the notification tray |

## Development

### Prerequisites
- Node.js 20.0 or higher
- Windows 10 / 11 64-bit

### 1. Clone the repository
```bash
git clone https://github.com/ArizoOwner/Arizo_Translate.git
cd Arizo_Translate
```

### 2. Install dependencies
```bash
npm install
```

### 3. Run development mode
```bash
npm start
```

### 4. Run automated test suite
```bash
npm test
```

### 5. Build production Windows executables
```bash
npm run dist
```
The output installers and portable binaries will be generated inside the `dist/` directory.

## License

[MIT](LICENSE) © 2026 Arizo Team. Fonts and other third-party works: [NOTICE](NOTICE.md).

<div align="center">

<a href="https://arizoteam.ir"><img src="docs/assets/readme/footer.svg" width="100%" alt="Arizo Team"></a>

<sub>Made by Arizo Team.</sub>

</div>
