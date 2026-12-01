# Scientific Coding Skill

## Contents

- `SKILL.md`: core behavior rules, task workflow, and high-level scientific
  engineering requirements.
- `references/code-simplicity-and-maintainability.md`: detailed guidance on
  readable expressions, complexity, comments, and maintainability review.
- `references/deep-learning.md`: data, model, training, evaluation, numerical
  correctness, and performance.
- `references/reproducibility.md`: experiment design, provenance, environment,
  randomness, run records, and comparisons.
- `references/validation-and-delivery.md`: proportionate testing, debugging,
  scientific correctness, and delivery reports.

## Installation

Place the `scientific-coding/` directory in the skills directory supported by
your coding agent. The directory name must match the `name` field in the
frontmatter.

## Documentation Design

The core file defines what the agent should do. Reference files explain how
to apply domain-specific practices in detail. Avoid copying full reference
checklists into the core file; consult the relevant reference when the task
needs that depth.

Rules in this Skill are defaults. Existing project conventions, explicit user
requirements, correctness, safety, and proportionate engineering effort take
priority.
