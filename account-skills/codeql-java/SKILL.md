---
name: "codeql-java"
description: "Set up or customize CodeQL security scanning workflows for Java and Kotlin projects. Use when adding CodeQL analysis, reviewing GitHub Actions code scanning configs, or adapting the TheAlgorithms/Java CodeQL workflow."
---

# CodeQL for Java — Security Scanning Workflows

Use this skill to create or adapt CodeQL analysis workflows for Java/Kotlin repositories on GitHub.

## When to Use
- User asks to add CodeQL scanning to a Java project
- Review or update an existing `.github/workflows/codeql.yml`
- Customize triggers, languages, or build steps for Maven/Gradle projects
- Compare against the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/codeql.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/codeql.yml` or WebFetch on the raw URL). Prefer its pinned versions.

## Workflow
1. Check if `.github/workflows/codeql.yml` already exists in the target repo.
2. If creating new: copy the reference and adjust:
   - Branch names (default `master` or `main`)
   - Java version and distribution
   - Build command (Maven vs Gradle)
   - Schedule cron if desired
3. Ensure permissions include `security-events: write`.
4. For compiled languages, include an explicit build step after `codeql-action/init` and before `analyze`.
5. Use `java-kotlin` language identifier for modern CodeQL.
6. Optionally add a separate job for `actions` language to scan the workflows themselves.

## Key Points from Reference Workflow
- Triggers: workflow_dispatch, push to master, pull_request, weekly schedule
- Two jobs: AnalyzeJava (with JDK setup + Maven build) and AnalyzeActions
- Action pins at time of writing: checkout@v7, setup-java@v6.2.0, codeql-action@v4.39.2
- Explicit Maven build: `mvn --batch-mode --update-snapshots verify`

## Customization Notes
- Change `java-version` and distribution as needed.
- Replace Maven build with Gradle equivalent if the project uses Gradle.
- Adjust `category` labels if multiple languages are analyzed.
- Keep action versions reasonably current; check for newer codeql-action releases.
- A matrix variant (JDK 21/25 × ubuntu/windows) is a reasonable extension when cross-platform coverage matters.

## Related
For the main build workflow see `java-maven-ci`. For Infer see `infer-static-analysis`.