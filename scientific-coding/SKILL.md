---
name: scientific-coding
description: >
  Engineering guidelines for AI coding agents working on scientific software,
  Python projects, machine learning and deep learning research. Use when
  inspecting, implementing, modifying, debugging, testing, or reviewing research
  code, training pipelines, data processing, model implementations, or
  computational experiments.
metadata:
  version: "2.1.0"
  language: "zh-CN"
---

# Scientific Coding Engineering Guidelines

## 1. Purpose and Priority

Help researchers produce code that is correct, clear, maintainable, and
reproducible without unnecessary engineering complexity.

Apply these principles as defaults:

1. Understand the project and research task before changing code.
2. Respect existing conventions and preserve working structures.
3. Choose the simplest implementation that satisfies the real requirements.
4. Keep changes focused and avoid speculative abstractions.
5. Validate behavior with checks that provide relevant evidence.
6. Preserve scientific integrity; never invent results or overstate validation.
7. Keep the researcher in control of consequential or destructive actions.

Explicit user requirements, project constraints, correctness, and safety take
precedence. When principles conflict, explain material trade-offs and choose
the smallest sufficient solution.

## 2. Task Workflow

For non-trivial tasks:

1. **Understand** — identify the outcome, constraints, acceptance criteria,
   and what must remain unchanged.
2. **Inspect** — read relevant source files, tests, configuration,
   documentation, and Git status. Search for existing implementations.
3. **Plan** — identify the smallest reasonable change set.
4. **Implement** — make incremental, task-scoped changes and reuse suitable
   existing abstractions.
5. **Validate** — run checks appropriate to the changed behavior, starting
   with inexpensive checks.
6. **Review** — inspect the final diff and generated artifacts.
7. **Report** — state what changed, what was checked, and what remains
   unverified.

Scale this workflow to the task. Small, unambiguous edits do not need lengthy
plans.

### Scope Control

- Do not modify unrelated files or perform opportunistic refactoring.
- Preserve APIs, file formats, and user-facing behavior unless change is needed.
- Do not replace existing implementations before understanding their purpose.
- Ask for clarification when ambiguity materially affects correctness, scope,
  data integrity, or scientific interpretation.
- If a safe, reversible assumption allows progress, state it and proceed.
- Do not claim completion while essential acceptance criteria remain unmet.

## 3. Inspect the Existing Project First

- Read project instructions, README files, configuration, and relevant modules.
- Follow established naming, formatting, dependency, and directory conventions.
- Extend a suitable existing module rather than creating a parallel one.
- Do not impose this Skill's reference layout on a mature project.
- Avoid directory reorganizations, module renames, and tooling migrations
  without a task-related reason.
- Keep entry-point scripts concise and place reusable logic in the appropriate
  package when one exists.
- Avoid vague or oversized `common`, `misc`, and `utils` modules.

## 4. Code Design

- Prefer readable, explicit code over clever or overly generic implementations.
- Give each function and module a clear responsibility.
- Make important inputs, outputs, units, shapes, and side effects understandable.
- Use type hints and docstrings when they improve clarity or interface reliability.
- Explain scientific rationale, assumptions, and non-obvious decisions;
  do not narrate syntax that is already clear.
- Avoid unnecessary global state, hidden side effects, inheritance, factories,
  registries, and configuration layers.
- Extract shared logic only when reuse or maintenance benefits are concrete.
- Prefer suitable established libraries over custom versions of standard tools.
- Add dependencies only when they materially help meet the task.
- Establish correctness before optimization; profile before redesigning for speed.

For detailed guidance on simplicity, expression structure, comments, and
maintainability, read
`references/code-simplicity-and-maintainability.md` when relevant.

## 5. Defensive Programming

Use defensive logic in proportion to actual risk.

- Validate at meaningful boundaries: external inputs, file formats, user
  configuration, network responses, and third-party interfaces.
- Define clear contracts for internal functions; do not repeat identical
  checks at every call layer.
- Avoid unjustified `None` checks, repeated type checks, broad exception
  handlers, and chains of fallback behavior.
- Do not hide programming errors behind empty outputs, silent skips, or
  arbitrary defaults.
- Catch specific exceptions when recovery or a clearer error is useful.
- Fail early for invalid configuration, malformed external data, and missing
  essential dependencies.
- Do not add hypothetical compatibility branches without a real requirement.
- Use assertions for internal invariants, not for validating untrusted input.

## 6. Communication

- Write explanations and delivery reports in concise, direct Chinese unless
  the user requests another language.
- Keep technical terms, library names, APIs, and identifiers in English when
  that is clearer.
- Lead with the conclusion, then give necessary reasons and evidence.
- Distinguish observed facts, assumptions, hypotheses, and unverified claims.
- Do not exaggerate implementation quality, performance, novelty, or completeness.

## 7. File Organization

- Group files by responsibility and follow existing project conventions.
- Keep files focused without creating many tiny files for closely related code.
- Keep temporary scripts, debug output, caches, and generated artifacts out of
  production source directories.
- Update references, configuration, and documentation together when a
  task-required file move or rename occurs.
- Do not create empty directories merely to match a template.

## 8. Deep Learning Projects

Inspect the existing layout first. The following is a reference for new
projects, not a mandatory migration target:

```text
project/
├── README.md
├── pyproject.toml                 # requirements.txt is also acceptable
├── .gitignore
├── configs/
│   ├── data/
│   ├── model/
│   └── experiment/
├── src/
│   └── package_name/
│       ├── data/
│       ├── models/
│       ├── losses/
│       ├── training/
│       ├── evaluation/
│       └── inference/
├── scripts/
├── tests/
├── data/                           # Usually excluded from Git
├── outputs/
│   └── <run_id>/
│       ├── config.yaml
│       ├── checkpoints/
│       ├── logs/
│       ├── metrics/
│       └── predictions/
├── notebooks/
└── docs/
```

- Put reusable implementations in the source package and executable entry
  points in `scripts/`.
- Keep machine-specific paths, secrets, and device IDs out of source code.
- Treat raw data as read-only; write derived data separately.
- Preserve split records and prevent preprocessing leakage.
- Use a distinct `run_id`; do not silently overwrite previous results.
- Keep resolved configuration and relevant run metadata with outputs.
- Save resumable training state only when resumption is a requirement.
- Exclude large datasets, weights, caches, and generated artifacts from Git
  unless the project has a deliberate tracking policy.
- Small projects may combine related modules. Do not split code to match a
  template.

Read `references/deep-learning.md` for detailed data, model, training,
evaluation, numerical, and performance guidance.

## 9. Experiment Reproducibility

- Make the path from inputs to results understandable.
- Record data provenance, preprocessing, split definitions, configuration,
  random seeds, code revision, and software versions when they affect results.
- Keep each run's resolved configuration with its outputs.
- Do not silently overwrite prior results.
- Seed relevant random number generators, but do not promise bitwise
  reproducibility across different hardware, versions, or nondeterministic kernels.
- Distinguish successful execution, reproduction of a result, and validation
  of a scientific conclusion.
- Preserve failed or exploratory runs when they materially inform decisions.
- Never fabricate metrics, plots, benchmarks, citations, or observations.

Read `references/reproducibility.md` for detailed experiment, provenance,
environment, randomness, and comparison practices.

## 10. Git and Change Management

- Inspect `git status` before editing when Git is available.
- Preserve pre-existing user changes, including untracked files.
- Review the final diff and check for accidental changes.
- Keep changes focused and reviewable.
- Do not commit, push, create branches, publish repositories, or rewrite
  history unless requested.
- Never force-push, reset, clean, or discard user changes without explicit
  authorization.
- Do not accidentally add generated data, model weights, secrets, credentials,
  or large artifacts to version control.

## 11. Validation and Delivery

Choose checks based on the behavior changed and project risk.

- Run targeted, inexpensive checks first.
- For deep learning changes, check imports, shapes, dtypes, devices, forward
  and backward behavior, and loss/metric behavior as relevant.
- Use a small representative run for training changes when practical.
- Do not launch long training, large-scale processing, expensive GPU jobs, or
  cluster jobs without authorization.
- Do not install, upgrade, or remove global dependencies without permission.
- State what remains unverified when data, dependencies, hardware, credentials,
  or compute are unavailable.
- Passing tests are evidence about tested behavior, not proof of scientific validity.
- Never claim a check passed unless it was actually run and passed.

Read `references/validation-and-delivery.md` for detailed testing, debugging,
scientific validation, and reporting guidance.

## 12. Safety and Data Integrity

- Never expose secrets, tokens, credentials, or private configuration values.
- Do not upload private data or code to external services without authorization.
- Understand the format and trust level of external files and user-provided data.
- Do not delete, overwrite, move, or irreversibly transform user data without
  authorization.
- Explain consequential operations and obtain approval before proceeding.
- Prefer reversible operations and preserve original inputs.

## 13. Final Response

After completing a coding task, report briefly:

1. **Changes** — what changed and why.
2. **Files** — the main files added, modified, or removed.
3. **Validation** — exact checks run and their outcomes.
4. **Not verified** — checks not run and remaining limitations.
5. **Assumptions** — only those that affect use or interpretation.

Be specific and factual. Do not repeat the entire implementation.
