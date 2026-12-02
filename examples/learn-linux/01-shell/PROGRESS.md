# Shell

> **An example, not a plan.** Another learner's stage, planned from their own diagnostic. Shown for the checklist format that cognition-tree reads; `s11`, `s13` and the like are that learner's session entries.

Stage 1: move, read, find, combine and control in the shell. Planned on 2026-11-14 from the
gaps of the eight-part diagnostic (s1 to s8); topics the diagnostic showed as an independent
drill would (none in full) get no step. One idea per step. A step is checked when an
independent drill passes without help; the drill that showed it follows the name. Steps
start from explanation, except 1a and 1b, which start from the independent drill. Sessions
are in [SESSIONS.md](SESSIONS.md), with an index of the entries for each step.

## Atomic checklist

### Move, read and name files

- [x] 1a — `cd` and the absolute path of another directory (`cd`, `pwd`, `..`, `ls -a`); s11, by the owner's decision
- [x] 1n — Compare a result with a target: `diff` of two files, `diff -r` of two trees, reading `<`, `>`, `Only in` and an empty output (gap found in s11); s13
- [x] 1b — `cp -r` of a directory and `rm` of chosen files; s14
- [x] 1c — Start, end and a growing file: `head`, `tail`, `tail -f`, `less`; s19, s21, s22
- [ ] 1d1 — Patterns: `*`, `?`, `{a,b}`, `{1..5}`, and deleting by a pattern {30 XP}
- [ ] 1d2 — Names with a leading `-` or a space, in the shell (`--`, `./`, `\ `, quotes)

### Find and search

- [ ] 1e — `find` by name, type, size and time {30 XP}
- [ ] 1f — `grep` `-n`, `-i`, `-v`, `-l`, `-w`, `-E` with `|`, and `.` in a pattern {30 XP}

### Combine

- [ ] 1g — Streams: `>`, `>>`, `2>`, `2>&1`, `/dev/null` {30 XP}
- [ ] 1h1 — `sort`, `sort -n`, `uniq -c`, `cut`, `tr`, `wc -l` {30 XP}
- [ ] 1h2 — A pipeline of several tools that builds a result file {30 XP}

### Control

- [ ] 1i — Permissions: the three `rwx` triads, octal digits, `chmod u+x` {30 XP}
- [ ] 1j1 — Find a process among all: `ps` for every process, `pgrep`, `top` by CPU
- [ ] 1j2 — End a process: `kill` with a PID, and `kill -9` for one that ignores TERM
- [ ] 1j3 — Jobs: `&`, `Ctrl-z`, `jobs`, `fg`, `bg` {30 XP}
- [ ] 1k1 — Variables: set, `export`, a variable for one command, `PATH` {30 XP}
- [ ] 1k2 — Exit codes and chains: `$?`, `&&`, `||` {30 XP}

### Remote and lasting sessions

- [ ] 1l1 — Key login: `ssh-keygen -f`, install the public key, `ssh -i` {30 XP}
- [ ] 1l2 — `scp` both ways
- [ ] 1m1 — tmux sessions: `new -s`, detach, `attach -t`, `kill-session` {30 XP}
- [ ] 1m2 — tmux panes and scrollback: split, copy mode, `capture-pane`

### Final check

- [ ] 1z — Mixed final check of stage 1 {100 XP}
