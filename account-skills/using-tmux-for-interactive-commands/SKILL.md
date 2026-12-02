---
name: "using-tmux-for-interactive-commands"
description: "Use when a command needs a live terminal (vim, nano, REPLs, git add -p, full-screen TUIs, prompts that wait for typing): drive it through a detached tmux session."
---

# Using tmux for Interactive Commands

## Overview

Interactive tools (editors, REPLs, `git add -p`, installers that prompt, full-screen TUIs) hang under a plain Bash call because they need a real terminal. A detached tmux session gives them one; you type with `send-keys` and read the screen with `capture-pane`.

## First: do you need tmux at all?

Prefer a non-interactive route when one exists — it's faster and can't hang:

| Want | Non-interactive way |
|------|---------------------|
| `git rebase -i` | `GIT_SEQUENCE_EDITOR="sed -i '2,\$s/^pick/squash/'" GIT_EDITOR=true git rebase -i <base>` |
| Commit message editor | `git commit -m` / `GIT_EDITOR=true` |
| Edit a file | Edit/Write tools, or `sed`/`python` |
| Prompt asks yes/no | `yes \| cmd`, `cmd -y`, `--non-interactive`, `DEBIAN_FRONTEND=noninteractive` |
| Run Python snippets | `python3 - <<'EOF' ... EOF` |

Use tmux when the tool truly needs a terminal: REPL state across steps, `git add -p` hunk choices, TUIs, prompts with no flag to skip them.

## Helpers (define once per Bash call)

There's no wrapper script to install — paste these at the top of the Bash command (shell functions don't persist between calls):

```bash
tstart(){ local s=$1; shift; tmux kill-session -t "$s" 2>/dev/null; tmux new-session -d -s "$s" -x 200 -y 50 "$@"; }
twait(){ local s=$1 pat=$2 t=${3:-10}; for i in $(seq $((t*10))); do tmux capture-pane -t "$s" -p | grep -q -- "$pat" && return 0; sleep 0.1; done; echo "timeout waiting for: $pat" >&2; tmux capture-pane -t "$s" -p >&2; return 1; }
ttype(){ tmux send-keys -t "$1" -l -- "$2"; }          # literal text
tkey(){ local s=$1; shift; tmux send-keys -t "$s" "$@"; } # key names: Enter Escape C-c Up ...
tshow(){ tmux capture-pane -t "$1" -p | sed -e :a -e '/^\n*$/{$d;N;ba' -e '}'; }
tstop(){ tmux kill-session -t "$1" 2>/dev/null; }
```

- `tstart` uses a fixed 200×50 size so captures don't wrap unpredictably, and replaces any stale session of the same name.
- `twait` polls for text on screen instead of guessing a `sleep`; on timeout it prints the screen so you can see what happened.
- `ttype` sends text **literally** (`-l`), so a word like `Enter` or `Escape` inside your text is typed, not pressed. Use `tkey` for real key presses.

## Workflow

1. `tstart name command args...` (add `-c /path` before the command via `tmux new-session` if you need a working dir, or `cd` first)
2. `twait name '<prompt text>'` — wait for the tool to be ready
3. `ttype` text, `tkey name Enter`
4. `twait` for the expected result, then `tshow` to read it
5. Repeat 3–4
6. `tstop name` — always, in the same Bash call

**Sessions don't outlive your reply.** Background processes are stopped a few minutes after a turn ends, so finish the interaction and `tstop` within the turn; never leave a session for "next time".

## Patterns (tested)

### Python REPL
```bash
tstart py python3 -q -i
twait py '>>>'
ttype py 'import math; print(math.pi)'; tkey py Enter
twait py '3.14159'
tshow py | tail -3
tstop py
```

### Vim edit
```bash
tstart v vim -u NONE /tmp/f.txt      # -u NONE: no user config, predictable
sleep 0.5
tkey v i; ttype v 'Hello world'; tkey v Escape
ttype v ':wq'; tkey v Enter
sleep 0.5; cat /tmp/f.txt; tstop v
```

### git add -p
```bash
tstart ap bash -c 'cd /repo && git add -p'
twait ap 'Stage this hunk'
tshow ap                 # read the hunk before deciding
ttype ap 'y'; tkey ap Enter
# ...repeat per hunk, then:
twait ap '\$' 5 || true; tstop ap
```

## Special keys (for `tkey`)

`Enter` `Escape` `Tab` `Space` `BSpace` `C-c` `C-d` `C-x` `Up` `Down` `Left` `Right` `Home` `End` `PageUp` `PageDown`

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Capturing right after start → blank screen | `twait` for the prompt |
| Text typed but not run | Send `Enter` as a separate key |
| `'text\n'` | Use the `Enter` key name |
| Typing a word like `Escape` gets pressed as a key | Use `ttype` (literal `-l`) for text |
| Typing words in vim normal mode (e.g. `squash`) runs commands | Enter insert mode first, or avoid vim with a non-interactive route |
| Session left running | `tstop` in the same call; check `tmux ls` |
| Long output scrolled off screen | `tmux capture-pane -t s -p -S -2000` for scrollback, or redirect the tool's output to a file |

## Before reporting success

Confirm the effect, not just the keystrokes: read the edited file, `git log`/`git diff --cached`, or the REPL output from `tshow`.

---
Adapted from Superpowers Lab by Jesse Vincent (MIT License),
https://github.com/obra/superpowers-lab
Copyright (c) 2025 Jesse Vincent. The above copyright notice and this permission notice
shall be included in all copies or substantial portions of the Software.