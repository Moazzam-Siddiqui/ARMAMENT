# ARMAMENT Assisted Pilot

## Offer

A paid, fixed-scope implementation engagement that helps a small engineering team evaluate approval-gated incident response for Dockerized services.

**Not a production SRE replacement.** The current product is a self-hosted developer preview. The pilot validates fit and workflow on a controlled host; it does not certify the customer's production environment.

## Ideal customer

- A small platform, DevOps, or backend team
- Docker Compose workloads on one dedicated Linux host or Windows machine running Docker Desktop
- A technical owner who can grant and revoke host access
- A willingness to test first with disposable workloads
- A requirement that a human approves every state-changing remediation

## Pilot scope

Included:
1. Discovery call and written environment/scope checklist
2. Installation of ARMAMENT's local services on one agreed host
3. Configuration of the Groq provider and the separately installed TrueForge harness
4. Opt-in configuration for an agreed set of labelled Docker services
5. Disposable-container validation of investigation and approval-gated remediation
6. Operator walkthrough and handover notes
7. Findings report listing tested workflows, known limitations, and recommended next steps

Excluded unless separately contracted:
- Multi-host orchestration or Kubernetes
- Multi-tenant or customer-separated SaaS hosting
- Unattended production remediation
- 24/7 monitoring, incident response, or on-call coverage
- Independent penetration testing or security certification
- Custom integrations, migrations, or bespoke dashboards
- Guarantees of uptime, incident prevention, or remediation success

## Customer responsibilities

- Provide a dedicated, trusted Docker host and an authorized technical contact.
- Install or provide access to the separately licensed TrueForge harness.
- Supply and pay for provider accounts/usage, including Groq and any optional sandbox provider.
- Approve the exact containers that receive the management label.
- Configure host firewall/network access with the implementation engineer.
- Provide a test window and approve disposable test workloads.
- Never provide production secrets or personal data in support logs.

## Acceptance criteria

A pilot is considered technically completed when:
- ARMAMENT services start and pass their local health checks on the agreed host.
- Only containers carrying the agreed management label are visible to ARMAMENT.
- Read-only investigation tools return evidence for the agreed disposable workload.
- Restart, memory-limit change, and rollback are each tested only against disposable workloads.
- The TrueForge harness visibly requests human approval before every tested state-changing action.
- Audit records are written and can be inspected by the authorized operator.
- The customer receives handover notes and a limitations/findings report.

A failed acceptance check is documented as a blocker; it is not waived by a successful installation.

## Commercial structure

Quote each pilot after a short discovery call. The written quote should separately identify:
- One-time implementation and onboarding fee
- Included host, services, and engineering hours
- Pilot duration and acceptance window
- Customer-paid third-party provider costs
- Included post-handover support window, if any
- Change-request rate and out-of-scope work
- Payment milestones, cancellation terms, and tax treatment

Do not promise an SLA, production readiness, or ongoing support unless those terms are explicitly staffed and contracted.

## Before production use

Production deployment requires completion of the applicable [commercial readiness gates](COMMERCIAL_READINESS.md), customer-specific security review, and a separate written scope. The pilot alone is not production approval.
