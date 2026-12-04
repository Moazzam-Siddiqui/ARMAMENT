# Commercial readiness

## Current release classification

ARMAMENT is a self-hosted developer preview. It is not represented as an
enterprise-ready autonomous SRE platform. The Docker socket gives the service
host-level control, and the TrueForge harness remains a separate dependency.

The first paid offer is a **scoped assisted pilot**. A pilot is an implementation
and evaluation engagement, not a claim that the software is certified for
production workloads. See [PILOT_OFFER.md](PILOT_OFFER.md).

## Supported first deployment profile

- One trusted operator/team
- One dedicated Linux host or Windows machine running Docker Desktop
- Dockerized workloads explicitly opted in with the configured management label
- Human approval retained for every destructive action
- Groq model provider; Daytona sandbox optional
- Separately installed TrueForge harness
- No multi-tenant hosting, Kubernetes fleet management, or unattended remediation

## Release gates before charging for production use

### Product and operational gates

- [ ] Fresh-machine installation tested end-to-end on supported Linux and Windows hosts
- [ ] Installation and provisioning work from a clean checkout with documented prerequisites
- [ ] Integration tests against disposable Docker containers run in CI
- [ ] Full model → tool → approval → remediation → verification flow tested with TrueForge
- [ ] Approval workflow tested for restart, memory changes, and rollback; missing approval must fail closed
- [ ] Upgrade, rollback, backup, restore, and uninstall procedures verified
- [ ] Audit events persisted, rotated, access-controlled, exportable, and recoverable
- [ ] Secrets never included in logs, support bundles, or container output
- [ ] Failure modes documented, including failed rollback and Docker daemon unavailability

### Security gates

- [ ] Docker socket access and network exposure reviewed independently
- [ ] Network binding and firewall requirements tested on real supported host setups
- [ ] MCP bearer-token rotation and revocation documented and tested
- [ ] Host-header/DNS-rebinding protections tested; wildcard origins reviewed
- [ ] Threat model and data-flow diagram published
- [ ] Dependency and license review completed, including transitive dependencies
- [ ] Independent security review completed before production claims
- [ ] Customer-specific authorization, retention, and incident-response responsibilities documented

### Commercial gates

- [ ] Decide whether ARMAMENT remains MIT/open source or moves to a dual-license/commercial model; obtain legal review before changing terms
- [ ] Publish exact supported versions, installation prerequisites, and known limitations
- [ ] Publish a support policy with staffed ownership, support hours, escalation path, and response targets
- [ ] Define customer onboarding, offboarding, credential rotation, and data deletion procedures
- [ ] Define a written pilot contract, acceptance criteria, scope boundaries, and change-request process
- [ ] Establish a tested release process, versioned images, checksums/provenance, and rollback path
- [ ] Obtain at least three successful design-partner pilots and record operational evidence before broad launch

## Positioning

Start with paid pilots for small engineering teams running Docker Compose
services on a single host. Sell implementation, configuration, and bounded
support before offering a self-serve subscription. Do not market the preview as
unattended production remediation or enterprise SRE.

## Known operational risks

- Mounting `/var/run/docker.sock` effectively grants root-equivalent control of
  the Docker host. Restrict host access and run on a dedicated trusted machine.
- The current Compose configuration publishes ports 8931/8932 on a configurable
  host interface. Verify the bind address and firewall behavior for the exact
  TrueForge topology; never expose these endpoints directly to the public internet.
- The current dashboard is read-only. It is not a multi-user console and does
  not implement roles or customer separation.
- The audit log is local operational evidence, not tamper-proof centralized
  audit storage.
- TrueForge is a required external dependency and must be installed, configured,
  upgraded, and supported as part of the customer's deployment.
- The current repository uses the MIT license. This permits commercial use and
  redistribution; it is not a proprietary licensing or subscription mechanism.
