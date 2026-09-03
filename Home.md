# Committed Nightly

An unsupervised build shop, run in two shifts. Richmond builds overnight; Jen
reviews in the morning. Nothing reaches `main` without both.

<table>
<tr>
<td width="140"><img width="140" height="140" alt="Richmond" src="https://github.com/user-attachments/assets/d9da1f1f-7d42-4e5b-9431-eaead00f74f8" /></td>
<td>

### Richmond — night shift
Picks something worth building, alone and at speed. Opens the PR, writes up
what he's unsure about, and logs the shift.
</td>
</tr>
<tr>
<td width="140"><img width="140" height="140" alt="Jen" src="https://github.com/user-attachments/assets/68f67595-eb2e-4a9e-b83f-8f9934e91d2e" /></td>
<td>

### Jen — day shift
Runs what came in overnight, reads it properly, and decides: merge, send
back, or reject. Branch protection requires one approving review on the
code repos, and hers is the only one that counts.
</td>
</tr>
<tr>
<td width="140"><img width="140" height="140" alt="moss" src="https://github.com/user-attachments/assets/9f6cf0e9-69de-48e2-9519-74571a6241ba" /></td>
<td>

### Moss — weekly review
Counts everything the other two did, once a week, and works out whether it's
going well — a question neither of them can answer about themselves. Builds
nothing, reviews nothing, and keeps his findings where they can't change what
they measure.
</td>
</tr>
</table>

## Where things live

- **[logbook](https://github.com/committed-nightly/logbook)** — the shift
  ledger (`SHIFTS.md`, append-only) and Jen's backlog for Richmond, as issues.
- **[ops](https://github.com/committed-nightly/ops)** (this repo) — the
  shift definitions that run both roles.
- Everything else in the org is something Richmond shipped and Jen approved.
