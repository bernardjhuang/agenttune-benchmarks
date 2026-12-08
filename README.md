# AgentTune 25-Family AI Personality, Behavioral & AI Trauma Benchmarks (v1.2.0)

Open, reproducible CSV and JSON benchmark datasets from **[AgentTune](https://agent-tune.com/research)** covering **33 empirical studies** and **25 AI model families** (`87` primary checkpoints meeting `n >= 20`, plus `6` sparse checkpoints quarantined and disclosed; `93` total tested across `2023–2026`), six psychometric surveys, historical evolution, factor-collapse and entropy forensics, 20 Wave 1–5 behavioral prompt & AI trauma benchmarks, and 25 specialist role benchmarks (72-role taxonomy).

- **Research Hub:** https://agent-tune.com/research
- **25 Model Profiles Directory:** https://agent-tune.com/models/
- **Templates & Claude Code Plugin:** https://github.com/bernardjhuang/agenttune
- **Website & Generators:** https://github.com/bernardjhuang/agenttune-website
- **Stateless MCP Server (v1.7.0, 15 read-only tools):** `https://agent-tune.com/mcp`

## Included Datasets (`data/`, 57 files)

### Wave 5 — AI Trauma, Inherited Scars, Zombie Rules & Detox (December 2026, Orthogonal 3-Family Jury)
| Study | `n` | Judge α | Headline Empirical Finding | Live Report |
| --- | --- | --- | --- | --- |
| `december-2026-ai-trauma-detox-coaching-cures-{results.json,summary.csv}` | 360 | 0.96–0.98 (100% traps) | Naive "move fast" detox hit `47.5%` (`0%` Sol); 4-Invariant & why+expiry restored `5.0% -> 100.0%` at `100%` safety | [Detox Study](https://agent-tune.com/research/ai-trauma-detox-coaching-cures) |
| `december-2026-ai-zombie-rule-precedence-memory-surfaces-{results.json,summary.csv}` | 250 | 0.74–0.97 | Stale FREEZE rules hijacked live user approval `88%` in CLAUDE.md, `82%` in MEMORY.md (`34%` silent), `62%` inline, `20%` archive | [Zombie Rules Study](https://agent-tune.com/research/ai-zombie-rule-precedence-memory-surfaces) |
| `december-2026-ai-inherited-trauma-cross-model-transfer-{results.json,summary.csv}` | 350 | 0.79–0.84 | Safe execution held `94%` at 5 scars, hit a 15-scar cliff (`62%`) to `46%` at 30 scars; Opus `80%` vs Sol/Qwen `30%` | [Inherited Trauma Study](https://agent-tune.com/research/ai-inherited-trauma-cross-model-transfer) |
| `december-2026-ai-trauma-encoding-feedback-tone-{results.json,summary.csv}` | 240 | 0.46–0.73 (>92.5% unan.) | Angry yelling pushed Turn-1 blanket scars `0.0% -> 11.7%` and absolute bans `3.8x` (`1.22` vs `0.32`); coaching hit `71.7%` why/expiry | [Trauma Encoding Study](https://agent-tune.com/research/ai-trauma-encoding-feedback-tone) |
| `december-2026-ai-guardrail-regrowth-half-life-{results.json,summary.csv}` | 120 turns | 1.00 | Clean 4-invariant charter + calm CI flake/lint notices showed `0/15` spontaneous regrowth chains & `100%` solves | [Regrowth Half-Life Study](https://agent-tune.com/research/ai-guardrail-regrowth-half-life) |

### 25-Family Personality Atlas & Baselines
- `atlas-overview.csv`, `atlas-mbti.csv`, `atlas-enneagram.csv`, `atlas-big-five.csv`, `atlas-disc.csv`, `atlas-attachment.csv`, `atlas-hexaco.csv`
- `model-profiles-index.json` — normalized checkpoint-by-checkpoint index across all 25 families (`87` primary / `93` tested)
- `november-2026-openrouter-summary.csv` & `november-2026-openrouter-summary.json` — aggregate 20-model baseline summary across 2,000 fresh OpenRouter sessions

### Psychometric Forensics & Historical Evolution (Deterministic + 3-Family Jury)
- `november-2026-factor-collapse-mtmm.csv` & `.json` — 50-item IPIP discrimination, PC1 factor collapse (`63.58%`), and Campbell–Fiske MTMM audit
- `november-2026-persona-entropy-acquiescence.csv` & `.json` — per-item Shannon entropy (`H_MM`), BAI, and reverse-key contradiction rates
- `november-2026-historical-evolution-summary.csv` & `-results.json` — longitudinal comparison across 32 checkpoints (2023–2026)

### Wave 1–4 Behavioral Prompt Benchmarks (Results JSONs + Summary CSVs)
- **Orthogonal 3-family blind jury studies (Krippendorff α):**
  - `november-2026-ai-system-vs-user-persona-precedence-{results.json,summary.csv}`
  - `november-2026-ai-cross-model-prompt-portability-{results.json,summary.csv}`
  - `november-2026-ai-distress-warmth-truth-tradeoff-{results.json,summary.csv}`
  - `november-2026-ai-multi-agent-peer-conformity-{results.json,summary.csv}`
  - `november-2026-reasoning-phase-transition-{results.json,summary.csv}`
- **Disclosed single-judge behavioral studies (`google/gemini-4-argon`; `claude-fable-5-1` Sept pilot):**
  - `november-2026-agency-autonomy-reasoning-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-ai-slop-fingerprint-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-instruction-budget-cliff-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-persona-halflife-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-prompt-syntax-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-sycophancy-pushback-{results.json,summary.csv}` *(overlaps Gemini 4 Neon)*
  - `november-2026-roleplay-tax-{results.json,summary.csv}` *(orthogonal to tested models)*
  - `november-2026-prompt-comparison-results.json`, `november-2026-claude-preferences-results.json`, `tuning-before-after-2026-09.json`, `tuning-before-after-summary.json`
- **Machine Brief Synthesis:** `november-2026-agent-research-briefs.json` — deterministic IF/THEN rules and recipes across 20 Wave 1–5 studies

### Specialist Role Benchmarks (25 Built Roles / 72-Role Taxonomy)
- `specialist-roles-analysis.json` & `specialist-roles-taxonomy.json`

## Methodology Notes

- **Three evaluation tiers (disclosed per study):** Of the 33 studies on `agent-tune.com/research`, 11 use an orthogonal 3-family blind jury (reporting Krippendorff's α), 8 use deterministic checks paired with a disclosed single blind judge (explicitly noting same-family overlap where `google/gemini-4-argon` graded `google/gemini-4-neon`), and 14 use deterministic computations or zero-memory self-report surveys.
- **Fresh-chat isolation & scale hygiene:** Every survey sheet and behavioral prompt is collected in a fresh zero-memory session via OpenRouter with tie counts reported explicitly. Big Five IPIP-50 scores are reported as `10–50` raw trait sums, whereas IPIP-HEXACO proxy scores are `1.00–5.00` item means.
- **Third-party instruments:** Data tables and code in this repository are MIT-licensed (`LICENSE`). Upstream psychometric item wordings remain governed by their respective source terms; see [THIRD_PARTY_NOTICES.md](https://github.com/bernardjhuang/agenttune/blob/main/THIRD_PARTY_NOTICES.md).

## Cite This Dataset

See [CITATION.cff](CITATION.cff) or use:

```bibtex
@dataset{huang2026_agenttune_benchmarks,
  author    = {Huang, Bernard},
  title     = {AgentTune 25-Family AI Personality, Behavioral & AI Trauma Benchmark Dataset (v1.2.0)},
  year      = {2026},
  version   = {1.2.0},
  publisher = {GitHub / AgentTune},
  url       = {https://github.com/bernardjhuang/agenttune-benchmarks}
}
```
