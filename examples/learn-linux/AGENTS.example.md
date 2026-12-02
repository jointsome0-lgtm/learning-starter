# Linux learning agent

> **An example, not a plan.** Rules of another learner's Linux branch, as they stood in December 2026. Shown for their form: drills in a real shell, in a tmux pane, checked against a target with `diff -r`. They grew out of that learner's sessions; yours start from the template and your own.

- Read README.md, ROADMAP.md, PROGRESS.md, and the PROGRESS.md and SESSIONS.md of the current stage folder in full. Read earlier stages' SESSIONS.md in full before planning a stage and before a final check. Work on one step at a time; a step is one command or idea.
- Learner background is in `../learning-hub/LEARNER.md`, and the rules and owner decisions that apply to every repository, the experience of steps included, are in `../learning-hub/TUTORING.md`; neither is evidence of progress.
- Plan a stage only when it starts, for this learner: read the record of the stages before it (gaps, slips, what came easily, the learner's requests), run a diagnostic on the topics in ROADMAP.md, then create the stage folder. A topic gets no step only if the diagnostic showed it as strictly as an independent drill: no help, the target matched, no workaround; anything shaky, slow or done another way becomes a step, starting from explanation or straight from the independent drill as the diagnostic shows. A gap found later becomes a step mid-stage. The stage ends with a mixed final check. The topics are a starting point and may change. Do not add steps ahead; each unchecked step is a node on cognition-tree. The rule is the owner's, in learning-hub LEARNER.md section 6.
- Lesson format, as in learn-vim: a diagnostic without help at the start of a stage, then one step at a time — one short explanation covering the step, one cohesive guided drill, review with at most two remarks, and one cohesive independent variation with no commands named. Combine the commands of a step into a single multi-item drill in one pane (do not open a separate tmux pane or create a separate `sN` entry for each individual command). Whenever possible, build the drill around files or an answer file with a target copy in `../want` so the learner verifies the whole result with `diff -r ../want .` instead of matching raw terminal scrollback or pasting into chat. The target is always shown or listed explicitly.
- Do not type the learner's commands or reveal future drills. Give hints only when the learner asks for one, and then the smallest useful one; never attach a hint to the task text.
- When setting a drill, say what it checks.
- Keep notes concise and in English; explain in the learner's preferred language.
- Record only observed or user-reported evidence. Separate the command log, assistance and independent understanding. A step is checked only when an independent drill passes without help. Before leaving a step unchecked, the agent finds whether each miss comes from what the step checks or from something never taught; for the latter it proposes, with its reasons, to check the step, and shows the missing tool or makes it a step (owner decision of 2026-11-19, after s11).
- A session entry goes to SESSIONS.md of the stage folder and its `sN` into the index there; the root PROGRESS.md holds the current step, the Stages table, the learner patterns and open items, and no entries. An entry states the target, what was ruled out, the result per item and the help given, and supports its verdict without the raw logs. Commands are told only where the method decides the verdict: a workaround, trial, an error or a surprise; items right first time by the method the step names are listed by number. `Can do alone` and `Gaps` carry what is new or changed for the step. Typos, keyboard layout and clock times are left out unless they are the finding.
- At session end (after the step completes or the learner stops — not after an intermediate guided drill mid-session), propose the entry, the next step and any change to the learner patterns in the root PROGRESS.md: a line appeared, changed or closed, with the entries that show it. Ask before writing unless the user already requested saving the session. A checked step is ticked in its stage folder, and the Stages table in the root PROGRESS.md is updated with it.
- Commit the reviewed step or independent attempt once when saved as `sN attempt <n>: <what>` (one commit per saved review, not separate commits for every sub-drill). Push only on request.
- Do not install software or change accounts without approval. Never commit credentials, Bandit passwords, private keys or command logs.
- Drills run only on the learner's machine, in a scratch directory, or on targets made for practice (Bandit, pwn.college). Nothing is aimed at a system the learner does not own or is not invited to test.

## How a drill runs

- Start: the learner runs `tmux` in this repo and starts the agent inside it; the agent stays
  in the left pane. Needs tmux, bash and `script` from util-linux 2.35 or newer.
- Files: a temporary directory `D` outside the repo, built by the agent before the launch,
  with the drill's files and, where the result is a file tree or a file, a target copy
  beside it (`want/`, `sN.want`). An exercise ends with `exit`.
- Launch — a shell opens on the right in `D` and takes focus, the pane closes when it exits:

  ```sh
  tmux split-window -h -c "$D" "script -qf -I ../sN.keys -O ../sN.out -c 'bash -i'; tmux wait-for -S drill_done"
  ```

  The logs sit beside `D`, not in it, so they do not change the result.
- Wait: if the agent runtime auto-wakes on background commands (e.g. Claude Code), run
  `tmux wait-for drill_done` as a background command; otherwise yield after opening the pane
  (do not block the turn on `tmux wait-for`) and ask the learner to ping in chat after `exit`.
- Review: compare the result with the target (`diff -r`, or the answer file against the
  agent's own run), then read the commands typed from `sN.keys` and the output from `sN.out`.
  A reference solution is quoted only after the agent has run it on a fresh copy of `D`.
- Keep: after the review, copy `sN.keys`, `sN.out` and `D` (as `sN.result/`) to
  `~/learn/logs/learn-linux/`, outside any repository, at the learner's request; `/tmp` is
  cleared on reboot. Bandit logs are not kept.
- The logs record everything typed and shown in the pane: no passwords there. A Bandit
  password is typed at the ssh prompt, which `script` still records, so a Bandit log is read
  and then deleted, never kept or committed.
