# What changed the results: a running ledger of methods and structures

[中文](lessons.zh.md) · [All working-group notes](README.md) · [Principles](principles.md) · [Method](method.md)

Every structure, method and lever we have measured on The One since September 2026, and what it did, gathered in
one place so that a new working group starts from what we know instead of trying it again. It covers the V1 product
suite (September and October), the Terminal-Bench 4.0 and 4.1 programs (October and November, reported in
[Teams on a Fixed Model](../papers/2026-11-teams-on-a-fixed-model)), the product benches of working with a person,
and the working groups' own lists (from 23 November). All agents ran GPT models (GPT-6.1 Sol, then GPT-6.2 Sol)
unless a row says otherwise.

This is a ledger: rows are added as levers are measured, and a row's verdict changes only with new measurements.

**Verdicts.** *Held*: survived held-out tasks, fresh briefs or a registered rule, and was shipped or kept. *Local*:
won on the tasks it was designed on, tied or lost elsewhere. *Neutral*: within the instrument's resolution.
*Harmful*: worse out of sample. *Fact*: a measured property of the model, the harness or the instrument, not a lever.
*Rule*: a pattern seen in several rows, used to screen new levers.

## The rules we draw from it

1. **Start with one strong owner.** On work one context can hold, one agent at the strongest reasoning setting
   matched or beat every team of the same model, at a fraction of the cost (A1, A3). Add agents for work that
   divides, or for options that must come from separate minds (A2, A4).
2. **Supply facts, not advice.** Text in instructions and profiles did not move the model's choice at a decision;
   facts and measurements placed in front of it did (C1, C2). Give a group tools that measure and skills that state
   facts.
3. **Fire a rule on a signal, never everywhere.** A lever that pushes every task one way wins where it was designed
   and pays elsewhere (B2, C5). Gated on a runtime signal (the person's own words, a measured state), the same
   lever kept its gain and cost nothing (B1, C3).
4. **Words that name a step of the workflow leak** into other decisions (C4). Write a rule in terms of what is
   measured, not of who does what next.
5. **Structure and artifacts move work; sentences seldom do** (A4, A5, C6). Pass artifacts between roles, not
   descriptions of them.
6. **Copies of the same model add cost, not information** (A7). Another model helps only when it knows something
   the first does not (A8).
7. **The model sets the ceiling, and compute is not free** (D1, D4). More effort for one role moves the division
   of labour around it.
8. **Make the prompt prefix stable before cutting tokens** (E1, E4, E7); for latency, count the lead's turns (E5).
9. **What the person says must reach a file the worker reads** (C8); where choosing is the weak step, the person's
   one-sentence pick moves the work more than rounds of notes (H1).
10. **Measure the instrument before reading a lever**: resolution, a control run at the same time, every first
    failure read, held-out sums only (G1 to G12). Most of our wrong conclusions came from skipping one of these.

## A. Team shape

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| A1 | One owner against a team of the same model | V1 suite; Terminal-Bench 4.0 | V1: the default team never delegated small tasks, and a single agent was as good and slightly cheaper (10.9 against 12.1 minutes). Terminal-Bench: a lone lead at maximum effort that delegates only when asked beat the earlier team lead at medium effort on the unread 30 by +3.17 (standard error 1.39), 10 tasks up and 3 down, at twice the cost. A checking team tied the lone lead at twice the cost | Held: the default for coding work |
| A2 | Delegation: when the work divides, and only on request | V1 batch 2; Terminal-Bench 4.0 | On multi-module tasks the lead delegated in all six runs of two tasks and in none of the research tasks; delegated runs finished 25% faster but sent 2.46 times the prompt tokens and 7.57 times the uncached ones. Proactive delegation through the provider's own collaboration protocol reached 2 of 24 target trials, lost two guard tasks and cost two to four times as much | Held (on request); proactive delegation harmful |
| A3 | A specialised team against the default lead on the same work | Front-end and operations lists | Front-end: the studio (director, implementer, reviewer) and the default lead were close on program checks (7 and 6 of 8 tasks), and the lead won 7 of 9 of the founder's blind picks; the studio's roles ran on a medium-effort slot (2,475 reasoning tokens against 18,055 on one task). Operations: the group passed as many tasks as the default team (6 of 8 each, 12 of 16 each when repeated) in about half the time and two thirds of the cost | Fact: a specialised structure pays in time and cost when its working role keeps the strong slot, and loses when it does not |
| A4 | Separate minds for options | Front-end, creative work | Three concept agents started without the lead's drafts or each other's, one true fact of the subject each, each prototyping one idea: creativity +1.6 and total +1.8 over the control; on fresh briefs, with the studio, +2.3 and +3.1. One agent asked for three ideas wrote one idea three times | Held |
| A5 | Reuse the artifact instead of rebuilding it | Front-end | Copying the chosen prototype in as the first screen and editing it: on fresh briefs creativity +2.4, total +3.4, judged Site of the Day on 6 of 12 readings against 0. Telling the builder in words that "the first screen is the idea" was obeyed only in letter | Held |
| A6 | One review with outside criteria before delivery | Front-end | A juror started without context judges the working site from screenshots and a visitor's try against the Awwwards criteria, names the ten costliest flaws, the team fixes them, a second juror looks: total +1.13, ahead in 10 of 10 readings (sign test p 0.002), about 1.6 times the spend. More of it did nothing: up to four juror rounds +0.01 (more floor defects named, not fewer); a juror that sees every screen −0.57 | Held (one step); more rounds neutral |
| A7 | Copies of the same model as readers, voters, judges or checkers | V1; Terminal-Bench 4.0 | Three builders and an evidence judge: design tasks 15 of 24 against 4 of 15, held out 3 of 10 against 8 of 20, at $2.85 against $0.53 a run. Three readers and a reconciler: held out 1 of 9 against 11 of 28. Readers before the work −0.8 (±0.7) on the unread set. Choosers between two finished builds (GPT or Claude) right about 55% of the time: almost always on a visible defect, rarely on a judgment point (5 of 28). A jury over 36 pass/fail pairs: 12 right, 11 wrong, 13 abstained. A clean-room grader: 3 of 10 against 5 of 10, and 6 of its 10 "all passed" verdicts were on failing trials. A gated reasoning checker: 12 of 20 against 12 of 20 | Harmful or neutral |
| A8 | Another model as reader, chooser or fact-giver | Terminal-Bench 4.0 and 4.1 | Claude Opus beside the GPT lead: as a reader 0 of 8 with harm, as a chooser 0.55. GPT-6.2 Sol itself, a larger GPT model and an OpenAI review model, each asked at the decision points of four hard tasks: 0 of 47 answers moved the choice the right way (no harm on 24 guard probes); each saw the deciding material and judged it the failing way. An Opus settler fixed one statistics task 4 of 4 against 0 of 4, where it knew a convention GPT did not | Rule: another model helps only with knowledge the first lacks |
| A9 | An acceptance checker started beside the build, for specification-style requests | V1 | Design tasks 3 of 5 against 2 of 15; a fresh set 8 of 10 against 7 of 10; $2.03 against $1.58 a run | Held, as a gate only for specification-style requests |
| A10 | Structures built for hard tasks, one a day | V1 (from 8 October) | Reading rules on every node: design tasks 9 of 15 against 4 of 15, held out 2 of 10 against 4 of 10 (the rules licensed skipping what the text did not state). An architect drawing a typed wiring diagram: 0 of 6, five exact ties. Diagnoses found each hard miss was one reading of an ambiguous sentence made the same way in most runs | Local or harmful |
| A11 | Routing by task type to specialised teams | V1; the groups' lists | A router to specialists tied static specialists (3 of 4 against 3 of 4; 12 of 12 both on class tasks) and was 10 to 15% slower; a domain checker 6 of 15 against 7 of 15. On the groups' lists the main assistant sent 13 of 14 front-end and operations tasks to the default software team, one to the studio and none to the operations group | Rule: routing adds nothing unless the destination carries something the default lacks |
| A12 | Who does the work inside a team | Operations | On one repository task the orchestrator made the fix itself in 18 of 18 trials; a counting rule whose words named "the brief" made it hand that task off in 5 of 8, and the hand-off path is where the misses came from. With the engineer at maximum effort, its polished first round drew fewer hand-backs (1.3 against 2.3 a trial) and a gap only the orchestrator's own probe had caught went through (3 of 6 against 9 of 10), at 1.65 times the cost and twice the minutes | Rule: a change to one role is a change to the team; count hand-offs before and after |

## B. When the harness speaks during a run

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| B1 | Answer a state that passing runs never show | Terminal-Bench 4.0 | Headless runs have nobody to answer a hand-back. When a run handed back a failure early, the harness answered "decide yourself, keep going": one task went from 0 of 14 to 6 of 6 | Held, shipped |
| B2 | A check fired on every delivery | Terminal-Bench 4.0 | On GPT-6.1 (HD): +1.54 (±1.31) on the unread set at 2.09 times the cost, below its registered bar. On GPT-6.2 (O2): readable split tasks 22 of 28 against 17 of 28 (its second round found real defects), unread −2.0 (15.5 against 17.5); it reworked delivered work in 50 of 60 trials | Local: a global trigger buys gains in one failure family and pays on tasks already right |
| B3 | A note delivered in real time at the first file write | Terminal-Bench 4.0 | At captured decision points the next move tested the decisive point in 8 of 8 and 5 to 6 of 8 replays (as a user turn; weaker as a suffix of a tool result). In whole runs 21.0 against 21.0: +1.0 on the seven tasks aimed at, −1.0 on the other 26 | Neutral: it changes the process, not the judgment |
| B4 | A line saying a capability is ready, at the moment of the work | Front-end (image generation) | Leads act on the work message only. Where the brief forbade generated material they never generated; on open briefs 3 of 4 leads generated unprompted, and 4 of 4 with a host line after the first work message naming the ready connection | Held |

## C. What words do

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| C1 | Advice in instructions or the profile | Terminal-Bench 4.0 | Five wordings; "a comment is not evidence" moved 0 of 24 decisions; a profile section written for GPT-6.2 changed no measured behaviour; at the points where runs gave up, no text moved the hand-back | Harmful or neutral: closed as a lever for judgment |
| C2 | Facts and measurements in front of the model | Terminal-Bench 4.0 and 4.1 | A line naming a defect as settled: the next move wrote the right estimator in 23 of 24 replays. Measurements of the data in front of it: one task from 0 of 8 to 8 of 8 on both GPT models. Withholding a misleading cue: told which option the code documents, the model kept it in 16 of 16 replays; not told, it picked the right one in 16 of 16. Three worked cases from other fields before the request: one task 0 of 6 to 4 of 5, six others 7 of 18 against 6 of 18 | Held where the fact is what is missing; demonstrations move the choice only among options the model already holds |
| C3 | Rules gated on the person's words or a measured state | Operations | A before-and-after comparison as a standing rule fixed two tasks no team passed (0 of 4 to 3 of 4) but steered another away from the wide fix it needed. Gated on the request saying nothing else may change: 16 of 18 against 13 of 18, guards 14 of 14, held out 6 of 10 against 6 of 10. A counting rule gated on a measurable count: its target 5 of 6 against 0 of 4 (p 0.024). A rule for a whole kind of thing ("every page must…"), measured on every member as the product reads it: 7 of 8 against 2 of 8 (p 0.02), held out 6 of 10 against 6 of 10 | Held: three versions shipped and published |
| C4 | Words that name a step of the workflow | Operations | The counting rule's "before the brief" and "the brief lists every member" never fired on the task they broke; they changed who did that task (A12). Removing the word removed the effect | Rule |
| C5 | Rules that narrow the work | V1; operations | Reading rules on every node shrank the work (A10). "Change as little as possible" read into a comparison rule made a team avoid the framework-wide fix one task needed | Harmful |
| C6 | One-sentence changes to a creative process | Front-end | Sixteen single changes after the juror step, judged blind against control builds of the same round: fifteen within ±0.6 of the control (inside the instrument's resolution), and the last, registered as the line's final test, at −0.67 (naming the brief's first two ideas and forbidding them). Words about how a gesture should behave also chose the idea (dials and scrubbers everywhere) | Neutral; the in-process creativity line is closed for this model: its first ideas are its best |
| C7 | Where in the text an agent acts on words | Front-end | Steps in a node's own contract and facts in a tool's output are acted on; later sections of a skill are often skimmed. A flag described in the skill was used 0 of 7 times; the check printing each page's smallest text size with a hint to rerun took the list to 10 of 12, and 12 of 12 with one closing line. "Start a separate checker agent" fired 0 of 18 times: the agents ran the check themselves | Rule |
| C8 | The person's corrections, and where they are kept | Acceptance-habit bench | Through the main assistant, which rewrote the person's words into every brief, a corrected habit was broken again 0 of 51 times; sent straight to the team, 51 of 51. With standing-rule files on held-out people: the team broke corrected habits 14 of 96 times before and 0 of 48 after; one-off requests wrongly kept as rules 0 of 108 and 3 of 81 | Held, shipped |
| C9 | The task's own wording | Front-end | A brief's code-only rule suppressed image generation entirely; "keep motion small" gave near-still clips (0.3 to 6% of the frame moving), asking for visible, returning motion gave 14 to 41% and the judges' first places; a profile line "ask only when unavoidable" made leads skip a skill's ask step | Rule: before blaming a lever, read the brief and the profile for words that work against it |
| C10 | An ask that sits in the request's materials, not in its text | Front-end | One list task's ask sat in a row of a plan document's table: a page should explain itself to a visitor who is not signed in. Over 19 trials, 8 of the 9 that met it had opened that page signed out, against 1 of the 10 that missed it. Contracts telling the implementer and the reviewer to test each of the brief's asks in every state it names did not make them look (that task 0 of 3; the list 15 of 18), and neither did a closing line in the page check's output. Every version missed it on the same day (the shipped one 0 of 6, the page check 1 of 6) | Fact: what is missed is the material nobody opened in the state it names |

## D. Model and compute

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| D1 | The model | Terminal-Bench 4.0 and 4.1 | GPT-6.1 Sol to GPT-6.2 Sol changed which tasks pass more than any lever (one task 5 of 5 against 0 of 11; two others 0 of 8 against 17 and 16 of 50). On Terminal-Bench 4.1's hardest open-reading tasks the scores follow the model family, not the harness: every GPT row 0.4 to 2.2 of 7, ours 2.0; the best row 6.8 with a stock command-line harness | Fact: the model sets the ceiling |
| D2 | Reasoning effort | V1; Terminal-Bench 4.0 | Medium matched high on ten bug tasks (28 of 30 against 29 of 30) at 38% less cost, but lost on multi-bug tasks (0 of 6 against 3 of 6). On a readable screen: maximum 19 of 38, medium 6 of 21, high 3 of 15. Maximum for the first 12 calls then medium: 5 of 15 against 11 of 15 at the same cost | Held: maximum effort for the role that makes the work |
| D3 | Which slot each role runs on | Front-end | The studio's gap to the default lead came from its roles on a medium-effort slot (A3); giving the director and reviewer the planning slot and the implementer the coding slot closed the program-check gap, not the creative one | Held |
| D4 | More compute for a worker inside a team | Operations | The engineer at maximum effort: fewer hand-backs, one guard fell, 1.65 times the cost (A12) | Harmful here |
| D5 | Draws of the same model | Terminal-Bench 4.0 | GPT-6.2 is more deterministic than GPT-6.1 (6 of 30 tasks split over four draws, against 9 of 30 over eight); even a perfect chooser over four draws lifts the unread sum only from 17.75 to 20.0 | Fact: votes and extra draws add little |

## E. Context and cost

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| E1 | Append-only prompts (context epochs) | V1 | 33 to 52% lower cost per run at equal scores; 89 to 94% of prompt tokens read from cache against 76 to 81% | Held, default |
| E2 | The provider's cache headers | V1 | Session and thread headers raised cache hits from almost none to 97.8 to 99.6%; replaying the turn state took mid-turn requests from 0 to 98.5% | Held |
| E3 | Cold starts of delegated agents | V1 | Each of 52 spawned agents opened with an uncached first request of about 42k tokens. Notes after the shared instructions and clones that inherit tools and epoch took a reviewer's first-request cache from 13% to 96%; uncached tokens per delegated run fell from 643k to 390k | Held |
| E4 | Token cuts | V1; assistants | Kept: read guidance (uncached 0.80, cost 0.86), brief schemas for never-called tools (first lead request 28.9k to 21.9k tokens), tool search on the main and chat assistants (tool definitions −31.5%, prompt per request −27%). Dropped: lean tool results (0.98), one session across tasks (cost 1.06), moving old tool results out at 60k tokens (uncached 1.29, cost 1.14: it broke the cache) | Rule: a cut that breaks the cache costs more than it saves |
| E5 | What latency follows | V1 | About 90% of a run's active time is the lead's own model calls, and 86% of its turns make one tool call; time to first event grows 1.09 times per 10k cached tokens and 1.11 times per 10k uncached | Fact: fewer lead turns save time; smaller prompts mostly save money |
| E6 | Summaries of long work | V1 | 861 committed summaries kept 36.9% of rule-sentence tokens verbatim, and each later summary kept about half of what the one before kept. The summarizer now carries the assignment, its amendments and the newest report verbatim | Held (on the audit) |
| E7 | Viewed images kept where they were first sent | Terminal-Bench 4.0 request captures; front-end studio | An agent's viewed images stay in its requests for ten replies. They had gone in as one message at the end of every request, so each request moved them and the provider read them, and everything after their old place, again at the full uncached price: in four captured batches the moving images made 33 to 62% of the uncached input tokens, about 500 requests a batch. Each image now goes right after the history row it was first sent after and stays there while the history grows behind it. Against a control run at the same time (two front-end tasks, two trials each per arm): uncached tokens per request −31%, and −50% on requests that carry an image (cache 75.6% to 87.2%); requests that broke the cache at an image 119 to 6, all six images leaving the request; list price per trial $2.41 to $1.52; rewards equal | Held (cost, scores equal), the default since 2 December |
| E8 | Partial cache reads on requests that only append | Terminal-Bench 4.0 request captures; front-end studio | GPT-6.2 Sol read only part of the previous prompt from its cache on 18 to 19% of the requests that only appended to it (a median of 0.95 of it): 28 to 35% of the uncached tokens in two batches, almost none in two others. It did not follow load, the gap between requests or new user rows, and in about 93% of cases the length it read matched no earlier prompt; it stayed the same when the images were fixed (E7) | Fact: on the provider's side; nothing to change in ours |

## F. Tools and capabilities

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| F1 | A new capability where the work needs it | Front-end | Image generation: judged +1.25 to +1.75 a task where leads used it. Filmed loops with visible motion: +2.5 to +3 a task over the first version. Open-licensed fonts allowed: design +0.3, and the "looks like system type" complaint went from 55% of judges' notes to 0% | Held |
| F2 | Capability is not use | Front-end | With code alone the default lead rendered photo-grade stills and loops (Blender as a Python module with Cycles; shaders on a CPU renderer) in 32 to 77 minutes, but no site brief had ever led it to | Fact: a group's process must ask for what its tools can do |
| F3 | A measuring tool whose output carries the facts | Front-end | A browser page check in the skill (sideways scroll, small text, contrast, cut text, script errors) ran in every trial of the runs that had it. An earlier note said it ran in 1 of 24: that count came from a log that cuts each line at about 120 characters, before the script's name. Across the check's runs on the group's list, 81 of 96 readable trials passed, against 7 of 12 for the shipped version run the same day. On fresh briefs it cost nothing measurable (total −0.24, standard error 0.49; creativity +0.02). Its first final check missed the held-out task once; run four times beside the baseline's own build and the shipped version, that task passed 4 of 4 on each (G11) | Held: shipped and published (studio 2.6, 2 December) |
| F4 | A memory tool | Memory-lessons bench | No agent called it in 104 sequenced tasks. Teams passed a task that needed an earlier lesson exactly when they read the earlier task's folder (11 of 11 against 0 of 5), and kept it through a compaction | Rule: lessons travel in the work's files and the briefs |
| F5 | An experiment-design skill | Decision-model bench | Groups exposed a scripted decision model in 24 of 24 sequences against 16 of 24 (p 0.004), at 0.88 times the tokens | Held, shipped |
| F6 | Fixing the harness's own harm first | V1 evolution lab | Eight rounds of automated evolution ($59.55) chased a miss that came mostly from our own task summary; with the summary fixed, the shipped team solved the task 4 of 4 times against 3 of 21 | Rule |

## G. Measuring

| # | Practice | Where it came from | Verdict |
| --- | --- | --- | --- |
| G1 | Keep a held-out part unread and read it as sums. Readable screens are in-sample for levers designed from readable trajectories: one lever passed a task 3 of 3 on the screen and 1 of 3 on the next draw; our own forecasts were often wrong in sign (+1.5 forecast, −2.0 measured; +1.0 forecast, 0.0 measured) | Terminal-Bench 4.0 | Rule |
| G2 | Run the control beside the lever, at the same time. A base moved by +1.67 between batches; a front-end failure blamed on a lever showed on the unchanged product too, the same day (that task passed 0 of 6 times there); an operations guard at 0 of 2 was 3 of 4 beside a control's 3 of 4 | All programs | Rule |
| G3 | State the instrument's resolution first. Terminal-Bench: a two-against-two read of the unread 30 has a null standard deviation near 1.4. Front-end judging: one build's standard deviation about 1.2 points of 40, two judges 0.72 apart, so two arms of ten builds must differ by about 1.1 points to stand apart. A fixed set of control builds carries its own luck by brief: control builds are made fresh every round | Terminal-Bench 4.0; front-end | Rule |
| G4 | Read every first failure before counting it. By 26 November, 23 checks had misjudged a sound result on first contact with a real team; each was fixed, given validation cases from the real attempts, and every recorded trial of that task re-scored | Groups' lists | Rule |
| G5 | Read passes too. One operations task passed teams that capped an agent's error retries, which the product's charter forbids; its wording had invited it. The trials were voided and a guard gate added | Operations | Rule |
| G6 | Check through the product's outside (the running server, a browser, HTTP), never one internal function: the first check that called an internal function misjudged both arms | Operations | Rule |
| G7 | A gate's number comes from the request, its materials or a published rule, not from the plan of the job being replayed; a paraphrase of a request must not add a phrase a lever keys on | Operations | Rule |
| G8 | Count tool use from full trajectories, never from truncated logs (F3) | Front-end | Rule |
| G9 | Before blaming a commit, compare what the built bundle actually holds; bundles can include uncommitted files | Front-end | Rule |
| G10 | Hunt environment faults before the first trial: a GUI library missing from task images interrupted the project's test suite in 197 of 434 trial records of one list; a group-writable repository made a feature answer errors unrelated to the task | Software and operations lists | Rule |
| G11 | A task counts as fallen only when its drop is beyond chance (one-sided Fisher test on passes over trials, threshold 0.2): 0 of 2 against 2 of 2 falls, 1 of 2 does not. Since 2 December a final check's held-out sums take the same test (the founder's call). Before, any lower held-out rate failed: after a baseline that ran its held-out task once and passed it, a single miss failed every later version, although side by side that task passed 4 of 4 on the baseline's own build, the candidate and the shipped version. The baseline's later trials are pooled into its record | Publish gate | Held |
| G12 | Watch the shared model quota beside every batch. A usage-limit line in any trial is the quota until proven otherwise, and progress that stops growing across trials is the same alarm; twice a batch sat idle for hours on a spent quota | Groups' lists | Rule |
| G13 | The live web is not a fixed instrument: which search provider answers depends on the connection a run has, and the pages change. Research is measured on a frozen corpus served inside the task | Deep research | Rule |
| G14 | A container build can hand a task another task's files. Docker's build cache keeps earlier build contexts and re-sends only the files whose relative path, size or modification time changed, never comparing content; every task's context folder has the same name, and copies made with whole-second times collide. In one bank's first validation only 31 of 80 reference solutions passed for that reason. Per-task files now carry task-specific names or are mounted rather than built in, and validation hashes each task's inputs inside the container | Public benchmark banks | Rule |
| G15 | A reference solution that copies gold outputs proves the checker, not the task. Validate what the agent meets too: no answer anywhere it can read, inputs that are the task's own, and a graded record it cannot rewrite (one adapter left the conversation it graded writable by the agent) | Public benchmark banks | Rule |
| G16 | Try a public checker with honest variants before trusting it: the right answer written another way (values or formulas, case, order, another allowed name) must pass, and a planted wrong one must fail. This found answer keys older than their authors' corrections, tasks the untouched input passes, and a task no honest answer passes. Such tuning tasks are replaced from the seeded reserve; the held-out part never changes | Public benchmark banks | Rule |
| G17 | On a shared experiment machine the free-memory figure counted page cache: at 165 containers, swap was full and paging while it still showed 21 to 29 GB available, the way an earlier halt began. The launch gate that held: available memory together with the kernel's memory and CPU pressure readings (PSI), one launch at a time a few minutes apart. Once swap was ample, the CPU became the nearer limit; past it, trials under a fixed time limit time out instead of finishing more | The experiment machine | Fact |
| G18 | Keep every model request's numbers with its trial. When spending ran far above its usual rate (84% of prompt tokens cached against an ideal append-only 96 to 98%), the trials could not say why: their containers had been deleted with the framework's per-request records. Only older captured batches showed it (E7). A run now writes one line per model request (tokens, cache reads, what changed at the front of the prompt; no text) beside its result | All programs | Rule |

## H. Working with a person

| # | Lever | Where | What it did | Verdict |
| --- | --- | --- | --- | --- |
| H1 | The person picks among options | Front-end | Asked for three directions, the team sketched three and picked the conventional one each time; one sentence from outside the team picking a direction beat two rounds of an art director's notes. On whole sites the pick's effect stayed within the judges' noise | Held on pictures; not shown on sites |
| H2 | How the assistant hands work back | Follow-through bench | Follow-through 18 of 21 before and after; the rubric score of the hand-back rose from 0.49 to 0.88 | Held, shipped |
| H3 | Asking the person | Front-end | A direction skill that asks the person to pick worked only after the lead's profile stopped telling it to ask only when unavoidable (C9) | Rule: a group's ask step and its profile must agree |

## Adding a row

- One row per lever, in the section it belongs to, with the numbers that decided it and the comparison it was
  measured against (same batch, same tasks).
- A verdict of *Held* needs held-out tasks, fresh briefs or a registered rule; a readable screen alone gives at most
  *Local*.
- Held-out tasks are never named here; their results appear as sums.
- When a later measurement contradicts a row, change the row and say what changed it, as F3 does.
