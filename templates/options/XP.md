# Experience

An option. With it, every step in a branch is a mob, and beating it drops experience (XP). Steps differ in difficulty by far more than a count of steps shows: one is a few minutes, another takes hours. XP is a measure of the step, never evidence of progress; evidence stays in each branch's PROGRESS.md.

Without this file a step carries no tag and the map counts every step as 10 XP.

## Rules

- **Set at design.** The tutor gives a step its XP when the step is written: at the start of a stage, after the diagnostic, or mid-stage for a gap found later. The tier comes from what the step asks the learner to understand, not from how long it should take.
- **The fight never changes XP.** Attempts, slips, hints and waiting are how the fight went, not what the mob is: eleven attempts and one attempt drop the same XP.
- **A changed mob does.** If the step itself turns out to need ideas its design did not see, the tutor moves it by whole tiers and writes why in the session record, such as `XP 100 → 300: also ordering and replay, not in the design`. Only while the step is open; once checked, its XP is final.
- **Hard for this learner is not stronger.** A step that is simply heavy for the learner keeps its XP. If that happens again and again for one kind of step, it is an observation about the learner, for LEARNER.md.
- **Split, not multiplied.** A step that is split is replaced by its parts, which share its XP.
- **Not a quota.** No target, rate or debt in XP, as with steps.
- **A failed review takes it back.** XP counts the steps that are checked now. A step reopened after a failed review is unchecked, and its XP returns when it is done again.

## Tiers

| Mob | XP | What it asks |
| --- | --- | --- |
| Small | 10 | A move: one command or trick, recalled and applied; minutes |
| Common | 30 | A rule applied to new cases, or a few moves at once; about an hour |
| Strong | 100 | A new model the learner did not have, several ideas that must work together; hours |
| Boss | 300 | A system with no single right answer, or a long independent run; a day or more |

The kind of knowledge (move, rule, model, system) sets the tier; the number of new ideas at once decides a step on the edge. Times are a sense of scale for focused work. A stage's mixed final check is usually one tier above the steps it mixes.

## Mobs in passing

A fight sometimes shows a skill that is not the mob's own. If the learner showed it alone, by the bar of an independent drill, it is recorded as a done step with its own XP, with the date and a link to the session that showed it. A slip fixed with a hint is a gap, not a drop.

## Format

A tag `{N XP}` in the checklist item:

```markdown
- [ ] K01 — One-block addition {100 XP}
```

cognition-tree reads the tag, draws a bigger mob as a bigger node and shows the learner's level in the core of the tree: level L takes 50·L² XP in all, so level 2 is 200 and level 4 is 800. Planning new steps never lowers a level.
