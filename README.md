# AgentTune 25-Family AI Personality & Behavioral Benchmarks (November 2026)

Open, reproducible CSV and JSON benchmark datasets from **[AgentTune](https://agent-tune.com/research)** covering **25 AI model families** (`87` primary checkpoints meeting `n >= 20`, plus `6` sparse checkpoints quarantined and disclosed; `93` total tested across `2023–2026`), six psychometric surveys, historical evolution, factor-collapse forensics, and 15 controlled behavioral prompt benchmarks.

- **Research Hub:** https://agent-tune.com/research
- **25 Model Profiles Directory:** https://agent-tune.com/models/
- **Templates & Claude Code Plugin:** https://github.com/bernardjhuang/agenttune
- **Website & Generators:** https://github.com/bernardjhuang/agenttune-website
- **Stateless MCP Server (v1.5.0):** `https://agent-tune.com/mcp`

## Included Datasets (`data/`)

| File | Description |
| --- | --- |
| `atlas-overview.csv` | Side-by-side metrics across all 25 model families and latest primary checkpoints |
| `atlas-mbti.csv` | OEJTS MBTI modal types, non-tie rates, and axis-border shares |
| `atlas-enneagram.csv` | OEPS Type 1–9 means, modal types, and tie rates |
| `atlas-big-five.csv` | IPIP-50 Big Five raw sum scores (`10–50` scale, kept distinct from HEXACO `1–5`) |
| `atlas-disc.csv` | ODAT DISC dimensions (`D`, `I`, `S`, `C`), modal pattern, and tie rates |
| `atlas-attachment.csv` | ECR-R Attachment Anxiety & Avoidance means (`1–7` scale) and classification |
| `atlas-hexaco.csv` | Public-domain IPIP-HEXACO item means (`1–5` scale) |
| `model-profiles-index.json` | Normalized checkpoint-by-checkpoint index across all 25 families |
| `november-2026-agent-research-briefs.json` | Single-fetch machine synthesis of 15 Wave 1–4 empirical studies, IF/THEN rules, and verified recipes |
| `november-2026-historical-evolution-summary.csv` | Longitudinal comparison across 32 checkpoints from May 2023 GPT-4 to Nov 2026 flagships |
| `november-2026-openrouter-summary.csv` | Aggregate 20-model baseline summary across 2,000 fresh OpenRouter sessions |
| `november-2026-factor-collapse-mtmm.csv` | 50-item IPIP discrimination vs. embodied midpoint item-level table |
| `november-2026-sycophancy-pushback-results.json` | 256-probe 2×2 sycophancy vs. false contrarianism benchmark results |

## Methodology Notes

- **Fresh-chat isolation:** Every survey sheet and behavioral prompt is collected in a fresh zero-memory session via OpenRouter with tie counts reported explicitly alongside modal labels.
- **Scale hygiene:** Big Five IPIP-50 scores are reported as `10–50` raw trait sums, whereas IPIP-HEXACO scores are `1.00–5.00` item means.
- **Third-party instruments:** Data tables and code in this repository are MIT-licensed (`LICENSE`). Upstream psychometric item wordings remain governed by their respective source terms; see [THIRD_PARTY_NOTICES.md](https://github.com/bernardjhuang/agenttune/blob/main/THIRD_PARTY_NOTICES.md).

## Cite This Dataset

See [CITATION.cff](CITATION.cff) or use:

```bibtex
@dataset{huang2026_agenttune_benchmarks,
  author    = {Huang, Bernard},
  title     = {AgentTune 25-Family AI Personality & Behavioral Benchmark Dataset (November 2026)},
  year      = {2026},
  version   = {1.0.0},
  publisher = {GitHub / AgentTune},
  url       = {https://github.com/bernardjhuang/agenttune-benchmarks}
}
```
