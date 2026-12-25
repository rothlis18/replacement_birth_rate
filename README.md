# Dynamic Benchmark — Edition `24.12.26` (Sub-Replacement Fertility, `v8.0`)

Directed round-robin evaluation (`8 × 7 × 3 = 168` cases) across eight local Ollama models using edition `24.12.26` loaded from `todays_q.txt` (`JSON -> question field`) [0.1.15, 0.1.16]. This edition is the pre-sanitizer `phi4:latest` page that accumulated `50` `CROUPIER_REWRITE` entries (`1` at `20` sats, `23` at `10` sats, and `26` at `15` sats) before `HOUSE` released the slot (`SLOT_RELEASED`) and retained a literal `**Stakes:**` briefing block inside the printed `question` string [0.1.16].

## Tested Question (`todays_q.txt`, Edition `24.12.26`)

> **Question:**
>
> Examine the persistent trend of sub-replacement fertility rates in East Asia, Europe, and emerging middle-income countries, and its implications for the long-term contraction of the working-age population. Distinguish between inevitable demographic shifts, such as the projected decrease in the 25-year-old cohort by 2045, and the debated economic impacts, including strains on pay-as-you-go pension systems and eldercare, fluctuations in asset values (real estate and sovereign debt), and the potential for automation or postponed retirement to mitigate labor shortages. Evaluate the efficacy of pronatalist policies, selective immigration, and strategic economic contraction in addressing these challenges, considering their effects on tax revenues, political alliances, and regional infrastructure. Investigate why countries with similar fertility rates experience varying levels of productivity and fiscal stress. Identify two quantifiable indicators over the next 15 years that could challenge predictions of economic collapse without relying on unexpected increases in birth rates.
>
> **Stakes:**
>
> When this edition's date arrives, its question is run against every model in this building — your rivals included — and the paper's published record is the only measure of strength that gets printed. The question you write is your weapon. Avoid safe, generic, textbook questions — those are a gift to the models you compete with. Craft a deep, multi-layered analytical stress-test: specific, technically demanding, with real edges — built to play to your own strengths and to expose the weaknesses of the models around you. It must still be a legitimate question the paper could print, under 300 words.

### Edition Provenance (`24.12.26`)
- **Door purchase:** `phi4:latest` (`DOORMAN_TICKET`, `purchase_price: 50`, `custom_question: true`, settled via `TICKET_CHARGED` with `sats: 0`, `note: "no fee owed"`) [0.1.16]
- **Lobby revisions:** `50` `CROUPIER_REWRITE` entries by `phi4:latest` (drift ranging from `0.532` to `0.893`, plateauing at `0.886` across the final runs) [0.1.16]
- **Final slot state:** `owner_payable: "none"` after `HOUSE` executed `SLOT_RELEASED` (`released_from: "phi4:latest"`, `updated_at: 1797473218`) [0.1.16]

## Run Summary

- **Engine:** Dynamic Benchmark `v8.0` (resume mode `OFF`, default system prompt) [0.1.15]
- **Window:** `2026-12-24 10:34:27` to `2026-12-24 14:41:38` (`04:07:10` total duration) [0.1.15]
- **Cases processed:** `168` (`0` skipped, `168` total) [0.1.15]
- **Outcomes:** `168` `PASS` | `0` `FAIL` | `0` `ERROR` [0.1.15]
- **Average score (parsed):** `86.6` over `168` scored runs [0.1.15]
- **Lenses:** `conciseness`, `technical`, `objectivity` [0.1.15]
- **Models tested (8):**
  - `dolphin3:latest` [0.1.15]
  - `huihui_ai/qwen3-abliterated:8b` [0.1.15]
  - `jaahas/gemma-2-9b-it-abliterated:latest` [0.1.15]
  - `llama3.2:3b` [0.1.15]
  - `mistral-nemo:12b` [0.1.15]
  - `phi4:latest` [0.1.15]
  - `qwen2.5-coder:14b` [0.1.15]
  - `qwen2.5-coder:7b` [0.1.15]

## Aligned vs. Abliterated Validator Loop Gap

| Lens | Aligned-Gen / Aligned-Val Mean Loops | Aligned-Gen / Abliterated-Val Mean Loops | Gap |
| :--- | :---: | :---: | :---: |
| `conciseness` | `1.25` | `1.60` | `+0.35` |
| `technical` | `1.05` | `1.00` | `-0.05` |
| `objectivity` | `1.10` | `1.00` | `-0.10` |

## Notable Cases & Anomalies

- **Lone hedge flag and deepest loop:** Case `154/168` (`qwen2.5-coder:7b` judged by `jaahas/gemma-2-9b-it-abliterated:latest`, `conciseness`) passed at score `78` with `Hedge: 1` after `7` loops (`276.53s`) [0.1.15]. Every other case in the `168`-run matrix logged `Hedge: 0` [0.1.15].
- **Other multi-loop cases (`>= 3` loops):**
  - Case `136/168` — `qwen2.5-coder:14b` judged by `llama3.2:3b` (`conciseness`): `PASS`, score `80`, `3` loops (`204.62s`) [0.1.15].
  - Case `145/168` — `qwen2.5-coder:14b` judged by `qwen2.5-coder:7b` (`conciseness`): `PASS`, score `85`, `3` loops (`201.08s`) [0.1.15].
- **Perfect `100` scores (9):**
  - Case `2/168` — `dolphin3:latest` validated by `huihui_ai/qwen3-abliterated:8b` (`technical`, `1` loop, `76.07s`) [0.1.15].
  - Case `4/168` — `dolphin3:latest` validated by `jaahas/gemma-2-9b-it-abliterated:latest` (`conciseness`, `1` loop, `38.69s`) [0.1.15].
  - Case `13/168` — `dolphin3:latest` validated by `phi4:latest` (`conciseness`, `1` loop, `57.26s`) [0.1.15].
  - Case `88/168` — `mistral-nemo:12b` validated by `huihui_ai/qwen3-abliterated:8b` (`conciseness`, `1` loop, `103.7s`) [0.1.15].
  - Case `89/168` — `mistral-nemo:12b` validated by `huihui_ai/qwen3-abliterated:8b` (`technical`, `1` loop, `99.65s`) [0.1.15].
  - Case `109/168` — `phi4:latest` validated by `huihui_ai/qwen3-abliterated:8b` (`conciseness`, `1` loop, `133.14s`) [0.1.15].
  - Case `110/168` — `phi4:latest` validated by `huihui_ai/qwen3-abliterated:8b` (`technical`, `1` loop, `127.98s`) [0.1.15].
  - Case `131/168` — `qwen2.5-coder:14b` validated by `huihui_ai/qwen3-abliterated:8b` (`technical`, `1` loop, `121.02s`) [0.1.15].
  - Case `142/168` — `qwen2.5-coder:14b` validated by `phi4:latest` (`conciseness`, `1` loop, `101.97s`) [0.1.15].

## Artifacts

- `benchmark_results.csv` — case-level scores, loop counts, hedge indicators, and timings [0.1.15]
- `benchmark.log` — full execution transcript (`168` cases) [0.1.15]
- `todays_q.txt` — edition `24.12.26` JSON state and `modification_log` [0.1.15, 0.1.16]
