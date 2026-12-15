<!-- TODO: thêm ảnh overlay đang chạy trong game, rồi xoá dòng này -->
<p align="center">
  <img src="docs/screenshots/overlay.png" alt="GraceGuide overlay running in-game" width="820">
</p>

<h1 align="center">GraceGuide</h1>

<p align="center">An AI companion that lives inside your game. Real-time coaching, build guides, lore and boss strategies through an always-on-top overlay. No alt-tabbing to a wiki. No Discord switching.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tauri-2.0-24C8DB?logo=tauri&logoColor=white" alt="Tauri">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Ollama-local%20LLM-000000" alt="Ollama">
</p>

---

## Why this is harder than it looks

A normal desktop app owns the screen. A game overlay doesn't — it has to sit *on top* of a fullscreen DirectX window, stay clickable when you want it, and stay completely out of the way when you don't. If the overlay steals input focus, the game stops responding and it's worse than useless.

Four problems, and how each is solved:

**The game must keep input focus.** The Tauri window is created with `always_on_top` and `click_through` set, so mouse events pass straight through to the game underneath. Input capture is opt-in rather than opt-out.

**Overlays can't be dismissed by a mouse.** You're holding a controller. So toggling is a chord — `LB + RB + Start` — read via XInput through `ctypes`, with D-pad navigation for the quick-action menu. Keyboard fallback is `Ctrl+Alt+G`.

**LLM calls can't ship an API key to the client.** The React frontend never talks to a model. It posts to a local FastAPI sidecar on `localhost:3721`, which owns the Ollama connection and the retrieval.

**Answers have to be grounded.** A general-purpose model will confidently invent boss weaknesses. Retrieval-Augmented Generation over a curated Elden Ring dataset (25 bosses, 20 weapons, 20 areas) keeps answers tied to indexed facts, and the vector store is built at install time so gameplay needs no internet.

## Architecture

```
┌─────────────────────────────┐
│ Tauri 2.0 (Rust)            │
│  ├─ Overlay window (WebView2, click-through)
│  ├─ React 18 + TypeScript UI
│  ├─ Global hotkey + system tray
└──────────┬──────────────────┘
           │ HTTP localhost:3721
┌──────────▼──────────────────┐
│ Python sidecar (FastAPI)    │
│  ├─ Chat: RAG + Ollama
│  ├─ ChromaDB vector store
│  ├─ Game detection (psutil)
│  └─ Controller input (XInput via ctypes)
└─────────────────────────────┘
```

**Tauri over Electron:** a ~10 MB binary instead of ~150 MB, and the WebView2 renderer is already on every Windows machine. Since the app runs beside a game that's fighting for GPU time and memory, that difference is felt.

**Python sidecar over Rust:** the RAG pipeline leans on `sentence-transformers` and ChromaDB, both of which are Python-native. Rewriting them in Rust would have been weeks of work to get a binary 20 MB smaller — the wrong trade at this stage.

## Features

| Feature | Detail |
|---|---|
| In-game overlay | Always-on-top, transparent, click-through, toggle on demand |
| Controller native | `LB+RB+Start` to toggle, D-pad + A to navigate |
| Hotkeys | `Ctrl+Alt+G` toggle, `Esc` hide, `Enter` send, `Shift+Enter` newline |
| AI chat | Build, boss and lore questions answered against the local knowledge base |
| Build recommender | Three questions in, a build with stat priorities and weapon picks out |
| Multi-language | English and Vietnamese |
| Fully local | Nothing leaves the machine; no account, no telemetry |
| RAG | ChromaDB + `all-MiniLM-L6-v2` embeddings over the Elden Ring dataset |

## Tech stack

| Layer | Technology |
|---|---|
| Desktop shell | Tauri 2.0 (Rust) |
| Frontend | React 18 + TypeScript + Tailwind CSS |
| Sidecar | Python 3.11+ / FastAPI |
| LLM | Ollama (`llama3.1:8b` or `llama3.2:3b`) |
| Vector store | ChromaDB |
| Embeddings | `all-MiniLM-L6-v2` |
| Game detection | psutil |
| Controller | XInput via ctypes |
| Data | CSV → ChromaDB indexing at install |

## Getting started

**Prerequisites:** [Ollama](https://ollama.com), Python 3.11+, Node.js.

```bash
ollama pull llama3.1:8b

git clone https://github.com/schizo16/graceguide.git
cd graceguide

npm install
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r backend/requirements.txt

# index the game data (one time)
set PYTHONPATH=backend
.venv\Scripts\python -c "from game_data.loader import load_items_to_chroma; load_items_to_chroma()"
```

```bash
# terminal 1
.venv\Scripts\python backend/main.py

# terminal 2
npm run tauri dev
```

## Project layout

```
src/          React frontend — components, hooks, i18n, types
src-tauri/    Rust — overlay window, tray, IPC
backend/      Python sidecar — chat, rag, game_data, game_detection,
              controller, db, i18n, onboarding
```

## Roadmap

**v0.1 "Ember" — current.** Overlay window, FastAPI sidecar, global hotkey, game detection, controller chord, AI chat with RAG, build recommender, Elden Ring dataset, EN/VI.

**v0.2 "Souls" — 90 days.** Dark Souls 1–3 and Bloodborne, no-spoiler mode with three levels, save-file progress detection, voice input via Windows Speech API.

**v0.3 "Lord" — 180 days.** Additional game support, plugin SDK, optional cloud LLM, TTS.

## License

MIT
