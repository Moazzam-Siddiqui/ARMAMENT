# Go-to-market plan

## Positioning

**ARMAMENT is an approval-gated incident-response assistant for Dockerized services.** It helps a small engineering team gather operational evidence and propose bounded remediation while keeping a human in control of destructive actions.

Avoid positioning it as an autonomous SRE, self-healing production platform, or enterprise-ready incident management suite.

## Initial customer segment

Start with small software companies and engineering teams that:
- Run Docker Compose services on one dedicated host
- Have no dedicated 24/7 SRE function
- Can nominate one technical owner
- Want AI-assisted investigation but require approval before changes

Do not target Kubernetes fleets, regulated enterprises, or multi-tenant SaaS buyers in the first release.

## Buyer and message

- **Buyer:** CTO, engineering manager, or platform/DevOps lead
- **Pain:** During an incident, engineers manually inspect container health, logs, and resource usage before deciding what to do.
- **Value proposition:** A structured investigation workflow with bounded remediation proposals and human approval.
- **Proof required:** A live demo against disposable containers showing evidence gathering, approval prompts, scoped access, and audit records.

## Commercial motion

1. Recruit 3–5 design partners through direct outreach and technical demos.
2. Run a discovery call to confirm host model, workload count, security requirements, and current incident workflow.
3. Sell a paid, fixed-scope assisted pilot; do not start with a self-serve SaaS subscription.
4. Record setup time, time-to-evidence, operator trust, approval behavior, and recurring support burden.
5. Convert only validated deployments into a recurring support/maintenance plan.
6. Consider a broader self-serve or enterprise edition only after customer isolation, role-based access, upgrade safety, and support operations exist.

## Demo script

1. Show the labelled disposable service and explain the scope boundary.
2. Ask the agent to inspect service health, logs, restart history, and resource statistics.
3. Ask it to explain the evidence and propose a remediation.
4. Select a destructive action and show that TrueForge pauses for explicit human approval.
5. Show the audit record and remove the disposable workload.

Never demonstrate destructive actions against a real customer workload.

## Commercial metrics

Track for every pilot:
- Time from clone/install to healthy services
- Time to first useful investigation
- Percentage of test cases completed successfully
- Whether every destructive operation prompted for approval
- Audit event completeness
- Operator confidence and willingness to use it again
- Engineering hours required for onboarding and support
- Third-party API spend per investigation

## Claims policy

Allowed when verified:
- Supports labelled Docker container discovery
- Provides health, logs, restart history, and resource inspection
- Offers restart, memory-limit change, and image rollback tools
- Uses a separate harness to enforce human approval for destructive tools
- Writes local, rotating JSONL audit records

Do not claim:
- Production-certified, enterprise-grade, or independently audited
- Fully autonomous remediation or guaranteed recovery
- Tamper-proof audit trails
- Multi-tenant isolation or role-based access
- 24/7 monitoring, SLA-backed support, or guaranteed uptime

## Exit criteria for the first commercial release

Do not launch a self-serve production plan until the [commercial readiness checklist](COMMERCIAL_READINESS.md) is complete, fresh-machine installs are repeatable, approval behavior is integration-tested, and support ownership is documented.
