# Problem Statement & User Persona

**Topic Chosen:** `[2] Alert Triage Workflow` — Show how a security engineer might investigate and resolve a cloud security alert.

---

## Problem Statement

Security teams running multi-cloud and Kubernetes workloads get buried under alerts. A single production cluster easily produces hundreds of disconnected posture warnings, IAM flags, and runtime events every week.

When an alert fires today, the security engineer usually has to open four different places (cloud console, IAM, `kubectl`/runtime logs, and GitHub) just to answer basic questions:
1. Is this alert actually reachable and exploitable in production, or is it just a misconfiguration on an isolated staging box?
2. What else could an attacker touch if this workload is compromised?
3. Who owns this service, and how do we fix it without breaking live traffic?

Because posture, identity, and runtime signals sit in separate silos without a safe preview for fixes, real exposures stay open while engineers burn time chasing low-risk findings or asking around on Slack to find the right owner.

---

## User Persona

### Primary User: Cloud Security / DevSecOps Engineer
- **Setup:** Part of a small security team (2–4 people) supporting 30–50 microservices across AWS and Kubernetes.
- **Tools used daily:** AccuKnox, AWS IAM/CloudTrail, GitHub, Terraform, Jira, and Slack.
- **What they are trying to get done:**
  - Quickly separate live, reachable risks from background hygiene issues.
  - Give app developers enough proof (exposure path + blast radius) that they actually prioritize the fix.
  - Lock down runtime behavior without accidentally causing a production outage.
- **Main frustrations:**
  - The same broken pod generates separate CSPM, Kubernetes, and runtime alerts.
  - Static severity scores (like CVSS) do not say whether a container is internet-facing or even running the vulnerable package.
  - Turning on strict blocking policies immediately feels risky, so teams leave policies in alert-only mode forever.
  - Finding which team owns a resource takes 10–15 minutes of checking Terraform repos and Slack channels.

### Secondary User: Backend / Platform Engineer (the person who merges the fix)
- Gets assigned the Jira ticket or PR. They do not want a 10-page security scan export; they want to see the exact Terraform/YAML line to change and confirmation that the change will not break their service.
