🇮🇹 Italiano · [🇬🇧 English](Quickstart)

<sub>Generated from [`README-it.md`](https://github.com/nispa/tsuka/blob/main/README-it.md) — edit that file in the repository, not this page.</sub>

---

## ⚡ Guida Rapida

```bash
git clone https://github.com/nispa/tsuka.git
cd tsuka
npm install
npm run build
npm link                 # Rende disponibile il comando globale `tsuka`

tsuka init --preset core # Inizializza il workspace con il roster di base
npm run tui              # Avvia la TUI a schermo intero (o: tsuka --tui)
# Oppure la classica CLI REPL:
tsuka
```

> [!TIP]
> Assicurati che un backend locale sia attivo (`ollama serve`, `llama-server`, Unsloth Studio) oppure inserisci `OPENROUTER_API_KEY` nel file `.env`.

---

## 🚀 Installazione & Setup

```powershell
# Opzione A: Ollama (Consigliato per modelli locali 7B–14B)
ollama serve && ollama pull qwen2.5-coder:7b

# Opzione B: llama.cpp
llama-server -m models/qwen2.5-coder-7b.gguf --port 8080

# Opzione C: OpenRouter (Cloud)
echo "OPENROUTER_API_KEY=la_tua_chiave" >> .env
```

```powershell
npm run build
npm link               # Registra `tsuka` a livello globale
tsuka --tui            # Avvia la dashboard a schermo intero
```

Inizializza workspace dedicati con roster specifici:

```powershell
tsuka init                         # Procedura guidata interattiva
tsuka init --preset core           # Roster essenziale (14 personaggi, 4 team)
tsuka init --preset full           # Roster completo (24 personaggi, 21 ruoli, 10 team)
tsuka init --pack osint,devops     # Aggiunge pack dedicati
```

---
