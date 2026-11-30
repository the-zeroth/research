# The next groups: task banks and starting structures

[中文](next-groups.zh.md) · [All working-group notes](README.md) · [Principles](principles.md) · [Lessons](lessons.md)

Written on 30 November 2026, when the founder asked that the next working groups be prepared before any of them runs:
each with its task bank (a public benchmark first, see [benchmarks](benchmarks.md)) and a first structure built from
what our experiments taught us ([lessons](lessons.md)). Nothing here has been measured yet; every structure below is a
starting point that its benchmark will judge.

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
- **Overlap:** the store operations group already answers a store's mail and refunds from its handbook. If this
  skill holds on τ³-bench, that group can take it.
- **First lever to screen:** the agent at maximum effort instead of the planning slot's (D2).

## Public yardsticks for the groups we already have

- **Deep research:** BrowseComp-Plus, 100 tuning questions and 50 held out, with its corpus served as a frozen web
  inside each task, whose search reproduces the official BM25 ranking; our own exact-match check is deterministic,
  the official judge needs a model. WideSearch next, for breadth and Chinese.
- **Deployment and operations:** the 40 public incident snapshots of ITBench-AA (24 tuning, 16 held out), beside our
  own list of real jobs, which stays as the gap set.
- **Software development:** Terminal-Bench 4.1 stays; SWE-rebench's refreshed tasks as a cheaper check.

## What waits

- Every bank is built and validated (see [benchmarks](benchmarks.md), "The banks as built"), but no model has run
  any of them yet: every first run waits for the end of a hold on model use (30 November).
- For the founder: the simulated customer's model and account (τ³-bench), and the judge model for BrowseComp-Plus's
  official score and WideSearch's free-text columns, and whether ITBench-AA's instruction keeps Artificial
  Analysis' published wording (with their consent) or takes our own.
- Later groups and their candidate benchmarks are in [benchmarks](benchmarks.md).
