---
name: "lxml-xxe-hardening"
description: "Audit and fix XML external entity (XXE) exposure in Python projects using lxml: check installed version against 6.1.3, upgrade, harden parser settings (resolve_entities, no_network, iterparse), and verify. Use when lxml, XXE, resolve_entities, or untrusted XML parsing comes up."
---

# lxml XXE Hardening

Use this skill to find and close external-entity (XXE) exposure in a Python codebase that parses XML with `lxml`.

## Background (why this matters)

Two fixes in 2026 changed what "safe by default" means for lxml:

| Version | Date | Fix |
|---|---|---|
| 5.0.0 | 2023-12-29 | Default `resolve_entities` changed from `True` to `'internal'` so external entities are no longer expanded (LP#1742885). |
| 6.1.0 | 2026-04-17 | `iterparse()` and `ETCompatXMLParser` were still defaulting to `resolve_entities=True`; now `'internal'`. CVE-2026-41066 (LP#2146291). |
| 6.1.3 | 2026-09-02 | Even with `resolve_entities='internal'`, external **parameter** entities were still parsed. Fixed (LP#2165901). |

Bottom line: anything below **6.1.3** can still reach out to external resources when parsing untrusted XML, even when the code looks correctly configured. Below 6.1.0 the common `iterparse()` path is fully exposed. Below 5.0.0 everything is.

Release page: https://github.com/lxml/lxml/releases/tag/lxml-6.1.3-1 · Changelog: https://lxml.de/6.1/changes-6.1.3.html

## When to Use
- User asks whether their project is affected by an lxml XXE issue or CVE-2026-41066
- User parses XML from untrusted sources (uploads, APIs, feeds, SAML/SOAP, Office/SVG files) with lxml
- A dependency scanner flags lxml
- User asks how to configure `XMLParser` safely

## Clarify Before Acting
Ask only if unclear (one batch, max 3 questions):
- Which environments/lockfiles matter (requirements.txt, poetry.lock, uv.lock, Pipfile.lock, conda env, Docker base image)?
- Is any XML input untrusted? (If all XML is generated in-house, this is a routine upgrade, not an incident.)
- Is there a reason an upgrade is blocked (pinned transitive dep, old Python)?

Default: treat all parsed XML as untrusted and aim for lxml >= 6.1.3.

## Workflow

### 1. Find the installed and pinned versions
```bash
python -c "import lxml; print(lxml.__version__)"
pip show lxml 2>/dev/null | grep -i ^version
grep -rniE 'lxml' requirements*.txt pyproject.toml setup.py setup.cfg Pipfile poetry.lock uv.lock 2>/dev/null
```
Also check anything that vendors lxml transitively (e.g. `pip show` the suspects, or `pipdeptree -r -p lxml` if installed). Record every version found.

### 2. Find the parsing sites
```bash
grep -rnE 'from lxml|import lxml' --include='*.py' .
grep -rnE 'etree\.(parse|fromstring|XML|iterparse|XMLParser|ETCompatXMLParser|XMLPullParser)|objectify\.|lxml\.html' --include='*.py' .
grep -rnE 'resolve_entities|no_network|load_dtd|dtd_validation|huge_tree' --include='*.py' .
```
For each site note: parser class, whether a custom `XMLParser` is passed, and whether the input can be attacker-controlled.

### 3. Classify
- **Version < 6.1.3** and any untrusted input → vulnerable; upgrade is required (steps 4–5).
- **Version >= 6.1.3** and explicit `resolve_entities=True` anywhere → vulnerable by configuration; fix the parser (step 5).
- **Version >= 6.1.3** with defaults or `'internal'`/`False` → OK; still apply step 5 for defense in depth.

### 4. Upgrade
- Bump the pin to `lxml>=6.1.3` in every manifest found in step 1 and regenerate the lockfile with the project's tool (`pip-compile`, `poetry lock`, `uv lock`, etc.).
- Prebuilt wheels exist for current CPython versions on Linux/macOS/Windows; if the install falls back to a source build it needs libxml2/libxslt headers.
- Rebuild any Docker images; check base images that preinstall lxml (some distro packages lag).
- If an upgrade is truly blocked, do not rely on configuration alone on < 6.1.3 — switch the untrusted path to `defusedxml` (`defusedxml.lxml` is deprecated; prefer `defusedxml.ElementTree` or pre-validate the bytes to reject any `<!DOCTYPE` / `<!ENTITY`).

### 5. Harden the parser
Use one explicit parser for all untrusted input rather than relying on defaults:
```python
from lxml import etree

SAFE_PARSER = etree.XMLParser(
    resolve_entities=False,  # stricter than 'internal'; no entity expansion at all
    no_network=True,         # default, but say it
    load_dtd=False,
    dtd_validation=False,
    huge_tree=False,         # keep default limits (billion-laughs protection)
)

tree = etree.fromstring(data, parser=SAFE_PARSER)
```
- For `iterparse`, pass the same options directly: `etree.iterparse(f, resolve_entities=False, no_network=True, load_dtd=False)`.
- Remove any `resolve_entities=True` on untrusted paths. If internal entities are needed (rare), use `'internal'` on >= 6.1.3 only.
- Where the format forbids DTDs anyway (most APIs), reject input containing `<!DOCTYPE` before parsing.
- `lxml.html` parsers do not resolve entities, but check that HTML input isn't later fed to an XML parser.

### 6. Verify
- `python -c "import lxml; print(lxml.__version__)"` prints `6.1.3` or higher in every environment.
- Test with a probe document and confirm no entity is expanded and no network/file access occurs:
```python
probe = b'''<?xml version="1.0"?>
<!DOCTYPE r [ <!ENTITY % p SYSTEM "http://127.0.0.1:9/x"> %p; <!ENTITY e SYSTEM "file:///etc/hostname"> ]>
<r>&e;</r>'''
```
  Parse it with the project's parser; expect either a parse error or an element whose text is empty/`None`, never file contents. Run it against `iterparse` too.
- Re-run the grep from step 2 and confirm no `resolve_entities=True` remains on untrusted paths.
- Re-run the dependency scanner that raised the flag, if any.

## Report back
State: versions found, sites touched, what was upgraded, what was changed in parser config, and the probe result. Keep it to a short list the user can paste into a ticket.