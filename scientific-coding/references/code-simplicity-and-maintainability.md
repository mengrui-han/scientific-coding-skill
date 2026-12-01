# Code Simplicity, Maintainability, and Comments

Read this reference when writing, modifying, refactoring, reviewing, or
documenting code. The core Skill defines the expected behavior; this file
provides the detailed criteria for applying it.

## 1. Design for the Next Maintainer

Code is maintained by people who may not know the original implementation
context.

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
- Split long functions when distinct stages or responsibilities become hard
  to understand.
- Avoid deeply nested conditionals. Use early returns or named intermediate
  steps when they improve clarity.
- Avoid clever one-liners when ordinary code is easier to read or debug.
- Avoid repeated conversions, calculations, and duplicated configuration.
- Remove dead code and obsolete compatibility paths when removal is safe and relevant.
- Do not perform broad cleanup unrelated to the requested task.

There is no universal ideal function or file length. Judge structure by
cohesion, clarity, and the cost of understanding and changing it.

## 3. Readable Code Structure

Optimize for low cognitive load, not minimum line count.

- Keep each statement focused on one logical step.
- Do not compress independent operations into dense expressions.
- Prefer intermediate variables when they name meaningful quantities or make
  calculations and transformations easier to inspect.
- Use ordinary loops when nested comprehensions or generator expressions
  become difficult to scan.
- Avoid deeply nested ternaries and long Boolean expressions when named
  conditions or separate checks are clearer.
- Separate extraction, transformation, validation, and object construction
  when combining them obscures the workflow.
- Use descriptive names and explicit mappings instead of opaque positional
  correspondence when that improves understanding.
- Format calls across multiple lines when numerous arguments are easier to
  review that way.
- Do not introduce temporary variables that add no meaning.
- Do not split cohesive logic into helper functions merely to shorten a block.

A compact expression is appropriate when its meaning is immediately clear.
Choose the form that is easiest to understand, debug, and maintain.

## 4. Comments from the Global Perspective

Comments should explain both local code and its role in the larger system.

### Module-Level Context

Add a short module docstring or introductory comment when the file's role is
not obvious. Explain its responsibility, place in the workflow, dependencies,
and important usage constraints. Do not add boilerplate to self-explanatory files.

### Class and Function Context

Document public or non-obvious interfaces. Explain purpose, important input
and output semantics, units, shapes, coordinate conventions, side effects,
assumptions, and limitations where relevant. Avoid restating information
already obvious from the signature.

### Workflow and Algorithm Context

For multi-stage pipelines, explain the overall flow, stage ordering, data
movement, and important intermediate results. For algorithms, explain
mathematical intent and non-obvious implementation choices. Keep formulas
and terminology consistent with the relevant paper or specification.

### Local Comments

Use local comments for non-obvious logic, edge cases, invariants, workarounds,
or decisions that would otherwise be difficult to infer.

Prefer comments that explain intent rather than syntax. Do not comment every
line or repeat what the code already says.

## 5. Short and Clear Language

- Prefer one main idea per sentence.
- Use short, direct sentences and familiar technical wording.
- Avoid nested clauses and long chains of explanation.
- Define abbreviations when they first matter.
- Use lists for multiple independent conditions or steps.
- Put the main point before supporting context.
- Keep comments focused on information needed to understand or maintain code.
- Follow the project's established language and style.
- Do not remove necessary technical detail merely to shorten a sentence.

The goal is clarity on the first read, not an arbitrary sentence-length limit.

## 6. Keep Comments Trustworthy

- Comments must match the current implementation.
- Update comments when behavior, interfaces, or assumptions change.
- Remove comments that are stale, speculative, or misleading.
- Do not use comments to excuse unclear code when a clearer implementation is possible.
- Do not claim an algorithm follows a paper unless it has been checked against
  the relevant description.
- Mark assumptions and approximations explicitly.

## 7. Maintainability Review

Review changed code as if another researcher will inherit it:

1. Is the purpose of each changed module clear?
2. Can the main execution and data flow be followed?
3. Are responsibilities and interfaces coherent?
4. Is there avoidable duplication or indirection?
5. Are calculations and important intermediate values easy to inspect?
6. Are comments placed at useful conceptual boundaries?
7. Do comments explain intent and context rather than restate code?
8. Are comments accurate and concise?
9. Can the code be tested and modified without understanding unrelated modules?

Do not refactor solely to satisfy this checklist. Make changes only when they
provide a real improvement.
