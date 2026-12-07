# VinxaDevice

**Voice to Action — A voice-first AI meeting assistant with persistent conversational memory.**

![Version](https://img.shields.io/badge/version-0.8.0-0d9488) ![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-dashboard-61DAFB?logo=react&logoColor=black) ![Status](https://img.shields.io/badge/status-working_prototype-orange)

VinxaDevice transforms spoken conversations into searchable knowledge, decisions, action items and evidence-grounded answers. Unlike a passive meeting recorder, it can participate in conversations through voice, answer questions about previous meetings and identify overlooked issues.

The current release runs on a laptop-based device simulator with a companion web dashboard. A standalone Raspberry Pi device is the intended hardware target, not a completed hardware deployment.

## Features

| Capability | Description |
| --- | --- |
| Voice-first interaction | Local Vosk wake detection, spoken questions, meeting start/stop and Deepgram text-to-speech. |
| Real-time transcription | Deepgram Nova-3, interim and final text, anonymous speaker diarization and WebRTC voice activity detection. |
| VinxaPulse | Open-domain meeting intelligence, summaries, decisions, tasks, risks, questions and optional proactive spoken suggestions. |
| VinxaMemory | Search historical conversations and text-based PDFs; hybrid lexical/BGE retrieval with source citations. |
| Contextual answers | Queries can use the current meeting, previous meetings, both sources or general model knowledge. |
| Reliable audio | Disk-backed speech buffering, automatic live reconnection and manual recovery of interrupted final uploads. |
| Final cloud ASR | A second recognition pass over buffered audio; the original live transcript is preserved separately. |
| Persistent storage | SQLite by default; optional Supabase PostgreSQL with persistent pgvector embeddings. |
| Restart-aware reports | Saved report batch checkpoints and recovery of unfinished analysis after backend restart. |
| Companion workspace | Seven React dashboard pages, transcript export, history search, retrieval diagnostics and usage monitoring. |
| Access controls | Device token, optional administrator authentication and production configuration safeguards. |

## Architecture

```mermaid
flowchart TD
    MIC[Microphone] --> VAD[WebRTC VAD]
    WAKE[Vosk local wake detection] --> CLIENT[Device simulator]
    VAD --> CLIENT
    CLIENT --> SPOOL[Local disk audio spool]
    CLIENT <-->|Authenticated WebSocket| API[FastAPI gateway]
    SPOOL -->|Final upload / recovery| API
    API --> LIVE[Deepgram live ASR]
    API --> FINAL[Deepgram final ASR]
    LIVE --> PULSE[VinxaPulse]
    FINAL --> JOB[Restart-aware report processing]
    JOB --> PULSE
    PULSE <--> GROQ[Groq LLM inference]
    PULSE <--> MEMORY[VinxaMemory hybrid retrieval]
    MEMORY --> BGE[BGE embeddings]
    BGE --> DB[(SQLite or Supabase PostgreSQL)]
    MEMORY <--> DB
    PULSE --> DB
    PULSE --> TTS[Deepgram Aura TTS]
    TTS --> CLIENT
    CLIENT --> SPEAKER[Speaker]
    API <-->|HTTP and WebSocket| UI[React companion dashboard]
    DB <--> API
```

### How a meeting works

1. The device listens locally for the configured wake phrase. Idle audio is not uploaded.
2. Once armed, speech-selected PCM audio is buffered on disk and streamed to the gateway for live transcription.
3. Wake-prefixed requests invoke VinxaPulse or VinxaMemory; the answer is displayed and optionally spoken aloud.
4. If a live connection fails, local speech capture continues and the client attempts to reconnect under the same meeting ID.
5. Ending the meeting uploads the complete buffered speech for final cloud transcription. After durable transcript persistence is acknowledged, the device removes its temporary spool.
6. The backend generates a structured intelligence report and makes the final transcript searchable. If upload or final ASR fails, the local recording remains available for recovery.

## Technology stack

| Layer | Technology |
| --- | --- |
| Device runtime | Python, SoundDevice, WebRTC VAD, Vosk |
| Audio | 16 kHz mono PCM16 input; half-duplex voice playback |
| Speech recognition | Deepgram Nova-3, live and prerecorded ASR |
| Speech synthesis | Deepgram Aura |
| Intelligence | Groq, `openai/gpt-oss-120b` and `openai/gpt-oss-20b` (configurable) |
| Backend | FastAPI, Uvicorn, WebSockets, Pydantic, HTTPX |
| Retrieval | Lexical/fuzzy matching and optional FastEmbed BGE-small-en-v1.5 |
| Persistence | SQLite or Supabase PostgreSQL, pgvector |
| Document processing | PyMuPDF |
| Dashboard | React, JavaScript and CSS; bundled runtime, no npm build required |
| Testing | pytest, simulated providers, local WebSocket integration tests |

## Getting started

### Prerequisites

- Python 3.11 recommended; Git and a microphone/speaker for interactive testing.
- Deepgram and Groq credentials for real cloud transcription and intelligence.
- Optional Vosk wake model, semantic search dependencies and Supabase database.

### 1. Install dependencies

Open the repository root in Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pip install -r requirements-voice.txt
.\.venv\Scripts\python.exe -m pip install -r requirements-memory.txt
Copy-Item .env.example .env
```

Run the copy command only on a fresh installation; do not overwrite an existing `.env`. The voice and memory requirements are optional if those features are not needed. On macOS/Linux use `python3 -m venv .venv`, `.venv/bin/python` and `cp .env.example .env`. Linux may require the PortAudio runtime (`libportaudio2` on Debian/Ubuntu).

### 2. Configure the environment

The default `.env.example` uses a mock transcription provider and SQLite. For real cloud operation, edit `.env`:

```dotenv
TRANSCRIPTION_PROVIDER=deepgram
DEEPGRAM_API_KEY=your_deepgram_key
DEEPGRAM_MODEL=nova-3
DEEPGRAM_LANGUAGE=en
GROQ_API_KEY=your_groq_key
GROQ_MODEL=openai/gpt-oss-120b
GROQ_FAST_MODEL=openai/gpt-oss-20b
VINXA_DB_PATH=data/vinxa.sqlite3
VINXA_DB_URL=
VINXA_SEMANTIC_SEARCH=true
VINXA_TTS_ENABLED=true
VINXA_LIVE_INSIGHTS=true
VINXA_RELIABLE_AUDIO=true
VINXA_AUDIO_SPOOL=data/audio_spool
```

Use actual credentials from [Deepgram](https://console.deepgram.com/) and [Groq](https://console.groq.com/). Model availability and quotas depend on the account. Set `VINXA_SEMANTIC_SEARCH=false` if optional memory dependencies are not installed. Never commit `.env`.

### 3. Configure offline wake detection (optional)

Download [Vosk small English model](https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip), extract it to `models/vosk-model-small-en-us-0.15/`, and add:

```dotenv
VINXA_WAKE_MODEL=models/vosk-model-small-en-us-0.15
VINXA_IDLE_WAKE_PHRASE=hey assistant
```

The path must contain the actual extracted model folders (`am`, `conf`, etc.). Without the model, use the auto-arm command below. Offline wake detection does not provide offline meeting transcription.

### 4. Run the backend — Terminal 1

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

- Dashboard: <http://127.0.0.1:8000/>
- Health: <http://127.0.0.1:8000/health>
- Legacy console: <http://127.0.0.1:8000/legacy>

Keep the development server bound to localhost. Run one worker and one replica.

### 5. Run the device — Terminal 2

With the local wake model configured:

```powershell
.\.venv\Scripts\python.exe -m device.simulator.main --voice
```

Without a wake model, obtain recording consent and arm immediately:

```powershell
.\.venv\Scripts\python.exe -m device.simulator.main --voice --auto-arm
```

To test transport without credentials or a microphone, leave `TRANSCRIPTION_PROVIDER=mock`, start the backend and run:

```powershell
.\.venv\Scripts\python.exe -m device.simulator.main --demo
```

Mock output is synthetic text, not speech recognition.

## Voice commands

| Example | Action |
| --- | --- |
| Hey assistant | Start a session from configured local standby. |
| Hey assistant, summarize our discussion | Summarize current meeting context. |
| Hey assistant, what did we decide about hosting for Project Atlas? | Search relevant stored conversations and current context. |
| Hey assistant, what are we overlooking? | Request analysis or suggestions. |
| Hey assistant, enable proactive suggestions | Allow optional spoken suggestions. |
| Hey assistant, only speak when asked | Disable proactive spoken suggestions. |
| Hey assistant, mute yourself | Mute subsequent audio replies, not recording. |
| Hey assistant, unmute yourself | Re-enable spoken replies. |
| Hey assistant, end the meeting | Stop recording and initiate finalization. |

Speak the active wake prefix and question together; long pauses can split commands. Questions about earlier meetings require relevant recorded evidence. The dashboard is not required for ordinary voice operation.

## Companion dashboard

| Page | Purpose |
| --- | --- |
| Overview | Device connectivity, session statistics and recent meetings. |
| Live meeting | Streaming transcript, AI replies, reports, final-ASR status and transcript export. |
| Meeting history | Search and reopen stored sessions. |
| VinxaMemory | Ask questions, inspect source excerpts, upload/delete PDFs and inspect retrieval without an LLM call. |
| Action center | Read-only extracted tasks, decisions, owners, deadlines and unresolved questions. |
| Device management | Connection status and voice configuration guidance. |
| System monitoring | Provider usage, estimated token scheduling and cooldown diagnostics. |

## Persistent storage and Supabase

SQLite is sufficient for local development. To use cloud persistence:

1. Create a dedicated [Supabase](https://supabase.com/dashboard) project.
2. Execute [`supabase/001_memory.sql`](supabase/001_memory.sql), followed by [`supabase/002_production.sql`](supabase/002_production.sql) in the SQL Editor.
3. Copy the Session pooler PostgreSQL URI, insert the URL-encoded database password and set `VINXA_DB_URL` in `.env`.
4. Install `requirements-memory.txt` if not already installed.
5. For an existing SQLite history, stop the backend, back up the database and run:

```powershell
.\.venv\Scripts\python.exe scripts/migrate_sqlite.py
.\.venv\Scripts\python.exe scripts/migrate_sqlite.py --apply
```

The first command previews the migration; the second copies missing IDs without modifying the source database. Skip both if starting with an empty cloud database. Embeddings are generated lazily and reused across restarts. PostgreSQL stores vectors using pgvector; scoring currently runs in Python rather than an approximate nearest-neighbor index.

Restart and verify `/health` reports `supabase-postgres`. See [Stage 7](docs/STAGE7.md) for database and authentication details.

## Audio recovery

If the dashboard remains at **Awaiting buffered audio**, the final upload may have failed. Keep the backend running, stop the active simulator and use:

```powershell
.\.venv\Scripts\python.exe -m device.simulator.main --list-buffered
.\.venv\Scripts\python.exe -m device.simulator.main --recover-audio YOUR_SESSION_ID
```

Use the actual session ID and original device configuration. Do not delete the matching database session or `data/audio_spool/` before recovery. Interrupted uploads restart from the beginning; successful duplicate submissions do not create another report.

If final cloud ASR is unavailable, `VINXA_RELIABLE_AUDIO=false` provides a live-only fallback for **new** meetings after restarting both processes. This disables buffering and the second ASR pass for those meetings. Existing pending audio can still be recovered. See [Stage 8](docs/STAGE8.md).

## Testing and validation

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

The Stage 8 release previously passed 101 automated tests covering transport, VAD, voice routing, memory retrieval, reporting, persistence and audio recovery. Tests use simulated providers and local integration fixtures; this is not a measured speech-recognition accuracy result or a guarantee of uninterrupted cloud operation.

The laptop simulator, dashboard, historical voice recall and Supabase migration have been exercised during development. Final audio upload/ASR has also failed in a live trial and remains an acceptance-testing priority.

To verify the full workflow on your machine, record a consented meeting, ask a live question, end the meeting, inspect the final report and query it through VinxaMemory. Test reconnection by stopping only the backend during a meeting, speaking while it is unavailable, restarting it and checking that the offline speech appears in the final transcript. See [acceptance tests](docs/ACCEPTANCE_TESTS.md) and [Stage 8 tests](docs/STAGE8.md).

## Repository structure

```text
vinxa-device/
├── backend/app/         FastAPI, ASR, sessions, intelligence, memory, dashboard
├── device/core/         Protocol, VAD, voice, audio spool and reconnect logic
├── device/simulator/    Microphone, voice, WAV replay and recovery CLI
├── supabase/            PostgreSQL and pgvector migrations
├── scripts/             SQLite-to-PostgreSQL migration
├── tests/               Automated regression and integration tests
├── docs/                Architecture, protocol and release documentation
├── .env.example         Configuration template (no real credentials)
├── requirements.txt     Core runtime dependencies
├── requirements-dev.txt Test dependencies
├── requirements-voice.txt  Optional local wake model runtime
└── requirements-memory.txt Optional embeddings and PostgreSQL support
```

## Security, privacy and known limitations

- Obtain informed recording consent. Cloud speech recognition and intelligence send audio or text to external providers; review their data-handling policies. VinxaDevice is not a fully offline transcription or private local AI application.
- The local audio spool is unencrypted and bounded to one hour of gated audio. Interrupted spools remain until recovered or manually removed. Dashboard deletion does not delete an offline device's spool; delete derived records separately as appropriate.
- VAD-selected speech is not a continuous recording. Missed speech, capture overflow, abrupt power loss and audio suppressed during TTS cannot be reconstructed. Full echo cancellation and barge-in are not implemented.
- Live AI requires connectivity; initial arming requires a reachable backend. Offline buffering is not offline speech recognition. Final ASR incurs additional provider usage and may fail or misrecognize speech.
- Speaker numbers are inferred labels, not verified identities. AI answers and extracted decisions can be wrong; inspect the cited source before acting.
- The admin gate is optional in local mode. This is a single-organization prototype, not a multi-tenant production service. Public deployment requires TLS, strong credentials, host restrictions and a security review. See [Stage 7](docs/STAGE7.md).
- Report recovery is single-process and checkpoint-based, not a distributed exactly-once queue. The React runtime is bundled and should be modernized before public deployment.
- Never publish credentials, raw recordings, saved databases, private reports or downloaded model weights. No real Raspberry Pi hardware validation or public backend deployment is claimed.

## Roadmap

- [x] Audio capture, VAD and live ASR
- [x] Adaptive intelligence and structured reports
- [x] Persistent memory and hybrid retrieval
- [x] Voice interaction and optional proactive participation
- [x] Quota-aware inference and voice retrieval safeguards
- [x] React companion dashboard
- [x] PostgreSQL support, persistent embeddings and restart-aware report processing
- [x] Disk-backed audio buffering, reconnect and final cloud ASR implementation
- [ ] Complete live final-ASR recovery and reliability validation
- [ ] Harden and deploy cloud backend
- [ ] Raspberry Pi integration, physical privacy controls, LED and portable power
- [ ] Multi-speaker hardware acceptance testing and standalone demonstration

## Documentation

- [Architecture](docs/ARCHITECTURE.md) · [Device protocol](docs/DEVICE_PROTOCOL.md) · [Acceptance tests](docs/ACCEPTANCE_TESTS.md)
- [Adaptive intelligence](docs/STAGE2.md) · [Memory](docs/STAGE3.md) · [Voice](docs/STAGE4.md)
- [Reliability](docs/STAGE5.md) · [Quota scheduling](docs/STAGE5.1.md) · [Retrieval](docs/STAGE5.2.md) · [Voice recall fix](docs/VOICE_RECALL_FIX.md)
- [Dashboard](docs/STAGE6.md) · [Report hotfix](docs/REPORT_HOTFIX.md) · [Production backend](docs/STAGE7.md) · [Reliable audio](docs/STAGE8.md)

Earlier release documents are historical; use this README and Stage 8 for the current workflow. When upgrading, preserve `.env`, `.venv/`, `data/` and `models/`.

---

**VinxaDevice — From conversations to actionable knowledge.**
