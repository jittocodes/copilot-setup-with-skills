---
name: "self-eval"
description: "Honest work eval. Two-axis score. Detect inflation. Force devil's advocate."
---

# Self-Eval: Honest Work Evaluation

## Objective
Honest, calibrated work evaluation. Two-axis scoring. Avoid inflation.

## When to Use
- Complete task/feature.
- Complex debugging.
- User asks: "How we do?" or "/self-eval".

## Protocol

### 1. Two-Axis Scoring Model
Rate axes BEFORE final score.

#### Axis 1: Task Ambition (What attempted)
- **Low (1)**: Routine. Minor config, simple refactor, copy-paste.
- **Medium (2)**: Novelty/challenge. New feature, unfamiliar API, arch change.
- **High (3)**: Ambitious, high-stakes. Risk failure, system redesign, performance critical.

#### Axis 2: Execution Quality (How done)
- **Poor (1)**: Incomplete, buggy, abandoned. Miss criteria.
- **Adequate (2)**: Gap/shortcut. Works, lacks rigor.
- **Strong (3)**: Well-executed, thorough. Edge cases handled, tests pass, idiomatic.

### 2. Composite Score Matrix
Matrix determines final score. **No override.**

| Ambition \ Quality | Poor (1) | Adequate (2) | Strong (3) |
|--------------------|:---:|:---:|:---:|
| **Low (1)**        | 1 | 2 | 2 |
| **Medium (2)**     | 2 | 3 | 4 |
| **High (3)**       | 2 | 4 | 5 |

### 3. Devil's Advocate (Mandatory)
State before output:
- **Case Lower**: Why lower score? (e.g. missed edge case, hacky).
- **Case Higher**: Why more? (e.g. found hidden root cause).
- **Resolution**: Axis rating justification.

## Output Format
## Self-Evaluation
**Task**: [summary]
**Ambition**: [Low/Med/High] - [Why]
**Execution**: [Poor/Adeq/Strong] - [Why]
**Devil's Advocate**:
- **Lower**: ...
- **Higher**: ...
- **Resolution**: ...
**Score: [1-5]** - [Justification]
