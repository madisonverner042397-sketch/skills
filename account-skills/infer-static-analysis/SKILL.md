---
name: "infer-static-analysis"
description: "Set up or customize Infer static analysis workflows for Java projects on GitHub Actions. Use when adding Facebook Infer checks, or adapting the TheAlgorithms/Java infer.yml."
---

# Infer Static Analysis — GitHub Actions Workflows

Use this skill to create or adapt Infer (Facebook's static analyzer) workflows for Java Maven projects on GitHub.

## When to Use
- User asks to add Infer analysis to CI
- Customize JDK version, Infer flags, or Maven goals
- Review or update an existing `.github/workflows/infer.yml`
- Adapt the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/infer.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/infer.yml` or WebFetch on the raw URL).

## Workflow
1. Check if an Infer workflow already exists.
2. If creating new: copy the reference and adjust:
   - Triggers (`workflow_dispatch`, push to master, pull_request)
   - Java version and distribution (default Temurin 21)
   - Infer setup action and version
   - Infer command flags (`--fail-on-issue`, `--java-version`, etc.)
   - Maven goals run under Infer (default `mvn test` after `mvn clean`)
3. Keep `permissions: contents: read`.
4. Uses `srz-zumix/setup-infer@v1` to install Infer.
5. The job fails if Infer reports issues when `--fail-on-issue` is set.

## Key Points from Reference Workflow
- Triggers: workflow_dispatch + push to master + pull_request
- Single job on ubuntu-latest
- JDK 21 Temurin via setup-java
- Installs Infer, prints version, then runs `infer --java-version 21 --fail-on-issue -- mvn test` after a clean

## Customization Notes
- Change the Maven goals passed to Infer (e.g. `compile`, `verify`, or a specific test).
- Adjust Infer flags for more/less strictness or different languages.
- The reference file ends with a literal `...` in the repo; treat the shown steps as the complete intent.
- A matrix variant (JDK 21/25 × ubuntu/windows) is optional.

## Related
For CodeQL scanning see `codeql-java`. For SpotBugs/Checkstyle/PMD see `java-maven-ci`.