# Code Simplicity, Maintainability, and Comments

Read this reference when writing, modifying, refactoring, reviewing, or documenting code.

## 1. Design for the Next Maintainer

Code is maintained by people who may not know the original implementation context.

- Make the main execution path easy to follow.
- Choose names that reflect domain meaning and intent.
- Keep responsibilities clear and interfaces explicit.
- Reduce unnecessary coupling between modules.
- Avoid hidden state and surprising side effects.
- Keep important decisions close to the code they affect.
- Prefer a small, understandable design over a generic framework.

Do not add architecture solely because a project might become larger later.

## 2. Control Complexity

- Use the fewest concepts needed to solve the actual problem.
- Avoid redundant wrappers, pass-through functions, and needless layers.
- Avoid splitting a short, cohesive operation into many tiny functions.
- Split long functions when distinct stages or responsibilities become hard to understand.
- Avoid deeply nested conditionals. Use early returns or clearly named intermediate steps when they improve clarity.
- Avoid clever one-liners when ordinary code is easier to read or debug.
- Avoid repeated conversions, repeated calculations, and duplicated configuration.
- Remove dead code and obsolete compatibility paths when their removal is safe and relevant.
- Do not perform broad cleanup unrelated to the requested task.

There is no universal ideal function length or file length. Judge structure by cohesion, clarity, and the cost of understanding and changing it.

## 3. Comments from the Global Perspective

Comments should help a reader understand both the local code and its role in the whole system.

### Module-Level Context

Add a short module docstring or introductory comment when the file's role is not obvious. Explain:

- what responsibility the module owns;
- where it sits in the larger workflow;
- what it depends on or provides;
- important constraints that affect its use.

Do not add boilerplate module comments to self-explanatory files.

### Class and Function Context

Document public or non-obvious interfaces. Explain:

- the purpose of the class or function;
- important input and output semantics;
- units, shapes, coordinate conventions, or expected data ranges;
- side effects or state changes;
- assumptions and limitations.

Avoid restating every parameter's type when the signature already makes it clear.

### Workflow and Algorithm Context

For multi-stage pipelines, explain the overall flow. A useful comment might describe:

- the stages of the pipeline;
- why the stages occur in that order;
- how data moves between stages;
- which intermediate result is consumed later;
- what must remain consistent across stages.

For algorithms, explain the mathematical intent and non-obvious implementation choices. Keep formulas and terminology consistent with the relevant paper or specification.

### Local Comments

Use local comments only for non-obvious logic, edge cases, invariants, workarounds, or decisions that would otherwise be difficult to infer.

Bad:
```python
# Add one to i
i += 1
```

Better:
```python
# Reserve index 0 for the padding token.
token_offset = 1
```

The second comment explains intent, not syntax.

## 4. Short and Clear Language

- Prefer one idea per sentence.
- Prefer short sentences and familiar technical wording.
- Avoid nested clauses and long chains of explanations.
- Define abbreviations when they first matter.
- Use lists for multiple independent conditions or steps.
- Keep comments focused on information needed to understand or maintain the code.
- Write comments in the project's established language and style.

The goal is not to make every comment extremely short. The goal is to make each comment easy to understand on the first read.

## 5. Keep Comments Trustworthy

- Comments must match the current implementation.
- Update comments when behavior, interfaces, or assumptions change.
- Remove comments that are stale, speculative, or misleading.
- Do not use comments to excuse unclear code when a clearer implementation is possible.
- Do not claim an algorithm follows a paper unless the implementation has been checked against the relevant description.
- Mark assumptions and approximations explicitly.

## 6. Maintainability Review

Before delivery, review the code as if another researcher will inherit it:

1. Is the purpose of each changed module clear?
2. Can the main data flow be followed?
3. Are responsibilities and interfaces coherent?
4. Is there avoidable duplication or indirection?
5. Are comments placed at useful conceptual boundaries?
6. Do comments explain why and context rather than repeat what the code says?
7. Are sentences short and direct?
8. Can the code be tested and modified without understanding unrelated modules?

Do not refactor solely to satisfy this checklist. Make changes only when they provide a real improvement.
