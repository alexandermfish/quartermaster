# Quartermaster MVP

Complete QM-001 through QM-010 in order. These IDs replace the earlier 36-ticket plan. The goal is a runnable local Java prototype. An administrator grants ten minutes on one of two restricted devices, sees simulated installation and watches access expire. A generated gRPC client repeats the scenario on fresh data.

Use [QM 0.2](../02-qm.md) for behaviour and the [master](../MASTER.md#how-the-services-connect) for ownership. The MVP uses preconfigured devices, a signed test issuer when Intake is absent and an in-process router simulator. It demonstrates policy decisions and evidence handling. It cannot block traffic.

## Execution order

| Ticket | Result |
| --- | --- |
| [QM-001](QM-001.md) | Start a secure Java 25 service |
| [QM-002](QM-002.md) | Model a bounded grant in plain Java |
| [QM-003](QM-003.md) | Load a two-device PostgreSQL demo |
| [QM-004](QM-004.md) | Reserve a grant and queue its snapshot atomically |
| [QM-005](QM-005.md) | Run an in-process router simulator |
| [QM-006](QM-006.md) | Reconcile reports, revocation and expiry |
| [QM-007](QM-007.md) | Authenticate both callers with Intake fixtures |
| [QM-008](QM-008.md) | Grant and revoke from a small administrator page |
| [QM-009](QM-009.md) | Expose RequestGrant and GetGrant over private gRPC |
| [QM-010](QM-010.md) | Demonstrate the complete ten-minute window |

## Working one ticket at a time

> Implement only QM-001. Read tickets/README.md and the linked spec first. Reuse prior work, add the listed tests, run the focused tests and ./mvnw test, then report results and blockers. Stop after that ticket.

Substitute the next number after each pass. Use plain Java ports so the simulator can later be exchanged for an agent adapter. Maven, JDBC, Flyway, Compose and the manual deadline formula are prototype choices. Preserve authentication, deadline and replay rules when adding features.

## Features to come

- **Router integration** — Validate [HTTPS pairing and outbound WSS](../03-qm-agent.md#proposed-transport-and-open-decisions), settle the transport, agree canonical digests and replay fixtures, implement credential rotation and recovery, then verify real OpenWrt traffic and offline expiry.
- **Administration** — Add network setup, observations, device approval, resource editing, conditional policy updates, router replacement and restore reconciliation.
- **Member requests** — Add ListTargets, ClaimDevice and RequestRestrictionChange with durable review receipts and administrator decisions. All member-requested disables and shared-device changes require review. Pending changes never alter enforcement.
- **Release readiness** — Agree the complete Protobuf contract with Viceroy, publish administrator OpenAPI, exercise live Intake, verify proxy isolation, rehearse upgrades and document operational monitoring.
