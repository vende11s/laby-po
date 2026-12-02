---
name: laby-po
description: >-
  Implements Java programming labs from the Soamid/obiektowe-lab repository
  with production-ready code, Given-When-Then tests, strict scope adherence,
  and controlled Git workflows. Use when the user asks to implement a specific
  lab from obiektowe-lab.
---

# Obiektowe Lab (Java)

Implement a specified Java lab from [Soamid/obiektowe-lab](https://github.com/Soamid/obiektowe-lab/tree/master) to production-grade standards while strictly following the lab specification and Git rules.

## Workflow

1. **Confirm the lab number**: The user must specify which lab number to implement. If it is missing, ask the user before doing anything else.
2. **Check for bonus tasks**: If the lab contains a bonus or optional section, ask the user whether to include it before implementing.
3. **Implement the solution**: Build the solution in Java following the specification and code quality standards below.
4. **Write and run tests**: Starting from lab 2 (unless an earlier lab states otherwise), add unit tests following the Given-When-Then structure, and verify that the project compiles and all tests pass.

## Scope Adherence

- Follow the lab instructions closely.
- Do not add extra features, classes, abstractions, or behavior beyond what is required by the lab specification.
- Only implement bonus or optional tasks if the user explicitly confirms they want them.

## Code Quality Standards

- Write clean, production-ready Java code — not a quick student prototype.
- Apply sound software engineering principles (proper encapsulation, clear naming, immutability where appropriate, cohesive classes, and clean separation of concerns).
- **No comments**: Do not write any comments anywhere in the codebase (no inline `//`, no block `/* */`, and no Javadoc `/** */`), unless the user or the lab specification states otherwise. Rely on self-documenting code and clear naming.

## Testing Standards

- Starting from lab 2 (unless an earlier lab states otherwise), write thorough unit tests for the implemented functionality.
- Structure every test according to the **Given / When / Then** pattern.

## Git & Version Control Policy

- **Do not commit by default**: Leave all changes uncommitted unless the user explicitly asks to commit.
- **No unexpected pushes**: Never push to a remote repository unless explicitly instructed to do so.
- **Ask about naming conventions**: When the user asks to create a commit, branch, or pull request, ask whether they prefer:
  - A generic naming style (e.g., `lab1`), or
  - A conventional style (e.g., `feat: ...`).
  Confirm this preference for the **commit message**, **branch name**, and **PR title** as applicable.
- **No co-author attribution**: Never add yourself or any AI tool as a `Co-Authored-By` trailer or co-author.
- **No agent-prefixed branches**: Never create branch names with agent/tool prefixes such as `codex/`.
