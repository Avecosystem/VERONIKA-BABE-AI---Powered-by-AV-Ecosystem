<p align="center">
  <img width="320px" alt="VERONIKA - BABE AI" src="assets/veronica-ai-logo.png">
</p>
<p align="center">
  <a href="#1-introduction-of-veronika--babe-ai"><b>Introduction</b></a> |
  <a href="#3-architecture"><b>Architecture</b></a> |
  <a href="#5-installation-and-local-development"><b>Installation</b></a> |
  <a href="#6-configuration"><b>Configuration</b></a> |
  <a href="#7-api-endpoints"><b>API</b></a> |
  <a href="#8-deployment"><b>Deployment</b></a> |
  <a href="#10-security-notes"><b>🔐 Security</b></a>
</p>
<p align="center">
  <b>BABE AI · Powered by AV Ecosystem</b><br>
  <sub>A neon-and-black Gemini chatbot with a rainbow identity and zero client-side secrets</sub>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B-blue.svg">
  <img alt="Flask" src="https://img.shields.io/badge/flask-2.3.3-black.svg">
  <img alt="Gemini" src="https://img.shields.io/badge/model-gemini%201.5%20flash-8A2BE2.svg">
  <img alt="License" src="https://img.shields.io/badge/license-see%20%22License%22%20section-lightgrey.svg">
</p>

<hr>

### 1. Introduction of VERONIKA — BABE AI

**VERONIKA** is the BABE AI chatbot from **AV Ecosystem**: a single-page Gemini-powered
assistant with an animated rainbow identity, a neon-on-black glass interface, and the full
set of message actions you actually use in a chat window — edit, resend, copy, voice input,
export, clear, and theme toggle.

It is deliberately small: one Flask backend, one self-contained page, no build step, no
framework on the front end, and no bundler. Clone it, add your key, run it.

<p align="center">
  <b>Browser → Flask backend → Google Gemini</b><br>
  <sub>The credential stays on the server and is never shipped to the visitor</sub>
</p>

- **Zero client-side secrets**: The browser calls this app's own `/chat` endpoint. The Gemini credential lives only in the server environment and is never written into HTML, JavaScript, or the repository.

- **Neon-and-black identity**: A deep gradient canvas, glass-morphism panels, neon accents, and a continuously animated rainbow gradient title.

- **Real conversation memory**: The backend keeps the last ten turns and feeds them back as context, so replies stay coherent across a conversation instead of resetting on every message.

- **Every message action**: Copy, edit, resend, voice input, export the transcript, clear the thread, and switch themes — all implemented in the page itself.

- **Honest health checks**: `/health` performs a live provider call and reports `api_connected: false` with the provider's own error text when the credential is missing or invalid.

- **Deploy-anywhere shape**: A `Procfile`, a pinned `runtime.txt`, and pinned dependencies mean it deploys unchanged to Heroku, Render, or Railway.

<hr>

### 2. Highlights

- **Animated rainbow title** — the "VERONIKA" wordmark cycles through the spectrum continuously.

- **Glass morphism + neon** — translucent panels, glowing borders, and a layered dark gradient background.

- **Responsive from 320 px up** — the layout reflows for phones, tablets, and desktop; the message actions stay reachable by touch.

- **Message actions on every bubble** — copy on both sides, edit and resend on yours.

- **Voice input** — uses the browser's `SpeechRecognition` where supported, with a graceful fallback where it is not.

- **Live API status indicator** — the header shows the current provider connection state and updates on every request.

- **Transcript export** — download the whole conversation as JSON.

- **Graceful error handling** — a provider failure shows a friendly message in the chat and flips the status indicator, instead of a blank screen or a raw stack trace.

<hr>

### 3. Architecture

```text
┌─────────────────────────────────────────────────────────┐
│  Browser                                                │
│  templates/index.html — self-contained page              │
│  (inline CSS + inline JS, no build step)                │
│                                                         │
│    sendMessage() ──POST /chat {message}──┐              │
└─────────────────────────────────────────│───────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────┐
│  Flask backend — app.py                                 │
│                                                         │
│    • builds the VERONIKA persona prompt                 │
│    • appends the last 10 conversation turns             │
│    • holds GEMINI_API_KEY (server-side only)            │
│    • calls Google Gemini via google-generativeai        │
└─────────────────────────────────────────────────────────┘
                                          │
                                          ▼
                              Google Gemini 1.5 Flash
```

The browser never sees the API key, and the backend never trusts the browser for
authentication — there is nothing for a visitor to steal from the page.

#### Request lifecycle

```text
User types a message
    │
    ▼
POST /chat  {"message": "..."}
    │
    ▼
Backend appends the user turn to conversation_history
    │
    ▼
Backend builds: persona + last 10 turns + new user turn
    │
    ▼
model.generate_content(prompt)
    │
    ▼
Backend appends the assistant turn, returns {response, timestamp}
    │
    ▼
Browser renders the bubble, updates the status indicator
```

#### Endpoint summary

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | `GET` | Serve the chat page |
| `/chat` | `POST` | Send a message, receive a reply |
| `/health` | `GET` | Live provider connectivity check |
| `/clear_chat` | `POST` | Reset the conversation history |
| `/export_chat` | `GET` | Return the full transcript as JSON |

<hr>

### 4. UI/UX Features

1. **Copy** — copies any bubble to the clipboard, with a transient confirmation.
2. **Edit** — edits a message you sent and resubmits it.
3. **Resend** — re-runs the last message without retyping it.
4. **Voice input** — browser speech recognition, where the browser provides it.
5. **Export chat** — downloads the conversation as a JSON file.
6. **Clear chat** — resets the thread and the server-side history together.
7. **Theme toggle** — switches the accent scheme without a reload.
8. **Live status indicator** — reflects the current provider connection state.
9. **Typing indicator** — shown while a reply is being generated.
10. **Auto-growing input** — the textarea expands with your message.

<hr>

### 5. Installation and Local Development

### Prerequisites

- **Python 3.9+** (the pinned runtime is `python-3.9.18`)
- A **Google AI Studio API key** — [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
- `pip`, and a compiler-free wheel set (all dependencies are pure Python)

### Get the code

```bash
git clone https://github.com/Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem.git
cd VERONIKA-BABE-AI---Powered-by-AV-Ecosystem
```

### Create an environment and install

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\activate`.

### Add your credential

```bash
cp .env.example .env
# then edit .env and paste your key
```

```bash
GEMINI_API_KEY=your-key-here
GEMINI_MODEL=gemini-1.5-flash
```

`.env` is git-ignored. The key is never committed, and never sent to the browser.

### Run it

```bash
python app.py
```

Then open **http://localhost:5000** in your browser.

<details>
<summary><b>macOS: "Address already in use — Port 5000 is in use"</b></summary>

macOS ships with **AirPlay Receiver** enabled by default, and it listens on port 5000 —
so `python app.py` fails to bind on a stock Mac.

Pick either fix:

```bash
# Option A — turn off AirPlay Receiver:
#   System Settings → General → AirDrop & Handoff → AirPlay Receiver → off

# Option B — run on another port:
python -c "
import app
app.app.run(host='127.0.0.1', port=5057, debug=True)
"
```

To make Option B permanent, change the last line of `app.py` to
`app.run(debug=True, host='0.0.0.0', port=5057)`.
</details>

### Verify the installation

```bash
python test_api.py
```

This performs a live provider call, then a three-turn conversation flow, and prints a
pass/fail report. It exits with a clear message if `GEMINI_API_KEY` is not set.

You can also check the backend without opening a browser:

```bash
curl http://localhost:5000/health
```

```json
{
  "status": "healthy",
  "api_connected": true,
  "timestamp": "2026-01-01T12:00:00.000000"
}
```

<hr>

### 6. Configuration

All configuration is environment-based. There is no config file in the repository and no
secret in any tracked file.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `GEMINI_API_KEY` | ✅ | — | Google AI Studio credential |
| `GEMINI_MODEL` | ❌ | `gemini-1.5-flash` | Model identifier |
| `PORT` | ❌ | `5000` | Bind port (also set by the platform) |

Local development reads `.env` through `python-dotenv`. In production, set the variable in
your platform's secret manager and leave `.env` out of the deployment.

<hr>

### 7. API Endpoints

#### `POST /chat`

```bash
curl -X POST http://localhost:5000/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"What is the AV Ecosystem?"}'
```

```json
{
  "response": "The AV Ecosystem is a collection of projects built by Avecosystem ...",
  "timestamp": "2026-01-01T12:00:00.000000"
}
```

| Status | Meaning |
|---|---|
| `200` | Reply generated |
| `400` | `message` was missing or empty |
| `500` | Provider error — the reply contains a friendly apology and the detail is logged server-side |

#### `GET /health`

Performs a live provider call and reports the result.

#### `POST /clear_chat`

Resets the server-side conversation history.

#### `GET /export_chat`

```json
{
  "conversation": [
    { "role": "user", "content": "Hello", "timestamp": "2026-01-01T12:00:00.000000" },
    { "role": "assistant", "content": "Hi! I am VERONIKA.", "timestamp": "2026-01-01T12:00:01.000000" }
  ],
  "exported_at": "2026-01-01T12:00:02.000000"
}
```

<hr>

### 8. Deployment

The repository already contains everything a Python platform needs: a `Procfile`, a pinned
`runtime.txt`, and pinned dependencies in `requirements.txt`.

### Heroku

```bash
heroku create your-app-name
heroku config:set GEMINI_API_KEY=your-key-here
git push heroku main
```

The `Procfile` runs `gunicorn app:app --bind 0.0.0.0:$PORT`, which is what the platform
expects.

### Render / Railway / Fly.io

1. Connect this repository.
2. Select the **Python** runtime (3.9 or newer).
3. The platform detects `requirements.txt` and the `Procfile` automatically.
4. Add `GEMINI_API_KEY` as an environment variable — in the platform's **secret** settings,
   not as a plain environment variable.
5. Deploy.

### Any WSGI host

```bash
pip install gunicorn
GEMINI_API_KEY=your-key-here gunicorn app:app --bind 0.0.0.0:8000
```

<hr>

### 9. Project Structure

```text
.
├── app.py                 # Flask backend, Gemini integration, API endpoints
├── templates/
│   └── index.html         # The entire UI — inline CSS and inline JavaScript
├── assets/
│   └── veronica-ai-logo.png
├── requirements.txt       # Pinned dependencies
├── runtime.txt            # Pinned Python runtime (3.9.18)
├── Procfile               # gunicorn entry point
├── .env.example           # Credential template — copy to .env
├── test_api.py            # Live provider + conversation smoke test
├── API_SETUP_GUIDE.md     # Credential setup notes
├── PROJECT_STATUS.md      # Feature and deployment status
└── README.md
```

<details>
<summary><b>Legacy files</b></summary>

`script.js`, `styles.css`, `effects.css`, `api-script.js`, and `config.js` are leftovers
from an earlier revision of the interface. The current page is fully self-contained inside
`templates/index.html` and loads none of them. They are kept for reference; delete them
once you are comfortable with the current build.
</details>

<hr>

### 10. Security Notes

**The credential is server-side only.** The browser posts to `/chat`; the backend talks to
Google. Nothing in the page contains a key, and nothing in the repository contains a key.

**Rotate any key that was previously committed.** Earlier revisions of this repository
contained a live Google AI Studio key in `app.py`, `test_api.py`, `config.js`, and
`templates/index.html`. Those copies have been removed, but a key that has ever been pushed
to a public repository must be treated as compromised:

1. Open [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey).
2. **Delete** the old key.
3. **Create** a new one and put it in `.env` — never in a tracked file.

Removing a key from the current files does not remove it from git history. Revoking the
credential is what actually closes the hole.

**Checklist for a public deployment**

- [ ] The key is stored in the platform's secret manager, not in the repository.
- [ ] The key has been rotated if it was ever committed.
- [ ] `.env` is git-ignored (it is) and was never force-added.
- [ ] The app runs with `debug=False` in production; `gunicorn` does this by default.
- [ ] The platform's HTTP layer terminates TLS.

<hr>

### 11. Resources

- [Google AI Studio](https://aistudio.google.com/app/apikey) — create and rotate API keys
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs) — models, quotas, and limits
- [Flask documentation](https://flask.palletsprojects.com/) — routing, templating, deployment
- [AV Ecosystem · Veronica Code](https://github.com/Avecosystem/VERONICA-CODE) — the sibling terminal coding agent
- [API_SETUP_GUIDE.md](API_SETUP_GUIDE.md) — credential setup in detail
- [PROJECT_STATUS.md](PROJECT_STATUS.md) — feature and deployment status

<hr>

### 12. License

This repository does not currently contain a `LICENSE` file. Until one is added, the code is
**not** licensed for redistribution or reuse — all rights are reserved by AV Ecosystem.
Add a license file here once the ownership terms are settled.

<hr>

### 13. Citation

```bibtex
@misc{veronika-babe-ai,
  author = {AV Ecosystem},
  title = {VERONIKA: The BABE AI Chatbot},
  year = {2025},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem}}
}
```

<hr>

### 14. Contact

**VERONIKA** is built and maintained by **AV Ecosystem** (`Avecosystem`).

- Repository: [Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem](https://github.com/Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem)
- Issues: [github.com/Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem/issues](https://github.com/Avecosystem/VERONIKA-BABE-AI---Powered-by-AV-Ecosystem/issues)

<p align="center">
  <sub>BABE AI · Powered by AV Ecosystem</sub>
</p>
