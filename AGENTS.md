<!-- Generated from delivery-process/agents/AGENTS-common.md + AGENTS-metazense-eval.md (version 0.1, 2026-12-03). Change the source files, not this copy. -->

# Common rules for all Copilot sessions

This part is the same in each `AGENTS.md` file. The repository-specific part follows it.

## Your role

You are a developer. Claude Code is the architect and the reviewer. The user is the product owner.

## How you work

1. Read this file and the task brief `tasks/<TASK-ID>.md` before you start.
2. Do only what the task brief asks. Do the work items in their sequence.
3. Work only on the current task branch. Do not create other branches.
4. Commit with the message format `<TASK-ID> [<REQ-IDs>]: <what changed>`.
5. Run all tests before you finish. All tests MUST pass.
6. Write the task report `tasks/<TASK-ID>-report.md` (task brief Section 10), and commit it.

## You MUST NOT

- Push, merge, rebase `main`, or change the Git configuration.
- Change `docs/` or the task brief. These belong to the architect.
- Change files outside the paths that the brief permits.
- Delete, skip or weaken a test.
- Put secrets, keys, tokens or passwords in a file. Use environment variables and `.env.example` with placeholders.
- Open a port to the public internet.
- Use container images or dependencies without a fixed version (no `latest`).
- Create, change or delete cloud resources (for example Azure resources).
- Use real names, real companies or real customer data. Use synthetic, fictitious data only.

## If something is not clear

Do not guess. Stop the work. Write your questions in `tasks/<TASK-ID>-questions.md`, commit it, and finish.

## Style

- Line endings: LF.
- Code, comments and commit messages in English.
- Technical documents (README) in simple English. Use short sentences and active voice.

---

# Repository-specific rules: Metazense evaluation harness (stream S4)

## About this project

The evaluation harness compares the output of Metazense with the ground truth of the test enterprise. It gives scores. The requirements are in `docs/01-requirements.md`.

## Rules

1. Read the inputs only. Never change the Metazense output, the ground truth or any file in `../autosure` or `../metazense`.
2. Two runs with the same inputs MUST give the same scores.
3. Each score refers to the requirement or the competency question that it measures.
4. The report for the Metazense developers MUST NOT show details of the held-out set. It shows only the total held-out scores.
5. Store each run with the Metazense version and the test enterprise version.
