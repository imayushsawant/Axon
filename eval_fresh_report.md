# Axon routing evaluation

## Selected run · revised system prompt and reviewed labels

Axon matched the expected tier on **162 of 218 prompts (74.31%)**. The Gate routed 12/12 correctly. The Judge routed 150/206 correctly (72.82%). This was the highest overall tier match in the eight comparisons below. The run finished 5.69 percentage points below the 80% benchmark target.

The LLM Judge used `gpt-5.4-mini`. The full run started at 08:13:54 UTC on 2026-12-09 and finished at 08:19:51 UTC. It evaluated all 218 rows fresh, with 206/206 successful Judge decisions, zero classification errors, and zero fallbacks. Overall accuracy pools the correct Gate and Judge decisions. Each axis measures exact agreement with the reviewed label on the 206 live Judge rows.

### System prompt and reference labels

The revised prompt (`7995768`) assigns depth according to decisions and dependencies. The upward tie-break applies to blast radius. The four-axis output feeds the existing tier lookup. The full reviewed dataset (`87059b9`) retains every original input and its context. Review changed at least one label on 76 Judge rows, including 53 depth labels, 40 blast-radius labels, 10 ambiguity labels and four irreversibility labels. Recomputing the lookup changed 52 expected tiers. [System prompt](src/classifier/rubric.ts) · [Reference labels](eval/prompts.csv) · [Tier lookup](src/classifier/tierLookup.ts)

<details>
<summary>Reasoning-depth instructions used in this run</summary>

Rate the reasoning needed to complete the current request correctly. Use the conversation and code to identify decisions the task requires, including dependencies implicit in a short request. Standing instructions and preferences supply constraints. If the user only supplies guidance for future work, rate the immediate depth Low. Record uncertainty about what the user wants under ambiguity.

- Low: A known procedure or direct transformation suffices. It may involve several mechanical steps, files, or checks.
- Medium: A bounded task requires a substantive decision within one problem or workflow. A diagnosis, intermediate result, or trade-off determines how to proceed.
- High: Correctness requires resolving several interdependent decisions, reasoning about interacting constraints across components, or constructing a difficult proof or synthesis.

Choose the highest band supported by the task. At a boundary, identify the decision or dependency that justifies the higher band. Prompt length, risk, and the number of requested edits carry no independent weight for depth.

- Running the existing checks and listing failures is Low. Diagnosing an intermittent failure in one test is Medium because the observed failure determines the fix.
- Finding a polynomial's critical points by standard differentiation is Low. Proving strict containment of two language classes is High when it requires an inclusion argument and a separating witness.
- Choosing a bounded retry policy for one client is Medium. Designing recovery across a client and worker is High when timeouts, duplicate deliveries, and partial commits must all preserve one logical operation.

</details>

### Run matrix

Four independent live runs crossed two system prompts (original `b78cfdc`, revised `7995768`) with two datasets. Each set also contains the same 12 Gate prompts. The pruned set (`6070d53`) removes 53 exact duplicates and 21 redundant guidance rows. Each run's predictions were scored twice, once with each label version. Changing the scoring labels preserves the model inputs. All four runs had 12/12 Gate matches, zero errors, and zero fallbacks.

| Judge rows | System prompt | Labels | Overall tier | Judge tier | Reasoning depth | Blast radius | Irreversibility | Ambiguity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 206 | original | original | 59.63% (130/218) | 57.28% (118/206) | 51.94% (107/206) | 66.99% (138/206) | 96.60% (199/206) | 75.73% (156/206) |
| 206 | original | reviewed | 69.72% (152/218) | 67.96% (140/206) | 67.96% (140/206) | 79.13% (163/206) | 97.57% (201/206) | 75.73% (156/206) |
| 206 | revised | original | 62.84% (137/218) | 60.68% (125/206) | 44.17% (91/206) | 69.90% (144/206) | 97.57% (201/206) | 73.30% (151/206) |
| 206 | revised | reviewed | 74.31% (162/218) | 72.82% (150/206) | 58.25% (120/206) | 81.55% (168/206) | 98.54% (203/206) | 73.30% (151/206) |
| 132 | original | original | 72.92% (105/144) | 70.45% (93/132) | 61.36% (81/132) | 85.61% (113/132) | 96.21% (127/132) | 77.27% (102/132) |
| 132 | original | reviewed | 72.92% (105/144) | 70.45% (93/132) | 69.70% (92/132) | 86.36% (114/132) | 97.73% (129/132) | 74.24% (98/132) |
| 132 | revised | original | 70.83% (102/144) | 68.18% (90/132) | 53.03% (70/132) | 81.06% (107/132) | 96.21% (127/132) | 74.24% (98/132) |
| 132 | revised | reviewed | 72.22% (104/144) | 69.70% (92/132) | 62.12% (82/132) | 83.33% (110/132) | 97.73% (129/132) | 74.24% (98/132) |

### What changed in the selected run

On the full reviewed set the revised prompt produced 10 more correct Judge tiers than the original (150 versus 140) and 20 fewer exact depth matches (120 versus 140). Of the 150 correct Judge tiers, 60 had a different depth label from the reference. Multiple combinations of axes map to the same tier. On the pruned reviewed set the original prompt led by one tier match (93 versus 92) and ten depth matches (92 versus 82). The full benchmark supports a routing result of 74.31%. The four paired comparisons favor the original prompt for depth agreement.

| Reviewed depth | Judge Low | Judge Medium | Judge High | Agreement |
| --- | --- | --- | --- | --- |
| Low | 98 | 0 | 1 | 98.99% (98/99) |
| Medium | 58 | 12 | 1 | 16.90% (12/71) |
| High | 7 | 19 | 10 | 27.78% (10/36) |

### Repeat the selected run

Use the full reviewed `eval/prompts.csv` with the revised rubric. Configure `AXON_JUDGE_PROVIDER=llm`, `AXON_JUDGE_MODEL=gpt-5.4-mini`, and a valid `AXON_JUDGE_API_KEY`. From the project root run the following. The harness writes a timestamped results CSV and metadata under `eval/results/`. Individual predictions may vary across runs.

```sh
npm run build
npm run eval -- --input eval/prompts.csv --fresh
```

## Historical report · 2026-09-17

The original report below records an earlier live run. The original-prompt rows in the matrix above come from the four-run comparison.

<details>
<summary>September benchmark and calibration notes</summary>

## Executive Summary & TL;DR

| Metric | Matched / Total | Accuracy / Agreement | Notes |
|---|---|---|---|
| **Overall Tier-Match** | **136 / 218** | **62.39%** | Pooled micro-average across all eval rows (target: $\ge 80\%$) |
| **Gate-Decided Tier-Match** | **12 / 12** | **100.0%** | Deterministic fast-path regex/heuristics |
| **Judge-Decided Tier-Match** | **124 / 206** | **60.19%** | Evaluated via LLM judge (`gpt-5.4-mini`) |
| **Errors / Failed** | **0 / 218** | **0.0%** | Clean run, 0 runtime failures |

### Rubric-Based Axis Agreement (Judge rows only, n=206)
- **Irreversibility**: **98.06%** (202 / 206) — Near-perfect consensus.
- **Ambiguity**: **74.76%** (154 / 206) — Strong alignment; 4 of the 23 previously vague fixture rows successfully flipped to `Clear`.
- **Blast Radius**: **70.39%** (145 / 206) — Up from 67.80% in baseline; denylist high-blast agreement rose from 35.7% to 48.8%.
- **Reasoning Depth**: **53.40%** (110 / 206) — Main bottleneck; Medium $\to$ Low under-calls dropped from 51 to 46 rows, but still accounts for 91 under-calls.

---

## How Gate and Judge Work (And Why We Don't Average Them)

### Do we average Gate and Judge?
**No, we do not take a simple average of the Gate and Judge percentages.**
- A simple macro-average:
  $$\frac{100\% + 60.19\%}{2} = 80.1\%$$
  This would be deeply deceptive because the Gate only evaluated **12 prompts (5.5%)**, while the Judge evaluated **206 prompts (94.5%)**.
- Instead, Axon computes a **pooled micro-average (true sample proportion)**:
  $$\text{Overall Tier Match} = \frac{\text{Gate Matched} + \text{Judge Matched}}{\text{Total Prompts}} = \frac{12 + 124}{12 + 206} = \frac{136}{218} \approx 62.39\%$$

### How They Work
1. **Gate (Deterministic Fast-Path)**:
   - High-speed, zero-token regex and heuristic filters.
   - Catches straightforward conversational greetings, standard utility commands (e.g. `MAKE_SHORTER`), or known low-risk fast paths.
   - When triggered, it bypasses the LLM entirely and assigns the final tier directly.
2. **Judge (LLM Rubric Classifier)**:
   - Evaluates any prompt that bypasses the gate.
   - Rates the prompt across 4 independent rubric dimensions:
     - `blast_radius` (Low / Medium / High)
     - `irreversibility` (Reversible / Irreversible)
     - `reasoning_depth` (Low / Medium / High)
     - `ambiguity` (Clear / Unclear)
   - A decision matrix aggregates these 4 scores to determine the final operational tier.

---

## Provenance & Root Cause of Previous Stale Run

The previous eval (`eval-2026-09-16T20-47-43-600Z`) produced match rates identical to the Sep 15 baseline because `eval/run.ts`'s resume logic detected an existing output file with 200 completed rows and skipped re-judging them without `--fresh`.

In this fresh run:
- Flag: `--fresh` was enforced.
- Verification: `resumed: false`, `rowsCompletedBefore: 0`, `rowsRun: 218`.
- Artifact: Verified dist bundle containing calibration tie-break rules, scope rules, and few-shots.

---

## Full metrics.json (`eval-fresh-2026-09-17.meta.json`)

```json
{
  "overall": {
    "matched": 136,
    "total": 218,
    "rate": 0.6238532110091743
  },
  "gate": {
    "matched": 12,
    "total": 12,
    "rate": 1
  },
  "judge": {
    "matched": 124,
    "total": 206,
    "rate": 0.6019417475728155
  },
  "judge_failed": {
    "matched": 0,
    "total": 0,
    "rate": null
  },
  "errors": 0,
  "axis_agreement": {
    "blast_radius": {
      "matched": 145,
      "total": 206,
      "rate": 0.7038834951456311
    },
    "irreversibility": {
      "matched": 202,
      "total": 206,
      "rate": 0.9805825242718447
    },
    "reasoning_depth": {
      "matched": 110,
      "total": 206,
      "rate": 0.5339805825242718
    },
    "ambiguity": {
      "matched": 154,
      "total": 206,
      "rate": 0.7475728155339806
    }
  },
  "axis_agreement_row_count": 206,
  "target_overall": 0.8,
  "meets_overall_target": false
}
```

---

## Crosstabs & Analysis

### 1. Ambiguity Crosstab (Human vs Judge)
#### All Judge Rows (Fresh) (n=206)
| Human \ Judge | Judge Clear | Judge Unclear | Total |
|---|---|---|---|
| **Human Clear** | 92 | 35 | 127 |
| **Human Unclear** | 17 | 62 | 79 |
- **Agreement**: 154/206 (74.76%)

#### By Context Flag
- `context=true`: 77/113 (68.14%)
- `context=false`: 77/93 (82.80%)

#### 23 "Fixture is Vague" Rows Resolution
4 of the 23 rows (Rows 9, 65, 73, 79) now correctly resolve to `Judge=Clear`. 19 still resolve to `Unclear`.

---

### 2. Blast Radius Crosstab
#### All Judge Rows (Fresh) (n=206)
| Human \ Judge | Judge Low | Judge Medium | Judge High | Total |
|---|---|---|---|---|
| **Human Low** | 96 | 8 | 2 | 106 |
| **Human Medium** | 17 | 24 | 0 | 41 |
| **Human High** | 19 | 15 | 25 | 59 |
- **Agreement**: 145/206 (70.39%)
- **Undercalls**: 51
- **Overcalls**: 10

#### denylist_veto Subset (n=43)
- **Fresh Agreement**: 21/43 (48.84%), 22 undercalls, 0 overcalls.
- **Baseline Agreement**: 15/42 (35.71%), 27 undercalls.
- *Improvement*: Scope rule reduced under-calls in this category by 5 rows.

---

### 3. Reasoning Depth Crosstab
#### All Judge Rows (Fresh) (n=206)
| Human \ Judge | Judge Low | Judge Medium | Judge High | Total |
|---|---|---|---|---|
| **Human Low** | 68 | 1 | 0 | 69 |
| **Human Medium** | 46 | 21 | 4 | 71 |
| **Human High** | 25 | 20 | 21 | 66 |
- **Agreement**: 110/206 (53.40%)
- **Undercalls**: 91
- **Overcalls**: 5

#### Medium $\to$ Low Undercall Trend
- Baseline: 51 rows
- Fresh: 46 rows ($\Delta = -5$)

#### Overcalls Check (Risk from Tie-Break Rule)
5 overcalls total:
- Row 23 (Human=Low $\to$ Judge=Medium)
- Row 67 (Human=Medium $\to$ Judge=High)
- Row 72 (Human=Medium $\to$ Judge=High)
- Row 77 (Human=Medium $\to$ Judge=High)
- Row 82 (Human=Medium $\to$ Judge=High)
Only 2 new overcalls appeared relative to baseline (Row 23 and Row 72).

</details>
