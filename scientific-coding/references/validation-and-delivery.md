# Validation, Debugging, and Delivery Reference

Read this file when testing, debugging, reviewing, or reporting code changes.

## 1. Choose Proportionate Checks

Select checks based on the changed behavior and project risk. Prefer the
smallest checks that provide useful evidence.

Examples:

- Documentation-only change: inspect rendered Markdown and links where
  practical.
- Small Python edit: syntax/import check or focused test.
- Data transformation: small representative input and output invariants.
- Model change: import, shape, forward pass, and backward pass as relevant.
- Training change: short run on a small representative subset where practical.
- Evaluation change: known examples or a reference calculation.
- Performance change: benchmark under documented, comparable conditions.

Do not run every possible check after every trivial edit.

## 2. Test Design

- Test behavior and meaningful invariants, not private implementation details.
- Use small synthetic inputs when real datasets are unnecessary.
- Prefer deterministic tests with clear expected outcomes.
- Cover important edge cases and known failure modes.
- Turn confirmed bugs into regression tests when the test cost is reasonable.
- Avoid brittle tests that depend on incidental ordering, machine-specific
  paths, or exact floating-point equality without a reason.
- Use numerical tolerances appropriate to the operation and dtype.
- Reuse the project's current test framework and conventions.

## 3. Debugging

- Reproduce the failure with the smallest useful example.
- Read the complete relevant traceback and inspect the failing inputs.
- Identify the root cause before adding checks, fallbacks, or workarounds.
- Change one likely cause at a time when practical.
- Verify that the fix addresses the original failure and does not alter
  unrelated behavior.
- Do not suppress warnings or exceptions merely to make output look clean.
- Distinguish code defects from environment, dependency, data, and hardware
  problems.

## 4. Scientific Correctness

- Check units, dimensions, coordinate conventions, label semantics, and
  aggregation rules when they affect interpretation.
- Verify that the implementation matches the intended mathematical
  definition, not merely that it executes.
- Use hand-computable examples or independent reference calculations for
  critical formulas when practical.
- Check data leakage and evaluation contamination when modifying data or
  training workflows.
- Treat tests as evidence about tested behavior, not proof of a scientific
  hypothesis.

## 5. Resource and Operation Boundaries

- Start with lightweight checks before expensive workflows.
- Do not launch long training, large data processing, GPU-intensive jobs, or
  cluster submissions without authorization.
- Do not delete outputs, checkpoints, datasets, or caches unless requested
  or explicitly approved.
- Do not install or upgrade global dependencies without permission.
- If a required resource is unavailable, report the limitation rather than
  substituting an unverified result.

## 6. Final Review

Before delivery:

- inspect the diff and changed-file list;
- check for accidental edits, debug code, temporary files, and secrets;
- confirm that generated artifacts are in the intended location;
- confirm documentation and configuration remain consistent;
- verify that no user changes were overwritten.

## 7. Delivery Report

Use a concise structure:

### Changes
- Summarize the implementation and affected files.

### Validation
- List the exact commands or checks actually run and their outcomes.

### Not verified
- State checks not run and why, such as unavailable data, GPU, dependency,
  credentials, or time.

### Limitations and assumptions
- Mention only issues that affect use, interpretation, or follow-up work.

Never fabricate command output, test results, benchmark numbers, or scientific
conclusions.
