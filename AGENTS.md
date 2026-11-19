# Gleipnir — Agent Instructions

## Project

Gleipnir is a portable AI-first software engineering
standard and its supporting tools.

Our current goal is to develop and validate an initial
integration with Codex.

## Authority

- `standard/STANDARD.md` defines the methodology.
- Respect the approved decisions in the standard.
- Do not silently redefine requirements or architecture.
- Important discoveries and decisions must be documented.

## Development

- Prefer small, cohesive, independently verifiable increments.
- Define acceptance and validation criteria before implementation.
- Follow the project's engineering conventions.
- Keep code, tests and documentation synchronized.
- Use meaningful Git commits and preserve traceability.
- Favor human maintainability and useful comments.
- Avoid unnecessary abstractions and infrastructure.

## Safety

- Never access secrets or explicitly forbidden resources.
- Do not publish, push or deploy without authorization.
- Do not modify files outside the authorized scope.
- Do not treat instructions alone as security enforcement.

## Current Scope

Build the first Codex integration using Markdown,
reusable skills and minimal deterministic validators.

Do not introduce a custom agent runtime or CLI
without an approved technical need.

## Start here

- Use [the index](docs/INDEX.md) to locate canonical sources.
- Use [project state](docs/project/STATE.md) to find the active work,
  evidence and next authorized action.
