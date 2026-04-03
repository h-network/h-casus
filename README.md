# H-Casus

Fully isolated Tor browsing and AI-powered crawling environment using Docker.

## Architecture

```
┌─ Host (2x RTX 5090) ─────────────────────────────────────────────┐
│                                                                   │
│  ┌──────────────┐   ┌───────────────────┐   ┌─────────────────┐  │
│  │  Tor Proxy   │   │    Desktop        │   │     vLLM        │  │
│  │  (py:slim)   │   │  (neko + XFCE)    │   │  (Blackwell)    │  │
│  │              │   │                   │   │                 │  │
│  │  Tor         │   │  Brave Browser    │   │  Qwen2.5-VL     │  │
│  │  dnsmasq     │   │  Playwright       │   │  32B AWQ        │  │
│  │              │   │  OpenCode         │   │  84K context    │  │
│  └──┬────┬──────┘   └──┬──────────┬─────┘   └───────┬─────────┘  │
│     │    │             │          │                  │            │
│     │    │  TORbackend (internal 10.13.37.0/24)      │            │
│     │    ├─────────────┘          │                  │            │
│     │    │             LLMbackend (internal 10.13.38.0/24)        │
│     │    │                        ├──────────────────┘            │
│     │    │                   ┌────┴────┐                          │
│     │    │                   │ :8080   │ <-- Your Browser         │
│     │    │                   └─────────┘     (LAN only)           │
│   NAT (default bridge)                                            │
│     │                                                             │
└─────┼─────────────────────────────────────────────────────────────┘
      │
   Internet (Tor entry nodes, ports 80/443 only)
```

## Isolation

- **Tor Proxy** - Only container with internet access (NAT + TORbackend)
- **Desktop** - TORbackend + LLMbackend only, no direct internet. Default route stripped at startup
- **vLLM** - LLMbackend only, no internet. Runs in offline mode
- **DNS** - All DNS resolves through Tor via dnsmasq

## Components

| Container | Image | Networks | Purpose |
|-----------|-------|----------|---------|
| h-tor-proxy | python:3.12-slim + tor | default, torbackend | Tor SOCKS proxy + DNS |
| h-tor-parrot | neko/xfce + brave + opencode | default*, torbackend, llmbackend | Desktop environment |
| h-tor-vllm | vllm-blackwell | llmbackend | Local LLM inference |

*default network for port mapping only, default route is stripped on startup

## Quick Start

```bash
# Pre-download the model (needs internet)
docker run --rm --gpus all \
  -v /home/halil/.cache/huggingface:/root/.cache/huggingface \
  vllm-blackwell:latest \
  --model Qwen/Qwen2.5-VL-32B-Instruct-AWQ

# Start the stack
docker compose up -d

# Access the desktop
# Open http://<host-ip>:8080 in your browser
# Admin password: admin
```

## Usage

### Manual browsing
Open Brave in the neko desktop - proxy is pre-configured via enterprise policy.

### AI-powered crawling
```bash
# Local LLM (private, fast)
docker exec -it -u neko h-tor-parrot opencode

# Free hosted models via Tor (anonymous)
docker exec -it -u neko h-tor-parrot torsocks opencode
```

### CLI tools through Tor
```bash
# Any command through Tor
docker exec -u neko h-tor-parrot torsocks curl https://example.com

# Install packages through Tor
docker exec h-tor-parrot torsocks apt-get update
docker exec h-tor-parrot torsocks apt-get install <package>
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| HOST_IP | 192.168.178.100 | Host IP for WebRTC NAT traversal |
| HF_TOKEN | (empty) | HuggingFace token (not needed if model is cached) |

## Model

Qwen2.5-VL-32B-Instruct-AWQ (Apache 2.0 license)
- Vision + text, tool calling, 84K context
- ~10GB VRAM for weights, rest for KV cache
- Tensor parallel across 2 GPUs

## Legacy

The `Docker/` directory contains the original H-Tor setup using a simple Tor proxy with KVM isolation.
