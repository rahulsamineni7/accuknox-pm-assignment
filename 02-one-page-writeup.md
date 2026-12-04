# Alert Triage Workflow — Proposed Features, Prioritization & Metrics

## 1. Proposed Features

1. **Grouped Alert Queue with Context-Based Scoring (Screen 1)**
   Instead of listing every raw CSPM, IAM, and runtime check separately, findings on the same workload or attack path are grouped into one incident. Incidents are ranked by a composite score (internet exposure + IAM permissions + runtime activity + sensitive data tags) and default to showing reachable production risks first. Each row pulls the likely owner from Git/CODEOWNERS or Kubernetes namespace labels upfront.

2. **Single-Screen Investigation & Attack Path (Screen 2)**
   Brings three things together so the engineer stops jumping between consoles:
   - **Combined timeline:** Runtime events (e.g., an unexpected shell or `aws s3` call), IAM role details, and the recent Git PR that introduced the config.
   - **4-hop attack path:** Shows how external traffic reaches the pod and what data or secondary resources (RDS, Secrets Manager, S3) the attached role can touch, plus a toggle to preview how the fix breaks the path.
   - **Past precedent:** Shows how a similar incident in the same org was resolved previously.

3. **Tiered Remediation with 7-Day Traffic Check (Screen 3)**
   The biggest reason teams hesitate to enforce runtime rules is fear of breaking production. Before applying anything, AccuKnox replays the proposed rule against the last 7 days of traffic logs to show whether legitimate calls would be impacted. Engineers can pick:
   - **Option A (Default):** Start a KubeArmor policy in **Audit mode** for 24 hours and open a scoped Terraform/IAM PR based on 90-day observed usage.
   - **Option B (Emergency):** Isolate the pod via NetworkPolicy and revoke active IAM tokens (requires a second approver).
   - **Option C (Exception):** Snooze only with a written reason and a hard expiry date (max 30 days) for audit tracking.
   Once the PR merges, AccuKnox runs a targeted re-check and closes the incident automatically.

---

## 2. Prioritization

| Priority | Feature | Why this order |
|---|---|---|
| **P0 (Ship first)** | Workload/path grouping + context risk score | Cuts queue noise right away using posture, IAM, and runtime data AccuKnox already collects. Builds trust on day one. |
| **P0 (Ship first)** | Combined timeline + Git/K8s owner lookup | Saves 15–20 minutes of manual CloudTrail and Slack digging per alert; straightforward to build over existing connectors. |
| **P1 (Next)** | 7-day traffic replay + Terraform/IAM PR diff | Directly removes the "will this break prod?" blocker and hands developers a merge-ready fix instead of a vague ticket. |
| **P1 (Next)** | Attack-path view + auto re-check on PR merge | Makes it easy to justify priority to app teams and closes the loop without manual Jira follow-ups. |
| **P2 (Later)** | AI triage chat & custom query language | Intentionally left out of v1. Adding chat on top of noisy, ungrouped alerts only creates more noise; fix grouping and safe remediation first. |

---

## 3. Success Metrics (First 90 Days)

| Metric | Baseline | 90-Day Target | What it tells us |
|---|---|---|---|
| **Median time to triage & resolve (Critical)** | ~40 min | **< 10 min** | Main speed gain from grouping, single-screen context, and owner lookup. |
| **Findings-to-incident compression ratio** | 1 : 1 | **>= 8 : 1** | Whether grouping actually shrinks the daily queue without hiding real risks. |
| **% of Critical/High fixed via Audit + PR flow** | 0% (manual) | **>= 50%** | Whether engineers trust the workflow enough to stop exporting CSVs to Jira. |
| **Production policy rollback / false-block rate** | N/A | **< 0.5%** | Guardrail metric to ensure the 7-day check and Audit-first flow prevent outages. |
| **Snoozed alerts with valid expiry & reason** | Unbounded | **100%** | Prevents ignored alerts from turning into silent compliance gaps. |
