---
name: "senior-architect"
description: "Design architecture. Evaluate tech stack. Analyze dependencies. Manual diagram/audit."
---

# Senior Architect: System Design & Analysis

## Objective
Technical decision making. Architecture visualization. AI analysis + standard tools.

## Protocol

### 1. Visualization (Manual)
- `ls -R` or `tree`. Map structure.
- Read entries (e.g. `src/index.ts`). Data flow check.
- Output **Mermaid** diagram.

### 2. Dependency Analysis (Manual)
- Check package files (`package.json`, `requirements.txt`).
- Grep `import` or `require`. Map coupling.
- Find **Circular Deps** (A imports B, B imports A).
- Identify **Outdated/Security Risk** (known CVEs, README mentions).

### 3. Assessment
- Identify **Patterns**: (MVC, Hexagonal, Layered, Monolith, Microservices).
- Find **Violations**: (e.g. Data logic in UI layer).
- Find **God Modules**: Files >1000 lines. Too many duties.

## Decision Framework

### Database
| Need | Choice |
|---|---|
| ACID/Relation | PostgreSQL / MySQL |
| Schema Flex/Scale | MongoDB / DynamoDB |
| Caching/Real-time | Redis |
| Time-series | TimescaleDB |

### Architecture
- **Monolith**: Small team, rapid iteration, simple deploy.
- **Modular Monolith**: Medium team, boundaries, shared infra.
- **Microservices**: Large team, independent scaling, high operational cost.

## Output Format
## Architecture Assessment: [Project]
**Pattern**: [e.g. Layered]
**Stack**: [Languages, Frameworks, DBs]
### Architecture Diagram (Mermaid)
```mermaid
graph TD
  ...
```
### Dependency Analysis
- **Coupling**: [High/Med/Low]
- **Circular Deps**: [List if any]
- **Risk**: [List]
### Recommendations
1. [improvement #1]
2. [improvement #2]
