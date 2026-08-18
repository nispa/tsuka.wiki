🇮🇹 Italiano · [🇬🇧 English](Quickstart)

<sub>Generated from [`README-it.md`](https://github.com/nispa/tsuka/blob/main/README-it.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Guida Rapida in 60 Secondi

```bash
# 1. Clona il repository e installa le dipendenze
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link             # Rende disponibile il comando globale `tsuka`

# 2. Inizializza il workspace con il roster di agenti base
tsuka init --preset core

# 3. Avvia l'interfaccia interattiva
npm run tui          # Dashboard grafica a schermo intero (o: tsuka --tui)
# Oppure la classica CLI REPL:
tsuka
```

> [!TIP]
> Assicurati che un server locale sia in esecuzione (es. `ollama serve`, `llama-server` o Unsloth Studio), oppure configura la tua `OPENROUTER_API_KEY` nel file `.env`.

---

## 🚀 Installazione e Setup

### 1. Prerequisiti

Avvia il tuo provider LLM locale o configura le chiavi cloud:

```powershell
# Opzione A: Ollama
ollama serve
ollama pull qwen2.5-coder:7b

# Opzione B: llama.cpp / llama-server
llama-server -m models/qwen2.5-coder-7b.gguf --port 8080

# Opzione C: Provider Cloud (OpenRouter)
echo "OPENROUTER_API_KEY=la_tua_chiave" >> .env
```

### 2. Installazione Globale del Comando (`tsuka`)

Esegui TSUKA da qualsiasi cartella in PowerShell, Bash o Zsh:

```powershell
npm run build
npm link             # Registra `tsuka` globalmente nel PATH di sistema
tsuka                # Avvia la REPL in qualunque directory
tsuka --tui          # Avvia la TUI a schermo intero ovunque
```

Dopo aver modificato il codice sorgente locale, aggiorna il binario con `npm run build`. Per disinstallare: `npm unlink -g tsuka`.

### 3. Inizializzazione Workspace (`tsuka init`)

Inizializza workspace dedicati per specifici progetti:

```powershell
tsuka init                         # Procedura guidata interattiva
tsuka init --preset core           # Roster essenziale (14 personaggi, 4 team)
tsuka init --preset full           # Roster completo (tutti i 24 personaggi, 21 ruoli, 10 team)
tsuka init --pack osint,devops     # Aggiunge pack specifici da presets/packs/
tsuka init --force                 # Sovrascrive una cartella .tsuka/ esistente
```

#### Workspace vs Cartella di Installazione

TSUKA risolve le risorse secondo una gerarchia rigorosa ([`src/core/apphome.ts`](https://github.com/nispa/tsuka/blob/main/src/core/apphome.ts)):
1. **Workspace `.tsuka/`**: Se presente nella cartella corrente, le impostazioni locali, i ruoli e la memoria del progetto hanno priorità.
2. **App Home Fallback**: In assenza di configurazione locale, fa riferimento alla directory globale di installazione (o a `$env:TSUKA_HOME`).
3. **Workspace Root Jail**: Tutte le operazioni sui file (`read_file`, `write_file`, `grep_search`) operano sempre in sicurezza all'interno della cartella di avvio.

---
