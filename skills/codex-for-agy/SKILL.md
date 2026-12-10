---
name: codex-for-agy
description: Delegate coding, bugfixes, refactors, or read-only investigations to OpenAI Codex CLI, returning a structured handoff for Antigravity host verification and cross-model diff review.
disable-model-invocation: true
---

# Codex for AGY: Delegate to Codex, Verify in Antigravity

## Boundaries

- **Antigravity (orchestrator)** defines the goal, allowed scope, constraints, and acceptance criteria, runs host-side verification, and performs cross-model diff review — without pre-reading large portions of the codebase.
- **Codex CLI (coding worker)** reads code, implements, tests, or investigates inside the target directory; it MUST NOT run `git commit`, `git push`, or mutate remote Issues/PRs.
- Stop after verification and review to let the user decide the next step (**no auto-commit or push** unless explicitly requested).

## Workflow

1. **Choose mode & write a sharp brief**: Confirm the working directory, target end state, allowed edit scope, frozen contracts, exact error/repro command, and verification criteria (**state goals and constraints, not step-by-step implementation plans**, so Codex plans from the actual code). Ask first only if requirements are ambiguous; otherwise dispatch directly.
   - Coding / bugfix / refactor:
     `codex exec -C "<dir>" -s workspace-write -o "<handoff-file>" - <<'EOF' ... EOF`
   - Read-only investigation / diagnosis:
     `codex exec -C "<dir>" -s read-only --ephemeral -o "<handoff-file>" - <<'EOF' ... EOF`
   - Native diff review:
     `cd "<dir>" && codex exec review [--base <ref>|--uncommitted|--commit <sha>] --ephemeral -o "<handoff-file>"`
   - Run asynchronously in the background and wait for host completion notification; do not poll.
2. **Enforce the 4-section handoff contract**: Append these requirements to every Codex prompt:
   - Read the nearest `AGENTS.md` first; for code changes, add/update failing tests before implementing.
   - If the sandbox blocks an operation (e.g. `127.0.0.1` listen `EPERM` or network denied), stop retrying immediately and list the exact command for host-side verification.
   - Write the final message (`-o <handoff-file>`) in 4 strict sections: **Summary** (<= 3 lines), **Changes / Findings** (files, key behavior changes or file:line evidence), **Verification Ledger** (passed commands vs. sandbox-blocked commands for host rerun), and **Risks / Open Questions**.
3. **Antigravity host verification & cross-model review**:
   - Read only `<handoff-file>`, `git status --short`, and `git diff --stat` to check scope — do not ingest full raw Codex logs.
   - Run any sandbox-blocked commands and targeted incremental checks on the host.
   - For code changes, review `git diff` directly in Antigravity for correctness, edge cases, security, and project standards (invoke an extra read-only Codex review only if the user explicitly asks for dual review).
   - If blocking issues are found, bundle them and send back to Codex via `cd "<dir>" && codex exec resume <session_id|--last> -o "<handoff-file>" - <<'EOF' ... EOF` (`resume` does not accept `-C`/`-s`, so `cd` first; capture `session id` from the first run header or fall back to `--last`). Cap at 2 rework rounds; stop and report to the user on 2 consecutive failures or scope violations.
4. **Report for decision**: Concisely report the summary, key changes/evidence, exact checks run (noting incremental vs. full), and open risks; ask the user whether to refine further, commit locally, or open a PR.
