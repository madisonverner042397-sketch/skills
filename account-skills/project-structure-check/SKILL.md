---
name: "project-structure-check"
description: "Set up or customize GitHub Actions workflows that enforce project structure rules for Java repositories. Use when adding directory layout checks, or adapting the TheAlgorithms/Java project_structure.yml and check_structure.py."
---

# Project Structure Check — GitHub Actions Enforcement

Use this skill to create or adapt workflows that verify Java source files live under the expected package layout.

## When to Use
- User asks to enforce a specific directory structure in CI
- Customize the allowed package roots or file patterns
- Review or update an existing project structure workflow
- Adapt the reference from TheAlgorithms/Java

## Reference files
`TheAlgorithms/Java` → `.github/workflows/project_structure.yml` and `.github/workflows/scripts/check_structure.py`. Fetch both live files before adapting (`gh api repos/TheAlgorithms/Java/contents/<path>` or WebFetch on the raw URLs).

## Workflow
1. Check if a structure-check workflow already exists.
2. If creating new: copy the workflow and the checker script.
3. Adjust:
   - Triggers (`workflow_dispatch`, push to master, pull_request)
   - Python version (default 3.13)
   - The allowed parent paths in the Python script (default `src/main/java/com/thealgorithms/` and `src/test/java/com/thealgorithms/`)
4. Keep `permissions: contents: read`.
5. The job fails (exit 1) if any `.java` file is outside the allowed trees.

## Key Points from Reference
- Triggers: workflow_dispatch + push to master + pull_request
- Sets up Python 3.13 and runs `.github/workflows/scripts/check_structure.py`
- Script walks all `*.java` files and requires each to have one of the two expected parents

## Customization Notes
- Edit the path checks in `check_structure.py` for different base packages or additional allowed locations.
- Add more file types or rules as needed.
- Place the script under `.github/workflows/scripts/` (or update the run path).

## Related
For build and static analysis see `java-maven-ci`. For other checks see `clang-format-lint` and `infer-static-analysis`.