# Local LLM Setup Guide

Run AI models entirely on your own machine — no API costs, fully private.

---

## Overview

The system supports three categories of local AI:

| Category | Tools | Best For |
|----------|-------|----------|
| Chat / Text | Ollama, LM Studio, LocalAI, AirLLM | Prompt generation, captions, research summaries |
| Image | ComfyUI, Automatic1111 (SDXL), Fooocus, InvokeAI | Branded images, photo generation, face swap |
| Video | ComfyUI + AnimateDiff, Wan2.1, CogVideoX, Open-Sora | Short clips, video recreation, motion effects |

---

## 1. Local Chat LLMs

### Option A — Ollama (Recommended, Easiest)

Ollama runs models locally via a simple REST API on `http://localhost:11434`.

**Install:**
```bash
# Windows
winget install Ollama.Ollama

# Or download from: https://ollama.com/download
```

**Pull models:**
```bash
# General purpose (fast)
ollama pull llama3.2

# High quality (slower, needs more VRAM)
ollama pull llama3.1:70b

# Vision model (can analyze images)
ollama pull llava

# Coding / structured JSON output
ollama pull qwen2.5-coder

# Small + fast fallback
ollama pull phi3
```

**Test it:**
```bash
ollama run llama3.2 "Generate 5 Instagram caption ideas for a fitness reel"
```

**API call (n8n HTTP Request node):**
```
POST http://localhost:11434/api/generate
{
  "model": "llama3.2",
  "prompt": "Your prompt here",
  "stream": false
}
```

---

### Option B — LM Studio (GUI + API)

Best if you prefer a visual interface to manage and switch models.

1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Download a model (e.g., Mistral 7B, Llama 3.2, Gemma 2)
3. Go to **Local Server** tab → Start server on port `1234`
4. API is OpenAI-compatible:

```
POST http://localhost:1234/v1/chat/completions
{
  "model": "your-loaded-model",
  "messages": [{"role": "user", "content": "your prompt"}]
}
```

---

### Option C — AirLLM (Ultra Low Memory)

AirLLM runs massive models (70B+) on limited GPU/CPU RAM by loading one layer at a time. Best for machines with low VRAM.

**Install:**
```bash
pip install airllm
```

**Run as a local API wrapper:**
```python
# local_airllm_server.py
from airllm import AutoModel
from flask import Flask, request, jsonify

app = Flask(__name__)
model = AutoModel.from_pretrained("meta-llama/Llama-2-70b-hf")

@app.route("/generate", methods=["POST"])
def generate():
    data = request.json
    tokens = model.tokenizer(data["prompt"], return_tensors="pt")
    output = model.generate(tokens["input_ids"], max_new_tokens=200)
    text = model.tokenizer.decode(output[0], skip_special_tokens=True)
    return jsonify({"response": text})

app.run(host="0.0.0.0", port=8080)
```

```bash
python local_airllm_server.py
```

n8n calls: `POST http://localhost:8080/generate`

---

### Option D — LocalAI (OpenAI-compatible, Docker)

LocalAI is a drop-in replacement for the OpenAI API — runs locally.

```bash
docker run -p 8080:8080 \
  -v $PWD/models:/models \
  -e MODELS_PATH=/models \
  localai/localai:latest
```

API is identical to OpenAI — just change the base URL in n8n credentials:
```
Base URL: http://localhost:8080/v1
API Key: (any string, ignored)
```

---

## 2. Local Image Generation

### Option A — ComfyUI (Most Powerful, Node-Based)

ComfyUI is a node-based Stable Diffusion UI with API access.

**Install:**
```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt
python main.py --listen 0.0.0.0 --port 8188
```

**Recommended models to download into `ComfyUI/models/checkpoints/`:**
- `sd_xl_base_1.0.safetensors` — Stable Diffusion XL (1024px quality)
- `dreamshaperXL.safetensors` — Photorealistic people
- `juggernautXL.safetensors` — Best for portraits / influencer look
- `realvisxlV40.safetensors` — Ultra realistic

**Recommended extensions:**
- `ComfyUI-Manager` — install other nodes easily
- `ComfyUI-IPAdapter-plus` — face/style consistency from reference photo
- `ComfyUI-InstantID` — identity-preserving generation (YOUR face)
- `ComfyUI-ControlNet` — pose/structure control

**API call from n8n:**
```json
POST http://localhost:8188/prompt
{
  "prompt": { /* ComfyUI workflow JSON */ },
  "client_id": "n8n-automation"
}
```

---

### Option B — Automatic1111 WebUI (Most Popular)

```bash
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui
cd stable-diffusion-webui
./webui.sh --api --listen
```

**Windows:**
```
webui-user.bat  (add --api --listen to COMMANDLINE_ARGS)
```

**API:**
```
POST http://localhost:7860/sdapi/v1/txt2img
{
  "prompt": "photo of ohwx woman in Paris, luxury fashion, 8k, photorealistic",
  "negative_prompt": "cartoon, anime, blurry",
  "width": 1024,
  "height": 1024,
  "steps": 30,
  "cfg_scale": 7
}
```

**Useful extensions:**
- `sd-webui-reactor` — Face swap from your photo
- `sd-webui-controlnet` — Pose matching
- `sd-webui-rembg` — Background removal

---

### Option C — Fooocus (Simplest, Midjourney-like)

Fooocus is the easiest local image generator — no configuration needed.

```bash
git clone https://github.com/lllyasviel/Fooocus
cd Fooocus
pip install -r requirements_versions.txt
python launch.py --listen --port 7865
```

API:
```
POST http://localhost:7865/v1/generation/text-to-image
{
  "prompt": "your prompt here",
  "aspect_ratios_selection": "1152×896",
  "image_number": 4
}
```

---

### Option D — InvokeAI (Professional Grade)

```bash
pip install "invokeai[xformers]"
invokeai-configure
invokeai --web --host 0.0.0.0 --port 9090
```

REST API available at `http://localhost:9090/api/v1/`

---

## 3. Local Video Generation

### Option A — ComfyUI + AnimateDiff (Best for Short Clips)

Install AnimateDiff nodes in ComfyUI:
1. Open ComfyUI Manager
2. Install `ComfyUI-AnimateDiff-Evolved`
3. Download motion modules into `ComfyUI/models/animatediff_models/`
4. Use the AnimateDiff workflow to generate 2-8 second clips

**Best for:** Converting still images into animated clips, adding motion to portraits.

---

### Option B — Wan2.1 (Best Local Video Quality, 2025)

Wan2.1 is a state-of-the-art open-source video generation model.

```bash
pip install torch torchvision
pip install git+https://github.com/Wan-Video/Wan2.1.git

# Run inference
python wan/generate.py \
  --task t2v \
  --size 832*480 \
  --prompt "A woman walking on the beach, cinematic, 4k" \
  --ckpt_dir ./Wan2.1-T2V-14B
```

Wrap in a Flask API for n8n:
```python
# wan_server.py
from flask import Flask, request, jsonify
import subprocess, uuid, os

app = Flask(__name__)

@app.route("/generate", methods=["POST"])
def generate():
    data = request.json
    output_file = f"output_{uuid.uuid4()}.mp4"
    subprocess.run([
        "python", "wan/generate.py",
        "--task", "t2v",
        "--prompt", data["prompt"],
        "--output", output_file
    ])
    return jsonify({"video_path": output_file})

app.run(host="0.0.0.0", port=8085)
```

---

### Option C — CogVideoX (HuggingFace, Easy Install)

```bash
pip install diffusers transformers accelerate
```

```python
# cogvideo_server.py
from diffusers import CogVideoXPipeline
from flask import Flask, request, jsonify
import torch

app = Flask(__name__)
pipe = CogVideoXPipeline.from_pretrained("THUDM/CogVideoX-5b", torch_dtype=torch.bfloat16)
pipe.to("cuda")

@app.route("/generate", methods=["POST"])
def generate():
    data = request.json
    video = pipe(
        prompt=data["prompt"],
        num_inference_steps=50,
        num_frames=49
    ).frames[0]
    # save video...
    return jsonify({"status": "done"})

app.run(host="0.0.0.0", port=8086)
```

---

## Provider Router Logic

The system automatically chooses between local and cloud based on:

| Condition | Route to |
|-----------|---------|
| `prefer_local: true` in request | Local first |
| Local service not running | Cloud fallback |
| Large model needed (70B+) | AirLLM or cloud |
| User wants fast result | Cloud |
| User wants private/free | Local |
| Complex face consistency | InstantID (ComfyUI) local |

Set your preference in `.env`:
```env
DEFAULT_CHAT_PROVIDER=ollama          # ollama | lmstudio | airllm | localai | claude | openai
DEFAULT_IMAGE_PROVIDER=comfyui        # comfyui | automatic1111 | fooocus | higgsfield | nanobanana | dalle
DEFAULT_VIDEO_PROVIDER=wan2           # comfyui_animatediff | wan2 | cogvideox | seedance | runway
FALLBACK_TO_CLOUD=true                # if local fails, use cloud
```

---

## Minimum Hardware Requirements

| Workload | Min VRAM | Recommended |
|----------|----------|-------------|
| Ollama (7B models) | 0 (CPU OK) | 8GB VRAM |
| Ollama (70B models) | 40GB RAM (CPU) | 80GB VRAM |
| SDXL images | 6GB VRAM | 8–12GB VRAM |
| AirLLM (any model) | 4GB RAM | 16GB RAM |
| AnimateDiff video | 8GB VRAM | 16GB VRAM |
| Wan2.1 video | 16GB VRAM | 24–80GB VRAM |
| CogVideoX-5B | 24GB VRAM | 40GB VRAM |

> **Tip**: AirLLM is your best friend for running large models on limited hardware.
