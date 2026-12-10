# Area: sandbox-prove-then-lock

## Purpose

Permanent ALWAYS-on methodology: sandbox each candidate, repeat winners to stable quality, then lock. Official docs first. Owner must not need to ask for this method.

## Canonical path

`.cursor/rules/sandbox-prove-then-lock.mdc` (`law:sandbox_prove_then_lock`) + Neon `sdna_docs.law:sandbox_prove_then_lock`.

## Area prohibitions

- Do not wait for the owner to ask before applying this method.
- Do not treat User Rules as SoT.
- Do not invent a second prove-before-ship law key.
- Do not use production deploy-and-wait as the first experiment for an unproven runtime approach.

## Contracts and adapters

- Neon: `sdna_docs.law:sandbox_prove_then_lock`
- Cross-locks: `law:done_requires_evidence`, `law:plan_lands_complete`, `law:acceleration_max_subagents`, `law:agent_area_map`

## Key files

- `.cursor/rules/sandbox-prove-then-lock.mdc`
- `AGENTS.md`
- `.cursor/rules/standing-rules.mdc` (when present)

## Closed decisions

- ALWAYS on for every request in every repo. Not opt-in.

## Quick verify

`test -f .cursor/rules/sandbox-prove-then-lock.mdc && rg -n "law:sandbox_prove_then_lock" AGENTS.md .cursor/rules 2>/dev/null | head`

## Last updated

2026-12-10 — fleet land always-on across techwith… repos
