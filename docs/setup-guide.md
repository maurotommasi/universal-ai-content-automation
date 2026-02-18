# Full Setup Guide

Step-by-step instructions to get the entire system running from scratch.

---

## Step 1 — Install n8n (Docker)

```bash
docker run -d \
  --name n8n \
  --restart unless-stopped \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=changeme \
  n8nio/n8n
```

Open `http://localhost:5678` — log in with admin/changeme.

---

## Step 2 — Create Telegram Bot

1. Open Telegram → search `@BotFather`
2. Send `/newbot`
3. Give it a name (e.g., `ContentAI Bot`)
4. Give it a username (e.g., `my_contentai_bot`)
5. Copy the **bot token** → save to `.env` as `TELEGRAM_BOT_TOKEN`
6. Get your chat ID: message `@userinfobot` → copy your ID to `TELEGRAM_CHAT_ID`

---

## Step 3 — Get Cloud API Keys

| Service | Steps |
|---------|-------|
| Anthropic (Claude) | console.anthropic.com → API Keys → Create |
| OpenAI | platform.openai.com → API Keys → Create |
| HiggsField | higgsfield.ai → Dashboard → API |
| Seedance | seedance.ai → Dashboard → API |
| Runway | runwayml.com → Account → API Keys |

---

## Step 4 — Set Up Local LLMs

### 4a. Install Ollama
```bash
# Download from https://ollama.com/download (Windows installer)
# After install, pull models:
ollama pull llama3.2
ollama pull llava          # Vision model
ollama pull qwen2.5-coder  # For structured JSON tasks

# Verify
ollama list
curl http://localhost:11434/api/tags
```

### 4b. Install LM Studio (Optional)
1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Download any GGUF model from the built-in browser
3. Load model → go to "Local Server" → Start on port 1234

### 4c. Install AirLLM (Optional, for low VRAM)
```bash
pip install airllm flask
python prompts/airllm_server.py  # starts on port 8080
```

---

## Step 5 — Set Up Local Image Generation

### Option A: ComfyUI (Recommended)
```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt

# Download a model (place in models/checkpoints/):
# https://civitai.com/models/133005 (JuggernautXL)

# Install ComfyUI Manager (for easy node installation):
cd custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager

# Start with API enabled:
python main.py --listen 0.0.0.0 --port 8188
```

**For face consistency (InstantID):**
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/cubiq/ComfyUI_InstantID
# Download InstantID models from HuggingFace
```

### Option B: Automatic1111
```bash
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui
cd stable-diffusion-webui
# Edit webui-user.bat, add to COMMANDLINE_ARGS:
# --api --listen --xformers
./webui.bat
```

---

## Step 6 — Set Up Local Video Generation

### Option A: Wan2.1 (Best Quality)
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install git+https://github.com/Wan-Video/Wan2.1.git

# Download model weights (14B ~28GB):
huggingface-cli download Wan-AI/Wan2.1-T2V-14B --local-dir ./Wan2.1-T2V-14B

# Start API server:
python scripts/wan_server.py --port 8085
```

### Option B: CogVideoX
```bash
pip install diffusers transformers accelerate
python scripts/cogvideox_server.py --port 8086
```

### Option C: ComfyUI + AnimateDiff
1. In ComfyUI Manager, install `ComfyUI-AnimateDiff-Evolved`
2. Download motion module: `mm_sd_v15_v2.ckpt` → `ComfyUI/models/animatediff_models/`
3. Use the AnimateDiff workflow from `n8n-exports/`

---

## Step 7 — Import n8n Workflows

In n8n (`http://localhost:5678`):

1. Workflows → + New → Import from File
2. Import in this order:
   - `01-telegram-router.json`
   - `02-viral-research.json`
   - `03-image-pipeline.json`
   - `04-video-pipeline.json`
   - `05-approval-gate.json`
   - `06-social-poster.json`
   - `07-local-provider-router.json`
   - `08-local-image-pipeline.json`
   - `09-local-video-pipeline.json`
   - `10-local-chat-pipeline.json`

---

## Step 8 — Add Credentials in n8n

Go to **Settings → Credentials → Add**:

| Credential Name | Type | Values |
|----------------|------|--------|
| Telegram API | Telegram | Bot Token |
| Anthropic | HTTP Header Auth | `x-api-key: your_key` |
| OpenAI | OpenAI | API Key |
| HiggsField | HTTP Header Auth | `Authorization: Bearer your_key` |
| Seedance | HTTP Header Auth | `Authorization: Bearer your_key` |
| Meta (Instagram) | HTTP Header Auth | `Authorization: Bearer your_token` |
| AWS S3 | AWS | Access Key + Secret |

---

## Step 9 — Configure Your User Profile

Edit `.env` with your personal preferences:

```env
USER_NICHE=fitness          # your content niche
USER_PREFERRED_PLATFORMS=instagram,tiktok,youtube
DEFAULT_CHAT_PROVIDER=ollama
DEFAULT_IMAGE_PROVIDER=comfyui
DEFAULT_VIDEO_PROVIDER=wan2
FALLBACK_TO_CLOUD=true
```

---

## Step 10 — Test the System

Send to your Telegram bot:
```
/start
```
Expected: Welcome message from OpenClaw.

```
/viral fitness 5
```
Expected: Top 5 viral fitness videos from YouTube/TikTok.

```
/image me in Paris, luxury style, sunset
```
Expected: Image generated (local if available) + preview on Telegram.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| n8n webhook not receiving | Check Telegram bot webhook: `https://api.telegram.org/bot{TOKEN}/getWebhookInfo` |
| Ollama not responding | Run `ollama serve` in terminal |
| ComfyUI port busy | Change port: `python main.py --port 8189` |
| CUDA out of memory | Use `--lowvram` flag for ComfyUI / A1111 |
| AirLLM slow | Expected — it loads one layer at a time |
| Image generation fails | Check model exists in `checkpoints/` folder |
| Video too slow locally | Use cloud provider or reduce resolution |
