# AccuKnox Product Management Trainee Assignment

**Selected Topic:** `[2] Alert Triage Workflow` — Show how a security engineer might investigate and resolve a cloud security alert.

## Figma Wireframes (3 Annotated Screens)
- **Figma File:** https://www.figma.com/design/RwEFpiEb0nWocvNUh1AsOj
- **Screens included:**
  1. **Alert Triage Queue** ([PNG](./wireframes/screen1-triage-queue.png)) — Groups raw CSPM, IAM, and runtime findings into ranked incidents with context scoring and upfront Git/K8s owner lookup.
  2. **Investigation & Attack Path** ([PNG](./wireframes/screen2-investigation-blast-radius.png)) — Combines runtime, IAM, and Git evidence in one view alongside a 4-hop attack path, secondary resource exposure, and past similar incidents.
  3. **Safe Remediation & Rollout** ([PNG](./wireframes/screen3-guided-remediation.png)) — Replays proposed rules against 7 days of traffic, pairs a 24h KubeArmor Audit policy with a scoped Terraform PR, and re-checks on PR merge.

## Assignment Files
- [`01-problem-and-persona.md`](./01-problem-and-persona.md) — Problem statement and user persona breakdown
- [`02-one-page-writeup.md`](./02-one-page-writeup.md) — 1-page write-up on features, prioritization, and success metrics
- [`03-bonus-dev-action-items.md`](./03-bonus-dev-action-items.md) — Bonus: engineering action items & open questions for grooming
- [`AccuKnox_PM_Writeup.pdf`](./AccuKnox_PM_Writeup.pdf) — Single-page printable PDF version of the write-up
