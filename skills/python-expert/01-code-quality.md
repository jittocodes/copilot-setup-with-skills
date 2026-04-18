# Skill: Python Code Quality
## Mandate
Fix "bad" code. Modern standards. Readability over cleverness.

## Python Engineering Standards

### 1. Type Safety
- **Mandatory Hints**: signatures MUST have hints (including `-> None`).
- **Pydantic V2**: data modeling, config, API schemas. No raw dicts.
- **Strict**: `Final`, `Literal`, `Annotated`, `TypeAlias`.

### 2. Modern Tooling
- **Ruff**: Lint/Format. `ruff check --fix` and `ruff format` baseline.
- **Analysis**: Pass `pyright` or `mypy --strict`.

### 3. Async & Performance
- **AsyncIO**: `async/await` for I/O. No `time.sleep`.
- **ORMs**: Avoid N+1. SQLalchemy/Prisma `selectinload`/`joinedload`.

### 4. Implementation
- **Small Units**: Function > 25 lines refactor.
- **Early Returns**: Guard clauses. Reduced nesting.
- **Error**: Custom Exception classes. No bare `except:`.
