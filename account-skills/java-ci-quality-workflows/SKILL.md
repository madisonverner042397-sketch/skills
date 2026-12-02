---
name: "java-ci-quality-workflows"
description: "Set up GitHub Actions CI and code-quality checks for Java/Maven repos (build+test+coverage, CodeQL, Infer, clang-format lint, project-structure enforcement), modeled on TheAlgorithms/Java."
---

# Java CI & Quality Workflows (GitHub Actions)

Create or adapt GitHub Actions workflows for Java repositories, using the TheAlgorithms/Java repo's `.github/workflows/` as the reference. Covers five workflows: Maven build/test CI, CodeQL, Infer, clang-format lint, and project-structure checks.

## Getting the reference files
The reference YAMLs live in the public repo `TheAlgorithms/Java` under `.github/workflows/`. Fetch the current version before adapting (e.g. `gh api repos/TheAlgorithms/Java/contents/.github/workflows/<file>` or WebFetch on the raw GitHub URL). Action version pins listed below were current when this skill was written; prefer whatever the live file pins, and keep versions reasonably current.

## General workflow
1. Check whether a matching workflow already exists in the target repo's `.github/workflows/`.
2. If creating new: fetch the reference file, copy it in, and adjust triggers, JDK version, paths, and commands as described per workflow below.
3. Default to `permissions: contents: read` at the top level; add only what a job needs.
4. Pin action versions; don't use floating `@main`/`@master`.
5. Confirm any Maven plugins the workflow invokes (Checkstyle, SpotBugs, PMD) are actually configured in `pom.xml`.

---

## 1. Maven build / test CI — `build.yml`
**Use when:** adding a Maven build/test workflow, coverage upload, or static-analysis steps.

Reference shape:
- Triggers: `push` and `pull_request`
- Single job on `ubuntu-latest`
- JDK 21 Temurin via `actions/setup-java` (ref pins: `checkout@v7`, `setup-java@v6.2.0`, `codecov-action@v7`)
- `mvn --batch-mode --update-snapshots verify`, then three static-analysis goals (Checkstyle, SpotBugs, PMD)
- Conditional Codecov upload: tokenless for external/fork PRs, `CODECOV_TOKEN` secret for the main repo

Adjust:
- `java-version` / `distribution`
- Maven command
- Drop or replace Codecov steps if not used
- Remove static-analysis steps whose plugins aren't in `pom.xml`
- Add a JDK matrix if multiple versions must be supported

## 2. CodeQL security scanning — `codeql.yml`
**Use when:** adding CodeQL to a Java/Kotlin project or reviewing a code-scanning config.

Reference shape:
- Triggers: `workflow_dispatch`, push to `master`, `pull_request`, weekly schedule
- Two jobs: `AnalyzeJava` (JDK setup + explicit Maven build) and `AnalyzeActions` (scans the workflows themselves with the `actions` language)
- Ref pins: `checkout@v7`, `setup-java@v6.2.0`, `codeql-action@v4.39.2`
- Build: `mvn --batch-mode --update-snapshots verify`

Rules:
- Permissions must include `security-events: write`.
- For compiled languages, put an explicit build step between `codeql-action/init` and `codeql-action/analyze`.
- Use the `java-kotlin` language identifier.
- Swap the Maven build for the Gradle equivalent on Gradle projects.
- Adjust `category` labels if several languages are analyzed.
- A matrix variant (JDK 21/25 × ubuntu/windows) is a reasonable extension if cross-platform coverage matters.

## 3. Infer static analysis — `infer.yml`
**Use when:** adding Facebook Infer checks to CI.

Reference shape:
- Triggers: `workflow_dispatch`, push to `master`, `pull_request`
- Single job on `ubuntu-latest`, JDK 21 Temurin
- Installs Infer via `srz-zumix/setup-infer@v1`, prints version
- Runs `mvn clean`, then `infer --java-version 21 --fail-on-issue -- mvn test`
- `permissions: contents: read`

Adjust:
- Maven goals passed to Infer (`compile`, `verify`, or a specific test)
- Infer flags for strictness; `--fail-on-issue` makes the job fail on any finding
- The upstream file ends with a literal `...`; treat the shown steps as the complete intent
- Matrix variant (JDK 21/25 × ubuntu/windows) is optional

## 4. clang-format lint — `clang-format-lint.yml`
**Use when:** adding a formatting check with clang-format (Java by default, any language the action supports).

Reference shape:
- Triggers: `push` and `pull_request`
- Single job on `ubuntu-latest`
- `DoozyX/clang-format-lint-action@v0.20` (or newer)
- `source: './src'`, `extensions: 'java'`, `clangFormatVersion: 16`
- `permissions: contents: read`

Adjust:
- `source` to match the layout (`.` for root, or multiple paths)
- `extensions` for other languages (`c,cpp,h,hpp`, `js,ts`)
- `clangFormatVersion` to a supported release
- Add a `.clang-format` file at the repo root for custom style
- The action fails the job on violations by default

## 5. Project structure check — `project_structure.yml` + `scripts/check_structure.py`
**Use when:** enforcing that Java sources live under an expected package layout.

Reference shape:
- Triggers: `workflow_dispatch`, push to `master`, `pull_request`
- Sets up Python 3.13 and runs `.github/workflows/scripts/check_structure.py`
- The script walks every `*.java` file and requires its path to start with `src/main/java/com/thealgorithms/` or `src/test/java/com/thealgorithms/`; exits 1 otherwise
- `permissions: contents: read`

Adjust:
- The allowed parent paths in the script for a different base package or extra allowed locations
- Python version
- Place the script under `.github/workflows/scripts/` or update the `run` path
- Extend the script for other file types or rules

---

## Related
For repo housekeeping (stale issues/PRs, closing failed PRs, Dependabot, DIRECTORY.md generation, issue forms) see the `github-repo-automation` skill.