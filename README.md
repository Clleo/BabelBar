<p align="center">
  <img src=".github/logo.png" width="128" alt="BabelBar logo" />
</p>

<h1 align="center">BabelBar</h1>

<p align="center">
  <b>Translate anything on your Mac. Instantly.</b><br>
  A lightweight menu-bar translator with quick AI chat, OCR, voice dictation, and customizable themes.
</p>

<p align="center">
  <a href="https://github.com/Clleo/BabelBar/releases/latest"><img src="https://img.shields.io/github/v/release/Clleo/BabelBar?style=flat-square&label=Download&color=5C73F2" alt="Download" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%2014%2B-black?style=flat-square" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/price-paid%2C%207--day%20trial-4CD976?style=flat-square" alt="Paid, 7-day trial" />
  <img src="https://img.shields.io/badge/license-proprietary-lightgrey?style=flat-square" alt="License" />
</p>

**Version 3.0.7:** Quick Chat brings a floating AI assistant to your desktop. Press **Fn** to start or stop live dictation, or hold it to speak.

---

### Quick Chat — AI anywhere

<p align="center">
  <img src=".github/quick-chat-compact.png" width="640" alt="BabelBar Quick Chat in compact mode" />
</p>
<p align="center">
  <img src=".github/quick-chat-conversation.png" width="640" alt="BabelBar Quick Chat conversation" />
</p>

Press **Option + Space** from any app to open a lightweight floating chat and ask a question. Press the shortcut again or **Escape** to hide it. The shortcut is customizable.

Drag the window anywhere; BabelBar remembers its position. Pin it above other windows, expand the conversation, and customize its colors and transparency with the app theme. Attach or drag in an image to ask a vision-capable model about it, and choose the model that suits your task.

Use your configured API provider and key, or connect your ChatGPT account through the locally installed **OpenAI Codex CLI** to use models available to that account. Enable ChatGPT subscription mode and sign in from API Settings.

---

### Translate text

<p align="center">
  <img src=".github/feature_1.jpg" width="640" alt="BabelBar — translate any selection" />
</p>

Open BabelBar from the menu bar and paste text to translate. Edit either side, press Enter — the other updates live. Works with any language pair.

---

### Your provider, your key

<p align="center">
  <img src=".github/feature_2.jpg" width="640" alt="BabelBar — API settings" />
</p>

OpenAI · DeepSeek · Claude · z.ai · Groq — or any OpenAI-compatible endpoint. Add a fallback provider for automatic failover. Custom AI instructions let you control translation tone and style. Your data goes directly to your provider — we don't proxy, store, or see anything.

---

### Fully themeable — dark & light

<p align="center">
  <img src=".github/feature_darck_3.jpg" width="420" alt="BabelBar — dark theme" />
  &nbsp;&nbsp;
  <img src=".github/feature_light_3.jpg" width="420" alt="BabelBar — light theme" />
</p>

Colors, blur, contrast, opacity, text size — tune everything to match your desktop. Independent dark and light palettes with one-click switching.

---

### Voice dictation & speech recognition

<p align="center">
  <img src=".github/feature_4.jpg" width="640" alt="BabelBar — voice input and speech settings" />
</p>

Press **Fn**, speak, and see text appear at your cursor. Press Fn again to stop. Local (WhisperKit, on-device) or online (Groq Whisper) recognition. Audio ducking automatically lowers system volume while you dictate.

---

### App settings & permissions

<p align="center">
  <img src=".github/feature_5.jpg" width="640" alt="BabelBar — app settings and permissions" />
</p>

Fn live dictation, launch at login, multilingual interface (EN/RU), screenshot OCR — all from one clean settings panel. Clear permission status so you always know what's granted.

---

## How it works

1. **Install & grant permissions** — Accessibility, Input Monitoring, Screen Recording, Microphone.
2. **Add your API key** — from OpenAI, DeepSeek, Claude, z.ai, Groq, or any OpenAI-compatible provider.
3. **Translate anywhere** — open BabelBar and paste the text to translate.

## Features at a glance

| | Feature | Description |
|---|---|---|
| **⌥ Space** | **Quick Chat** | Floating AI chat with image attachments and model selection |
| Menu bar | **Translate selection** | Paste text into BabelBar to translate |
| **↩** | **Two-way editing** | Edit the translation, press Enter — get reverse translation |
| Interface | **Screenshot OCR** | Translate text from any area of your screen |
| **Fn** | **Voice dictation** | Hold Fn, speak, release — recognized text types at your cursor |
| Interface | **Voice → Translate** | Speak in one language, get the translation in another |
| **🔇** | **Audio ducking** | System volume lowers during dictation so speakers don't bleed into the mic |
| **🎨** | **Fully themeable** | Colors, blur, contrast, opacity — dark & light themes |
| **🔑** | **BYOK** | OpenAI · DeepSeek · Claude · z.ai · Groq · auto-fallback to a backup key |
| **🔒** | **Private** | All data goes directly from you to your AI provider |

## System requirements

- macOS 14.0 (Sonoma) or later
- Your own API key from a supported provider (DeepSeek is recommended — fast and very cheap)

## Installation

1. Download the latest **[BabelBar.dmg](https://github.com/Clleo/BabelBar/releases/latest)** from Releases.
2. Open the DMG, drag **BabelBar** into **Applications**.
3. Launch BabelBar — it appears in your menu bar.
4. Open Settings, paste your API key, and you're good to go.

## Acknowledgments

BabelBar is developed with the assistance of OpenAI Codex and Claude Code.

## License and pricing

BabelBar is proprietary software, not open source. See [LICENSE](LICENSE).

Starting with the next release: a 7-day free trial, then a one-time license of $12 (launch price $8), valid for all 4.x versions. Purchasing is not open yet.

## FAQ

**Is BabelBar free?**
Starting with the next release it has a 7-day free trial and then needs a paid license.

**Do I need a subscription?**
No. The license is a one-time purchase. Your AI provider bills its API usage separately.

**Do I need an API key?**
For translation, use your own API key from a supported provider. Quick Chat can also use a ChatGPT account through the local Codex CLI.

**What permissions does the app need and why?**
Accessibility (to read selected text), Input Monitoring (for hotkeys), Screen Recording (for OCR). Your data stays on your Mac.

**Where is my data?**
Your data stays with you. Translations are sent directly to your provider — we never store anything.

---

<p align="center">
  <sub>© 2025 BabelBar. All rights reserved.</sub>
</p>
