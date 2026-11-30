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

Each member answers the same three questions in their own words.

---

**1. The hardest decision in my layer was** designing the command pipeline (e.g., `ls: . | read: main.py`). I had to choose between modifying every low-level skill to handle chained inputs or restructuring the core `run` dispatcher to parse and recursively execute commands. I chose the latter because it kept individual skills atomic and decoupled, avoiding pipeline-specific state pollution.

**2. I was initially wrong about** how `grep` handled binary files. I assumed `errors="replace"` would safely intercept any byte sequence. I found out when a test with `\x00` and `\x01` bytes crashed the entire suite instead of returning a string. This taught me that defensive testing requires malicious, corrupted inputs, not just realistic text files.

**3. If I did it again, I would** write boundary tests (empty directories, binary files, path traversals) before the feature code. I initially focused on making `find` and `pipeline` work for normal inputs, only later realizing that extreme edge cases required internal logic adjustments. Writing tests first (TDD) would have exposed these flaws earlier, avoiding the need to refactor the dispatch logic afterward.

**Student bio:** I am Huiyan Hu, a computer science student interested in backend architecture and automated testing. In this project, I worked on the Agent Core layer, focusing on skill dispatch, path security, and memory management. I am now interested in building more resilient and secure AI agents for code automation.

---

---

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

worked on, what you are interested in now.

**Yang Zhong** — undergraduate in the Department of Computer Science, City
University of Hong Kong (Dongguan). She built the sandbox and resource-control
layer of the repair agent: copy isolation, the task-level time budget, output
truncation, and the two leak fixes those tests exposed. She is currently
interested in developer tooling and in the reliability of code written by
language models.

---

---

**Zhiyuan Tao (D)**

1. *The hardest decision in my layer was* how to guarantee that the system's output was truly generated by the real model, *because I had to choose between* implicitly falling back to a fake model for convenience and explicitly failing when the API key was missing. I chose the latter (Fail-Fast) to ensure verifiability.
2. *I was initially wrong about* trusting the first experiment results blindly; *I found out because* the iteration times were suspiciously identical to the scripted baseline. This led to the discovery of the silent degradation bug in `default_client()`. 
3. *If I did it again, I would* implement strict observability from day one, ensuring any fallback emits loud errors. I would also construct hard boundary test cases (like the unhashable dictionary trap) much earlier to stress-test the model's true capabilities rather than testing on "easy" bugs.

**Student bio**: Zhiyuan Tao is an undergraduate student majoring in Computer Science. In this project, he was responsible for the LLM orchestration layer, focusing on prompt construction, real-model integration, and the closed-loop repair mechanism. His current research interests include LLM-based agents and automated software engineering.

---

---

**Ye Ji — TODO.** The owner must add the same three answers and a short bio.

**Yaohui Li — TODO.** The owner must add the same three answers and a short bio.

**Zichen Yuan — TODO.** The owner must add the same three answers and a short bio.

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
