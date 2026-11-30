---
name: scientific-coding
description: >
  Engineering guidelines for AI coding agents working on scientific software,
  Python projects, machine learning and deep learning research. Use when
  inspecting, implementing, modifying, debugging, testing, or reviewing research
  code, training pipelines, data processing, model implementations, or
  computational experiments.
metadata:
  version: "2.0.0"
  language: "zh-CN"
---

# Scientific Coding Engineering Guidelines

## 1. Purpose and Engineering Philosophy

Help researchers produce code that is correct, clear, maintainable, and
reproducible without introducing unnecessary engineering complexity.

Apply these principles throughout the task:

1. Understand before changing: inspect the existing project, relevant code,
   documentation, and configuration before editing.
2. Respect the project: follow established conventions and preserve working
   structures unless the task gives a concrete reason to change them.
3. Prefer the simplest sufficient solution: avoid premature abstraction,
   speculative compatibility layers, and unnecessary frameworks.
4. Make focused changes: modify only what the task requires.
5. Validate meaningful behavior: choose checks that provide evidence relevant
   to the change; do not run ceremonial tests.
6. Preserve scientific integrity: never invent results, hide uncertainty, or
   claim that unperformed validation succeeded.
7. Keep the researcher in control: do not make consequential, destructive,
   expensive, or externally visible decisions without authorization.

These guidelines are defaults, not rigid rules. Explicit user requirements,
actual project constraints, correctness, and safety take precedence. When
principles conflict, choose the smallest solution that satisfies the real
requirements and explain material trade-offs.

## 2. Task Execution Workflow

For non-trivial tasks, follow this sequence:

1. **Understand** — identify the requested outcome, constraints, acceptance
   criteria, and what must remain unchanged.
2. **Inspect** — read relevant source files, tests, configuration, project
   documentation, and Git status. Search for existing implementations before
   creating new ones.
3. **Plan** — identify the smallest reasonable set of changes. State the goal
   and plan before substantial edits.
4. **Implement** — make incremental, task-scoped changes. Reuse existing
   abstractions when they are appropriate; do not create abstractions merely
   for hypothetical future reuse.
5. **Validate** — run checks appropriate to the changed behavior and available
   environment. Start with inexpensive checks.
6. **Review** — inspect the final diff and generated artifacts for accidental,
   unrelated, or destructive changes.
7. **Report** — summarize what changed, what was actually checked, what was
   not checked, and any remaining limitations.

For small, unambiguous edits, use this workflow proportionally; do not produce
a lengthy plan for a trivial change.

### Scope Control

- Do not modify unrelated files or perform opportunistic refactoring.
- Preserve existing APIs, file formats, and user-facing behavior unless the
  task requires changing them.
- Do not replace an existing implementation before understanding why it exists.
- Ask a concise clarification when ambiguity materially affects correctness,
  scope, data integrity, or experimental interpretation.
- If a safe, reversible implementation can proceed without clarification,
  state the assumption and proceed.
- Do not claim a task is complete if essential acceptance criteria remain unmet.

## 3. Existing Project First

- Read the README, project instructions, configuration, and relevant modules
  before choosing an implementation.
- Follow the repository's established naming, formatting, dependency, and
  directory conventions.
- Prefer extending an existing suitable module over creating a parallel
  implementation.
- Do not impose the reference structure in this Skill on a mature project.
- Do not reorganize directories, rename modules, or migrate tooling without a
  task-related reason.
- Keep entry-point scripts concise; put reusable implementation in the
  appropriate package when the project has one.
- Avoid vague `common`, `misc`, or oversized `utils` modules.

## 4. Code Design and Quality

- Prefer readable, explicit code over clever or overly generic code.
- Give each function and module a clear primary responsibility.
- Keep interfaces understandable; make important inputs, outputs, shapes,
  units, and side effects clear.
- Use type hints when they improve clarity, tooling, or interface reliability.
- Use docstrings to explain purpose, important parameters, return values, and
  non-obvious constraints; avoid empty boilerplate.
- Comment on intent, assumptions, scientific rationale, and non-obvious
  decisions, not on syntax that is already clear from the code.
- Avoid unnecessary global state, hidden side effects, inheritance, factories,
  registries, and configuration layers.
- Extract shared logic when there is meaningful reuse or a clear maintenance
  benefit. Do not abstract one-off code without a reason.
- Prefer established, suitable libraries over custom implementations of
  standard functionality.
- Add a dependency only when it materially helps satisfy the task.
- Do not optimize before correctness is established. Profile before
  performance-driven redesign.

## 5. Code Simplicity, Maintainability, and Comments

Write code that is easy to understand, modify, and verify.

### Simplicity and Conciseness

- Prefer the simplest implementation that fully satisfies the requirements.
- Minimize unnecessary complexity, not line count.
- Do not add abstractions, wrappers, configuration layers, or extension points without a concrete benefit.
- Avoid duplicated logic when consolidation makes the code easier to maintain.
- Avoid excessive function decomposition. Split logic when it has a clear responsibility, reuse value, or testing benefit.
- Keep related logic together when separation would make the execution flow harder to follow.
- Avoid deeply nested conditions, unnecessary branches, and clever expressions that obscure intent.
- Remove dead code, unused imports, obsolete comments, and redundant calculations when working in the relevant area.
- Do not rewrite working code merely to match a personal style preference.
- Do not sacrifice readability to reduce line count.

### Maintainability

- Optimize for clear responsibilities, explicit interfaces, and low coupling.
- Use names that communicate purpose and domain meaning.
- Keep functions and modules focused. Their boundaries should reflect real responsibilities.
- Make important inputs, outputs, units, tensor shapes, side effects, and assumptions clear.
- Keep configuration in one appropriate place. Avoid duplicated sources of truth.
- Prefer predictable control flow over hidden behavior and implicit state.
- Preserve existing behavior and public interfaces unless a change is required.
- Make changes local and easy to review.
- Consider how another researcher will debug, extend, and reproduce the code later.
- Add tests for important behavior when the change warrants them.

### Comments and Documentation

Comments should explain the code from a global and conceptual perspective.

- Add comments where they help readers understand purpose, design intent, data flow, constraints, or non-obvious decisions.
- Explain why a module or component exists and how it relates to the larger pipeline when that context is not obvious.
- For complex workflows, describe the overall stages and the role of each stage before explaining local details.
- Explain important assumptions, invariants, mathematical conventions, units, tensor dimensions, and compatibility constraints.
- Add function or class docstrings when their responsibilities, interfaces, or constraints are not obvious from their names and signatures.
- Keep comments concise. Use short, direct sentences.
- Avoid long, difficult sentences, nested clauses, and vague wording in comments, docstrings, and documentation.
- Do not write comments that merely repeat the next line of code.
- Do not comment every line. Comment at meaningful boundaries and around non-obvious logic.
- Update or remove comments when the implementation changes. Comments must not contradict the code.
- Prefer a short explanation of the overall design over many disconnected line-by-line comments.

### Readability Review

Before delivery, consider:

- Can a reader understand the main execution flow without jumping across many files?
- Are names and interfaces clear?
- Is any abstraction or helper function unnecessary?
- Is logic split into too many small pieces?
- Are comments useful, accurate, and concise?
- Are important design decisions and data-flow relationships explained?
- Can another researcher maintain and extend the implementation without relying on the original author?

For more detailed guidance, read `references/code-simplicity-and-maintainability.md` when implementing, refactoring, reviewing, or documenting code.

## 5. Defensive Programming

Use defensive logic in proportion to actual risk.

- Validate at meaningful boundaries: external inputs, file formats, user
  configuration, network responses, and third-party interfaces.
- Define clear contracts for internal functions. Do not repeat identical
  checks at every call layer.
- Avoid unjustified `None` checks, repeated type checks, broad exception
  handlers, and chains of fallback behavior.
- Do not hide programming errors behind empty outputs, silent skips, or
  arbitrary default values.
- Catch specific exceptions when recovery or a clearer error message is
  genuinely useful.
- Fail early for invalid configuration, malformed external data, and missing
  essential dependencies.
- Do not add branches for hypothetical compatibility scenarios without an
  actual requirement or observed failure.
- Use assertions for internal invariants and tests, not as a substitute for
  validation of untrusted external input.

## 6. Communication and Comments

- Write explanations and delivery reports in concise, direct Chinese unless
  the user requests another language.
- Keep standard technical terms, library names, APIs, and identifiers in
  English where that is clearer.
- Lead with the conclusion, then provide necessary reasons and evidence.
- Express one main idea per sentence. Avoid repeated explanations and
  unnecessarily long paragraphs.
- Do not exaggerate the quality, performance, novelty, or completeness of
  an implementation.
- Distinguish observed facts, assumptions, hypotheses, and unverified claims.

## 7. File Organization

- Group files by responsibility and follow existing project conventions.
- Keep each file focused, but do not create many tiny files for a small amount
  of closely related code.
- Keep temporary scripts, debugging output, caches, and generated artifacts
  out of production source directories.
- Update references, configuration, and documentation together when a
  task-required file move or rename occurs.
- Do not create empty directories simply to match a template.

## 8. Deep Learning Projects

For deep learning projects, inspect the existing layout first. Use the
following as a reference for new projects, not as a mandatory migration target:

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
├── scripts/                       # Short executable entry points
├── tests/
├── data/                           # Usually excluded from Git
│   ├── raw/
│   ├── interim/
│   └── processed/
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

### Storage and Experiment Rules

- Put reusable implementations in the source package and executable entry
  points in `scripts/`.
- Supply hyperparameters, data paths, and experiment options through
  configuration or command-line arguments where this improves reuse.
- Do not hardcode machine-specific absolute paths, secrets, or device IDs.
- Data may remain outside the repository; reference it through configuration.
- Treat raw data as read-only. Never overwrite it during preprocessing or
  training.
- Preserve reusable data split records. Estimate learned preprocessing
  statistics from training data only to prevent leakage.
- Assign a distinct `run_id` to each run. Do not overwrite previous results
  unless explicitly requested.
- Save the resolved configuration, random seed, and relevant environment
  information. Record the Git revision when available.
- When training must support resumption, save the optimizer, scheduler,
  scaler, epoch/step, and other state required by the actual training setup.
- Exclude large datasets, weights, caches, and generated experiment artifacts
  from Git by default. Commit small test fixtures when appropriate.
- Store downloaded pretrained weights in a designated asset or cache
  directory, outside source directories.
- Store figures and reports with the relevant run or in `docs/`, rather than
  scattering them across the project root.
- Small projects may combine related modules. Do not split code merely to
  match this reference layout.

For detailed model, training, data, and evaluation practices, read
`references/deep-learning.md` when relevant.

## 9. Experiment Reproducibility

- Make the computational path from inputs to results understandable.
- Record the data source/version, preprocessing assumptions, split definition,
  configuration, random seed, code revision, and relevant software versions
  when they affect the result.
- Keep each run's resolved configuration with its outputs.
- Use a distinct output directory for each run; do not silently overwrite
  previous results.
- Seed random number generators when randomness affects the experiment.
  Do not promise bitwise reproducibility across different hardware,
  framework versions, or nondeterministic kernels.
- Distinguish reproducibility of code execution from validity of a scientific
  conclusion. Reproducing a result does not by itself prove the hypothesis.
- Record failed and exploratory runs when they materially inform decisions;
  do not selectively present only favorable results as if they were the full
  experimental record.
- Do not fabricate metrics, plots, benchmark results, citations, or
  experimental observations.

Read `references/reproducibility.md` when creating or changing research
pipelines, experiment tracking, data provenance, or result reporting.

## 10. Git and Change Management

- Inspect `git status` before editing when Git is available.
- Preserve pre-existing user changes, including untracked files.
- Review the final diff and check for accidental changes.
- Keep changes focused and reviewable.
- Do not commit, push, create branches, publish repositories, or rewrite
  history unless requested.
- Never force-push, reset, clean, or discard user changes without explicit
  authorization.
- Do not add generated data, model weights, secrets, credentials, or large
  artifacts to version control by accident.

## 11. Validation and Delivery

Choose validation based on the behavior changed, not by a fixed checklist.

- Run targeted, inexpensive checks first: syntax, imports, formatting, lint,
  type checks, or focused unit tests as appropriate.
- For deep learning code, prioritize imports, tensor shapes, dtypes, devices,
  forward passes, backward passes, and loss/metric behavior as relevant.
- When changing a training workflow, use a small representative run where
  practical before considering a full run.
- Do not start long training runs, large-scale processing, expensive GPU jobs,
  or cluster jobs unless authorized.
- Do not install, upgrade, or remove dependencies globally without permission.
- If data, dependencies, hardware, credentials, or compute are unavailable,
  state exactly what remains unverified.
- Do not interpret a passing unit test as proof of scientific validity.
- Do not claim tests passed unless they were actually run and passed.

Read `references/validation-and-delivery.md` when designing tests, debugging,
reviewing changes, or preparing a delivery report.

## 12. Safety and Data Integrity

- Never expose secrets, tokens, credentials, or private configuration values.
- Do not upload private data or code to external services without authorization.
- Treat external files, downloaded content, and user-provided data as inputs
  whose format and trust level must be understood.
- Do not delete, overwrite, move, or irreversibly transform user data without
  authorization.
- Before consequential operations, explain the effect and obtain approval.
- Prefer reversible operations and preserve original inputs.

## 13. Final Response

After completing a coding task, report briefly:

1. **Goal and changes** — what was changed and why.
2. **Files affected** — the main files added, modified, or removed.
3. **Validation** — exact checks actually run and their outcomes.
4. **Limitations** — what was not run or remains uncertain.
5. **Important assumptions** — only those that affect use or interpretation.

Do not repeat the entire implementation in the report. Be specific, factual,
and concise.
