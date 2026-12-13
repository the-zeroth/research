# The next groups: task banks and starting structures

[中文](next-groups.zh.md) · [All working-group notes](README.md) · [Principles](principles.md) · [Lessons](lessons.md)

Written on 30 November 2026, when the founder asked that the next working groups be prepared before any of them runs:
each with its task bank (a public benchmark first, see [benchmarks](benchmarks.md)) and a first structure built from
what our experiments taught us ([lessons](lessons.md)). Every structure below is a starting point that its benchmark
judges; the first measurements are under "First passes and first changes".

## The starter structure

Every new group starts from the same shape. Each choice names the ledger rows it rests on.

1. **One owner does the work** (A1, A3, D2, D3). One agent on the strongest slot for the domain's work (the coding
   slot at maximum effort when the work is done in code, the planning slot when it is reading and judging) takes the
   request from intake to delivery and hands the result back to the person. No standing team.
2. **Helpers only when the work divides** (A2, E3). The owner may start clones of its own template for independent
   parts (separate sources, separate files, separate sub-questions), each with one question and one return; clones
   share its tools and prompt prefix. Small tasks are never split to show parallelism.
3. **Separate minds only where options matter** (A4, A5). When the quality of the work depends on which of several
   options is taken (a direction, a hypothesis, an approach), the owner starts two or three agents without its own
   context, one seed each, and builds on the artifact the chosen one made rather than on a description of it.
4. **One acceptance step that brings something the owner lacks** (A6, A7, A9, B2). The domain's outside criteria (the
   requested answer format, a published rubric), a fresh context, and the product's outside: open the delivered file
   in its real reader, run the code, fetch the cited source again. It fires on the kind of request that calls for it
   (a stated format, a specification), not on every delivery. No votes or juries of the same model.
5. **Domain knowledge as facts and measurements** (C1, C2, F2, F3). The group's skill states the domain's facts
   (formats, conventions, units, the rules of its tools) and ships scripts that measure (profile a table, recalculate
   a workbook, render a document, compare two states). What the next step needs is printed by the tool, and the steps
   the owner must take are in its own node contract, not in a late section of a skill (C7).
6. **Rules fire on signals** (C3, C4, C5). A rule fires on words in the request or on a measured state, says what to
   measure, and names no step of the workflow. No rule pushes every task one way (change as little as possible,
   always hand off, always ask).
7. **The person** (C8, H1, H3). Corrections become standing rules in files the owner reads. The owner asks only when
   the request leaves a choice that belongs to the person, and its profile and skill agree on when that is.
8. **Cost** (E1 to E6). One stable prompt prefix per agent; clones share it; no token cut that breaks the cache.
9. **Measured from the first run** (G1 to G16). The public benchmark split into a tuning and a held-out part, gap
   tasks of our own where users need what the benchmark does not measure, the default software team as a control on
   the same tasks at the same time, and the instrument's resolution stated before the first lever.

The control matters most at the start: a group earns its place only if it beats the default team on its own domain
(A11). Where it ties, the group adds a name, not a capability.

## Three new groups

Each starts at version 0.1 and stays out of the product until its first measurement.

### Data analysis (`data_analysis`)

- **For:** answers, tables, charts, statistical results and models from a person's own data files and databases.
- **Yardstick:** DA-Code, 479 tasks in 13 categories (wrangling, statistics, insight, machine learning, plotting;
  Python, SQL and Bash), each scored by a deterministic checker. Split by a fixed seed, stratified by category: 80
  tuning tasks and 40 held out; the rest is a reserve. Later: KramaBench's data-lake pipelines and a database set.
- **Starting structure:** one analyst on the coding slot at maximum effort that delegates only when asked (A1, A2,
  D2). Its skill states the facts that decide answers (how files are read, how pandas and SQL treat missing values,
  rounding, sample against population statistics, joins that multiply rows, chart and model conventions) and ships
  three scripts that print facts: one profiles every table, one checks a join's keys before the merge, one reads an
  output file back the way its reader will (C2, F3). The steps are in the analyst's own contract: profile first, take
  each term's definition from the data's documents, compute in code it keeps, check joins, compare the output with
  every detail the request states (C7). The experiment-design skill covers questions of whether something holds (F5).
- **First lever to screen:** an acceptance checker in a fresh context for requests that name an exact output (A9).

### Office documents (`office_documents`)

- **For:** spreadsheets, documents and slides edited or made to a request, opening, computing and reading as asked.
- **Yardstick:** SpreadsheetBench Verified, 400 expert-verified tasks from real forum requests, scored on cell
  values after recalculation in headless LibreOffice. 80 tuning, 40 held out, stratified by the benchmark's own
  instruction types. Later: the GDPval gold set for documents and slides, which needs judges.
- **Starting structure:** one specialist on the coding slot at maximum effort. Its skill states the facts that decide
  results (a library that writes formulas never calculates them; what a re-save loses; where an answer goes; value
  types and date systems; which functions a reader's spreadsheet application computes) and ships four scripts: one
  inspects a workbook's structure, one recalculates it in LibreOffice and prints every formula error and the named
  cells' values, one lists every cell that changed against the original, one renders pages to images. The contract:
  inspect first, change a copy with code, recalculate and compare (every change the request did not ask for is a
  defect), look at rendered pages.

### Customer service (`customer_service`)

- **For:** serving a business's customers under its written policy with its own systems: questions, orders,
  bookings, accounts, refunds.
- **Yardstick:** τ³-bench, 375 conversations in airline, retail, telecom and banking, scored on the final state of
  the business's database and the required actions. 80 tuning, 40 held out, stratified by domain. The simulated
  customer is played by a model (the public board uses a GPT model); the founder chooses which model and account,
  and it stays fixed across our runs. Later: the customer and IT service domains of EnterpriseOps-Gym, scored by SQL
  checks with no simulated customer.
- **Starting structure:** one agent on the planning slot (the work is reading and judging), with no helpers: a
  conversation has one voice. Its skill is the domain's own procedure: read the whole policy first, list everything
  the customer wants, identify the customer, and before any change read the records the policy conditions on, check
  each condition, state the exact change and take an explicit yes, make one change and read it back. These steps fire
  on a state, a write about to happen, not on every turn (B1, C3).
- **Overlap:** the general group already answers a store's mail and refunds from its handbook (it took the shop
  groups' work on 4 December, A14). If this skill holds on τ³-bench, that group can take it.
- **First lever to screen:** the agent at maximum effort instead of the planning slot's (D2).

## First passes and first changes (2 December)

Each bank's tuning part ran once per task with the group and with the default team (the general lead that takes
any task no group claims), on the same model and build, at the same time. Repeats are running so that every task
gets three attempts in each arm; the numbers below move until they end.

- **Data analysis, DA-Code (80 tasks):** 42.6 points against 38.5 (37 against 34 full marks). Three of the 4.1
  points came from charts: the default lead drew on a figure object the benchmark's checker cannot see. About half
  of the group's lost points are out of reach of any general change (gold answers that contradict their own request
  or files, and conventions the request leaves open). What was within reach was mechanical: prediction tasks ending
  with no predictions file (B5), a slow join check (F8), and two tasks whose request described data the folder did
  not hold, where the analyst fetched the described data from the web instead of building what the folder's
  template defines. Version 0.2 rebuilds the join check (direction-free) and adds three rules, each fired by a
  signal: write the complete predictions file from a quick model before trying better ones (a test set to predict);
  work from the supplied data and build what the folder defines (the analyst finds the folder holds other data);
  draw a requested chart alone on one axes (a chart requested).
  On the 80 tuning tasks, three attempts each beside 0.1 at the same time, 0.2 scored a mean 0.574 against 0.512 (15
  tasks higher, 7 lower, sign test p 0.067); the prediction rule did the work (no predictions file in 0 of 39
  prediction runs against 22) and the chart rule moved nothing visible (C13). Telling every team its time limit gave
  the default team the same prediction gain (0.563 against 0.492, B6), so the group's held-out check waits until both
  arms carry that host change (G20). Version 0.3 adds checks and facts about answer shapes (C15): beside 0.2 at the
  same time, 0.631 against 0.575 (11 tasks higher, 5 lower), kept as the base. On DA-Code's 40 held-out tasks, three
  attempts each beside the default team, both told their time limit: mean 0.517 against 0.469, full marks 52
  against 47, at 1.11 times the time and 1.06 times the cost, so it passed its final check. Since 3 December it
  ships with the app as a factory group, and since 4 December it is in the official catalog too: the publish gate
  now takes a public benchmark's split as its list (G25).
- **Office documents, SpreadsheetBench Verified (80 tasks):** 72 against 72 (one task won each way), at a median 9.0
  against 5.6 minutes and 1.6 times the cost; 42 of its 80 runs reached the 9-minute stop, most with the answer
  already written (F9). Version 0.2 keeps the
  comparison with the original file for every workbook, recalculates only when the cells written hold formulas or
  formulas read changed cells, and renders a workbook only when the request asks how it looks.
  On the 80 tuning tasks, three attempts each beside 0.1, 0.2 kept full marks level and cost 23% less but ran as
  long (a median 9.07 against 9.12 minutes): the formula gate fires on most workbooks, and the skill itself had the
  specialist install the office suite and wait for it (F9), so it was not kept. Version 0.3 does not install the suite
  to check its own work. Beside the default team, 160 trials each: full marks 146 against 142 (4 tasks higher, none
  lower) at a median 5.3 against 6.1 minutes and 0.92 times the cost (F9), so 0.3 is the office base. A score gain
  needs a harder office yardstick: this bank sits near 0.90 for every arm. From 4 December that yardstick is GDPval's
  office subset (108 tasks, rubrics scored by a model judge; [benchmarks](benchmarks.md)). Its first pass, 0.3
  against the default team, 72 tasks x2: 0.838 against 0.838, at 0.92 times the minutes. Carried by the general
  group's lead instead, its skill changed no SpreadsheetBench score and saved no time (A17): the pace belongs to the
  group, not to its skill. Since it scores as the general group does in less time and at less cost, it ships
  and is published on its own (5 December), with SpreadsheetBench Verified's split as its catalog gate.
  On the bank's 40 held-out tasks (7 December, two attempts each, beside the default team on a later build): full
  marks 72 against 73 of 80, at 0.86 times the minutes and 0.86 times the cost.
- **Customer service, τ³-bench (80 conversations):** 68 against 68 (five won each way): airline and telecom solved in
  both arms, banking 11 against 13 of 21, retail 22 against 20 of 24. In the first 50 conversations every loss is a write
  to the business's database that is missing, wrong or extra; none is a wrong message. The group's agent thought less
  than the default lead (D6) and handed off more (in 17 of 50 conversations against 11), and two of its losses
  followed single lines of its own skill: "what the customer says alone is a claim to check" turned a record no tool
  reached into a refusal, and "a yes to something else is not a yes to this" made it ask again after a yes until the
  customer withdrew. In banking the knowledge-base results were mostly out of view in both arms (F7). Version 0.2
  moves the agent to the coding slot; 0.3 also removes those lines, the after-conversation summary and the hand-off
  as a named way to close a request, adding no words.
  On the 80 tuning conversations, two attempts each against 0.1's four, 0.2 scored a mean 0.844 against 0.820 (18
  higher, 9 lower, sign test p 0.06), short of the 0.03 its rule asked, and handed off where the gold has no hand-off
  in 9% of conversations against 16%; 0.3 fell in retail (0.79 against 0.91), but its retail losses trace to the
  simulated customer ending the conversation with its yes, not to the removed lines (C14, G23). Neither was kept;
  0.1 stays the base. Reading all 61 lost attempts of 0.1 and 0.2 on the same tasks: an exit the agent offered and
  the customer took while the request was doable (a transfer, a specialist, come back later) 22; the deciding
  document out of view 12 (F7); a wrong choice with the facts in view 9; simulator stops 6; the agent ending the call
  while the customer held on after a transfer 6, all one task; gold against the knowledge base 5. The exit offers
  have no fix in the group's words: any words would name the hand-off step that the tasks whose gold is a transfer
  need. Version 0.4 keeps maximum effort and adds two lines, each read only on its signal: a transfer does not end
  the conversation, so a customer who writes after one is answered; and what tools given to the customer return is
  shown to the customer, not to the agent. It scored 0.794 against 0.1's 0.820 and fixed neither target (C16), so 0.1
  stays the base; the second version of the knowledge-base visibility change was not kept either (F11, F12), and
  its third joined the host for the time it saves (F14).
  The same score in less time or for less money is a gain (the founder, 5 December), and on the tuning conversations
  0.1 had passed as many as the default team at 0.74 times the minutes and 0.89 times the cost, so 0.1 went to the
  bank's 40 held-out conversations (8 December, two attempts each, beside the default team at the same time on one
  build): 65 against 66 of 80 passed, at 0.64 times the minutes and 0.84 times the cost. It ships in the factory Space
  at 0.1 (8 December). On 9 December τ³-bench became its task list for the catalog gate (the 80 tuning tasks by
  name, the 40 held-out ones as digests), with 0.1's tuning runs and held-out sums as the baseline, and the group
  was published on its own.
- **Deployment and operations, ITBench-AA (24 incidents):** a mean 0.394 against 0.389, 7 full marks each. Version
  1.16 adds a skill read only when a request asks what caused an incident: the cause is the change (a flag or
  configuration value, a policy, a quota, an experiment, a version), what fails is its effect, and what was wrong
  before the incident stays out. On the 24 tuning incidents, three attempts each beside 1.15 at the same time, 1.16
  scored a mean 0.449 against 0.382, with full marks 27 against 22 of 72, better on 7 incidents and worse on none
  (sign test p 0.008). It listed less (false positives a trial 0.85 against 1.74) and found every cause as often as
  before (39 against 38 trials), so named symptoms in place of the change stay open (C12). It then passed our own
  operations list as a guard (0.950 against 0.912) and both held-out parts (6 of 10 as before; 29 against 27 of 48
  full marks on ITBench-AA's 16 held-out incidents), and shipped.
- **Deep research, BrowseComp-Plus (100 questions):** 67 against 73, seven questions lost and one won. Its
  orchestrator thought less than the default lead (D6); delegation was not the cause. Version 3.1 moves the
  orchestrator to the coding slot and changes nothing else.
  Against 3.0's three attempts a question, 3.1 scored a mean 0.685 against 0.677 (7 questions each way) at 1.37
  times the cost and was not kept; with repeats the default team's lead shrank to 0.693 against 0.677, so most of
  the first pass's gap was draws (D6). By the benchmark's own model judge, read from 4 December, the two are level: the
  first pass reads 84 against 87, the three attempts a question 0.844 against 0.843, and 3.1 0.845; exact match had
  counted 50 of 3.0's right answers as wrong (G26).

Each new version's rule was written down before it ran: the gain it must show (in score, or in time and cost at
equal score), a test that the gain is beyond chance, and guards on what it should not touch. A version kept that
way then takes the held-out part, read as sums.

## Public yardsticks for the groups we already have

- **Deep research:** BrowseComp-Plus, 100 tuning questions and 50 held out, with its corpus served as a frozen web
  inside each task, whose search reproduces the official BM25 ranking; read since 4 December by the benchmark's own
  judge (Qwen3-32B with thinking off), our exact-match check kept beside it. Deep research 3.0, 3.1 and 3.2 and the
  default team all read 0.85 to 0.88 there, so the group stays in the archive until a version beats the default team.
  WideSearch next, for breadth and Chinese.
- **Deployment and operations:** the 40 public incident snapshots of ITBench-AA (24 tuning, 16 held out), beside our
  own list of real jobs, which stays as the gap set.
- **Software development:** Terminal-Bench 4.1 stays; SWE-rebench's refreshed tasks as a cheaper check.

## Back-office operations (12 December)

Prepared on 12 December, when the founder asked about groups in directions where agents are used most. It starts at
version 0.1 and stays out of the product until its first measurement.

### Back-office operations (`back_office_ops`)

- **For:** carrying out a request across a company's own systems under its written policy: HR cases, IT service
  tickets, customer-service records, mail, calendars, chat teams and shared drives, and work that spans two of them.
- **Yardstick:** EnterpriseOps-Gym, 80 tuning and 40 held-out tasks stratified by its eight domains, scored by SQL
  checks on the final state of each application, with no judge and no simulated user ([benchmarks](benchmarks.md)).
  The board puts GPT-6.2 Sol at 28.9%, lowest in HR (9%) and IT service (15%), so the first pass has room to show a
  difference. Some checks require a record to stay as it was: the part of a request the policy forbids or the user may
  not make passes only if nothing changes.
- **Starting structure:** one operator on the coding slot at maximum effort, with no helpers. The work is a precise
  sequence of reads and writes under one policy; the benchmark's makers found that splitting it into a planner and
  executors did not help, and every loss in our customer-service pass was a write that was missing, wrong or extra.
  Its skill states facts and checks, not steps: read the whole policy before acting; number every change the request
  asks for; look up each record a change touches; before each write, check the conditions the policy puts on it;
  write in dependency order (what a record points to exists first) and read each write back; before answering,
  compare the final records with the numbered list.
- **Rules on signals:** a failed condition or a permission the application denies means no change and a plain reason
  (C3); a field the policy says the system derives, which the application left unchanged after the write, is set by
  the policy's rule and read back; the request authorizes the changes it names, and nothing the records do not hold is
  invented to complete one (an address, an identifier). No rule asks the agent to doubt what the person says: in the
  customer service group's first pass such a line turned a doable request into a refusal.
- **Overlap:** the customer service group (τ³-bench) shares the policy-following discipline, and EnterpriseOps-Gym's
  customer-service domain is close to its work; the control is the general group on the same tasks at the same time.
  If the skill holds, the general group can take it as the shop groups' work was taken (A14).
- **First lever to screen, after the first pass:** an acceptance step in a fresh context that sees only the request,
  the policy and the final records, and reports each numbered change as done, missing or extra (A6); and a reading
  of where the operator loses HR and IT service tasks before any new words.

### First passes (12-13 December)

Every run used gpt-6.3-astra (the founder moved new runs off GPT-6.2 Sol that day), with the general group as the
control on the same build and the verdict words registered before the first launch. The general group's three
passes on the tuning tasks differed on 1 to 3 of the 80, so the differences below are the groups', not noise.

- **0.1, the starting structure: level, 25 against 29 of 80, at 0.73x the cost.** Its losses had one shape: in 22 of
  its 24 failed HR and IT service runs it wrote nothing. Its skill asked it to check the acting person's role, no tool
  names the signed-in person (each call carries their identity and the application enforces their permissions), and
  it read the policy's role sections as forbidding every change.
- **0.2, act for the signed-in person: level, 31 against 30, at 0.77x the cost.** Proving who is asking is no longer
  a step, and an application's refusal is the permission signal. Failed runs that wrote nothing fell from 22 to 4;
  IT service rose from 1 to 6 of 13.
- **0.3, hold an item only when the policy forbids it or an application refuses it: ahead on the tuning tasks.** 0.2
  still held work for checks these systems cannot give: a confirmation nobody can answer during the run, a permission
  it tried to verify first, a read-back that came back empty. 0.3 scored 34 against 30, then 36 against 29 in a
  confirming pair (10 tasks higher, 3 lower, sign p 0.046); pooled, 17 higher and 6 lower (p 0.017), at 0.8 to 0.9
  times the minutes and about 0.76 times the cost.
- **Held-out final check: not passed.** On the 40 held-out tasks run twice, 0.3 passed 31 task-runs and the general
  group 34; the registered line allowed 2 behind. The refusal fix held there (every failed run of 0.3 wrote
  something, while 8 of the general group's wrote nothing; HR 6 against 4 of 12), and losses in calendar, mail,
  customer service and chat teams offset it, the same one-item-short shape as the three tuning tasks 0.3 still lost.
  Not shipped ([lessons](lessons.md), C23).
- **0.4, a setting the request leaves open is not a missing fact: ahead on the tuning tasks, level held out at about
  0.8 times the cost; shipped.** Reading the tuning runs only, 0.3 had created none of three meetings a request asked
  for because the request gave no end time: its rule against invented values covered a meeting's length. 0.4 narrows
  that rule to identifiers, addresses, names and facts about records, and fills a value the request leaves open, which
  neither the policy nor the records fix, with the application's default, named in the answer. It scored 39 against
  the general group's 29 of 80 on the tuning tasks (11 tasks higher, 1 lower, sign p 0.003) at 0.78 times the cost.
  Held out, it passed 33 task-runs against the general group's 34, inside the registered line of 2 behind, at 0.81
  times the list cost and 0.98 times the minutes; one failed run wrote nothing, against the general group's 8.
  Before shipping, a live check of the main assistant's routing (25 probes and three back-office requests, twice
  each, with and without the group) sent a batch of customer refund requests to it: its description named
  customer-service records. Reworded (0.4.1: the requests of the people who run the company; customers' own requests
  are customer service), the three back-office requests reached it in 6 of 6 samples and the other probes routed
  exactly as without it. It ships as 0.4.1, which carries 0.4's measurement, with its task list and page, and is in
  the official catalog ([lessons](lessons.md), C24, C25).

## What waits

- Repeats on every bank, then each new version beside its control (rules above), then the held-out parts, read as
  sums, for the versions that pass.
- Host fixes outside the groups, measured on the default team: the time left shown to the agent (B5) passed on DA-Code
  (B6) and held its SpreadsheetBench guard, and has been part of the host since 3 December. MCP results shown whole
  (F7) came out level on banking in its first version (F10), and its second fell in retail, where its only change
  was sending each small result once (F11, F12). The third keeps one copy only of a result that would otherwise be stored,
  so retail runs exactly as before; banking's passes stayed level at 0.88 times the minutes (F14), and it has been
  part of the host since 8 December for the time it saves.
- τ³-bench's simulated customer is the public board's model (GPT-5.2 at low effort) and the judge of its
  natural-language assertions GPT-4.1, on one fixed account for all our runs.
- For the founder: the judge model for WideSearch's free-text columns (BrowseComp-Plus uses its own judge).
- Later groups and their candidate benchmarks are in [benchmarks](benchmarks.md).
