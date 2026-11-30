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
| Deep research | `deep_research` | **BrowseComp-Plus**: 830 BrowseComp questions over a fixed corpus of 100,195 documents; MIT | WideSearch: 200 breadth tasks, half in Chinese; live web; MIT | Building on a frozen web served inside the task |
| Data analysis | new: data analysis | **DA-Code**: 479 tasks of wrangling, statistics, insight, machine learning and plotting in Python, SQL and Bash; deterministic checkers; MIT | KramaBench: 104 data-lake pipelines (partly model-judged) | Building |
| Spreadsheets and office documents | new: office documents | **SpreadsheetBench Verified**: 400 expert-verified spreadsheet tasks from real forum requests, cell values checked after recalculation; CC BY-SA 4.0 | GDPval gold set: 220 deliverables across 44 occupations (documents, slides; judged) | Building |
| Customer service | new: customer service | **τ³-bench**: 375 conversations under a written policy in airline, retail, telecom and banking, judged on the final database state; MIT | EnterpriseOps-Gym customer and IT service domains: SQL checks on the final state, no simulated user; Apache-2.0 | Queued (the simulated customer needs a model: the founder chooses which) |
| Deployment and operations | `site_deployment_ops` | **ITBench-AA public SRE set**: 40 offline Kubernetes incident snapshots, root causes scored deterministically; CC-BY-4.0 | DevOps-Gym: 733 build, monitoring and fix tasks | Queued (our own list stays as its gap set) |
| Software development | `polished_software_dev` | **Terminal-Bench 4.1**: 66 tasks, already our yardstick | SWE-rebench: tasks refreshed from new GitHub activity | In use |
| Front-end design | `frontend_design_studio` | none reproducible (the leading board is human votes) | | Our own lists and blind judging |
| Writing, marketing, video | none yet | none credible: every writing set found is judged by a model, and no marketing or video set has a public, reproducible release | | Our own tasks when such a group starts |

## Considered and set aside for now

- **Legal**: Harvey LAB (2,010 legal deliverables, MIT, far from saturated: the best GPT model scored about 5% on the
  held-out board) is a strong candidate for a legal group, but every criterion is graded by model judges, and the
  official profile pairs a Claude and a GPT judge.
- **Back-office operations**: EnterpriseOps-Gym's eight enterprise apps (1,150 tasks, deterministic) fit a later
  operations-in-company-tools group.
- **Browser work on self-hosted sites**: WebArena-Verified (812 tasks, deterministic, offline) needs its six sites
  wrapped as task services.
- **Computer use**: OSWorld-Verified is past human level and needs a virtual machine per task; OSWorld 2.0 is far from
  saturated but newer.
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
- **The live web.** Every research set except BrowseComp-Plus uses the live web, so its answers drift; we measure on a
  fixed corpus first.
