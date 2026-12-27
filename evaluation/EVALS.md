# Validation Evidence (measured, reproducible)

_Last measured: 2026-11-19 — every number below is produced by running `validate_jsonl.py` against the shipped `dataset.jsonl` files (all rows, no sampling). Corrected 2026-12-24 (row counts, thresholds, validator scope)._

## Schema validation pass rate

| Edition | Track | Rows | Pass | Pass rate | Invalid JSON |
|---|---|---:|---:|---:|---:|
| 1K Edition (Lot1) | `agent_cot` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot1) | `function_calling` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot1) | `function_calling_ja` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot1) | `mcp_tool_use` | 1003 | 1003 | 100.00% | 0 |
| 2K Edition (Lot1) | `agent_cot` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot1) | `function_calling` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot1) | `function_calling_ja` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot1) | `mcp_tool_use` | 2300 | 2300 | 100.00% | 0 |
| 1K Edition (Lot2) | `agent_cot` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot2) | `function_calling` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot2) | `function_calling_ja` | 1000 | 1000 | 100.00% | 0 |
| 1K Edition (Lot2) | `mcp_tool_use` | 1000 | 1000 | 100.00% | 0 |
| 2K Edition (Lot2) | `agent_cot` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot2) | `function_calling` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot2) | `function_calling_ja` | 2300 | 2300 | 100.00% | 0 |
| 2K Edition (Lot2) | `mcp_tool_use` | 2300 | 2300 | 100.00% | 0 |
| **Total (shipped rows)** | | **26403** | **26403** | **100.00%** | |

_Row counts are **shipped rows** (16 packages, 26,403 rows: MCP 6,603 / FC-en 6,600 / FC-ja 6,600 / CoT 6,600). An earlier revision of this page reported 28,922, which was the number of rows in the build output, not the number shipped. Lot1 1K counts are 1,003 for MCP and 1,000 for the others._

## Quality-gate thresholds (LLM judge, per lot)

The judge threshold is not uniform: **Lot1 1K = 8/10**; **Lot1 2K, Lot2 1K and Lot2 2K = 7/10**. The judge is a local open-weight model; no frontier-model review of every row has been performed.

_Note: the schema pass rate above is a syntax/format-level check only (see below). It is not a statement about semantic correctness of every tool-call trajectory._

## What the public validator checks (syntax / format level)

- **mcp_tool_use / function_calling(_ja)**: strict JSON per line, required fields present, parseable `tools` definitions, message-role alternation. It is a syntax/format check. It does **not** reliably detect undeclared tool names, missing required arguments, or tool turns without a preceding call (a stricter separate audit found such defects in 197 rows, which were then replaced; see the provenance dossier).
- **agent_cot**: case/steps/conclusion structure with minimum-length thresholds. It does not verify that the conclusion is grounded in the cited provisions.
- Near-duplicate screening (3-gram Jaccard >= 0.85 against prior lots) was performed in the production pipeline, not by this script.

## Mutation smoke coverage (validator self-test)

The internal production validators (not this public script) have regression suites with deliberately corrupted variants (`scripts/smoke_lot3.py`, `scripts/smoke_nextgen.py`, `scripts/smoke_future.py`, 23 mutation classes). These suites are internal and are not evidence that the public `validate_jsonl.py` catches those classes.

## Reproduce it yourself

```bash
python validate_jsonl.py --track mcp_tool_use path/to/dataset.jsonl
```

`validate_jsonl.py` in this folder is dependency-free (stdlib only) and performs syntax- and format-level checks only. It is a subset of, not equivalent to, our production PreQC gate.