# Stop LLM Agent Collapse Caused by State Corruption

- **Showcase (start here):** https://springofwindslabs.github.io/springofwinds-datasets/ — overview, measured results, and how to buy
- **Measured pilot report:** https://springofwindslabs.github.io/springofwinds-datasets/pilot-report.html — failure recovery 1/60 → 34/60 after fine-tuning on this corpus (measured 2026-11-19)
- **Datasets & free samples (Hugging Face):** https://huggingface.co/springofwindslabs
- **Purchase (Gumroad):** https://springofwindslabs.gumroad.com/
- **Evolution Package — now available.** 50 curated MCP recovery cases (40 core cases + 10 failure-ending cases) from the MCP Agent Trajectory lot, for focused evaluation of agent recovery behaviour. Available on Gumroad: https://springofwindslabs.gumroad.com/l/evolution-package
 
**Most agent failures are not tool failures. They are state failures.**
The model believes the world is still valid — when reality has already changed.

These datasets train **belief revision**, **state recovery**, and **autonomous replanning**:

```text
believed : 45/50 rooms synced       ← agent trusts a stale worker log
tool     : "success", count: 0      ← silent no-op (the worst failure mode)
verify   : GDS reports actual = 40  ← belief revision from live evidence
replan   : re-sync rooms 41–50      ← autonomous recovery, no human in loop
```

*(real row from `state_drift_recovery` — every trajectory contains a divergence signal, a verification step, and an explicit replan)*

![Schema Compliance](https://img.shields.io/badge/Schema_Compliance-100.00%25-brightgreen)
![JSON Validity](https://img.shields.io/badge/JSON_Validity-100.00%25-brightgreen)
![Rows Validated](https://img.shields.io/badge/Rows_Validated-28%2C922-blue)
![Tool--Call Integrity](https://img.shields.io/badge/Tool--Call_Integrity-declared--tools--only-blue)

## Validation Results (full corpus, measured 2026-11-19)

| Metric | Result | How it's measured |
|---|---:|---|
| **JSON validity** | 100.00% (0 / 26,403 invalid) | every shipped line parsed as strict JSON |
| **Schema compliance** | 100.00% (26,403 / 26,403) | syntax/format-level validator, 100% of shipped rows — no sampling; not a semantic check |
| **Function-calling integrity** | not checked by the public validator | declared-tool / argument-key conformance is not reliably detected by `validate_jsonl.py` |
| **MCP trajectory structure** | 100.00% | role alternation + required fields (format-level) |
| **CoT step structure** | 100.00% | `reasoning_steps` ≥ 3 (format-level; conclusion grounding is not verified by the validator) |

Evidence & reproduction: **[evaluation/EVALS.md](evaluation/EVALS.md)** ·
**[evaluation/validate_jsonl.py](evaluation/validate_jsonl.py)** (stdlib-only — verify our numbers on your copy) ·
**[evaluation/SAMPLE_ANALYSIS.md](evaluation/SAMPLE_ANALYSIS.md)**

[![15-second demo: strict JSONL trajectories, 7-point rubric validation](assets/demo_preview.gif)](assets/demo_15s.mp4)

*15s demo — strict JSONL structure, 7-point rubric validation (click for MP4).*

Strict JSONL · deterministic schema · multi-turn consistency · error recovery included.

## Datasets
| Dataset | Schema | Samples | Trial (HF) | Full (Gumroad) |
|---|---|---|---|---|
| [mcp-agent-trajectory](mcp-agent-trajectory/) | [schema](mcp-agent-trajectory/schema.json) | [samples](mcp-agent-trajectory/samples/) | [HF](https://huggingface.co/datasets/springofwindslabs/mcp-agent-trajectory-benchmark) | [Gumroad](https://springofwindslabs.gumroad.com/l/mcp-agent-trajectory) |
| [function-calling-en](function-calling-en/) | [schema](function-calling-en/schema.json) | [samples](function-calling-en/samples/) | [HF](https://huggingface.co/datasets/springofwindslabs/function-calling-en-trial) | [Gumroad](https://springofwindslabs.gumroad.com/l/function-calling-en) |
| [function-calling-ja](function-calling-ja/) | [schema](function-calling-ja/schema.json) | [samples](function-calling-ja/samples/) | [HF](https://huggingface.co/datasets/springofwindslabs/function-calling-ja-trial) | [Gumroad](https://springofwindslabs.gumroad.com/l/function-calling-ja) |
| [regulatory-compliance-cot](regulatory-compliance-cot/) | [schema](regulatory-compliance-cot/schema.json) | [samples](regulatory-compliance-cot/samples/) | [HF](https://huggingface.co/datasets/springofwindslabs/regulatory-compliance-cot-trial) | [Gumroad](https://springofwindslabs.gumroad.com/l/regulatory-compliance-cot) |

## Structure
- Strict JSONL
- Deterministic schema
- Error recovery included
- Token-efficient formatting

## What the free trial verifies

Each 50-row HF trial exists to let you confirm three things on your own stack **before** buying:

1. **Schema integrity** — strict JSONL, matches the published `schema.json`
2. **Multi-turn / tool-use behavior** — role sequences, tool definitions, argument structure
3. **CoT step structure** — ordered `reasoning_steps` + explicit conclusion (CoT dataset)

Reproducible recipes (metrics script, Axolotl smoke-test config, Unsloth loading check):
➔ **[evaluation/](evaluation/)**

## Validation evidence (measured, 100% of rows)

We validate **every shipped row** — not a sample — with a syntax/format-level
validator before release. Latest full-corpus measurement:

| Metric | Value |
|---|---|
| Rows validated (all shipped editions, 16 packages) | **26,403** |
| Schema validation pass rate | **100.00%** |
| Invalid JSON rows | **0** |
| Measurement date | 2026-11-19 |

- Full per-edition breakdown: **[evaluation/EVALS.md](evaluation/EVALS.md)**
- Annotated row-by-row walkthroughs: **[evaluation/SAMPLE_ANALYSIS.md](evaluation/SAMPLE_ANALYSIS.md)**
- Reproduce it yourself (stdlib-only, no dependencies): **[evaluation/validate_jsonl.py](evaluation/validate_jsonl.py)**
- Machine-readable summary: **[evaluation/evals_summary.json](evaluation/evals_summary.json)**

Quality-gate thresholds (LLM judge): Lot1 1K = 8/10; other lots = 7/10. A
frontier-model review of every row has not been performed.

The internal production validators (not the public script) have mutation smoke
suites; these are not evidence that the public `validate_jsonl.py` catches
phantom tools, undeclared argument keys or ungrounded CoT conclusions.

## Guarantees vs. non-guarantees

| Guaranteed (verifiable from the data) | Not guaranteed |
|---|---|
| Strict JSONL (1 row = 1 valid JSON) | Any specific performance uplift for a given model |
| Conformance to published `schema.json` | Legal compliance of your deployment in any jurisdiction |
| Multi-turn role-sequence consistency | Exhaustive coverage of all regulatory texts |
| `tools` / arguments structural integrity | |
| `reasoning_steps` format integrity (CoT) | |
| Zero row overlap across lots (hash / ID / 3-gram audited) | |

## Commercial tiers (full versions)

| Dataset | 1K Standard | Extended (1K lot + 2,300 non-overlapping rows) | Notes |
|---|---|---|---|
| MCP Agent Trajectory | $7,300 (1,003 rows) | 3,303 rows | multi-turn trajectories, error-recovery sequences (403 / 429 / locks) |
| Function Calling EN | $6,400 (1,000 rows) | 3,300 rows | multi-turn tool calls, strictly-typed JSON arguments |
| Function Calling JA | $8,500 (1,000 rows) | 3,300 rows | native-Japanese single-shot tool routing, honorifics / high-context |
| Regulatory Compliance CoT | $12,500 (1,000 rows) | 3,300 rows | step-by-step compliance reasoning, auditable CoT traces |

Extended-tier pricing: see each Gumroad listing. All tiers: perpetual, organization-wide commercial license (no redistribution) - one-time purchase - `SHA256SUMS.txt` included - the 2,300 additional rows are non-overlapping with the 1K lot (hash / ID / 3-gram audited). Full license terms on each Gumroad page.

## Samples
Each dataset directory includes a `samples/` folder with 5-row previews.

## Trial Versions
Available on Hugging Face:
https://huggingface.co/springofwindslabs

## Full Versions
Available on Gumroad:
https://springofwindslabs.gumroad.com

## Get Started: Trial → Full

| Step | What you get | Link |
|---|---|---|
| 1. **Validate free** | 50-row trial per dataset (Apache-2.0; the MCP and CoT repos use Hugging Face's information-sharing gate, the two Function Calling repos are not gated) | [Hugging Face](https://huggingface.co/springofwindslabs) |
| 2. **Inspect schema** | `schema.json` + 5-row samples in this repo | [Datasets table above](#datasets) |
| 3. **Go production** | 1,000+ row volumes, perpetual commercial license, instant delivery | [Gumroad](https://springofwindslabs.gumroad.com?utm_source=github&utm_medium=readme_funnel&utm_campaign=springofwinds-datasets) |

Questions before purchase? → springofwinds-labs@muse.ai

## Changelog
See [CHANGELOG.md](CHANGELOG.md) for dataset and repository updates.

## License
Apache-2.0

---

### Enterprise Procurement
For licensing, corporate invoicing, procurement review, or custom commercial agreements:
✉️ springofwinds-labs@muse.ai

<!-- repo-doctor-tools -->
## Tools

**🩺 [repo-doctor](https://github.com/springofwindslabs/repo-doctor)** — Is your repo ready for AI coding agents?
One-command, zero-dependency CLI scoring 7 axes (AI readiness, docs, secrets exposure, tests/CI, deps, hygiene, git history). Free & MIT; [PRO edition](https://springofwindslabs.gumroad.com/l/repodoctor?utm_source=github&utm_medium=profile&utm_campaign=repo_doctor_launch) adds HTML dashboard, CI gate & SVG badge ($19 one-time).
