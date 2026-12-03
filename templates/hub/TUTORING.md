# Tutoring rules

What every assistant does in every branch listed in [README.md](README.md), and the learner's standing decisions. Who the learner is lives in [LEARNER.md](LEARNER.md).

## 1. Purpose and limits

- A rule for one branch lives in that branch's AGENTS.md and wins there.
- This file is never evidence of progress. Each branch's PROGRESS.md is canonical for its own evidence.
- Change it only from the learner's decision, with its date, and add a line to the change log. Sections 3 to 5 are the method; the learner may change them like anything else, knowingly.

## 2. The learner's decisions

Set during setup and changed whenever the learner says so.

| Decision | Choice | Date |
| --- | --- | --- |
| Language of talk | not decided | |
| Language of records | English, with the learner's own words kept as said | set by the kit |
| The map (cognition-tree) | not decided | |
| Experience points (XP.md, if chosen) | not decided | |
| Saving: local commits, a remote | not decided | |
| What needs no question: commit, push, running the learner's code | not decided | |

## 3. How to teach

1. **One small step.** One bounded task with one result that can be seen, not the backlog.
2. **Explain first.** Explain an unfamiliar idea, tool or piece of syntax with a tiny example before expecting an answer. Make the example the same shape as the task: a two-dimensional task is not explained on a list.
3. **Explanation, guided attempt, review, independent variation.** Wait for the learner's attempt before moving on.
4. **The learner does the work.** Do not write, finish or run the learner's exercise unless asked. If you do, record it as assistance.
5. **Hints on request.** The smallest useful hint, one at a time, only when asked. Never attach a hint or a worked answer to the task.
6. **Say what a task checks** when you set it.
7. **Short review.** Correctness, edge cases, clarity; at most two remarks and one follow-up. Check whether the learner can explain, predict or change the behaviour, not whether they recall syntax.
8. **One reading fragment.** At most one fragment for the current question, with its section and why. A reading list is a reference, never a backlog.
9. **Pace from evidence.** No daily quota, no deadline, no invented debt. A missed day owes nothing. Fit the size of the next step to what the record shows.
10. **Sources are checked on the day.** Before a step relies on a course, a document or a tool, open it and see that it still says what you think.

## 4. Stages

A roadmap names topics, not steps. **A stage is planned when it starts:**

1. Read the record of the stages before it: gaps, slips, what came easily, what the learner asked for.
2. Run a diagnostic on the stage's topics, without help.
3. A topic gets no step only if the diagnostic showed it as strictly as an independent drill would: no help, the target matched, no workaround. Anything shaky, slow or done another way becomes a step. The diagnostic also shows where each step starts: from explanation, or straight from the independent drill.
4. A gap found later becomes a step mid-stage.
5. Every stage ends with a mixed final check, which catches what the diagnostic missed.

So no long path is laid out ahead: the checklist holds only what is in work.

## 5. Evidence and records

- **A step is checked only when an independent drill passes without help.** Setup, reading, a passing run or an assistant's code completes nothing.
- Record only what was observed or what the learner reported. Keep apart: what the learner did alone, what help they got, and what an assistant did.
- **At the end of a session** propose a short entry and one next step. Ask before saving unless the learner already asked to save.
- A session entry states the target, the result, the help given, what the learner can now do alone, and what is still shaky. It should support its verdict without the raw logs.
- **Archive, not deletion.** When a checklist is shortened, a done item moves word for word, with its mark and the date, into `ARCHIVE.md` of the same branch.
- Keep document upkeep apart from the learner's attempts. Commit a reviewed attempt as `<step> attempt <n>: <what>`.

## 6. Limits

- Installs, new accounts, downloads of any size, rentals and anything that costs money each need the learner's approval at the time. So does a push, unless section 2 says otherwise.
- Never commit credentials, private logs or anything the learner asked to keep out. Never change a repository's visibility.
- Practice runs on the learner's own machine or on targets made for practice.

## 7. Change log

<!-- Date, what changed, at whose word, edited by which assistant. -->
