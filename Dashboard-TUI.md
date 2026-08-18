🇮🇹 Italiano · [🇬🇧 English](TUI-Dashboard)

<sub>Generated from [`README-it.md`](https://github.com/nispa/tsuka/blob/main/README-it.md) — edit that file in the repository, not this page.</sub>

---

## 🖥️ TUI Interattiva a Schermo Intero (Dashboard)

Oltre alla modalità classica a riga di comando REPL, TSUKA include un'interfaccia terminale grafica completa (TUI):

```bash
npm run tui
# oppure con il binario globale:
tsuka --tui
```

### ✨ Funzionalità della Dashboard TUI:
* **Double-Buffering Differenziale a Zero-Sfarfallio**: Aggiornamenti a 0ms di latenza visiva, box drawing ANSI sicuro e protezione contro l'auto-wrapping del terminale.
* **Telemetria di Inferenza in Tempo Reale (`InferenceTelemetryWidget`)**: Elimina l'attesa cieca durante l'inferenza locale monitorando:
  * `⚡ PREFILL`: Ingestione del prompt nella KV Cache; il conteggio token è marcato come stima (`~N tok est.`) finché il backend non comunica la dimensione esatta.
  * `🌊 DECODE`: Velocità di generazione misurata sulla sola finestra di decode (prefill escluso) e **TTFT** (*Time to First Token*) in millisecondi.
  * `📊 Stato Latente & Logits`: Barra di confidenza `[████████░░] 94%` e top candidati — mostrati **solo** se il backend restituisce davvero i logprobs.
* **Workspace File Explorer & Modale di Anteprima Codice**:
  * Albero dei file in tempo reale con icone per estensione (`📁`, `🟦 TS`, `🟨 JS`, `⚙️ JSON`, `📝 MD`, `🧪 Test`, `🔒 Secrets`).
  * Esplorazione dell'albero con **`→`** per entrare in una cartella e **`←`** (o la riga `.. (up)`) per tornare indietro; il titolo del pannello mostra il percorso corrente e la navigazione non può uscire dalla workspace jail.
  * Premendo **`Enter`** (o doppio clic) si apre la cartella selezionata, oppure — su un file — il **Workspace File Viewer Modal** con numeri di riga formattati, scroll fluido e scorciatoia per copiare/incollare.
  * Premendo **`i`** o **`Space`** si incolla nel prompt il percorso selezionato completo di cartelle (es. `src/tui/app.ts`).
* **Input Multi-linea & Preservazione Incollamento**:
  * **`Shift+Enter`** / **`Ctrl+J`** / **`Alt+Enter`** inserisce una nuova riga senza inviare prematuramente.
  * Box di input ad altezza elastica dinamica che si espande da 3 a 6 righe in base al contenuto.
  * Navigazione cursore 2D su più righe e supporto all'incollamento di blocchi di codice dal clipboard.
* **Filtro di Ricerca Tool Interattivo**:
  * Nella scheda **`F2`** Tools, digitando direttamente o premendo `/` è possibile filtrare in tempo reale tutti i 27 tool nativi, i tier di sicurezza (`SAFE`, `RESTRICTED`, `DANGEROUS`) e le esecuzioni passate.
* **Esportazione Sessione in Markdown**:
  * Digitando `/export` o `/save` l'intera sessione (chat, ragionamenti e chiamate tool) viene esportata in `exports/session-<timestamp>.md`.
* **Motore di Layout Configurabile (`F7` / `/layout`)**:
  * Selezione dinamica dei preset (*Default Quadrant*, *Wide Chat*, *Sidebar a Destra*, *Zen Focus*) e 5 palette colore curate (*Cyan*, *Neon*, *Amber*, *Matrix*, *Minimal*).
* **Parità Completa dei Comandi Slash nella TUI**:
  * `/goal <obiettivo>`: Esegue workflow dell'orchestratore multi-agente autonomo direttamente in chat.
  * `/team <team> "<task>"`: Esegue pipeline di team collaborativi multi-agente.
  * `/call @agente1 @agente2 "<argomento>"`: Tavola rotonda e dibattito multi-agente in conferenza.
  * `/runs` e `/blackboard`: Ispezione dei log dei workflow recenti e delle note condivise sulla lavagna di sessione.
  * `/provider`, `/models`, `/benchmark`: Cambio rapido del server LLM, selettore modelli e suite di capability fingerprinting.
  * `/copy`: Copia l'ultima risposta dell'assistente direttamente negli appunti di sistema.
* **Supporto Completo del Mouse (SGR 1006)**:
  * Scorrimento con rotellina del mouse su Chat, File Explorer e Tools.
  * Click sulle tab (`Chat` / `Tools`), click sui file per incollare il nome nel prompt, click sul box di input per mettere a fuoco.
* **Dialoghi Modali per il Ciclo di Vita**:
  * **Rinnovo Timeout**: Quando il modello riflette a lungo (es. 2 min), un modale ti chiede se concedere altro tempo (+2m, illimitato, interrompi).
  * **Estensione Round Tool**: Quando si raggiunge il limite di esecuzioni consecutive dei tool, un modale ti permette di aggiungere altri cicli (+15 round, concludi, ferma).
* **Auto-Calibrazione del Contesto del Modello**: Rileva automaticamente i limiti del context window via `detectContextWindow` all'avvio e ad ogni cambio modello (`F6` / `/models`).
* **Telemetria di Inferenza Misurata**: TTFT, velocità di decode (prefill escluso dalla finestra) e velocità di ingestione del prompt sono misurati dentro il loop di streaming, mai sintetizzati. Confidenza del token e candidati alternativi compaiono solo se il backend restituisce davvero i logprobs (`"inferenceLogprobs": true` in `tsuka.config.json`, disattivo di default); se il backend rifiuta il parametro, la degradazione viene loggata e la richiesta ripetuta senza.
* **Tasti Funzione & Guida Rapida**:
  * `F1`: Vista Chat · `F2`: Vista Tools · `F3`: Selettore Agenti · `F4`: Selettore Team · `F5`: Ispettore Memoria · `F6`: Cambio Modello · `F12`: Elenco Comandi REPL.
  * `?` apre la guida solo quando il focus non è sul prompt: nel messaggio il punto interrogativo resta un carattere digitabile.
