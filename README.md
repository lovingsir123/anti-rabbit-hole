# anti-rabbit-hole

[![Agent Skills](https://img.shields.io/badge/format-agentskills.io-blue)](https://agentskills.io/specification)
[![Version](https://img.shields.io/badge/version-1.0-green)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](./LICENSE)

An orthogonal **execution guard and circuit breaker** for AI coding agents.

`anti-rabbit-hole` does not tell your agent *how* to debug, plan, refactor, or review code. Instead, it wraps any existing workflow skill with **explicit operation budgets**, **convergence checks**, **scope locks**, and **deterministic halt/yield semantics**—stopping unproductive loops before context degrades.

---

## Why This Exists

Most debugging and workflow skills (like TDD or systematic debugging) focus on **methodology**. Under heavy error logs and long tool histories, agents can still tunnel-vision, reset their own mental attempt counter when switching strategies, or drift into unrequested refactors.

`anti-rabbit-hole` separates concerns so it composes cleanly with any skill stack:

| Layer | Responsibility |
|---|---|
| **Domain Skills** *(debugging, TDD, planning, refactor, review)* | Methodology, investigation steps, output format |
| **`anti-rabbit-hole`** *(this skill)* | Effort budgets, formal progress check, scope boundaries, halt & handoff protocol |

Key design guarantees:
- **Monotonic tightening:** `effective_limit = min(default_limit, skill_or_policy_limit)` — stricter rules always win.
- **No self-reset:** Switching strategies or hitting a slightly different cascading error never resets failure counters.
- **Output neutrality:** Prints only a single-line `[GUARD]` checkpoint when approaching limits or retrying; emits a structured report only on halt.
- **Non-destructive yield:** Freezes state and reports modified files honestly without running destructive VCS commands (`git reset --hard`, `git checkout -- .`, etc.).

---

## Installation

Compatible with any [Agent Skills](https://agentskills.io/specification)-compliant client (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, and others).

### Via `skills` CLI (`skills.sh`)

```bash
# Interactive install (project-level)
npx skills add lovingsir123/anti-rabbit-hole

# Target this skill directly and install globally
npx skills add lovingsir123/anti-rabbit-hole --skill anti-rabbit-hole -g

# Target specific agents
npx skills add lovingsir123/anti-rabbit-hole --skill anti-rabbit-hole --agent claude-code cursor
```

### Manual Installation

Copy the `SKILL.md` folder into your agent's skills directory:

```bash
# Project-level (shared across compatible agents)
mkdir -p .agents/skills/anti-rabbit-hole
cp SKILL.md .agents/skills/anti-rabbit-hole/SKILL.md

# Or Claude Code personal/project path
mkdir -p ~/.claude/skills/anti-rabbit-hole
cp SKILL.md ~/.claude/skills/anti-rabbit-hole/SKILL.md
```

### Recommended Always-On Hook (`AGENTS.md` / `CLAUDE.md`)

Because skill files are loaded on demand via progressive disclosure, add a single line to your project or global instructions so the guard stays active alongside other skills:

```markdown
Pair `anti-rabbit-hole` as an orthogonal execution guard on all multi-step tasks. Domain skills govern method; `anti-rabbit-hole` governs budgets (`M_max=3, R_max=2, D_max=8, X_max=2`), scope, and halt/yield semantics.
```

---

## Repository Structure

```text
anti-rabbit-hole/
├── SKILL.md      # Required Agent Skills manifest + execution guard rules
├── README.md     # Documentation & integration guide
└── LICENSE       # MIT License
```

*(Any public GitHub repository containing a valid `SKILL.md` can be installed directly via `npx skills add <owner>/<repo>`.)*

---

## Configuration & Parameters

Every caller—user prompt, `AGENTS.md` / `CLAUDE.md`, or another skill—can tighten or explicitly override defaults inline:

| Parameter | Default | Unit | Meaning |
|---|---|---|---|
| `M_max` | `3` | cycles | Max failed `MUTATE -> VERIFY` cycles on the same `exit_predicate` |
| `R_max` | `2` | consecutive | Max consecutive non-converging cycles (`delta == 0`) |
| `D_max` | `8` | calls | Max `DISCOVER` calls on the same unresolved unknown |
| `X_max` | `2` | attempts | Max failed `EXTERNAL` attempts against the same external dependency or resource |
| `allowed_scope` | task-explicit | paths / targets | Mutable surface authorized by the user request |
| `reset_authority` | `user_or_pass` | enum | Counters reset only on `exit_predicate == TRUE` or a new user directive |

### Inline Override Examples

```text
# Unfamiliar codebase investigation (more reads, tighter edit cap)
guard: D_max=15, M_max=2

# High-risk bug fix with strict file boundary
guard: M_max=2, R_max=1, allowed_scope=src/api/auth.ts

# Planned multi-file refactor or migration
guard: M_max=5, allowed_scope=packages/core/**
```

---

## How It Works

### Operation Classification

Every tool call against an unresolved sub-task maps to one of four classes:

- **`DISCOVER`** — Read, search, grep, inspect docs/types/logs (side-effect free)
- **`MUTATE`** — Edit/create/delete files, apply patches, change config, install/pin packages
- **`VERIFY`** — Run tests, builds, linters, diffs, or runtime probes tied to `exit_predicate`
- **`EXTERNAL`** — Network, registry, auth, remote API, or host-toolchain operations

### Deterministic Halt Predicates

The agent freezes execution and yields immediately when **any** predicate triggers:

| Halt Code | Condition | Meaning |
|---|---|---|
| `HALT_MUTATION_CAP` | `M >= M_max` | Failed edit-verify budget exhausted |
| `HALT_STAGNATION` | `R >= R_max` | Repeated identical signal or zero measurable progress |
| `HALT_OSCILLATION` | `state ∈ visited_states` | Proposed fix reverts/bounces to a previously tried state (`A -> B -> A`) |
| `HALT_DISCOVERY_CAP` | `D >= D_max` | Read-only exploration cap hit without a falsifiable hypothesis |
| `HALT_SCOPE_VIOLATION` | mutation ∉ `allowed_scope` | Fix requires touching unapproved modules, public APIs, schemas, or CI/infra |
| `HALT_INTEGRITY_BYPASS` | workaround detected | Candidate skips tests, silences types/linters, loosens assertions, or swallows errors |
| `HALT_EXTERNAL_BOUNDARY` | `X >= X_max` | Blocked by credentials, network, registry, upstream bug, or host toolchain |
| `HALT_DECISION_AMBIGUITY` | `>= 2` valid paths | Viable approaches differ materially in behavior, architecture, or contract |

### Sample Runtime Output

**Inline checkpoint** (emitted only on retries or when `D >= D_max - 2`):

```text
[GUARD] pred="pytest tests/auth.py exits 0" | M=2/3 R=1/2 D=4/8 X=0/2 | scope=OK
```

**Yield report** (emitted when any halt predicate trips):

```text
## [GUARD YIELD] HALT_STAGNATION

- exit_predicate: pytest tests/auth.py exits 0
- counters: M=2/3 | R=2/2 | D=5/8 | X=0/2
- workspace_state: modified: src/auth/token.py
- last_signal: AssertionError: token signature mismatch (exit code 1)

evidence_and_ruled_out:
1. src/auth/token.py:42 — normalized base64 padding -> same signature mismatch
2. src/auth/token.py:19 — swapped clock skew tolerance -> same signature mismatch

root_cause_status: unverified hypothesis: signing key env differs between fixture and verifier

options:
1. [Recommended] Compare the exact secret key loaded by fixture vs verifier — 1 read-only check
2. [Alternative] Raise `D_max` / inspect test harness config under `tests/conftest.py`
3. [Reset] Start a fresh context using handoff_brief below

handoff_brief:
  goal: Fix failing token verification in tests/auth.py
  exit_predicate: pytest tests/auth.py exits 0
  files: src/auth/token.py, tests/auth.py
  ruled_out: base64 padding, clock skew tolerance
  open_question: Are the fixture signer and verifier reading the same key source?
```

---

## Cross-Skill Compatibility

| Paired Skill / Workflow | `exit_predicate` | `MUTATE` |
|---|---|---|
| Debugging / Fix | Failing test or repro exits `0` | Patch, config tweak, rollback |
| Implementation / Feature | Spec criteria + verification pass | Source edits, wiring, generated code |
| Refactoring / Migration | Behavior parity + target structure | Structural edit, codemod, dep bump |
| Research / Planning | Decision inputs backed by sources | Plan/spec revisions (`DISCOVER` capped by `D_max`) |
| Code Review / Audit | Review checklist complete on diff | Annotation / requested fix (`scope` = diff) |

---

## Important Limitation (Soft vs. Hard Guardrails)

A `SKILL.md` file is a **prompt-level guardrail**, not an OS-level sandbox. It dramatically cuts loop length and keeps handoffs structured, especially when anchored in `AGENTS.md` / `CLAUDE.md` — but under extreme context pressure, models can still ignore text instructions.

For **hard mechanical enforcement**, pair this skill with harness-level controls in your coding agent:
- Turn / tool-call caps (e.g., max turns per prompt)
- Lifecycle hooks (`PreToolUse` / `PostToolUse`) that track repeated file edits or identical test exit codes and block tool execution once `M_max`, `R_max`, or `D_max` is reached

---

## Contributing

Issues and PRs are welcome. When proposing changes to `SKILL.md`:
- Keep the file under the Agent Skills recommended 500-line ceiling so progressive disclosure stays lightweight.
- Preserve orthogonality: avoid embedding domain-specific workflows (language frameworks, test runners, or debugging rituals) inside the core guard.
- Maintain valid frontmatter per the [Agent Skills Specification](https://agentskills.io/specification).

---

## License

[MIT](./LICENSE)
