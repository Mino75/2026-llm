# 🚀 Self-Hosted LLM Stack (Ollama + Open WebUI)

```yaml
version: '2.4'

services:
  ollama:
    image: ollama/ollama:0.5.4
    container_name: llm-server
    mem_limit: 8G
    cpus: 5
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    environment:
      - OLLAMA_HOST=0.0.0.0
      - OLLAMA_NUM_THREAD=5
      - OLLAMA_MAX_LOADED_MODELS=1
      - OLLAMA_NUM_PARALLEL=1
      - OLLAMA_NUM_CTX=512
      - OLLAMA_NUM_PREDICT=128
      - OLLAMA_KEEP_ALIVE=10m
    networks:
      - llm-network

  open-webui:
    image: ghcr.io/open-webui/open-webui:0.4.5
    container_name: open-webui-admin
    mem_limit: 512M
    cpus: 1
    restart: unless-stopped
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - WEBUI_AUTH=true
      - ENABLE_SIGNUP=false
    volumes:
      - webui_data:/app/backend/data
    depends_on:
      - ollama
    networks:
      - llm-network
      - web
volumes:
  ollama_data:
  webui_data:

networks:
  llm-network:
    driver: bridge
    ipam:
      config:
        - subnet: xxxxx
          gateway: xxxxxx
  web:
    external: true
```

A chill but local AI stack:

- 🧠 Ollama → LLM runtime + API  
- 🖥️ Open WebUI → Web interface  
- 🐳 Docker → Infra layer  

Clean, deterministic, and future-facing.

---

## 📦 What’s inside

- Ollama exposed on port `11434`
- Open WebUI connected internally
- Persistent volumes for models + UI
- CPU + RAM limits
- Auth enabled

---

## ✅ Prerequisites

- Docker Engine
- Docker Compose
- External Docker network named `web`

Create it if missing:

```bash
docker network create web
```

⚠️ Replace `subnet` and `gateway` in `llm-network` with valid private IP ranges  
(example: `172.20.0.0/24`).

---

## ▶️ Start the stack

```bash
docker compose up -d
```

Check status:

```bash
docker compose ps
```

Logs:

```bash
docker compose logs -f ollama
docker compose logs -f open-webui
```

Stop (keep data):

```bash
docker compose down
```

Stop + wipe everything (⚠️ models included):

```bash
docker compose down -v
```

---

## 🌐 Access

### Ollama API

From host:

```
http://localhost:11434
```

---

### Open WebUI

Not exposed by ports.  
Expected to be published through your reverse proxy on the external `web` network.

---

## 🧩 Model management (inside Docker)

All commands run inside the Ollama container.

---

### 📋 List models

```bash
docker compose exec ollama ollama list
```

---

### ⬇️ Install a model

```bash
docker compose exec ollama ollama pull llama3.2
```

---

### ▶️ Run a model

```bash
docker compose exec ollama ollama run llama3.2
```

---

### 👀 Loaded models

```bash
docker compose exec ollama ollama ps
```

---

### 🛑 Unload model from RAM

```bash
docker compose exec ollama ollama stop llama3.2
```

---

### 🗑️ Delete model from disk

```bash
docker compose exec ollama ollama rm llama3.2
```

---

## ⚙️ Environment variables

### 🧠 Ollama

---

### OLLAMA_HOST

```yaml
OLLAMA_HOST=0.0.0.0
```

Bind Ollama to all interfaces.

---

### OLLAMA_MAX_LOADED_MODELS

```yaml
OLLAMA_MAX_LOADED_MODELS=1
```

Max number of models kept in memory.

Lower = predictable RAM  
Higher = faster model switching

---

### OLLAMA_NUM_PARALLEL

```yaml
OLLAMA_NUM_PARALLEL=1
```

Concurrent inference requests per model.

---

### OLLAMA_KEEP_ALIVE

```yaml
OLLAMA_KEEP_ALIVE=10m
```

How long a model stays warm in RAM 🔥

---

### ⚠️ Important

These:

```yaml
OLLAMA_NUM_THREAD
OLLAMA_NUM_CTX
OLLAMA_NUM_PREDICT
```

are runtime/model parameters — not reliable server env vars.

Best practice:

- Configure via Modelfile
- Or via API / Open WebUI advanced options

Example:

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Explain KV cache",
  "options": {
    "num_ctx": 4096
  }
}'
```

Global default context:

```yaml
OLLAMA_CONTEXT_LENGTH=4096
```

---

## 🖥️ Open WebUI

### OLLAMA_BASE_URL

```yaml
OLLAMA_BASE_URL=http://ollama:11434
```

---

### WEBUI_AUTH

```yaml
WEBUI_AUTH=true
```

Enable authentication ✅

---

### ENABLE_SIGNUP

```yaml
ENABLE_SIGNUP=false
```

Disable public registration 🔐

---

## 📐 Capacity model (current setup)

- Ollama: 8GB RAM / 5 CPUs
- WebUI: 512MB RAM / 1 CPU
- One model loaded
- One request at a time
- 10 minute warm cache

Result:

🧘 Stable  
🎯 Predictable  
🔥 Low latency for repeat prompts  

To scale:

- Increase OLLAMA_NUM_PARALLEL
- Add RAM / CPU
- Or deploy multiple Ollama nodes behind a proxy

---

## 💾 Persistence

Volumes:

- ollama_data → models
- webui_data → UI + users

Backup example:

```bash
docker run --rm -v ollama_data:/data -v "$PWD":/backup alpine \
tar -czf /backup/ollama_data.tgz -C /data .

docker run --rm -v webui_data:/data -v "$PWD":/backup alpine \
tar -czf /backup/webui_data.tgz -C /data .
```

---

🧠 Local AI.  
🐳 Containerized.  
🚀 Ready for tomorrow.
