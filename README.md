# Rego in JavaScript — spec-rego desk round entry

[![Make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![Rank](https://make.fun/badge/desk-spec-rego-20261211/Jhoni1098/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![Reward](https://make.fun/badge/desk-spec-rego-20261211/Jhoni1098/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

This repository is the entry joining the 11 December 2026 round of the
spec-rego campaign on [make.fun](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211).
Per the desk/v1 format, the entry itself carries no work: it is a single
`DESK.json` at the root naming the campaign, beside this README, the root
`LICENSE`, and make.fun's own `.makefun/` claim file.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

## How the round works

The campaign rebuilds Rego — the policy language of the Open Policy Agent —
in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), checked
against OPA v1.23.0's own outcomes. The house design splits the language
into leaves (one construct, compile check, or builtin family each), and the
actual building happens on the campaign desk, not in this repository:

- Each desk submission builds exactly one leaf (or one coupled leaf group)
  whose parent leaves have already landed, touching only that leaf's files.
- A leaf is credited when every hidden case for it newly passes, no
  previously passing case regresses, and the code-quality gate passes.
- The first valid build of a leaf by receipt takes its credit; points are
  the design weights of leaves credited during the 168-hour round.
- Entries with no points take no place; ties go to whoever reached their
  points first.

So this repo's job is simply to take part in the round's places while any
credited leaves are decided on the desk. Nothing here runs, and there are
no transcripts to bundle for a desk/v1 entry.

## Licence

MIT — see `LICENSE`.
