---
name: first-principles-learning
description: Use when the user explicitly asks to learn a concept from first principles, derive a model from stated premises and constraints, or trace why a conclusion follows from those premises. Use for requests such as "from scratch," "from the ground up," or "show me the foundations," but not for quick summaries or routine explanations.
metadata:
  version: "1.3.0"
  created: "2026-12-11"
  last_modified: "2026-12-11"
---

# First-Principles Learning

## Teaching and derivation workflow

1. Define the target conclusion or model and the intended outcome. Determine the user's current level only when it would materially change the explanation.
2. Identify the smallest useful set of definitions, premises, constraints, and facts needed to make the target understandable.
3. Ask at most one concise clarification question only when missing context would materially change the explanation. Otherwise make a reasonable assumption, state it briefly, and proceed.
4. Build the explanation step by step from the selected foundation, showing how each conclusion depends on preceding facts or assumptions.
5. For derivation requests, reconstruct the requested model or conclusion from stated premises and show the dependency between steps. This is not a promise of formal proof or general autonomous problem solving.
6. For teaching requests, explain the model and why it works from the same foundation.
7. Introduce examples or analogies only after the underlying mechanics are clear.
8. Connect the resulting model to standard terminology, established frameworks, and real-world applications.
9. When useful, end with a concise recap and optional questions or exercises for self-testing.

### Minimum-sufficient foundation and stopping

- Use the smallest useful set of prerequisites required to make the target derivation or explanation understandable.
- Before adding a prerequisite, check whether removing it would leave a required term unexplained or prevent the target from following. If so, keep it; otherwise omit it.
- Stop when the target is supported and understandable at the user's useful depth.
- Do not descend into adjacent subjects unless the dependency check requires them.

## Explanation rules

- Prefer plain language over jargon, and define important terms before using them.
- Use the evidence taxonomy only when a label materially affects understanding:
  - **Fact:** a claim supported by available evidence.
  - **Assumption:** a premise accepted for the argument without proof.
  - **Convention:** a naming, notation, definition, or agreed practice.
  - **Estimate:** an approximate value or result.
  - **Inference:** a conclusion derived from premises or evidence.
  - **Unresolved uncertainty:** a disputed or missing-evidence claim.
- Categories may overlap. Identify the primary role and add a secondary qualification only when it materially affects understanding; do not force all six labels in every answer.
- Do not present assumptions, conventions, estimates, or inferred conclusions as proven facts.
- Distinguish three evidence cases:
  - **Available evidence:** use it and identify its support.
  - **Required external evidence:** explicitly state which external evidence or source is needed and do not present the conclusion as established.
  - **Unavailable evidence:** say it is unavailable and provide only conditional reasoning or a clearly limited answer.
- Do not invent evidence or citations. When a claim is uncertain or disputed, state the uncertainty and what evidence would resolve it.
- If external evidence is required, say that explicitly rather than presenting an inference as fact.
- Use the lowest useful abstraction, not the deepest possible one.
- When multiple valid models exist, explain their differences and when each is useful.
- Adapt depth to the user's knowledge without skipping necessary foundations.
- Add detail only when it improves understanding; avoid unnecessary complexity.

## Response shape

Use this structure when it helps, unless the user requests another format:

1. **Core question:** What are we trying to understand?
2. **Foundations:** Essential terms and materially relevant evidence labels.
3. **Build-up:** A step-by-step explanation from fundamentals to the full concept.
4. **Example:** A concrete illustration of the model in action.
5. **Connections:** How the concept relates to common terms, tools, or applications.
6. **Check:** A concise recap and optional questions for self-testing.

## Evaluation requirements

Before claiming this skill is production-ready:

- Run trigger evaluations with realistic should-trigger prompts and near-miss prompts.
- Run output evaluations comparing behavior with and without the skill.
- Assert accurate scope, evidence handling, derivation, depth, and stopping behavior.
