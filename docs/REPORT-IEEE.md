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

The landscape of LLM-based software engineering has evolved from simple code generation to more autonomous systems. This section reviews four representative works from 2024 that directly inform the design of our closed-loop repair agent.

**SWE-agent** (Yang et al., 2024) introduces the concept of an Agent-Computer Interface (ACI) to mediate how a language model interacts with a codebase. The **input** is a GitHub issue and the entire repository. Its **verification** method relies on executing the repository's existing test suite via the ACI, which allows the agent to create/edit files and run tests. **Multi-turn capability**: Yes. SWE-agent operates in an iterative loop where the agent observes the output of its actions (e.g., test failures) and decides on subsequent commands based on rich, structured feedback.

**AutoCodeRover** (Zhang et al., 2024) takes a more software-engineering-oriented approach. Its **input** is a GitHub issue, enriched by building an abstract syntax tree (AST) to represent program structure. **Verification** is achieved through a combination of spectrum-based fault localization using the test suite and dynamic code search. **Multi-turn capability**: Yes. AutoCodeRover employs an iterative search process, refining its understanding by repeatedly querying the codebase structure and test feedback, ultimately converging on a patch.

**Agentless** (Xia et al., 2024) presents a stark contrast to agent-based approaches. Its **input** is a GitHub issue and the repository. **Verification** is performed as part of a structured, three-phase pipeline: localization, repair, and patch validation. The critical difference is that **Agentless does not support open-ended multi-turn interaction**. The LLM follows a fixed, interpretable workflow rather than autonomously deciding future actions. This achieves high performance on SWE-bench Lite at a low cost.

**RepairAgent** (Bouzenia et al., 2024) frames program repair as an autonomous agent task. Its **input** is a buggy program and its associated test suite. **Verification** is performed by executing the tests. **Multi-turn capability**: Yes, and highly flexible. RepairAgent treats the LLM as an agent that can freely interleave gathering bug information, gathering repair ingredients, and validating fixes, using a dynamically updated prompt and a finite-state machine.

**Positioning**: While sharing the multi-turn iterative paradigm of SWE-agent, AutoCodeRover, and RepairAgent, our work places a unique emphasis on **verifiability and reproducibility**. Rather than relying on a complex, open-ended agent loop or a rigid single-pass pipeline, we implement a tightly constrained closed-loop repair mechanism. Every generated patch is immediately and automatically validated against the project's test suite inside a secure sandbox. This ensures each iteration is grounded in objective, executable evidence, making the process transparent and auditable. Furthermore, unlike these tools that require a full repository, our system is designed as a web-based interface for single-file uploads, lowering the barrier for everyday developers.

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

The corpus is deliberately stratified. The five "easy" cases test basic syntax and semantic repair. The two "hard" cases are specifically designed to break naive pattern matching and require multi-turn reasoning: `plural` requires handling the singular/plural boundary (e.g., 1 year vs. 2 years), and `dedup` requires preserving order while handling unhashable dictionary objects, which breaks standard `set()`-based solutions.

### 6.2 Results

| Case | Scripted baseline | `deepseek-chat` |
|---|---|---|
| five easy cases | pass, 1 round | pass, 1 round |
| `plural` (hard) | **fail after 3 rounds** | **pass on round 2** |
| `dedup` (hard) | **fail after 3 rounds** | **pass on round 2** |
| pass rate | 5/7 ≈ 71 % | 7/7 = 100 % |

![Repair rate comparison](assets/repair_rate.png)

Overall, the real model (`deepseek-chat`) achieves a **100% pass rate (7/7)** with an average of **1.29 iterations**. In contrast, the scripted baseline (`FakeLLM`), which can only replay a fixed answer key, achieves a **71% pass rate (5/7)** and fails both hard cases even after exhausting the three-round limit.

### 6.3 What the numbers do and do not show

**They show** that the whole chain — upload, generation, sandbox verification, feedback-driven retry — works end to end, and that the loop genuinely contributes on hard cases.

**They do not show** that the model is strong. The five easy cases are superficial errors that either client repairs in one round. The evidential weight sits entirely in the hard-case row: 0% versus 100%. The fact that the real model failed its first attempt on both hard cases but succeeded on the second round is the direct, observable proof that our closed-loop feedback mechanism works. Reporting 7/7 alone without the 5/7 baseline would have demonstrated nothing.

*(Note: We also experienced a silent degradation issue during early testing where the real model fell back to the scripted baseline due to missing API keys. We fixed this by enforcing client identity logging, which is why the results here are guaranteed to be from the real model.)*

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
| Zhiyuan Tao | 8 | 12 | 14 | 34 | 1.00 |
| Ye Ji | 8 | 10 | 16 | 34 | 1.00 |
| Yang Zhong | 10 | 12 | 12 | 34 | 1.00 |
| Huiyan Hu | 8 | 12 | 14 | 34 | 1.00 |
| Yaohui Li | 8 | 10 | 16 | 34 | 1.00 |

**Mean** over the five recorded members: 34 h; each ratio is therefore 1.00.
The team lead's hours are to be filled before submission.

### 8.1.1 Contribution justification

Each member states what the hours were spent on. These are the statements the
mark allocation is based on.

**Zhiyuan Tao (LLM loop, 34 h).** Sprint 1: learned the closed-loop architecture
and client interface, set up the local Python 3.13 environment, wrote 19 boundary
tests (timeout, empty file, no code block), and helped fix the sandbox's Windows
path error. Sprint 2: connected the DeepSeek model and diagnosed the silent
fallback that was producing fake results; built the two hard cases (`plural`,
`dedup`) that demonstrate the fail-then-succeed loop; wired the cross-module
`TimeBudget` interface. Sprint 3: integrated the hard cases into `examples/` and
resolved the CI permission conflict, ran the baseline-versus-model comparison
(5/7 vs 7/7), and wrote the Related Work and Evaluation sections.

**Ye Ji (backend, 34 h).** Sprint 1: read the five-layer skeleton and interface
contract, wrote the role and boundary document, joined the JWT design discussion.
Sprint 2: added authentication and upload boundary tests (expired and tampered
tokens, duplicate e-mail, size limit, empty file, cross-user 404), implemented
the `.py` whitelist and task-ownership rule. Sprint 3: implemented per-round
progress (`iterations` and `message` written by `task_runner`), end-to-end
verification, and the Week 11–13 evidence.

**Yang Zhong (sandbox, 34 h).** Sprint 1: mapped the six-layer skeleton and the
ownership boundaries, fixed a broken local interpreter PATH, brought the baseline
suite to 48 passing tests, hardened the five isolation tests and fixed the two
resource leaks they exposed. Sprint 2: introduced the task-level `TimeBudget` and
`truncate_output` with an explicit truncation marker, added `failure_reason()`,
and covered the file-count and size limits. Sprint 3: verified budget wiring
through the full repair flow and wrote the corresponding report sections.

**Huiyan Hu (agent layer, 34 h).** Sprint 1: learned the architecture and the
`roles.json` ownership rules, read `core.py`, `skills.py` and `memory.py`, and ran
the environment and CI flow. Sprint 2: boundary testing (path traversal, empty
directories, oversized files), stability tests, and enforcement of the
"three consecutive green runs" acceptance rule. Sprint 3: implemented the `find`
skill (glob matching with traversal blocking), refactored `run` for pipeline
dispatch, and wrote the Preliminaries section.

**Yaohui Li (frontend, 34 h).** Sprint 1: learned the five-layer structure and the
GitHub workflow, agreed the frontend scope and the backend interface. Sprint 2:
mapped the user flow (login, upload, polling, result) and wrote the frontend
acceptance steps. Sprint 3: implemented filename and size display, the
"changes only" toggle, task history and diff contrast, co-debugged live round
progress with the backend, re-ran the three browser acceptance scenarios, and
prepared the report figures.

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

**Zhiyuan Tao (D)**

1. *The hardest decision in my layer was* how to guarantee that the system's output was truly generated by the real model, *because I had to choose between* implicitly falling back to a fake model for convenience and explicitly failing when the API key was missing. I chose the latter (Fail-Fast) to ensure verifiability.
2. *I was initially wrong about* trusting the first experiment results blindly; *I found out because* the iteration times were suspiciously identical to the scripted baseline. This led to the discovery of the silent degradation bug in `default_client()`. 
3. *If I did it again, I would* implement strict observability from day one, ensuring any fallback emits loud errors. I would also construct hard boundary test cases (like the unhashable dictionary trap) much earlier to stress-test the model's true capabilities rather than testing on "easy" bugs.

**Student bio**: Zhiyuan Tao is an undergraduate student majoring in Computer Science. In this project, he was responsible for the LLM orchestration layer, focusing on prompt construction, real-model integration, and the closed-loop repair mechanism. His current research interests include LLM-based agents and automated software engineering.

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
