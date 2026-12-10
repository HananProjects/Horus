# Horus

A voice-first AI desktop assistant I built for myself. You talk, it listens locally, thinks with Claude (or a local model through Ollama), answers out loud, and shows what it's doing on a sci-fi HUD.

## What it does

- **Voice loop.** Local Whisper speech-to-text, Claude Haiku with streaming replies, and ElevenLabs or offline pyttsx3 for speech.
- **Real-time HUD.** A React and Three.js dashboard connected to the FastAPI backend over WebSockets, with a central "eye", a conversation feed, an action log and a memory panel. It can also run as an always-on-top Electron overlay.
- **Memory.** Conversations are embedded into ChromaDB, so it can recall past context. A background Haiku pass also compiles what it learns into structured notes in an Obsidian vault.
- **Sub-agents.** Research, code and task agents run alongside the main conversation and report back.
- **Computer use, with a guard.** It can click, type and take screenshots, but anything risky waits behind a confirmation modal.
- **Self-improvement loop, fenced in.** A learner daemon finds gaps in its notes and researches them. A self-coder can edit an allowlist of four of its own files, but each proposal must pass a blocked-pattern check, an AST parse and a separate LLM safety review, and every applied change is its own git commit, so it can be reverted.
- **Morning briefing.** Weather, calendar and what it learned overnight, read aloud.

## Architecture

```mermaid
flowchart LR
    Mic[Mic] --> STT[Whisper STT]
    STT --> Brain[Brain<br/>Claude / Ollama + tools]
    Brain --> TTS[ElevenLabs / pyttsx3] --> Speaker[Speaker]
    Brain <--> Mem[(ChromaDB memory)]
    Brain --> Agents[Research / Code / Task agents]
    Brain --> CU[Computer use<br/>confirm modal]
    Brain <-- WebSocket --> HUD[React + Three.js HUD<br/>Electron overlay]
```

## Stack

Python · FastAPI · WebSockets · Anthropic API · Ollama · Whisper · ChromaDB · React · Three.js · Electron

## Run it

```bash
# backend
cd horus/backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                               # add your ANTHROPIC_API_KEY
uvicorn main:app --reload

# frontend (new terminal)
cd horus/frontend
npm install
npm start
```

Gmail, Obsidian and the knowledge-base tools are optional extras that need their own setup (Google OAuth credentials, a vault path).

## Status

A personal project, not a product. It's built around my own workflow, so some tools assume my setup. The interesting parts to read are `brain.py` (the tool loop), `agents.py`, `memory.py`, `computer_use.py` and the HUD components in `horus/frontend/src/components`.
