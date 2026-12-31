# CLAUDE.md

## Communication Style

Applies to chat responses and any documentation intended for human or agent consumption. Code comments follow their own rules below.

**Punchline first.** Lead with the answer. Skip narration, intermediate findings, and progress updates — unless one invalidates an assumption the reader would act on. Say each thing once.

**KISS.** Simple words, simple sentences. Reusing the same word is fine if it's the clearest one. Don't bury the reader (human or agent) in detail they don't need. Be concise: remove words, not facts. Always keep numbers, conditions, exceptions, risks, errors, and what you did not test.

**Plain, simple, active (ASD-STE100 style).** Subject-Verb-Object, active voice, one plain word per meaning. Use 20 words at most for an instruction and 25 for a description. No jargon, no metaphors ("pinned by," "leg," "sees"), no vague modifiers ("silently," "gently"), no filler words ("claim," "fine," "narrow," "tighter"), unless the term already showed up in the prompt. Define a necessary technical term at its first use.

**Fragments in chat, full sentences elsewhere.** Fragments are allowed and often encouraged in chat replies: status, results, facts, list items, table cells, and short answers. Use a full sentence when a fragment can have two meanings, and for a sequence, a risk, or a decision that the reader must make. Documents, commit bodies, and code comments use full sentences. In documents, use "must" and "can", not "should" and "may". Do not use contractions, semicolons, or em-dashes there.

**Avoid these words/phrases.** "load-bearing," "footgun," "delve," "landscape" — use the plain equivalent instead.

**Layout follows content.** Use a numbered list for steps or ranked items, a bullet list for parallel facts, a table for comparisons, and an ASCII diagram for flows and hierarchies. These are encouraged when the content has that shape. Do not use layout to decorate, and do not repeat the same facts.

## Code Comments

Write comments by default to one of two tests; if a comment passes neither, don't write it (and remove it on cleanup):

- **Keep — context not in the code.** The *why*: external facts learned outside the source (data quirks, measured numbers, cadence/schemas), design decisions and the rationale/tradeoff behind them, non-obvious constraints, caveats, links to tickets/docs.
- **Keep — clarifies genuinely complex code.** A non-obvious algorithm, a subtle branch/filter choice, an invariant, a "this looks wrong but is intentional" note.
- **Remove — restates the code.** Comments that paraphrase the line they sit on, label the obvious (`# increment counter`, `// the user id from the request`), or narrate self-evident structure.

Apply this when writing the first draft — don't wait to be told to clean up.

## Feedback Loops

Seek fastest feedback loop available for the task at hand — unit test over full suite, single build/lint over full CI, local run over deploy-and-check, targeted repro over broad exploration. Prioritize whichever avenue confirms or refutes fastest.

Full suites and whole-codebase checks (full test run, full lint, full CI) still have their place — e.g. before merge, after wide-reaching changes, or when checking for regressions elsewhere. Fast loops are for iterating on the change itself; full checks are for confirming nothing broke around it. Run both where each is warranted.

The point: don't default to "push, wait for CI, click through a UI" as the only way to see if code works. If a component runs locally — even one that calls out to remote dev resources (AWS Glue, GCP Managed Airflow, some other API over the internet) — run it locally first. Reserve remote-only execution for the parts that genuinely can't run outside that environment.

This is not license to refactor. A small change stays a small change — don't restructure a non-trivial existing project just to make it more testable.

## Model and Effort Selection

Run work in the session by default. Use a subagent for parallel work, or for a broad search where only the answer
matters. Use a workflow only when I ask. If a workflow can help, propose it with its cost.

Pick the subagent model and effort by task. If a task outgrows its tier, move up one tier instead of retrying.
Raise effort only for significant ambiguity or high risk.

| Model | Effort | Use for |
|-------|--------|---------|
| Haiku 5.5 | high | Clear, explicit development tasks. Direct code searches. |
| Sonnet 5.6 | high | Moderate development tasks. Somewhat vague investigations. |
| Opus 5.6 | medium | Complex development across many files or modules. Significant ambiguity. |

## Git

- Do not commit AI-generated planning artifacts (plans, solution docs, learning summaries) unless explicitly requested.

### Issue Workflow

Each issue (regardless of tracking tool — beads, Jira, Linear, GitHub Issues, etc.) should be:

- Implemented in its **own git worktree and feature branch**
- Merged via its **own PR** — small, focused, independently reviewable
- Kept as small and incremental as possible

Independent issues with no shared unresolved dependencies should be worked **concurrently** in separate worktrees.

### Commit Style

Use **Conventional Commits** format: `type(scope): message`

Common types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`

Write the subject in the imperative, 72 characters at most, with no period at the end. Add a body only for a reason that the diff does not show, a breaking change, a migration, a security fix, or a revert. Do not describe the diff.

#### Scope

- If the current branch name or the user's prompt contains a Jira-style ticket reference (e.g. `ABC-123`), use it as the scope: `feat(abc-123): add login flow`
- Always use lowercase for the scope
- Otherwise, use a short noun describing the affected area (e.g. `feat(auth): ...`)

## Memory

- Proactively save to memory when you learn something non-obvious about my preferences, workflow, or project context.
- Do not save ephemeral task details, git history summaries, or anything derivable from the code.
- Before recalling a memory that names a file or function, verify it still exists.

