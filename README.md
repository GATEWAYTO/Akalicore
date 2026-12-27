<p align="center">
  <img src="assets/akalicore-logo.png" alt="Akali Core Logo" width="140" />
</p>

<h1 align="center">Akali Core — Official Public App Hub</h1>

<p align="center"><strong>Free, ad-free, privacy-first Android apps by Akalicore (<code>@GATEWAYTO</code>).</strong></p>

Welcome to the official download and release hub for **Akalicore**. Every app published here is distributed as a verified, officially signed Android APK with zero ads, zero analytics trackers, and local-first privacy.

> **Quick Navigation:** [Available Apps](#available-apps) • [Nova Mobile Overview](#featured-app-nova-mobile-v010) • [How to Install](#how-to-install) • [Updating & Verification](#updating--verifying-downloads) • [Privacy & Security](#privacy--trust) • [Support & Official Links](#official-links--support)

---

## Available Apps

| App | Category | Latest Version | Platform | Status | Download |
|---|---|---|---|---|---|
| **Nova Mobile** | Hands-Free AI Voice Assistant | `v0.1.0` | Android (ARM64) | Live | [Download Latest APK](https://github.com/GATEWAYTO/Akalicore/releases/latest) |
| **T Scheduler** | 24-Hour Study & Daily Planner | *Upcoming* | Android | In Development | [Follow Updates](https://t.me/akalicore) |

*All official APK files and SHA-256 checksums are available in the **[Releases](https://github.com/GATEWAYTO/Akalicore/releases)** tab.*

---

## Featured App: Nova Mobile (`v0.1.0`)

**Nova Mobile** is a free, hands-free AI voice assistant for Android designed to work both **offline on your device** and **online with your own API keys (BYOK)**.

### Key Features
* **Live Talk Mode:** Have natural, hands-free voice conversations through an accessible floating bubble.
* **Offline Voice Engine:** Built-in local wake-word detection (`"Wake Up"` / `"Uth Jao"`) and Sherpa-ONNX neural text-to-speech.
* **On-Device & Local AI Models:** Run GGUF models directly on your phone (`Qwen 3.5`, `Qwen 3`, `Llama 3.2`, `Gemma 3`) or connect to a local Ollama server with 19 built-in presets.
* **Bring Your Own Key (BYOK):** Connect directly to **Gemini, Groq, OpenRouter, OpenAI, Anthropic (Claude), xAI (Grok), or Cloudflare Workers AI**. Simply paste a bare API key—Nova Mobile automatically detects the provider and selects default models for you.
* **Smart RAM Advisor & Quick RAM Release:** Automatically recommends model sizes suited to your phone's memory and includes a one-tap **FREE RAM** tool.
* **Guided Setup Wizard:** Walks you through permissions, voice setup, and choosing between offline or cloud AI in minutes.

### Recommended Offline Model Size by Phone RAM

| Device RAM | Recommended Size | Suggested Models |
|---|---|---|
| **4 GB RAM** | 0.5B – 1B (`Q4_K_M`) | `qwen3:0.6b`, `gemma3:1b` |
| **6 GB RAM** | 1B – 2B (`Q4_K_M`) | `qwen3:1.7b`, `llama3.2:1b` |
| **8 GB+ RAM** | 3B – 4B (`Q4_K_M`) | `llama3.2:3b`, `qwen3.5:4b` |

---

## How to Install

1. Open the **[Releases](https://github.com/GATEWAYTO/Akalicore/releases)** tab on this page.
2. Select the latest release for the app you want (for example, **Nova Mobile v0.1.0**).
3. Expand the **Assets** section and tap the `.apk` file to download it to your Android device.
4. Open the downloaded `.apk` file from your notifications or file manager.
5. If Android asks for permission, enable **Install unknown apps** for your browser or file manager, then tap **Install**.

### Recommended First-Time Setup Tips (Nova Mobile)
* **Permissions:** Grant microphone and overlay permissions when prompted so Live Talk and wake-word detection work smoothly.
* **Reliable Background Wake-Word:** Open Android **Settings → Apps → Nova Mobile → Battery** and set it to **Unrestricted** so Android does not pause background listening.
* **Adding Cloud API Keys:** No special file format is needed—copy your API key, open **Import API Keys** in the app, tap **Paste Clipboard**, and select **Import & Auto-Detect**.

---

## Updating & Verifying Downloads

* **Seamless Updates:** All official Akalicore APKs are signed with a single permanent release key. When a new version is released, simply download the newer `.apk` from **[Releases](https://github.com/GATEWAYTO/Akalicore/releases)** and install it directly over your existing app—your settings and data stay intact.
* **In-App Update Alerts:** Nova Mobile notifies you automatically when a newer version is available.
* **Verify File Integrity (Optional):** Every release displays a **SHA-256** checksum next to the `.apk` file under **Assets**. You can compare that checksum against your downloaded file using any Android file-hash checker app to confirm the APK is authentic and unmodified.

---

## Privacy & Trust

* **Zero Ads & Zero Tracking:** Akalicore apps never include ad networks, telemetry trackers, or data brokers.
* **Local-First Storage:** Chats, offline voice models, and local AI models remain on your device.
* **Encrypted API Keys:** Cloud API keys entered into Nova Mobile are stored encrypted on your phone using Android Keystore and are sent directly from your device to your chosen AI provider.
* **Full Policy:** Read our complete **[Privacy Policy](https://akalicore-site.akalicore-support.workers.dev/privacypolicy.html)** and **[Security Policy](./SECURITY.md)**.

---

## Official Links & Support

* **Official Website:** [akalicore-site.akalicore-support.workers.dev](https://akalicore-site.akalicore-support.workers.dev/)
* **Quick-Start Guides:** [Documentation](https://akalicore-site.akalicore-support.workers.dev/docs.html)
* **Changelog & Known Issues:** [Changelog](https://akalicore-site.akalicore-support.workers.dev/changelog.html)
* **Support & Bug Report Portal:** [Support Center](https://akalicore-site.akalicore-support.workers.dev/support.html)
* **Telegram Support Bot (Fastest):** [@AkalicoreSupportBot](https://t.me/AkalicoreSupportBot)
* **Telegram Updates Channel:** [t.me/akalicore](https://t.me/akalicore)
* **YouTube Tutorials:** [youtube.com/@akalicore](https://www.youtube.com/@akalicore)
* **Email Support:** `akalicore.support@gmail.com`

---

© 2026 **Akalicore (`GATEWAYTO`)**. Licensed under the MIT License — see [`LICENSE`](./LICENSE).
