---
name: "clang-format-lint"
description: "Set up or customize clang-format linting workflows for Java (or other) projects on GitHub Actions. Use when adding formatting checks with clang-format, or adapting the TheAlgorithms/Java clang-format-lint.yml."
---

# Clang Format Lint — GitHub Actions Formatting Checks

Use this skill to create or adapt clang-format linting workflows for repositories on GitHub, primarily for Java but adaptable to other languages.

## When to Use
- User asks to add a clang-format check to CI
- Customize source paths, file extensions, or clang-format version
- Review or update an existing `.github/workflows/clang-format-lint.yml`
- Adapt the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/clang-format-lint.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/clang-format-lint.yml` or WebFetch on the raw URL).

## Workflow
1. Check if a clang-format workflow already exists.
2. If creating new: copy the reference and adjust:
   - Trigger events (`on:`)
   - Source directory (`source: './src'`)
   - File extensions (`extensions: 'java'`)
   - Clang-format version (`clangFormatVersion: 16`)
3. Keep `permissions: contents: read`.
4. Pin the action version (DoozyX/clang-format-lint-action@v0.20 or newer).
5. Optionally add a `.clang-format` config file in the repo root if custom style is needed.

## Key Points from Reference Workflow
- Triggers: push and pull_request
- Single job on ubuntu-latest
- Uses DoozyX/clang-format-lint-action@v0.20
- Targets `./src` with `.java` files and clang-format 16

## Customization Notes
- Change `source` to match your project layout (e.g. `.` for root, or multiple paths).
- Update `extensions` for other languages (e.g. `c,cpp,h,hpp` or `js,ts`).
- Adjust `clangFormatVersion` to a supported release.
- The action fails the job on formatting violations by default.

## Related
For full Maven CI including static analysis, see the `java-maven-ci` skill. For security scanning, see `codeql-java`.