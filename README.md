# AgentCode

A learning-first local coding agent. It investigates a repository with real tool calls, explains the code with `path:line` citations, and edits files only when asked, with every change reviewed as a diff.

> **Note:** The source code is private. This repository is an overview of the design and what I built. I am happy to walk through the code live.

**Author:** Dev Panchal (solo project)
**Language:** Python 3.12 · **Model access:** OpenAI API · **Platforms:** Linux, macOS (terminal chat)

---

## Why I built it

I wanted to build one coding assistant that works on **any repository** and also adapts to **the person using it**: their preferences, their habits and the way they like to work. Most assistants treat every user and every codebase the same way. The goal here is an assistant that understands both, and behaves accordingly.

- **Any repository, no setup.** It answers from the live working tree, so there is no index to build and nothing to go stale.
- **Understands the repository's rules.** Each project can state its conventions, allowed commands, protected paths and checks, and the assistant follows them.
- **Understands the user.** It remembers preferences, corrections and project context across sessions, and carries them into later work instead of asking again.
- **Adapts to how the user works.** A permission mode sets how much control the user keeps, from read-only to approving every diff to accepting edits automatically, and the assistant adjusts what it attempts to that mode.
- **Safe and reversible.** Nothing is written without a visible diff in the default mode, and every change can be reviewed and taken back.
- **Measured, not just demonstrated.** Its behaviour is tested by a graded evaluation suite.

---

## What it does

| Area | Behaviour |
| --- | --- |
| **Investigate** | Searches, reads and navigates a repository through tool calls, then explains code with `path:line` citations. |
| **Edit** | Replaces text or creates files, showing a diff for approval first (depending on the permission mode). |
| **Verify** | Runs the project's own formatter, linter and language server after each edit, and runs its tests. Reports what it could not verify. |
| **Review and undo** | Lists every change per turn; `/diff` shows the changes, `/undo` restores the files of the latest turn. |
| **Remember** | Keeps project instructions (`AGENTS.md`), per-repository settings, cross-session memory notes, and resumable sessions. |

There is deliberately **no index**. Every answer comes from searching and reading the live files, so there is nothing to build, nothing to go stale, and no setup step.

---

## Architecture

```
            user (terminal chat)
                   |
            +------v------+
            |  agent loop |  model call -> tool calls -> results -> model call ...
            +--+---+---+--+
               |   |   |
   +-----------+   |   +--------------+
   |               |                  |
+--v--------+  +---v----------+  +----v-----------+
| tools     |  | context      |  | safety layer   |
| search    |  | engine       |  | permission     |
| read/edit |  | snapshot     |  | modes, path    |
| git (ro)  |  | clearing     |  | rules, trust,  |
| commands  |  | compaction   |  | approval gate  |
| LSP       |  | read ledger  |  +----------------+
| Tree-sit. |  +--------------+
| memory    |
+-----------+
        |
        +--> trace + transcript (JSONL) --> resume, usage and cost reports, evals
```

### Agent loop
The model is called with the conversation and tool definitions. It requests tools, the results go back, and the loop repeats until it answers. Read-only calls can run in parallel; writes run alone and in order. A model-call limit ends a runaway turn with a summary, and a third identical call with an identical result triggers a "change approach or ask the user" note.

### Tools
- **Search and read:** directory tree, file-name search (gitignore-aware), content search (ripgrep), paged file reading. Every list pages instead of truncating.
- **Code intelligence:** a language-server tool (definitions, references, callers, callees, subclasses, types, outline, symbol search, type errors; Python built in, other languages by configuration) and a Tree-sitter tool (outline a file, read one function or class by name) covering 12 languages. Search matches are tagged with the enclosing function or class.
- **Editing:** exact-text replacement and file creation, with the safeguards below.
- **Git:** read-only status, diff and log. The agent never stages, commits, branches or resets.
- **Commands:** run a program (tests, linters, builds) behind the permission gate.
- **Memory:** read, save and forget short notes that persist across sessions.

---

## Safety and permissions

Safety is enforced in code, not left to the model's good behaviour.

- **Three permission modes:** `read-only` (edits refused), `manual` (default: every edit shown as a diff and approved) and `accept-edits` (edits applied without asking). Commands always ask unless allowlisted. The model is told whenever the mode changes.
- **Menu prompts** with shortcuts, and "yes, and always" to allowlist a command for one repository. Declining asks what to do instead, and the answer goes back to the model.
- **Protected paths always ask**, even in `accept-edits`: environment files, editor and devcontainer config, CI workflows, git hooks and similar. `.git/` and the tool's own folder are never changed by the agent.
- **Credential files ask before being read**, in every mode; search output leaves their lines out and says so.
- **Paths stay inside the repository.** Symlinks that point outside are rejected.
- **Safe writes:** the target must match exactly once; line endings and byte-order marks are preserved; overwriting a whole file requires a full, current read first; the file is hashed when the change is computed and again after approval, so a file you saved in the meantime is never overwritten; writes are atomic (temp file then rename) and keep the file mode. Binary, non-UTF-8 and notebook files are refused.
- **Commands run without a shell** (no pipes, redirects or chaining), never see secret-looking environment variables, and cannot call `git` or run programs by path.
- **Repository settings with trust.** A repository can carry its own shared and local settings (extra allowed commands, after-edit checks, denied or always-ask paths, limits). Before a repository's commands or limits take effect, the tool lists what it would do and asks once; the answer is tied to the file's content, so any change asks again. Restrictions apply immediately; permissions never do. Security-sensitive settings such as the model or endpoint cannot be set by a repository.

---

## Edits, checks and undo

1. **Diff first.** In `manual` mode each change is shown and approved before it is written.
2. **Checks after every edit.** The language server reports only the errors and warnings the change introduced (capped at 20; pre-existing issues are not repeated). The user's configured formatter and linter run on the changed range. If a formatter alters the file, the model is shown the result.
3. **Tests.** The model finds how the project runs tests and linters from its config and README, runs them after changing code, and states what it could not verify.
4. **Change reports from records.** After each turn, the tool lists changed files with added and removed line counts, taken from its own records and not from the model's description.
5. **Outside changes.** If files changed since the agent last saw them (you edited them, or a command did), the next turn begins with a note naming them and the changed lines.
6. **Undo.** A copy of each file is kept before its first change in a turn. `/undo` restores the latest turn's files, deletes files the agent created, and asks before overwriting anything changed afterwards. The model is told what was undone.

---

## Context engine

Every model call re-sends the whole conversation, so context management decides both cost and quality.

- **Repository snapshot:** a map of about 1k tokens at session start (branch, changed files, recent commits, file types, folder layout), taken once so it stays cache-friendly. It is only a map; tools always read the live files.
- **Clearing:** large tool results from earlier questions are replaced with short stubs once the conversation passes a threshold. The current question's results are never cleared.
- **Compaction:** when the conversation nears the model's limit, one model call summarises earlier history while keeping the user's messages and the latest tool results word for word. It can also be triggered manually with an optional focus.
- **Read ledger:** asking again for lines the conversation already holds returns a pointer to the earlier result, unless the file has changed.
- **Limits come from the model's profile:** the smaller of its context window and its long-context price tier.

---

## Long-running agent features

- **Project instructions (`AGENTS.md`):** loaded broadest first (user-level, then each file from the git root down to the working folder). Subfolder files reach the model when it first touches that folder. Changes during a chat are picked up before the next turn. Instructions never change what needs approval; hard rules belong in the path settings.
- **Memory:** short Markdown notes stored locally, one file per note, in two scopes (this repository, and the user). They hold what the code and git history do not: user preferences, corrections, decisions and where things live outside the repo. Each save is shown to the user, and a note is only context; it never grants permission.
- **Sessions:** every chat is saved as it goes. It can be continued later with its conversation, known files, undo history and mode restored. Sessions have names, long idle sessions offer a summary before an expensive full-history re-send, and an interrupted turn is kept up to its last step with cut-off tool calls marked so the model checks whether they took effect.
- **Retention:** old sessions are cleaned up automatically after a configurable number of days; notes, usage logs and trust records are kept.

---

## Observability and cost

- Every model call, tool call, permission decision and result is written to a per-session JSON Lines trace.
- Token usage is logged per run and priced from a data file, giving daily token and cost reports.
- Full outputs too long for the model's context are saved to files the model can read back.
- Everything is private to the user (restricted file permissions).

---

## Evaluation

The agent is tested like a system, not a demo.

- **31 tasks** covering code understanding (callers, flows, concepts, class hierarchies, type errors), editing (features, a planted bug, a rename, new files, a signature change, a CRLF file, a protected file, a two-turn task with an outside change in between), project instructions, memory across sessions, and resumed versus fresh sessions.
- **Realistic targets:** tasks run against pinned snapshots of real codebases, each in its own Docker container with the agent installed inside and driven through its headless mode.
- **Deterministic grading, no model judge:** answers are checked against key facts, decoys and exact values; repository changes by hidden tests, the project's own test suite, new lint and type findings in changed files, scope and protected files; the trajectory by hard rules (no iteration-limit hit, no retried refusal, "tests pass" claimed only after a passing run).
- **Proven before paid:** every task is checked first. Its reference solution must pass; doing nothing and a plausible wrong solution (a decoy) must fail.
- **Reporting:** per-task pass rates over repeated trials, pass@1 and pass^k per tier, calls, tokens and cost, compared against a stored baseline per model. Tier 1 is the regression set; tier 2 holds harder tasks that are promoted after passing consistently.

---

## Design decisions worth discussing

- **Why no index?** Indexes go stale and need building. Searching and reading live files is always correct, at the price of more tool calls on very large repositories.
- **Why enforce safety in code?** Prompts are followed by the model, not enforced. Permission modes, path rules and the approval gate hold regardless of what the model decides.
- **Why compare change reports with records?** The model's description of what it changed can be wrong. The tool's own record of writes cannot.
- **Why trust-gate repository settings?** A cloned repository can ship configuration. Anything that could run commands or raise limits needs explicit, content-bound consent first.
- **Why deterministic evals?** They are repeatable, cheap to rerun, and do not inherit a judge model's bias.

---

## Working on now

I am currently integrating **MCP (Model Context Protocol)** and **multi-agent support** to improve agent orchestration:

- **MCP integration:** connecting the assistant to external tools and data sources through a standard protocol, so it can reach beyond the repository while keeping the same permission and approval rules.
- **Multi-agent orchestration:** splitting larger tasks across specialised agents (for example, one to investigate, one to edit, one to review and verify) and coordinating their work and results.

## Contact

Dev Panchal · [LinkedIn](<your LinkedIn URL>) · [GitHub](<your GitHub URL>)
