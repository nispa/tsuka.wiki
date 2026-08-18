🇬🇧 English · [🇮🇹 Italiano](Guida-Rapida)

<sub>Generated from [`README.md`](https://github.com/nispa/tsuka/blob/main/README.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Quickstart (60 seconds)

```bash
# 1. Clone, install and build (not published on npm yet)
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link        # creates the global `tsuka` command

# 2. Initialize your workspace with the core agent preset
tsuka init --preset core

# 3. Launch in CLI REPL mode
tsuka

# 4. Or launch in Interactive Full-Screen Dashboard (TUI) mode
npm run tui
# or: tsuka --tui
```
*Make sure Unsloth Studio, llama-server or Ollama is running, or set your `OPENROUTER_API_KEY` in `.env`.*

## 🚀 Installation & Setup

### Prerequisites

```powershell
# 1. Install Ollama
#    https://ollama.com/
ollama serve

# 2. Pull a model
ollama pull qwen2.5-coder:7b
```

### Development Mode

```powershell
# 1. Clone & install
git clone https://github.com/your-username/tsuka.git
cd tsuka
npm install

# 2. Run development mode
npm run dev

# 3. (Optional) Benchmark your model for the best tool selection
/benchmark

# 4. Start chatting or:
/call @tuvok, @deanna_troi
```

### Production Build

```powershell
npm run build
npm start
```

### Install as a Global Command (`tsuka`)

Run TSUKA from any PowerShell window without `npm run dev`:

```powershell
npm run build
npm link        # creates the global `tsuka` command (shim on your PATH)
tsuka           # launch from anywhere
```

After changing the source, refresh the global command with `npm run build`. To uninstall: `npm unlink -g tsuka`.

### Initializing a Workspace (`tsuka init`)

```powershell
tsuka init                          # interactive: asks which preset
tsuka init --preset core            # essential roster (14 characters, 4 teams)
tsuka init --preset full            # every role, trait, character and team
tsuka init --pack osint,devops      # extra packs on top of the preset
tsuka init --force                  # overwrite an existing .tsuka/
```

Packs available in [`presets/packs/`](https://github.com/nispa/tsuka/tree/main/presets/packs): `osint`, `content`, `devops`, `security`, `demo` — the last one collects deliberately extreme communication styles as a teaching example (a compliant voter makes a unanimity vote meaningless).

`tsuka init` creates a `.tsuka/` folder in the current directory with `memory/`, `workflow_logs/`, `output/` and copies of the chosen `roles/`, `traits/`, `characters/` and `teams/`, then probes the local LLM servers to write a starting configuration.

**App home vs workspace** ([`src/core/apphome.ts`](https://github.com/nispa/tsuka/blob/main/src/core/apphome.ts)): resources are resolved hierarchically.

1. If `.tsuka/<resource>` exists in the folder you launched `tsuka` from, that one wins — so a project initialized with `tsuka init` gets its own roster and its own memory.
2. Otherwise it falls back to the **app home**: the installation folder, or `TSUKA_HOME` when that environment variable is set.

The *workspace* is always the folder you launch `tsuka` from: it's where the agents' file tools (read/write/edit/grep) operate with relative paths. So you can `cd` into any project and let the agents work on it — with a shared roster and memory by default, or a project-local one after `tsuka init`.
