# Setup: Python agent (uv and API keys)

## Dependencies are already in the project

The packages `livekit-agents[silero,turn-detector]`, `livekit-plugins-noise-cancellation`, and `python-dotenv` are already listed in **`pyproject.toml`**. You do **not** need to run `uv add` for them.

### Install dependencies (Windows)

Open PowerShell and run from the **project root** (where `pyproject.toml` is):

```powershell
cd d:\scratch_livekit_develoment\agent-starter-python
uv sync
```

Do **not** use `\` at the end of the line (that can break the path on Windows). Run the two commands above separately, or use a single line:

```powershell
cd d:\scratch_livekit_develoment\agent-starter-python; uv sync
```

### If you really want to add more packages later

Run **one** of these from the project root (single line, no backslash):

```powershell
uv add "livekit-agents[silero,turn-detector]~=1.4" "livekit-plugins-noise-cancellation~=0.2" "python-dotenv"
```

Or add one package at a time:

```powershell
uv add some-package-name
```

---

## Where to put STT / LLM / TTS API keys

Put all of these in **`.env.local`** in the **agent-starter-python** (root) folder. The agent loads it via `load_dotenv(".env.local")` in `src/agent.py`.

| Key | Used for |
|-----|----------|
| **LIVEKIT_URL** | LiveKit server (required) |
| **LIVEKIT_API_KEY** | LiveKit auth (required) |
| **LIVEKIT_API_SECRET** | LiveKit auth (required) |
| **OPENAI_API_KEY** | LLM (e.g. `openai/gpt-4.1-mini`) — optional if using LiveKit Cloud Inference with keys set in dashboard |
| **DEEPGRAM_API_KEY** | STT (e.g. `deepgram/nova-3`) — optional if using LiveKit Cloud |
| **CARTESIA_API_KEY** | TTS (e.g. `cartesia/sonic-3`) — optional if using LiveKit Cloud |

- If you use **LiveKit Cloud** and attach your own API keys in the Cloud project, you may not need to set these in `.env.local`.
- If you run **self-hosted** or need the agent to use your own keys, add to `.env.local`:

```env
OPENAI_API_KEY=sk-...
DEEPGRAM_API_KEY=...
CARTESIA_API_KEY=...
```

See **`.env.example`** for the full list and comments.
