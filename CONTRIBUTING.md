# Contributing Guide

This document defines the personal workflow and conventions for maintaining **Coding-Journey**. Following these standards keeps the repository clean, consistent, and easy to navigate as it grows.

## File Naming Convention

Use clear, descriptive, lowercase **kebab-case** names that reflect what the problem asks:

```text
problem-name.py
problem-name.c
problem-name.cpp
problem-name.java
problem-name.js
```

> **Java note:** Because Java requires a `public class` name to match its filename, use `PascalCase.java` whenever a file declares a public class, or omit the `public` modifier when following kebab-case strictly.

## Organizing Solutions

- Place every file inside the matching **language** and **topic** folder.
- Each topic folder includes a blank starter file (`practice.py`, `practice.c`, `practice.cpp`, `Practice.java`, or `practice.js`) so you have a ready-to-edit space for coding—write directly in it, or copy/create new files named per problem.
- If an exercise combines several concepts and does not fit neatly into one topic, place it in that language's `Problem-Solving/` directory.
- Keep reference links and study notes inside [Resources/](./Resources/README.md).
- Avoid uploading duplicate solutions for the same problem unless exploring a meaningfully different approach (in which case, distinguish it clearly in the filename).
- Do not commit compiled binaries, virtual environments, dependencies, or editor-generated files. See [.gitignore](./.gitignore) for ignored patterns.

## Code Quality Guidelines

- Write readable, well-indented, and consistently formatted code.
- Use meaningful variable and function names.
- Add brief comments where the logic is non-obvious, or include a short header comment stating the problem objective and approach.
- Remove unused imports, leftover debug prints, and temporary files before committing.

## Commit Message Style

Write short, clear commit messages in the imperative mood that describe what changed.

**Examples:**

```text
Add Python basic exercises
Add loop practice problems
Solve string manipulation exercises
Add array programming practice
Update C programming exercises
```

## Typical Workflow

1. Choose the language and topic folder for the problem.
2. Create your solution file following the naming convention above.
3. Run and test the solution locally to make sure it behaves as expected.
4. Check `git status` to ensure no build artifacts or temporary files are staged.
5. Stage and commit only meaningful changes with a clear message.
6. Update the progress-tracking table in [README.md](./README.md) when appropriate.
