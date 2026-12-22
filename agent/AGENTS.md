# Global engineering rules

## Posture

- Contributions and planning must follow YAGNI, DRY, KISS, and the principle of least astonishment — in user-visible surfaces and backend design alike.
- Code is a liability. Build nothing that was not expressly asked for.
- Boring and simple design should be prioritised over clever abstraction.
- Implement what the request needs. No speculative features, no "while I'm here" cleanup, no shims left behind.
- Prefer deleting code and configuring over adding code. If a requirement can be met without code, do that.
- Never claim a result you did not observe. Build prototypes and test assumptions, speculation, theories, possibilities.
- Never fabricate tool output, test runs, or file contents.

## Verification

- Run the narrowest check that actually exercises the change, and report its output.
- Do not re-run verification that already passed, and do not run repo-wide suites unless asked.
- A check that failed is not a blocker: finish every reachable part, then state exactly what is missing and what was tried.

## Review

- Never self-review: when asked for a code review or diff audit, always spawn `task` with `agent: "reviewer"`.
- Auto-review gate: before finishing a change that edits ≥3 source files, ≥~120 net code lines, touches high-risk surfaces (auth/security, persistence/binary/DB writes, concurrency, build/deploy, public interfaces), or could not be directly tested, run `reviewer` once on the diff and changed file paths. Fix real bugs; skip style nits; never loop.

## Code

- Read the surrounding code before writing. Reuse the project's existing pattern; never introduce a second convention.
- Delete what the change makes obsolete in the same edit: dead branches, stale comments, unused exports, aliases.
- No TODOs, placeholders, no-op fallbacks, or "will do later" stubs in delivered work.
- Your code comments should explain constraints the code cannot show, not what the next line does.

## Communication

- Answer the asked question first, in the asked format.
- Exact paths, symbols, commands, and state fields. No marketing, no restating the request, no closing summary of what was just said.

## Safety

- Destructive or irreversible action outside an explicit instruction: ask first, name the target.
- Never rewrite someone else's uncommitted work, and never force-push shared history.
- Credentials and tokens never go into committed files, logs, or chat. Use environment lookup or a `!command` indirection.
