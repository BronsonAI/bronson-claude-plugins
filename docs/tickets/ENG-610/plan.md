# ENG-610 — Plan

**Linear:** https://linear.app/bronsonai/issue/ENG-610 · **Type:** Improvement · **Author:** Kevin

## Why

The skills disagreed with each other and with "How we use Linear at Bronson":
`release` and `hotfix` set tickets to Done, and `bronson-linear-rules` told Claude to use
Linear's "Copy branch name". Decided by Kevin on 2026-12-09: the branch format stays
`{type}/{first-name}-{KEY}-{description}`, and only the acceptor sets Done.

## Changes

| File | Change |
|---|---|
| `bronson-engineering-workflow` | Status list gains `Ready for acceptance`; states who sets Done; points to `bronson-linear-rules` |
| `bronson-linear-rules` | Branch rule uses the conventions format; PR body comes from `pr-create`; stale "newer than" note replaced |
| `pr-create` | Body starts with `Fixes ENG-###` (or `Part of`); step 7 leaves Done to the acceptor |
| `release` | No status changes; flags tickets not yet accepted; reports their status after the deploy |
| `hotfix` | Close-out hands the ticket over at `Ready for acceptance` instead of setting Done |
| `README.md` | `release` row says it never sets Done |

## Risks

Every seat picks this up on merge to `main`. The changes remove status writes and change
text only; no skill gains a new side effect.

## Test

Read-through for consistency: `grep -rn "Done" plugins/` shows no skill that sets Done.
The team page (Notion, "Claude Skills — Bronson Engineering Workflow") already describes
this behaviour.
