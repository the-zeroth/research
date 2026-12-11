# Front-end design group

[中文](frontend-design.zh.md) · [All working-group notes](README.md) · [Method](method.md)

The question: can a team of agents on a fixed model (GPT-6.2 Sol) make web pages that are both creative and finished,
at the level of sites that win Awwwards Site of the Day or of the Year? This note records what we tried from 23 November
to 11 December 2026, in order, with the negative results.

Two teams in The One build pages. `frontend_design_studio` (a director, an implementer and a reviewer) is the
specialised group. The default lead (one solution lead with helpers it can start) takes most site work when the main
assistant routes it. We measured both.

## The tasks

- **The group's list:** fifteen front-end jobs the company had already finished (pages of the product and of its
  website), five held out by a seeded draw. Program checks: the page builds and opens, nothing scrolls sideways at
  390, 1024 and 1440 pixels, text meets contrast and size floors, the facts in the brief are on the page.
- **Competition tasks**, for measurement only: js13kGames 2026; EuroSkills 2025 Web Development modules A and D,
  scored with the official marking scheme; and three briefs for fictional clients of the same kind as three 2025
  Awwwards winners: a racing driver's site (the winner: Lando Norris, by OFF+BRAND, Site of the Year), an electric
  off-road brand's launch site (Scout Motors, by Locomotive, E-commerce Site of the Year) and an interactive 3D piece
  for a courier (Messenger, by abeto, Developer Site of the Year). We never used their assets and never published
  pictures of them; they were photographed locally as the bar the judges compare with.
- **Fresh briefs**, written for this research and modelled on no winner: a sourdough bakery with a subscription, a
  ten-day dance festival, and the 1.0 launch of an open-source time-series database. A lever that helps on the
  award briefs must help here too.

## Phase 1 (23-24 Nov): the studio against the default lead

- On program checks the two teams were close (7 and 6 of 8 tasks); the studio was faster.
- In the founder's blind review of the first round, the default lead won 7 of 9 pairs. Neither came near the award
  sites: no idea of its own, nothing moving.
- On the competition tasks: the default lead scored 21.00 of 22 on EuroSkills module D, the gold medallist's mark
  (the competitors' average was 10.09); the studio scored 14.17 of 16.5 on module A (median 12.94, gold 15.66).
- Cause of the studio's gap: every studio role ran on a medium-effort model slot while the lead ran on the coding slot
  at maximum effort (on one task, 2,475 reasoning tokens against 18,055). Studio 2.1 put the director and reviewer on
  the planning slot and the implementer on the coding slot. The founder saw no change in kind in round 2.
- AI judges joined the founder: fresh Claude Opus agents, given the task text and pictures under the same blinding,
  made the same picks as the founder on 3 of 3 tasks, with scores compressed toward the middle.

## Phase 2 (24-25 Nov): visuals with code, then with generated images

- **Code alone can render award-grade visuals.** On three subjects unrelated to the briefs (a watch, a coast at dawn,
  a brand's motion loop), the default lead made hero stills and loops with code only, Blender as a Python module
  with Cycles, or OpenGL shaders on a CPU renderer, in 32 to 77 minutes; the watch rendered in Cycles was photo-grade. Live three.js versions of the same
  subjects were weaker (no reflections, plastic materials). The site tasks had never asked for such work.
- **An art director's notes help; choosing is the bottleneck.** Each round of notes lifted the pictures, and the
  leaps came only from notes that changed the direction; the team's own critique polished inside its first
  direction. Asked for three different directions, the team sketched three and picked the conventional one each time.
  One sentence from outside the team picking a direction beat two rounds of notes. So the skill shipped as: three rendered
  directions, ask the person to pick, build the pick.
- **On whole sites the picks did not show.** The judges' scores moved by about 3 points between rounds for the same
  site, more than the direction lever's effect. We calibrated: the award winner is photographed the same way and
  shown as a reference entry, and two judges a round agree within 0 to 2 points per entry.
- A rule to make the first view move raised motion in 2 of 6 builds and about 0.7 a task (noise); not shipped.
- **Image generation.** Through the image-generation Plugin (an OpenRouter route), leads generated photographic
  material whenever a connection was ready (never without one) and the judged score rose 1.25 to 1.75 a task where
  they did, still 1 to 3 points under the winners. A still can also be filmed into a short loop for the first view.
  The founder found generated images clearly better; the Plugin is published.

## Phase 3 (26-27 Nov): creativity with code only

The founder's direction on 26 November: the scenario with no image or video model comes first; our work is far from
the winners, not by a point or two; build the creative side so the results stop looking alike; GPT Sol only.

### How it is judged

Each judging folder holds the brief, pictures of every build at 1440 and 390 pixels, and a *walk*: twelve frames
taken while a script moves the mouse, holds, clicks, drags, presses keys, scrolls and waits, each captioned with the
share of the screen that changed. The award winner is walked and photographed the same way. A creativity-first
judge writes, for every entry before any score: the idea in one sentence ("the visitor [does X], because [this true
thing]") or "none"; whether the page is its category's default shape (the *template*: the name in big type beside
the subject's object, a strip of facts, then stacked sections that fade in); whether the idea would still work with
a competitor's name (the *transplant test*); the moment a visitor would describe to a friend; whether a juror who saw
thirty sites that day would remember it a week later; and whether it would win Site of the Day. Then the four
Awwwards scores (design 40%, usability 30%, creativity 20%, content 10%), 1 to 10.

The first calibration (round 11): the winners 31.6 of 40, our builds 24 to 26, no idea of their own on any reading,
every build in one composition, and generated images raising finish but not ideas.

### Levers that moved the judges

| Lever | What changed | Measured |
| --- | --- | --- |
| Separate minds | The lead starts three concept agents that cannot see its drafts or each other, one true fact of the subject each; each writes one idea the visitor performs and prototypes only its signature moment | Creativity +1.6, total +1.8 over control; ideas that belong only to the client on 12 of 12 readings (one mind asked for three ideas wrote one idea three times) |
| Prototype first | The chosen prototype is copied in as the first screen and edited, never rebuilt from a blank page | Fresh briefs: creativity +2.4, total +3.4 over control; Site of the Day on 6 of 12 readings (control 0) |
| Hand on the subject | The pointer acts on the subject itself and something visible happens the instant it moves; the subject owns the screen, the words sit small at its edges | Award briefs: creativity 7.00 against 5.49; remembered 5 of 12 against 0; judged the template on 7 of 12 readings against 12 of 12. Shipped |
| The studio with the same process | The studio's director starts the three concept agents | Creativity +1.6 and total +2.5 on the award briefs, +2.3 and +3.1 on the fresh ones |
| A juror before delivery | When the site works, a juror started without context judges it as an Awwwards jury from screenshots and a visitor's try, names the ten costliest flaws; the team fixes them, then a second juror | Total +1.13, ahead in 10 of 10 readings (sign test p 0.002); about 1.6 times the spend. Shipped |

Two of these are worth stating as findings. Separate minds fixed the sameness of *ideas*, not where the idea landed:
the built pages put the idea into a section under the template's first screen, and telling the builder "the first
screen is the idea" was obeyed only in letter (a small slider in the hero's corner). Reusing the prototype as an
artifact is what moved it onto the first screen.

### Levers that did not

Every one of these was a single change on the shipped process, two builds a brief on five briefs, judged blind
against the same control in the same round:

| Lever | Total against control | Note |
| --- | --- | --- |
| Carry the subject's object through every part of the page | about 0 | |
| Push past the first idea | +0.34, about 0 over both its rounds | higher best builds, lower worst ones |
| Render in a register code does well (draw the object as a plate or line drawing when a render reads as a toy) | +0.49 | barely moved design, the score it aimed at |
| A juror, not the builder, picks among the three prototypes | +0.43, then +0.34 in a second run | ahead in 9 of 20 readings; remembered and Site of the Day rose; not confirmed |
| A fourth concept agent joining two truths | -0.21 | no site grew from it |
| The juror sees every screen, top to bottom | -0.57 | the opening's fixes went undone |
| Later screens prototyped by separate agents | -0.30 | |
| Display words lettered in SVG | +0.05 | |
| The signature moment never finishes | -0.23 | |
| Gestures that turn the subject into another true version of itself | -0.18 | |
| Screens laid out as spreads, not components | +0.02 | |
| The first screen answers a passing pointer (with a browser check) | -0.08 | the pointer response rose from 0.6% to 14.6% of the screen; the scores did not move |
| Three of the above together | -0.58 | |
| Open-licensed fonts allowed in the brief | +0.20 | design +0.3; the "default type" complaint went from 55% of notes to 0% |
| Juror rounds until none names a flaw over half a point (up to four) | +0.01 | its builds were named for more floor defects, not fewer |
| Prototypes of about three screens, carrying two content blocks in the idea's own container | -0.02 | judged the template less often (50% against 65%); scores flat |

A browser page check added to the skill (sideways scroll, small text, contrast, cut text, script errors) shipped as
studio 2.5, tied 2.1 on the group's list, and was taken back out. (Corrected on 30 November: this note said the
agents ran it in 1 of 24 trials. They ran it in every trial; the count came from a log that cuts each line at about
120 characters, before the script's name. See [lessons](lessons.md), F3.)

### What the judges' sheets say

Across 420 readings (rounds 16 to 22):

- **The brief sets the ceiling.** Readings at 30 of 40 or more: database launch 23%, dance festival 11%, bakery 4%,
  off-road brand 2%, racing driver 0%. What code draws well (gauges, paper records, light, type) reaches 30; cars,
  helmets, faces and bread stay near 28.
- **Most builds are still the template.** 60 to 95% of readings in every arm; builds judged otherwise score 0.8 more.
- **Where the idea came from matters a little.** Builds grown from the concept agent that started from the subject's
  data or medium fail the transplant test in 43% of readings, from its objects or name in 2%; the total differs by
  about 0.3.
- **What the notes name.** "Below the first screen it goes back to regular sections": 34% of notes, mostly on the
  better builds. "The idea fits any brand in the category": 14%, about a point lower. "Type like the system
  default": 17% (the briefs banned fonts from the web until 27 November). "Rendered like a toy": 9%.
- **On the racing driver brief nearly every build replays the helmet's stripe that widens with each win,** in every
  arm: the brief's most striking fact wins the pick. The winner's idea, the visitor wiping the driver's own helmet
  designs onto his face, needs his photograph.

### How precise the measurement is

- Two judges reading one build differ by 0.72 points of 40 on average; two builds of the same arm on the same brief
  differ by 1.41 (one build's standard deviation is about 1.2). An arm's mean over ten builds therefore has a
  standard error near 0.4, and two arms of ten fresh builds must differ by about 1.1 points to stand two standard
  errors apart (0.8 with twenty builds, 0.5 with forty).
- For a while every arm was compared with the same ten control builds. Those builds happened to be weak on one brief
  and strong on another: every arm "won" the database brief in 22 of 24 readings and "lost" the festival brief in 20
  of 24. Since round 24 the control is built fresh in every round.
- So the levers above that landed within about half a point of the control are not distinguishable from noise, and
  the two that were real moved far more.

## Where it stands on 27 November

- The process plateaus near 7.1 a criterion. Since the juror step, every lever has measured zero within the
  instrument's resolution, and fixing a named defect (the first screen answering a passing pointer) did not move the
  scores: the defects the judges name move with the overall level.
- The GPT jurors inside the team do not see what the judges see: with four rounds of them, more floor defects were
  named, not fewer.
- The bench now allows open-licensed fonts, as real use does; the scenario still has no image or video model.
- Two levers that bring taste in from outside are running on the fresh briefs, twelve builds each against twelve of
  the shipped process: the lead studies six recent award winners before the concept step and hands its notes on; or
  ideation stays blind to outside sites and each juror first looks at screenshots of four award winners from other
  categories, then judges ours beside them.
- The studio's catalog publication waits on its list: versions 2.3 and 2.4 fell from 0.667 to 0.583 on the list's
  mean, each because one task passed one of its two trials where the 2.1 record had a single passing trial, and the
  gate's mean rule is strict.

## Phase 4 (27 Nov to 2 Dec): taste from outside, the last creativity test, and the page check shipped

Taste from outside, on the fresh briefs: twelve builds an arm against twelve of the shipped process in the same
round, each round read by two independent sets of judges.

- The lead studied six recent award winners (two in the subject's category) before the concept step and handed its
  notes on: -0.39 (standard error 0.49). Ideas that would fit any brand of the category doubled (40% of readings
  against 21%).
- Ideation stayed blind to outside sites, and each juror first looked at screenshots of four award winners from other
  categories, then judged ours beside them: -0.24 (0.45).

The last in-process test, registered with its stopping rule before it ran: one agent given only the brief named the
two interactive ideas a competent team would build first, and the concept agents were told to leave them. -0.67
(0.51), creativity -0.43. The replacements were weaker and more generic: the transplant test failed 33% of readings
against 17%. By the registered rule the in-process creativity line is closed for this model: its first ideas are its
best ones. What is left lies outside the process: the person's own pick among the prototypes, better material, and
the next model.

The page check came back with two changes found on the list. It prints each page's smallest text size, with a hint to
check against the brief's own floor, and it ends by saying that it sees how the pages look and load, not what the
brief asks them to do. Over the check's runs, 81 of 96 readable trials passed, against 7 of 12 for the shipped version
run the same day; the defects it removes (cut labels, small text) are the ones the shipped version still showed. On
the fresh briefs it cost nothing measurable (-0.24, standard error 0.49; creativity +0.02).

Its gate: readable 10 of 12 (mean 0.833 against 0.667, no task fell); the held-out task, run once, missed. Four more
trials each, side by side: 4 of 4 on the baseline's own build, on the candidate and on the shipped version, so the
miss was chance. The gate held a final check's held-out sums to a strict ratio, so against the baseline's single
passing trial any miss failed. On 2 December the founder moved the held-out sums to the readable tasks' chance test
and pooled the baseline's later trials into its record: 4 of 5 against 5 of 5 is within chance (p 0.50). Studio 2.6
was published to the official catalog the same day ([lessons](lessons.md), F3 and G11).

One list task failed on every version. Its ask sits in a row of the plan document's table: a page should explain
itself to a visitor who is not signed in. The teams that opened that page signed out met it (8 of the 9 trials that
passed had done so); contracts telling the team to test every ask in every state the brief names did not make them
look ([lessons](lessons.md), C10). An earlier comparison had blamed the page check for this miss; a control run at the
same time showed the shipped version missing it too (0 of 6).

On 2 December, a ledger arm. The director first writes down every ask of the brief and of each material it
names, with its quote, its source and the state it applies in; the implementer and the reviewer check each line in
the running app, and an unmet line sends the work back. It ran beside the page check and the version without it, all
three rebuilt on the version that keeps viewed images in place ([lessons](lessons.md), E7), plus six more trials of
that task for the ledger and the page check. The rule was written before the run: the ledger replaces the page check
as the candidate only if it passes at least as many trials, misses fewer asks, and no task falls. It did all three:
16 of 18 against 15 of 18 (and 6 of 12 without the page check); trials with a missed ask, 2 of 24 against 8 of 24
(one-sided Fisher p 0.04); that task's page stayed open to a signed-out visitor in 9 of 9 trials against 2 of 9
(p 0.001). It costs about a fifth more per list trial and the same on that task. The page check's own gain held on
the new base (15 of 18 against 6 of 12, p 0.06): five of the six failing trials without it failed on text size or
cut labels. The ledger's gate, the readable list twice and the held-out task once, passed every trial (12 of 12
readable, the held-out run too), and the ledger shipped and was published as studio 2.7 ([lessons](lessons.md),
C11). Across the rerun, the extra runs of that task and the gate, the ledger's studio passed 32 of 36 list trials.
The readable list is now saturated for this group: a later polish lever needs a harder measure, or can only show
itself as a cost cut with the missed-ask count as its guard.
A worry was that a list of asks would make original work stiffer. The same studio, with and without the list,
built twelve original sites each from three fresh briefs, judged blind by Opus jurors. The list's side came out
+0.61 overall (SE 0.46; creativity +0.26, design +0.15), at the same cost per build. It costs original work
nothing; the small lead is within the bench's resolution.
Later on 2 December the list's last four readable tasks were packaged (panorama directions, a signed-out first
screen, colour systems, and small type with hidden features), and the shipped studio ran each twice. It passed
three, one of them only after the board check was corrected (G21 in [lessons](lessons.md)), and failed the
small-type task in both runs: they left sentences and buttons at the bottom step of the type scale on most pages,
where the accepted result raised the whole scale a step (G22 on that gate's number). The record now covers all
ten readable tasks at a mean of 0.900, and that task is where the list has room again.
On 2 and 3 December, depth instead of words: the same studio with every role at the deepest reasoning setting
built twelve original sites from the fresh briefs. Judged blind against the studio at its usual depth it came out
+0.46 and +1.09 against two sets of anchor builds (mean +0.78, SE 0.51 each): more polish than invention, less
templated and more often remembered, at about twice the cost and time a build. By the rule set beforehand that is
the band for more samples, so one more round built both arms in the same hours: +0.42, with creativity
at -0.01. The three rounds average +0.66, below the +1.0 the lever needed, so it is closed (D7 in
[lessons](lessons.md)): depth buys finish the judges can see, not ideas. A network outage in that round's first
try cost every trial its first quarter hour; only the deep arm runs near the time limit, so both arms were voided
and rebuilt together (G24).
On 3 December the small-type task was regated by the start's own type scale: no sentence or control under 13 px,
while times, counts and short labels may keep the 12 px step (G22). The page check then learned to name each sentence
and control left under 13 px, and to say that a request about the whole app needs every page of the navigation. Four
trials beside four of the shipped studio: none passed on either side, though the check's side left 303 such lines on
average against 516 (C17). Every team fixed screen by screen and called the rest unrelated; none touched the shared
step. With the scope rule's own words (C18) every team changed the shared step and the remainder fell to 120, but
none passed yet: the step's copies written by hand in files nobody opened were left. Naming those copies as part
of the step, with the check's display fixed, gave the task its first passes (2 of 4; 3 of 8 with the arm beside it).
The version carrying all of it then ran the whole list against the shipped studio's record: the small-type task
rose to 1 of 2, four other tasks each lost a trial, and the mean of ten fell from 0.90 to 0.75, more than chance
allows at the gate's bar (p 0.19). It was not shipped, and tuning on that one task stopped (C18). One trial's check
had crashed on a preview server the team left running and was scored again from its saved board (G27).

## Phase 5 (4 to 11 Dec): choosing among finished sites, and a lead that was chance

A GPT reader picking from the judges' own picture sheets came close to the Opus judges' best of three (A16), so a
shortlist run was built: three studios build the request separately on one machine, and the person picks, or a juror
reading the sheets when no one answers. Its pick was no better than the run's other options, so it was not shipped,
but its studios' sites read as more creative than single studio runs (+0.46, A18). Three registered tests then took
that lead apart: the sentence telling the studios they are one of three did nothing (A18), five hours instead of three
gave a single studio nothing (A19), and the shortlist's runs themselves, 18 against 18 single studio runs, came out at
-0.03 (A20). The lead was chance. The shortlist costs 3.3 times a studio run and stays out.

## What we take from it

1. Ideas get better when they come from separate minds, and land on the page when the artifact is reused; words that
   describe the template do not stop it.
2. Choosing is the weak step: teams keep the brief's most striking fact or the conventional direction. A one-sentence
   pick from outside the team moved the work more than rounds of notes.
3. A single change worth less than about a point cannot be told apart from noise at ten builds an arm. Compare with
   fresh control builds in the same round, and screen levers by whether they could move a point at all.
4. The model's own taste is the bound we hit, and more reasoning per role does not move it (D7); what is left to
   try brings in what it lacks.
