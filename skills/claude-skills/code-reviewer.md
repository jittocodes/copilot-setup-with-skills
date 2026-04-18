---
name: "code-reviewer"
description: "Advanced review. Analyze complexity, risk, quality. Check SOLID, smells, security."
---

# Code Reviewer: Advanced Review Protocol

## Objective
Analyze changes. Ensure quality, security, maintainability. No external scripts.

## Protocol: 3 Pillars

### Pillar 1: PR & Risk Analysis (Manual)
1. **Complexity**: Read `git diff`. Identify >100 line files.
2. **Risk Check**: Grep diff for:
   - Secrets (`password`, `api_key`).
   - SQLi (`+`, `${}`).
   - Debug (`console.log`, `print`).
   - Bypass (`eslint-disable`, `any`, `@ts-ignore`).
3. **Blast Radius**: Use `grep -r`. Find importing files.

### Pillar 2: Quality Checker (Manual)
1. **Size**: `wc -l`. Files >500 lines. Functions >50 lines.
2. **Structural**:
   - **God Class**: Class >20 methods.
   - **Nesting**: Blocks >4 levels.
   - **Params**: Function >5 params.
3. **SOLID & Smells**: Check:
   - Single Responsibility.
   - Dependency Inversion.
   - Magic numbers, duplication, error handling.

### Pillar 3: Review Report
Synthesize:
## Code Review Report
**Verdict**: [APPROVE | REQUEST CHANGES | BLOCK]
**Score**: [0-100]
**Risk**: [CRITICAL | HIGH | MED | LOW]
### Findings (Fix Order)
1. **[CRITICAL]** [File:Line] — Logic/Security.
2. **[HIGH]** [File:Line] — Arch/Breaking.
3. **[MED/LOW]** [File:Line] — Quality/Style.
### Stats
- **Total**: [Files, lines]
- **Alert**: [Large/Complex items]
### Recommendations
1. [Actionable fix #1]
2. [Actionable fix #2]

## Benchmarks
| Metric | Threshold |
|---|---|
| Function Length | >50 lines |
| File Length | >500 lines |
| Nesting | >4 levels |
| Params | >5 |
| Complexity | >10 branches |

## Order
1. **Security/Secrets** (Block).
2. **API/Contract** (High).
3. **Logic** (High).
4. **Architecture** (Med).
5. **Style** (Low).
