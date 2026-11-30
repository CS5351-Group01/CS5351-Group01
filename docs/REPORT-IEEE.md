# Web-based Multi-turn Code Repair Agent

> **Final report — CS5351 Software Engineering, Group 01**
> This file is the master document. `REPORT.md` is kept as source material only.
> Requirements source: `week1-cs5351-project.pdf` — ~10,000 words, IEEE Transactions on
> Software Engineering format, submitted as PDF by 2026-12-01 23:59.
>
> **写作提示统一用中文写在 `>` 引用块里，提交前整块删掉。**

---

## Title page (must be checked before submission)

```text
Group number : 01
Team name    : CS5351 Group01
Project title: Web-based Multi-turn Code Repair Agent

Members (name + student ID):
  Zichen Yuan   72610626
  Zhiyuan Tao   72611008
  Ye Ji         72610522
  Yang Zhong    72612183
  Huiyan Hu     72612134
  Yaohui Li     72610245

GitHub repository: https://github.com/CS5351-Group01/CS5351-Group01
Repository visibility: public — the teaching team can access the source code and
the weekly development history without an account.
```

> 【待确认】英文姓名拼写（如护照/学籍上的写法不同请改）。

---

## Abstract

> **Owner: Zichen Yuan** — the draft below is final-quality; adjust only if the
> numbers change.

Large language models can propose fixes for buggy code, but a proposal is not a
verified repair: the user must still paste it back and discover for themselves
whether the tests pass. We present a web-based multi-turn code repair agent that
closes this gap. A user uploads a `.py` file in the browser; the system asks a
model for the complete corrected file, applies it inside an isolated sandbox
copy, runs the project's real `pytest` suite, and feeds the truncated failure
output back to the model for up to three rounds. The uploaded original is never
modified. The system is organised in five layers (frontend, API, LLM
orchestration, sandbox, agent tools), covered by 123 automated tests and a CI
guard that enforces per-directory code ownership. On seven seeded defects a
scripted baseline repairs 5 of 7; `deepseek-chat` repairs 7 of 7, and both hard
cases fail on the first round and succeed on the second. The gain comes from the
feedback loop, not from one-shot generation.

*(150 words)*

---

## 1. Introduction

> **Owner: Zichen Yuan** — 1.1–1.3 and 1.5 are drafted below (~650 words).
> 1.4 needs ~150 words from the same owner.

### 1.1 Background and problem

Model-based coding assistants — IDE completion, chat-style code editing — stop at
the same point: they **propose**. Whether the proposal is correct is discovered
later, by the user, after pasting the code back and running the tests. Two things
therefore never happen inside the tool.

First, **there is no verification**. The model says the bug is fixed and nothing
in the system confirms it. The claim and the evidence are the same artefact.

Second, **there is no feedback**. The concrete failure — which assertion broke,
on which line, with which exception — never returns to the model. The next
attempt, if any, is a fresh guess rather than a correction.

For a one-line typo the cost of manual verification is tolerable. As soon as a
change involves several rounds or several boundary conditions, the user carries
the entire verification burden while the tool's contribution stays at the level
of language.

### 1.2 What existing approaches do, and why they are not enough

Existing work falls into three groups.

**IDE and chat assistants** generate suggestions and leave execution and
verification to the user. The barrier to entry is low; the cost is that failure
information never re-enters the loop.

**Research-grade automated repair prototypes** wrap a model in an agent that can
run commands and tests inside a real repository. Their repair capability is much
stronger than a single completion. They are, however, built for command-line and
research settings, and they assume the user owns a complete repository with a
runnable test suite — not the common case of "I have one file and a failing
test".

**Repair benchmarks and datasets** measure a model on a fixed corpus. They
evaluate models, not usable tools.

The shared gap is this: nobody has turned *generate → verify → feed the failure
back* into a tool a normal developer can drive, with every round observable, and
nobody has made "it is fixed" a measurable, comparable experiment.

### 1.3 Our idea

**Move verification inside the system.** The model's output is no longer a
suggestion for a human to check; it is a candidate patch that must pass the
tests. If the tests fail, the failure output becomes the input to the next round.
What the user sees is not "I suggest you change this line" but "I changed it and
the tests pass" — or "three rounds in, it still fails, and here is why each round
failed".

### 1.4 Our solution

> 【待写 ~150 词】点一下五层、沙箱与回灌，细节留给第 4 节。
> 可用句式：The agent is built as five independently testable layers... Each round
> copies the project into a temporary directory, applies the model's full-file
> output, runs pytest under a wall-clock budget, and retains only the tail of the
> output...

### 1.5 Evaluation

We evaluated on seven seeded defects — five common mistakes and two hard cases
that require reasoning about boundary conditions and data structures. A scripted
baseline that can only replay a fixed fix table repairs 5 of 7; `deepseek-chat`
repairs 7 of 7.

The headline number is not the interesting one. On the two hard cases the
baseline fails all three rounds, while the real model fails round one and
succeeds on round two. That difference is the evidence that the loop, rather than
one-shot generation, is doing the work — and it is why the corpus deliberately
contains cases the baseline cannot solve.

---

## 2. Related Work

> **Owner: Zhiyuan Tao** — ~800 words, one page.
> **The course requires "review closely related works". This section cannot be
> empty and citations must not be invented. Read the abstracts yourself.**
>
> 【写作提示】不要写"某某工具一定如何"，只写你读到的、能引用的内容。
> 引用统一 IEEE 数字制，最后统一编号。

### Structure to follow

1. **Search-based and template-based program repair** — the pre-LLM lineage.
   Establishes the vocabulary (patch generation, patch validation, test oracle)
   that later work reuses.
2. **LLM-based repository-level repair agents** — SWE-agent, AutoCodeRover,
   Agentless, RepairAgent. For each: input form, how the patch is validated,
   whether there is iteration, delivery form.
3. **Evaluation practices** — benchmark datasets and pass-rate metrics; what they
   measure and what they leave out (usability, observability, single-file use).
4. **Positioning** — the closing paragraph.

### Candidate works to read (read the papers; do not paraphrase this list)

```text
□ SWE-agent (2024)      — LLM wrapped as an agent operating in a repository
□ AutoCodeRover (2024)  — code search + test-driven repair workflow
□ Agentless (2024)      — deliberately minimal, staged pipeline alternative
□ RepairAgent (2024)    — tool-calling automatic program repair
□ An APR survey         — for the search/template-based lineage
```

### Claim this section must land

> The works above already show that a model can repair code inside a real
> repository. They assume, however, (a) that the user owns a complete repository
> with a runnable test suite, and (b) a command-line or research-evaluation
> setting rather than an observable per-round interface. We take the two elements
> those works validate — **execution inside a sandbox** and **feeding failures
> back** — and build them into a web tool for single-file uploads, with a corpus
> designed to separate model strengths.

---

## 3. Preliminaries

> **Owner: Huiyan Hu** — ~600 words, four short subsections of ~150 words each.
> Write only the background needed to follow our design; no textbook survey.

```text
3.1 Full-file output instead of diffs
    Why we ask the model for the complete file: applying a diff requires a
    correct applier, and an applier bug is indistinguishable from a repair bug.
    【要点】这个选择缩小了系统的失败面。

3.2 Unit tests as the oracle
    pytest exit codes and assertion messages form a programmable judge.
    【要点】为什么用测试而不是人工检查或模型自评。

3.3 Process isolation and resource limits
    Subprocess + wall-clock budget + output cap + temporary directory: the
    minimum necessary controls for executing untrusted code.
    【要点】为什么目录副本是底线、容器隔离是下一步。

3.4 Iterative repair
    Feeding the failure output into the next prompt turns one-shot generation
    into a feedback-guided search. Why the budget is three rounds.
```

---

## 4. Solution

> **Owners: Ye Ji (4.2), Yang Zhong (4.3), Yaohui Li (4.4), Zichen Yuan (4.1)**
> Total ~2000 words. Keep the architecture figure (`docs/assets/loop.png`).

### 4.1 Overview (~300 words, Zichen Yuan)

Five layers, each with exactly one reason to change:

| Layer | Responsibility | Deliberately does not |
|---|---|---|
| `frontend` | upload, poll, render the diff | make business decisions |
| `app` | auth, storage, task dispatch | touch the model or the sandbox |
| `llm` | build prompts, parse, decide retries | read or write files |
| `sandbox` | copy, execute, enforce limits | know what "repair" means |
| `agent` | atomic operations on a workspace | know what "a round" is |

Two design decisions carry most of the architecture. First, the model returns a
**complete file**, not a diff, so the system never needs a patch applier. Second,
every round runs in a **fresh temporary copy**, so a malformed model output can
never damage the uploaded original.

### 4.2 Backend and API (~600 words, Ye Ji)

Must cover: the seven endpoints (`register`, `login`, `me`, `POST /tasks`,
`GET /tasks`, `GET /tasks/{id}`, `GET /tasks/{id}/original`); JWT implemented on
the standard library (HS256 + pbkdf2) without third-party dependencies; the task
state machine (`pending → running → success | failed`) with the round number
persisted mid-flight so the UI can show progress; the upload whitelist
(`ALLOWED_SUFFIXES = {".py"}`, checked **before** reading the file); and the
constraints on the original-file endpoint (content only, never a server path,
404 for someone else's task).

### 4.3 Sandbox and Resource Control

The repair loop executes code that a language model has just generated, which is
untrusted by construction: it may fail to parse, loop forever, print unbounded
output, or try to write outside the project. The sandbox layer is therefore not a
thin wrapper around `subprocess`; it decides what a single repair attempt is
allowed to influence. It provides three protections, and each exists because of a
failure observed during development rather than because of a checklist.

**Copy isolation.** Every attempt runs on a copy of the project in a temporary
directory, deleted when the `with` block exits; the uploaded original is only
read. Two leaks were found while testing this guarantee. First, `__enter__`
creates the temporary directory before copying, so a failure during the copy — a
missing source directory, or one of the size limits below — propagates out of
`__enter__`; because `__exit__` is then never called, the directory survives
forever. The leak is invisible from the test's own assertion, which is why the
test intercepts `mkdtemp` and asserts against the path it returns. Second,
`run_pytest` started its subprocess with `cwd` set to the sandbox root; when that
root had disappeared, `subprocess.run` raised `NotADirectoryError`, but the
implementation caught only `TimeoutExpired`. The exception reached the caller and
turned one failed round into a failed request. Both are now regression-tested:
the first by cleaning up inside `__enter__`, the second by catching `OSError` and
returning a failed `RunResult` instead of raising.

**Time budget.** A per-call timeout does not bound a task. With `max_iters = 3`
and a 60-second per-call timeout, three pathological rounds take 180 seconds, and
nothing in the loop notices that the user is still waiting. A `TimeBudget` object
is created once per task with a total of 120 seconds; each call receives
`min(per-call timeout, remaining budget)`, so no single call can overshoot the
task. Once the budget is exhausted, `run_pytest` starts no further subprocess and
returns a failed result immediately, with `duration_ms == 0`. This matters more
than it appears: the guarantee holds even if the caller ignores `timed_out` and
keeps looping, which is precisely the kind of bug this style of code attracts. The
test asserts both halves — that the first round is genuinely interrupted, and that
the second and third start no process. One honest limitation: the budget is
checked before each call rather than enforced by a watchdog, so a task can overrun
by at most the last slice it was allowed to start.

**Output cap.** A failing test can print hundreds of kilobytes, inflating both
process memory and the prompt sent back to the model. The first implementation
kept the last 8000 characters with a plain slice. That is silent data loss: the
caller cannot distinguish a short failure from a truncated one, and neither can
the model. The current implementation still keeps the tail — pytest's summary
lives there — but prefixes an explicit `[output truncated]` marker and sets
`RunResult.truncated`, which is also surfaced in the feedback text.

Two bounds complete the picture: at most 5000 files and 50 MB are copied, and both
limits raise `SandboxError` before any execution begins.

These protections are deliberately *minimally sufficient* rather than container
isolation. The sandbox runs with the same privileges as the server, so generated
code that opened `%USERPROFILE%\.ssh` or dialled out would still succeed, and only
the direct child process is guaranteed to be terminated. Containerisation, or an
OS-level job object with memory and CPU quotas, is future work. What the current
design does buy is narrower but real: the three failure modes actually observed —
a corrupted project, a hung worker, an unbounded log — cannot escape the attempt
that caused them.

### 4.4 Frontend and interaction (~500 words, Yaohui Li)

Must cover: the upload → poll → result flow; the **hand-written line-level LCS**
(~30 lines) that produces the side-by-side view with strictly aligned row
numbers, and why a diff library was not used; the "changes only" toggle
implemented by hiding unchanged rows in CSS rather than re-rendering the DOM; the
history list backed by `GET /tasks`; and the accessibility attributes
(`role="status"`, `aria-controls`).

---

## 5. Software Process

> **Owner: Zichen Yuan — written below.** The burndown chart is required here.

### 5.1 Method and cadence

The team has six members. We followed a Scrum-like cadence, compressed by the
actual availability of the team: the three sprints prescribed by the course
(weeks 2–5, 6–9, 10–13) map onto three **phases of work** rather than three
equal calendar months.

| Sprint | Course weeks | What we actually did | Main output |
|---|---|---|---|
| Sprint 1 | W2–5 | repository, ownership rules, skeleton | five-layer skeleton, CI ownership check, PR flow proven on 32 PRs |
| Sprint 2 | W6–9 | tests per layer, real model, leak fixes | the bulk of the 123 tests, four real defects fixed |
| Sprint 3 | W10–13 | hard cases, resource limits, UI, integration | hard-case comparison, side-by-side view, integration report |

Weekly standing meetings are recorded in `course_evidence/` (index in
Appendix A): goal for the week, what was completed, what was blocked.

### 5.2 Burndown

![Burndown chart](assets/burndown.png)

**Measurement caveat (keep this paragraph — it is the honest part).** The course
requires a burndown chart, but we did not estimate story points at the start.
We therefore use **the number of merged pull requests as a work proxy**: 30 PRs
in total, with the remaining count recorded per day. The planned line is a
straight interpolation from 11-19 to 11-26.

Two things are visible in the chart, and we state both.

1. Almost nothing was merged for the first days after 11-20; the team was
   building the ownership CI, which produces *mechanism* rather than mergeable
   feature PRs.
2. On 11-24, ten PRs were merged in a single day — the Sprint 3 integration
   crunch.

**We acknowledge the process problem**: deferring merges concentrated integration
risk, and two of the four defects we found were discovered during those last two
days. The next iteration would impose a rule of at least three merged PRs per
week.

### 5.3 Process improvements

Two process changes are worth reporting because they are not standard practice in
course projects.

**(a) Machine-enforced directory ownership.** `roles.json` maps each role to the
paths it may modify and to the GitHub account that may push them. A CI check runs
on every pull request: modifying another role's directory fails the check, pushing
another member's branch fails it, and a direct push to `main` is rejected by a
GitHub ruleset. This is not an honour system; it is the output of a command.

It caught a real case: a member tried to add hard test cases under `examples/`,
the check refused, and the change was routed through the team lead instead of
being merged silently. That matters because the regression tests iterate over the
whole `examples/` directory — an unsolvable case added by anyone would have turned
someone else's tests red the next day with no trace of who added it.

**(b) Experiments must report their own client identity.** Our first real-model
run reported a perfect score in suspiciously fake-model timings. The cause: when
no API key is configured, `default_client()` silently degraded to the scripted
baseline, and nothing in the output said so. The fix is twofold — degradation
prints a loud warning to stderr, and every experiment prints the client identity
as its first line. "Degradation must be audible" became a team rule.

---

## 6. Evaluation

> **Owners: Zhiyuan Tao (6.1–6.3), Yaohui Li (6.5)** — the data below is real;
> expand the prose.

### 6.1 Setup

- Environment: Windows; Python 3.13/3.15; Node 26
- Model: `deepseek-chat` through an OpenAI-compatible endpoint
- Baseline: a scripted client that can only replay a fixed table of five fixes
- Corpus: seven seeded defects

| Case | Defect | Difficulty |
|---|---|---|
| `syntax_error` | missing colon | easy |
| `name_error` | misspelled function name | easy |
| `off_by_one` | loop runs one step short | easy |
| `empty_input` | division by zero on an empty list | easy |
| `broken_project` | two bugs: arithmetic and index | easy |
| `plural` | singular/plural boundary | **hard** |
| `dedup` | de-duplicate preserving order, with unhashable items | **hard** |

### 6.2 Results

| Case | Scripted baseline | `deepseek-chat` |
|---|---|---|
| five easy cases | pass, 1 round | pass, 1 round |
| `plural` (hard) | **fail after 3 rounds** | **pass on round 2** |
| `dedup` (hard) | **fail after 3 rounds** | **pass on round 2** |
| pass rate | 5/7 ≈ 71 % | 7/7 = 100 % |

![Repair rate comparison](assets/repair_rate.png)

### 6.3 What the numbers do and do not show

**They show** that the whole chain — upload, generation, sandbox verification,
feedback-driven retry — works end to end, and that the loop genuinely contributes
on hard cases.

**They do not show** that the model is strong. The five easy cases are superficial
errors that either client repairs in one round. The evidential weight sits in the
hard-case row: 0 % versus 100 %, and the successful runs failed their first
attempt. Reporting 7/7 alone would have demonstrated nothing.

### 6.4 Comparison with existing tools

> 【必写，老师要求 "compare to the results of existing tools"】
> 不做同环境重跑（时间与许可都不允许），改为维度对照，并明确写"我们不在修复
> 能力上竞争"。

| Dimension | Research prototypes (SWE-agent class) | Ours |
|---|---|---|
| Input | full repository | single `.py` file |
| Validation | tests inside the repository | sandbox run of the seeded test |
| Iteration | yes, agent loop | yes, hard cap of 3 rounds |
| Interface | command line | web UI with side-by-side diff |
| Reproducibility | environment-dependent | one command runs all seven cases |

**Honest conclusion:** we do not compete on repair capability — those systems
handle real repositories at a scale we do not attempt. Our contribution is to
take the two elements they validate and make them **single-file, observable and
reproducible**, plus a corpus that separates model strengths.

### 6.5 Acceptance scenarios

> **Owner: Yaohui Li.** Three user-level scenarios, each with expected and
> observed outcome. Source material: `docs/DEMO.md`.

```text
Scenario 1  Upload a file with two bugs
            Expect: repaired in 1 round, diff view shows 2 changed lines
            Observed: ______

Scenario 2  Upload a file the client cannot repair
            Expect: fails after 3 rounds with a per-round reason
            Observed: ______

Scenario 3  Log in as a second account
            Expect: the first account's history is invisible (404)
            Observed: ______
```

**User feedback**: we did not run a formal user study. We state this plainly
rather than substituting anecdote; the reason is the compressed timeline, and it
is the first thing we would add given another iteration.

---

## 7. Conclusion

> **Owner: Zichen Yuan** — expand to ~400 words.

Three conclusions.

First, moving verification **inside** the system is what turns "AI suggests a
change" into "AI repaired the code". The user no longer has to be the oracle.

Second, the value of a repair loop only becomes visible on cases the one-shot
client cannot solve. An evaluation corpus without a difficulty gradient will
report a number that means nothing; ours reports 5/7 versus 7/7 precisely because
it contains cases that separate them.

Third, on process: rules that humans enforce cost a negotiation every week, while
rules a machine enforces cost one afternoon to build. The ownership CI removed
the recurring question of who may touch which file — and it caught a real
boundary violation that a verbal agreement would have missed.

**Future work**: multi-file and archive uploads; container-level isolation instead
of a temporary directory; end-to-end tests for the frontend; a longer difficulty
gradient in the corpus; and a small user study, which this project did not run.

---

## 8. Contribution and Self-reflection

### 8.1 Relative contribution

> **Fill in hours per sprint. The course computes the mean, divides each member's
> total by it, and pro-rates the final mark. If the table is missing, all members
> are assumed equal.**

| Member | Sprint 1 (h) | Sprint 2 (h) | Sprint 3 (h) | Total | Ratio |
|---|---|---|---|---|---|
| Zichen Yuan | | | | | |
| Zhiyuan Tao | | | | | |
| Ye Ji | | | | | |
| Yang Zhong | 10 | 12 | 12 | 34 | |
| Huiyan Hu | | | | | |
| Yaohui Li | | | | | |

Objective records that corroborate the split (**not** a substitute for hours):

| Member | Commits | Member PRs | Main deliverables |
|---|---|---|---|
| Ye Ji | 13 | 2 | backend, auth, upload whitelist, round progress |
| Huiyan Hu | 7 | 1 | agent skills, `find`, pipeline |
| Yang Zhong | 13 | 1 | sandbox, resource limits, two leak fixes |
| Zhiyuan Tao | 14 | 1 | LLM loop, real-model experiment, hard cases |
| Yaohui Li | 5 | 3 | frontend, diff view, history |
| Zichen Yuan | 59 | 1 | integration, ownership CI, evaluation, merges |

> Commit counts include merge and integration commits and are **not** a measure of
> effort; hours in the table above take precedence.

### 8.2 Self-reflection (each member, ~200 words)

> **Template — do not write "I learned a lot".** Each member answers three
> questions in their own words.

```text
1. The hardest decision in my layer was ____, because I had to choose between
   ____ and ____.
2. I was initially wrong about ____; I found out because ____.
3. If I did it again, I would ____.
```

**Yang Zhong.** (1) The hardest decision in my layer was how far isolation should
go, because I had to choose between a directory-level sandbox the team could
finish and integrate within two weeks, and containerisation that would have been
more defensible but would not have shipped. I chose the former, and then paid for
it by being explicit about what it does not protect against; the measurement that
settled it was cost, since every extra isolation layer was another week of
integration we did not have. (2) I was initially wrong about `__exit__`: I assumed
that leaving a `with` block was enough to clean up after a failed setup. It is not
— when `__enter__` raises, `__exit__` never runs. I found out only when a test that
intercepted `mkdtemp` showed the directory still on disk after construction had
failed; the test cost three lines, and the defect had been there since the first
commit. (3) If I did it again, I would write the failure-path tests before the
happy path. Both leaks I found sat on the error path, and both stayed invisible for
a week because every test exercised the successful case first — a test that cannot
fail is worse than no test, because it certifies the wrong thing.

**Student bio** (2–3 sentences each): who you are, your background, what you
worked on, what you are interested in now.

**Yang Zhong** — undergraduate in the Department of Computer Science, City
University of Hong Kong (Dongguan). She built the sandbox and resource-control
layer of the repair agent: copy isolation, the task-level time budget, output
truncation, and the two leak fixes those tests exposed. She is currently
interested in developer tooling and in the reliability of code written by
language models.

---

## 9. References

> **Each member adds the works they cited, IEEE numeric style. Renumber at the
> end. No invented references.**

```text
[1]
[2]
```

---

## Appendix A — Weekly evidence index

```text
course_evidence/
├── team/week01..week13/     team goals, reviews, wrap-up notes
├── A/week01..week13/        backend evidence
├── B/…  C/…  D/…  E/…  F/…
```

## Appendix B — Reproduction

```powershell
git clone https://github.com/CS5351-Group01/CS5351-Group01.git
cd CS5351-Group01
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1   # env + deps + tests
.\.venv\Scripts\python.exe -m pytest tests -q               # 123 passed
.\.venv\Scripts\python.exe -m eval.run_experiments          # 7 cases
.\.venv\Scripts\python.exe run.py                           # serve, open browser
```

---

## Submission checklist

```text
□ Title page: group number, team name, project title, all names + student IDs,
  GitHub link
□ ~10,000 words (excluding figures, tables, self-reflection, references)
□ IEEE Transactions on Software Engineering format (official Word template)
□ Related Work has real citations, nothing invented
□ Software Process: one subsection per sprint + burndown chart
□ Evaluation includes a comparison with existing tools
□ Contribution table filled with hours (or an explicit statement of equal split)
□ Every member has a bio and a self-reflection
□ References correspond one-to-one with in-text citations
□ Exported to PDF, submitted by one representative
□ GitHub link re-checked in a private browser window
```
