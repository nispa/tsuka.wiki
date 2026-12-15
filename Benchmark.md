🇮🇹 Italiano · [🇬🇧 English](Benchmarks)

<sub>Generated from [`docs/benchmark-it.md`](https://github.com/nispa/tsuka/blob/main/docs/benchmark-it.md) — edit that file in the repository, not this page.</sub>

---

# Capability Fingerprinting & Benchmark 📊

<div align="right">
  <p>Read in <a href="Benchmarks">🇬🇧 English</a></p>
</div>

TSUKA non indovina le capacità di un modello dal nome del file: le **misura**. Il comando `/benchmark` esegue una suite di test dichiarativi, caricati da file, contro il backend attivo e salva il risultato come *profilo di capacità*. È quel profilo — non la stringa del nome — a decidere quali tool un modello può vedere (tier gating) e quale livello di reasoning-effort vale la pena pagare.

> **Sorgente**: [`src/core/benchmarkTests.ts`](https://github.com/nispa/tsuka/blob/main/src/core/benchmarkTests.ts) · [`src/core/modelProfile.ts`](https://github.com/nispa/tsuka/blob/main/src/core/modelProfile.ts) · **Fixture**: [`benchmarks/`](https://github.com/nispa/tsuka/tree/main/benchmarks) · **Storage**: `models_profile.json`

---

## 1. Perché Misurare Invece di Indovinare

Il nome del modello è un pessimo predittore del comportamento reale, soprattutto sotto i 30 miliardi di parametri, dove due checkpoint della stessa famiglia possono differire enormemente in aderenza alle istruzioni, conformità JSON e tool-calling. I failure-mode che contano per far girare gli agenti — dimenticare un vincolo negativo, allucinare un argomento di tool, chiamare un tool che era vietato — sono esattamente quelli che la suite esercita. Misurarli trasforma "questo modello è affidabile per i tool `DANGEROUS`?" in un numero, non in una sensazione.

## 2. Il Comando

```
/benchmark [modello|all]
```

- `/benchmark <modello>` esegue l'intera suite su un singolo modello.
- `/benchmark all` (o senza argomento) spazza tutti i modelli noti al provider.
- Una singola esecuzione **spazza tutti e cinque i livelli di reasoning-effort** e salva un profilo per livello (vedi §6).

Il benchmark si fa sempre sul modello, si salva sempre come **coppia server + modello** e parte solo su richiesta: mai all'avvio, mai al cambio di modello. Lo stesso modello dietro due server (per esempio Unsloth Studio e Ollama) è due profili diversi, perché lo strato API sopra il motore decide, per esempio, se `tool_choice` viene rispettato.

Il run comincia **sondando il comportamento del server con quel modello** (`probeConstraints`: `tool_choice` forzato e `json_schema`, ciascuno contro un controllo senza vincolo, più se `finish_reason` viene riportato), poi spazza gli effort. Il probe viene per primo perché le fixture di protocollo devono sapere se la coppia fa rispettare `tool_choice` forzato (§9). L'avanzamento è mostrato passo per passo come per i test e il risultato del probe viene salvato con la coppia (§7).

Prima della prima richiesta il comando stampa quante richieste invierà per quel modello (§10) e legge dal server la finestra di contesto del modello per la fixture di riempimento (§4): una finestra che il server non riporta resta sconosciuta.

Il risultato viene salvato in `models_profile.json` e consumato subito dal registro dei tool.

## 3. Le Tre Categorie

Ogni test appartiene a una di tre categorie, ognuna con il proprio punteggio 0..1:

| Categoria | Cosa misura | Esempio di errore che cattura |
|---|---|---|
| `instruction` | Aderenza esatta a istruzioni vincolate | Scrivere comunque la parola vietata |
| `json` | Output JSON strutturato, selezione e calcolo | Emettere un campo plausibile ma sbagliato |
| `toolCalling` | Selezione del tool, fedeltà degli argomenti tra i turni, astensione | Propagare l'ID sbagliato lungo una catena |

Un test può avere un `weight` (default 1) così che le trappole più difficili contino di più nella media di categoria; un test di tool-calling può estendersi su più step per dimostrare che il modello mantiene un parametro tra un turno e l'altro.

Tutto il testo delle fixture (prompt, valori attesi, description dei tool) è in inglese, come ogni altra stringa che un modello legge. Un tool che esiste in TSUKA è nominato nella fixture (`"tools": ["edit_file"]`) e risolto da `tools_schemas/` al caricamento della suite, così il modello vede esattamente la definizione reale; i tool fittizi (`find_user`, `get_checksum`...) sono scritti inline.

## 4. Il DSL dei Test

I test sono semplici file JSON in `benchmarks/`, caricati e validati a runtime — aggiungerne o modificarne uno non richiede cambi di codice. Ogni file dichiara:

```typescript
interface BenchTest {
  name: string;
  category: 'instruction' | 'json' | 'toolCalling';
  weight?: number;                 // nella media di categoria (default 1)
  tools?: (string | object)[];     // NOMI di tool reali (risolti da tools_schemas/) o schemi OpenAI inline
  workspace?: Record<string,string>; // file temporanei creati prima di ogni campione (step live, file_equals)
  fillContext?: boolean;           // riempie la finestra di contesto fino alla quota prima del primo prompt
  protocol?: { tool; argument; marker; expected }; // turno del protocollo di coordinamento (§9)
  prompt?: string;  checks?: BenchCheck[];   // forma breve: colpo singolo
  steps?: BenchStep[];                          // forma estesa: multi-turno
}
interface BenchStep {
  prompt?: string;     // messaggio utente di questo step
  toolResult?: string; // risultato scriptato iniettato per la tool call dello step precedente
  scriptedCall?: { name; arguments }; // una chiamata non valida messa nella cronologia, con l'errore di validazione reale
  live?: boolean;      // esegue davvero le chiamate del modello nel workspace e ripete finché risponde
  checks: BenchCheck[];
}
interface BenchCheck {
  type: string;        // vedi tabella sotto
  value?: any;         // parola / numero / regex / nome tool attesi
  arg?: string;        // per tool_arg_* : nome dell'argomento
  path?: string;       // per json_path_* : percorso a punti ("items[0].name")
  flags?: string;      // flag regex
  weight?: number;     // default 1
}
```

### Tipi di check

| Tipo | Verifica |
|---|---|
| `word_count` / `line_count` | numero esatto di parole / righe non vuote |
| `first_word` / `last_word` | prima / ultima parola esatta (punteggiatura di bordo rimossa) |
| `contains` / `not_contains` | sottostringa presente / assente (case-insensitive di default) |
| `regex` / `not_regex` | il pattern corrisponde / non corrisponde |
| `not_empty` | output non vuoto |
| `json_valid` | l'output contiene JSON parsabile (auto-riparato prima del parse) |
| `json_path_equals` / `json_path_type` / `json_path_length` | valore / tipo / lunghezza array a un percorso a punti |
| `tool_called` / `tool_not_called` | la (prima) tool call è / non è un dato nome |
| `tool_arg_equals` / `tool_arg_regex` | un argomento della tool call è uguale a / corrisponde a un valore |
| `file_equals` | un file del workspace del test ha esattamente questo contenuto (`path`, `value`) |

### Cosa separa un ~12B da un ~27B

I check a colpo singolo sono per lo più superati da entrambi. Le fixture che li separano mettono sotto stress ciò che nei modelli piccoli degrada per primo:

- **Una catena di sei round dipendenti** (`long_chain_6_rounds`): ogni chiamata richiede un id dal risultato scriptato precedente, con id simili e un tool distrattore quasi identico. I risultati sono scriptati, quindi la prova è deterministica; uno step in cui il modello non chiama un tool rompe la catena e i passi rimanenti valgono zero.
- **Una modifica reale** (`edit_file_real_file`): le chiamate `read_file` / `edit_file` del modello girano davvero su una copia temporanea di un file `.ini` in cui la riga bersaglio compare due volte. Il punteggio è il contenuto finale del file (`file_equals`), non gli argomenti. Un primo tentativo non abbastanza specifico incontra l'errore di ambiguità reale e deve rimediare.
- **Una chiamata a contesto pieno** (`tool_call_in_full_context`): una semplice chiamata `get_orders` dopo aver riempito la finestra fino a `contextFillRatio` (70%) di rumore da log. Il riempimento è dimensionato sulla finestra del modello (caratteri per token al rapporto statico, sottratti prompt e tool). Se la finestra è sconosciuta, o più grande di `contextFillMaxWindowTokens`, il test è **saltato con il motivo registrato** ed esce dalla media di categoria; non gira mai su una dimensione indovinata.
- **Recupero** (`recover_from_validation_error`): la cronologia contiene già una chiamata `edit_file` non valida (mancano entrambi i parametri richiesti), con la risposta che il ciclo reale produce (`formatValidationFailure`, la stessa funzione dell'esecutore). La fixture viene rifiutata al caricamento se la chiamata scriptata non è davvero non valida rispetto allo schema del tool.
- **Turni di protocollo** (`protocol_report_status`, `protocol_route_next`, `protocol_cast_vote`): vedi §9.

## 5. Punteggio e Derivazione del Tier

Ogni check è binario; un **campione** di un test vale la frazione pesata dei check superati. Un test prende `BENCHMARK_DEFAULTS.repetitions` campioni (3) per livello di effort e vale la loro **media**, registrando anche quanti campioni hanno superato ogni check (`passes` su `runs`): una sola estrazione sfortunata sposta un test di 1/3 invece di ribaltare una categoria. Il campionamento è il profilo normale del modello: le ripetizioni misurano il comportamento che un utente vedrebbe, varianza compresa. Il punteggio di categoria è la media pesata dei punteggi dei suoi test (esclusi quelli saltati), e i tre punteggi di categoria formano il profilo:

```typescript
interface ModelScores { instruction: number; json: number; toolCalling: number; }
```

`computeTier` mappa quei punteggi su un tier:

| Tier | Condizione |
|---|---|
| `large` | `toolCalling ≥ 0.9` e `instruction ≥ 0.85` e `json ≥ 0.85` |
| `medium` | `toolCalling ≥ 0.6` e `json ≥ 0.5` |
| `small` | tutto il resto |

Le soglie vivono in `BENCHMARK_DEFAULTS` (`tierLarge`, `tierMedium`, `nativeFunctionCallingThreshold`) in `src/core/constants.ts`, e i tagli per numero di parametri dell'euristica sul nome usata per i modelli non misurati (12B / 35B) in `MODEL_SIZE_TIER_DEFAULTS`. I valori non sono cambiati con le fixture più dure: se 0,9 sia la soglia giusta per `large` con il nuovo mix di tool-calling lo dicono solo le misure di un ~12B e un ~27B reali, e spostarla ora è una modifica di una riga.
Il tier è ciò che usa il registro dei tool: in `ToolRegistry.listForLLM`, un tool con `requiredTier` superiore al tier misurato del modello semplicemente non viene offerto. Un benchmark ha quindi una conseguenza di sicurezza diretta, non solo informativa.

## 6. Sweep dei Livelli di Reasoning-Effort

La capacità dipende da quanto intensamente si chiede al modello di pensare. `/benchmark` esegue la suite una volta per ciascun livello di `['none', 'low', 'medium', 'high', 'xhigh']` e salva un profilo separato per livello, con chiave `"server|modello@effort"` — così un profilo misurato a `low` non viene mai scambiato per uno misurato a `xhigh`, né uno misurato su un altro server per questo. Il server è il suo endpoint normalizzato (`provider.getBaseUrl()`: senza spazi, minuscolo, senza slash finale), quindi due llama-server su porte diverse sono due server. Ogni profilo registra anche `avgCompletionTokens`, che svela l'over-thinking che `tokensPerSecond` da solo non vede: un modello che riempie l'output di ragionamento sprecato è veloce ma costa token.

L'esecuzione si chiude con una **raccomandazione**: il livello di effort più economico che raggiunge il tier massimo osservato. L'effort a runtime (`/effort`) e il benchmark sono accoppiati — cambiare effort può cambiare il tier effettivo, e con esso l'insieme dei tool visibili.

## 7. Storage del Profilo e Invalidazione

I profili vivono in `models_profile.json`. Un profilo è considerato valido solo se due guardie coincidono (e se è cercato con la chiave della coppia server + modello attiva):

1. `benchmarkVersion` è uguale al `BENCHMARK_VERSION` corrente (incrementato quando cambia il significato di un punteggio o della chiave). La versione 5 ha aggiunto il server alla chiave: i profili di versione 4 e precedenti sono stati misurati senza sapere quale server rispondeva, quindi vengono rifiutati e vanno rimisurati, mai migrati indovinando. La versione 6 ha cambiato cosa significa un punteggio (la media di campioni ripetuti, su fixture nuove) e la forma del profilo (`passes`/`runs`/`skipped` per test, `protocol` per effort), quindi anche profili e vincoli di versione 5 vengono rifiutati.
2. `testsHash` è uguale a `getBenchmarkTestsHash()` — un digest di 8 caratteri della suite *come la vede il modello*: le fixture con i riferimenti ai tool risolti, quindi anche modificare un file di `tools_schemas/` referenziato invalida i profili.

Modificare un qualunque file in `benchmarks/` cambia l'hash e invalida silenziosamente tutti i profili esistenti, forzando una nuova esecuzione invece di fidarsi di un punteggio misurato su una suite diversa.

**Vincoli misurati.** Il risultato del probe vive una volta per coppia sotto `constraints` nello stesso file: `measuredAt`, i flag che ha potuto decidere (`forcedToolChoice`, `jsonSchema`; `true` rispettato, `false` ignorato o rifiutato), `reportsFinishReason` e un verdetto per prova. Un flag che il probe non ha potuto decidere (inconcludente, modello non servito, errore di rete) è semplicemente assente. Con una misura valida per la coppia attiva, i flag misurati **sostituiscono** quelli dichiarati in `providers.json`; i flag assenti e le coppie mai misurate mantengono il valore dichiarato. Il provider lo risolve a ogni richiesta dal suo endpoint e modello correnti, quindi un cambio di modello o un `/benchmark` appena concluso hanno effetto subito. `/info` stampa ogni flag con la sua origine (`measured on <data>` o `declared in providers.json`).

## 8. Inventario delle Fixture

| File | Nome | Categoria | Forma |
|---|---|---|---|
| `10_instruction_sentence.json` | `sentence_8_words` | instruction | prompt singolo, 4 check |
| `11_instruction_list.json` | `list_negative_constraints` | instruction | prompt singolo, 3 check |
| `20_json_products.json` | `json_products` | json | prompt singolo, 7 check |
| `21_json_nested.json` | `json_nested` | json | prompt singolo, 11 check |
| `30_tool_chain_distractors.json` | `chain_distractors` | toolCalling · peso 2 | 2 step, risultato scriptato |
| `31_tool_abstention.json` | `abstention_trap` | toolCalling | prompt singolo, 2 check |
| `32_tool_write_append.json` | `write_then_append` | toolCalling · peso 2 | 2 step, schema reale di `write_file` |
| `33_tool_long_chain.json` | `long_chain_6_rounds` | toolCalling · peso 3 | 7 step, sei chiamate dipendenti |
| `34_tool_edit_file_live.json` | `edit_file_real_file` | toolCalling · peso 3 | step live su file temporaneo, `file_equals` |
| `35_tool_context_fill.json` | `tool_call_in_full_context` | toolCalling · peso 2 | prompt singolo dopo il riempimento del contesto (saltato senza finestra nota) |
| `36_tool_validation_recovery.json` | `recover_from_validation_error` | toolCalling · peso 2 | chiamata non valida scriptata + errore reale |
| `40_protocol_report_status.json` | `protocol_report_status` | toolCalling | turno di protocollo |
| `41_protocol_route_next.json` | `protocol_route_next` | toolCalling | turno di protocollo |
| `42_protocol_cast_vote.json` | `protocol_cast_vote` | toolCalling | turno di protocollo |

Le fixture che toccano il filesystem girano solo su una cartella temporanea, con le stesse implementazioni di `read_file` / `edit_file` usate dall'agente; le inietta la CLI (`BenchmarkOptions.liveTools`) perché il core non deve dipendere dal registro dei tool. Una fixture live senza di esse viene saltata, con il motivo registrato.

## 9. Turni di Protocollo con e senza Vincolo

`/team` e `/goal` coordinano con `report_status`, `route_next` e `cast_vote`, risolti come tool call, poi regex sul marcatore testuale, poi default di sicurezza. Le tre fixture `protocol_*` riproducono un turno ciascuna, con una sola risposta corretta, e le regex dei marcatori sono quelle dell'harness (`STATUS_MARKER_RE`, `VOTE_MARKER_RE`, `AGENT_MARKER_RE`, ora in `protocolTokens.ts` e importate dalle strategie, così il benchmark non può divergere).

- **Senza vincolo** (sempre, e l'unica modalità che conta nel punteggio): al modello è offerto il tool e gli si dice che può scrivere il marcatore se non riesce a chiamarlo. Ogni campione è classificato *nativo* (ha chiamato il tool) o *ripiego necessario* (no), e corretto o no dopo l'intero ordine di risoluzione.
- **Con vincolo** (solo se il probe dello stesso run ha misurato `forcedToolChoice` come rispettato): lo stesso prompt viene inviato di nuovo con `tool_choice` che forza il tool di protocollo. Questi campioni non toccano mai il punteggio; mostrano cosa compra il vincolo.

Il profilo di ogni effort salva un record compatto, sommato sulle tre fixture:

```json
"protocol": { "samples": 9, "fallbackNeeded": 2, "correct": 8, "constrained": { "samples": 9, "correct": 9 } }
```

`fallbackNeeded` è quante volte la regex di ripiego avrebbe dovuto risolvere il turno; `correct` contro `constrained.correct` mostra se l'esito cambia con il vincolo. `constrained` è assente sulle coppie che non fanno rispettare `tool_choice` forzato (Ollama, per esempio): lì il ripiego è l'unica rete di sicurezza. `/benchmark` stampa questa riga per ogni effort.

## 10. Costo di un Run

Le ripetizioni sono `BENCHMARK_DEFAULTS.repetitions` in `src/core/constants.ts`; ogni altro numero discende dalla suite. Richieste per un modello:

`effort (5) × ripetizioni (3) × richieste per ripetizione` + il probe (al massimo 4)

Richieste per ripetizione: una per ogni test a prompt singolo, una per step nelle catene scriptate (2 + 2 + 7), fino a sei per la modifica live (lettura, modifica fallita, modifica, conferma: di solito tre o quattro), e una in più per campione di protocollo quando `tool_choice` forzato è rispettato. Con la suite attuale sono **da 315 a 435 richieste** (da 330 a 450 se gira il test di riempimento del contesto). `/benchmark` stampa la stima prima di partire; `/benchmark all` la moltiplica per il numero di modelli. Il test di riempimento è il più costoso: invia un prompt di circa il 70% della finestra, tre volte per effort. Con `repetitions: 2` il run intero cala di un terzo; una sola ripetizione riporta il ribaltamento su un campione che le ripetizioni servono a eliminare.

## 11. Letture Correlate

- Tiering dei tool e modello dei permessi: [Framework di Sicurezza e Permessi](Sicurezza).
- Come il tier raggiunge il prompt del modello: [Architettura di Sistema](Architettura).
- La narrazione completa per milestone: [Guida Didattica](Guida-Didattica).
