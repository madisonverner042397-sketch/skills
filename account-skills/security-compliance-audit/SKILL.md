---
name: "security-compliance-audit"
description: "Run a practical security and compliance audit on a codebase or deployment: SAST, dependency CVEs, secret scanning, container/IaC and TLS checks, a GDPR/PCI-style control checklist, and a severity-ranked findings report. Use for security audits, vulnerability scans, compliance reviews, or incident triage."
---

# Security & Compliance Audit

Use this skill to audit a repository or deployment and produce a findings report the team can act on. It favors running real scanners over pattern-matching by hand, and it says plainly what was not checked.

## When to Use
- "Audit this repo / service for security issues"
- "Are we compliant with GDPR / PCI DSS / SOC 2 / ISO 27001?" (control-level review, not certification)
- A dependency scanner or pentest raised findings and the user wants them triaged
- Pre-release or pre-launch security review
- First-response triage of a suspected incident

## Clarify Before Acting
Ask at most 3 questions in one batch, only if the answers change the scope:
- Scope: which repo(s), services, environments? Source only, or a running deployment too?
- Data sensitivity: does it handle personal data, payment cards, health data, credentials?
- Which frameworks matter (GDPR, PCI DSS, HIPAA, SOC 2, ISO 27001), if any?

Defaults: audit the current repo, assume it handles personal data, report against OWASP Top 10 plus a general control checklist.

## Ground rules
- Read-only. Never exploit a finding, exfiltrate data, or modify production.
- Never paste a discovered secret into the report; show the file, line, and the first/last 4 characters only.
- A scanner that isn't installed is reported as "not run", not skipped silently. Don't try to install tools when the environment blocks network access; say which checks were skipped.
- Rate findings by actual exploitability in this codebase, not by the tool's default severity.

## Workflow

### 1. Inventory
Establish what you're auditing before scanning:
```bash
git log -1 --format='%H %ci'; git remote -v | head -2
ls; cat README* 2>/dev/null | head -60
find . -maxdepth 2 \( -name 'requirements*.txt' -o -name pyproject.toml -o -name package.json -o -name go.mod -o -name Cargo.toml -o -name pom.xml -o -name build.gradle -o -name Gemfile -o -name composer.json \) -not -path '*/node_modules/*'
find . -maxdepth 3 \( -name Dockerfile -o -name 'docker-compose*.y*ml' -o -name '*.tf' -o -name '*.yaml' -path '*k8s*' -o -path '*/.github/workflows/*' \) -not -path '*/node_modules/*'
```
Note languages, frameworks, entry points (HTTP handlers, CLIs, workers), data stores, and external integrations. Identify where untrusted input enters.

### 2. Static analysis (SAST)
Run what applies; record the exact command and version:
- Multi-language: `semgrep scan --config auto --json -o semgrep.json .` (falls back to `--config p/owasp-top-ten`)
- Python: `bandit -r . -f json -o bandit.json -x ./tests,./venv`
- JavaScript/TypeScript: `npx eslint . --plugin security` if configured; otherwise rely on semgrep
- Go: `gosec ./...`; Ruby: `brakeman -q -f json`; PHP: `psalm --taint-analysis`

If no scanner is available, do a targeted manual review of the highest-risk sinks instead of regex-grepping the whole tree. Look specifically at:
- SQL built with string formatting/concatenation (search for `execute(`, `.raw(`, `f"SELECT`, `+ " WHERE`)
- Command execution: `subprocess` with `shell=True`, `os.system`, `exec`, `eval`, `child_process.exec`
- Deserialization of untrusted data: `pickle.loads`, `yaml.load` without `SafeLoader`, `marshal`, Java `ObjectInputStream`, PHP `unserialize`
- XML parsing of untrusted input (see the `lxml-xxe-hardening` skill)
- Template rendering with `|safe`, `Markup`, `dangerouslySetInnerHTML`, `innerHTML`
- Path handling: user input joined into file paths without normalization
- Auth: missing authorization checks on handlers, JWT `alg: none` / unverified decode, session fixation
- Crypto: MD5/SHA1 for passwords, ECB mode, hardcoded IVs, `random` instead of `secrets`

For each candidate, trace whether attacker-controlled input actually reaches the sink before calling it a finding.

### 3. Dependencies (SCA)
- Python: `pip-audit -r requirements.txt` or `pip-audit` in the env; `osv-scanner -r .` covers most ecosystems
- Node: `npm audit --json` / `pnpm audit` / `yarn npm audit`
- Go: `govulncheck ./...`; Rust: `cargo audit`; Java: `mvn org.owasp:dependency-check-maven:check`
- GitHub: check whether Dependabot/security alerts are enabled (`gh api repos/{owner}/{repo}/vulnerability-alerts`)

Flag: known CVEs with a fix available, unpinned or floating versions in production manifests, abandoned packages, and lockfile missing or out of sync.

### 4. Secrets
- `gitleaks detect --source . --report-format json --report-path gitleaks.json` (scans history too)
- Fallback: `trufflehog filesystem . --json` or `detect-secrets scan`
- Manually check: `.env*` committed, `config/*.yml` with credentials, CI workflow files echoing secrets, Dockerfiles with `ENV` secrets or `COPY .env`

A secret in git history counts as exposed even if removed from HEAD; the remediation is rotation, not just deletion.

### 5. Infrastructure, containers, CI
- Containers/IaC: `trivy fs --scanners vuln,misconfig,secret .`; `hadolint Dockerfile`; `checkov -d .` or `tfsec .` for Terraform
- Dockerfile review: running as root, `latest` tags, unpinned base images, secrets in build args, unnecessary packages
- Kubernetes/compose: privileged containers, hostPath mounts, missing resource limits, `0.0.0.0` binds, no network policies
- CI (GitHub Actions etc.): unpinned third-party actions (`@main` instead of a SHA), `pull_request_target` with checkout of PR code, overly broad `permissions:`, secrets available to fork PRs
- TLS (if a live endpoint is in scope and the user approves probing it): `testssl.sh <host>` or `nmap --script ssl-enum-ciphers -p 443 <host>`. Flag TLS < 1.2, RC4/3DES/NULL ciphers, SHA-1 certs, certificates expiring within 30 days, missing HSTS
- HTTP headers (live endpoint): check `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`/`frame-ancestors`, cookie `Secure`/`HttpOnly`/`SameSite`

### 6. Compliance control checklist
This is a control-level gap review, not legal advice or a certification. For each item record: Evidence found / Gap / Not assessable from code.

**Data protection (GDPR-oriented)**
- Personal data inventory: can you identify which tables/fields hold personal data?
- Lawful basis and consent: consent captured explicitly, granularly, withdrawable, and recorded with timestamp
- Data minimization: fields collected but never used; logs containing PII
- Subject rights: export and delete endpoints or runbooks exist and actually cascade
- Retention: TTLs or purge jobs exist for personal data and backups
- Encryption: in transit everywhere; at rest for stores holding personal data
- Processors/transfers: third-party services receiving personal data are listed; DPAs noted if known
- Breach handling: a documented 72-hour notification path

**Payment data (PCI DSS-oriented), only if cards are handled**
- Card data never logged; PAN masked; no storage of CVV; tokenization via a PSP preferred to in-house storage
- Cardholder-data environment segmented; access logged

**General controls (SOC 2 / ISO 27001 flavored)**
- Access control: MFA on cloud/admin accounts, least-privilege IAM, no shared accounts, offboarding process
- Logging and monitoring: auth events, admin actions, and errors logged centrally with retention; alerting exists
- Change management: protected main branch, required reviews, CI checks, signed or traceable releases
- Backups: automated, encrypted, restore tested
- Vulnerability management: SCA/SAST in CI, patch SLA defined
- Incident response: a written plan with owners and severity levels

### 7. Incident triage (when the request is an active or suspected incident)
1. Classify severity from impact (data exposed, systems affected, users affected) and scope (one host vs. fleet; internal vs. public). Critical = confirmed data exfiltration or RCE on production; High = exploitable path reachable from the internet; Medium = requires auth or chained conditions; Low = defense-in-depth.
2. Preserve evidence before changing anything: copy logs, snapshot hosts, record timestamps in UTC.
3. Contain with the least disruptive effective action (rotate the credential, block the IP, disable the endpoint, isolate the host) and record what was done and when.
4. Identify who must be notified and by when (internal owners immediately; regulators/users per the frameworks above).
5. Hand off to investigation with a timeline. Don't speculate on root cause in the report; list hypotheses with evidence for each.

### 8. Report
Write `SECURITY_AUDIT_<date>.md` (or a doc if the user prefers) with:
1. **Scope and method**: what was audited, commit hash, tools and versions run, what was not run and why
2. **Summary table**: counts by severity; top 3 actions
3. **Findings**, highest severity first. Each: ID, title, severity, location (file:line or resource), evidence (trimmed snippet or tool output), why it's exploitable here, fix, references (CWE/CVE/OWASP)
4. **Compliance gaps**: the checklist with Evidence / Gap / Not assessable
5. **Positive controls observed**: brief; helps the reader calibrate
6. **Next steps**: ordered by risk reduction per effort

Severity guidance: Critical = remote unauthenticated compromise or confirmed secret exposure; High = authenticated or chained compromise, PII exposure; Medium = weakness needing specific conditions; Low = hardening; Info = observation.

## Verification
- Every finding has a location and reproducible evidence; nothing rests on a regex hit alone
- Scanner JSON outputs are kept alongside the report
- No secret values appear in the report
- Items the audit could not assess are listed explicitly rather than omitted

## Related
- `lxml-xxe-hardening` for XML parsing specifics
- `codeql-java` and `dependabot-config` for setting up continuous scanning after the audit