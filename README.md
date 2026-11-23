# Aider Bangla — টার্মিনালে বাংলায় AI কোডিং

Bangla-first Aider setup, built on **Aider-AI/aider**.

- **Original repo:** https://github.com/Aider-AI/aider (aider is AI pair programming in your terminal)

## কী আছে / What is inside

- `.aider.conf.yml` — copy into your project folder. Uses the free local Ollama model `ollama/qwen2.5-coder:7b` (from ollama-bangla), `diff` edit format, and auto-commits OFF so nothing is committed without your review.
- `PROMPT-BN.md` — Bangla prompt templates for new features and bug fixes.

## যা ঠিক করা হয়েছে / What was fixed

- Upstream's README examples all use paid models (`aider --model deepseek --api-key ...`, Claude, o3-mini). This config switches to a **free local model** and disables auto-commits — upstream defaults would commit every AI edit to git automatically.
- Adds Bangla prompt templates — upstream has no Bangla guidance.

## ব্যবহার / How to use

```bash
# 1. Install (from the upstream README)
python -m pip install aider-install
aider-install

# 2. Start Ollama with the coder model
ollama pull qwen2.5-coder:7b

# 3. In your project folder (with .aider.conf.yml copied there)
aider
```

Then write your task in Bangla — see `PROMPT-BN.md` for templates.
