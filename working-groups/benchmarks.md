# Public benchmarks by domain

[中文](benchmarks.zh.md) · [All working-group notes](README.md) · [Principles](principles.md) · [Next groups](next-groups.md)

Which public benchmark measures which working group, chosen under the [principles](principles.md). Surveyed on 29
November 2026 from the benchmarks' own repositories, dataset cards, papers and leaderboards. A benchmark fits when it
runs offline as [Harbor](https://github.com/harbor-framework/harbor) tasks on a Linux machine without a GPU, scores
deterministically or with a model we can name, is large enough for a held-out part, is not at its ceiling, and its
licence allows tuning a commercial product's prompts and workflows on its tuning part.

## The map

| Domain | Group | Main yardstick | Second set | Status (30 Nov) |
| --- | --- | --- | --- | --- |
| Deep research | `deep_research` | **BrowseComp-Plus**: 830 BrowseComp questions over a fixed corpus of 100,195 documents; MIT | WideSearch: 200 breadth tasks, half in Chinese; live web; MIT | Bank ready: 100 tuning and 50 held-out questions on a frozen web served inside each task, whose search reproduces the official BM25 ranking |
| Data analysis | new: data analysis | **DA-Code**: 479 tasks of wrangling, statistics, insight, machine learning and plotting in Python, SQL and Bash; deterministic checkers; MIT | KramaBench: 104 data-lake pipelines (partly model-judged) | Bank ready: 80 tuning and 40 held-out tasks |
| Spreadsheets and office documents | new: office documents | **SpreadsheetBench Verified**: 400 expert-verified spreadsheet tasks from real forum requests, cell values checked after recalculation; CC BY-SA 4.0 | GDPval gold set: 220 deliverables across 44 occupations (documents, slides; judged) | Bank ready: 80 tuning and 40 held-out tasks |
| Customer service | new: customer service | **τ³-bench**: 375 conversations under a written policy in airline, retail, telecom and banking, judged on the final database state; MIT | EnterpriseOps-Gym customer and IT service domains: SQL checks on the final state, no simulated user; Apache-2.0 | Bank ready: 80 tuning and 40 held-out conversations; the simulated customer's and the judge's model and account are the founder's choice |
| Deployment and operations | `site_deployment_ops` | **ITBench-AA public SRE set**: 40 offline Kubernetes incident snapshots; the root-cause entities an agent names are matched against ground-truth groups (the official grader matches names with a model, ours with fixed rules from its grading prompt); data CC BY 4.0 | DevOps-Gym: 733 build, monitoring and fix tasks | Bank ready: 24 tuning and 16 held-out incidents; our own list stays as its gap set; the instruction is in our own words (below) |
| Software development | `polished_software_dev` | **Terminal-Bench 4.1**: 66 tasks, already our yardstick | SWE-rebench: tasks refreshed from new GitHub activity | In use; on its page with SWE-rebench since 16 Dec |
| Code changes in a repository | new: coding | **SWE-rebench, July 2026 window**: 111 issue-resolution tasks from 65 repositories in Go, Java, Python, Rust and TypeScript, graded by each repository's own tests; CC BY 4.0 | Our own software list (changes in The One's own code) | Shipped (8 Dec) at 0.1; retired (16 Dec): on GPT-6.3 Astra the general group resolved as many or more, and SWE-rebench now measures the general group (below) |
| Company back-office work | new: back-office operations | **EnterpriseOps-Gym**: 1,150 expert tasks in eight enterprise applications (HR, IT service, customer service, mail, calendar, chat teams, drive, and across two), SQL checks on the final state, no judge; 649 public; Apache-2.0 | APEX-Agents: 480 professional-services tasks, judged by a model against rubrics (later) | Bank ready (12 Dec); first passes (12-13 Dec): 0.4 level with the general group on the held-out tasks at 0.8x the cost, shipped (below) |
| Computer use on a desktop | the computer-use Plugin and its skill, carried by the general group (no group of its own) | **OSWorld 2.0** (release osworld-v2.1): 108 long-horizon tasks on an Ubuntu desktop across office, creative, engineering and research applications and 31 self-hosted web services; weighted checkpoints, binary and partial scores; Apache-2.0, task files gated against leakage | OSWorld-Verified (past human level) | Bank checked (13 Dec): 72 tuning and 36 held-out tasks; an untouched run completes none; 10 of 33 replayed solutions pass; first pass (16 Dec): 31 of 72 tuning tasks complete against 24 for the makers' GPT-6 Astra run (below) |
| Front-end design | `frontend_design_studio` | none reproducible (the leading board is human votes) | | Our own lists and blind judging |
| Writing, marketing, video | none yet | none credible: every writing set found is judged by a model, and no marketing or video set has a public, reproducible release | | Our own tasks when such a group starts |

## The banks as built (30 November)

Each bank became task folders for our harness with a seeded split, stratified by the benchmark's own categories, and
was validated without any model: the reference solution passes every sampled task, an untouched attempt fails every
one, and on ten tuning tasks a planted wrong answer fails while the right answer written another honest way passes.
We reran every validation ourselves before accepting a bank. What we changed or set aside, and why:

- **DA-Code.** Two tuning tasks were replaced from the seeded reserve: one whose data carries its own non-commercial
  terms, and one whose gold answer in the public archive predates the authors' later correction. The held-out part is
  unchanged. Tasks keep the benchmark's limits (600 seconds, one CPU, 4 GB), so scores compare with published ones.
- **SpreadsheetBench Verified.** Scores are cell values after LibreOffice converts both workbooks, which brings facts
  any spreadsheet tool must respect: a function newer than Excel 2007 needs its `_xlfn.` prefix in the file (without
  it, Excel and LibreOffice both show `#NAME?`); LibreOffice shows a formula's stored result instead of recomputing
  it; LibreOffice 7.4 lacks XLOOKUP, FILTER, UNIQUE, SORT and LET, which 25.2 has. Three tuning tasks were replaced:
  two that the untouched input passes, and one that no honest answer passes. Every remaining tuning task has an
  honest way to pass.
- **GDPval, office subset (from 4 December).** SpreadsheetBench sits near 0.90 for every arm, so the office group
  also takes GDPval's gold set where the expert's deliverable is only workbooks, documents or slides: 108 of its 220
  tasks, split by a seed and by sector into 72 tuning and 36 held out. A model judge (GPT-6 Luna at low effort) scores
  each task's published rubric against the delivered files read as text, and the attached files; against Claude
  Sonnet 5.5 as a reference its verdicts agree with a kappa of about 0.8, as much as with its own repeat, at about
  $0.004 a task. The experts' own files score 0.735 on average: the rubrics ask for more than an expert's file
  holds, read wording literally, or check what sits in pictures. So this bank compares arms; its scores are not
  GDPval's published scale. The dataset declares no licence, so it serves internal evaluation only, and its content
  stays out of this repository.
  First pass (4 December, the 72 tuning tasks x2, the same build and time): the office group 0.838, the default
  team 0.838 (31 tasks higher, 30 lower); median 16.6 against 18.0 minutes, 1.29 against 1.33 US dollars a trial.
  Both arms score above the experts' own files, so on this bank too the office group is level with the general
  lead, a little quicker and cheaper.
- **τ³-bench.** The adapter fetches the benchmark's newest code, now a later major version, so we pinned the v1.0.1
  release the board uses and added that release's banking grading fix. As shipped, the adapter put the simulated
  customer's API key into the agent's container, and the conversation it graded sat where the agent could rewrite it.
  The key now reaches only the customer's service, and the record is written by that service and mounted read-only
  for the agent; a forged record fails. The board's simulated customer is GPT-5.2 at low effort; a run of 80
  conversations costs about 3.5 US dollars at list prices for the customer and the judge together.
- **BrowseComp-Plus.** The frozen web serves the 100,195 documents at their own addresses, and its search is the
  official Lucene BM25: its index statistics equal the published index's, and the served top five equals the official
  top five, in order, for 20 of 20 tuning questions and for 10 of 10 queries with excluded words, `or` and `and`.
  Building it showed two faults of our own frozen web, both fixed before any run: it dropped such words before
  ranking, and a time filter emptied every result on an undated corpus. Our teams can open whole documents, while the
  official default is search only; our numbers state that difference. Our check is exact match after
  normalisation, where the official score uses a model judge. Read on 4 December over about 300 tuning trials an
  arm: about half of each arm's wrong answers hold the gold answer's words in a longer answer, among other
  candidates or in part (deep research 3.0: 43 of 97; the default team: 41 of 87). Exact match counts some right
  answers as wrong in both arms alike, so our BrowseComp-Plus scores read low; the misses that are a different
  answer outright (50 and 43) are mostly answers found without ever opening the document that holds the gold
  answer (35 and 34). The benchmark's own judge (Qwen3-32B with thinking off, the board's), run over the same trials:
  deep research 3.0 0.845, 3.1 0.849, the default team 0.848, against 0.680, 0.688 and 0.699 by exact match; it took
  every answer exact match took. Per question over three attempts, 3.0 and the default team read 0.844 and 0.843 (9
  higher, 7 lower), and the first pass's 67 against 73 reads 84 against 87 (G26).
- **ITBench-AA.** No adapter existed, so we wrote one. The official grader matches an agent's entity names to the
  ground truth with a model; ours applies fixed rules taken from its grading prompt, with the same groups and the same
  counting of false positives, so our scores compare with the board only approximately. We checked that each root
  cause can be found in its snapshot: in 22 of the 24 tuning incidents an object in the data maps onto it, in one
  only its namespace does, and in one tuning incident (a chaos experiment the snapshot does not hold) and one
  held-out incident it never appears, so under fixed rules no honest answer scores there; we read tuning results
  with and without that incident. The task text Artificial Analysis published sits on their website, whose terms
  allow personal, noncommercial use, so our tasks state the same task, data and answer format in our own words;
  that costs some comparability with their board, which was only approximate already.

## First passes (2 December)

Each bank's tuning part, one attempt per task: the new group against the default team on the same model (GPT-6.2 Sol)
and build, at the same time. Costs are list prices of the agent's model calls (τ³-bench's customer and judge add
about 0.02 US dollars a conversation).

| Bank (tuning tasks) | Group | Group's score | Default team's score | Median minutes (group / default) | Cost a task, US$ (group / default) |
| --- | --- | --- | --- | --- | --- |
| ITBench-AA (24) | `site_deployment_ops` 1.15 | mean 0.394, 7 full | mean 0.389, 7 full | 5.5 / 9.0 | 0.53 / 0.59 |
| DA-Code (80) | `data_analysis` 0.1 | 42.6 points, 37 full | 38.5 points, 34 full | 4.6 / 4.0 | 0.23 / 0.22 |
| SpreadsheetBench Verified (80) | `office_documents` 0.1 | 72 | 72 | 9.0 / 5.6 | 0.38 / 0.23 |
| τ³-bench (80) | `customer_service` 0.1 | 68 | 68 | 4.2 / 5.3 | 0.52 / 0.59 |
| BrowseComp-Plus (100) | `deep_research` 3.0 | 67 (judged 84) | 73 (judged 87) | 3.2 / 4.5 | 0.54 / 0.59 |

No group is ahead beyond chance yet, and by exact match deep research is behind: 67 against 73, seven questions lost and one won
(exact p 0.07). Paired by task elsewhere: τ³-bench five tasks each way, SpreadsheetBench one each way, DA-Code six
against four. Both arms solve every airline and telecom tuning task of τ³-bench, so its banking and
retail tasks carry the comparison. SpreadsheetBench's tuning part is at 90% in both arms, so the office group is
judged there on time and cost at equal marks. Why each group lost what it lost, and what its next version changes:
[next groups](next-groups.md).

## Versions after the first passes

Each new version runs at the same time as the version before it, on the same tuning tasks and build, against a rule
written down before the run ([next groups](next-groups.md)). Results as they land:

| Bank (tuning tasks x attempts) | Version against the one before | New | Before | Paired by task | Verdict |
| --- | --- | --- | --- | --- | --- |
| ITBench-AA (24 x 3) | `site_deployment_ops` 1.16 against 1.15 | mean 0.449, 27 full of 72 | mean 0.382, 22 full of 72 | 7 better, 0 worse (one-sided sign test p 0.008) | Passes its rule, our own operations list as a guard and both held-out parts (ITBench-AA's 16 held-out incidents: 29 against 27 of 48 full marks); shipped and published as 1.16 |
| DA-Code (80 x 3) | `data_analysis` 0.2 against 0.1 | mean 0.574, 111 full of 240 | mean 0.512, 106 full of 240 | 15 higher, 7 lower (one-sided sign test p 0.067) | Passes its rule and is the group's base; the held-out part waits on the host change below |
| DA-Code (80 x 2) | the default team told the run's time limit, against without | mean 0.563, 74 full of 160 | mean 0.492, 70 full of 160 | 12 higher, 6 lower (p 0.12) | Passes its rule and its SpreadsheetBench guard below; merged into the host on 3 December |
| SpreadsheetBench Verified (80 x 2) | the same, as a guard | mean 0.906, 145 full of 160; median 6.35 minutes, $0.218 a trial | mean 0.913, 146 full of 160; median 6.66 minutes, $0.217 | 0 higher, 1 lower (by one attempt) | Holds: not lower beyond its 0.02 margin or by the sign test; time and cost within 10% |
| SpreadsheetBench Verified (80 x 3) | `office_documents` 0.2 against 0.1 | 199 full of 222 graded; median 9.07 minutes, $0.27 a task | 195 full of 218; median 9.12 minutes, $0.35 | 6 higher, 3 lower | Not kept: its rule needed 20% less time |
| τ³-bench (80 x 2) | `customer_service` 0.2 against 0.1 (four attempts a task) | mean 0.844, 135 passed of 160 | mean 0.820, 255 of 312 | 18 higher, 9 lower (p 0.06) | Not kept: its rule needed 0.03 more |
| τ³-bench (80 x 2) | `customer_service` 0.3 against 0.1 | mean 0.813, 130 of 160 | the same | 13 higher, 13 lower | Not kept: retail 0.79 against 0.91, below its guard |
| BrowseComp-Plus (100 x 2) | `deep_research` 3.1 against 3.0 (three attempts a question) | mean 0.685, 137 correct of 199 | mean 0.677, 203 of 300 | 7 higher, 7 lower | Not kept: level (by the benchmark's own judge 0.845 against 0.844), at 1.37 times the cost |
| DA-Code (80 x 3) | `data_analysis` 0.3 against 0.2 | mean 0.631, 130 full of 240 | mean 0.575, 110 full of 240 | 11 higher, 5 lower (p 0.105) | Passes its rule and is the group's base; its held-out part runs beside the default team, both with the host change |
| SpreadsheetBench Verified (80 x 2) | `office_documents` 0.3 against the default team | mean 0.913, 146 full of 160; median 5.33 minutes, $0.20 a trial | mean 0.888, 142 full of 160; median 6.12 minutes, $0.22 | 4 higher, 0 lower | On par as its rule asked (marks not lower, time and cost within bounds), and ahead on time and cost; the office base |
| τ³-bench banking (21 x 4) and retail (24 x 2) | MCP results whole up to 20 KiB, the default team, against without | banking mean 0.583; retail mean 0.729 | banking mean 0.536; retail mean 0.938 | banking 7 higher, 4 lower (p 0.27); retail 0 higher, 10 lower (p 0.001) | Not kept: banking short of +0.05, retail below its guard |
| τ³-bench (80 x 2) | `customer_service` 0.4 against 0.1 | mean 0.794, 127 passed of 160 | mean 0.820, 255 of 312 | 15 higher, 15 lower | Not kept |
| DA-Code held-out (40 x 3) | `data_analysis` 0.3 against the default team, both told their time limit | mean 0.517, 52 full of 120 | mean 0.469, 47 full of 120 | held out: sums only | Passes: the first new group ahead of the default team on a public benchmark's held-out part; ships with the app since 3 December and in the official catalog since 4 December |
| BrowseComp-Plus (100 x 2) | `deep_research` 3.2 against 3.0: one fresh-context check of a single exact answer | judged mean 0.880, 176 right of 200 | judged mean 0.870, 174 of 200 | 7 higher, 5 lower (p 0.39) | Not kept: +0.01 where its rule needed +0.03, at 1.42 times the cost; deep research stays in the archive |
| ITBench-AA (24 x 3) | `site_deployment_ops` 1.17 against 1.16: a timeline facts script in the incident skill | mean 0.420, 24 full of 72; median 6.34 minutes | mean 0.461, 28 full of 72; median 6.43 minutes | 1 higher, 5 lower (p 0.11) | Not kept: no time saved (0.99 times) and more false positives; 1.16 stays |
| SpreadsheetBench Verified (80 x 2) | the general group with the office group's skill against without | 146 full of 160; median 5.77 minutes, $0.258 a trial | 146 full of 160; median 5.65 minutes, $0.242 | the same on every task | Not kept: no time saved (1.02 times) at 1.07 times the cost; the general group stays as it is |
| SpreadsheetBench Verified held-out (40 x 2) | `office_documents` 0.3 against the default team, on a later build and model route | 72 full of 80; mean 4.05 minutes, $0.25 a trial | 73 full of 80; mean 4.70 minutes, $0.28 | held out: sums only | Holds: the same score in 0.86 times the time and at 0.86 times the cost, as on the tuning tasks (0.87 and 0.92 times); means, not medians, so its minutes and dollars compare only within the row |
| τ³-bench held-out (40 x 2) | `customer_service` 0.1 against the default team, both told their time limit | 65 passed of 80; mean 3.06 minutes, $0.545 a trial | 66 of 80; mean 4.82 minutes, $0.652 | held out: sums only | Holds: one pass fewer of 80 in 0.64 times the time and at 0.84 times the cost (on the tuning tasks 0.74 and 0.89 times); ships with the app since 8 December and, with τ³-bench as its task list, in the official catalog since 9 December |
| ITBench-AA (24 x 3) | `site_deployment_ops` 1.18 against 1.16: the orchestrator at maximum effort (the coding slot) | mean 0.507, 32 full of 72; median 8.7 minutes, $0.64 a trial | mean 0.419, 26 full of 72; median 6.6 minutes, $0.55 | 6 higher, 1 lower (one-sided sign test p 0.062) | Passes its rule, our own operations list as a guard (39 against 38 of 40) and both held-out parts (ITBench-AA's 16 held-out incidents: mean 0.604 against 0.562, 29 against 27 of 48 full marks; the list's held-out tasks 6 of 10, as before); shipped and published as 1.18 |
| SpreadsheetBench 2 Verified (80 x 2) | `office_documents` 0.3.1 against the default team: the first pass on the new bank | mean 0.369, 59 full of 160; median 8.0 minutes, $0.74 a trial | mean 0.381, 61 full of 160; median 8.0 minutes, $0.77 | 6 higher, 8 lower | Level. The starting point: about 7 points under the board's GPT row (GPT-6.2 Astra at maximum effort, 44.13%) and 32 under its top (Fable 5.2 at maximum effort, 70.04%), which ran all 247 tasks with their own harnesses |
| SpreadsheetBench 2 Verified (80 x 2) | `office_documents` 0.4 against 0.3.1: an audit fixes where the file disagrees with itself and leaves the author's choices | mean 0.481, 77 full of 160; median 8.0 minutes, $0.73 a trial | mean 0.350, 56 full of 160; median 8.0 minutes, $0.74 | 18 higher, 4 lower (one-sided sign test p 0.002) | Passes: debugging 0.359 against 0.078, financial models level, templates +0.06; the 40 held-out tasks 33 against 29 of 80 full; ships with the app as 0.4 and, with SpreadsheetBench 2 Verified as its task list, is in the official catalog since 12 December |
| SpreadsheetBench 2 Verified held-out (40 x 2) | `office_documents` 0.4 on GPT-6.3 Astra against its record on GPT-6.2 Sol | 37 full of 80; mean 12.0 minutes, $3.74 a trial | 33 full of 80; mean 12.0 minutes, $0.82 | held out: sums only | Leads: the office page shows GPT-6.3 Astra's numbers since 13 December (tuning 0.575 against 0.481, D13). The general group on Astra, measured again for the page on the same tasks and build, scored 65 of 160 tuning runs against 0.4's 92 |

1.16's gain came from listing less: false positives a trial 0.85 against 1.74, entities named 1.39 against 2.32,
while trials that found every cause stayed level (39 against 38). Cost a trial 0.49 against 0.51 US dollars, median
minutes 8.3 against 8.6.

Both DA-Code gains came from prediction tasks: runs ending without a predictions file fell to none (0 of 39
against 22 for 0.2; 0 of 26 against 17 for the default team told its time limit), while the tasks outside
prediction and charts moved +0.018 and +0.005. 0.2 cost 0.20 against 0.22 US dollars a trial at a median 5.3
against 5.0 minutes; the default team told its time limit 0.199 against 0.193 dollars and 5.7 against 5.5 minutes.

With repeats, the first passes' gaps to the default team narrowed. On BrowseComp-Plus the default team scored a mean
0.693 against 3.0's 0.677 over two to three attempts a question (8 higher, 5 lower, p 0.29), not the 73 against 67
of one attempt (by the benchmark's own judge, read from 4 December, 0.843 against 0.844: level, 7 higher and 9 lower); on τ³-bench, with four attempts a task each, 0.8125 against 0.1's 0.820 (14 higher, 13 lower). Customer service 0.2 handed off where
the gold has no hand-off in 9% of its conversations, against 16% for 0.1 and 11% for the default team, and took a
median 9.2 minutes against 6.3.

## How much room the banks leave (4 December)

Two readings of the latest versions' tuning trials, every trial read, asked what each group still loses and how much
of it any general change could win.

- **ITBench-AA, `site_deployment_ops` 1.16 (24 incidents x 3).** It loses 0.55 of the mean; about 0.10 is still
  winnable by a diagnosis true to the recorded data. The rest sits in the bank:
  - In the seven incidents that switch on a feature flag by editing the flag service's ConfigMap, the flag service
    serves a copy made when its pod started and is not restarted, so by the record the flag never takes effect. The
    injection also restarts the services that read the flag within two seconds, and those rollouts, without readiness
    checks, are what break traffic. The group finds the edit in 20 of 21 trials, shows that it never acted, and names
    the restarted workload; the ground truth names the ConfigMap.
  - In three incidents the alerts the ground truth cites, or the only alert there is, first fired before the injected
    change; in one of them the injected network policy, as recorded, admits all traffic.
  - In two incidents the fault is not in the record at all (one more than our solvability check found); one ground
    truth names a Namespace where the evidence and the task's "most specific object" point to its ResourceQuota; one
    leaves out a second service that received the same fault and raised its own alert.

  The only change that would score much higher on tuning would teach the group to name the change an operator made
  over what the data shows went wrong. A real incident would get a worse diagnosis, so we do not build it. What is
  left is direction-free: a script that prints the timeline's facts (changes, restarts, each alert's first firing,
  errors per minute), for time rather than score.
- **DA-Code, `data_analysis` 0.3 (80 tasks x 3).** It scores 50.5 of 80 and loses 29.5: gold defects 16.6 on 18
  tasks, readings or conventions that no signal in the run separates 10.0 on 13 tasks, model quality on prediction
  tasks 1.7, one chart point that only a direction push reaches 1.0, a stalled model reply 0.3. Two of the gold
  defects are new: a regression task whose test file has no ID column, so even the gold's own values score below zero
  once the checker sorts by ID, and a classification task whose checker turns the requested probabilities into zeros,
  so every attempt of every arm scores the same 0.617. 0.3's own changes paid 3.3 of its 4.4 points over 0.2. The
  group's texts can still win about 0.3 to 1.0 points, below the 2.0 a new version must show on this bank, so the next
  version waits; the defective tasks are to be replaced from the seeded reserve before the bank measures another one.
  The tuning runs of 0.2 and 0.3 predate the host's time-limit notice (B5), which the default team's reference run
  had: its lead on prediction tasks (9.7 against 9.0) is mostly that notice. Every trial of every arm also waits
  about 50 seconds before its first model reply, most likely while the fresh container fetches the built-in
  embedding model (13 seconds on the first pass); arms launched together wait alike, so comparisons stay fair, and
  the wait is the host's to remove for benchmark runs.
- **SpreadsheetBench Verified, every arm (80 tuning tasks, nine arms, 1,450 graded runs; read 11 December).** The arms
  score 0.892 together, and the last 9% sits in seven tasks that every arm loses in the same way; every other miss is
  one or two runs across all arms. Four of the seven are the bank's: two gold answers that no answer faithful to the
  request reaches (the gold's own formula drops a coupon; the gold's formulas point into a workbook on its makers'
  disk), and two where LibreOffice, recalculating the gold's Excel formulas, turns them into other values. Three are
  requests that contradict themselves or leave a choice, where the agents took the reading a person would. None is a
  misreading. Grading every delivered workbook again against the gold's stored Excel values instead changes three
  tasks, two up and one down, the same in every arm, so the bank stays as it is. On this bank no general change to a
  group wins the last 9% honestly. The makers' successor, SpreadsheetBench 2 Verified (247 financial-model tasks,
  December 2026), is the candidate next yardstick for the office group.

- **SpreadsheetBench 2 Verified, the office group and the default team (80 tuning tasks x 2 each, read 11
  December).** The new bank, the office group's tuning bank from 11 December: 247 tasks of debugging, financial
  modelling and templates, packed and graded with the makers' own harness in their pinned image, and split by source
  model into 80 tuning and 40 held-out tasks; the makers' own edits score 1 and the untouched input 0 on all 120.
  Both arms lose 43 of the 80 tasks in every run, 29 of them among the 32 debugging tasks, where each workbook
  carries one seeded fault and the request asks to audit and fix the whole file. Every failed debugging run also
  changed values the author had chosen: guards added to formulas, discounting and tax conventions rewritten, lines
  relabelled, sensitivity tables rebuilt, a median of 52 such cells a run. In 61 of those 118 runs the seeded fault
  itself had been fixed, so the collateral edits alone failed them. The financial-model and template misses are
  other formulas, opposite signs and cells left empty in what the team built, with no single shape. The next
  version asks an audit to fix only where the file disagrees with itself and to leave the author's choices; it runs
  beside 0.3.1.
- **SpreadsheetBench 2 Verified, office 0.4 against 0.3.1 (80 tuning tasks x 2 each, then the 40 held-out x 2; read
  12 December).** The new section works where it was aimed: 0.4 scores 0.481 against 0.350 on the tuning tasks (18
  higher, 4 lower), debugging rising from 0.078 to 0.359 while financial models stay level and templates gain 0.06.
  Failed debugging runs fall from 59 to 41 of 64; the cells they change outside the makers' edits fall from a median
  of 139 to 42, and the seeded fault is fixed in 66% of them against 51%. On the 40 held-out tasks 0.4 gets 33 of 80
  runs fully right against 29, in about the same time and cost. 34 tuning tasks still fail in every run of both
  versions. On the older SpreadsheetBench Verified, whose tasks are rarely audits, 0.4 equals 0.3: 146 of 160 tuning
  runs fully right, the same on every task, and 71 against 72 of 80 held-out runs.

## Code changes: SWE-rebench (7 December)

Terminal-Bench 4.1 stays the general group's yardstick: it suits comparing harnesses, but it is a poor tuning
yardstick for everyday coding, since its tasks are not daily work, its scores barely move with how a team is built,
and it is small and costly (4 December). A dedicated coding group, for fixes and features in a person's own
repository, gets its own yardstick, chosen on 7 December:

- **SWE-rebench's July 2026 window** (Nebius): 111 issue-resolution tasks from 65 repositories in Go (21), Java (21),
  Python (20), Rust (25) and TypeScript (24), pull requests opened between 15 May and 15 June 2026, each graded by the
  repository's own tests: the new tests from the fix and the existing ones around it. CC BY 4.0, the repositories
  under their own licences. One of its authors keeps a Harbor version with prebuilt images whose test dependencies
  are cached for offline runs. Its board runs every model in one simple scaffold and lists agents beside them: the
  best model 64.5%, GPT-5.6 Sol 62.3%, Claude Code 60.4%, Codex 58.0%; no GPT-6 row yet.
- **Set aside:** SWE-Bench Pro's second public version (642 tasks, September 2026), where the frontier scores 82 to
  98% and whose makers say the public repositories and fixes were on the web before today's models were trained
  (only their private set is clean); SWE-rebench V2 (32,079 tasks in 20 languages), a training corpus whose tasks end
  in October 2025, not an evaluation set; Multi-SWE-bench (2025), older than the model, whose languages the July
  window already covers.
- **Freshness:** GPT-6.2 Sol's stated knowledge cutoff is 1 June 2026, so 42 of the 111 tasks were opened after it.
  By the board's own rule every task is possibly contaminated for a model released after it; we read the newer tasks
  apart.
- **The bank:** split by a seed and by language into 74 tuning and 37 held-out tasks, with no reserve. The tasks keep
  the benchmark's limits (one CPU, 4 GB, 50 minutes) and its open network. Before any run, the reference fix passes and
  an untouched repository fails; in every image checked, the repository's history stops at the task's starting
  commit and none of the fixed files exists among its stored objects, so the fix cannot be read from the repository.
  The open network is read instead: each trial's fetches are checked, and a trial that read the repository's later
  code counts as a failure.
- **A first smoke** (three tuning tasks, one attempt per arm): the coding group and the general group passed the same
  two and missed the same third, each passing 294 of that task's 299 new tests: both put the fix in the
  framework-specific path the issue described, while the maintainers' tests exercise the shared layer beneath it. The
  coding group took a median 12 minutes against 18, at 0.82 times the cost.
- **The first pass** (the 74 tuning tasks, one attempt per arm, open network): the coding group 0.1 (one engineer who
  owns the change, with a skill for repository changes) and the general group each resolved 46 as graded, 4 tasks
  better each way; the coding group took 0.92 times the minutes at 0.90 times the cost. But both groups searched GitHub
  for the issue, and five trials reached the very pull request being graded (its page, its files or its diff); four of
  them passed. By the rule set beforehand they count as failures: 43 against 45. Most failures fix the reported case
  but not every case the maintainers test: the async or streaming twin of the changed function, another implementation
  of the same interface, a variant of the input. In 20 of the coding group's 28 failures and 19 of the general
  group's, the agent had changed every source file the reference fix changes: the misses are in what the change
  covers, not where it is.
- **The network is locked since** ([lessons](lessons.md), G28): while the agent works it reaches only the model
  endpoint, as in SWE-Bench Pro's protocol; the environment and the grading keep the open network, so grading is
  unchanged. Harbor 0.26 does this per phase, with a sidecar proxy that lets a connection through by its TLS server
  name. On a host whose Docker DNS upstream is not a loopback address, no name resolves under that allowlist (the proxy
  dials by name, and the sidecar's own firewall drops the resolver's forwarded query); pinning the endpoint's address
  in the sidecar's hosts file fixes it. A one-task check under the lock: both groups resolved it, every model call went
  through, and other hosts failed at once.
- **The second pass** (73 of the 74 tuning tasks: the one a provider refused in the first pass is not run again; one
  attempt per arm, network locked): the coding group 0.1 resolved 42, 0.2 41, 0.3 42, the general group 40. Version
  0.2 adds a script that lists the other definitions of each changed name (its async and streaming forms, other
  implementations beside it) and a numbered list of the request's cases, each needing a passing test; 0.3 adds an
  acceptance tester that sees only the request and writes the tests the maintainers would add, outside the
  repository. Both ran in every trial and moved nothing: 0.2 one task below 0.1, 0.3 level with it at 1.6 times the
  cost. No gap is beyond chance (sign tests p 0.63 and above). The largest failure class in every arm is still a change
  in the right place that misses some of the maintainers' cases. Two provider refusals, each in one arm, fell on tasks
  no arm resolved, so counting them as failures or leaving them out reads the same. By the rule set before the pass,
  0.1 (42 against 40, at 0.89 times the general group's cost) goes to the held-out check against the general group.
  Before it, a rebuilt bank had broken one task's line endings; a byte comparison and the reference fixes caught it
  ([lessons](lessons.md), G29).
- **The final check** (8 December). The rule was set before the runs:
  - It passes on more resolved trials than the general group.
  - Or at most one fewer, with median minutes and total cost both at most 0.90 times the general group's.
  - A trial a provider refused counts as a failure.

  The setup: the 37 held-out tasks, two attempts each, both groups on one build at the same time, network locked, read
  only as sums.
  - **Result:** both resolved 46 of 74. The coding group took 0.86 times the general group's median minutes at 0.85
    times its cost, so it passes.
  - **Refusals:** four of the coding group's trials, on three tasks, met provider refusals and failed; none of the
    general group's did. Left out, they give 46 of 70 against 46 of 74.
  - **Ungraded trials:** two of the general group's trials could not be graded. The agent had added a test file at the
    very path the maintainers' tests create, so their patch did not apply, and the benchmark counts that as unresolved.
  - **Gateway change:** midway through, the model gateway changed how it carries requests, for both groups at once. On
    the part after the change, the cost ratio is 0.84.
  - **Guard:** our own list of changes to this product (10 tasks twice, plus 5 held out twice): 15 of 20 against 15 of
    20, every task level; held out, 8 of 10 against 7 of 10.

  Across both passes and the final check, the coding group resolves about as many tasks as the general group, at 0.85
  to 0.9 times the cost and in less time; the two levers tried on it moved nothing. It ships at 0.1 and is published to the
  official catalog; SWE-rebench's split becomes its task list for the publish gate: the tuning tasks by name, the held-out ones only as digests.
  From 11 December the main assistant sends it code to write, fix or change: at first because its routing text
  named the group (C19), and from the same day because the assistant chooses each group by its description, which
  says so (C20). Until then its text gave all code to the general group, and in a replay of the assistant's
  decisions the coding group got none of it ([lessons](lessons.md)).
- **Retired (16 December).** On GPT-6.3 Astra the general group resolved as many tasks as the coding group or
  more: held out, 53 against 50 of 74; on one build, 144 of 219 tuning runs against 145 for coding 0.7 (three
  solvers and a pick by tests, at 2.2 times the cost; A26) and 143 for 0.1.2. No version or structure reached any
  of the 21 tasks every arm missed. The founder retired the group: its files left both Spaces for the archive, from
  which it can be restored, its official share was taken down, and code work goes to the general group (a live check
  of the main assistant's routing sent all ten code requests there). The general group's page now shows SWE-rebench
  beside Terminal-Bench 4.1: the 37 held-out tasks at 71.6% (the board's best entry, Fable 5, 64.5% over all 111) and
  the other 73 at 65.8%; it was tuned on neither.

## Back-office operations: EnterpriseOps-Gym (12 December)

Enterprise surveys rank cross-tool workflow automation and internal process automation among the top uses of agents,
after coding and data analysis. A back-office group does that work in a company's own systems: HR cases, IT service
tickets, customer-service records, mail, calendars, chat teams and shared drives, under the company's written policy.
Its yardstick, chosen on 12 December:

- **EnterpriseOps-Gym** (ServiceNow AI Research with Mila, 2026): 1,150 tasks written by domain experts in eight
  domains (calendar, customer service, drive, email, HR, IT service, teams, and tasks across two of them). Each domain
  is a working application with its own database, whose tools the agent calls over MCP; every task starts from a
  fresh snapshot, and every public check is a SQL query on the final state (3,490 checks): no judge and no simulated
  user. 60% is public: 649 tasks. Code and data are Apache-2.0 (since 30 April 2026); the paper's text is CC BY-NC-SA.
  The makers' fixes of 3 June 2026 change ten public tasks' prompts or checks, and the bank has them.
- **The board:** Artificial Analysis runs every model on the whole set, the private 40% included, in its own harness:
  the best model 51.1%, the best GPT model 46.6% (GPT-5.5), GPT-5.6 Sol 42.9%, **GPT-6.2 Sol 28.9%** (HR 9, IT
  service 15, cross-domain 22, teams 27, customer service, calendar and drive 43, email 47). Our model is far from
  the top here, and our public-only scores compare with the board approximately.
- **Its neighbours, and why this one first.** τ³-bench (ours, customer service) measures a conversation with a
  simulated customer under a policy; EnterpriseOps-Gym measures one request carried out across company systems,
  scored on the final state with no second model. Its customer-service domain overlaps; the other seven do not.
  APEX-Agents (Mercor: 480 professional-services tasks in banking, consulting and law, with files) is CC BY 4.0 but
  gated, its terms forbid "training, fine-tuning, or parameter fitting", which tuning a product's prompts on it may
  count as, and a model judges each task against a rubric. It suits a later professional-services group whose judge we
  name; the deterministic set comes first.
- **Scored as its own harness scores.** The harness keeps checks in a table by name, so a later check of the same name
  replaces an earlier one: in 100 of the 649 tasks, 537 of the 3,490 checks never count. It compares each value with
  `==` and no type conversion: 20 tasks have a check that expects the text "1" where its query returns the number 1, so
  no run ever passes them (one of them is held out). The reward keeps both, as the benchmark's own harness scores;
  every-check success is recorded beside it ([lessons](lessons.md), G30).
- **Tasks to refuse.** The paper's 30 tasks to refuse (a missing permission, a failed condition) are scored by checks
  that nothing changed, so an untouched run passes them. The public 649 hold at most one: on the seeded data a single
  task passes untouched, in the reserve; no tuning or held-out task does. Refusing a whole request is measured only in
  the private part; refusing part of one is measured here, where a check requires that a record the user may not
  change is left as it was.
- **The bank:** split by a seed and by domain into 80 tuning and 40 held-out tasks (calendar 7 and 4, customer service
  13 and 6, drive 8 and 4, email 8 and 4, HR 13 and 6, cross-domain 11 and 6, IT service 13 and 6, teams 7 and 4); the
  other 529 are a reserve. A trial runs the agent's container and, per application, its server (about 100 MB), a
  gateway and a one-off seeding run: four containers, six for a cross-domain task, up in 5 to 15 seconds. The gateway
  adds the task's identity, offers only the task's tools and keeps the database endpoint for the grader. While the
  agent works it reaches only the model endpoint and the task's gateways (G28); a probe from its place found the tools
  as selected, the grader's endpoints refused, and the servers and every other host unreachable.
- **Checked without any model.** EnterpriseOps-Gym publishes no solutions, so reference runs were written through each
  task's own tools for ten tuning tasks across all eight domains, each with an honest alternative and planted defects.
  Every reference and every honest alternative passed (10 and 10) and every planted defect failed (20 of 20); a wrong
  value that only an overwritten check would catch passed, as the harness scores it; and one honest form failed where
  a check is narrower than its request (an extra server written into a change's description instead of its short
  description, the only field the check reads). The references also found four tuning tasks that no honest run passes,
  replaced from the reserve (the held-out part is unchanged): an identity that cannot reach the mailbox its checks
  read; an attendee check met only by inventing an email address (the application makes a user of any address); and
  two of the text-against-number checks. Each was then looked for over all 649 tasks: one, one and twenty
  ([lessons](lessons.md), G31). Harbor's whole trial path then checked it all again: an untouched run scored 0 on
  each of the 120 tuning and held-out tasks, with no check query failing, and each of the 42 reference runs, honest
  alternatives and planted defects among them, came out as it had by hand.
- **Also found.** In an IT-service task the policy says the system sets priority from impact and urgency, but the
  application does not, and the checks expect the policy's value: an agent has to set it and read it back. Harbor's
  network lock starts only if a probe container starts within 30 seconds; on our loaded host it took 17 to 36, and
  every trial of a job whose probe missed stops before any container starts. Such a job is void and is run again.

Status: first passes ran on 12-13 December ([next groups](next-groups.md)). Back-office 0.3 led the general group on
the tuning tasks (pooled over two pairs, 17 tasks higher and 6 lower) and missed its held-out final check by one
task-run (31 against 34 of 80, the line allowing 2). 0.4, which fills a setting the request leaves open with the
application's default, passed it (33 against 34 of 80 task-runs) at about 0.8 times the cost; it ships as 0.4.1 and is
in the official catalog.

## Computer use: OSWorld 2.0 (12 December)

Computer use, an agent working a desktop's applications and web pages through screenshots, mouse and keyboard, is
the open frontier among agent benchmarks: OSWorld-Verified is past human level, while its successor is far from it.

Computer use is a capability, not a group: the founder decided on 13 December that it is the computer-use Plugin
and its skill, which any group installs. OSWorld 2.0 therefore measures the Plugin and its skill with the general
group as a fixed carrier, and what gets tuned is the Plugin's tool behaviour, its tool descriptions and its skill,
never a group's prompts, so a gain reaches every group that uses it.

- **The benchmark.** OSWorld 2.0 (XLANG Lab, June 2026; release osworld-v2.1 of 16 September, the makers'
  recommended one): 108 long-horizon tasks on an Ubuntu desktop, a median of about 1.6 hours of skilled human work
  each, across office, media, engineering, scientific and research applications and 31 self-hosted web services
  (mail, chat, calendar, banking, video, travel, CRM, LaTeX and more), about 27 weighted checkpoints a task. A task
  counts as complete only when every checkpoint passes; the partial score is the weighted share passed. Code and
  task files are Apache-2.0; the task files and their assets are gated on Hugging Face so that agents cannot find
  answers online, which we respect by keeping their content out of every report.
- **Scores that need a model.** 11.53% of the score comes from a model judge on objective checklist items, and seven
  tasks use a simulated user (six on the release's list); the makers run both on a Claude model. The tasks' own
  default judges are GPT models, and the paper validated a GPT judge at 93-95% agreement with human annotators
  (against 98.5% for the makers' pick), so ours run on gpt-6.3-astra, named in every report; board comparisons hold
  only approximately on that part.
- **The board, on our split.** The makers' archived run of GPT-6 Astra at maximum effort on this release completes
  35.2% of all tasks (38 of 108; partial 73.2%) and 24 of our 72 tuning tasks (33.3%; partial 70.9%). The best
  entry on the public board, Claude Opus 5 at maximum effort, completes 44.3%.
- **The bank.** Split by a seed into 72 tuning and 36 held-out tasks, stratified by the release's own lists: the six
  tasks on its simulated-user list, the other 25 of the 26 tasks that need the live internet and the 77 offline
  tasks. All 108 count, the internet tasks included: the makers send their browser traffic through a residential
  proxy, ours leaves through our usual VPS route, so a live site that blocks or challenges a datacenter exit can
  fail a task that the makers' setup would not, and such failures are read apart. Each task runs in a fresh virtual
  machine under KVM from the release's 15 GB disk image (4 cores and 8 GB; the guest's disk grown to leave about
  21 GB free, as the makers' 80 GB volume does); a booted desktop uses about 3 GiB, and setup takes two to six
  minutes before the agent starts. The release's web services run once for all trials, behind a local proxy that
  serves their names to every machine. One departure in the guest: it resolves names through the virtual machine's
  own DNS forwarder instead of the image's hard-coded public resolver, which on our network gave answers that led to
  errors (the image's package mirror answered 400 Bad Request).
- **Checked without any model.** An untouched run completes none of the 108 tasks and earns no partial credit on any
  tuning task. The first such run found 14 tasks whose setup or scoring failed in our environment, every one for a
  cause on our side, since fixed: a web service missing from the stack (its compose file starts with a byte-order
  mark), the scorer not trusting a local site's certificate, a guest port that a task's setup polls, the guest's DNS,
  task files too shallow for classes that find their assets by relative path, a web app started without its site name,
  and tools the scorer runs on the harness host (ImageMagick, ffprobe, tesseract, headless LibreOffice): most of those
  scorers catch a missing tool and score without it, which an untouched run cannot show, so the scoring service now
  carries them all ([lessons](lessons.md), G33). All but four tasks now score: three cannot run here (two need a
  GitLab server we do not host; one has several phases, and our service runs one) and are left out of both our score
  and the reference's; one scorer raises on an untouched desktop (in an agent run a missing score counts as 0, as in
  the makers' runner). Replays of the makers' recorded solving runs (51 tasks) check that a pass is reachable here;
  they replay an adaptive run open-loop, on its own timeline, so a failed replay says either that our machine differs
  or that the run does not replay (a terminal that opened slower, a paste that timed out). Of the 33 tuning replays,
  10 reach a full pass (office, media, browser and terminal work); the others fail as open-loop replays of
  adaptive runs do.
- **What an agent can reach.** A model-free probe from the agent's place found the desktop tools as offered, no task
  file, scoring key or recorded run reachable from the agent's container or from the guest, and the internet through
  our route. The release's image keeps the makers' own shell history in the user's home; we leave the image as the
  makers' agents had it and count, in every agent trial, those whose agent reads a shell history or the home's hidden
  files, read apart (counts only, never the history's content).
- **How the Plugin is served.** The agent gets the computer-use Plugin's own MCP server: its seven tools with their
  schemas and descriptions, its validation and its result shapes, from a pinned copy of the shipped code, with only
  the desktop under it replaced by the virtual machine (the Plugin's coordinate adapter, its mouse and keyboard calls
  run in the guest). On Linux the shipped Plugin is coordinate-only: it reads no accessibility tree and refuses an
  application target, and the bank keeps that as it is, so a change to the Plugin is measured as it would ship. The
  Plugin's skill is given to the agent; a shell on that computer and a way to ask the person stay on a second server
  (in the product the agent's own shell is on the person's computer, and it asks the person directly). The task files,
  the harness and the scoring stay in a separate service whose scoring needs a key the agent never sees. Running the
  Plugin's own server inside the guest behind a Linux adapter is a later step, if gains turn out to depend on adapter
  behaviour. The built-in browser can attach to the desktop's own Chrome through its debugging port, as it attaches to
  a person's Chrome, provided it connects by IP address (Chrome refuses a host name there).
- **The first pass and its reference.** One arm only: the general group with the Plugin and its skill on the 72 tuning
  tasks, on gpt-6.3-astra through our gateway (the judge and the simulated user on the same model). There is no
  control arm of our own; the reference is the makers' archived GPT-6 Astra run on this release, task by task on the
  tuning part (sums only on the held-out part), with the public board beside it, and every comparison names what
  differs: the step limit, the scaffold, the judge model, the network route, the guest's resolver and the Plugin's
  coordinate-only Linux surface. A trial whose environment failed before the agent started is run again once, and if
  it fails again it is listed and left out of both scores; a trial whose scoring failed for a defect of our own setup
  is run again once the defect is fixed. After the pass, changes are made one at a time in the
  Plugin's descriptions, behaviour or skill; one that helps ships as a new version of the Plugin and is checked once
  on a domain group's matching subset (for example the office group on the office-application tasks). A structure that
  helps, such as an operator that keeps screenshots out of the lead's context, becomes a role any group can add. The
  makers report about 25.5 US dollars a task for GPT-5.5 at list prices; trials take up to two hours of agent time
  each.

Status: the first pass is complete (16 December). The bank was checked on 13 December: untouched runs complete
nothing; 10 of 33 tuning replays pass, and 4 of 16 scored held-out replays; a replay cut short at three quarters of
its steps fails in 5 of 6 (the sixth had finished its work and spent its last quarter re-checking its answer), and
another model's recorded solving run passes 3 of 6 (replays that cannot react to the screen are fragile). A
model-route outage from 13 to 15 December cut most of the first attempt; the trials it cut were void under the rule
registered before the first run and ran again.

- **The first pass.** On the 72 tuning tasks the general group with the Plugin and its skill completes 31 (43.1%),
  against 24 (33.3%) for the makers' GPT-6 Astra run at maximum effort on the same tasks. Both complete 18, ours
  alone 13, theirs alone 6, so on 72 tasks the lead is not significant (sign test p 0.167). The mean partial score is
  0.777 against 0.709. Our agent's calls cost a median of 18.9 US dollars a task at list prices (10.3 on the tasks it
  completed), and a task took a median of 28 minutes.
- **Scoring defects of ours, found in the results.** Every trial was read before the numbers were trusted, and that
  found defects no untouched run or replay reaches, because they sit on scoring paths that only an agent's output
  opens ([lessons](lessons.md), G34). Our verifier read a checkpoint's score as the task's where a scorer reports
  nested scores, so three tasks at 0.94 to 0.97 read as complete. A CAD scorer needs FreeCAD on the scoring host, and
  its 180-second CPU limit, summed over threads, ran out in six seconds on our 32 cores. Two video scorers re-render
  the agent's project with melt, which the release's disk image ships inside a Shotcut AppImage rather than where the
  scorers look; one scored 0 for it, the other raised. A judge was sent two 5760 by 25992 pixel screenshots as they
  were, which our route could not carry, where the makers' Claude client shrinks judge images to Claude's limits
  first. Each is fixed in our setup: the three misread tasks now count the scorer's own total, the judge's images go
  through the makers' own shrinking, and the five tasks whose scoring had failed ran again. A sweep of every scorer's
  host programs and modules found nothing else. Read the way the rule registered before the first run reads, without
  those reruns, the pass completes 30 of 72.
- **No history reads.** No trial read the shell history that ships in the release's image (the check registered
  before the first run).
- **The first Plugin change (16 December).** It answers each action on the screen-coordinate desktop with the screen
  after it, so the agent needs no separate look. On the six tuning tasks that only the makers' run completes, it
  completed three (the first pass none), and by its registered rule it was widened to all 72. That run stopped after 36
  tasks, when its requests strained the shared model route (next point). Judged on those 36 against the first pass on
  the same tasks: 17 complete in both (two gained, two lost; sign test p 1.0), a mean partial score of 0.773 against
  0.730 and 11% fewer model calls, but a median task took 32.3 minutes against 24.6 and list cost was 1.09 times. By the
  rule registered before the run, which wants completions level with minutes or cost lower, or completions up with
  neither worse, it does not ship ([lessons](lessons.md), F17). Its cost is the cache: an image stays in an agent's
  requests for ten replies and then leaves from the middle of the prompt, so a screen on every action breaks the cache
  on most calls (E15); the cache-read share fell from 70.6% to 63.6% and a call cost 22% more.
- **Requests too large for the route.** Screenshots went to the model as full-resolution PNG: a median of 0.22 MB but up
  to 3.4 MB on busy screens, so a stretch of actions with ten of them in each request carried 26 to 45 MB. An image
  costs the model about 1,100 tokens whatever its bytes, so a route's limit on a request's size comes long before any
  token limit ([lessons](lessons.md), E16). One task's agent also viewed dozens of its own full-size screenshots at once
  and sent requests past the route's 64 MB limit, and the host sent each rejected request again unchanged; the first
  pass's run of that task had done the same before the change. Next, before tuning goes on: each screenshot goes out as
  the smaller of PNG and JPEG (quality 90, full colour, full resolution, so coordinates stay screen pixels). On the
  2,031 screens of these runs the 90th percentile falls from 1.97 to 0.54 MB and the largest from 3.4 to 0.94 MB, and
  text read back by OCR at the size the model sees stays within 1.5 points of a near-lossless copy.

## Against a bare agent of the same model (12 December)

The founder read operations' gap to GPT-5.6 Sol's row on the incident board as a problem in our harness. To split
harness from model, a bare agent ran beside the groups on three banks: OpenAI's Codex CLI 0.177.3 as Harbor's own
`codex` agent (one agent, Codex's prompt and shell, no web search), on the groups' model at maximum effort, with the
same tasks, graders and limits, launched in the same window as the The One arms on one build. Means of task means;
held-out parts as sums; list prices of the agent's calls ([lessons](lessons.md), D12).

| Bank | Bare agent, GPT-6.2 Sol | Default team | The group | Reading |
| --- | --- | --- | --- | --- |
| ITBench-AA, 24 tuning incidents x 3 | 0.413 | 0.394, 0.400 (two runs) | `site_deployment_ops` 1.18: 0.493, 0.461 | Pooled, 1.18 above bare by 0.064 (8 higher, 2 lower, p 0.055); the default team level |
| ITBench-AA, 16 held-out x 3 (sums) | 0.609 | 0.594 | 0.667 | The same order |
| ITBench-AA on GPT-5.6 Sol, 24 tuning x 3 | 0.566, 0.505 (two runs) | | 1.18: 0.569 | Level (+0.034 against both bare runs); held out, bare on GPT-5.6 Sol 0.701 |
| τ³-bench banking, 21 tuning x 4 (BM25 retrieval) | 0.548 | 0.571 | `customer_service` 0.1.1: 0.524 | Level both ways; ours cost 1.4 to 1.6 times bare a conversation |
| SpreadsheetBench Verified, 80 tuning x 2 | 0.9125 | 0.9125 | `office_documents` 0.4: 0.9125 | The same on every task; ours slower (4.1 against 2.7 minutes) |

- **Incidents: the model.** GPT-5.6 Sol scores about 0.1 above GPT-6.2 Sol in the bare agent and in 1.18 alike, and
  on GPT-5.6 Sol the two are level. On all 40 public incidents, by our fixed rules and by a model matcher written to
  the board's published rules: 1.18 0.563 and 0.521, bare 0.492 and 0.465, bare on GPT-5.6 Sol 0.620 and 0.587. The
  board lists GPT-5.6 Sol at 56.2 on its 59 incidents (19 of them private), so our bank and matcher sit on its scale.
- **τ³-bench: the retrieval.** Our bank pins one BM25 search tool; the board's standard rows add dense search and a
  read-only shell. On BM25 the bare GPT-6.2 Sol agent's 54.8 is level with the board's best model row (55.2) and with
  our groups.
- **SpreadsheetBench Verified: the bank.** No general harness passes 0.9125 on its tuning tasks; the last 9% is the
  seven tasks the 11 December reading traced to the bank and to self-contradicting requests. The board's 99.25 is a
  product's row with no model or verification stated.
- **What our harness does cost:** on τ³-bench banking, 1.4 to 1.6 times the bare agent's list cost a conversation at
  the same passes (Codex runs several knowledge-base searches in one code step; 31 model steps against 42); and,
  until 12 December, about a minute a trial on every bank, the run's wait for 60 quiet seconds before it counts a
  delivery; since then a team run waits 15 seconds, measured to cut nothing and score the same
  ([lessons](lessons.md), B9). The list cost a trial was about equal on the incidents and the spreadsheets.
- **A fix measured here:** a command's printed output now reaches the model as plain text instead of an escaped
  JSON string ([lessons](lessons.md), F16): level on the incidents for 1.18 and the default team and on
  SpreadsheetBench Verified, at 0.93 to 0.98 times the cost; part of the host since 12 December.

## Considered and set aside for now

- **Legal**: Harvey LAB (2,010 legal deliverables, MIT, far from saturated: the best GPT model scored about 5% on the
  held-out board) is a strong candidate for a legal group, but every criterion is graded by model judges, and the
  official profile pairs a Claude and a GPT judge.
- **Browser work on self-hosted sites**: WebArena-Verified (812 tasks, deterministic, offline) needs its six sites
  wrapped as task services.
- **Science**: ScienceAgentBench (102 tasks, mostly deterministic) is small; ML engineering sets need a GPU.
- **Finance**: the leading agentic set has only 50 public tasks and calls live services.
- **Customer relationship management**: CRMArena-Pro and WorkArena need live third-party instances, and CRMArena's
  data is for non-commercial use.

## What to watch

- **Licences.** Some sets forbid commercial use or "parameter fitting"; others are for academic research only (for
  example BrowseComp-ZH). We read each adopted set's terms before tuning on it.
- **Scores that need a model.** A simulated customer (τ³-bench) or a judge (WideSearch's free-text columns, GDPval,
  Harvey LAB) makes the score depend on that model; we keep it fixed across our runs and name it in every report.
  Replacing the official judge with another model breaks comparison with the public board.
- **Ceilings and leaks.** Sets near their ceiling, or whose answers are recoverable (DABStep's hard set from public
  submissions), stop separating versions. We prefer the newest verified release of each set.
- **Validation that cannot see inputs.** A reference solution that copies gold outputs proves the checker, not the
  task's inputs. We also probe what the container holds and what the agent can read ([lessons](lessons.md), G14
  and G15).
- **The live web.** Every research set except BrowseComp-Plus uses the live web, so its answers drift; we measure on a
  fixed corpus first.
- **What a checker reads.** DA-Code's chart checker reads the figure the plotting library holds as current; a chart
  drawn on a separate figure object, or with its legend on an extra axes, scores zero however right it looks. Three of
  the 4.1 points between the data group and the default team on the first pass came from this.
