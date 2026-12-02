# Roadmap

> **An example, not a plan.** Another learner's roadmap. Shown for its form: topics, never steps, and one final check set ahead.

A map of topics, not a list of steps. A stage is planned only when it starts: its diagnostic
shows what the learner already does, and only the gaps become steps in the stage folder. So
cognition-tree shows what is in work, not a long path laid out ahead (the learner's choice of
2026-11-05). Only the final check 2a is set in advance, since `learn-net` waits on it.

## 1 · Shell: move, read, find, combine and control (topics)

| Step | What | Commands |
| --- | --- | --- |
| 1a | Where you are and what is here | `pwd`, `ls -la`, `cd`, absolute and relative paths, `~`, `..` |
| 1b | Create, copy, move and delete | `mkdir -p`, `touch`, `cp -r`, `mv`, `rm -r` |
| 1c | Read a file, or its start or end | `cat`, `less`, `head`, `tail`, `tail -f` |
| 1d | Names by pattern, and quoting | `*`, `?`, `{a,b}`, `'...'` and `"..."`, names with spaces or a leading `-` |
| 1e | Find files | `find` by name, type, size and time |
| 1f | Search text | `grep -rn`, `-i`, `-v`, `-l`, `-E` |
| 1g | Pipes and redirection | `\|`, `>`, `>>`, `2>`, `2>&1`, `/dev/null` |
| 1h | Count, sort and cut | `wc -l`, `sort`, `sort -n`, `uniq -c`, `cut`, `tr` |
| 1i | Permissions and running a script | `ls -l` read in full, `chmod`, `chmod +x`, `./script` |
| 1j | Processes and jobs | `ps`, `top`, `kill`, `&`, `Ctrl-z`, `jobs`, `fg`, `bg` |
| 1k | Variables, exit codes and chains | `VAR=`, `export`, `PATH`, `which`, `$?`, `&&`, `\|\|` |
| 1l | Remote shell | `ssh` with a password and with a key, `ssh-keygen`, `scp` |
| 1m | A session that outlives the connection | `tmux new -s`, detach, `tmux ls`, `tmux attach -t`, `kill-session`; panes and scrollback |

## 2 · Final check

| Step | What |
| --- | --- |
| 2a | OverTheWire Bandit, levels 0 to 12, without walkthroughs; the agent may give hints on request, recorded per level |

Passing 2a opens `learn-net` in learning-hub: networks by hand with `curl`, `nc`, `dig`,
`ss`, `tcpdump` and `nmap`, against the learner's own machine or a local lab.

## Reading

- William Shotts, [The Linux Command Line](https://linuxcommand.org/tlcl.php), free: a
  chapter is named in a lesson when it fits, never as a backlog.
- `man` and `--help` of each command, read in the drill itself.
