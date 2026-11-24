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

## 📄 License

MIT — use it however you like.
