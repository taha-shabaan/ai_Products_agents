# Generative AI Engineer: LangChain, AI Agents & 12 Projects

> A comprehensive hands-on course building AI agents and full-stack AI products using LangChain, LangGraph, Flask, and modern AI tooling.

## 📋 Overview

This repository contains the **Generative AI Engineer** course by Taha Shabban. Each branch represents a completed section of the course, with `main` containing the complete curriculum. The course progresses from environment setup through building production-ready AI agents, memory systems, and full-stack chat applications.

## 🛠️ Prerequisites

- Python 3.10+
- Node.js 18+ (for frontend)
- Supabase account (for database & auth)
- OpenAI/API keys for LLM providers
- Poetry or pip for Python dependency management

## 🚀 Quick Start

### Python Backend

```bash
# Clone and enter the repo
git clone https://github.com/taha-shabaan/generative-ai-engineer-course.git
cd generative-ai-engineer-course

# Install Python dependencies
cd backend
poetry install  # or: pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys and Supabase credentials

# Run the development server
python manage.py runserver
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## 🌿 Course Branches & Topics

| # | Folder | Topic |
|---|--------|-------|
| 01 | `01-setup` | Environment setup |
| 02 | `02-ai-agent-langchain` | Build AI agents in Python with LangChain |
| 03 | `03-build_weather_ai_agent` | Weather AI agent with LangGraph and OpenWeather integration |
| 04 | `04-agent-memory-sqlite-postgres` | Agent memory: conversations in SQLite & PostgreSQL |
| 05 | `05-flask-chat-app` | Flask web apps with chat history and user location |
| ... | `main` | Complete course with all sections |

## 📁 Project Structure

```
.
├── backend/          # Django + Django REST Framework backend
│   ├── agents/       # AI agent implementations
│   ├── blog/         # Blog system
│   ├── comments/     # Comment system
│   ├── config/       # Configuration settings
│   └── manage.py     # Django management script
├── frontend/         # React + Vite frontend
│   ├── src/          # Source code
│   └── package.json  # Frontend dependencies
├── docs/             # Architecture documents and ADRs
├── GLOSSARY.md       # Key term definitions
├── AGENTS.md         # Agent skills and triage vocabulary
└── README.md         # This file
```

## 🔐 Environment Variables

Create a `.env` file in the `backend/` directory based on `.env.example`:

```env
# LLM Providers
OPENAI_API_KEY=your_key_here
ANTHROPIC_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here

# Supabase
SUPABASE_URL=your_project_url
SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Application
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

## 🛠️ Development Scripts

### Backend (`backend/`)

| Command | Description |
|---------|-------------|
| `poetry install` | Install dependencies |
| `python manage.py migrate` | Run database migrations |
| `python manage.py createsuperuser` | Create admin user |
| `python manage.py runserver` | Start development server |

### Frontend (`frontend/`)

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build for production |
| `npm run lint` | Run ESLint |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please follow the existing code style, add appropriate tests, and update documentation as needed.

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Course materials and curriculum design
- LangChain and LangGraph communities
- All contributors and participants