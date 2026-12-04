# Chinese Learning — AI Mandarin Tutor

Practice Mandarin around a topic you choose. The tutor generates a vocabulary list, runs a conversation, and produces a learning report. The React frontend offers speech recognition and playback when the browser supports them; the FastAPI backend handles model requests and session data.

## Preview the interface without a model key

Use Node.js 24. From the repository root:

```bash
cd frontend
npm ci
npm start -- --host 127.0.0.1 --strictPort
```

Open [http://localhost:3000](http://localhost:3000) in a fresh browser profile to preview the welcome screen. Without the backend, the language list will not load, so a first-time visitor cannot continue to topic practice. Vocabulary generation, dialogue, and reports require the backend.

## Run the tutor with a local backend

In a separate terminal at the repository root, use Python 3.11 and install the backend requirements:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
```

Set `OPENAI_API_KEY` in the backend process environment using your local secret manager. For a full session, point `MONGO_URL` and `DB_NAME` at a disposable local MongoDB database. The app tests write access and falls back to process memory for session data when the database is unavailable. Do not point a preview at a production database.

```bash
python -m uvicorn backend.server:app --host 127.0.0.1 --port 8001
```

The development frontend defaults to `http://localhost:8001`. The `/api/health` and `/api/languages` routes are read-only checks after startup. To try the tutor, choose a support language and a nonsensitive topic such as ordering tea, then generate vocabulary and type a short reply. Ending the session requests a report. These actions can call OpenAI and incur charges. A microphone is optional for text practice.

## Source and checks

| Maintainer task | Start here |
| --- | --- |
| Tutor screens and browser speech features | [`frontend/src/App.jsx`](frontend/src/App.jsx) and [`frontend/src/`](frontend/src/) |
| Development server and API origin | [`frontend/vite.config.mjs`](frontend/vite.config.mjs) and [`frontend/src/api-base-url.mjs`](frontend/src/api-base-url.mjs) |
| Vocabulary, conversation, reports, and storage | [`backend/server.py`](backend/server.py) |
| Backend regression tests | [`tests/test_backend.py`](tests/test_backend.py) |

Run `npm test` and `npm run build` from `frontend/`. With backend dependencies installed, run `python -m unittest tests.test_backend` from the repository root. The backend tests mock model requests and database operations. These checks do not verify live model output or browser microphone behavior.

## Data and license

The backend sends topic, dialogue, and report inputs to OpenAI. MongoDB can store sessions and progress; memory fallback is not durable. The browser stores the selected language locally. Speech recognition and playback use browser APIs, and recognition processing depends on browser and platform settings. Use synthetic text for testing and keep the model key on the backend. See [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md).
