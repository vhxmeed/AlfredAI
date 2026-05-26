# AlfredAI 🎩

> A sophisticated AI personal assistant running on n8n, accessible directly through Telegram. Inspired by Alfred Pennyworth — cultured, efficient, and with an unmistakable dry British wit.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![Telegram](https://img.shields.io/badge/Telegram-bot-blue)
![EdenAI](https://img.shields.io/badge/EdenAI-GPT--4o-green)
![Docker](https://img.shields.io/badge/Docker-ready-blue)

---

## What is AlfredAI?

AlfredAI is a self-hosted personal assistant workflow built on [n8n](https://n8n.io). It connects to your Telegram account and gives you a conversational AI that can:

-  Answer any question with personality and precision
-  Read and create events in Google Calendar
-  Read and send emails via Gmail
-  Search the web in real time via Tavily
-  Fetch weather forecasts via Open-Meteo
-  Remember your conversation history across sessions

Alfred doesn't just answer — he acts. Ask him to schedule a meeting, summarize your inbox, or check the weather, and he'll handle it without asking for permission.

---

## Stack

| Component | Role |
|-----------|------|
| [n8n](https://n8n.io) | Workflow automation engine |
| [EdenAI](https://edenai.run) | AI model provider (GPT-4o) |
| [Telegram Bot API](https://core.telegram.org/bots) | User interface |
| [Tavily](https://tavily.com) | Real-time web search |
| [Open-Meteo](https://open-meteo.com) | Weather API (no key required) |
| [Google Calendar API](https://developers.google.com/calendar) | Calendar management |
| [Gmail API](https://developers.google.com/gmail) | Email management |
| [Redis](https://redis.io) | Conversation memory |
| [Docker](https://docker.com) | Container orchestration |
| [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) | Secure public HTTPS endpoint |

---

## Prerequisites

- Docker Desktop installed
- A Telegram account + bot token (via [@BotFather](https://t.me/BotFather))
- An [EdenAI](https://edenai.run) account (free tier available)
- A [Tavily](https://tavily.com) API key (free tier available)
- A Google account (for Calendar + Gmail)
- [cloudflared](https://github.com/cloudflare/cloudflared/releases) installed locally

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/AlfredAI.git
cd AlfredAI
```

### 2. Create the Docker network

```bash
docker network create n8n-network
```

### 3. Launch Redis

```bash
docker run -d --name redis-n8n \
  --network n8n-network \
  -v redis_data:/data \
  redis:7 redis-server --appendonly yes
```

### 4. Start Cloudflare Tunnel

```bash
./cloudflared tunnel --url http://localhost:5678
```

Copy the generated URL (e.g. `https://xxxx.trycloudflare.com`).

### 5. Launch n8n

Replace `YOUR_CLOUDFLARE_URL` with the URL from step 4:

```bash
docker run -it --rm --name n8n \
  --network n8n-network \
  -e N8N_EDITOR_BASE_URL=https://YOUR_CLOUDFLARE_URL \
  -e WEBHOOK_URL=https://YOUR_CLOUDFLARE_URL \
  -e N8N_HOST=0.0.0.0 \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

### 6. Import the workflow

1. Open n8n at `http://localhost:5678`
2. Go to **Workflows** → **Import from file**
3. Select `AlfredAI.json`

### 7. Configure credentials

Inside n8n, set up the following credentials:

| Credential | Where to get it |
|------------|----------------|
| Telegram Bot Token | [@BotFather](https://t.me/BotFather) on Telegram |
| EdenAI API Key | [app.edenai.run](https://app.edenai.run) → API Keys |
| Tavily API Key | [app.tavily.com](https://app.tavily.com) |
| Google Calendar OAuth2 | Google Cloud Console → Enable Calendar API |
| Gmail OAuth2 | Google Cloud Console → Enable Gmail API |
| Redis | Host: `redis-n8n`, Port: `6379` |

### 8. Update the workflow

In the **Google Calendar** nodes, replace `YOUR_GOOGLE_CALENDAR_ID` with your Gmail address (e.g. `yourname@gmail.com`).

### 9. Activate and test

Toggle the workflow **ON** in n8n, then send a message to your Telegram bot:

```
Alfred, what's the weather like today?
Alfred, what's on my schedule tomorrow?
Alfred, summarize my last 5 emails
```

---

## Project Structure

```
AlfredAI/
├── AlfredAI.json       # n8n workflow (import this)
└── README.md           # This file
```

---

## Workflow Architecture

```
Telegram Trigger
      │
      ▼
Extract Message (chatId + userMessage)
      │
      ▼
AI Agent (Alfred)
 ├── Model: Eden AI (GPT-4o)
 ├── Memory: Redis Chat Memory
 └── Tools:
      ├── Tavily (web search)
      ├── Gmail Read
      ├── Gmail Send
      ├── Google Calendar Read
      ├── Google Calendar Create
      └── Weather (Open-Meteo)
      │
      ▼
Extract Response
      │
      ▼
Send Telegram Message
```

---

## Alfred's Personality

Alfred responds with the composure and wit of a seasoned British butler. He is direct, elegant, and occasionally allows himself a dry remark — never vulgar, always precise.

> *"Of course, Sir. Though I might point out that this question could have been raised before midnight."*

He adapts to the language you write in and addresses you as "Sir" or "Madam" throughout the conversation.

---

## Roadmap

- [ ] Persistent tunnel with custom domain
- [ ] Spotify integration
- [ ] Daily morning briefing (scheduled summary)
- [ ] Voice note transcription (Whisper)
- [ ] Microsoft Outlook support
- [ ] Smart appointment reminders

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## License

MIT
