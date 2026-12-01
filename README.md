# ⌨️ Aider Bangla

**AI pair programming in your terminal, in Bangla — free local model, nothing auto-committed.**

## ✨ Features

- `.aider.conf.yml` — copy into your project folder. Uses the free local model `ollama/qwen2.5-coder:7b`, `diff` edit format, and **auto-commits OFF** so nothing is committed without your review.
- `PROMPT-BN.md` — Bangla prompt templates for new features and bug fixes.

## 🚀 How to use

```bash
# 1. Install
python -m pip install aider-install
aider-install

# 2. Start Ollama with the coder model
ollama pull qwen2.5-coder:7b

# 3. In your project folder (with .aider.conf.yml copied there)
aider
```

Then write your task in Bangla — see `PROMPT-BN.md` for templates.

## ⚠️ Honest limits

- Needs Ollama running with the `qwen2.5-coder:7b` model — without it, the free local path does not work.
- The AI proposes edits as diffs; you review every change before it is applied. It can suggest wrong code — never accept blindly.
- A 7B local coder model is handy for small tasks, not a replacement for a senior developer on hard problems.

## 🇧🇩 বাংলা

**এইডার বাংলা — টার্মিনালে বাংলায় এআই কোডিং।**

- ফ্রি লোকাল মডেল দিয়ে চলে — পেইড key লাগে না
- অটো-কমিট বন্ধ — আপনার অনুমতি ছাড়া কিছুই কমিট হবে না
- বাংলায় কাজ লিখুন, `PROMPT-BN.md`-এর টেমপ্লেট দেখে নিন

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
