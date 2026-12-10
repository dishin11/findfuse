# FindFuse

**FindFuse** is an AI-powered discovery and research application built around a modular Python backend and a browser-based interface. The project separates agent workflows, AI integration, configuration, data storage, and prompt definitions so each part can be developed and maintained independently.

> This repository contains the application source, static frontend assets, and setup files.

## Project structure

```text
findfuse/
├── app/
│   ├── agents.py       # Agent workflows and orchestration
│   ├── ai.py           # AI service integration
│   ├── config.py       # Application configuration
│   ├── db.py           # Database operations
│   ├── main.py         # Application entry point and routes
│   └── prompts.py      # Prompt templates and instructions
├── static/
│   ├── index.html      # Browser interface
│   └── tailwind.css    # Frontend styles
├── .env.example        # Example environment configuration
├── .gitignore
├── requirements.txt    # Python dependencies
└── run.sh              # Startup helper
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/dishin11/findfuse.git
cd findfuse
```

### 2. Create and activate a virtual environment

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

### 4. Configure environment variables

Create your local environment file from the example:

```bash
cp .env.example .env
```

Open `.env` and fill in the configuration values required by your environment. Keep real API keys, passwords, and other secrets private. **Never commit your populated `.env` file.**

### 5. Run the application

```bash
chmod +x run.sh
./run.sh
```

If the startup script reports an error, check that your virtual environment is active, dependencies are installed, and the required values in `.env` are configured.

## Application design

FindFuse is organized into focused modules:

- **Agent workflows** — agent-related logic is kept in `app/agents.py`.
- **AI integration** — AI provider and model interaction is isolated in `app/ai.py`.
- **Prompt management** — prompt templates are maintained in `app/prompts.py`.
- **Data layer** — database-related operations are grouped in `app/db.py`.
- **Web application** — application startup and route handling are in `app/main.py`.
- **User interface** — the static browser interface and styles are in `static/`.

This modular structure makes it easier to understand the codebase, test individual components, and extend the application.

## Configuration and security

- Use `.env.example` as the template for local configuration.
- Store credentials and API keys only in your local `.env` file or a secure deployment secret manager.
- Do not commit private keys, tokens, passwords, database files, or personal data.
- Review configuration and external-service requirements before deploying publicly.

## Development

A typical local development workflow:

1. Create and activate the virtual environment.
2. Install the packages from `requirements.txt`.
3. Configure the local `.env` file.
4. Run the application using `./run.sh`.
5. Make changes in the relevant module under `app/` or assets under `static/`.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-change`.
3. Make focused changes and test them locally.
4. Commit your work: `git commit -m "Add: describe your change"`.
5. Push the branch and open a Pull Request.

Please include a clear description of the problem, the changes made, and any relevant screenshots or test notes for UI changes.

## License

No license has been specified yet. Unless a license is added to this repository, the source is provided without an explicit open-source license; contact the repository owner before redistributing or reusing it.

---

**Repository:** [github.com/dishin11/findfuse](https://github.com/dishin11/findfuse)
