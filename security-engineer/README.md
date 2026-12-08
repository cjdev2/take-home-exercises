# Software Engineer 3 (Security) — Take-Home Assignment

## Overview

This role is a platform engineer on EngExp, the team that runs CJ's clusters, with a focus on security. The assignment has three parts:

1. **Cluster networking design** - design the VPC, CNI and routing for two EKS clusters under real constraints.
2. **Workload isolation on a shared cluster** - design how one service's secrets and cloud access stay with that service, then build, test and run the webhook that enforces it.
3. **Alerting platform design** - design how alerts reach the right on-call on a shared cluster, then build and run it.

All three are things AI can draft but only an engineer who understands the mechanics can defend. Expect to walk through your reasoning live in a later stage.

---

## AI Policy

AI tools are expected. We want to see you work with one, so the conversation is part of the submission.

**Required: `ai-conversation.md` (or the tool's own export) with the complete, raw conversation between you and the AI, from your first prompt to your last, unedited.**

- Export it exactly as the tool produces it. If you used more than one tool or more than one chat, include every one.
- Summaries, excerpts, screenshots of parts, and a list of prompts are not accepted.
- **A submission without the raw conversation will not be processed. We will not ask for it again.**

We read the conversation to see how you work with AI: what you asked, what the AI got wrong, where you pushed back, and what you ran to check it. AI-generated security assessments can be confidently wrong in ways that are easy to miss. Pasting the problem in and copying the answer out will be obvious from it, and it will not pass.

In a later stage you will defend your work live. AI and web search are allowed in that conversation, and we will ask how you knew each answer was right. Any live coding exercise in that stage is without AI.

---

## Part 1: Cluster Networking Design

CJ runs production workloads on EKS. You need to configure networking for two EKS clusters in two VPCs — `10.0.1.0/24` (Cluster 1) and `10.0.2.0/24` (Cluster 2) — both connected to the corporate network via VPN (IP range `10.0.0.0/8`).

Requirements:

- **Separate VPCs:** Each cluster is in a different VPC.
- **VPN connectivity:** Both clusters are connected to the corporate network via VPN.
- **IP addressing:** No additional IPs can be used in `10.0.0.0/8`.
- **Large number of pods:** Both clusters run thousands of pods.
- **Exposing endpoints:** Cluster 2 exposes multiple endpoints that must be reachable from within the corporate network.
- **Traffic routing:** Pods in Cluster 1 need to reach endpoints in Cluster 2 *without* using the VPN.

### Deliverable — `networking-design.md`

Describe how you would configure networking to meet every requirement above. Be specific about:

- How you avoid IP exhaustion given thousands of pods on a `/24`, without consuming more of `10.0.0.0/8`.
- The exact Kubernetes/CNI mechanism that makes your IP plan work — not just "add a CIDR," but what the VPC CNI needs in order to actually assign pod IPs from it.
- How Cluster 1 pods reach Cluster 2 endpoints without traversing the VPN, including what has to change beyond "connect the two VPCs."
- How Cluster 2's endpoints are exposed to the corporate network.
- Any assumptions, tradeoffs, or failure modes in your design.

---

## Part 2: Workload Isolation on a Shared Cluster

CJ runs one shared EKS cluster for dozens of squads. Each squad deploys from its own Git repo through ArgoCD.
The platform team runs ArgoCD and the cluster's own controllers. Design how a service's secrets and AWS access
stay with that service, then build the guard that enforces it.

Requirements:

- **Self-service:** A squad ships a new service by merging to its own repo. No ticket to the platform team.
- **One namespace per squad:** Each squad has exactly one namespace and one repo. Squads will not split them.
- **Least privilege:** A secret is readable only by the service that needs it, even inside its own squad.
- **AWS access:** A service that needs AWS gets exactly the access it needs, and nothing else in the cluster gets it. No long-lived AWS keys.
- **Platform team:** The platform's own controllers keep the cluster-wide access they need to run.

Example: the payments squad runs two things in its namespace.

```yaml
# payments-api: a Deployment that serves card payments. Needs the database password and read access to one S3 bucket.
# nightly-report: a CronJob that builds a CSV report. Needs neither.
apiVersion: v1
kind: Secret
metadata:
  name: payments-db
  namespace: payments
stringData:
  password: example-only
```

### Deliverables

- `isolation-design.md`. Be specific about:
  - What the squad and the platform team each configure, and where it lives.
  - Every identity the payments-api pod presents on its way to the database password and to S3, and what makes each one trustworthy.
  - Everything that went wrong when you first ran it, how you found each cause, and how you fixed it.
  - How you prove it works, and what your proof cannot see.
- The guard itself, written as a validating admission webhook or a controller in a general-purpose language. Go is preferred, because our own webhooks and controllers are written in Go, but Python or a JVM language is accepted. A policy language such as CEL, Rego or Kyverno is not enough on its own.
- Tests for the guard that send it real admission requests and check only whether each one is allowed and why. Stub only what is outside your code.
- Optional: proof that the guard works in a real cluster with ArgoCD. A local cluster (kind, k3d or minikube) is enough. If you skip it, say what you would expect to see.

You do not need an AWS account: write the AWS parts as you would ship them and say what you could not run.

---

## Part 3: Multi-Tenant Alerting Platform

CJ runs one shared EKS cluster for dozens of squads. The platform team runs Prometheus and Alertmanager on it
with the Prometheus Operator. Design how alerts reach the right on-call.

Requirements:

- **Self-service:** A squad adds a `PrometheusRule` and an `AlertmanagerConfig` in its own namespace. No ticket to the platform team.
- **Isolation:** A squad cannot see or page on another squad's alerts.
- **Paging:** Each squad pages its own PagerDuty service.
- **Environments:** The same rule runs in prod and in lab. Only prod may wake a human.
- **Platform team:** The platform's own alerts, such as a full node disk, page the platform on-call.

Example: the orders squad wants a page when its RabbitMQ queue backs up.

```yaml
- alert: OrderQueueBacklog
  expr: max by (queue) (rabbitmq_queue_messages_ready{queue="orders"}) > 10000
  for: 10m
  labels:
    severity: critical
```

### Deliverable — `alerting-design.md`

Describe the design that gets the orders alert and a node-disk alert to the right phones. Be specific about:

- What the squad and the platform team each configure, and where it lives.
- Every label the alert carries on its way to PagerDuty, and where each one comes from.
- Everything that went wrong when you first ran it, how you found each cause, and how you fixed it.
- How you prove it works, and what your proof cannot see.

Build and run it. A design that was never tried will not survive the live stage.

---

## `ai-conversation.md` (required)

See AI policy above.
