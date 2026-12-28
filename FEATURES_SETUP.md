# Nova Mobile x OpenJarvis — Complete Feature & Setup Documentation

## 1. Cockpit 4-Tab UI Configuration
- **Tab 1: Cockpit (Home)**
  - **Performance Mode Toggle**: `3 GB Lite` (enables Foreground Service persistence, stateful streaming/chunking, PC cluster offload) vs `Full Power` (full local multi-step workflows).
  - **Smart Orchestrator Auto-Routing Card**: Dynamically selects local models, remote cluster nodes, or native Android intents/APIs.
  - **AI Core Orb & Chat History Preview**: Live streaming status, ETA/progress updates, and retry/fallback notices.
  - **Quick Action Chips**: One-tap voice or text workflows.
- **Tab 2: Intelligence**
  - **Engine Router Card**: Active routing status, health checks, and fallback switching.
  - **Local Model Selector**: `qwen2.5:0.5b` (recommended for 3 GB RAM) and `llama3.2:3b`.
  - **Remote Cluster Nodes**: Endpoint URL, model name, and optional bearer token for `vLLM`, `SGLang`, `LiteLLM`, and `EXO`.
- **Tab 3: Memory & Skills**
  - **3-Way RRF + Vector Memory Vault**: Hybrid Reciprocal Rank Fusion and 128-dim vector search (FTS5+BM25 in Lite Mode).
  - **Document Chunks Progress Bar**: Tracks local file chunking and embedding progress.
  - **Markdown Skill Cards**: Toggleable skill cards containing Markdown instructions and tool scopes.
- **Tab 4: Settings Drawer (Progressive Disclosure)**
  - **API Keys**: Encrypted storage for GitHub PAT and remote inference keys.
  - **SMTP Config**: Host, port (465/587), TLS/SSL toggle, sender address, username, app password.
  - **Google OAuth PKCE**: Client ID, Client Secret, redirect URI, requested scopes.
  - **Telegram Daemon**: Bot Token, Allowed Chat IDs whitelist, background polling toggle.

## 2. Android Permissions & Hidden Settings
- **Camera & Media**: Direct capture and intent handoff to gallery editor.
- **Accessibility Service**: Deep-link + screen-reading UI automation (e.g., jumping to YouTube Trending and playing top item).
- **Foreground Service & Notifications**: Keeps long-running tasks alive on 3 GB RAM devices with persistent progress notifications.
- **Microphone**: Offline Vosk wake word listening (up to 5 phrases) and intent parsing.
- **Storage / Downloads**: Native `.zip` packaging and export to the Downloads folder.
- **Hidden/Advanced Settings**:
  - **Retry & Fallback Policy**: Auto-logs errors, pauses, and switches strategies/tools/fallback models while notifying the user.
  - **Execution Backend**: Native Android libs by default for zipping, Git, and HTTP; Termux is optional.

## 3. API Key Extraction Guides
- **GitHub PAT**: Settings -> Developer settings -> Personal access tokens -> `repo` scope -> copy once into Settings Drawer > API Keys.
- **Remote Cluster Keys**: Copy server bearer API key & base URL into Tab 2 > Remote Cluster Nodes.
- **Telegram Bot Token**: Message `@BotFather` -> `/newbot` -> copy token into Settings Drawer > Telegram Daemon and restrict Allowed Chat IDs.
- **SMTP App Password**: Enable 2FA on email provider -> generate App Password -> paste into Settings Drawer > SMTP Config.
- **Google OAuth Credentials**: Google Cloud Console -> APIs & Services -> Credentials -> OAuth 2.0 Client ID.

## 4. Signing & Play Protect FAQ
Sideloaded GitHub APKs trigger Google Play Protect warnings when unsigned by a recognized authority. Sign release APKs with a verifiable Code Signing Certificate from a recognized CA to resolve warnings cleanly.
