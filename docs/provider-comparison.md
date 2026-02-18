# AI Provider Comparison Guide

Use this to decide when to use local vs cloud providers.

---

## Chat / Text Generation

| Provider | Type | Cost | Speed | Quality | Privacy | Best For |
|----------|------|------|-------|---------|---------|----------|
| **Claude Opus 4.6** | Cloud | $$$ | Fast | ★★★★★ | Low | Complex reasoning, JSON output, master brain |
| **GPT-4o** | Cloud | $$$ | Fast | ★★★★☆ | Low | General tasks, fallback |
| **Ollama (Llama 3.2)** | Local | Free | Medium | ★★★☆☆ | High | Captions, scripts, everyday tasks |
| **Ollama (Llama 3.1 70B)** | Local | Free | Slow | ★★★★☆ | High | High-quality local generation |
| **LM Studio** | Local | Free | Medium | ★★★☆☆ | High | When you want GUI model switching |
| **AirLLM** | Local | Free | Slow | ★★★★☆ | High | Running 70B+ on limited hardware |
| **LocalAI** | Local | Free | Medium | ★★★☆☆ | High | OpenAI-compatible drop-in |

**Recommendation:**
- Use **Claude Opus 4.6** as the master brain (intent parsing, routing decisions)
- Use **Ollama** for bulk caption/script generation
- Use **AirLLM** if you want to run 70B models but have <16GB VRAM

---

## Image Generation

| Provider | Type | Cost | Speed | Quality | Face Consistency | Best For |
|----------|------|------|-------|---------|-----------------|----------|
| **HiggsField** | Cloud | $$ | Fast | ★★★★☆ | Medium | Influencer-style images |
| **NanoBanana** | Cloud | $$ | Fast | ★★★☆☆ | Low | Quick image generation |
| **DALL-E 3** | Cloud | $$ | Fast | ★★★★☆ | Low | Creative, prompt-adherent |
| **ComfyUI + InstantID** | Local | Free | Medium | ★★★★★ | ★★★★★ | YOUR face, best consistency |
| **ComfyUI + SDXL** | Local | Free | Medium | ★★★★★ | N/A | General high-quality images |
| **Automatic1111** | Local | Free | Medium | ★★★★☆ | High (ReActor) | Most extension support |
| **Fooocus** | Local | Free | Fast | ★★★★☆ | Low | Quick, Midjourney-like |
| **InvokeAI** | Local | Free | Medium | ★★★★☆ | Medium | Professional workflows |

**Recommendation:**
- Use **ComfyUI + InstantID** when you need YOUR face in images (best face consistency)
- Use **ComfyUI + SDXL (JuggernautXL)** for general influencer-style images
- Use **HiggsField** as cloud fallback

**Top models for influencer content (download to ComfyUI/checkpoints):**
```
juggernautXL_version9Rundiffusion.safetensors   ← Best for people/portraits
realvisxlV40.safetensors                         ← Ultra photorealistic
dreamshaperXL_lightningDPMSDE.safetensors        ← Fast + great quality
ponyDiffusionV6XL.safetensors                    ← Stylized, social media look
```

---

## Video Generation

| Provider | Type | Cost | Speed | Quality | Duration | Best For |
|----------|------|------|-------|---------|----------|----------|
| **Seedance** | Cloud | $$$ | Fast | ★★★★☆ | Up to 60s | Quick video recreation |
| **Runway Gen-3** | Cloud | $$$ | Fast | ★★★★★ | Up to 10s | Professional motion quality |
| **Kling** | Cloud | $$ | Medium | ★★★★☆ | Up to 30s | Realistic human motion |
| **Wan2.1 (14B)** | Local | Free | Slow | ★★★★★ | Up to 5s | Best LOCAL quality (2025) |
| **CogVideoX-5B** | Local | Free | Slow | ★★★★☆ | ~6s | Good local, HF-native |
| **AnimateDiff** | Local | Free | Medium | ★★★☆☆ | 2-4s | Animating still images |
| **Open-Sora** | Local | Free | Slow | ★★★☆☆ | Up to 16s | Longer local clips |

**Recommendation:**
- Use **Wan2.1** for best local video quality if you have 16GB+ VRAM
- Use **AnimateDiff** to add motion to generated images (great for portraits)
- Use **Runway Gen-3** as cloud fallback for professional output
- Use **Seedance** for fast cloud video recreation

---

## Routing Decision Tree

```
Task received
│
├── CHAT/TEXT
│   ├── Is local preferred? → YES → Ollama running? → YES → Use Ollama
│   │                                               → NO  → LM Studio? → YES → Use LM Studio
│   │                                                                  → NO  → Use Claude
│   └── Is local preferred? → NO  → Use Claude (claude-opus-4-6)
│
├── IMAGE
│   ├── Need user face? → YES → ComfyUI + InstantID available? → YES → Use InstantID
│   │                                                           → NO  → Use A1111 + ReActor
│   ├── Local preferred? → YES → ComfyUI available? → YES → Use ComfyUI SDXL
│   │                                               → NO  → A1111? → YES → Use A1111
│   │                                                              → NO  → Use HiggsField
│   └── Local preferred? → NO  → Use HiggsField / NanoBanana
│
└── VIDEO
    ├── Local preferred? → YES → Wan2.1 available? → YES → Use Wan2.1
    │                                              → NO  → CogVideoX? → YES → Use CogVideoX
    │                                                                 → NO  → AnimateDiff? → YES → Use AnimateDiff
    │                                                                                      → NO  → Use Seedance
    └── Local preferred? → NO  → Use Seedance / Runway
```

---

## Hardware Guide for Local AI

### Minimum Viable Setup (Budget)
- CPU: Any modern Intel/AMD (8+ cores recommended)
- RAM: 32GB
- GPU: NVIDIA RTX 3060 12GB
- Storage: 1TB NVMe
- **What runs**: Ollama (7B), ComfyUI (SDXL), AnimateDiff
- **What doesn't**: Wan2.1, CogVideoX-5B, 70B models

### Mid-Range Setup
- RAM: 64GB
- GPU: NVIDIA RTX 4080 16GB
- Storage: 2TB NVMe
- **What runs**: Everything above + CogVideoX, Wan2.1 (optimized), Llama 70B (quantized)

### High-End Setup
- RAM: 128GB
- GPU: NVIDIA RTX 4090 24GB or 2x RTX 3090
- Storage: 4TB NVMe
- **What runs**: Everything including Wan2.1 14B at full quality, unquantized 70B models

### No GPU (CPU-Only)
- Use **AirLLM** for text (layers-based, very slow but works)
- Use **Ollama** with small models (phi3, gemma:2b)
- Image generation: Fooocus with CPU (very slow, 5-15 min per image)
- Video: Not recommended locally — use cloud
