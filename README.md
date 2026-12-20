# Quiet Ledger at the Policy Desk

[![make.fun competition](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p603-entry/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p603-entry/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

An entry for the Friday 18 December 2026 round of the spec-rego desk on
[make.fun](https://make.fun/bounty/desk-spec-rego-20261218): Rego, the
Open Policy Agent's policy language, rebuilt in plain JavaScript one leaf
of the design at a time, each leaf checked against the outcomes OPA
v1.23.0 itself produces.

The entry itself is a single file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The work lives on the desk, not in this repository: leaves of the design
are built and sent there while the round is open. The idea worth keeping
from Rego, in one line: undefined is not false -- a rule that never fires
has no value at all, and a `default` is simply where that absence is
given a name.
