---
name: "senior-prompt-engineer"
description: "Optimize prompts. Design RAG eval. Architect AI workflow."
---

# Senior Prompt Engineer: AI Optimization

## Objective
High-performing, token-efficient, reliable AI workflows/prompts.

## Protocols

### 1. Optimization (Manual)
1. **Analyze Baseline**: Identify ambiguity, verbosity, missing constraints.
2. **Apply Patterns**:
   - **Role**: Define persona ("Senior Security Auditor").
   - **CoT**: "Think step-by-step".
   - **Few-Shot**: 3-5 examples input/output.
   - **Structured**: JSON/XML + schema enforcement.
3. **Efficiency**: Drop conversational filler. Remove redundant context.

### 2. RAG Evaluation (Manual)
- **Context Relevance**: Manually check context use in answer.
- **Faithfulness**: Verify answer ONLY uses provided context (no hallucination).
- **Groundedness**: Map answer parts to context parts.

### 3. Agent Orchestration (Manual)
- **Workflow**: Describe loop (e.g. ReAct).
- **Tools**: Define descriptions + schemas for reliability.
- **Validation**: Check infinite loops. Define exit conditions.

## Structured Output Design
1. Define JSON schema.
2. Include schema in prompt.
3. Enforcement: "Respond ONLY with valid JSON. No markdown."
4. Verification: Check response matches schema.

## Selection (Few-Shot)
- **Simple**: Basic pattern.
- **Edge**: Ambiguity handling.
- **Negative**: What NOT to do.

## Output Format
## Prompt Analysis Report
**Tokens**: [Estimate]
**Cost**: [Estimate]
### Optimization
1. **Ambiguity**: [Fix]
2. **Verbosity**: [Fix]
3. **Format**: [Define]
### Optimized Prompt
[Optimized version]
