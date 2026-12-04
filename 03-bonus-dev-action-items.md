# Bonus Task: Development Action Items for Engineering Discussion

Here are the concrete technical items and open questions I would bring to sprint grooming with the backend, runtime, and frontend teams.

## 1. Correlation & Scoring (Backend / Data)
- **Define a shared entity key:** Map CSPM, CIEM, Kubernetes, and KubeArmor events onto a common resource key (`cloud_account + cluster + namespace + workload + iam_role_arn`) so duplicate findings collapse into one incident within a few seconds of ingestion.
- **Keep the v1 score deterministic and transparent:** Use an explicit weighted formula (`internet_reachable + runtime_hit + broad_iam + sensitive_data_tag`) rather than a black-box ML score, and return the breakdown in the API so the UI can explain *why* an alert scored 96.
- **Index past resolutions:** Store `(rule_id, resource_type, fix_action)` on closed incidents so Screen 2 can query "past similar incidents" with a simple lookup.

## 2. 7-Day Traffic Check & Guardrails (Runtime / KubeArmor)
- **Fast replay query:** Build an aggregation endpoint over the last 7 days of syscall/network summaries and CloudTrail events that returns `{ total_checked, would_block_legit, flagged_anomalies }` in under 3 seconds.
- **Audit-to-Block promotion flow:** Support a 24-hour Audit timer on KubeArmor policies that pings the owner when 0 false positives occur so they can promote to Block in one click.

## 3. Owner Lookup & Auto-PR (Integrations)
- **Owner fallback chain:** Look up ownership from Git annotations / `CODEOWNERS` first; if the resource wasn't deployed via GitOps (manual console change or shared CI bot), fall back to Kubernetes namespace labels and cloud resource tags.
- **Template-based IaC diffs:** Generate Terraform/YAML patches from observed 90-day IAM usage (Access Advisor / CloudTrail) using deterministic templates rather than free-form generation so PRs stay valid HCL/YAML.
- **PR merge webhook:** Listen for GitHub/GitLab `pull_request.merged` webhooks to trigger a targeted re-scan of just the affected resources and close the incident automatically.

## 4. UI & Compliance Guardrails (Frontend / API)
- **Bound the attack-path graph:** Cap the default view to 4–6 hops and keep secondary reachable assets in a summary box so large multi-account graphs stay fast.
- **Enforce exception fields at the API layer:** Require a reason category, note, and expiry (`<= 30 days`) before allowing any incident to be snoozed.

## Questions to Clarify with Engineering
1. What is the typical delay between a KubeArmor runtime event and a cloud posture inventory update?
2. Do we already store pre-aggregated syscall/CloudTrail summaries in ClickHouse/OpenSearch so the 7-day check does not hit cold logs?
3. For customers hesitant to grant write access via a GitHub App, should we also offer a "Download patch / copy diff" fallback on Screen 3?
