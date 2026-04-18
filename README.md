<p align="center">
  <img src="https://happyhorse.mobi/favicon.svg" width="80" alt="HappyHorse Logo" />
</p>

<h1 align="center">HappyHorse 1.0</h1>

<p align="center">
  <strong>15B-parameter open-source AI video generation model with joint audio-video synthesis</strong>
</p>

<p align="center">
  <a href="https://happyhorse.mobi">🌐 Try Online</a> ·
  <a href="#quickstart">🚀 Quickstart</a> ·
  <a href="#architecture">🏗️ Architecture</a> ·
  <a href="#benchmarks">📊 Benchmarks</a> ·
  <a href="#api-reference">📖 API</a> ·
  <a href="https://happyhorse.mobi/pricing">💰 Pricing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Parameters-15B-blue" alt="15B Parameters" />
  <img src="https://img.shields.io/badge/Resolution-up%20to%201080p-green" alt="1080p" />
  <img src="https://img.shields.io/badge/Lip--Sync-7%20Languages-orange" alt="7 Languages" />
  <img src="https://img.shields.io/badge/License-Open%20Source-brightgreen" alt="Open Source" />
  <img src="https://img.shields.io/badge/Inference-8%20Steps-purple" alt="8-Step DMD-2" />
</p>

---

## What is HappyHorse 1.0?

HappyHorse 1.0 is a **15-billion parameter** AI video generation model that jointly produces **video and synchronized audio** from text or image prompts. It generates cinema-grade 1080p video clips (5–15 seconds) with dialogue, ambient sound, and Foley — all in a single forward pass.

**Key highlights:**

- **Joint audio-video synthesis** — video and perfectly synchronized audio generated together, no post-processing
- **1080p output** with 8-step DMD-2 distillation for fast inference
- **7-language lip-sync** — English, Mandarin, Cantonese, Japanese, Korean, German, French
- **Multiple generation modes** — text-to-video, image-to-video, keyframe-to-video
- **Open-source** model weights, distilled model, super-resolution module, and inference code

👉 **Experience HappyHorse 1.0 instantly at [happyhorse.mobi](https://happyhorse.mobi)** — we provide first-priority access and onboarding for developers and creators.

---

## Benchmarks

HappyHorse 1.0 is evaluated on the [Artificial Analysis Video Arena](https://artificialanalysis.ai/), the industry-standard benchmark based on blind user voting with Elo ratings.

| Category | Elo | Rank |
|---|---|---|
| Text-to-Video (no audio) | **1333** | **#1** |
| Image-to-Video (no audio) | **1392** | **#1** |
| Text-to-Video (with audio) | 1205 | #2 |
| Image-to-Video (with audio) | 1161 | #2 |

### T2V Leaderboard (April 2026)

| Rank | Model | Elo |
|---|---|---|
| 🏆 #1 | **HappyHorse 1.0** | **1333** |
| #2 | Seedance 2.0 | 1273 |
| #3 | SkyReels V4 | 1245 |
| #4 | Kling 3.0 Pro | 1241 |
| #5 | PixVerse V6 | 1240 |

---

## Architecture

HappyHorse 1.0 uses a **unified self-attention Transformer** with a sandwich layout:

```
┌─────────────────────────────────────────────┐
│  Layers 1–4    Modality-specific projections │  ← Text / Image / Audio encoders
├─────────────────────────────────────────────┤
│  Layers 5–36   Shared cross-modal attention  │  ← 32 shared Transformer layers
├─────────────────────────────────────────────┤
│  Layers 37–40  Modality-specific projections │  ← Video / Audio decoders
└─────────────────────────────────────────────┘
```

**Key design decisions:**

- **40 layers total** — first and last 4 layers use modality-specific projections, middle 32 layers share parameters across all modalities (text, image, video, audio)
- **DMD-2 distillation** — reduces denoising from ~50 steps to just **8 steps** without classifier-free guidance, enabling fast inference
- **Super-resolution module** — upscales output to full 1080p
- **Native audio generation** — audio tokens are generated alongside video tokens in the shared layers, ensuring perfect synchronization

### Supported Modes

| Mode | Input | Output |
|---|---|---|
| Text-to-Video | Text prompt | Video + Audio |
| Image-to-Video | Image + optional text | Video + Audio |
| Keyframe-to-Video | Start frame + end frame | Video + Audio |

### Supported Resolutions & Aspect Ratios

| Resolution | Aspect Ratios |
|---|---|
| 480p | 16:9, 9:16, 1:1, 4:3, 3:4 |
| 720p | 16:9, 9:16, 1:1, 4:3, 3:4 |
| 1080p | 16:9, 9:16, 1:1 |

---

## Quickstart

### Option 1: Try via happyhorse.mobi (recommended)

The fastest way to experience HappyHorse 1.0 — no GPU required. [happyhorse.mobi](https://happyhorse.mobi) offers immediate access to the model with a ready-to-use interface:

1. Visit [happyhorse.mobi](https://happyhorse.mobi)
2. Sign up for a free account
3. Enter a text prompt or upload an image
4. Choose model, resolution, and duration
5. Generate your video

Free credits are included to get started. See [plans](https://happyhorse.mobi/pricing) for details.

### Option 2: Self-hosted inference

**Hardware requirements:**

| Component | Minimum | Recommended |
|---|---|---|
| GPU | NVIDIA A100 (40GB) | NVIDIA H100 (80GB) |
| VRAM | 48 GB | 80 GB |
| RAM | 64 GB | 128 GB |
| Storage | 100 GB | 200 GB |

**Inference speed:** ~38 seconds for a 5-second 1080p clip on H100.

```bash
# Clone the model repository
git clone https://github.com/happyhorse-ai/HappyHorse-1.0.git
cd HappyHorse-1.0

# Install dependencies
pip install -r requirements.txt

# Download model weights
python scripts/download_weights.py --model base --output ./weights/

# Run inference
python inference.py \
  --prompt "A serene underwater scene with bioluminescent jellyfish" \
  --duration 5 \
  --resolution 1080p \
  --ratio 16:9 \
  --output output.mp4
```

---

## API Reference

### Generate Video

```bash
POST https://happyhorse.mobi/api/generation/create
Content-Type: application/json
Authorization: Bearer <your-api-key>

{
  "prompt": "A cinematic aerial shot of a coastal city at golden hour",
  "model": "seedance-2.0",
  "duration": 5,
  "ratio": "16:9",
  "resolution": "1080p",
  "enhancePrompt": true
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "taskId": "clx1abc...",
    "estimatedTime": 40,
    "creditsCost": 20
  }
}
```

### Poll Task Status

```bash
GET https://happyhorse.mobi/api/generation/{taskId}/poll
Authorization: Bearer <your-api-key>
```

### Available Models

| Model | Provider | Max Duration | Max Resolution | Modes |
|---|---|---|---|---|
| `seedance-2.0` | ByteDance | 15s | 720p | T2V, I2V, Keyframe |
| `seedance-1.5` | ByteDance | 10s | 720p | T2V, I2V |
| `minimax-hailuo-2.3` | MiniMax | 10s | 1080p | T2V, I2V |
| `vidu-q2-pro` | Vidu | 8s | 1080p | T2V, I2V |
| `kling-v2.6-t2v` | Kuaishou | 10s | 1080p | T2V |
| `kling-v2.6-i2v` | Kuaishou | 10s | 1080p | I2V |
| `wan-2.6-t2v` | Alibaba | 10s | 1080p | T2V |
| `wan-2.6-i2v` | Alibaba | 10s | 1080p | I2V |

---

## Online Access & Features

You can quickly access HappyHorse 1.0 through [happyhorse.mobi](https://happyhorse.mobi), which provides first-priority onboarding and a complete video generation workflow:

- **Multi-model access** — switch between models from ByteDance, Alibaba, Kuaishou, MiniMax, and Vidu through a unified interface
- **Prompt enhancement** — AI-powered prompt optimization for better generation results
- **Community gallery** — share creations, browse, and get inspired by other users
- **Multi-language UI** — English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Portuguese
- **Dashboard** — track generations, manage credits, view billing history, download past videos
- **Global payments** — credit card (worldwide) and WeChat Pay (China)

---

## Lip-Sync Languages

| Language | Code | Status |
|---|---|---|
| English | `en` | ✅ Supported |
| Mandarin Chinese | `zh` | ✅ Supported |
| Cantonese | `yue` | ✅ Supported |
| Japanese | `ja` | ✅ Supported |
| Korean | `ko` | ✅ Supported |
| German | `de` | ✅ Supported |
| French | `fr` | ✅ Supported |

---

## Happy Universe Series

HappyHorse 1.0 is the first release in the **Happy Universe** series:

| Product | Type | Status |
|---|---|---|
| **HappyHorse 1.0** | AI Video Generation (15B) | ✅ Try at [happyhorse.mobi](https://happyhorse.mobi) |
| **Happy Oyster** | Interactive 3D World Model | 🔜 Limited Beta |

**Happy Oyster** is a real-time world engine that generates physically consistent, explorable 3D environments from text or images. It supports first-person exploration (Wander Mode) and real-time scene editing (Director Mode).

---

## Citation

```bibtex
@misc{happyhorse2026,
  title={HappyHorse 1.0: Joint Audio-Video Generation with a 15B-Parameter Unified Transformer},
  author={HappyHorse Team},
  year={2026},
  url={https://happyhorse.mobi}
}
```

---

## Links

- 🌐 **Try Online**: [happyhorse.mobi](https://happyhorse.mobi)
- 💰 **Plans**: [happyhorse.mobi/pricing](https://happyhorse.mobi/pricing)
- 🎨 **Gallery**: [happyhorse.mobi/explore](https://happyhorse.mobi/explore)
- 🦪 **Happy Oyster**: [happyhorse.mobi/happy-oyster](https://happyhorse.mobi/happy-oyster)
- 📄 **About**: [happyhorse.mobi/about](https://happyhorse.mobi/about)

---

## License

Model weights and inference code are released under an open-source license. See [LICENSE](LICENSE) for details.

The hosted service at [happyhorse.mobi](https://happyhorse.mobi) has its own [Terms of Service](https://happyhorse.mobi/terms) and [Privacy Policy](https://happyhorse.mobi/privacy).
