---
name: anti-rabbit-hole
description: Orthogonal execution guard and circuit breaker that bounds agent iteration, read-only exploration, scope drift, and non-converging loops across any engineering workflow (debugging, implementation, refactoring, architecture, research, migrations, testing, configuration, or review). Composes alongside domain skills without overriding their methodology.
license: MIT
compatibility: Portable Agent Skills format (agentskills.io clients such as Claude Code, Codex, Cursor, OpenCode, Gemini CLI)
metadata:
  version: "1.0"
  role: orthogonal-guardrail
  composable: "true"
---

# Anti-Rabbit-Hole (Execution Guard)

An orthogonal **budget and convergence layer** designed to coexist with any domain skill. It never prescribes *how* to solve a task; it governs **how much effort is permitted before yielding**, **what objectively counts as progress**, and **how to halt without corrupting state**.

---

## 1. Composition Contract (Multi-Skill Compatibility)

1. **Separation of concerns:** Active domain skills (debugging, TDD, planning, refactoring, research, review) own **methodology and output format**. This skill owns **budgets, scope boundaries, convergence checks, and halt/yield semantics**.
2. **Monotonic tightening:** If a user prompt, project instruction (`AGENTS.md` / `CLAUDE.md`), or active skill specifies a limit, compute:
   ```text
   effective_limit = min(default_limit, skill_or_policy_limit)
   ```
   Loosening a limit above the default requires an explicit user directive in the current turn.
3. **Output neutrality:** Do not hijack another skill's report structure during normal execution. Emit only the single-line checkpoint (Section 4) when required, and emit the full Yield Report (Section 7) **only** when a halt predicate triggers.
4. **Non-destructive yield:** On halt, never auto-revert, delete files, stash, or run destructive VCS commands (`git reset --hard`, `git checkout -- .`, etc.) unless the user explicitly requested it.

---

## 2. Configurable Parameters & Defaults

Any caller (user prompt, policy file, or parent skill) may override parameters inline (e.g., `guard: M_max=5, D_max=10, scope=src/auth/**`).

| Parameter | Default | Type / Unit | Meaning |
|---|---|---|---|
| `M_max` | `3` | int (cycles) | Max failed `MUTATE -> VERIFY` cycles on the same `exit_predicate` |
| `R_max` | `2` | int (consecutive) | Max consecutive non-converging cycles (`delta == 0`) |
| `D_max` | `8` | int (calls) | Max `DISCOVER` calls on the same unresolved unknown |
| `X_max` | `2` | int (attempts) | Max failed `EXTERNAL` attempts on the same dependency or resource |
| `allowed_scope` | task-explicit | paths / targets | Mutable surface authorized by the user request |
| `reset_authority` | `user_or_pass` | enum | Counters reset **only** when `exit_predicate == TRUE` or the user issues a new directive |

---

## 3. Formal Primitives & Convergence Invariant

### 3.1 Task Anchor (Before First Mutation)
Bind the active sub-task to three concrete fields (keep internal or state in 1–2 brief lines):
- **`exit_predicate`**: One falsifiable condition proving completion (e.g., command exit code `0`, artifact matches spec, named contract verified).
- **`allowed_scope`**: Files, modules, packages, or systems permitted to be modified.
- **`forbidden_actions`**: Unrequested refactors, new dependencies, public API/schema breaks, or suppressing verification signals.

### 3.2 Operation Classification
Every tool call targeting an unresolved sub-task belongs to one class:
- **`DISCOVER`**: Read, search, grep, list, inspect, query docs/types/logs (side-effect free).
- **`MUTATE`**: Edit/create/delete files, apply patches, alter config, install/pin packages.
- **`VERIFY`**: Run checks, tests, builds, linters, diffs, or runtime probes tied to `exit_predicate`.
- **`EXTERNAL`**: Network, registry, auth, remote API, or host-toolchain operations outside repo control.

### 3.3 Progress / Convergence Test
A `MUTATE -> VERIFY` or `DISCOVER` step counts as **progress** (`delta > 0`) **if and only if** at least one holds:
1. It produces a **new verified factual constraint** backed by concrete tool output (file:line, type signature, log line, reproducible counterexample).
2. It **strictly reduces the gap** toward `exit_predicate` (e.g., fewer failing assertions/targets, narrower fault boundary) **without** introducing equivalent regression elsewhere.
3. It **eliminates a candidate hypothesis** from the active hypothesis set.

If none of (1)–(3) hold, mark the cycle **non-converging** (`R += 1`).

### 3.4 Counter Rules (No Self-Reset)
- **`M += 1`** after every `MUTATE -> VERIFY` cycle that leaves `exit_predicate == FALSE` (including 1-line edits, flag tweaks, partial reverts, or config changes).
- **`R += 1`** whenever a cycle produces the same root signature (error class, failing check, exit code, or build stage) or zero delta toward `exit_predicate`. Reset `R = 0` only when a cycle achieves `delta > 0` with a genuinely new signal (never reset `M`).
- **`D += 1`** for each `DISCOVER` call aimed at the same unresolved unknown without closing it or advancing to a bounded `MUTATE`/`VERIFY`.
- **`X += 1`** for each failed `EXTERNAL` call hitting the same endpoint, credential, registry, or host-environment error.
- **State history:** Track tried states/hypotheses in `visited_states`. Returning to a semantically equivalent prior diff, flag set, or approach triggers `HALT_OSCILLATION` immediately.
- **Scope:** Any `DISCOVER` may peek briefly outside `allowed_scope` for read-only tracing, but **any required mutation** outside `allowed_scope` triggers `HALT_SCOPE_VIOLATION` immediately.

---

## 4. Minimal Inline Checkpoint

To prevent counter drift in long contexts without cluttering other skills' output, emit this single line **before** any `MUTATE` retry (`M >= 1`), any `EXTERNAL` retry (`X >= 1`), or whenever `D >= D_max - 2`:

```text
[GUARD] pred="<short exit_predicate>" | M=x/M_max R=r/R_max D=d/D_max X=e/X_max | scope=OK|BOUNDARY
```

---

## 5. Deterministic Halt Predicates

Halt **immediately** and run Section 7 if **any** predicate evaluates true. Do not perform "one last quick try."

| Halt Code | Condition | Trigger Definition |
|---|---|---|
| `HALT_MUTATION_CAP` | `M >= M_max` | Failed mutation-verify budget exhausted for this sub-task |
| `HALT_STAGNATION` | `R >= R_max` | Repeated identical signal or zero measurable convergence delta |
| `HALT_OSCILLATION` | `state ∈ visited_states` | Proposed fix/config reproduces or bounces back to a previously tried state (`A -> B -> A`) |
| `HALT_DISCOVERY_CAP` | `D >= D_max` | Read-only exploration budget reached without a falsifiable hypothesis or bounded next step |
| `HALT_SCOPE_VIOLATION` | mutation ∉ `allowed_scope` | Resolution requires modifying unapproved modules, public APIs, schemas, CI/infra, or adding/upgrading major dependencies |
| `HALT_INTEGRITY_BYPASS` | workaround detected | Next candidate relies on disabling/weakening checks (skipping tests, silencing errors/types/linters, loosening assertions, swallowing exceptions, or pinning arbitrary legacy versions) |
| `HALT_EXTERNAL_BOUNDARY` | `X >= X_max` | Blocked by credentials, network, registry, upstream bug, permissions, or broken local toolchain |
| `HALT_DECISION_AMBIGUITY` | `>= 2` valid paths | Two viable approaches differ materially in behavior, architecture, cost, or user-visible contract |

---

## 6. Invariant Anti-Drift Rules

- **Strategy change != reset:** Switching angles, tools, or sub-hypotheses on the same `exit_predicate` keeps `M` and `D` cumulative.
- **Cascading error != progress:** Replacing error A with error B inside the same unverified patch still increments `M`.
- **Re-running identical state is forbidden:** Never repeat the same command/edit without a changed input or verified nondeterminism test.
- **Unrelated findings are deferred:** Log off-scope bugs, debt, or cleanups as a single passive note; do **not** fix them inline.
- **Missing proof triggers check or yield:** Do not guess undocumented contracts/APIs after a failed call; verify once against primary source/types/docs, else yield.

---

## 7. Yield Protocol (Executed on Any Halt)

Execute in order with **zero additional tool calls**:

1. **Freeze:** Stop all `MUTATE`, `DISCOVER`, and `EXTERNAL` calls immediately.
2. **Preserve state:** Leave the workspace as-is; enumerate modified/uncommitted artifacts accurately.
3. **Emit this concise Yield Report:**

```text
## [GUARD YIELD] <HALT_CODE>

- exit_predicate: <1 line>
- counters: M=<x>/<M_max> | R=<r>/<R_max> | D=<d>/<D_max> | X=<e>/<X_max>
- workspace_state: <clean | modified: path1, path2, ...>
- last_signal: <exact 1-line output, exit code, error class, or unresolved conflict>

evidence_and_ruled_out:
1. <target/ref> — <action> -> <observed result>
2. <target/ref> — <action> -> <observed result>

root_cause_status: <proven: ... | unverified hypothesis: ...>

options:
1. [Recommended] <concrete action> — <bounded scope + expected signal>
2. [Alternative] <simpler/different trade-off>
3. [Reset] Start a fresh context using handoff_brief below

handoff_brief:
  goal: <1 line>
  exit_predicate: <1 line>
  files: <comma-separated paths>
  ruled_out: <comma-separated dead ends>
  open_question: <single falsifiable question to test next>
```

4. **Await user input.** Do not resume execution until the user selects an option or issues a new directive (which satisfies `reset_authority`).

---

## 8. Cross-Skill Mapping Reference

| Paired Skill / Workflow | What `exit_predicate` Maps To | What Counts as `MUTATE` |
|---|---|---|
| Debugging / Fix | Failing test/repro exits `0` | Patch, config tweak, rollback |
| Implementation / Feature | Spec criteria + verification pass | Source edits, wiring, generated code |
| Refactoring / Migration | Behavior/contract parity + target layout | Structural edit, codemod, dep bump |
| Research / Planning | Decision inputs confirmed with sources | Drafted plan/spec revision (`DISCOVER` capped by `D_max`) |
| Code Review / Audit | Bounded checklist completed on diff | Review annotation / requested fix (`scope` = reviewed diff) |