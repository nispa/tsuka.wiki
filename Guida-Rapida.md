🇮🇹 Italiano · [🇬🇧 English](Quickstart)

<sub>Generated from [`README-it.md`](https://github.com/nispa/tsuka/blob/main/README-it.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Guida Rapida in 60 Secondi

```bash
# 1. Clona, installa e builda (non ancora pubblicato su npm)
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link        # crea il comando globale `tsuka`

# 2. Inizializza il workspace con il preset core degli agenti
tsuka init --preset core

# 3. Avvia in modalità CLI REPL
tsuka

# 4. Oppure avvia la Dashboard Interattiva a Schermo Intero (TUI)
npm run tui
# oppure: tsuka --tui
```
*Assicurati che sia avviato Unsloth Studio, llama-server o Ollama, oppure configura la tua `OPENROUTER_API_KEY` nel file `.env`.*

## 🚀 Installazione e Setup

### Prerequisiti

```powershell
# 1. Installa Ollama
#    https://ollama.com/
ollama serve

# 2. Scarica un modello
ollama pull qwen2.5-coder:7b
```

### Modalità Sviluppo

```powershell
# 1. Clona e installa
git clone https://github.com/tuo-utente/tsuka.git
cd tsuka
npm install

# 2. Avvia in modalità sviluppo
npm run dev

# 3. (Opzionale) Fai il benchmark del modello per la migliore selezione tool
/benchmark

# 4. Inizia a chattare o:
/call @tuvok, @deanna_troi
```

### Build di Produzione

```powershell
npm run build
npm start
```

### Installazione come Comando Globale (`tsuka`)

Per lanciare TSUKA da qualsiasi finestra PowerShell senza `npm run dev`:

```powershell
npm run build
npm link        # crea il comando globale `tsuka` (shim nel PATH)
tsuka           # avvialo da qualunque cartella
```

Dopo una modifica ai sorgenti, aggiorna il comando globale con `npm run build`. Per disinstallare: `npm unlink -g tsuka`.

### Inizializzare una Workspace (`tsuka init`)

```powershell
tsuka init                          # interattivo: chiede quale preset
tsuka init --preset core            # roster essenziale (14 personaggi, 4 team)
tsuka init --preset full            # tutti i ruoli, tratti, personaggi e team
tsuka init --pack osint,devops      # aggiunge pack extra sopra il preset
tsuka init --force                  # sovrascrive una `.tsuka/` esistente
```

Pack disponibili in [`presets/packs/`](https://github.com/nispa/tsuka/tree/main/presets/packs): `osint`, `content`, `devops`, `security`, `demo` — l'ultimo raccoglie stili comunicativi volutamente estremi come esempio didattico (un votante accondiscendente rende l'unanimità priva di significato).

`tsuka init` crea una cartella `.tsuka/` nella directory corrente con `memory/`, `workflow_logs/`, `output/` e le copie di `roles/`, `traits/`, `characters/` e `teams/` scelti, poi sonda i server LLM locali per scrivere una configurazione di partenza.

**Home dell'app vs workspace** ([`src/core/apphome.ts`](https://github.com/nispa/tsuka/blob/main/src/core/apphome.ts)): le risorse sono risolte in modo gerarchico.

1. Se nella cartella da cui lanci `tsuka` esiste `.tsuka/<risorsa>`, vince quella — così un progetto inizializzato con `tsuka init` ha il suo roster e la sua memoria.
2. Altrimenti si ricade sulla **home dell'app**: la cartella di installazione, oppure `TSUKA_HOME` se quella variabile d'ambiente è impostata.

Il *workspace* è sempre la cartella da cui lanci `tsuka`: è lì che operano i file tool degli agenti (read/write/edit/grep) con i path relativi. Puoi quindi fare `cd` in qualsiasi progetto e far lavorare gli agenti su di esso — con roster e memoria condivisi di default, oppure locali al progetto dopo `tsuka init`.
