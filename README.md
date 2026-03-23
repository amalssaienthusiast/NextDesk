# NexDesk - AI-First IT Helpdesk

An intelligent IT helpdesk system with AI-powered ticket deflection, smart routing, and real-time updates.

## Features

- **AI Chat Deflection**: RAG-powered answers from knowledge base (Groq LLaMA 3.3 70B)
- **Advanced RAG (Phase 2)**: HyDE query expansion, hybrid search, cross-encoder reranking
- **Voice Support**: Transcription via Groq Whisper + voice-to-ticket/voice-to-chat
- **Smart Ticket Classification**: Auto-categorize and prioritize tickets
- **Agent Routing**: Multiple strategies (round-robin, specialization, load-balanced, smart)
- **Real-time Updates**: WebSocket-based live notifications
- **Screenshot Analysis**: OCR-powered error extraction (optional AWS Textract)

## Quick Start with Docker

### Prerequisites

- Docker & Docker Compose
- Groq API key (free at [console.groq.com](https://console.groq.com))
- (Optional) Gemini API key for fallback

### 1. Clone and Configure

```bash
git clone <your-repo-url>
cd NextDesk

# Copy environment template
cp .env.example .env

# Edit .env and add your API keys
nano .env  # or use your preferred editor
```

**Required in `.env`:**
```
GROQ_API_KEY=your_groq_api_key_here
```

### 2. Start Services

```bash
# Build and start all services
docker-compose up --build

# Or run in background
docker-compose up --build -d
```

This starts:
- **Backend API**: http://localhost:8000
- **PostgreSQL**: localhost:5432
- **Redis**: localhost:6379

### 3. Seed Demo Data

```bash
# Wait for services to be healthy, then seed
docker-compose exec backend python database/seed.py
```

### 4. Explore

- **API Docs**: http://localhost:8000/docs
- **Health Check**: http://localhost:8000/health

## API Endpoints

### Chat (AI Deflection)
```
POST /api/chat/
{
  "message": "How do I reset my password?",
  "session_id": "optional-session-id"
}
```

### Tickets
```
GET  /api/tickets/           # List tickets
POST /api/tickets/           # Create ticket (auto-classified)
GET  /api/tickets/{id}       # Get ticket
PUT  /api/tickets/{id}       # Update ticket
```

### Agents
```
GET  /api/agents/            # List agents
POST /api/agents/            # Create agent
GET  /api/agents/{id}/workload  # Agent workload stats
POST /api/agents/{id}/assign/{ticket_id}  # Assign ticket
```

### Analytics
```
GET /api/analytics/dashboard  # Dashboard metrics
GET /api/analytics/trends     # Ticket trends
```

### WebSocket
```
WS /ws?channels=tickets,chat,agents
```

### Voice (Transcription + AI)
```bash
# Transcribe audio file
POST /api/voice/transcribe
Content-Type: multipart/form-data
- audio: <audio file>
- language: "en" (optional)

# Voice chat (transcribe + RAG response)
POST /api/voice/chat
Content-Type: multipart/form-data
- audio: <audio file>
- session_id: "optional-session-id"

# Create ticket from voice
POST /api/voice/ticket
Content-Type: multipart/form-data
- audio: <audio file>
- user_id: "voice_user"

# Transcribe base64 audio
POST /api/voice/base64/transcribe
Content-Type: application/x-www-form-urlencoded
- audio_base64: <base64 encoded audio>
- filename: "audio.wav"
```
Supported formats: wav, mp3, mp4, m4a, webm, ogg, flac (max 25MB)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend                              │
│                    (Next.js - TBD)                          │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    FastAPI Backend                           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│   Chat API   │  Tickets API │  Agents API  │  WebSocket     │
├──────────────┴──────────────┴──────────────┴────────────────┤
│                      AI Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  RAG System  │  │  Classifier  │  │   Routing    │       │
│  │  (ChromaDB)  │  │  (Groq LLM)  │  │   Engine     │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
├─────────────────────────────────────────────────────────────┤
│                    Data Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  PostgreSQL  │  │    Redis     │  │   ChromaDB   │       │
│  │  (Tickets)   │  │  (Cache/Q)   │  │  (Vectors)   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

## Development

### Local Development (without Docker)

```bash
cd nexdesk-backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Install dependencies
pip install -r requirements.txt

# Set environment variables
cp ../.env.example .env
# Edit .env with your values

# Run server
uvicorn main:app --reload
```

### Useful Commands

```bash
# View logs
docker-compose logs -f backend

# Restart backend only
docker-compose restart backend

# Stop all services
docker-compose down

# Stop and remove volumes (full reset)
docker-compose down -v

# Access PostgreSQL
docker-compose exec postgres psql -U nexdesk

# Access Redis CLI
docker-compose exec redis redis-cli
```

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `GROQ_API_KEY` | Groq API key (required) | - |
| `GEMINI_API_KEY` | Google Gemini fallback | - |
| `POSTGRES_USER` | Database user | nexdesk |
| `POSTGRES_PASSWORD` | Database password | nexdesk_secret |
| `POSTGRES_DB` | Database name | nexdesk |
| `REDIS_URL` | Redis connection URL | redis://redis:6379/0 |
| `SECRET_KEY` | JWT secret key | (change in prod!) |
| `USE_AWS` | Enable AWS services | false |
| `USE_ADVANCED_RAG` | Enable LangGraph + HyDE + reranking | true |
| `DEFLECT_THRESHOLD` | AI confidence threshold (0-1) | 0.72 |

## AI Configuration

- **Deflection Threshold**: 0.72 (configurable in `ai/rag.py`)
  - Above threshold: AI answers from knowledge base
  - Below threshold: Creates a ticket for human agent

- **LLM Priority**:
  1. Groq (llama-3.3-70b-versatile) - Primary
  2. Google Gemini Flash - Fallback
  3. AWS Bedrock Claude - Optional upgrade

## Troubleshooting

### Backend won't start
```bash
# Check logs
docker-compose logs backend

# Common issues:
# - Missing API keys in .env
# - Port 8000 already in use
# - Redis/Postgres not healthy yet (wait and retry)
```

### Redis connection issues
```bash
# Redis runs without auth by default
# Check if Redis is healthy
docker-compose exec redis redis-cli ping
```

### Database issues
```bash
# Reset database
docker-compose down -v
docker-compose up --build
```

## License

MIT
