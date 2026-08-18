🇬🇧 English · [🇮🇹 Italiano](Guida-Rapida)

<sub>Generated from [`README.md`](https://github.com/nispa/tsuka/blob/main/README.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Quickstart in 60 Seconds

```bash
# 1. Clone the repository and install dependencies
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link             # Exposes the global `tsuka` command

# 2. Initialize workspace with the core agent roster
tsuka init --preset core

# 3. Launch interactive terminal interface
npm run tui          # Full-screen TUI dashboard (or: tsuka --tui)
# Or standard CLI REPL:
tsuka
```

> [!TIP]
> Ensure a local backend is running (e.g. `ollama serve`, `llama-server`, or Unsloth Studio), or add your `OPENROUTER_API_KEY` to `.env`.

---

## 🚀 Installation & Setup

### 1. Prerequisites

Download and start your preferred LLM provider:

```powershell
# Option A: Ollama
ollama serve
ollama pull qwen2.5-coder:7b

# Option B: llama.cpp / llama-server
llama-server -m models/qwen2.5-coder-7b.gguf --port 8080

# Option C: Cloud API (OpenRouter)
echo "OPENROUTER_API_KEY=your_key_here" >> .env
```

### 2. Global Command Installation

Run TSUKA from any directory in PowerShell, Bash, or Zsh:

```powershell
npm run build
npm link             # Registers `tsuka` globally on your PATH
tsuka                # Launch REPL anywhere
tsuka --tui          # Launch full-screen TUI anywhere
```

To refresh after local source modifications, run `npm run build`. To uninstall: `npm unlink -g tsuka`.

### 3. Workspace Initialization (`tsuka init`)

Initialize isolated project workspaces with tailored agent rosters:

```powershell
tsuka init                         # Interactive setup wizard
tsuka init --preset core           # Core roster (14 characters, 4 teams)
tsuka init --preset full           # Full roster (all 24 characters, 21 roles, 10 teams)
tsuka init --pack osint,devops     # Add specific domain packs from presets/packs/
tsuka init --force                 # Overwrite existing .tsuka/ directory
```

#### Workspace vs App Home

TSUKA resolves resources hierarchically ([`src/core/apphome.ts`](https://github.com/nispa/tsuka/blob/main/src/core/apphome.ts)):
1. **Workspace `.tsuka/`**: If present in the current launch directory, project-specific memory, characters, and configs take precedence.
2. **App Home Fallback**: Falls back to the global installation directory (or `$env:TSUKA_HOME`).
3. **Workspace Root**: Relative filesystem operations (`read_file`, `write_file`, `grep_search`) always anchor safely inside the launch folder.

---
