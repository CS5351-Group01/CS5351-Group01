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

### 3.1 Full-file output instead of diffs

Asking the model to produce a unified diff introduces a significant architectural risk: applying a diff requires a correct and robust patch applier. Any bug in this applier — such as an off-by-one error in line offsets, or a failure to handle contextual mismatches — becomes fundamentally indistinguishable from a genuine bug in the model's repair logic. This ambiguity makes debugging exceedingly difficult. By mandating that the model output the **complete corrected file** instead of a diff, we deliberately eliminate the need for a patch applier entirely. The system simply overwrites the target file with the model's full output. This design choice **significantly narrows the system's failure surface**: if the repaired code subsequently fails the tests, we can confidently attribute the failure solely to the generated code, rather than to a faulty patching mechanism. It keeps the execution pipeline simple and deterministic, which is essential for building a reliable multi-turn repair system.

### 3.2 Unit tests as the oracle

Verification is central to our system's reliability. Rather than relying on manual human inspection, which is inherently slow and inconsistent, or subjective self-assessment by the model, which is often unreliable, we use the standard `pytest` framework as a programmable oracle. When the sandbox executes the test suite, the process exit code provides a clear, binary signal of success or failure. More importantly, the assertion messages and traceback information provide detailed diagnostics about *why* a specific test failed. This transforms the abstract claim of "the bug is fixed" into a verifiable, reproducible truth. We capture both standard output and standard error to extract the exact failure context, ensuring the subsequent repair rounds receive accurate diagnostic feedback. The test suite remains the single, objective judge of correctness, eliminating human bias from the verification loop.

### 3.3 Process isolation and resource limits

Executing untrusted or AI-generated code poses significant security and stability risks to the host system. To mitigate these risks, we implement minimal yet necessary controls through process isolation. Each repair round runs in a **fresh temporary directory copy**, ensuring that the original uploaded file remains completely untouched; this directory copy serves as our absolute baseline for safety. We enforce a strict **wall-clock time budget** to prevent infinite loops or runaway processes from hanging the server. Additionally, we apply an **output cap** to avoid memory exhaustion caused by excessively verbose test logs. While this directory-based sandbox provides sufficient isolation for our single-file context, we explicitly acknowledge that it is not a hardened container. We plan to implement container-level isolation in future work to further harden the execution environment against malicious code execution.

### 3.4 Iterative repair

One-shot generation often fails on complex bugs that require reasoning about boundary conditions and state changes. Our system transforms the repair process from a single guess into a **feedback-guided search**. By feeding the truncated failure output from the sandbox back into the next prompt, the model receives concrete, specific evidence of its previous mistakes, allowing it to correct its reasoning rather than guessing blindly. We implement a hard cap of **three rounds** for this iterative loop. This budget is carefully chosen to balance computational cost against the diminishing returns of further iteration. Empirically, if the model cannot resolve the issue after two distinct error contexts, additional rounds rarely succeed without human intervention. Three rounds provide enough room for self-correction without wasting resources on hopeless cases, keeping the overall system efficient and responsive.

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

### 4.3 Sandbox and resource control (~600 words, Yang Zhong)

Source material: `REPORT.md` §4.3, already written in Chinese — translate and
extend. Must cover the three protections, each tied to a real failure:

1. **Copy isolation** — the project is copied to a temporary directory and
   removed on exit. Two leaks were found while testing this: a failure during
   `__enter__` left the directory behind because `__exit__` is never called
   (found by intercepting `mkdtemp`), and a missing working directory raised
   `NotADirectoryError` straight through the caller because only
   `TimeoutExpired` was caught.
2. **Time budget** — a per-call timeout alone does not bound a task: three rounds
   stuck for 60 s each is 180 s. A `TimeBudget` gives the whole task 120 s and
   each call takes `min(per-call timeout, remaining budget)`; once exhausted, no
   further subprocess is started.
3. **Output cap** — a test that prints a hundred thousand lines inflates both
   memory and the prompt. The first implementation silently sliced the tail; the
   current one keeps the tail (where the summary lives), inserts an explicit
   truncation marker, and exposes `RunResult.truncated`.

Also state explicitly why this is **minimal sufficiency** rather than container
isolation — and that container isolation is future work.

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
| Yang Zhong | | | | | |
| Huiyan Hu | 8 | 12 | 14 | 34 | |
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

**1. The hardest decision in my layer was** designing the command pipeline (e.g., `ls: . | read: main.py`). I had to choose between modifying every low-level skill to handle chained inputs or restructuring the core `run` dispatcher to parse and recursively execute commands. I chose the latter because it kept individual skills atomic and decoupled, avoiding pipeline-specific state pollution.

**2. I was initially wrong about** how `grep` handled binary files. I assumed `errors="replace"` would safely intercept any byte sequence. I found out when a test with `\x00` and `\x01` bytes crashed the entire suite instead of returning a string. This taught me that defensive testing requires malicious, corrupted inputs, not just realistic text files.

**3. If I did it again, I would** write boundary tests (empty directories, binary files, path traversals) before the feature code. I initially focused on making `find` and `pipeline` work for normal inputs, only later realizing that extreme edge cases required internal logic adjustments. Writing tests first (TDD) would have exposed these flaws earlier, avoiding the need to refactor the dispatch logic afterward.

**Student bio:** I am Huiyan Hu, a computer science student interested in backend architecture and automated testing. In this project, I worked on the Agent Core layer, focusing on skill dispatch, path security, and memory management. I am now interested in building more resilient and secure AI agents for code automation.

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
