# Universal AI Content Automation System

> Telegram → Claude (OpenClaw) → n8n → AI Generators → Social Media

A fully automated, AI-driven content creation pipeline for influencers. Send a message on Telegram, and the system researches trends, generates images/videos using AI, and publishes to your social channels — automatically.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Quick Start](#quick-start)
- [Prerequisites & API Keys](#prerequisites--api-keys)
- [Project Structure](#project-structure)
- [Top 20 Workflows](#top-20-workflows)
- [How to Use](#how-to-use)
- [Telegram Commands Reference](#telegram-commands-reference)
- [Environment Variables](#environment-variables)
- [Workflow Import Guide](#workflow-import-guide)
- [The OpenClaw Brain (Claude Agent)](#the-openclaw-brain-claude-agent)
- [Roadmap](#roadmap)

---

## Architecture Overview

```
You (Telegram Message)
        │
        ▼
  Claude AI (OpenClaw)
  ┌─────────────────────────────────┐
  │  • Parses your intent           │
  │  • Asks clarifying questions    │
  │  • Returns structured JSON      │
  └───────────────┬─────────────────┘
                  │
                  ▼
            n8n Automation
  ┌─────────────────────────────────┐
  │  Routes to correct pipeline     │
  │  Orchestrates API calls         │
  │  Handles approvals & retries    │
  └──────┬──────────────┬───────────┘
         │              │
    AI Generators    Research APIs
    ┌──────────┐    ┌──────────────┐
    │HiggsField│    │YouTube API   │
    │NanoBanana│    │TikTok API    │
    │Seedance  │    │Google Trends │
    │Runway ML │    │Reddit API    │
    │DALL-E    │    └──────────────┘
    │ElevenLabs│
    └──────────┘
         │
         ▼
   Output Platforms
   ┌─────────────────────┐
   │ Instagram (Reels)   │
   │ YouTube (Shorts)    │
   │ TikTok              │
   │ Twitter/X           │
   │ LinkedIn            │
   └─────────────────────┘
```

---

## Quick Start

### 1. Clone this repo
```bash
git clone https://github.com/YOUR_USERNAME/universal-ai-content-automation.git
cd universal-ai-content-automation
```

### 2. Start n8n with Docker
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

### 3. Import workflows
- Open n8n at `http://localhost:5678`
- Go to **Workflows → Import from File**
- Import any `.json` file from the `n8n-exports/` folder

### 4. Set up your credentials in n8n
- Telegram Bot Token
- Claude API Key (Anthropic)
- OpenAI API Key
- All platform API keys (see [Prerequisites](#prerequisites--api-keys))

### 5. Set environment variables
```bash
cp .env.example .env
# Fill in your API keys in .env
```

### 6. Activate workflows and start your Telegram bot

Send your first message:
```
/start
```

---

## Prerequisites & API Keys

| Service | Purpose | Get it at |
|---------|---------|-----------|
| Telegram Bot | Input channel | @BotFather on Telegram |
| Anthropic (Claude) | AI brain (OpenClaw) | console.anthropic.com |
| OpenAI | Fallback AI / DALL-E | platform.openai.com |
| HiggsField | AI image generation | higgsfield.ai |
| NanoBanana | AI image generation | nanobanana.com |
| Seedance | AI video generation | seedance.ai |
| Runway ML | AI video generation | runwayml.com |
| ElevenLabs | AI voiceover | elevenlabs.io |
| YouTube Data API v3 | Trend research + upload | console.cloud.google.com |
| Meta Graph API | Instagram posting | developers.facebook.com |
| TikTok API | TikTok posting | developers.tiktok.com |
| AWS S3 / Cloudflare R2 | Media storage | aws.amazon.com / cloudflare.com |
| Google Trends | Trend research | (via SerpAPI or Pytrends) |

---

## Project Structure

```
universal-ai-content-automation/
│
├── README.md                          # This file
│
├── workflows/                         # Workflow documentation (all 20)
│   ├── 01-viral-video-tracker.md
│   ├── 02-video-recreation-pipeline.md
│   ├── 03-instagram-carousel-generator.md
│   ├── 04-youtube-shorts-producer.md
│   ├── 05-brand-image-generator.md
│   ├── 06-caption-hashtag-generator.md
│   ├── 07-cross-platform-repurposer.md
│   ├── 08-ai-voiceover-video-creator.md
│   ├── 09-tiktok-trend-pipeline.md
│   ├── 10-content-calendar-planner.md
│   ├── 11-competitor-analysis-tracker.md
│   ├── 12-ai-fashion-shoot-generator.md
│   ├── 13-podcast-clip-extractor.md
│   ├── 14-news-to-content-pipeline.md
│   ├── 15-ai-story-generator.md
│   ├── 16-product-review-video-generator.md
│   ├── 17-quote-card-generator.md
│   ├── 18-behind-the-scenes-creator.md
│   ├── 19-collaboration-finder.md
│   └── 20-analytics-reporter.md
│
├── prompts/                           # Claude system prompts
│   ├── openclaw-master-brain.md       # Main intent parser
│   ├── viral-research-prompt.md
│   ├── image-generation-prompt.md
│   ├── video-recreation-prompt.md
│   ├── caption-generator-prompt.md
│   └── content-calendar-prompt.md
│
├── n8n-exports/                       # Ready-to-import n8n workflow JSONs
│   ├── 01-telegram-router.json
│   ├── 02-viral-research.json
│   ├── 03-image-pipeline.json
│   ├── 04-video-pipeline.json
│   ├── 05-approval-gate.json
│   └── 06-social-poster.json
│
├── docs/                              # Extended documentation
│   ├── setup-guide.md
│   ├── api-configuration.md
│   ├── photo-library-guide.md
│   └── troubleshooting.md
│
└── .env.example                       # Environment variable template
```

---

## Top 20 Workflows

| # | Workflow | Trigger | Output |
|---|----------|---------|--------|
| 1 | **Daily Viral Video Tracker** | Schedule / Telegram | Telegram digest |
| 2 | **AI Video Recreation Pipeline** | Telegram + your photos | YouTube / TikTok / Instagram |
| 3 | **Instagram Carousel Generator** | Telegram topic | Instagram carousel post |
| 4 | **YouTube Shorts Auto-Producer** | Telegram / Schedule | YouTube Shorts |
| 5 | **Personal Brand Image Generator** | Telegram prompt | Images via Telegram / Posted |
| 6 | **Caption & Hashtag AI Generator** | Telegram image/topic | Captions sent via Telegram |
| 7 | **Cross-Platform Content Repurposer** | Telegram URL/content | All platforms simultaneously |
| 8 | **AI Voiceover Video Creator** | Telegram script/topic | Video with voiceover |
| 9 | **TikTok Trend-to-Post Pipeline** | Schedule / Telegram | TikTok post |
| 10 | **Weekly Content Calendar Planner** | Schedule (Sunday) | Telegram + Google Sheets |
| 11 | **Competitor Analysis Tracker** | Schedule / Telegram | Telegram report |
| 12 | **AI Fashion Shoot Generator** | Telegram + your photo | Studio-quality photos |
| 13 | **Podcast Clip Extractor** | Telegram podcast URL | Reels / Shorts clips |
| 14 | **News-to-Content Pipeline** | Schedule / Telegram | Niche-relevant post |
| 15 | **AI Story Generator** | Telegram topic | Instagram / TikTok Stories |
| 16 | **Product Review Video Generator** | Telegram product info | Review video |
| 17 | **Quote Card Generator** | Telegram quote/topic | Branded visual cards |
| 18 | **Behind-the-Scenes Content Creator** | Telegram raw photos | BTS Reel / Story |
| 19 | **Collaboration Finder & Outreach** | Telegram niche/keyword | DM drafts + list |
| 20 | **Performance Analytics Reporter** | Schedule (weekly) | Telegram analytics report |

> Full documentation for each workflow is in the `workflows/` folder.

---

## How to Use

### Basic Flow

1. **Open Telegram** and message your bot
2. **Type your request** in plain English — examples:
   - `"Find me the top 5 viral fitness videos today"`
   - `"Create an Instagram carousel about morning routines, luxury style"`
   - `"Recreate this video [URL] but with my photos and different background"`
   - `"Generate 10 image ideas for my travel niche"`
3. **OpenClaw (Claude) responds** — it may ask you 1-2 clarifying questions
4. **The pipeline runs** — n8n orchestrates all the API calls
5. **You get a preview** on Telegram with an approval prompt
6. **Reply "yes"** to post, "no" to discard, or "edit: [your changes]" to revise

### Telegram Commands

```
/start          — Initialize the bot and get welcome message
/help           — List all available commands
/viral          — Run viral video tracker now
/calendar       — Generate this week's content calendar
/image [prompt] — Generate branded images immediately
/status         — Check status of active pipelines
/analytics      — Get your latest performance report
/stop           — Stop current running pipeline
```

---

## Telegram Commands Reference

| Command | Parameters | Example |
|---------|-----------|---------|
| `/viral` | `[niche] [count]` | `/viral fitness 5` |
| `/image` | `[prompt] [style]` | `/image me in Paris luxury` |
| `/video` | `[reference URL] [style]` | `/video https://... cinematic` |
| `/carousel` | `[topic] [slides]` | `/carousel morning routine 7` |
| `/shorts` | `[topic] [duration]` | `/shorts workout tips 60s` |
| `/story` | `[topic] [platform]` | `/story travel tips instagram` |
| `/quote` | `[quote or topic]` | `/quote success mindset` |
| `/repurpose` | `[URL or content]` | `/repurpose https://...` |
| `/calendar` | `[week] [niche]` | `/calendar next fitness` |
| `/analytics` | `[platform] [period]` | `/analytics instagram 7d` |

---

## Environment Variables

Copy `.env.example` to `.env` and fill in:

```env
# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_personal_chat_id

# AI Providers
ANTHROPIC_API_KEY=your_claude_api_key
OPENAI_API_KEY=your_openai_api_key

# Image Generation
HIGGSFIELD_API_KEY=your_higgsfield_key
NANOBANANA_API_KEY=your_nanobanana_key

# Video Generation
SEEDANCE_API_KEY=your_seedance_key
RUNWAY_API_KEY=your_runway_key

# Voice
ELEVENLABS_API_KEY=your_elevenlabs_key

# Social Platforms
META_ACCESS_TOKEN=your_meta_token
META_INSTAGRAM_ACCOUNT_ID=your_ig_account_id
YOUTUBE_CLIENT_ID=your_youtube_client_id
YOUTUBE_CLIENT_SECRET=your_youtube_client_secret
TIKTOK_CLIENT_KEY=your_tiktok_client_key
TIKTOK_CLIENT_SECRET=your_tiktok_client_secret

# Research APIs
SERPAPI_KEY=your_serpapi_key
YOUTUBE_DATA_API_KEY=your_youtube_data_api_key

# Storage
AWS_S3_BUCKET=your_bucket_name
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_REGION=us-east-1

# n8n
N8N_HOST=localhost
N8N_PORT=5678
```

---

## Workflow Import Guide

1. Open n8n at `http://localhost:5678`
2. Click **"Workflows"** in the sidebar
3. Click **"+ New"** → **"Import from File"**
4. Select any `.json` from `n8n-exports/`
5. Click **"Save"** then toggle **"Active"**

> Import workflows in order (01 → 06) as later workflows depend on earlier ones.

---

## The OpenClaw Brain (Claude Agent)

OpenClaw is the Claude AI agent that sits at the center of everything. It:

- Reads your raw Telegram message
- Identifies your intent (research / image / video / schedule / analytics)
- Extracts all necessary parameters
- Asks clarifying questions when needed
- Returns a structured JSON object that n8n uses to route and execute

The master system prompt is in `prompts/openclaw-master-brain.md`.

**Example input:**
```
"I want the top 5 viral videos about fitness today and recreate the best one with my photos"
```

**OpenClaw JSON output:**
```json
{
  "intent": "FULL_PIPELINE",
  "sub_intents": ["VIRAL_RESEARCH", "VIDEO_RECREATION"],
  "parameters": {
    "niche": "fitness",
    "count": 5,
    "source": ["youtube", "tiktok"],
    "recreation": true,
    "use_user_photos": true,
    "output_platforms": ["instagram", "youtube"]
  },
  "clarifications_needed": [],
  "ready_to_execute": true
}
```

---

## Roadmap

- [x] System architecture design
- [x] Top 20 workflow documentation
- [x] OpenClaw prompt engineering
- [x] n8n workflow exports
- [ ] HiggsField API integration
- [ ] NanoBanana API integration
- [ ] Seedance video pipeline
- [ ] Instagram auto-poster
- [ ] YouTube auto-uploader
- [ ] Face consistency across image providers
- [ ] Memory system (Claude remembers your preferences)
- [ ] Analytics dashboard
- [ ] Multi-language support

---

## Contributing

Pull requests welcome. Open an issue first for major changes.

---

## License

MIT
