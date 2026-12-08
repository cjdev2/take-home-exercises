# Senior Platform Engineer — Take-Home Assignment

## Overview

This assignment has three parts:

1. **Cluster networking design** — design the VPC/CNI/routing for two EKS clusters under real constraints.
2. **Operator design** — design a Kubernetes operator for a custom resource. Write the reconciler logic and explain your approach.
3. **Alerting platform design** — design how alerts reach the right on-call on a shared cluster, then build and run it.

These are the hardest, most job-specific parts of the role. All three are things AI can draft but only an engineer who understands the mechanics can defend — expect to walk through your reasoning live in a later stage.

Part 3 asks you to build and run what you design.

---

## AI Policy

AI tools are expected. We want to see you work with one, so the conversation is part of the submission.

**Required: `ai-conversation.md` (or the tool's own export) with the complete, raw conversation between you and the AI, from your first prompt to your last, unedited.**

- Export it exactly as the tool produces it. If you used more than one tool or more than one chat, include every one.
- Summaries, excerpts, screenshots of parts, and a list of prompts are not accepted.
- **A submission without the raw conversation will not be processed. We will not ask for it again.**

We read the conversation to see how you design with AI: what you asked, what the AI got wrong, where you pushed back, and what you ran to check it. Pasting the problem in and copying the answer out will be obvious from it, and it will not pass.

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

## Part 2: Kubernetes Operator Design

Write a Kubernetes operator that manages a custom resource, `CjPod`, which defines a Pod spec under `spec.template`. The operator should:

- Create a Pod based on the `spec.template` of the CjPod resource, with the same name and namespace.
- Delete the Pod exactly 3 minutes after creation, but only the Pod it created.
- Ensure graceful recovery: if the operator is terminated before deletion, it should clean up after restarting.
- Ensure the Pod runs for at least 3 minutes regardless of operator restarts.
- Implement unit tests to validate the operator's logic.

Example CjPod resource:

```yaml
apiVersion: interview.cj.dev/v1
kind: CjPod
metadata:
  name: cjpod-123
spec:
  template:
    metadata: {}
    spec:
      containers:
        - name: abc
          image: nginx
          ports:
            - containerPort: 80
```

### Deliverables

- `operator.go` (or equivalent) — reconciler implementation
- `operator_test.go` (or equivalent) — unit tests
- `design-notes.md` — explain your key design decisions: how you handle restarts, why you chose your timing approach, any tradeoffs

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
