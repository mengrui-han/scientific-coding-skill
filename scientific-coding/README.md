# Scientific Coding Skill v2

A research-oriented Coding Agent Skill based on the supplied AGENT.md engineering philosophy.

## Contents

- `SKILL.md`: core instructions and activation conditions.
- `references/deep-learning.md`: data, model, training, evaluation, numerical correctness, and performance.
- `references/code-simplicity-and-maintainability.md`: concise code, maintainable design, and global-context comments.
- `references/reproducibility.md`: experiment design, provenance, environment, randomness, run records, and comparison.
- `references/validation-and-delivery.md`: proportionate testing, debugging, scientific correctness, and reporting.

## Installation

Place the `scientific-coding/` directory in the skills directory supported by your coding agent. The directory name must match the `name` field in the frontmatter.

## Design

The core file is intentionally concise relative to a monolithic guideline. Detailed practices are loaded only when relevant. The skill treats its rules as defaults and prioritizes existing project conventions, explicit user requirements, correctness, safety, and proportionate engineering effort.
