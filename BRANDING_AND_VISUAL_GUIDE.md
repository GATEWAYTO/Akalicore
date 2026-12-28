# Akali Core — Branding, Visual Guide & Feature Specifications

## 1. Brand Identity
- **Brand Name:** Akali Core
- **Positioning:** 100% Free, Ad-Free, Privacy-First Apps
- **Product Suite:**
  - **Nova Mobile v0.3.0 (OpenJarvis Edition):** Privacy-first Android AI Assistant
  - **Akali Core Release Hub (`Akalicore`):** Public documentation and signed APK distribution
  - **Akali Core Website (`akalicore-site`):** Public product showcase, interactive setup guide, and Support Portal

## 2. Visual Guide — Ocean Breeze Theme
- **Design Language:** Clean, calm, high-contrast **Cockpit 4-Tab** layout with progressive disclosure.
- **Core Palette:**
  - **Primary Accent:** Ocean Breeze Teal / Cyan (`#0EA5E9` / `#06B6D4`)
  - **Secondary Accent:** Deep Abyss Navy (`#0F172A` / `#1E293B`)
  - **Surface / Cards:** Frosted Slate (`#F8FAFC` light / `#0B1220` dark)
  - **Status / Alerts:** Emerald (`#10B981`) ready, Amber (`#F59E0B`) fallback/retry, Coral (`#EF4444`) error
- **Signature UI Element:** Glowing AI Core Orb on **Tab 1 (Cockpit Home)** reflecting live routing state (Local, Remote Cluster, Native Intent, or Retry/Fallback).

## 3. Feature Specifications (Nova Mobile v0.3.0)
- **Cockpit 4-Tab UI:**
  1. **Tab 1: Cockpit (Home)** — Compact AI Core Orb header, `3 GB Lite` / `Full Power` toggle, Smart Orchestrator Auto-Routing status, spacious live streaming chat, and clean full-width command input bar.
  2. **Tab 2: Intelligence** — Engine Router card, RAM-aware local model selector (`qwen2.5:0.5b`, `llama3.2:3b`), and Remote Cluster Nodes (`vLLM`, `SGLang`, `LiteLLM`, `EXO`).
  3. **Tab 3: Memory & Skills** — 3-Way RRF + 128-dim Vector Semantic RAG Memory Vault (`FTS5 + BM25` in Lite Mode), Document Chunks progress bar, and toggleable Markdown Skill cards.
  4. **Tab 4: Settings Drawer** — Progressive-disclosure collapsible cards for Encrypted API Keys, SMTP Config, Google OAuth PKCE, and Telegram Daemon.
- **3 GB RAM Foreground Service Persistence:** `NovaTaskForegroundService` keeps long-running tasks alive with persistent progress notifications, ETA estimates, stateful streaming/chunking, and automatic offload to remote cluster nodes when local RAM is constrained.
- **OpenJarvis Orchestration:** Smart auto-routing with built-in retry & fallback policies.
- **Offline Voice:** Vosk wake word (up to 5 custom phrases) + Sherpa-ONNX neural TTS.
- **Native File Zip & Git Sync:** Self-contained Android `.zip` export to Downloads and PAT-authenticated GitHub sync (Termux optional).
