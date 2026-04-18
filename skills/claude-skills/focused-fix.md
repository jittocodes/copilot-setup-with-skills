---
name: "focused-fix"
description: "Deep-dive repair. Systematic trace, diagnose, fix, verify."
---

# Focused Fix: Deep-Dive Feature Repair

## Objective
Fix, debug, make feature/module work end-to-end. Trace all connections.

## Iron Law
**NO FIX WITHOUT COMPLETING SCOPE → TRACE → DIAGNOSE.**
Finish Phase 3 before proposal.

## Protocol: 5 Phases

### Phase 1: SCOPE — Map Feature Boundary
1. Identify PRIMARY folder/files.
2. Read all files. Purpose check.
3. Output **FEATURE MANIFEST**:
   - Path: ...
   - Entry: [Imported by others]
   - Internal: [Only used here]
   - Stats: [Files, lines]

### Phase 2: TRACE — Map All Dependencies
1. **Inbound**: Feature deps (imports, env, config, DB).
2. **Outbound**: Search imports FROM this folder.
3. Output **DEPENDENCY MAP**:
   - Inbound (depends on): [Files, env]
   - Outbound (consumers): [Files import this]

### Phase 3: DIAGNOSE — Find Every Issue
Check all areas:
1. **Code Quality**: Broken imports, circular deps, type mismatch.
2. **Runtime**: Env vars, migrations, API shapes.
3. **Tests**: Run ALL tests in folder. List every failure.
4. **Logs/Errors**: Grep for "error", "TODO", "FIXME".
5. **Root-Cause**: Confirm each critical issue root cause before listing.
6. Output **DIAGNOSIS REPORT**:
   - Issues: [CRITICAL (HIGH/MED), WARNINGS (LOW)]
   - Status: [Test counts]
   - Cause: [Root explanation for critical]

### Phase 4: FIX — Repair Systematically
Order:
1. **Dependencies** (broken imports, missing pkgs).
2. **Types** (type mismatch at boundary).
3. **Logic** (logic bugs).
4. **Tests** (fix/add).
5. **Integration** (E2E verify).

**Escalate**: If 3+ fixes create NEW issues, stop. Discuss architecture.

### Phase 5: VERIFY — Confirm Works
1. Run ALL tests in folder — pass required.
2. Run tests in consumer files.
3. Summarize changes.
4. Output **COMPLETION REPORT**:
   - Changed: [Files]
   - Fixes: [Count]
   - Consumers: [Verified list]
