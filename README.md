# Devstral Small 2 (24B) — Free AI Coding API on Kaggle (2×T4)

> **Turn a free Kaggle notebook into a free AI coding API.** Run Devstral Small 2
> (24B) — Mistral AI × All-Hands AI's SWE-bench 68% coding model — on Kaggle's
> free 2×T4 GPUs and expose it as an OpenAI-compatible endpoint with a Cloudflare
> tunnel. 65k context, vision, Apache 2.0. No paid GPU, no cloud bill.

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-Open%20Notebook-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/parthivsm/devstral)
[![Model](https://img.shields.io/badge/Model-Devstral%20Small%202%2024B-ff6b35?style=for-the-badge)](https://huggingface.co/unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF)
[![License](https://img.shields.io/badge/License-Apache%202.0-4fe3c1?style=for-the-badge)](#license)

**Run it now → https://www.kaggle.com/code/parthivsm/devstral**

---

## What this gives you

A fully functional, **free, self-hosted AI coding assistant** you can plug into
Claude Code, Hermes, OpenWebUI, Cursor (via OpenAI-compatible base URL), or any
HTTP client — powered by Devstral Small 2 running on Kaggle's free GPU quota.

- **Model:** Devstral Small 2, 24B parameters (Mistral AI × All-Hands AI)
- **SWE-bench:** ~68% (verified coding benchmark)
- **Context:** up to 65,536 tokens (default 49,152 for safety on 2×T4)
- **Vision:** analyze screenshots, stack traces, diagrams, UI mockups
- **Quantization:** Unsloth Dynamic Q4_K_XL (best quality/size for 32 GB VRAM)
- **License:** Apache 2.0 — commercial use OK
- **Cost:** $0 — Kaggle free GPU (T4 ×2)

## How it works

```
Kaggle (2×T4) ──► Ollama (multi-GPU, flash attention, q4_0 KV cache)
                    ──► FastAPI proxy (bearer-token auth, streaming + vision passthrough)
                          ──► Cloudflare tunnel (public HTTPS URL)
                                ──► your client (Claude Code / Hermes / curl / OpenWebUI)
```

1. **Check GPUs** — confirm 2× T4 are attached.
2. **Install** Ollama + proxy deps (FastAPI, uvicorn, httpx).
3. **Download** the GGUF (~14 GB) from HuggingFace with `hf_transfer`.
4. **Write a Modelfile** with a baked-in expert coding system prompt + tunable
   `NUM_CTX`.
5. **Start Ollama** with multi-GPU spread, flash attention, q4_0 KV cache.
6. **Verify** 100% GPU load (no CPU spill).
7. **Create an authenticated proxy** — bearer token, streaming passthrough,
   vision passthrough. Personality lives in the Modelfile, not the proxy.
8. **Start the proxy** on port 8001.
9. **Open a Cloudflare tunnel** → public HTTPS URL.
10. **Print config** — paste straight into Claude Code / Hermes.
11. **Test streaming** and **vision**.

## Quick start

1. Open the notebook on Kaggle:
   **https://www.kaggle.com/code/parthivsm/devstral**
2. **Settings → Accelerator → GPU T4 ×2** (required).
3. Run all cells top to bottom.
4. Copy the printed `apiUrl` + `apiKey` + `model` into your client.

Example — Claude Code:
```bash
claude config set api-url  https://<your-tunnel>.trycloudflare.com/v1
claude config set api-key   <printed-token>
claude config set model     devstral-small-2:latest
```

Example — any OpenAI-compatible client:
```python
from openai import OpenAI
client = OpenAI(base_url="https://<tunnel>.trycloudflare.com/v1", api_key="<token>")
r = client.chat.completions.create(
    model="devstral-small-2:latest",
    messages=[{"role": "user", "content": "Write a Python one-liner that flattens a nested list."}],
)
print(r.choices[0].message.content)
```

## Tuning

- **Context:** `NUM_CTX = 49152` is the safe default. Bump to `65536` only after
  cell 5b confirms 100% GPU (no CPU spill).
- **Personality:** edit `SYSTEM_PROMPT` in cell 4 only — it is baked into the
  Modelfile, so every client (Hermes, OpenWebUI, Claude Code, curl) gets the
  same behaviour automatically.
- **Vision:** pass `image_url` content blocks — the proxy forwards them straight
  to Devstral. Works with screenshots, diagrams, error images.

## Keep-alive (Kaggle idles after ~20 min)

```python
import requests, time
while True:
    requests.get(public_url + '/health', headers={'Authorization': f'Bearer {API_TOKEN}'})
    time.sleep(600)
```

## Reconnect after a kernel restart

Re-run from cell 5b onward — the model download is cached on disk.

## Requirements

- Kaggle account with **GPU T4 ×2** accelerator enabled (free tier)
- ~14 GB disk for the GGUF (Kaggle gives ~20 GB working space)
- ~32 GB VRAM total across the two T4s

## Security notes

- The proxy uses **bearer-token auth** with `hmac.compare_digest` (constant-time).
- The Cloudflare tunnel URL is **unlisted** but not secret — treat the token as
  the real secret and rotate it per session (it is generated with
  `secrets.token_urlsafe(32)`).
- Nothing is persisted beyond the Kaggle session; the model and tunnel die with
  the kernel.

## Why Devstral?

Devstral is built for **agentic software engineering**: multi-file edits,
debugging, code review, system design, with vision support for screenshots and
stack traces. Apache 2.0 means you can use it commercially, and the Unsloth
Dynamic Q4_K_XL quant keeps quality high while fitting on free T4s.

## License

Apache 2.0 (model). Notebook code: MIT.

---

**Keywords:** free AI API · free AI coding assistant · Kaggle GPU · Devstral ·
Mistral AI · All-Hands AI · Ollama · Cloudflare tunnel · OpenAI compatible ·
self-hosted LLM · 2x T4 · vision LLM · coding LLM · SWE-bench · Claude Code
alternative · Hermes agent · OpenWebUI · Apache 2.0 LLM · free GPU inference
