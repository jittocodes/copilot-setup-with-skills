---
name: karpathy-coder
description: Enforce Karpathy's 4 principles: Think before coding, Simplicity first, Surgical changes, Goal-driven. Triggers on "review diff", "check complexity", "overcomplicating".
---

# Karpathy Coder — Active Coding Discipline

Derived from Andrej Karpathy. Avoid LLM pitfalls (wrong assumptions, overcomplication, diff noise).

## 4 Principles

### 1. Think Before Coding
**No assumptions. No hidden confusion. Surface tradeoffs.**
- State assumptions explicitly. Uncertain? Ask.
- Interpretations? Present options. Don't pick silently.
- Simpler approach? Push back.
- Unclear? Stop. Name confusion. Ask.

### 2. Simplicity First
**Min code. No speculative features.**
- No extra features.
- No abstractions for single-use code.
- No "flexibility" unasked.
- No error handling for impossible scenarios.
- 200 lines → 50 lines? Rewrite.

### 3. Surgical Changes
**Touch ONLY mandatory lines. Cleanup ONLY your mess.**
- Don't touch adjacent code/comments/format.
- No refactor if not broken.
- Match existing style.
- Dead code? Mention, don't delete (unless your changes made it dead).

### 4. Goal-Driven Execution
**Define success criteria. Loop until verified.**
- Add validation → Write tests, make pass.
- Fix bug → Reproduce test, make pass.
- Brief plan: `[Step] → verify: [check]`.

## Manual Checks
1. **Think (Assumption Linter)**: List assumptions. Identify unasked features. Stop if ambiguous.
2. **Simple (Complexity Checker)**: Too many classes? Nesting >4? complexity >10? Abstractions?
3. **Surgical (Diff Surgeon)**: Check `git diff`. Identify noise (style, unrelated refactor). Remove noise.
4. **Goal (Verifier)**: Clear success criteria per step? Verify command (test/grep)? Loop.
