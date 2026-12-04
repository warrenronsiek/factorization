# Factorization

**Factorization** is an agent skill for building deterministic, repository-owned structural analysis and complexity measurements across programming languages.

Interactive walkthrough and slide deck: [warren-r.com/#software-factorization](https://warren-r.com/#software-factorization)

## Why this exists

When developers or AI coding agents refactor a growing codebase, they usually judge whether structure got cleaner by gut feel. Worse, naive static rules are easy for agents to game:

- Cap lines per function, and an agent chops one clear 30-line routine into six 5-line wrappers with wide argument lists.
- Use raw cyclomatic complexity without subtracting each function's baseline of `1`, and zero-branch helpers get penalized just for existing.
- Measure one module in isolation, and an agent makes it look smaller on paper simply by pushing messy logic across boundary calls into neighboring files.
- Rely only on syntax clone detectors, and you miss parallel agent sessions reinventing the same retry or validation workflow with different variable names.

Instead of calling an LLM on every pull request or inventing one black-box `0–100` health score, Factorization uses a coding agent **once** during setup to inspect your repository, wire up real compilers or syntax parsers, and leave behind a fast, deterministic local CLI and CI check suite that runs in seconds without any model calls.

## What the skill builds in a target repository

Following the eight-stage procedure in [`SKILL.md`](SKILL.md), an agent equips your repository with:

1. **Source inventory and measurement contract** ([`assets/configuration-contract.json`](assets/configuration-contract.json)) pinning eligible roots, exclusions, token/node mass rules, and versioned ranking profiles.
2. **Orthogonal responsibility annotations** ([`references/annotations-and-ir.md`](references/annotations-and-ir.md)) separating user-facing **features** (`inventory.reserve`), reusable **capabilities** (`time.parse`), and architectural **roles** (`adapter`, `domain`).
3. **Interpretable structural measurements** ([`references/metrics.md`](references/metrics.md)):
   - Owned code volume `V(S)`, baseline-adjusted decision burden `B(S) = sum max(0, CC(u) - 1)`, and outgoing boundary coupling,
   - Physical container tag mixing `T(C)`, structural disconnectedness `D(S)`, and entropy-based effective file spread `N(f)`,
   - Conserved clone-family excess `(k - 1)s` and fair per-copy attribution `(1 - 1/k)s`,
   - Residual pairwise compression gain `G` and normalized compression distance (`NCD`) after stripping already-shared helpers.
4. **Deterministic CLI, CI lints, and `AGENTS.md` instructions** ([`references/integration-and-linting.md`](references/integration-and-linting.md), [`assets/AGENTS-section.md`](assets/AGENTS-section.md)) exposing `inventory`, `check`, `analyze`, `rank`, `compare`, `diff`, `lint`, and `explain`.

## Installation

Install directly into your coding agent's skills directory, or via the `skills` CLI:

```sh
# Install via skills CLI
npx skills add warrenronsiek/factorization

# Or clone directly for Codex / Claude Code / Antigravity
git clone https://github.com/warrenronsiek/factorization.git ~/.agents/skills/factorization
```

It is also bundled natively with [Nexus](https://github.com/warrenronsiek/nexus) via `nexus install`.

## Using the skill

1. **Initial rollout:** Ask your coding agent to apply `$factorization` to your repository in a dedicated pull request.
2. **Bounded optimization passes:** Once the deterministic CLI is merged, ask an agent to optimize against a specific ranking profile (for example, unlinked feature pairs with high residual compression gain), verify behavior with tests, and re-measure under the locked contract.

## Reference kernel and numerical conformance checks

The repository ships a zero-dependency Python reference implementation of the core mathematical kernels ([`scripts/metric_kernel.py`](scripts/metric_kernel.py)) along with 32 unit tests and 25 portable numerical test vectors ([`assets/metric-vectors.json`](assets/metric-vectors.json)) so adapters in any language can verify exact numerical conformance:

```sh
python3 -B -m unittest discover -s scripts -p test_metric_kernel.py
python3 -B scripts/metric_kernel.py --check-vectors assets/metric-vectors.json
```

## Repository layout

- [`SKILL.md`](SKILL.md) — Complete 8-stage agent rollout and maintenance specification
- [`references/annotations-and-ir.md`](references/annotations-and-ir.md) — Feature, capability, and role taxonomy, scopes `I(f)` and `P_r(f)`, and IR schema
- [`references/language-adaptation.md`](references/language-adaptation.md) — Semantic compiler/AST extraction, database resource links, and polyglot rules
- [`references/metrics.md`](references/metrics.md) — Full mathematical specification, edge cases, attribution, and ranking profiles
- [`references/integration-and-linting.md`](references/integration-and-linting.md) — CLI subcommands, report schemas, baseline fingerprinting, and CI gates
- [`references/validation-and-acceptance.md`](references/validation-and-acceptance.md) — Required invariants and clean-checkout acceptance criteria
- [`scripts/metric_kernel.py`](scripts/metric_kernel.py) & [`scripts/test_metric_kernel.py`](scripts/test_metric_kernel.py) — Reference math kernels and unit tests
- [`assets/metric-vectors.json`](assets/metric-vectors.json) — Portable cross-language conformance vectors

## Credits & License

Inspired by conversations with Robert Hanna on structural factorization, Shyam Chidamber and Chris Kemerer's object-oriented metrics, John Ousterhout's *A Philosophy of Software Design*, and Rudi Cilibrasi and Paul Vitányi's normalized compression distance.

Released under the [MIT License](LICENSE).
