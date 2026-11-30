# Research Reproducibility Reference

Read this file when creating or changing experiments, data pipelines, result
tracking, benchmark procedures, or research artifacts.

## 1. Experiment Definition

- Give each experiment a clear question or purpose.
- Identify the baseline, changed factors, and evaluation criteria.
- Keep the experiment configuration separate from implementation code when
  parameters are expected to vary.
- Avoid creating a general experiment framework for a small, one-off study.
- Make the actual configuration used by a run available alongside its outputs.

## 2. Data Provenance

Record the information needed to identify and interpret the data:

- source and dataset version or acquisition date;
- license or usage restrictions when relevant;
- preprocessing and filtering steps;
- split definitions and random seed;
- exclusions, missing-data handling, and important assumptions.

Do not copy large datasets into a repository merely for convenience. Use the
project's existing data management approach. Introduce DVC, Git LFS, or an
external data registry only when the project scale and collaboration needs
justify it.

## 3. Environment and Dependencies

- Follow the existing environment manager and dependency conventions.
- Record Python and relevant library versions when they affect results.
- Prefer a project-level environment over modifying the system environment.
- Use a lock file or pinned environment when exact dependency resolution is
  important and supported by the project.
- Use containers only when operating-system libraries, CUDA, compilers, or
  cluster differences materially affect reproducibility.
- Do not regenerate or replace dependency lock files without understanding
  the project's workflow.

## 4. Randomness and Determinism

- Identify random operations that affect data splits, sampling, augmentation,
  initialization, or model execution.
- Set and record seeds for the relevant libraries and frameworks.
- Prefer local random generators when they make randomness easier to reason
  about and isolate.
- Enable deterministic algorithms only when the reproducibility requirement
  justifies possible performance costs or unsupported operations.
- Explain that seeds do not guarantee bitwise-identical results across
  hardware, drivers, library versions, and nondeterministic operations.

## 5. Run Records and Outputs

For each meaningful run, preserve as appropriate:

- unique run identifier;
- resolved configuration;
- code revision or commit hash;
- data version and split identity;
- random seed;
- relevant environment information;
- logs, metrics, checkpoints, and predictions needed for interpretation.

Do not record secrets. Do not overwrite prior runs by default. Keep outputs
organized by run and avoid scattering generated files across the project.

## 6. Comparing Experiments

- Change one factor at a time when the goal is to isolate its effect, unless
  the experimental design intentionally studies interactions.
- Keep data splits, training budgets, and evaluation protocols comparable.
- Record deviations from the planned protocol.
- Distinguish exploratory results from confirmatory results.
- Preserve unsuccessful runs when they are relevant to understanding the
  research process.
- Do not infer causality from a comparison that does not support it.

## 7. Reproduction Claims

Use precise language:

- "The script ran successfully" means the execution completed.
- "The result was reproduced" requires a defined comparison with an earlier
  result under sufficiently specified conditions.
- "The method is validated" requires evidence appropriate to the scientific
  claim; a successful run alone is insufficient.
- State tolerances and expected variation when exact numerical equality is
  not appropriate.

A one-command pipeline, automated regression reference, data archive, DOI,
or container can be useful for some projects. Do not impose these mechanisms
on every project. Adopt them when the project needs them and the maintenance
cost is justified.
