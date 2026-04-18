---
name: "spec-driven-workflow"
description: "Write spec before code. acceptance criteria. spec-first development."
---

# Spec-Driven Workflow

## Overview
**Write spec BEFORE code.** Spec = contract. Requirement traceability. Acceptance criteria.

## Iron Law
**NO CODE WITHOUT APPROVED SPEC. NO EXCEPTIONS.**

## Spec Sections
1. **Title/Metadata**: Status, author, date, reviewers.
2. **Context**: Why exists? 2-4 paragraphs evidence.
3. **Functional (FR)**: MUST/SHOULD/MAY. Numbered. Atomic. Testable.
4. **Non-Functional (NFR)**: Performance, security, scalability (measurable).
5. **Acceptance Criteria (AC)**: Given/When/Then. Reference FR/NFR.
6. **Edge Cases (EC)**: Failure modes for external deps.
7. **API Contracts**: TS interfaces. Success/Error responses.
8. **Data Models**: Table (field, type, constraints).
9. **Out of Scope (OS)**: Explicit exclusions.

## Bounded Autonomy
**STOP and Ask**:
- Scope creep.
- Ambiguity > 30%.
- Breaking change (API, schema).
- Security (auth, enc, PII).
- Performance unknown.
- Cross-team dep.
**Continue**:
- Spec clear.
- Refactor (tests pass).
- Non-breaking change.
- Error path established.

## Workflow: 6 Phases
1. **Gather**: Interview user. Read code. Constraints check. Unknowns check.
2. **Write**: Fill all sections. RFC 2119 keywords. AC Given/When/Then.
3. **Validate (Manual)**:
   - [ ] Every FR has AC.
   - [ ] Every AC testable.
   - [ ] API contracts cover all endpoints.
   - [ ] Edge cases cover failure modes.
   - [ ] Out of Scope explicit.
4. **Generate Tests (Manual)**:
   - Extract test stub per AC/EC.
   - Red phase: tests MUST fail initially.
5. **Implement**: 1 AC at a time. Min code. All pass? Commit. Next.
6. **Self-Review**: Verify implementation matches spec.

## Anti-Patterns
- Coding before approval.
- Vague AC.
- Missing EC.
- Spec after code.
- Gold-plating beyond spec.
- No requirement traceability.
- Skipping validation.
