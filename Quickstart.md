🇬🇧 English · [🇮🇹 Italiano](Guida-Rapida)

<sub>Generated from [`README.md`](https://github.com/nispa/tsuka/blob/main/README.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Quickstart

```bash
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link                 # Exposes the global `tsuka` command

tsuka init --preset core # Initialize workspace with the core agent roster
npm run tui              # Launch full-screen TUI (or: tsuka --tui)
# Or standard CLI REPL:
tsuka
```

> [!TIP]
> Ensure a local backend is running (`ollama serve`, `llama-server`, Unsloth Studio) or set `OPENROUTER_API_KEY` in `.env`.

---

## 🚀 Install & Setup

```powershell
# Option A: Ollama (Recommended for local 7B–14B models)
ollama serve && ollama pull qwen2.5-coder:7b

# Option B: llama.cpp
llama-server -m models/qwen2.5-coder-7b.gguf --port 8080

# Option C: OpenRouter (Cloud)
echo "OPENROUTER_API_KEY=your_key_here" >> .env
```

```powershell
npm run build
npm link               # Registers `tsuka` globally
tsuka --tui            # Launch full-screen TUI anywhere
```

Initialize isolated workspaces with tailored rosters:

```powershell
tsuka init                         # Interactive setup wizard
tsuka init --preset core           # Core roster (14 characters, 4 teams)
tsuka init --preset full           # Full roster (24 characters, 21 roles, 10 teams)
tsuka init --pack osint,devops     # Add domain packs
```

---
