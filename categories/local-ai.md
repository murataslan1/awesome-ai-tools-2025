# 🏠 Local / Open Source AI

[← Back to Main](../README.md)

## Overview

Run state-of-the-art AI models on your own hardware. **Complete privacy, zero API costs, offline capability.**

---

## Why Local AI?

- 🔒 **Privacy**: Data never leaves your machine
- 💰 **Cost**: No API fees after hardware investment
- 🌐 **Offline**: Works without internet
- 🎛️ **Control**: Fine-tune, customize, no restrictions
- 📊 **Compliance**: Data sovereignty for enterprises

---

## Tool Comparison

| Tool | Type | Best For | Difficulty |
|------|------|----------|------------|
| **Ollama** | CLI | Developers, automation | Easy |
| **LM Studio** | GUI | Beginners, exploration | Very Easy |
| **GPT4All** | Desktop | Privacy-focused users | Easy |
| **Jan** | Desktop | Clean, simple use | Easy |
| **Open WebUI** | Web | Team deployment | Medium |
| **LocalAI** | API | OpenAI replacement | Medium |

---

## Ollama

🔗 [ollama.com](https://ollama.com)

**Pricing:** 🆓 Free & Open Source

**Installation:**
```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# Then run a model
ollama run llama3.2
ollama run mistral
ollama run codellama
```

**Key Features:**
- One-line installation
- OpenAI-compatible API
- Model library (Llama, Mistral, Phi, etc.)
- Automatic GPU detection
- Easy model management

**Why Use It:**
- Simplest way to run local LLMs
- Perfect for developers
- API compatible with many apps

---

## LM Studio

🔗 [lmstudio.ai](https://lmstudio.ai)

**Pricing:** 🆓 Free

**Key Features:**
- Beautiful desktop GUI
- HuggingFace model browser
- Download models in-app
- GPU/CPU configuration
- Chat interface
- Local API server

**Why Use It:**
- Best for beginners
- No command line needed
- Easy model discovery

**Supported Models:**
- Llama 3, 3.1, 3.2
- Mistral, Mixtral
- Phi-3, Phi-4
- Qwen 2.5
- DeepSeek Coder
- Any GGUF format

---

## GPT4All

🔗 [gpt4all.io](https://gpt4all.io)

**Pricing:** 🆓 Free & Open Source

**Key Features:**
- Desktop app (Win/Mac/Linux)
- Privacy-focused design
- LocalDocs: Chat with your files
- Curated model list
- Low resource requirements

**Why Use It:**
- Plug and play
- Works on modest hardware
- Document Q&A built-in

---

## Jan

🔗 [jan.ai](https://jan.ai)

**Pricing:** 🆓 Free & Open Source

**Key Features:**
- Clean, modern UI
- Local-first architecture
- Extensions system
- Model hub integration
- Chat history management

**Why Use It:**
- Beautiful interface
- Active development
- Good UX

---

## Open WebUI

🔗 [openwebui.com](https://openwebui.com)

**Pricing:** 🆓 Free & Open Source

**Installation:**
```bash
docker run -d -p 3000:8080 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

**Key Features:**
- ChatGPT-like web interface
- Multi-user support
- RAG (document upload)
- Model switching
- Conversation management
- Works with Ollama backend

**Why Use It:**
- Team/enterprise deployment
- Familiar ChatGPT UI
- Self-hosted control

---

## LocalAI

🔗 [localai.io](https://localai.io)

**Pricing:** 🆓 Free & Open Source

**Key Features:**
- Drop-in OpenAI API replacement
- Supports: LLMs, images, audio, embeddings
- Docker deployment
- GPU acceleration
- Stable Diffusion support

**Why Use It:**
- Replace OpenAI API entirely
- Run existing OpenAI apps locally
- Full API compatibility

---

## Recommended Models (2025)

| Model | Size | Best For |
|-------|------|----------|
| **Llama 3.2 3B** | 2GB | Fast chat, low resources |
| **Llama 3.1 8B** | 5GB | General purpose |
| **Mistral 7B** | 4GB | Great balance |
| **Phi-3 Mini** | 2GB | Efficient, mobile |
| **Qwen 2.5 7B** | 4GB | Multilingual |
| **DeepSeek Coder** | 7GB | Coding tasks |
| **Llama 3.1 70B** | 40GB | Maximum quality |

---

## Hardware Requirements

| Model Size | Minimum RAM | Recommended GPU |
|------------|-------------|-----------------|
| 3B | 8GB | None (CPU ok) |
| 7-8B | 16GB | 8GB VRAM |
| 13B | 32GB | 12GB VRAM |
| 70B | 64GB | 24GB+ VRAM |

**Tips:**
- Apple Silicon (M1/M2/M3) works great
- NVIDIA GPUs preferred for speed
- AMD ROCm support improving
- Quantized models (Q4_K_M) reduce requirements

---

## Quick Start Guide

```bash
# 1. Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 2. Run a model
ollama run llama3.2

# 3. Use API
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Hello!"
}'

# 4. (Optional) Add Open WebUI for nice interface
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

---

[← Back to Main](../README.md)
