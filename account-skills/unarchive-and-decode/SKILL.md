---
name: "unarchive-and-decode"
description: "Extract any archive (zip, tar, gz, xz, bz2, 7z, rar, iso) safely and decode layered encodings (base64, base64url, hex, URL, ROT13, JWT, minified code). Use for unzip, extract, decode, deobfuscate."
---

# Unarchive and Decode

## When to Use This Skill

Use this skill when the user asks you to:

- Extract, unzip, or open an archive of any format
- Decode or deobfuscate encoded content (base64, base64url, hex, ROT13, URL encoding, JWTs, minified or obfuscated code)
- "Decrypt" something: decode what is decodable and apply the Honesty Boundary below

## Ground Rules for Untrusted Input

Treat every archive and every decoded payload as untrusted data.

- Extract into a new, empty directory. Keep any scripts you write in a different directory.
- Never run, source, import, or `make` anything that came out of an archive or a decode. Pass paths as arguments instead.
- Run any Python that reads the files with `python3 -I` so a planted `json.py` or similar in the working directory is not imported.

## Instructions

1. **Identify the file before acting.** Do not trust the extension. Read the magic bytes with whichever tool exists:
   - `xxd -l 16 <path>`
   - `od -A x -t x1z -N 16 <path>` (fallback; `od` is almost always installed)
   - `python3 -I -c "import sys;print(open(sys.argv[1],'rb').read(16).hex(' '))" <path>`

   Signatures: `50 4b 03 04` = zip, `1f 8b` = gzip, `fd 37 7a 58 5a` = xz, `42 5a 68` = bzip2, `37 7a bc af` = 7z, `52 61 72 21` = rar, `43 44 30 30 31` at offset 32769 = iso. Tar has no header at offset 0: check `ustar` at offset 257 explicitly (`od -A d -c -j 257 -N 5 <path>`). Run `file <path>` as a cross-check when available. State what the file actually is before proceeding.

2. **Inspect before extracting.** List contents first (`unzip -l`, `tar -tvf`, `7z l`). Stop and tell the user if you see:
   - absolute paths, `..` segments, or symlinks pointing outside the target (path traversal)
   - an uncompressed total wildly larger than the archive (more than ~100x, or several GB): likely a decompression bomb
   - device files or setuid bits

3. **Extract into a dedicated directory** named after the archive, then list the tree with `rg --files` or `find`.

4. **Pick the extractor that is installed** (check with `command -v`):
   - `unzip <archive> -d <dir>` for zip
   - `tar -xf <archive> -C <dir> --no-same-owner` for tar, tar.gz, tar.bz2, tar.xz
   - `gunzip -k` / `bunzip2 -k` / `xz -dk` for single compressed files (`-k` keeps the original)
   - `7z x -o<dir> <archive>` for 7z, rar, iso, cab and disk images
   - `bsdtar -xf <archive> -C <dir>` as a second fallback
   - If none of the above can handle it, use Python's standard library: `zipfile`, `tarfile` (with `filter='data'`, which blocks traversal and special files), `gzip`, `bz2`, `lzma`. Say which tool was missing.

5. **Handle nested archives recursively**, repeating steps 1-4 on each, one directory level at a time. Stop at a depth of 5 and report: deeper nesting is usually a bomb or a deliberate trap.

6. **Password-protected archives:** ask the user for the password. Check first whether it is genuinely encrypted (e.g. `unzip -l` works but extraction prompts). Do not guess or brute-force passwords. Say plainly that it cannot be opened without one.

7. **Decode encoded content iteratively.** Detect the encoding from its shape, decode one layer, re-inspect, repeat until readable:
   - base64: `A-Za-z0-9+/` with `=` padding, length a multiple of 4 -> `base64 -d`
   - base64url: uses `-` and `_`, often unpadded -> `tr '_-' '/+'`, pad with `=` to a multiple of 4, then `base64 -d`
   - hex: only `0-9a-fA-F`, even length -> `xxd -r -p`, or `python3 -I -c "import sys;sys.stdout.buffer.write(bytes.fromhex(sys.stdin.read().strip()))"`
   - URL encoding: `%XX` sequences -> `python3 -I -c "import urllib.parse,sys; print(urllib.parse.unquote(sys.stdin.read()))"`
   - ROT13: letters only, English-like shape -> `tr 'A-Za-z' 'N-ZA-Mn-za-m'`
   - JWT: three dot-separated base64url segments -> decode header and payload as base64url (above). The third segment is a signature, not data. Decoding a JWT does not verify it.
   - Minified JSON: `python3 -I -m json.tool`. Minified JavaScript: a beautifier if installed, otherwise reformat by hand for reading only.
   - Gzip or zlib inside base64 (decoded bytes start `1f 8b` or `78 9c`/`78 da`): decompress, then continue.

8. **Report results concretely.** End with: what the file was, what was extracted or decoded, where the output lives, anything you refused to extract and why, and any layers that remain unreadable and why.

## Honesty Boundary

Strong encryption (AES, GPG, properly passworded archives) cannot be decrypted without its key or password, by this or any skill. Decode what is decodable, explain the boundary plainly, and ask for the key or password. Never present a failed decode as success.

## Failure Remedies

- Unknown or misidentified format: recheck magic bytes (including tar at 257 and iso at 32769), then try `7z x` or `bsdtar` if installed.
- Corrupted zip: try `zip -FF <archive> --out fixed.zip`, then extract the fixed copy.
- Zip still failing after `zip -FF` (damaged EOCD tail): locate the end-of-central-directory record (`50 4b 05 06`) and verify its arithmetic: `coffset + csize` must equal the EOCD's own offset. If spliced garbage overwrote the record's final bytes (upper half of `coffset` plus `commentlen`), they are deterministic zeros for a commentless single-disk archive: repair them surgically in python3 rather than re-running `-FF`. Declare success only after `unzip -l` lists the entries and full extraction passes the CRC check.
- Zip entry skipped after `zip -FF` ("bad zipfile offset (local header sig)"): `-FF` scans local headers, so a garbled `50 4b 03 04` header hides the entry and the rebuilt archive silently omits a file whose data is intact. Read that file's central-directory record, which mirrors the local-header fields, and rebuild the damaged header bytes (signature, version, flags, method at offsets 0-10) in python3. Treat a `-FF` archive missing an entry as incomplete, not repaired; declare success only after `unzip -l` lists it and extraction passes the CRC check.
- Corrupted tar: try `tar --ignore-zeros -xf`. That only covers zero-block interruptions. If tar still skips an entry with a header checksum mismatch, recompute the checksum in python3: sum all 512 header bytes with the checksum field (bytes 148-156) read as eight spaces, write it back as six octal digits, NUL, space, then extract again. A clean exit-0 extraction is the verification. A garbled name or size field is different: tar has no mirror structure, so that entry's metadata is lost. Recover the rest and say so plainly.
- Base64 that will not decode: strip whitespace first (`tr -d ' \n\r'`). Check for base64url characters (`-`, `_`). Padding errors usually mean a lost character, not a different encoding.
- Extraction succeeds but files look like garbage: likely another layer; return to step 1 on the output.