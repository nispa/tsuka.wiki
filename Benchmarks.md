🇬🇧 English · [🇮🇹 Italiano](Benchmark)

<sub>Generated from [`docs/benchmark.md`](https://github.com/nispa/tsuka/blob/main/docs/benchmark.md) — edit that file in the repository, not this page.</sub>

---

# Capability Fingerprinting & Benchmarks 📊

<div align="right">
  <p>Leggi in <a href="Benchmark">🇮🇹 Italiano</a></p>
</div>

TSUKA does not guess a model's abilities from its filename. It **measures** them: the `/benchmark` command runs a file-driven suite of declarative tests against the live backend and stores the result as a *capability profile*. That profile — not the name string — decides which tools a model may see (tier gating) and which reasoning-effort level is worth the cost.

> **Source**: [`src/core/benchmarkTests.ts`](https://github.com/nispa/tsuka/blob/main/src/core/benchmarkTests.ts) · [`src/core/modelProfile.ts`](https://github.com/nispa/tsuka/blob/main/src/core/modelProfile.ts) · **Fixtures**: [`benchmarks/`](https://github.com/nispa/tsuka/tree/main/benchmarks) · **Storage**: `models_profile.json`

---

## 1. Why Measure Instead of Guess

Model names are a poor predictor of real behaviour, especially under 30B parameters, where two checkpoints of the same family can differ wildly in instruction-following, JSON compliance, and tool-calling. The failure modes that matter for running agents — dropping a negative constraint, hallucinating a tool argument, calling a tool it was told not to call — are exactly what the suite exercises. Measuring them turns "is this model trustworthy enough for `DANGEROUS` tools?" into a number, not a feeling.

## 2. The Command

```
/benchmark [model|all]
```

- `/benchmark <model>` runs the full suite on one model.
- `/benchmark all` (or no argument) sweeps every model known to the provider.
- A single run **sweeps all five reasoning-effort levels** and stores one profile per level (see §6).

The benchmark always runs on the model, is always saved as a **server + model pair**, and starts only when you ask for it: never at startup, never on a model switch. The same model behind two servers (say Unsloth Studio and Ollama) is two different profiles, because the API layer above the engine decides things like whether `tool_choice` is honoured.

The run starts by **probing the server's behaviour for that model** (`probeConstraints`: forced `tool_choice` and `json_schema`, each against an unconstrained control, plus whether `finish_reason` is reported), then sweeps the efforts. The probe goes first because the protocol fixtures need to know whether the pair enforces forced `tool_choice` (§9). Progress is shown step by step like the tests, and the probe result is stored with the pair (§7).

Before the first request the command prints how many requests the run will send for that model (§10), and the benchmark reads the model's context window from the server for the context-fill fixture (§4); a window the server does not report stays unknown.

The result is saved to `models_profile.json` and consumed immediately by the tool registry.

## 3. The Three Categories

Every test belongs to one of three categories, each producing its own 0..1 score:

| Category | What it measures | Example failure it catches |
|---|---|---|
| `instruction` | Exact adherence to constrained instructions | Writing the forbidden word anyway |
| `json` | Structured JSON output, selection and computation | Emitting a plausible-but-wrong field |
| `toolCalling` | Tool selection, argument fidelity across turns, abstention | Propagating the wrong ID across a chain |

A test can carry a `weight` (default 1) so that harder traps count more in the category average; a tool-calling test can span multiple steps to prove the model holds a parameter across turns.

All fixture text (prompts, expected values, tool descriptions) is English, like every other string a model reads. A tool that exists in TSUKA is named in the fixture (`"tools": ["edit_file"]`) and resolved from `tools_schemas/` when the suite loads, so the model sees exactly the real definition; fictional tools (`find_user`, `get_checksum`...) are written inline.

## 4. The Test DSL

Tests are plain JSON files in `benchmarks/`, loaded and validated at runtime — adding or editing one requires no code change. Each file declares:

```typescript
interface BenchTest {
  name: string;
  category: 'instruction' | 'json' | 'toolCalling';
  weight?: number;                 // within the category average (default 1)
  tools?: (string | object)[];     // real tool NAMES (resolved from tools_schemas/) or inline OpenAI schemas
  workspace?: Record<string,string>; // temp files created before each sample (live steps, file_equals)
  fillContext?: boolean;           // fill the context window to the fill ratio before the first prompt
  protocol?: { tool; argument; marker; expected }; // coordination-protocol turn (§9)
  prompt?: string;  checks?: BenchCheck[];   // short form: one shot
  steps?: BenchStep[];                          // long form: multi-turn
}
interface BenchStep {
  prompt?: string;     // user message for this step
  toolResult?: string; // scripted result injected for the previous step's tool call
  scriptedCall?: { name; arguments }; // an invalid call placed in the history, answered with the real validation error
  live?: boolean;      // run the model's calls for real in the workspace and loop until it answers
  checks: BenchCheck[];
}
interface BenchCheck {
  type: string;        // see the table below
  value?: any;         // expected word / number / regex / tool name
  arg?: string;        // for tool_arg_* : argument name
  path?: string;       // for json_path_* : dotted path ("items[0].name")
  flags?: string;      // regex flags
  weight?: number;     // default 1
}
```

### Check types

| Type | Asserts |
|---|---|
| `word_count` / `line_count` | exact number of words / non-empty lines |
| `first_word` / `last_word` | exact first / last word (edge punctuation stripped) |
| `contains` / `not_contains` | substring present / absent (case-insensitive by default) |
| `regex` / `not_regex` | pattern matches / does not match |
| `not_empty` | non-empty output |
| `json_valid` | output contains parseable JSON (auto-repaired before parse) |
| `json_path_equals` / `json_path_type` / `json_path_length` | value / type / array length at a dotted path |
| `tool_called` / `tool_not_called` | the (first) tool call is / is not a given name |
| `tool_arg_equals` / `tool_arg_regex` | a tool-call argument equals / matches a value |
| `file_equals` | a file of the test workspace has exactly this content (`path`, `value`) |

### What separates a ~12B from a ~27B

Single-shot checks are mostly passed by both. The fixtures that separate them stress what degrades first in small models:

- **A chain of six dependent rounds** (`long_chain_6_rounds`): every call needs an id from the previous scripted result, with lookalike ids and a near-duplicate distractor tool. Results are scripted, so the run is deterministic; a step where the model does not call a tool breaks the chain and the remaining steps score zero.
- **A real edit** (`edit_file_real_file`): the model's `read_file` / `edit_file` calls run for real on a temp copy of an `.ini` file in which the target line occurs twice. The score is the file's final content (`file_equals`), not the arguments. A first attempt that is not specific enough meets the real ambiguity error and must recover.
- **A call in a full context** (`tool_call_in_full_context`): a plain `get_orders` call after the window is filled to `contextFillRatio` (70%) with log noise. The filler is sized from the model's own window (characters per token at the static ratio, prompt and tools subtracted). If the window is unknown, or larger than `contextFillMaxWindowTokens`, the test is **skipped with the reason recorded** and leaves the category average; it is never run on a guessed size.
- **Recovery** (`recover_from_validation_error`): the history already holds an invalid `edit_file` call (missing both required parameters), answered with the text the real loop produces (`formatValidationFailure`, the same function the executor uses). The fixture is rejected at load if the scripted call is not actually invalid against the tool schema.
- **Protocol turns** (`protocol_report_status`, `protocol_route_next`, `protocol_cast_vote`): see §9.

## 5. Scoring and Tier Derivation

Each check is binary; one **sample** of a test scores the weighted fraction of passing checks. A test takes `BENCHMARK_DEFAULTS.repetitions` samples (3) per effort level and scores their **mean**, and records how many samples passed every check (`passes` of `runs`), so a single bad draw moves a test by 1/3 instead of flipping a category. Sampling is the model's normal profile: the repetitions measure the behaviour a user would see, including its variance. A category score is the weighted average of its tests' scores (skipped tests excluded), and the three category scores form the profile:

```typescript
interface ModelScores { instruction: number; json: number; toolCalling: number; }
```

`computeTier` maps those scores to a tool tier:

| Tier | Condition |
|---|---|
| `large` | `toolCalling ≥ 0.9` and `instruction ≥ 0.85` and `json ≥ 0.85` |
| `medium` | `toolCalling ≥ 0.6` and `json ≥ 0.5` |
| `small` | everything else |

The cuts live in `BENCHMARK_DEFAULTS` (`tierLarge`, `tierMedium`, `nativeFunctionCallingThreshold`) in `src/core/constants.ts`, and the parameter-count cuts of the name heuristic used for unmeasured models (12B / 35B) in `MODEL_SIZE_TIER_DEFAULTS`. Their values did not change with the harder fixtures: whether 0.9 is the right line for `large` under the new tool-calling mix is something only measurements of a real ~12B and ~27B can say, and moving it is now a one-line change.
The tier is what the tool registry uses: in `ToolRegistry.listForLLM`, a tool whose `requiredTier` is above the model's measured tier is simply not offered to the model. A benchmark therefore has a direct safety consequence, not just an informational one.

## 6. Reasoning-Effort Sweep

Capability depends on how hard the model is asked to think. `/benchmark` runs the suite once per level of `['none', 'low', 'medium', 'high', 'xhigh']` and stores a separate profile per level, keyed `"server|model@effort"` — so a profile measured at `low` is never mistaken for one measured at `xhigh`, nor one measured on another server for this one. The server is its normalized endpoint (`provider.getBaseUrl()`: trimmed, lower-cased, no trailing slash), so two llama-servers on different ports are two servers. Each profile also records `avgCompletionTokens`, which exposes over-thinking that `tokensPerSecond` alone cannot: a model that pads its output with wasted reasoning scores fast but costs tokens.

The run closes with a **recommendation**: the cheapest effort level that reaches the highest tier observed. Runtime effort (`/effort`) and the benchmark are coupled — changing effort can change the effective tier, and with it the set of visible tools.

## 7. Profile Storage and Invalidation

Profiles live in `models_profile.json`. A profile is considered valid only if two guards match (and it is looked up under the key of the active server + model pair):

1. `benchmarkVersion` equals the current `BENCHMARK_VERSION` (bumped when the meaning of a score or of the key changes). Version 5 added the server to the key: profiles of version 4 and older were measured without knowing which server answered, so they are rejected and must be re-measured, never migrated by guessing. Version 6 changed what a score means (the mean of repeated samples, over new fixtures) and the shape of the profile (`passes`/`runs`/`skipped` per test, `protocol` per effort), so version 5 profiles and constraints are rejected as well.
2. `testsHash` equals `getBenchmarkTestsHash()` — an 8-character digest of the suite *as the model sees it*: the fixtures with their tool references resolved, so editing a referenced `tools_schemas/` file invalidates profiles too.

Editing any file under `benchmarks/` changes the hash and silently invalidates every existing profile, forcing a re-run rather than trusting a score measured against a different suite.

**Measured constraints.** The probe result lives once per pair under `constraints` in the same file: `measuredAt`, the flags it could decide (`forcedToolChoice`, `jsonSchema`; `true` enforced, `false` ignored or rejected), `reportsFinishReason`, and one verdict per probe. A flag the probe could not decide (inconclusive, model not served, network error) is simply absent. When a valid measurement exists for the active pair, the measured flags **replace** those declared in `providers.json`; absent flags and never-measured pairs keep the declared value. The provider resolves this on every request from its current endpoint and model, so a model switch or a finished `/benchmark` takes effect immediately. `/info` prints each flag with its origin (`measured on <date>` or `declared in providers.json`).

## 8. Fixture Inventory

| File | Name | Category | Form |
|---|---|---|---|
| `10_instruction_sentence.json` | `sentence_8_words` | instruction | single prompt, 4 checks |
| `11_instruction_list.json` | `list_negative_constraints` | instruction | single prompt, 3 checks |
| `20_json_products.json` | `json_products` | json | single prompt, 7 checks |
| `21_json_nested.json` | `json_nested` | json | single prompt, 11 checks |
| `30_tool_chain_distractors.json` | `chain_distractors` | toolCalling · weight 2 | 2 steps, scripted result |
| `31_tool_abstention.json` | `abstention_trap` | toolCalling | single prompt, 2 checks |
| `32_tool_write_append.json` | `write_then_append` | toolCalling · weight 2 | 2 steps, real `write_file` schema |
| `33_tool_long_chain.json` | `long_chain_6_rounds` | toolCalling · weight 3 | 7 steps, six dependent calls |
| `34_tool_edit_file_live.json` | `edit_file_real_file` | toolCalling · weight 3 | live step on a temp file, `file_equals` |
| `35_tool_context_fill.json` | `tool_call_in_full_context` | toolCalling · weight 2 | single prompt after context fill (skipped without a known window) |
| `36_tool_validation_recovery.json` | `recover_from_validation_error` | toolCalling · weight 2 | scripted invalid call + real error |
| `40_protocol_report_status.json` | `protocol_report_status` | toolCalling | protocol turn |
| `41_protocol_route_next.json` | `protocol_route_next` | toolCalling | protocol turn |
| `42_protocol_cast_vote.json` | `protocol_cast_vote` | toolCalling | protocol turn |

Fixtures that touch the filesystem run only against a temp folder, through the same `read_file` / `edit_file` implementations the agent uses; the CLI injects them (`BenchmarkOptions.liveTools`) because the core must not depend on the tool registry. A live fixture without them is skipped, with the reason recorded.

## 9. Protocol Turns With and Without a Constraint

`/team` and `/goal` coordinate through `report_status`, `route_next` and `cast_vote`, resolved as tool call, then text-marker regex, then safety default. The three `protocol_*` fixtures replay one such turn each, with a single correct answer, and the marker regexes are the harness's own (`STATUS_MARKER_RE`, `VOTE_MARKER_RE`, `AGENT_MARKER_RE`, now owned by `protocolTokens.ts` and imported by the strategies, so the benchmark cannot drift from them).

- **Without a constraint** (always, and the only mode that counts toward the score): the model is offered the tool and told it may write the marker if it cannot call it. Each sample is classified as *native* (it called the tool) or *fallback needed* (it did not), and as correct or not after the full resolution order.
- **With a constraint** (only if the probe of the same run measured `forcedToolChoice` as enforced): the same prompt is sent again with `tool_choice` forcing the protocol tool. These samples never touch the score; they show what the constraint buys.

The profile of each effort stores one compact record, summed over the three fixtures:

```json
"protocol": { "samples": 9, "fallbackNeeded": 2, "correct": 8, "constrained": { "samples": 9, "correct": 9 } }
```

`fallbackNeeded` is how often the regex fallback would have had to resolve the turn; `correct` versus `constrained.correct` shows whether the outcome changes with the constraint. `constrained` is absent on pairs that do not enforce forced `tool_choice` (Ollama, for example): there the fallback is the only safety net. `/benchmark` prints this line per effort.

## 10. Cost of a Run

The repetitions are `BENCHMARK_DEFAULTS.repetitions` in `src/core/constants.ts`; every other number follows from the suite. Requests for one model:

`efforts (5) × repetitions (3) × requests per repetition` + the probe (at most 4)

Requests per repetition: one for each single-prompt test, one per step for scripted chains (2 + 2 + 7), up to six for the live edit (read, failed edit, edit, confirmation: typically three to four), and one extra per protocol sample when forced `tool_choice` is enforced. With the current suite that is **315 to 435 requests** (330 to 450 when the context-fill test runs). `/benchmark` prints the estimate before starting; `/benchmark all` multiplies it by the number of models. The context-fill test is the expensive one: it sends a prompt of about 70% of the window, three times per effort. With `repetitions: 2` the whole run drops by a third; a single repetition brings back the flip-on-one-sample behaviour the repetitions exist to remove.

## 11. Related Reading

- Tool tiering and the permission model: [Security & Permissions](Security).
- How the tier reaches the model prompt: [System Architecture](Architecture).
- The full milestone narrative: [Educational Guide](Educational-Guide).
