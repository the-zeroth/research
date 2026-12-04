# What our working groups are for

[中文](principles.zh.md) · [All working-group notes](README.md) · [Method](method.md) · [Lessons](lessons.md)

Decided by the founder on 30 November 2026, for every working group from now on, the ones already shipped included.

## The goal

A working group is built for **every user of The One**, not for the company that builds it. Its target is
**general capability in one domain**: the work any user might bring in that domain (analysing their data,
researching a question, answering their customers, changing their code, running their services), done well on
their own material. A group that is tuned to the company's own questions, habits or context is tuned to one user.

## The main yardstick is the domain's public benchmark

When a mature public benchmark measures a group's domain, it is the group's main yardstick, for four reasons:

1. It measures general capability: tasks written by people who know the domain, on material that is not ours.
2. Scores published by others make ours comparable: with other agents on the same model, and with the best agents
   on any model, which shows the ceiling.
3. It is not shaped by our habits, so a lever cannot quietly fit the list it is measured on.
4. Its size lets a held-out part be large enough to read.

How we use one:

- **Split by a fixed seed** into a tuning part, whose trials we read, and a held-out part, which runs only at a
  version's baseline and final check and is read as sums only, never which task failed or why. No change is ever
  aimed at a held-out task. The same rules as our own lists ([method](method.md)).
- **Score the official way when it is deterministic.** When the official score needs a model (a judge, a simulated
  user), we run a deterministic check where one is possible, and the official judge as well when we compare with
  the public board, naming the judge model in every report.
- **Obey the benchmark's data rules.** Several benchmarks ask that their questions, answers and documents never
  appear as plain text online (a canary string). Their decrypted data stays in scripts and local files: never in a
  log, a report, a commit, a message or a public place. Reports carry task ids and counts only.
- **Report what the board reports** (accuracy, or the benchmark's own score) beside cost and time per task, so a
  gain bought with three times the spend is seen as such.
- **Respect what the benchmark is.** We never submit to a leaderboard without the founder's word, and never train
  or tune on a held-out part.

## Our own tasks fill the gaps

No public set measures some of what users need from a group: working on a large product's own repository, outward
steps that must leave a receipt and a way to undo them, a person's standing rules, a request written the way a
person writes it. Our own task lists measure those. They are written as requests **any user might make**, never with
the company's private context, and they are split and read the same way. Where a public benchmark exists, our list
is its complement, not its replacement.

The groups measured so far on our own lists keep them as gap sets. Software development already has a public
yardstick (Terminal-Bench 4.1); the others get one where a fitting benchmark exists ([benchmarks](benchmarks.md)).

## What counts as better

- A version is better when it beats the previous one on the benchmark's held-out part and loses no guard task beyond
  chance, measured beside a control that runs at the same time on the same tasks. A tie is not an improvement.
- A lever is screened before it is run by what our experiments taught us ([lessons](lessons.md)): does it push
  every task one way, and if so, what runtime signal separates the tasks that need it?
- The model is fixed while we tune a group (GPT-6.2 Sol at the time of writing), and the comparison that matters is
  with the board's rows on the same model.

## What ships

Decided by the founder on 3 December 2026. Only a group that has passed its task list or its domain's public
benchmark ships to users; the groups no measurement backed left the product for the archive that day: the research
group, the video, film, 3D-scene and script studios, the product evaluation lab, and the old general assistant (one
agent that was never measured). The software development group, the default team every measurement here ran
against, became the general group: work that names no team goes to it, and so does ordinary work the main
assistant does not do itself. A specialised group must also beat the general group it would take work from: on
BrowseComp-Plus's tuning part the research group scored 67 against the general group's 73, while the data analysis
group beat it on DA-Code's held-out part. An archived group comes back only when a version of it beats the general
group on its domain's benchmark. For the groups product features were built on, the founder decided the same day:
the self-improvement lab stays as part of the base every Space has; the image studio's know-how moves into the
image-generation Plugin and the studio leaves for the archive; the three shop groups stayed until a comparison showed,
on 4 December, that the general group with the company skill does their work as well, at 1.07 times the cost per
task (A14), and then left for the archive.

## When the benchmark and real use disagree

When a group's users need something its benchmark does not measure, we add a gap task; we do not bend the benchmark
or read it selectively. When the benchmark rewards something users would not want (an answer format, a shortcut the
environment allows), the group does not learn it: we report the score as it is and say why.
