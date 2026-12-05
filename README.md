# Bambi Vault (`Bambi AI Engine v1.5`)

**Bambi Vault** is a full-stack, multimodal AI personal knowledge base ("digital second brain") that captures text snippets and screen-region screenshots, automatically categorizes and indexes them with vector embeddings, and lets you recall memories through conversational RAG search and browser-native voice interaction.

It consists of three integrated components:
1. **Backend (`backend/`)** — A FastAPI service powered by Google Gemini (`gemini-2.5-flash` & `gemini-embedding-001`), Pinecone vector search, local SQLite storage, and static sticker image hosting.
2. **Frontend (`frontend/`)** — A React 19 + Vite + Tailwind CSS v4 split-screen workspace featuring an interactive Three.js 3D model, voice dictation/playback, screen-region sticker cropping, and a filterable Knowledge Ledger modal.
3. **Chrome Extension (`extension/`)** — A Manifest V3 extension (*Bambi Memory Link*) that adds a right-click **Send to Bambi** context menu action to save highlighted web text straight to your local vault.

---

## Features

- **One-Click Web Capture (Chrome Extension):** Highlight text on any webpage, right-click, and choose **Send to Bambi** to send it to the local backend for categorization and indexing.
- **Multimodal Screen Sticker Capture:** Click **Capture Region Sticker** in the web app to capture a screen or window via `navigator.mediaDevices.getDisplayMedia`, drag-crop a region on an HTML5 `<canvas>`, preview it, and upload it to Gemini Vision.
- **Vision-to-Text Indexing:** Uploaded screenshot stickers are analyzed by `gemini-2.5-flash` to extract clean Markdown/LaTeX (for code or formulas) or a semantic summary, assigned a single-word category, saved under `backend/static/stickers/`, and indexed in Pinecone and SQLite.
- **Voice-Enabled RAG Assistant:** Ask questions by typing or using the microphone (`SpeechRecognition` / `webkitSpeechRecognition`). Bambi embeds your query, retrieves the top 3 matching memories from Pinecone, generates a concise 2–3 sentence reply via `gemini-2.5-flash`, speaks the answer aloud via `window.speechSynthesis`, and displays the matched context cards with similarity scores.
- **Interactive 3D Companion & Vault Ledger:** Inspect the 3D WebGL model (`cute_spooky_cat.glb`) with `OrbitControls` on the left panel, and open **Vault Ledger** to browse up to 50 recent text and visual entries, filter by category, or purge nodes.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, FastAPI, Uvicorn, SQLite (`sqlite3`), `python-dotenv`, Pydantic |
| **AI & Vector Search** | Google GenAI SDK (`google-genai`), `gemini-2.5-flash`, `gemini-embedding-001` (768-D), Pinecone (`bambi-index`, serverless cosine) |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Axios, Three.js, `@react-three/fiber`, `@react-three/drei` |
| **Browser APIs** | Web Speech API (`SpeechRecognition`, `speechSynthesis`), Screen Capture API (`getDisplayMedia`), HTML5 Canvas |
| **Extension** | Chrome Extensions Manifest V3 (`contextMenus`, `activeTab`, background service worker) |

---

## Project Structure

```text
Bambi/
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI app, CORS, SQLite init, /static mount
│   │   ├── config.py                # Loads GEMINI_API_KEY, PINECONE_API_KEY, index name
│   │   ├── database.py              # SQLite initialization & snippet insertion helpers
│   │   ├── routes/
│   │   │   └── snippets.py          # /snippets/* endpoints (save, search, chat, stickers, ledger)
│   │   └── services/
│   │       ├── gemini_service.py    # Gemini categorization, embeddings (768-D), retries
│   │       ├── vector_service.py    # Pinecone index setup, upsert, similarity query
│   │       └── music_service.py     # Placeholder (currently empty)
│   ├── static/stickers/             # Saved PNG screenshot stickers served at /static/stickers/
│   └── requirements.txt
├── frontend/
│   ├── public/
│   │   └── cute_spooky_cat.glb      # 3D GLB model rendered in the left viewport (gitignored)
│   ├── src/
│   │   ├── App.jsx                  # Main UI, 3D scene, voice pipeline, cropper, Vault Ledger
│   │   ├── index.css                # Tailwind v4 setup & dark theme styles
│   │   └── components/              # Empty placeholder files (Canvas.jsx, SearchBar.jsx, Sidebar.jsx)
│   ├── package.json
│   └── vite.config.js
└── extension/
    ├── manifest.json                # Manifest V3 config ("Bambi Memory Link")
    ├── background.js                # Registers "Send to Bambi" context menu & POSTs selection
    ├── popup.html                   # Extension status popup
    └── popup.js                     # Placeholder (currently empty)
```

---

## API Reference

Base URL: `http://127.0.0.1:8000`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check returning engine status message. |
| `POST` | `/snippets/save` | Accepts `{ "content": "..." }`; categorizes via Gemini, embeds (768-D), upserts to Pinecone, and saves to SQLite. |
| `POST` | `/snippets/upload-sticker` | Accepts multipart `file` image; analyzes with Gemini Vision, saves PNG to `static/stickers/`, embeds summary, and indexes in Pinecone & SQLite. |
| `POST` | `/snippets/search` | Accepts `{ "query": "..." }`; embeds query and returns top 3 Pinecone matches with scores and optional `image_url`. |
| `POST` | `/snippets/assistant-chat` | Accepts `{ "message": "..." }`; retrieves top 3 Pinecone matches as RAG context and generates a short spoken-style Gemini reply. |
| `GET` | `/snippets/recent` | Returns up to 50 recent entries from SQLite ordered by `created_at DESC`. |
| `DELETE` | `/snippets/{snippet_id}` | Deletes the snippet record matching `snippet_id` from SQLite. |

---

## Getting Started

### Prerequisites

- **Python 3.10+** (verified with Python 3.14 in the local environment)
- **Node.js 18+** & **npm**
- A **Google Gemini API key**
- A **Pinecone API key** (the backend automatically creates a 768-dimension cosine serverless index named `bambi-index` in AWS `us-east-1` if it does not exist)
- A Chromium-based browser (recommended for the Manifest V3 extension, `getDisplayMedia`, and Web Speech API support)

### 1. Backend Setup

1. Navigate to the `backend` directory and create/activate a virtual environment:
   ```powershell
   cd backend
   python -m venv bambienv
   .\bambienv\Scripts\Activate.ps1
   ```

2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   pip install google-genai pinecone python-multipart
   ```
   > **Note:** `snippets.py` and `gemini_service.py` import `google.genai`, `pinecone`, and FastAPI multipart file uploads (`python-multipart`), so ensure those three packages are installed alongside `requirements.txt`.

3. Create `backend/.env` with your API keys:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   PINECONE_API_KEY=your_pinecone_api_key_here
   ```

4. Start the FastAPI server from inside `backend/`:
   ```powershell
   uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```

### 2. Frontend Setup

1. Open a new terminal in `frontend/` and install Node dependencies:
   ```powershell
   cd frontend
   npm install
   ```

2. Ensure a 3D model exists at `frontend/public/cute_spooky_cat.glb` (note that `*.glb` files are excluded by `.gitignore`, so provide or keep your `.glb` asset in `frontend/public/` when cloning).

3. Start the Vite development server:
   ```powershell
   npm run dev
   ```
   Open the local URL printed by Vite (typically `http://localhost:5173`).

### 3. Chrome Extension Setup (*Bambi Memory Link*)

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `extension/` folder.
4. Ensure the backend is running on `http://127.0.0.1:8000`, highlight text on any webpage, right-click, and select **Send to Bambi**.

---

## Known Notes & Limitations

- **Hardcoded Local URLs:** `http://127.0.0.1:8000` is currently hardcoded in [App.jsx](frontend/src/App.jsx), [background.js](extension/background.js), and the sticker `image_url` builder in [snippets.py](backend/app/routes/snippets.py).
- **Delete Scope:** `DELETE /snippets/{snippet_id}` removes the record from SQLite (`bambi_local.db`), but does not currently remove the corresponding vector from Pinecone or the PNG file from `backend/static/stickers/`.
- **Stub Files:** `backend/app/services/music_service.py`, `extension/popup.js`, and `frontend/src/components/{Canvas,SearchBar,Sidebar}.jsx` are currently empty placeholders.
