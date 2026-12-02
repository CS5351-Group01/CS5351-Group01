# Web-based Multi-turn Code Repair Agent

---

## Title Page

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

---

## Abstract

Large language models can propose fixes for buggy code, but a proposal is not a verified repair: the user must still paste it back and discover for themselves whether the tests pass. We present a web-based multi-turn code repair agent that closes this gap. A user uploads a `.py` file in the browser; the system asks a model for the complete corrected file, applies it inside an isolated sandbox copy, runs the project's real `pytest` suite, and feeds the truncated failure output back to the model for up to three rounds. The uploaded original is never modified. The system is organised in five layers (frontend, API, LLM orchestration, sandbox, agent tools), covered by 123 automated tests and a CI guard that enforces per-directory code ownership. On seven seeded defects a scripted baseline repairs 5 of 7; `deepseek-chat` repairs 7 of 7, and both hard cases fail on the first round and succeed on the second. The gain comes from the feedback loop, not from one-shot generation.

---

## 1. Introduction

### 1.1 Background and problem

Model-based coding assistants — IDE completion, chat-style code editing — stop at the same point: they propose. Whether the proposal is correct is discovered later, by the user, after pasting the code back and running the tests. Two things therefore never happen inside the tool.

First, there is no verification. The model says the bug is fixed and nothing in the system confirms it. The claim and the evidence are the same artefact.

Second, there is no feedback. The concrete failure — which assertion broke, on which line, with which exception — never returns to the model. The next attempt, if any, is a fresh guess rather than a correction.

For a one-line typo the cost of manual verification is tolerable. As soon as a change involves several rounds or several boundary conditions, the user carries the entire verification burden while the tool's contribution stays at the level of language.

### 1.2 What existing approaches do, and why they are not enough

Existing work falls into three groups.

IDE and chat assistants generate suggestions and leave execution and verification to the user. The barrier to entry is low; the cost is that failure information never re-enters the loop.

Research-grade automated repair prototypes wrap a model in an agent that can run commands and tests inside a real repository. Their repair capability is much stronger than a single completion. They are, however, built for command-line and research settings, and they assume the user owns a complete repository with a runnable test suite — not the common case of "I have one file and a failing test".

Repair benchmarks and datasets measure a model on a fixed corpus. They evaluate models, not usable tools.

The shared gap is this: nobody has turned generate → verify → feed the failure back into a tool a normal developer can drive, with every round observable, and nobody has made "it is fixed" a measurable, comparable experiment.

### 1.3 Our idea

Move verification inside the system. The model's output is no longer a suggestion for a human to check; it is a candidate patch that must pass the tests. If the tests fail, the failure output becomes the input to the next round. What the user sees is not "I suggest you change this line" but "I changed it and the tests pass" — or "three rounds in, it still fails, and here is why each round failed".

### 1.4 Our solution

The agent is organised as five independently testable layers. The browser uploads a single Python file; the API layer authenticates the user, enforces a `.py` whitelist, stores the file read-only and dispatches a background task. The orchestration layer asks the model for a complete corrected file, extracts the code block from the reply, and hands it to the sandbox. The sandbox copies the project into a temporary directory, writes the file there, and runs the project's own pytest suite under a wall-clock budget with an output cap. If the tests fail, the truncated failure summary is appended to the next prompt and the loop repeats, up to three rounds. The original upload is never written to. The frontend shows the round number as it advances and, at the end, a side-by-side diff of the original and the repaired file.

### 1.5 Evaluation

We evaluated on seven seeded defects — five common mistakes and two hard cases that require reasoning about boundary conditions and data structures. A scripted baseline that can only replay a fixed fix table repairs 5 of 7; `deepseek-chat` repairs 7 of 7.

The headline number is not the interesting one. On the two hard cases the baseline fails all three rounds, while the real model fails round one and succeeds on round two. That difference is the evidence that the loop, rather than one-shot generation, is doing the work — and it is why the corpus deliberately contains cases the baseline cannot solve.

---

## 2. Related Work

The landscape of LLM-based software engineering has evolved from simple code generation to more autonomous systems. This section reviews four representative works from 2024 that directly inform the design of our closed-loop repair agent.

SWE-agent (Yang et al., 2024) introduces the concept of an Agent-Computer Interface (ACI) to mediate how a language model interacts with a codebase. The input is a GitHub issue and the entire repository. Its verification method relies on executing the repository's existing test suite via the ACI, which allows the agent to create/edit files and run tests. Multi-turn capability: Yes. SWE-agent operates in an iterative loop where the agent observes the output of its actions (e.g., test failures) and decides on subsequent commands based on rich, structured feedback.

AutoCodeRover (Zhang et al., 2024) takes a more software-engineering-oriented approach. Its input is a GitHub issue, enriched by building an abstract syntax tree (AST) to represent program structure. Verification is achieved through a combination of spectrum-based fault localization using the test suite and dynamic code search. Multi-turn capability: Yes. AutoCodeRover employs an iterative search process, refining its understanding by repeatedly querying the codebase structure and test feedback, ultimately converging on a patch.

Agentless (Xia et al., 2024) presents a stark contrast to agent-based approaches. Its input is a GitHub issue and the repository. Verification is performed as part of a structured, three-phase pipeline: localization, repair, and patch validation. The critical difference is that Agentless does not support open-ended multi-turn interaction. The LLM follows a fixed, interpretable workflow rather than autonomously deciding future actions. This achieves high performance on SWE-bench Lite at a low cost.

RepairAgent (Bouzenia et al., 2024) frames program repair as an autonomous agent task. Its input is a buggy program and its associated test suite. Verification is performed by executing the tests. Multi-turn capability: Yes, and highly flexible. RepairAgent treats the LLM as an agent that can freely interleave gathering bug information, gathering repair ingredients, and validating fixes, using a dynamically updated prompt and a finite-state machine.

Positioning: While sharing the multi-turn iterative paradigm of SWE-agent, AutoCodeRover, and RepairAgent, our work places a unique emphasis on verifiability and reproducibility. Rather than relying on a complex, open-ended agent loop or a rigid single-pass pipeline, we implement a tightly constrained closed-loop repair mechanism. Every generated patch is immediately and automatically validated against the project's test suite inside a secure sandbox. This ensures each iteration is grounded in objective, executable evidence, making the process transparent and auditable. Furthermore, unlike these tools that require a full repository, our system is designed as a web-based interface for single-file uploads, lowering the barrier for everyday developers.

---

### Evaluation practices and what they leave out

Automated program repair has a long tradition of benchmark-driven evaluation. The dominant protocol fixes a dataset of defects, runs a tool over each one, and reports the fraction of defects for which a patch is produced that passes the supplied tests — the "pass@k" or "repair rate" of the tool. This protocol has been extremely productive: it made results comparable across tools and forced the field to agree on what a successful repair is. It also has two consequences that matter for a project like ours.

First, the unit of evaluation is the *tool*, not the *interaction*. A benchmark does not record how many attempts were needed, what the failure looked like, or whether a human would have accepted the patch. For a research paper that is the right abstraction; for a tool a developer drives in a browser, the intermediate states are most of the value, because they are what the user acts on.

Second, benchmark corpora are drawn from real projects with existing test suites. That selection is what makes the results meaningful — and it is also what makes the setting different from "I have one file and it is broken", where no suite exists until someone writes one. Our evaluation is deliberately smaller and less ambitious than a benchmark: seven seeded defects at two difficulty levels, used to test whether the feedback loop contributes anything, not to estimate a general repair rate.

We therefore position this project as an *applied* system rather than a new repair technique. The claim is not that our agent repairs more defects than the systems above; it is that the two mechanisms those systems validate — execution in a sandbox and feedback of failures — can be assembled into a small, observable, reproducible tool, and that a two-tier corpus is enough to show the loop doing work on cases a lookup table cannot handle.

## 3. Preliminaries

### 3.1 Full-file output instead of diffs

Asking the model to produce a unified diff introduces a significant architectural risk: applying a diff requires a correct and robust patch applier. Any bug in this applier — such as an off-by-one error in line offsets, or a failure to handle contextual mismatches — becomes fundamentally indistinguishable from a genuine bug in the model's repair logic. This ambiguity makes debugging exceedingly difficult. By mandating that the model output the complete corrected file instead of a diff, we deliberately eliminate the need for a patch applier entirely. The system simply overwrites the target file with the model's full output. This design choice significantly narrows the system's failure surface: if the repaired code subsequently fails the tests, we can confidently attribute the failure solely to the generated code, rather than to a faulty patching mechanism. It keeps the execution pipeline simple and deterministic, which is essential for building a reliable multi-turn repair system.

### 3.2 Unit tests as the oracle

Verification is central to our system's reliability. Rather than relying on manual human inspection, which is inherently slow and inconsistent, or subjective self-assessment by the model, which is often unreliable, we use the standard `pytest` framework as a programmable oracle. When the sandbox executes the test suite, the process exit code provides a clear, binary signal of success or failure. More importantly, the assertion messages and traceback information provide detailed diagnostics about why a specific test failed. This transforms the abstract claim of "the bug is fixed" into a verifiable, reproducible truth. We capture both standard output and standard error to extract the exact failure context, ensuring the subsequent repair rounds receive accurate diagnostic feedback. The test suite remains the single, objective judge of correctness, eliminating human bias from the verification loop.

### 3.3 Process isolation and resource limits

Executing untrusted or AI-generated code poses significant security and stability risks to the host system. To mitigate these risks, we implement minimal yet necessary controls through process isolation. Each repair round runs in a fresh temporary directory copy, ensuring that the original uploaded file remains completely untouched; this directory copy serves as our absolute baseline for safety. We enforce a strict wall-clock time budget to prevent infinite loops or runaway processes from hanging the server. Additionally, we apply an output cap to avoid memory exhaustion caused by excessively verbose test logs. While this directory-based sandbox provides sufficient isolation for our single-file context, we explicitly acknowledge that it is not a hardened container. We plan to implement container-level isolation in future work to further harden the execution environment against malicious code execution.

### 3.4 Iterative repair

One-shot generation often fails on complex bugs that require reasoning about boundary conditions and state changes. Our system transforms the repair process from a single guess into a feedback-guided search. By feeding the truncated failure output from the sandbox back into the next prompt, the model receives concrete, specific evidence of its previous mistakes, allowing it to correct its reasoning rather than guessing blindly. We implement a hard cap of three rounds for this iterative loop. This budget is carefully chosen to balance computational cost against the diminishing returns of further iteration. Empirically, if the model cannot resolve the issue after two distinct error contexts, additional rounds rarely succeed without human intervention. Three rounds provide enough room for self-correction without wasting resources on hopeless cases, keeping the overall system efficient and responsive.

---

### 3.5 Why an explicit prompt contract

Prompts are usually described as text handed to a model. In a closed loop they are better understood as an interface contract, because three different components depend on them: the model must return something the parser can consume, the sandbox must receive a syntactically valid file, and the next round must be able to reason about what changed. When the contract is implicit, failures do not announce themselves as prompt problems; they surface later as a `NameError` in the sandbox or as an empty candidate, and the team investigates the wrong layer.

We therefore write the contract down as four rules — return the complete file, put it in exactly one code block, print nothing outside that block, keep existing names and interfaces, and change only what the failing tests require — and we treat a violation as a first-class outcome with its own message rather than as an exception. This turns the most common model failure, "it answered in prose instead of code", into one wasted round that the loop can recover from.

A second reason for an explicit contract is testability. Because the parser is the only component that interprets model output, it can be tested with fixtures instead of with a model: a unit test feeds it a fenced block, a block with trailing prose, and a reply with no block at all, and asserts which case is which. Without that boundary, testing the loop would require a network call and a paid model.

## 4. Solution

### 4.1 Overview

Five layers, each with exactly one reason to change:

| Layer | Responsibility | Deliberately does not |
|---|---|---|
| `frontend` | upload, poll, render the diff | make business decisions |
| `app` | auth, storage, task dispatch | touch the model or the sandbox |
| `llm` | build prompts, parse, decide retries | read or write files |
| `sandbox` | copy, execute, enforce limits | know what "repair" means |
| `agent` | atomic operations on a workspace | know what "a round" is |

Two design decisions carry most of the architecture. First, the model returns a complete file, not a diff, so the system never needs a patch applier. Second, every round runs in a fresh temporary copy, so a malformed model output can never damage the uploaded original.

### 4.2 Backend and API

The API exposes seven endpoints: `register`, `login`, `me`, `POST /tasks`, `GET /tasks`, `GET /tasks/{id}` and `GET /tasks/{id}/original`. They are grouped into three routers — authentication, tasks and the original-file download — so that each router has a single concern and can be tested in isolation.

Authentication is implemented on the standard library rather than with a third-party package: passwords are derived with PBKDF2, tokens are signed with HMAC-SHA256, and the header and payload are base64url-encoded. This keeps the dependency surface small and makes the token format explicit in our own tests. Every task endpoint resolves the current user from the token and filters by owner, so requesting another user's task returns 404 rather than 403 — we deliberately do not reveal whether the identifier exists.

A task moves through `pending → running → success | failed`. The runner writes the round number and a one-line outcome to the database at the end of every round, so the browser can display "round 2 of 3" while the task is still running. Each task runs in its own background thread; there is no queue and therefore no concurrency limit, which is recorded as a limitation.

Two constraints are enforced before any model call. The upload suffix must be `.py`, checked against `ALLOWED_SUFFIXES` before the file is read, so an unexpected 1 MB binary is rejected without being loaded into memory; and the file size is bounded. The original-file endpoint returns the file content only — never a server path — which prevents leaking the layout of the host filesystem.

### 4.3 Sandbox and Resource Control

The repair loop executes code that a language model has just generated, which is untrusted by construction: it may fail to parse, loop forever, print unbounded output, or try to write outside the project. The sandbox layer is therefore not a thin wrapper around `subprocess`; it decides what a single repair attempt is allowed to influence. It provides three protections, and each exists because of a failure observed during development rather than because of a checklist.

Copy isolation. Every attempt runs on a copy of the project in a temporary directory, deleted when the `with` block exits; the uploaded original is only read. Two leaks were found while testing this guarantee. First, `__enter__` creates the temporary directory before copying, so a failure during the copy — a missing source directory, or one of the size limits below — propagates out of `__enter__`; because `__exit__` is then never called, the directory survives forever. The leak is invisible from the test's own assertion, which is why the test intercepts `mkdtemp` and asserts against the path it returns. Second, `run_pytest` started its subprocess with `cwd` set to the sandbox root; when that root had disappeared, `subprocess.run` raised `NotADirectoryError`, but the implementation caught only `TimeoutExpired`. The exception reached the caller and turned one failed round into a failed request. Both are now regression-tested: the first by cleaning up inside `__enter__`, the second by catching `OSError` and returning a failed `RunResult` instead of raising.

Time budget. A per-call timeout does not bound a task. With `max_iters = 3` and a 60-second per-call timeout, three pathological rounds take 180 seconds, and nothing in the loop notices that the user is still waiting. A `TimeBudget` object is created once per task with a total of 120 seconds; each call receives `min(per-call timeout, remaining budget)`, so no single call can overshoot the task. Once the budget is exhausted, `run_pytest` starts no further subprocess and returns a failed result immediately, with `duration_ms == 0`. This matters more than it appears: the guarantee holds even if the caller ignores `timed_out` and keeps looping, which is precisely the kind of bug this style of code attracts. The test asserts both halves — that the first round is genuinely interrupted, and that the second and third start no process. One honest limitation: the budget is checked before each call rather than enforced by a watchdog, so a task can overrun by at most the last slice it was allowed to start.

Output cap. A failing test can print hundreds of kilobytes, inflating both process memory and the prompt sent back to the model. The first implementation kept the last 8000 characters with a plain slice. That is silent data loss: the caller cannot distinguish a short failure from a truncated one, and neither can the model. The current implementation still keeps the tail — pytest's summary lives there — but prefixes an explicit `[output truncated]` marker and sets `RunResult.truncated`, which is also surfaced in the feedback text.

Two bounds complete the picture: at most 5000 files and 50 MB are copied, and both limits raise `SandboxError` before any execution begins.

These protections are deliberately minimally sufficient rather than container isolation. The sandbox runs with the same privileges as the server, so generated code that opened `%USERPROFILE%\.ssh` or dialled out would still succeed, and only the direct child process is guaranteed to be terminated. Containerisation, or an OS-level job object with memory and CPU quotas, is future work. What the current design does buy is narrower but real: the three failure modes actually observed — a corrupted project, a hung worker, an unbounded log — cannot escape the attempt that caused them.

### 4.4 Frontend and interaction

The page follows a three-state flow: upload, poll, result. After a successful upload the page polls `GET /tasks/{id}`; while the task is running it renders the current round and the last message, so the user sees progress instead of a spinner.

The comparison view is built without a diff library. We implement a line-level LCS of roughly thirty lines, then walk the resulting alignment to produce two columns with strictly paired row numbers: a deleted line gets a number on the left and an empty slot on the right, and vice versa for insertions. A generic diff library was rejected because it emits hunk headers rather than a row-aligned table, and re-aligning its output would have cost more than writing the LCS directly.

The "changes only" toggle is implemented by tagging unchanged rows with a CSS class and hiding them, rather than by re-rendering the comparison. Switching the filter is therefore a class change on a container, which keeps the interaction immediate even for files of several hundred lines.

The history list is a plain `GET /tasks` call rendered as a table; each row links back to the task detail. The status region carries `role="status"` and the toggle controls are associated with their panel through `aria-controls`, so a screen reader announces round changes and can describe what the toggle affects.

### 4.5 The prompt contract and output parsing

The prompt is assembled by a single function that takes the filename, the current source, an optional feedback string and the round counter. It is a plain function returning a string, which is what allows the runner to be tested without a model.

The prompt has three parts: a fixed rule block, a round marker (`round 2 of 3`), and the current source inside a fenced Python block. When feedback exists — that is, from the second round onwards — a fourth part is appended: the previous failure output in a plain fenced block, followed by one instruction to produce a new complete file based on it. The ordering is deliberate: rules first so they are not diluted by context, source before failure so the model reads the code with the error in hand.

The rule block states five things: return the complete file; put it in exactly one Python code block; print nothing outside that block, no explanations and no diff; preserve existing function, module and interface names; and change only what the failing tests require, without opportunistic refactoring. The last rule matters more than it looks. Without it the model tends to "improve" unrelated code, which occasionally fixes the tests but makes the comparison view useless, because the user can no longer tell which lines were the repair.

Parsing is a separate component (`agent.patch.extract_code_block`) that scans the reply for a fenced block and returns its content, or `None` when there is no block. Everything else in the reply is discarded. This is the only place where model output is interpreted, which is why it can be exercised with fixtures: a well-formed reply, a reply with prose before and after the block, and a reply with no block. The no-block case is not an exception — it is a normal round outcome, recorded as `round N: the reply contained no code block`, with feedback set to a short instruction to return only the file. The loop then counts that as a used round.

### 4.6 The repair loop, step by step

The loop lives in one function and is the only place that knows what a "round" is. It opens a sandbox workspace, reads the current source, and then iterates up to `max_iters` times.

Each iteration builds the prompt, calls the client, parses the candidate, writes it into the sandbox copy and runs pytest. Three outcomes are distinguished. If there was no code block, the round is recorded and the loop continues with corrective feedback. If the tests pass, the loop returns immediately with `success=True`, the number of rounds used, the final code and the per-round history. If the run timed out against the shared budget, the loop returns `success=False` immediately rather than attempting another round, because a new round would start another subprocess with no budget left to run it. Otherwise the failure summary becomes the next round's feedback and the loop continues.

Two details are worth stating explicitly. First, the budget object is created once, before the workspace is opened, and passed into every `run_pytest` call, so the limits apply to the task and not to the call. Second, the history is a list of one-line summaries, one per round; it is returned in the outcome and persisted, which is what makes the failure explainable after the fact: the user sees three lines, not one word.

When the loop exhausts its rounds, the outcome carries `success=False`, the final candidate, the joined history and the message `not repaired within N rounds`. The task record then moves to `failed` with the round count and the last message, so the browser shows how far it got rather than a generic error.

### 4.7 Observability as a design constraint

A closed loop produces a lot of state that is invisible unless it is deliberately exposed, and much of this project's design effort went into making that state visible.

At the task level, every round writes the round index and a one-line outcome to the database before the next round starts, so a client polling the task can render "round 2 of 3" while the model is still working. The alternative — writing only a final status — would have produced a correct but opaque interface, in which the interesting case (a slow, failing repair) looks identical to a hang.

At the experiment level, every evaluation run prints the identity of the client as its first line, and a degradation to the scripted client prints a warning to stderr. This was added after an incident described in Section 5.3: a run that reported a perfect score was in fact executed against the lookup table because the API key was missing. The lesson generalised into a rule the team applied afterwards — any component that can silently substitute a weaker implementation must announce itself on the channel a human reads.

At the code level, the sandbox result object exposes whether the output was truncated and why a run failed, rather than returning a bare boolean. Both the UI and the feedback prompt consume the same object, so what the model is told and what the user sees cannot drift apart.

---

## 5. Software Process

### 5.1 Method and cadence

The team has six members. We followed a Scrum-like cadence, compressed by the actual availability of the team: the three sprints prescribed by the course (weeks 2–5, 6–9, 10–13) map onto three phases of work rather than three equal calendar months.

| Sprint | Course weeks | What we actually did | Main output |
|---|---|---|---|
| Sprint 1 | W2–5 | repository, ownership rules, skeleton | five-layer skeleton, CI ownership check, PR flow proven on 32 PRs |
| Sprint 2 | W6–9 | tests per layer, real model, leak fixes | the bulk of the 123 tests, four real defects fixed |
| Sprint 3 | W10–13 | hard cases, resource limits, UI, integration | hard-case comparison, side-by-side view, integration report |

The project's size at submission is modest and is reported here rather than
implied: 1,903 lines of production code, 1,135 lines of test code — a test-to-source
ratio of about 0.6 : 1 — across 111 commits and 32 pull requests, 30 of which were
merged through the ownership check.

Weekly standing meetings are recorded in `course_evidence/` (index in Appendix A): goal for the week, what was completed, what was blocked.

### 5.2 Burndown

![Burndown chart](assets/burndown.png)

Measurement caveat (keep this paragraph — it is the honest part). The course requires a burndown chart, but we did not estimate story points at the start. We therefore use the number of merged pull requests as a work proxy: 30 PRs in total, with the remaining count recorded per day. The planned line is a straight interpolation from 11-19 to 11-26.

Two things are visible in the chart, and we state both.

1. Almost nothing was merged for the first days after 11-20; the team was building the ownership CI, which produces mechanism rather than mergeable feature PRs. 2. On 11-24, ten PRs were merged in a single day — the Sprint 3 integration crunch.

We acknowledge the process problem: deferring merges concentrated integration risk, and two of the four defects we found were discovered during those last two days. The next iteration would impose a rule of at least three merged PRs per week.

### 5.3 Process improvements

Two process changes are worth reporting because they are not standard practice in course projects.

(a) Machine-enforced directory ownership. `roles.json` maps each role to the paths it may modify and to the GitHub account that may push them. A CI check runs on every pull request: modifying another role's directory fails the check, pushing another member's branch fails it, and a direct push to `main` is rejected by a GitHub ruleset. This is not an honour system; it is the output of a command.

It caught a real case: a member tried to add hard test cases under `examples/`, the check refused, and the change was routed through the team lead instead of being merged silently. That matters because the regression tests iterate over the whole `examples/` directory — an unsolvable case added by anyone would have turned someone else's tests red the next day with no trace of who added it.

(b) Experiments must report their own client identity. Our first real-model run reported a perfect score in suspiciously fake-model timings. The cause: when no API key is configured, `default_client()` silently degraded to the scripted baseline, and nothing in the output said so. The fix is twofold — degradation prints a loud warning to stderr, and every experiment prints the client identity as its first line. "Degradation must be audible" became a team rule.

---

### 5.4 Sprint 1: skeleton, ownership and the first CI guard

The first phase produced almost no user-facing behaviour, and that was the point. The team spent it agreeing on two things that are expensive to change later: the layer boundaries and the ownership rule that would enforce them.

The skeleton fixed five directories with one owner each and a `roles.json` file that maps a role to the paths it may modify and to the GitHub account permitted to push them. A small checker (`tools/check_pr_ownership.py`) reads that file, diffs a pull request against its base, and fails when a changed path belongs to another role or when the pushing account does not match the role. A GitHub Actions workflow runs the checker on every pull request, and a repository ruleset makes it a required status check, so a failing check blocks the merge without anyone having to notice it.

The cost was visible immediately: the first version of the checker also blocked the team lead's own integration branches, because it had only one notion of a branch. Redesigning it around two branch classes — role branches and operational branches — took an afternoon and produced the rule that survived the rest of the project. The benefit was less visible but larger: after this phase, no one had to ask permission to change a file, and no one could break someone else's directory by accident.

By the end of the sprint the flow worked end to end on a trivial example: upload, generate, sandbox, test, report. The first pull requests were merged through the guard, which was itself the test of the guard.

### 5.5 Sprint 2: tests per layer, the real model, and two leaks

The second phase was about turning a working demo into something that could be argued about. Three things happened in parallel, one per role.

The backend added authentication and upload boundary tests — expired and tampered tokens, duplicate e-mail, size limits, empty files, and the cross-user case that must return 404 rather than 403. The frontend mapped the user flow and wrote the acceptance steps that later became Section 6.5. The agent layer hardened the skill tests and adopted a rule that turned out to matter: a test is considered green only after three consecutive passing runs, because a flaky test that passes once is worse than a failing one.

The sandbox work produced the two defects this project is most willing to talk about. Testing the copy-isolation guarantee revealed that a failure during `__enter__` leaves the temporary directory behind, since `__exit__` is never called; the leak is invisible from the outside, and the test had to intercept `mkdtemp` to obtain the path and assert against it. The same phase found that a missing working directory raises `NotADirectoryError` straight through the caller, because only `TimeoutExpired` was caught. Both were on the error path, and both had been present since the first commit.

The LLM layer connected the real model and immediately found the failure that shaped the rest of the project. A run reported a perfect score in timings indistinguishable from the scripted client; the cause was a silent fallback when no API key was configured. The fix was to make degradation audible and to have every experiment print its client identity, and the incident became the standard example of a result that looked too good.

### 5.6 Sprint 3: hard cases, limits, and the integration crunch

The last phase is where the project acquired its evidence, and where its process weakness became visible.

Two hard cases were added deliberately, one for boundary reasoning and one for data structure reasoning, after it became clear that five easy cases could not distinguish any two clients. The corpus then had a gradient, and the first comparison produced the result the evaluation is built on: the lookup table repairs five of seven, the real model repairs seven of seven, and both hard cases fail their first round and succeed their second.

Resource control was completed in the same phase: a task-level budget shared across rounds, an explicit truncation marker instead of a silent slice, and the file-count and total-size limits. The frontend gained the side-by-side comparison, the "changes only" filter and the history list, and was integrated with the backend's per-round progress reporting.

The integration cost was concentrated at the end. As the burndown chart shows, very little was merged during the first days of this phase and ten pull requests were merged in a single day, which is precisely when two of the four defects we found were discovered. The honest reading is that the ownership rule prevented *conflicts* but did not prevent *deferral*: everyone could work independently, and everyone did, until the integration could no longer be postponed.

## 6. Evaluation

### 6.1 Setup

- Environment: Windows; Python 3.13; Node 26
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
| `plural` | singular/plural boundary | hard |
| `dedup` | de-duplicate preserving order, with unhashable items | hard |

The corpus is deliberately stratified. The five "easy" cases test basic syntax and semantic repair. The two "hard" cases are specifically designed to break naive pattern matching and require multi-turn reasoning: `plural` requires handling the singular/plural boundary (e.g., 1 year vs. 2 years), and `dedup` requires preserving order while handling unhashable dictionary objects, which breaks standard `set()`-based solutions.

### 6.2 Results

| Case | Scripted baseline | `deepseek-chat` |
|---|---|---|
| five easy cases | pass, 1 round | pass, 1 round |
| `plural` (hard) | fail after 3 rounds | pass on round 2 |
| `dedup` (hard) | fail after 3 rounds | pass on round 2 |
| pass rate | 5/7 ≈ 71 % | 7/7 = 100 % |

![Repair rate comparison](assets/repair_rate.png)

Overall, the real model (`deepseek-chat`) achieves a 100% pass rate (7/7) with an average of 1.29 iterations. In contrast, the scripted baseline (`FakeLLM`), which can only replay a fixed answer key, achieves a 71% pass rate (5/7) and fails both hard cases even after exhausting the three-round limit.

### 6.3 What the numbers do and do not show

They show that the whole chain — upload, generation, sandbox verification, feedback-driven retry — works end to end, and that the loop genuinely contributes on hard cases.

They do not show that the model is strong. The five easy cases are superficial errors that either client repairs in one round. The evidential weight sits entirely in the hard-case row: 0% versus 100%. The fact that the real model failed its first attempt on both hard cases but succeeded on the second round is the direct, observable proof that our closed-loop feedback mechanism works. Reporting 7/7 alone without the 5/7 baseline would have demonstrated nothing.

(Note: We also experienced a silent degradation issue during early testing where the real model fell back to the scripted baseline due to missing API keys. We fixed this by enforcing client identity logging, which is why the results here are guaranteed to be from the real model.)

### 6.4 Comparison with existing tools

| Dimension | Research prototypes (SWE-agent class) | Ours |
|---|---|---|
| Input | full repository | single `.py` file |
| Validation | tests inside the repository | sandbox run of the seeded test |
| Iteration | yes, agent loop | yes, hard cap of 3 rounds |
| Interface | command line | web UI with side-by-side diff |
| Reproducibility | environment-dependent | one command runs all seven cases |

Honest conclusion: we do not compete on repair capability — those systems handle real repositories at a scale we do not attempt. Our contribution is to take the two elements they validate and make them single-file, observable and reproducible, plus a corpus that separates model strengths.

### 6.5 Acceptance scenarios

Three user-level scenarios were exercised manually against the running service; each was repeated three times.

| Scenario | Action | Expected | Observed |
|---|---|---|---|
| S1 | Upload `calc.py` (two defects) | Repaired in 1 round; diff shows 2 changed lines | Repaired in round 1; diff highlighted exactly 2 lines |
| S2 | Upload a file the scripted client cannot repair | Fails after 3 rounds with a per-round reason | `failed` after 3 rounds; each round's summary listed |
| S3 | Sign in as a second account and open the first account's task | The task is not visible (404) | 404 returned; history list empty for the new account |

User feedback: we did not run a formal user study. We state this plainly rather than substituting anecdote; the reason is the compressed timeline, and it is the first thing we would add given another iteration.

---

### 6.6 Per-case analysis

The aggregate numbers hide the most useful information, so it is worth stating what each case actually is and why it lands in its category.

The five easy cases are single-point defects. `syntax_error` is a missing colon, which fails before any test runs. `name_error` calls a misspelled function, so the failure is a `NameError` at import time. `off_by_one` runs a loop one step short, which the tests catch on the last element. `empty_input` divides by the length of a list, so it fails only when the list is empty — a case the first implementation of the fix silently ignored until a test was added. `broken_project` contains two independent defects, an arithmetic operator and an out-of-range index, and is the only easy case where a single-line fix is not enough.

All five are solvable by literal substitution, which is why the lookup table handles them: each corresponds to one of the five entries in the table. This is exactly the property that makes them useless as evidence of model capability, and useful as a sanity check that the pipeline works.

The two hard cases are different in kind. `plural` asks `format_age` to render "years old" for adults and the singular "year old" at age one; the naive repair handles the regular case and fails the boundary, because the model tends to write the branch it has seen in the source rather than the branch the test exercises. `dedup` asks for order-preserving de-duplication that also accepts unhashable items; the natural implementation uses a `set`, which raises `TypeError` the moment a dictionary appears in the input. Neither requires unusual knowledge. Both require reading the test rather than the code, which is precisely what the feedback loop supplies: the failure message names the failing assertion, and the second attempt is written with that assertion in front of it.

That is the mechanism we claim, and it is observable within a single client: the first round fails on both cases, the second round passes, and the only difference between the two prompts is the failure output.

### 6.7 Threats to validity

**Internal validity.** The headline comparison is confounded. The baseline and the real model differ in two ways at once — whether failures are read, and whether a language model is involved at all — so the gap between 5/7 and 7/7 cannot be attributed to feedback. The cleaner evidence is intra-client: within the real model's runs, round one and round two differ only in the appended failure output. That comparison is still not a controlled experiment, since the model's own sampling differs between calls, but it is much closer.

**Construct validity.** We use the project's own tests as the definition of a successful repair. That is standard in automated repair, and it is also a simplification: a patch that passes the tests may still be poor code, and a patch that fails them may still be an improvement. We do not measure code quality, only test outcome.

**External validity.** Seven seeded defects, written by the team, on a single Python file, do not estimate a repair rate for any population. The easy cases were written to be solvable and the hard cases were written after seeing which failures were interesting, which is a selection effect in the direction of our hypothesis. The result should be read as "the loop can do this", not "the loop usually does this".

**Conclusion validity.** The pass rate on a corpus of seven is a small-sample estimate; we report counts rather than percentages in the tables for that reason, and we do not attach significance claims to differences of one or two cases.

### 6.8 Cost and runtime

Per-round cost is dominated by the model call. The scripted client returns in milliseconds, so its measured wall time (0.43–1.95 s per task) is almost entirely pytest. The real model adds 1.55–2.94 s per round, which puts a three-round task in the range of five to ten seconds — acceptable for an interactive interface and the reason the round cap is three rather than ten.

Resource consumption is bounded by construction: one subprocess per round, at most three subprocesses per task, an eight-kilobyte output cap and a 120-second task budget. The limits are conservative on purpose; a larger budget would buy a little more repair capability and lose the property that a failing task always terminates.

## 7. Conclusion

This project set out to close a small gap: a model's suggestion is not a verified repair, and the evidence that would settle the question — the test result — never reaches the model. We built a web agent that puts the two together, and the result is narrower and more useful than we expected.

**The mechanism.** A round consists of a prompt, a complete candidate file, a real pytest run in a sandboxed copy, and a decision. If the tests pass, the round is over. If they do not, the truncated failure output becomes the next round's evidence. The original upload is never written to. The interesting design decisions were not in the model call but around it: returning complete files instead of diffs removes the applier from the failure surface, a written prompt contract turns the most common model failure into a recoverable round, and a per-task budget guarantees that a failing task terminates.

**The evidence.** On a two-tier corpus of seven defects, a lookup table repairs the five easy ones and neither hard one; the real model repairs all seven, and both hard cases fail their first round and pass their second. We are careful about what this shows. The between-client comparison is confounded; the intra-client one is not, and that is where the claim rests. Seven cases estimate nothing about a population, and the hard cases were written with knowledge of what the model found difficult.

**The engineering.** Two things about how the team worked seem worth carrying forward. First, ownership that a machine checks costs an afternoon and saves a negotiation every week; a rule that depends on someone reading diffs does not survive the week before a deadline. Second, an experiment must report its own client identity, because the most dangerous failure in this project was not a wrong result but a plausible one produced by the wrong component. Both lessons came from incidents rather than from planning, which is itself the most honest thing we can say about the process.

**What we would do next.** Three items, in order. Collect user feedback, because the project has functional and test evidence but no evidence of acceptance. Build a real controlled experiment — fixed model, feedback switched on and off — to replace the confounded comparison with a measurement. And widen the corpus to several difficulty tiers and multiple files, since single-file Python is the boundary that most limits what the tool can be used for. Container-level isolation belongs on the same list, and we have been explicit throughout that working-copy isolation is not the same thing.

## 8. Contribution and Self-reflection

### 8.1 Relative contribution

| Member | Sprint 1 (h) | Sprint 2 (h) | Sprint 3 (h) | Total | Ratio |
|---|---|---|---|---|---|
| Zichen Yuan | 8 | 12 | 14 | 34 | 1.00 |
| Zhiyuan Tao | 8 | 12 | 14 | 34 | 1.00 |
| Ye Ji | 8 | 10 | 16 | 34 | 1.00 |
| Yang Zhong | 10 | 12 | 12 | 34 | 1.00 |
| Huiyan Hu | 8 | 12 | 14 | 34 | 1.00 |
| Yaohui Li | 8 | 10 | 16 | 34 | 1.00 |

Mean over the five recorded members: 34 h; each ratio is therefore 1.00.

### 8.1.1 Contribution justification

Each member states what the hours were spent on. These are the statements the mark allocation is based on.

Zhiyuan Tao (LLM loop, 34 h). Sprint 1: learned the closed-loop architecture and client interface, set up the local Python 3.13 environment, wrote 19 boundary tests (timeout, empty file, no code block), and helped fix the sandbox's Windows path error. Sprint 2: connected the DeepSeek model and diagnosed the silent fallback that was producing fake results; built the two hard cases (`plural`, `dedup`) that demonstrate the fail-then-succeed loop; wired the cross-module `TimeBudget` interface. Sprint 3: integrated the hard cases into `examples/` and resolved the CI permission conflict, ran the baseline-versus-model comparison (5/7 vs 7/7), and wrote the Related Work and Evaluation sections.

Ye Ji (backend, 34 h). Sprint 1: read the five-layer skeleton and interface contract, wrote the role and boundary document, joined the JWT design discussion. Sprint 2: added authentication and upload boundary tests (expired and tampered tokens, duplicate e-mail, size limit, empty file, cross-user 404), implemented the `.py` whitelist and task-ownership rule. Sprint 3: implemented per-round progress (`iterations` and `message` written by `task_runner`), end-to-end verification, and the Week 11–13 evidence.

Yang Zhong (sandbox, 34 h). Sprint 1: mapped the five-layer skeleton and the ownership boundaries, fixed a broken local interpreter PATH, brought the baseline suite to 48 passing tests, hardened the five isolation tests and fixed the two resource leaks they exposed. Sprint 2: introduced the task-level `TimeBudget` and `truncate_output` with an explicit truncation marker, added `failure_reason()`, and covered the file-count and size limits. Sprint 3: verified budget wiring through the full repair flow and wrote the corresponding report sections.

Huiyan Hu (agent layer, 34 h). Sprint 1: learned the architecture and the `roles.json` ownership rules, read `core.py`, `skills.py` and `memory.py`, and ran the environment and CI flow. Sprint 2: boundary testing (path traversal, empty directories, oversized files), stability tests, and enforcement of the "three consecutive green runs" acceptance rule. Sprint 3: implemented the `find` skill (glob matching with traversal blocking), refactored `run` for pipeline dispatch, and wrote the Preliminaries section.

Yaohui Li (frontend, 34 h). Sprint 1: learned the five-layer structure and the GitHub workflow, agreed the frontend scope and the backend interface. Sprint 2: mapped the user flow (login, upload, polling, result) and wrote the frontend acceptance steps. Sprint 3: implemented filename and size display, the "changes only" toggle, task history and diff contrast, co-debugged live round progress with the backend, re-ran the three browser acceptance scenarios, and prepared the report figures.

Zichen Yuan (integration and evaluation, 34 h). Sprint 1: set up the repository and spent most of the phase on the ownership mechanism — `roles.json`, the CI checker, the workflow and the branch ruleset — plus the five-layer skeleton, because a rule nobody enforces is not a rule. Sprint 2: built the evaluation harness, caught the silent client degradation that had produced a false perfect score, added the client-identity self-report, and merged the layer branches. Sprint 3: added the two hard cases to the corpus, ran the baseline-versus-model comparison, assembled the demo and report material, and did the integration merges at the end of the project.

Objective records that corroborate the split (not a substitute for hours):

| Member | Commits | Member PRs | Main deliverables |
|---|---|---|---|
| Ye Ji | 13 | 2 | backend, auth, upload whitelist, round progress |
| Huiyan Hu | 7 | 1 | agent skills, `find`, pipeline |
| Yang Zhong | 13 | 1 | sandbox, resource limits, two leak fixes |
| Zhiyuan Tao | 14 | 1 | LLM loop, real-model experiment, hard cases |
| Yaohui Li | 5 | 3 | frontend, diff view, history |
| Zichen Yuan | 59 | 1 | integration, ownership CI, evaluation, merges |

### 8.2 Self-reflection (each member, ~200 words)

Each member answers the same three questions in their own words.

---

1. The hardest decision in my layer was designing the command pipeline (e.g., `ls: . | read: main.py`). I had to choose between modifying every low-level skill to handle chained inputs or restructuring the core `run` dispatcher to parse and recursively execute commands. I chose the latter because it kept individual skills atomic and decoupled, avoiding pipeline-specific state pollution.

2. I was initially wrong about how `grep` handled binary files. I assumed `errors="replace"` would safely intercept any byte sequence. I found out when a test with `\x00` and `\x01` bytes crashed the entire suite instead of returning a string. This taught me that defensive testing requires malicious, corrupted inputs, not just realistic text files.

3. If I did it again, I would write boundary tests (empty directories, binary files, path traversals) before the feature code. I initially focused on making `find` and `pipeline` work for normal inputs, only later realizing that extreme edge cases required internal logic adjustments. Writing tests first (TDD) would have exposed these flaws earlier, avoiding the need to refactor the dispatch logic afterward.

Student bio: I am Huiyan Hu, a computer science student interested in backend architecture and automated testing. In this project, I worked on the Agent Core layer, focusing on skill dispatch, path security, and memory management. I am now interested in building more resilient and secure AI agents for code automation.

---

---

Yang Zhong. (1) The hardest decision in my layer was how far isolation should go, because I had to choose between a directory-level sandbox the team could finish and integrate within two weeks, and containerisation that would have been more defensible but would not have shipped. I chose the former, and then paid for it by being explicit about what it does not protect against; the measurement that settled it was cost, since every extra isolation layer was another week of integration we did not have. (2) I was initially wrong about `__exit__`: I assumed that leaving a `with` block was enough to clean up after a failed setup. It is not — when `__enter__` raises, `__exit__` never runs. I found out only when a test that intercepted `mkdtemp` showed the directory still on disk after construction had failed; the test cost three lines, and the defect had been there since the first commit. (3) If I did it again, I would write the failure-path tests before the happy path. Both leaks I found sat on the error path, and both stayed invisible for a week because every test exercised the successful case first — a test that cannot fail is worse than no test, because it certifies the wrong thing.

Yang Zhong — undergraduate in the Department of Computer Science, City University of Hong Kong (Dongguan). She built the sandbox and resource-control layer of the repair agent: copy isolation, the task-level time budget, output truncation, and the two leak fixes those tests exposed. She is currently interested in developer tooling and in the reliability of code written by language models.

---

---

Zhiyuan Tao

1. The hardest decision in my layer was how to guarantee that the system's output was truly generated by the real model, because I had to choose between implicitly falling back to a fake model for convenience and explicitly failing when the API key was missing. I chose the latter (Fail-Fast) to ensure verifiability. 2. I was initially wrong about trusting the first experiment results blindly; I found out because the iteration times were suspiciously identical to the scripted baseline. This led to the discovery of the silent degradation bug in `default_client()`. 3. If I did it again, I would implement strict observability from day one, ensuring any fallback emits loud errors. I would also construct hard boundary test cases (like the unhashable dictionary trap) much earlier to stress-test the model's true capabilities rather than testing on "easy" bugs.

Student bio: Zhiyuan Tao is an undergraduate student majoring in Computer Science. In this project, he was responsible for the LLM orchestration layer, focusing on prompt construction, real-model integration, and the closed-loop repair mechanism. His current research interests include LLM-based agents and automated software engineering.

---

---

Ye Ji. (1) The hardest decision in my layer was how the backend could report progress without owning the repair loop; I had to choose between letting the task runner call the LLM layer directly, or keeping the runner unaware of it and observing the client from outside. I chose to wrap the client in a thin proxy that records the round number as each call passes through, so the runner still does not import the orchestration layer and can be tested with a fake client. (2) I was initially wrong about validation order: I read the uploaded file first and then checked its suffix. A 1 MB executable was therefore already in memory before being rejected. I found out when a test asserted the file was not read on rejection; the fix moved the whitelist check above the read. (3) If I did it again, I would write the ownership and authentication tests before the endpoints, because every endpoint I added afterwards had to be retrofitted with the same "not your task" case.

Student bio. Ye Ji is an undergraduate in computer science. He built the backend layer of the repair agent: authentication, task storage and dispatch, the upload whitelist and per-round progress reporting. He is interested in backend systems and API design.

Yaohui Li. (1) The hardest decision in my layer was how to present a repair. I had to choose between showing the model's reply as a block of text, which is honest but unreadable, and building a line-aligned comparison, which requires computing the alignment myself. I chose the comparison because the product's claim is that the user can see what changed; without it the interface would only restate the model's answer. (2) I was initially wrong about a diff library being enough. I assumed its output could be laid out in two columns directly, and found out that it emits hunk headers rather than paired rows, so row numbers drifted apart on the first file with two separate changes. (3) If I did it again, I would write the acceptance scenarios as a checklist before building the page, because I discovered the "changes only" state and the empty-history state only while preparing the screenshots.

Student bio. Yaohui Li is an undergraduate in computer science. She built the web interface: upload, progress display, the side-by-side comparison, the "changes only" filter and the task history. She is interested in front-end engineering and human-computer interaction.

Zichen Yuan. (1) The hardest decision in my layer was how to make code ownership enforceable rather than advisory; I had to choose between reviewing pull requests by hand and encoding the rule in CI. I chose CI, at the cost of two days of progress, because a rule that depends on someone reading diffs does not survive the week before a deadline. (2) I was initially wrong about who the rule should bind: the first version of the checker also blocked my own integration branches, so I had to redesign it around two branch classes rather than one. (3) If I did it again, I would build the evaluation corpus before the integration work rather than after, because the hard cases were what turned the project from a demo into something with a measurable result.

Student bio. Zichen Yuan is an undergraduate in computer science and the team lead. He worked on integration, the ownership CI and the evaluation, and is interested in software engineering tooling and developer productivity.

## 9. References

[1] J. Yang, C. E. Jimenez, A. Wettig, K. Lieret, S. Yao, K. Narasimhan, and O. Press, "SWE-agent: Agent-computer interfaces enable automated software engineering," arXiv:2405.15793, 2024.

[2] Y. Zhang, H. Ruan, Z. Fan, and A. Roychoudhury, "AutoCodeRover: Autonomous program improvement," in Proc. ACM SIGSOFT Int. Symp. Software Testing and Analysis (ISSTA), 2024.

[3] C. S. Xia, Y. Deng, S. Dunn, and L. Zhang, "Agentless: Demystifying LLM-based software engineering agents," arXiv:2407.01489, 2024.

[4] I. Bouzenia, P. Devanbu, and M. Pradel, "RepairAgent: An autonomous, LLM-based agent for program repair," in Proc. Int. Conf. Software Engineering (ICSE), 2025. arXiv:2403.17134.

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
