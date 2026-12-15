# Graph structure in the single-agent groups (December 2026)

[中文](structure.zh.md) · [All working-group notes](README.md) · [Lessons](lessons.md) · [Next groups](next-groups.md)

Asked by the founder on 12 December 2026: five of the official groups (coding, customer service, data analysis,
office documents and the general group) are one agent in a one-node graph. Is that the best structure by experiment,
or was structure never explored in those domains?

## The short answer

- The one-agent shape came from software work. On the V1 suite and Terminal-Bench, one strong owner matched or beat
  every team of the same model (A1), delegation paid only when the work divided (A2), and same-model readers, voters,
  judges and checkers did not help out of sample (A7). The new domain groups started from that shape on 30 November
  ([next groups](next-groups.md)) and were tuned through their skills, scripts and reasoning depth. Before this
  search, structure had been tried per domain twice: a check before a customer's request is left undone (A13) and a
  check of one exact answer (A15). Both were same-model second readings, and neither was kept.
- So the founder's reading was right: structure had not been searched per domain. This search tested five
  structures aimed at the audited failures of three of the five groups, each against the group's current version,
  with the bar registered before the read. Data analysis was screened out first: its lost points are answer-key
  defects and readings that no run-time signal separates, so a pick among attempts could recover at most 1 of 80.
- **None of the five beat the version it was added to.** The two office structures and the coding pick were neutral
  in offline screens (A21 to A23). The two measured live were worse: the coding reviewer solved 0.566 against 0.612
  for the author's own pass with the same questions (A25), and the customer-service researcher passed 0.357 against
  0.556 in a partial read (A24). The researcher did what it was built for, halving the required documents never
  retrieved, and the group still decided as before.
- **A sixth, measured live on GPT-6.3 Astra on 15 December, did not either (A26).** The coding group first wrote a
  reproduction, then three solvers of the same model each wrote a change with a different strategy, and a script
  picked one by tests. It solved 145 of 219 against the general group's 144, at 2.2 times the cost. Graded
  afterwards, the three candidates were right or wrong together in 198 of 217 trials, so even a perfect pick would
  have reached 151, and none of the 183 candidates on the tasks no arm ever solved passed.
- What it says about our domains: a second agent pays when it brings something the first lacks (other options,
  outside criteria, knowledge the first model does not have). A second reading of the same material by the same
  model does not, and neither does more of what the first agent can already reach. The failures left in these groups
  are shared by every attempt of the same model, so agreement among attempts finds the majority, and the majority is
  right where one attempt already is.

## What the groups do at run time

The starter structure allows helpers when the work divides and separate minds where options matter, and every group
can start sub-agents. No group's skill asks for them, and delegation is passive (an agent starts sub-agents only when
something asks it to). In 618 tuning trials of four single-agent groups on their benchmarks (12 December: office
documents on SpreadsheetBench 2 Verified, data analysis on DA-Code, customer service on τ³-bench, coding on
SWE-rebench), no agent started a sub-agent or a sub-graph. These groups are one agent at run time too. When a skill
does ask, the agent complies: the coding group's reviewer was started in 217 of 219 trials, and customer service's
researcher in all 48 conversations read (95 researchers, one to five a conversation).

## Where structure could help, by audited failure

| Group | Bank | What it loses on (its own audits) | Structure aimed at it | Verdict |
| --- | --- | --- | --- | --- |
| Office documents | SpreadsheetBench 2 Verified | Debugging: faults missed, and unasked edits that break a passing fix. Build tasks: models and templates built wrong the same way in most attempts | A second, separate audit, delivering only the fixes both audits make; three builds and the most-agreeing one picked; an executable check for error values | A21, A22: neutral, not built |
| Customer service | τ³-bench banking | Required knowledge-base documents never retrieved (about 180 of 812 in the 4 December runs); wrong choices with the facts in view | A researcher that only searches the knowledge base while the lead serves | A24: harmful in a partial read, not kept |
| Coding | SWE-rebench | Changes that remove or alter behaviour the request did not ask to change | A maintainer reviewer with a fresh context (the coding group's own arm); three attempts and the one that keeps the project's existing tests passing; one reproduction, three solvers with different strategies and a pick by tests | Reviewer: A25, harmful, not kept. Pick among attempts: A23, neutral, not built. Three solvers: A26, neutral, not shipped |
| Data analysis | DA-Code | 26.55 of 29.55 lost tuning points are answer-key defects and readings no runtime signal separates | None: any selection among attempts can recover at most 1.0 point (0.0125) | Not tried |
| General group | V1, Terminal-Bench, SWE-rebench | (software work) | Measured before: A1, A2, A14 | One owner holds |

## What we tried

**Office documents, a second audit (A21).** Debugging requests ask the group to find and fix the errors in a
workbook. Two audits by the same model, neither seeing the other, were merged by the group's own script: one audit's
file, with every change the other audit did not also make at the same cell put back. Graded by the benchmark's own
checker on the group's recorded attempts, with no new model calls, it scored 11.0 of 32 against 11.5 for one audit.
Keeping only identical changes scored 10 of 32: it rescued three tasks both audits failed, where both made the same
fix and different unasked edits, and lost three both passed, where equal fixes were written as different formulas.
Both audits failed on 17 of 32 tasks.

**Office documents, a pick among three builds (A22).** For build requests (financial models and templates), the
attempt whose recalculated values agree most with two others was picked: 0.567 against the attempts' 0.549. It
helped where most attempts were right and hurt where most were wrong. An executable check that could pick without
agreement (error values in the changed cells) had nothing to find: no attempt of 288 left one.

**Customer service, a knowledge-base researcher (A24).** The customer-service group's audits found required
knowledge-base documents never retrieved, and wrong choices with the facts in view. Version 0.7 started a researcher
as soon as the customer's request was known. With none of the agent's turns, it searched the knowledge base with many
different queries, read every document that could bear on the request and reported the deciding passages word for
word. The agent kept serving and was to wait for the report before deciding what the policy allowed. An outage at the
model gateway cut the pair against 0.1.1 short, so it was read on the 48 and 59 conversations that finished before
it, which its rule does not count as decisive. The researcher did what it was built for: required documents never
retrieved fell from 22% to 11%. Passes fell from 0.556 to 0.357 (lower on 9 tasks, higher on 2; a complete run of
0.1.1 scored 0.524). The benchmark counts every tool call against the conversation's step limit, the researcher's
searches included, and 12 of 48 conversations ended at that limit, against none of 143 for 0.1.1. Among
conversations that ended normally, 0.7 passed 0.50 against 0.52 to 0.56. Where the agent waited for the report, 80 of
82 required documents were retrieved and 7 of 18 conversations passed. Finding the documents was not what the group
lacked: it decides wrongly with them in view. A rerun registered on another model was withdrawn before launch.

**Coding, a fresh-context reviewer (A25, the coding group's own measurement).** The coding group's audits found
changes that remove or alter behaviour the request did not ask to change. Two versions asked the same four questions
of a finished diff (what existing behaviour it removes or alters, which existing tests now fail and whether rightly,
whether new code repeats a job the project already does, where else the request's rule applies). In one the
engineer asks them in its own final pass. In the other a maintainer reviewer asks them: started with none of the
engineer's turns, given the request's full text, changing nothing itself; the engineer settles every finding.
The reviewer was started in 217 of 219 trials. Over three runs of the 73 tuning tasks the reviewer version solved
0.566, the author's own pass 0.612 to 0.616, and the shipped version 0.589. The reviewer version also took a
median 14.8 agent minutes against 8.6 and cost about twice as much. A reviewer who had not seen the author's
reasoning found less that mattered, not more. It was not kept or added on top of the author's pass.

**Coding, three attempts and a pick by the project's existing tests (A23).** Coding has an executable check that
office lacks: the project's own tests, which an agent can run before it delivers. On the recorded attempts of three
versions, picking an attempt whose existing tests all pass gained +0.009, +0.000 and +0.009 over the runs' mean
(the bar was +0.05). Each version's three runs agree on 66 to 69 of 73 tasks, so even a pick that always found a
solving attempt when there was one would gain at most +0.027 to +0.055. That is too little for a structure that
triples a task's cost.

**Coding, three solvers and a pick by tests (A26, the coding group's own measurement).** A23 found too little
disagreement among attempts of one version to pick from; this version tried to create it by strategy. The engineer
first wrote a reproduction of the fault. Three solvers of the same model then each wrote a change in their own copy
of the repository: the smallest change, a fix at the root cause, and tests written first. A script with no model ran
the reproduction and the project's tests on each candidate and picked one, falling back to the fewest changed lines;
the engineer delivered it. Run on GPT-6.3 Astra side by side with the general group and the shipped coding group with
one rule fixed, three runs of the 73 tuning tasks each, it solved 145 of 219 against 144 and 143, at 2.2 times the
general group's cost and a median 8.8 minutes against 4.9. Every candidate was kept and graded afterwards. The three
were right or wrong together in 198 of 217 trials. The reproduction told them apart in 27, and the fallback to the
fewest changed lines, which favours the weakest strategy, decided 94% of the picks. A perfect pick would have solved
151, always taking the root-cause solver's change 146, a random pick 142. On the 21 tasks no arm solved in nine
runs, none of the 183 candidates passed. Different instructions did not make three copies of the model reach the
tasks a single agent misses.

## When structure helps in our domains

1. **A second agent pays when it brings what the first lacks:** other options (A4), outside criteria (A6, A9),
   knowledge the first model does not have (A8). It does not pay as a second reading of the same material by the
   same model: the second audit (A21), the coding reviewer (A25), the exit check (A13), the answer check (A15) and
   A7's readers and judges all read what the first agent read and decided as it did. Nor does it pay to bring more
   of what the first agent can already reach: the customer-service researcher found nearly every required document,
   and the agent still decided as before (A24).
2. **Count the disagreement before building a selection.** Picking among attempts can only recover tasks whose
   attempts disagree: 7 of 32 office debugging tasks, 14 of 48 build tasks, 4 to 7 of 73 coding tasks, 1.0 point
   of data analysis. Rules that pick by agreement favour the majority, which is right where one attempt already
   is. Even a check that is right whenever attempts differ (coding's existing tests) has little to pick from.
   Asking the attempts for different strategies did not create disagreement: three coding solvers split on 19 of
   217 trials (A26).
3. **Screen offline first.** Where the work leaves a file a checker grades, recorded attempts can be merged or picked
   and graded again without a model call. Both office structures were settled that way in a few hours of grading.
   Only a structure that changes the work itself (a conversation, a search) needs a live pair.
4. **Runtime delegation is how a one-node group carries a structure.** A skill section that asks for a sub-agent at
   a set point gives the structure a second node would, and the agents followed it (217 of 219 coding trials, all 48
   customer-service conversations read). The sub-agent's calls are the conversation's calls: on τ³-bench, whose step
   limit counts every tool call, the researcher's searches ended a quarter of the conversations. No domain here
   needed a standing second node.
