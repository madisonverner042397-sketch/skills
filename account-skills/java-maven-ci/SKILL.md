---
name: "java-maven-ci"
description: "Set up or customize Maven CI workflows for Java projects on GitHub Actions. Use when adding build, test, coverage, or static analysis (Checkstyle, SpotBugs, PMD) jobs, or adapting the TheAlgorithms/Java build.yml."
---

# Java Maven CI — GitHub Actions Build Workflows

Use this skill to create or adapt Maven-based continuous integration workflows for Java repositories on GitHub.

## When to Use
- User asks to add a Maven build/test workflow
- Customize JDK version, coverage upload, or static analysis steps
- Review or update an existing `.github/workflows/build.yml`
- Adapt the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/build.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/build.yml` or WebFetch on the raw GitHub URL). Prefer the action versions it pins over the ones noted below.

## Workflow
1. Check if `.github/workflows/build.yml` (or similar) already exists.
2. If creating new: copy the reference and adjust:
   - Trigger events (`on:`)
   - Java version and distribution (default Temurin 21)
   - Maven command (default `mvn --batch-mode --update-snapshots verify`)
   - Codecov conditions (fork vs main repo)
   - Static analysis plugins (Checkstyle, SpotBugs, PMD)
3. Keep `permissions: contents: read` unless more is required.
4. Pin action versions reasonably current (checkout@v7, setup-java@v6.2.0, codecov-action@v7 at time of writing).
5. Ensure Maven plugins for Checkstyle/SpotBugs/PMD are configured in `pom.xml` if the checks are included.

## Key Points from Reference Workflow
- Triggers: push and pull_request
- Single job on ubuntu-latest
- JDK 21 Temurin via setup-java
- Explicit Maven verify + three static analysis goals
- Conditional Codecov upload (tokenless for external PRs, token for main repo)

## Customization Notes
- Change `java-version` and `distribution` as needed.
- Replace or drop Codecov steps if not using it (requires `CODECOV_TOKEN` secret for the main repo path).
- Adjust or remove static analysis steps if plugins are not set up.
- Add matrix builds for multiple JDKs if required.

## Related
For CodeQL security scanning, see the `codeql-java` skill. For Infer, see `infer-static-analysis`.