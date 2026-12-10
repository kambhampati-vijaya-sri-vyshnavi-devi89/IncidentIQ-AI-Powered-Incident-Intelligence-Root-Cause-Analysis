<div align="center">

# 🚨 IncidentIQ
### AI-Powered Incident Intelligence & Root Cause Analysis

*Turn old incident tickets into instant answers. Ask a question, get the likely root cause and a fix.*

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-000000?style=for-the-badge&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_DB-FF6F00?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

**👩‍💻 Adapted and documented by [K Vijaya Sri Vyshnavi Devi](https://github.com/YOUR_USERNAME)**

*Based on the open-source project [ai-incident-analyzer](https://github.com/rd4r3/ai-incident-analyzer) by rd4r3 (MIT License)*

</div>

---

## 🎬 Demo Video

> 👇 **Watch IncidentIQ in action.**

<!--
HOW TO ADD YOUR VIDEO (pick ONE option, then delete the others):

OPTION 1 - Direct video (best, plays inside GitHub)
  1. On GitHub, open this README and click the pencil icon (Edit).
  2. Drag and drop your .mp4 file into the editor.
  3. GitHub uploads it and pastes a link like:
     https://github.com/user-attachments/assets/xxxxxxxx
  4. Keep that link on its own line, commit, and the video plays on the page.
  (Videos must be under 100 MB.)

OPTION 2 - Google Drive link
  Upload the video to Drive, set sharing to "Anyone with the link",
  and paste the link in the button below.
-->

### ▶️ Option 1: Direct video (paste the GitHub upload link on the line below)

https://github.com/user-attachments/assets/PASTE-YOUR-VIDEO-ID-HERE

### 🔗 Option 2: Google Drive link

[![Watch the demo](https://img.shields.io/badge/▶_Watch_Demo_Video-Google_Drive-EA4335?style=for-the-badge&logo=googledrive&logoColor=white)](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)

---

## 📖 What is IncidentIQ? (in simple words)

Imagine a company where systems sometimes break: a website goes down, a database stops answering, an app crashes. Every time this happens, the team writes an **incident report** that says what broke, why, and how it was fixed.

After a year, there are **thousands** of these reports. When a new problem appears, nobody has time to read them all.

**IncidentIQ is like a smart assistant that has read every old report.**

You describe a new problem in plain English, for example:

> *"The API is returning 500 errors and the logs say too many connections."*

IncidentIQ then:

1. 🔎 **Finds** the most similar old incidents.
2. 🧠 **Reads** them using an AI model.
3. 💡 **Tells you** the likely root cause, how it was fixed before, and how to prevent it next time.

Everything runs **on your own computer**. Your data never has to leave your machine.

---

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 🧠 | **Root Cause Analysis** | Explains why an incident probably happened, with evidence from past incidents |
| 📊 | **Pattern Detection** | Finds repeating problems, common themes, and trends |
| 🔍 | **Similar Incident Search** | Finds old incidents that mean the same thing, even when the words are different |
| 💡 | **Solution Suggestions** | Recommends fixes and preventive steps based on history |
| 🌐 | **Web Dashboard** | Easy Streamlit page where you type a question and read the answer |
| 🔌 | **REST API** | FastAPI backend with automatic docs at `/docs` |
| 🔒 | **Private by default** | Runs a local AI model with Ollama, no cloud needed |
| ☁️ | **Optional cloud AI** | Add a Mistral API key and it uses Mistral instead |
| 🐳 | **Docker ready** | One command starts everything |

---

## 🧩 How It Works

IncidentIQ uses a technique called **RAG** (Retrieval-Augmented Generation). That is a fancy name for a simple idea: *look things up first, then answer.*

```mermaid
flowchart LR
    A[👤 You type a problem] --> B[🌐 Streamlit Dashboard]
    B --> C[⚙️ FastAPI Backend]
    C --> D[🔢 Embedding model<br/>gte-small]
    D --> E[(🗄️ ChromaDB<br/>past incidents)]
    E -->|most similar incidents| C
    C --> F[🤖 LLM<br/>Ollama qwen2 or Mistral]
    F --> G[📝 Root cause + fix + prevention]
    G --> B
```

**In 5 easy steps:**

1. **Store**: Old incidents are turned into numbers (called *embeddings*) that capture their meaning, then saved in **ChromaDB**.
2. **Ask**: You describe a new problem.
3. **Search**: Your question is also turned into numbers, and ChromaDB finds the closest matches.
4. **Think**: Those matches plus your question are sent to the AI model (LLM).
5. **Answer**: The AI writes a clear root cause analysis or pattern report.

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| 🎨 Frontend | **Streamlit** | Quick, simple dashboard in pure Python |
| ⚙️ Backend | **FastAPI** + Uvicorn | Fast API with free interactive docs |
| 🔗 AI Framework | **LangChain** | Connects the search and the AI model |
| 🤖 Local LLM | **Ollama** (`qwen2:1.5b-instruct-q4_K_M`) | Small model that runs on a normal laptop CPU |
| ☁️ Cloud LLM (optional) | **Mistral API** | Higher quality answers when a key is set |
| 🔢 Embeddings | **thenlper/gte-small** (Hugging Face) | Turns text into searchable meaning |
| 🗄️ Vector DB | **ChromaDB** | Stores and searches incidents by meaning |
| 🐳 Deployment | **Docker + Docker Compose** | Same setup on every machine |

---

## 📁 Project Structure

```
IncidentIQ/
├── 📂 backend/
│   ├── dockerfile            # Backend image (Python 3.11, curl, sqlite3)
│   ├── requirements.txt      # Backend libraries
│   └── app/
│       ├── main.py           # FastAPI app and routes
│       ├── pipeline.py       # RAG pipeline: embeddings, Chroma, LLM, prompts
│       └── mistral_chat.py   # Mistral API wrapper
│
├── 📂 frontend/
│   ├── dockerfile            # Frontend image
│   ├── requirements.txt      # Frontend libraries
│   └── app/
│       └── frontend.py       # Streamlit dashboard
│
├── 📂 chroma_data/           # Your saved incidents (created by you, not uploaded)
├── 🐳 docker-compose.yml     # Starts backend + frontend together
└── 📘 README.md
```

---

## 💻 Run It on Your Computer (Windows)

### ✅ What you need first

| Tool | Check it works |
|---|---|
| **Git** | `git --version` |
| **Docker Desktop** (running) | `docker --version` and `docker compose version` |
| **Ollama** | `ollama --version` |
| **Free disk space** | About **10 GB** |
| **RAM** | **8 GB or more** (16 GB is comfortable) |

> 💡 Open **Docker Desktop** and wait for **"Engine running"** before using any `docker` command.

### 🚀 Step 1: Download the project

```bash
cd %USERPROFILE%\Documents
git clone https://github.com/YOUR_USERNAME/IncidentIQ.git
cd IncidentIQ
mkdir chroma_data
```

### 🤖 Step 2: Get the AI model

```bash
ollama pull qwen2:1.5b-instruct-q4_K_M
ollama list
curl http://localhost:11434
```

The last command should print **`Ollama is running`**.

### 🏗️ Step 3: Build the Docker images (first time only)

```bash
docker compose build
```

⏳ This takes about **8 to 10 minutes** because it downloads PyTorch and other big libraries.

### ▶️ Step 4: Start the app

```bash
docker compose up -d
docker compose ps
```

Wait **1 to 2 minutes** until the backend shows **`healthy`**.

### 🌐 Step 5: Open it

| What | Link |
|---|---|
| 🎨 **Dashboard** | http://localhost:8501 |
| 📚 **API docs** | http://localhost:8000/docs |
| ❤️ **Health check** | http://localhost:8000/health |

### ⏹️ Stop the app

```bash
docker compose down
```

### 🔁 Every time you come back

You do **not** need to build again. Start Docker Desktop and Ollama, then:

```bash
cd %USERPROFILE%\Documents\IncidentIQ
docker compose up -d
```

> Only run `docker compose build` again if you change a Dockerfile or `requirements.txt`.

---

## 🧪 Try It: Sample Incidents

Paste one of these into the dashboard under **Root Cause Analysis**:

**🗄️ Database**
```
Production API returned 500 errors for 20 minutes. Logs show "too many connections" from PostgreSQL. A new batch job was deployed just before the errors started.
```

**🧠 Memory**
```
The checkout service pods keep restarting with OOMKilled status every few hours. Memory usage climbs steadily until the pod is killed. Started after the last release.
```

**🌍 Network / DNS**
```
Users in the EU region could not log in for 15 minutes. Auth service logs show "dial tcp: lookup db.internal: no such host". Other regions were not affected.
```

**💾 Disk**
```
Server stopped writing logs and the application crashed with "No space left on device". Disk usage on /var was at 100%. Log rotation was not configured.
```

> ⏱️ The AI runs on your CPU, so an answer can take **30 to 120 seconds**. Please wait before assuming it is stuck.
>
> 📥 The dashboard shows demo data until you add incidents. Add some from the API docs page (`/docs`) so "similar incidents" has history to learn from.

---

## 🔌 API Endpoints

Open **http://localhost:8000/docs** to try every route in your browser.

| Endpoint | Method | Description |
|---|---|---|
| `/api/incidents` | POST | Add a new incident |
| `/api/incidents/batch` | POST | Add many incidents at once |
| `/api/analyze/root-cause` | POST | Root cause analysis |
| `/api/analyze/patterns` | POST | Pattern analysis |
| `/api/search` | GET | Search for similar incidents |
| `/health` and `/api/health` | GET | Health check |

**Example: add an incident**

```bash
curl -X POST "http://localhost:8000/api/incidents" ^
  -H "Content-Type: application/json" ^
  -d "{\"incident_id\":\"INC-001\",\"category\":\"Database\",\"severity\":\"High\",\"description\":\"Connection pool exhausted causing API timeouts\",\"root_cause\":\"Pool size too low for peak load\",\"resolution\":\"Increased pool size from 50 to 200\"}"
```

> 📝 The exact fields can change as the code changes. The `/docs` page always shows the current format.

---

## ⚙️ Configuration

Settings live in `docker-compose.yml` under the backend service:

| Variable | Default | Meaning |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://host.docker.internal:11434` | Where the container finds Ollama on your PC |
| `LLM_MODEL` | `qwen2:1.5b-instruct-q4_K_M` | Which local model to use |
| `CHROMA_DB_PATH` | `/app/chroma_data` | Where incidents are stored |
| `MISTRAL_API_KEY` | *(empty)* | If set, Mistral is used instead of Ollama |
| `LOG_LEVEL` | `DEBUG` | How much detail the logs show |

### ☁️ Want better answers with Mistral?

Create a file named `.env` next to `docker-compose.yml`:

```
MISTRAL_API_KEY=your_key_here
```

Then restart with `docker compose up -d`. Never upload `.env` to GitHub.

---

## 🩺 Troubleshooting

| 😟 Problem | ✅ Fix |
|---|---|
| `docker ps` shows a pipe error | Docker Desktop is not running. Start it and wait for "Engine running" |
| Backend cannot reach Ollama | Set the Windows variable `OLLAMA_HOST=0.0.0.0`, quit Ollama from the tray, and start it again |
| Hugging Face SSL error at startup | Run `docker compose restart backend`. If it keeps failing, try another network or a phone hotspot for the first download |
| `MISTRAL_API_KEY is not set` warning | Safe to ignore. The local model is used |
| Out of disk space | `docker builder prune -f` and `docker image prune -f` |
| Answer takes very long | Normal on CPU. A smaller prompt or fewer "similar incidents" is faster |
| Need more detail | `docker compose logs backend --tail 50` |

---

## 🔮 Future Ideas

- 📥 Upload incidents from CSV or Excel files
- 📈 Charts for MTTR and severity trends
- 🔔 Alerts when a new incident looks like an old one
- 🧠 Larger local models for better answers (for example `qwen2.5:3b`)
- 🔐 Login and roles for teams

---

## 🛠️ My Contributions

This project started from the open-source [ai-incident-analyzer](https://github.com/rd4r3/ai-incident-analyzer). Here is what **K Vijaya Sri Vyshnavi Devi** added and changed:

| ✅ Change | Why it matters |
|---|---|
| 🪟 Set up and tested the full project on **Windows** with Docker Desktop | Original steps were written for Linux and Mac |
| 🤖 Configured a small local model, **`qwen2:1.5b-instruct-q4_K_M`**, with Ollama | Runs on a normal laptop CPU with no paid API |
| 🩺 Added **`curl`** to the backend Docker image | The Docker health check needs it, and the frontend waits for the backend to be healthy |
| 📂 Fixed the **ChromaDB volume path** in `docker-compose.yml` for Windows | `${PWD}` does not work in Windows `cmd` |
| 🧹 Removed an unused volume block with Linux-only bind options | Avoids errors on Windows |
| 🧪 Wrote **sample test incidents** and a full test guide | Makes it easy to try the app on day one |
| 📘 Rewrote the **README** in simple words, with a flow diagram and a demo video section | Anyone can understand and run the project |
| 🎬 Recorded a **demo video** of the working app | Shows the project end to end |

---

## 🙏 Credits

- 🌱 **Original project:** [ai-incident-analyzer](https://github.com/rd4r3/ai-incident-analyzer) by **rd4r3**. Thank you for sharing it as open source.
- 👩‍💻 **Adapted, tested, and documented as IncidentIQ by:** **K Vijaya Sri Vyshnavi Devi**
- 🧰 Built with FastAPI, Streamlit, LangChain, Ollama, ChromaDB, and Hugging Face.

---

## 📄 License

This project is released under the **MIT License**.

```
MIT License

Copyright (c) rd4r3 (original project)
Copyright (c) 2026 K Vijaya Sri Vyshnavi Devi (modifications and documentation)
```

The full MIT license text must be kept with the project. Add a file named `LICENSE` in the repository root containing the standard text from https://choosealicense.com/licenses/mit/ with the two copyright lines above. If the original repository already has a `LICENSE` file, keep it and add your own copyright line under the original one.

---

<div align="center">

**⭐ If you like IncidentIQ, give it a star on GitHub! ⭐**

Adapted with ❤️ by **K Vijaya Sri Vyshnavi Devi**  
Original project by [rd4r3](https://github.com/rd4r3/ai-incident-analyzer)

</div>

> ⚠️ **Note:** IncidentIQ is a demonstration system. Always review AI-generated recommendations with a domain expert before using them in production.

