# Akali Core — Public Hub & Nova Mobile Releases

Official public repository and signed APK release hub for **Akali Core** and **Nova Mobile v0.3.0 (OpenJarvis Edition)** — a 100% Free, Ad-Free, Privacy-First Android AI Assistant.

## Latest Release — Nova Mobile v0.3.0 (`versionCode 3`)
- **Download:** Check the [Releases](https://github.com/GATEWAYTO/Akalicore/releases) tab for the latest signed `arm64-v8a` APK (`minSdk 28`, `targetSdk 34`).
- **Ocean Breeze Cockpit 4-Tab UI:**
  1. **Cockpit (Home)** — Glowing AI Core Orb, `3 GB Lite` / `Full Power` toggle, Smart Orchestrator Auto-Routing, and live streaming chat.
  2. **Intelligence** — Local model selector (`qwen2.5:0.5b`, `llama3.2:3b`) and Remote Cluster Nodes (`vLLM`, `SGLang`, `LiteLLM`, `EXO`).
  3. **Memory & Skills** — 3-Way RRF + 128-dim Vector Semantic RAG Memory Vault (`FTS5 + BM25` in Lite Mode) and Markdown Skill cards.
  4. **Settings Drawer** — Encrypted API Keys, SMTP Config, Google OAuth PKCE, and Telegram Daemon with Allowed Chat IDs whitelist.
- **3 GB RAM Persistence:** `NovaTaskForegroundService` keeps tasks running reliably with progress notifications and ETA estimates.
- **OpenJarvis Orchestrator:** Automatic routing with built-in retry and fallback policies.
- **Offline Voice:** Vosk wake word (up to 5 custom phrases) + Sherpa-ONNX neural TTS.

## Documentation
- [Feature & Setup Guide](FEATURES_SETUP.md)
- [Branding & Visual Guide](BRANDING_AND_VISUAL_GUIDE.md)

## Play Protect & Verification Note
Sideloaded APKs installed outside Google Play may show a standard Play Protect prompt. Download APKs only from the official **Releases** tab of this repository.
