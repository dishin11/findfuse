# 🔎 FindFuse

**An AI-powered Lost & Found platform that helps people recover lost belongings.**

FindFuse uses a multi-agent workflow to analyse item reports, discover potential matches across locations, verify ownership using private details, and coordinate a safer handover. The app is designed to run locally with **FastAPI, SQLite, and a lightweight browser interface**—without a separate database server or frontend build step.

## ✨ Key features

- **Lost and found reporting** with item descriptions, photos, date/time, and location.
- **AI-assisted item intake** that extracts useful attributes such as category, colour, brand, material, and distinctive marks.
- **Intelligent matching** that ranks potential matches using visual and text similarity, time plausibility, and geographic distance.
- **Private ownership verification** using details that only the real owner should know.
- **Owner–finder chat** with agent-assisted checks of hidden details.
- **Recovery coordination** with a suggested public pickup point, pickup window, and simulated notifications.
- **Agent activity timeline** so users can follow the work performed by the system.
- **Local fallback mode** so the core demo can run even when a Gemini API key is not configured.

## 🧠 How it works

1. **Report an item.** A person submits a lost or found item with a description and location.
2. **Analyse the report.** The Intake Agent extracts structured attributes from the report and image when AI is available.
3. **Find possible matches.** The Matching Agent compares opposite-type reports and ranks candidates.
4. **Verify the owner.** The Verification Agent asks questions based on private details or evaluates the owner–finder conversation.
5. **Arrange recovery.** Once ownership is verified, the Recovery Agent prepares a handover plan and simulated notifications.

### Agent workflow

| Agent | Responsibility |
|---|---|
| Intake | Extract item attributes from the report |
| Matching | Rank likely lost/found pairs and explain match scores |
| Verification | Ask hidden-detail questions and assess ownership |
| Verification chat | Evaluate details shared in the owner–finder conversation |
| Notification & Recovery | Prepare handover guidance and simulated notifications |

**Match confidence** combines visual similarity, description similarity, time, and distance. The README supplied with the project describes the weighting as 35% visual, 30% description, 15% time, and 20% distance. Matches below the configured confidence threshold are not shown.

## 🛠️ Tech stack

- **Backend:** Python, FastAPI
- **Database:** SQLite
- **AI integration:** Google Gemini (optional)
- **Frontend:** HTML, vanilla JavaScript, prebuilt Tailwind CSS
- **Maps:** Leaflet/OpenStreetMap when available, with a built-in schematic fallback

## 📁 Project structure

```text
findfuse/
├── app/
│   ├── __init__.py
│   ├── agents.py       # Agent workflows and local matching engines
│   ├── ai.py           # Gemini integration and safe fallback handling
│   ├── config.py       # Environment and application configuration
│   ├── db.py           # SQLite schema, helpers, and demo seed data
│   ├── main.py         # FastAPI application and API routes
│   └── prompts.py      # Agent prompts
├── static/
│   ├── index.html      # Browser application
│   └── tailwind.css    # Prebuilt styles
├── .env.example
├── .gitignore
├── requirements.txt
├── run.sh
└── README.md
```

## 🚀 Getting started

### 1. Clone the repository

```bash
git clone https://github.com/dishin11/findfuse.git
cd findfuse
```

### 2. Create a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the application

Copy the example environment file:

```bash
cp .env.example .env
```

Add your Gemini API key to `.env` if you want to enable Gemini-powered analysis. The application also supports a local fallback mode when no key is configured.

Common configuration options documented by the project:

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Optional key for Gemini AI calls |
| `GEMINI_MODEL` | Gemini model name |
| `FINDIT_DB` | SQLite database file location |
| `FINDIT_SEED` | Whether to seed demo records |
| `MIN_MATCH_CONFIDENCE` | Minimum match confidence to display |
| `AI_TIMEOUT_SECONDS` | AI request timeout |

Keep real credentials in your local `.env` file. **Never commit API keys, passwords, or other secrets.**

### 5. Start FindFuse

```bash
chmod +x run.sh
./run.sh
```

The project README also documents this direct alternative:

```bash
uvicorn app.main:app --reload --port 8000
```

Open **http://localhost:8000** in your browser. Interactive API documentation is available at **http://localhost:8000/docs**.

## 🎬 Demo walkthrough

The project includes seeded sample records and a demo workflow. A typical demonstration is:

1. Select **Run demo** in the application.
2. Follow the Agent Log or Timeline to see the workflow progress.
3. Use the demo verification answers or test the owner–finder chat.
4. Review the ownership verdict and match explanation.
5. Arrange the pickup and mark the item as returned.

The app can demonstrate its local fallback workflow without a Gemini key. Gemini enables the AI-powered vision and text calls when configured.

## 🗺️ Location and maps

The report flow includes a map picker for choosing or adjusting an item location. The project README describes support for searching a place, using the device location, and dragging a map pin. Map tiles are loaded through OpenStreetMap/Leaflet when network access is available; a built-in schematic map is provided as a fallback.

## 🔌 API overview

The FastAPI backend exposes endpoints for:

- Application configuration and item listing/creation
- Item details and rematching
- Match details and ownership verification
- Owner–finder messages and chat-based verification
- Recovery planning and return status
- Agent activity and simulated notifications
- Running the demo workflow

For the complete interactive endpoint list, run the app and visit **http://localhost:8000/docs**.

## 🔐 Security and current scope

FindFuse is a prototype/demo project. The supplied project documentation notes that authentication, real email or push delivery, and a dedicated image-storage service are not included. Finder-side private notes require appropriate access controls before production use.

- Do not commit your local `.env` file or API keys.
- Use a secure secret manager for deployed environments.
- Add authentication and authorization before exposing private item details or finder notes publicly.
- Treat simulated notifications and demo data as demonstration functionality, not live delivery.

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make and test your changes.
4. Commit: `git commit -m "Add: describe your change"`.
5. Push your branch and open a Pull Request with a clear summary.

## 📄 License

No license file is currently included. Unless a license is added, reuse and redistribution are not granted by an explicit open-source license.

---

Built as an AI-powered Lost & Found project.  
**Repository:** https://github.com/dishin11/findfuse
