# qm-agent · OpenWrt enforcement

**Implementation handoff 3 of 4 · Agent draft 0.2 · Master draft 0.2**

[Service specification](#service-specification) · [Integration contracts](#integration-contracts) · [Full master specification](#full-master-specification)

**Scope** — Implement Quartermaster Agent (qm-agent) only. Use the other services’ contracts to build test doubles wherever a dependency is unavailable. The master covers the entire suite. Its later milestones are context for this project.

**First demonstration** — Replay the included snapshot against a local test adapter. On supported OpenWrt hardware, prove that an exception expires while the agent and server are disconnected.

**Handoff** — Return verified installation evidence to QM. Document the tested router and firmware, traffic checks, timing, unsupported paths and recovery procedure. Distinguish simulated results from hardware results.

## Service specification

A small Rust daemon runs on the home router. It maintains persistent restrictions, installs temporary exemptions, reports what it verified and lets exemptions lapse locally. It understands neither user accounts nor the price paid for access.

## How the agent fits into QM

QM owns policy. Its administrator console uses REST. Viceroy calls QM over private gRPC. Both paths produce the same snapshots. The agent connects only to QM and needs no Intake token, Viceroy client or knowledge of how a grant originated. QM can run without Viceroy.

### Proposed transport and open decisions

The [master](MASTER.md#contract-map) and [QM handoff](02-qm.md#router-pairing-and-trust) describe the leading proposal. Pair once over HTTPS, then let the router open a secure WebSocket (WSS) to QM. This supports server-pushed policy and return reports on one outbound connection without opening an inbound router port. **Transport selection is provisional.** The routes and frame rules below describe the candidate design for evaluation.

The [Java MVP](tickets/README.md) uses a pre-bound in-process simulator. Keep policy application, local expiry and evidence replay independent of sockets. The simulator demonstrates the exchange semantics only. It does not validate pairing, network delivery or real enforcement.

Before committing to WSS, exercise a real router behind the intended proxy. Measure idle disconnects, reconnect cost, memory use and time to first verified installation against applyBy. Drop a receipt, reconnect with an equal revision and repeat with a newer withdrawal. Compare outbound HTTPS long polling if persistent connections prove unreliable. Record the choice, authentication, size limits, retry timing and agreed fixtures in both handoffs and the master.

Any transport must authenticate the binding, deliver complete versioned snapshots, preserve deadlines, acknowledge durable reports and tolerate duplicate or reordered delivery. Losing contact must never extend access.

## Supported installation

Start with one OpenWrt router using firewall4, nftables and a DNS resolver capable of maintaining destination sets. Use the Netgear R7800 as the first hardware candidate. Verify the actual firmware, target architecture, resolver features, free storage, memory and flow-offload configuration before declaring support. Ship a matching package, service definition, configuration template and uninstall procedure.

The operator enters the HTTPS server origin and a short-lived pairing code from QM. The package checks capabilities and previews the managed changes. It installs only its own configuration and starts at boot. The operator needs no inbound port, custom firewall script, phone app or browser extension.

### OpenWrt dependencies for DNS-based enforcement

The trial used OpenWrt 25.12.5 (r33051-f5dae5ece4). Treat this as a reference configuration. Hardware support and per-device enforcement still need live verification.

- **Firewall** — Require `firewall4` (fw4) and the `nft` command with IPv4 and IPv6 set support. Check flow offloading before testing existing connections.
- **Resolver** — Require dnsmasq compiled with `nftset`. Stock `dnsmasq` 2.93-r1 reported `no-nftset`. After the switch to `dnsmasq-full`, the router reported `nftset` and resolved both A and AAAA records.
- **Package resolution** — On this feed, `apk add --simulate dnsmasq-full` proposed replacing stock dnsmasq with `dnsmasq-full` 2.93-r5 and installing `kmod-nf-conntrack-netlink`, `libnfnetlink0`, `libnetfilter-conntrack3`, `libgmp10` and `libnettle8`. Let apk resolve these dependencies against the router's matching firmware feeds. Back up `/etc/config/dhcp` before replacing the resolver. DNS and DHCP may briefly pause.
- **Optional** — `tcpdump-mini` aids diagnostics. Only the separate captive portal experiment needs `opennds` (10.3.1-r3 in the trial feed) and its dependency `libmicrohttpd-no-ssl`.

Run these read-only checks on the router. The last command must match the standalone build flag.

```sh
ubus call system board
apk info -v firewall4 dnsmasq-full
nft --version
dnsmasq --version | grep -E '(^|[[:space:]])nftset([[:space:]]|$)'
```

Before reporting enforcement, verify that queries populate both address sets, the selected device increments the reject counters and a second device retains access. Test encrypted DNS and shared destination IPs separately to identify missed blocks and collateral blocking.

### Dynamic DNS sets and MAC enforcement

The agent owns the firewall scripts. Use fixed local templates and validated data only. QM sends opaque device references and resource definitions. Resolve each reference to one approved source MAC on the enrolled LAN. Reject ambiguous or changed bindings and require confirmation. Never infer a person from a MAC. Check that the forwarding path actually exposes the client MAC.

Create managed IPv4 and IPv6 destination sets per resource before configuring dnsmasq-full nftset mappings. DNS answers update those sets dynamically. Match the enrolled LAN, source MAC and destination set in the managed firewall rules. Reconcile changed answers and stale members. Recreate and repopulate sets after reload before declaring coverage. Preserve unrelated rules and router management. Never run script text supplied by QM.

Treat [daily free intervals](02-qm.md#daily-free-access) separately from grants. With trusted time, enable only the matching MAC and resource for the remaining interval using a non-refreshing kernel timeout. A reconnect cannot restart the interval. Remove omitted windows and refuse unknown schedule semantics. Report applied policy revision separately from grant installation.

### Pairing and trust

1. During pairing the agent generates a random device credential locally and persists it with restricted permissions. Send its digest, a stable pairing request UUID, the one-use code and capabilities to POST /qm/agent/v1/pair over authenticated TLS. QM binds one network and returns agentId and networkId. Store a verifier on QM. On future connections verify the presented credential against that verifier.
2. An identical pairing retry with the same request ID and verifier can recover the same public IDs after a lost response. Reject changed requests and expired codes. Display the newly paired router in QM. Rotate by explicit re-pairing and revoke the previous binding.
3. Open an outbound WSS connection to /qm/agent/v1/connect using the credential in the authorisation header. Verify the configured server certificate. Keep credentials out of URLs, diagnostics and reports. On rejection stop new grants and signal that re-pairing is needed.

Keep the network client separate from a small local firewall adapter. Allow only validated policy data, bounded lists and known actions. Never accept shell commands, arbitrary nftables text or server-supplied paths. Protect router management access, the server connection and unrelated networks from managed rules.

## Wire contract · qm.v1

Every frame carries version, type, messageId, agentId and networkId. Bind IDs to the authenticated connection. Use UUIDs for message and entity IDs and UTC timestamps for deadlines. Reject incompatible versions, unknown rule semantics and oversized frames without discarding the last good baseline.

| Direction | Frame | Required data and behaviour |
| --- | --- | --- |
| Agent → QM | hello | Boot ID, software version, capabilities, last revision, policy digest, clock health. Reconnect with capped exponential backoff and jitter. |
| Agent → QM | observations | Network-scoped device references and last-seen hints. Suppress unrelated browsing data. Allow QM to request a local resolution check for a configured resource. |
| QM → agent | resolve | Resource ID and current revision. Only inspect domains in the installed policy. Return a resolution report with address families, answers and observation time. |
| QM → agent | snapshot | Increasing revision, baseline restrictions and complete set of exemptions. Replace managed state only after validation. |
| Agent → QM | report | Durable message ID, revision, outcome, per-grant evidence, coverage and safe errors. Retry the same report until acknowledged. |
| QM → agent | receipt | Original report message ID. The server has persisted the evidence. |
| Agent → QM | heartbeat | Every 10 seconds, send current revision, digest, clock health, coverage and drift indicators. |

Example snapshot body. The device reference is an opaque handle issued during discovery. The binding stays local to this network. The reserved example domain stands for a controlled test destination.

```json
{
  "revision": 42,
  "restrictions": [{
    "deviceRef": "lan-7",
    "resourceId": "50000000-0000-4000-8000-000000000005",
    "domains": [{"name": "focus.example", "match": "SUFFIX"}]
  }],
  "exemptions": [{
    "grantId": "60000000-0000-4000-8000-000000000006",
    "deviceRef": "lan-7",
    "resourceId": "50000000-0000-4000-8000-000000000005",
    "applyBy": "2026-12-16T12:00:15Z",
    "expiresAt": "2026-12-16T12:10:01Z"
  }]
}
```

Example report body after rule readback.

```json
{
  "revision": 42,
  "outcome": "APPLIED",
  "coverage": "SUPPORTED",
  "grants": [{
    "grantId": "60000000-0000-4000-8000-000000000006",
    "result": "INSTALLED",
    "installedAt": "2026-12-16T12:00:02Z",
    "expiresAt": "2026-12-16T12:10:01Z"
  }]
}
```

Persist a bounded queue of grant evidence across restarts. Reserve space before accepting a new grant. If full, decline new grants and continue expiry. Other report outcomes include REJECTED and DEGRADED. Use specific reasons such as CLOCK_UNTRUSTED, DEVICE_AMBIGUOUS, COVERAGE_INCOMPLETE and APPLY_FAILED. Report installation only after checking both the binding and the live rule.

## Enforcement algorithm

1. **Maintain a baseline.** Resolve the approved device handle to current local source identifiers. Match the exact enrolled network and device. Feed destination sets from local DNS answers for the configured names. Match suffixes at label boundaries. Keep IPv4 and IPv6 separate, refresh changed answers and retire stale entries. Define and test stale-address handling on each supported resolver. A server-supplied IP list alone cannot represent local DNS results.
2. **Validate the snapshot.** Reject older revisions. For an equal revision require the same canonical digest and inspect live state for drift. Compute the digest over the snapshot body in RFC 8785 canonical JSON using the same SHA-256 fixture on both sides. A newer revision may skip predecessors. Remove omitted exemptions. Never install an exemption without a matching restriction, unambiguous binding and supported coverage.
3. **Set a fixed deadline.** Reject a first installation at or after applyBy or expiresAt. Require trusted time. Compute the remaining lifetime from expiresAt minus current UTC, rounded down conservatively. Bound it by the previous monotonic deadline for the same grant. Use a non-refreshing timed nftables element. Packets, duplicate messages and reconnects cannot add time.
4. **Apply and verify.** Stage a consistent managed ruleset and use an atomic firewall update where supported. An exemption skips only its matching managed restriction. Preserve other denies and normal firewall policy. Inspect the installed entries and remaining timeout. Persist evidence and report the result. A failed update keeps the previous working baseline or restores it and raises an error.
5. **Reconcile.** After a firewall reload or reboot, restore the saved baseline first. Do not restore an allowance from disk alone. Require a fresh authenticated snapshot, trusted clock and matching prior installation evidence to resume an already-started grant after applyBy. Use only its remaining time. With no trustworthy evidence, leave it closed.

A daemon crash must leave kernel-enforced timeouts intact. A router reboot loses volatile state, so test boot ordering and DNS set repopulation explicitly. A rollback in wall time must never lengthen an existing grant. On clock uncertainty decline new exemptions and remove uncertain allowances. A disconnected router cannot receive an early revocation. Show that limitation in QM.

## Coverage and acceptance

Test a domain the project controls before attempting Instagram. Domain-to-address mapping can overblock shared hosting and miss cached answers, encrypted DNS, VPN traffic or another access path. A whole domain cannot distinguish Shorts from the rest of YouTube. Display verified scope and known gaps. Refuse to claim full coverage for unsupported address families, unresolved device identity or an incompatible firewall path.

| Test on real hardware | Pass condition |
| --- | --- |
| Block two enrolled devices, then open one for 60 seconds | Only the intended device reaches the controlled target. An unrelated domain remains available. |
| Disconnect WSS and kill the daemon during the window | The timed exception lapses at the original deadline. New requests and an existing long-lived transfer are tested separately. |
| Repeat with IPv4, IPv6, TCP, QUIC and flow offload | Record actual results. If an established or accelerated flow bypasses expiry, fix the managed path or mark that configuration unsupported. |
| Deliver a duplicate, a stale revision and an altered same-revision snapshot | No extra time, regression or conflicting policy accepted. |
| Reboot with no server and then restore connectivity | Baseline returns. No stale allowance opens. Queued reports retain their IDs. |
| Change DNS answer, DHCP address and device identity | A changed address is reconciled. An ambiguous device never inherits another device's exemption. |
| Reject an invalid update and uninstall | Management access survives. Uninstall removes only managed configuration and restores prior resolver settings. |

Publish the tested firmware and package versions, memory footprint, reboot behaviour, timing measurements and known gaps. Use the [nftables timeout reference](https://wiki.nftables.org/wiki-nftables/index.php/Element_timeouts) and [OpenWrt DNS package options](https://git.openwrt.org/openwrt/openwrt/tree/?path=package%2Fnetwork%2Fservices%2Fdnsmasq%2FMakefile) when validating the target build.

---

## Integration contracts

## QM grant lifecycle

1. Authenticate the caller and check the required authority. Resolve the stable reference before evaluating a replay against today's clock. Conflicting reuse returns HTTP 409 on administrator REST or ALREADY_EXISTS on gRPC. For a new request require an approved link and binding, active restriction, supported coverage, recent healthy heartbeat and positive duration within the policy cap. Limit applyBy to the next 15 seconds and require it to precede expiry.
2. Lock the restriction and check for overlapping unexpired windows for this network, device and resource, including other subjects on shared devices. Reject overlap with HTTP 409 on REST or FAILED_PRECONDITION on gRPC. An UNCONFIRMED grant may already be installed on a disconnected router. Keep its target reserved through the original expiry unless the router confirms removal. Calculate expiresAt once from acceptedAt plus durationSeconds. Persist PENDING, the next network revision and outgoing work in one transaction. Serialise revision changes per network.
3. Send the latest full policy snapshot through the authenticated agent connection. Repeated publication is safe. Use one snapshot per network revision and a digest to detect conflicting content. Dropped intermediate revisions are harmless because snapshots replace the full managed state.
4. Mark ACTIVE only after a valid per-grant readback report from the bound agent for a delivered revision that included that grant and exact deadline. A delayed report for a withdrawn revision cannot restore ACTIVE state. The first installation must precede applyBy. Keep earliest valid evidence. A delayed report may establish historical installation but cannot revive an expired or revoked window or overwrite newer observations.
5. At applyBy without confirmation mark UNCONFIRMED and withdraw the pending exemption in a new revision. Continue accepting evidence of a timely installation for reconciliation. A connected agent removes withdrawn rules. An offline agent may retain an already installed rule only until expiresAt. A positive rejection with no installation records FAILED.
6. End a grant on expiry or explicit revocation. Removing a link, changing its target or replacing a router also revokes affected grants and publishes a fresh snapshot. Compute effective expiry on reads even if the scheduler is down. Keep historical installation separate from current status. Show revocation as pending on an offline router until confirmed or expired.

Persist reports before acknowledging receipt. Reject unknown grant IDs, wrong deadlines and unissued revisions. Old revisions never lower the observed revision. Agents heartbeat every 10 seconds by default. After 30 seconds without a valid heartbeat or report mark the router offline and refuse new grants. A heartbeat alone cannot confirm installation. After reconnect send the latest snapshot, even if QM and the agent advertise the same revision, to repair local drift.

## Shared evidence test

Apply revision 42 from the example. Simulate a lost receipt and resend the original report with its original message ID. QM should persist one installation. Then deliver a higher revision without the exemption and replay revision 42. The exemption must remain absent. A fresh connection must never turn the original ten minutes into ten more minutes.

---

## Full master specification

# Viceroy · Master project specification

**Draft 0.2 · 16 December 2026 · Implementation order starts with Intake**

A person decides which distractions to restrict on their home network. A buddy can give them time. When they choose to spend it, Viceroy asks Quartermaster to open a particular resource on a particular device. The router closes access on time even if the server goes offline. The person needs only a browser.

The first complete demonstration is a ten-minute purchase. The first engineering milestone is much smaller. Sign in once and prove that two independent applications recognise the same person.

## The four projects

| Project | Question it answers | Authoritative records | Runtime |
| --- | --- | --- | --- |
| Intake | Who signed in, and which client is calling? | Users, credentials, sessions, registered clients, consent | Java 25, Spring Boot |
| Quartermaster · qm | Which device may reach which resource, and until when? | Networks, device links, resource definitions, restrictions, grants, desired state and reported results | Java 25, Spring Boot |
| Quartermaster Agent · qm-agent | What is actually installed on this router? | Local observations, last good baseline, applied revision and unacknowledged evidence | Rust, OpenWrt |
| Viceroy | What have I earned, and what can I spend? | Buddy relationships, pricing, ledger, holds, purchases and the user interface | Java 25, Spring Boot |

The internal codename for the whole ecosystem is `frick`, short for *friction*. Bureau is the overall project space. Viceroy is the time bank. Intake provides identity on the shared origin. Each application owns its own path and can run without a Bureau service.

Each project can have its own repository, build, tests, migrations and release. Keep the distribution manifest with Viceroy initially. The manifest pins compatible versions and contains no business logic. Each implementation handoff embeds the full master specification. The master sets boundaries, and the service that provides an interface owns its exact contract.

## How the services connect

The full suite offers the Viceroy web application and its REST-only public API. Viceroy is a gRPC client of Quartermaster. It exposes no gRPC listener. Quartermaster also works independently with Intake and qm-agent. Its own lightweight UI uses an administrator REST API. A household can run that configuration with no time bank or wallet.

QM accepts administrator and service requests through separate adapters into shared application use cases. QM decides policy and maintains desired state. The agent executes that policy on the router, verifies the installed state and enforces expiry locally. A human QM administrator approves changes to managed devices. A Viceroy user can request a restriction change but cannot directly remove a restriction to avoid payment.

## Product decisions and working assumptions

Keep the self-hosted server bundle, outbound router connection, persistent restrictions, local expiry, browser-only experience and buddy-first time bank. Keep Kafka out of the first installation. The [existing product philosophy](https://github.com/alexandermfish/viceroy/blob/HEAD/docs/PHILOSOPHY.md) and [roadmap](https://github.com/alexandermfish/viceroy/blob/HEAD/docs/ROADMAP.md) carry forward. QM now owns the enforceable access grant. Viceroy retains the purchase record and the grant reference. The following choices are proposed defaults for the first release and can change independently.

| Choice | Reason and consequence |
| --- | --- |
| One installation, one trusted issuer, one active router per network | Installation stays small. A household can still have several users and devices. |
| One explicit device per purchase | The buyer sees what will open. A shared TV opens for everyone using that TV. |
| Whole minutes in the UI, integer seconds in the ledger and grants | Ten minutes costs 600 credits measured in seconds at the initial 1:1 price. Templar can remain a display name. |
| Fixed elapsed window from QM acceptance | No traffic surveillance or pause detection. A small setup delay consumes part of the window. Show the exact end time before claiming success. |
| Full charge on timely verified installation, full release if unconfirmed by the resolution deadline | A lost receipt can yield some free access. The user never pays for an unconfirmed installation. Record this exposure. |
| Voluntary household controls | Router enforcement covers the configured path and destinations only. It cannot identify attention, isolate a URL path such as Shorts, or control mobile data. |

## One purchase, end to end

A buddy allocates 15 minutes. The buyer selects a restricted test site on their phone and buys 10 minutes. The laptop stays restricted. The timestamps below are UTC.

| Time | Event | What the user sees |
| --- | --- | --- |
| 12:00:00 | Viceroy commits a 600-second hold and a durable request for QM. | 5 min available, 10 min pending |
| 12:00:01 | QM accepts once, fixes expiry at 12:10:01 and sends revision 42. | Waiting for router |
| 12:00:02 | The agent applies the exemption, reads it back and acknowledges the grant. | QM records installation evidence |
| 12:00:03 | Viceroy reads that evidence and captures the hold once. | 5 min available, open until 12:10:01 |
| 12:03:00 | The server connection drops. | Last confirmation time and offline status when known |
| 12:10:01 | The router's timed exemption ends without a server message. | The deadline has passed. Live router status may still be unknown. |
| Reconnect | QM reconciles the full snapshot and latest report. | Expired, one debit, no new window |

A request accepted by QM is an instruction. A router receipt confirms a local rule. Only a traffic test proves that a particular destination was reachable or blocked. Keep these three facts separate in APIs and UI.

## Build order and exit criteria

| Stage | Deliverable | Required demonstration before advancing |
| --- | --- | --- |
| 1 · Intake | One issuer, bootstrap, login, stable subject, client credentials and validation fixtures | Two tiny consumers agree on identity. A token for one API fails at the other. Disable and restart tests pass. Stop identity work here. |
| 2 · QM | Real authentication, network, device, one blocked resource, administrator REST grant, private gRPC grant and a simulated agent | Duplicate submissions create one window. An old report cannot mark a newer policy applied. No wallet exists yet. |
| 3 · qm-agent | Replace the simulator with one supported OpenWrt router | Show a blocked test domain, timed exemption, unaffected second device and offline expiry on live traffic. Record limitations. |
| 4 · Viceroy | Web UI, buddy allocation, statement, hold, purchase and recovery | Run the example above and repeat with lost replies, duplicate requests and a restarted service. |
| 5 · Distribution | Versioned server package plus matching router package | A second person completes a fresh install, pairs the router and repeats the example without editing firewall rules. |
| 6 · Events | Optional Kafka profile and a rebuildable activity history | Replaying duplicate and reordered events changes neither ledger balances nor access. The default install still works. |

**Why start with Intake?** Both applications need a durable person ID, login, token verification and a machine identity. Implementing them once avoids migrating local users and replacing two temporary login systems. Cut the work off at the stage 1 tests. A short router feasibility test with a controlled domain can run alongside this stage. It needs no user database or purchase flow.

## Contract map

| Caller → provider | Interface | Failure rule |
| --- | --- | --- |
| Browser via Viceroy or QM admin → Intake | OIDC authorisation code with PKCE under /auth | No new login if unavailable. Display the problem without creating local accounts. |
| Viceroy frontend and external clients → Viceroy | Public HTTPS REST with JSON under /viceroy/api/v1 | A durable purchase returns 202. Read it again by purchase ID. |
| QM admin UI → QM | REST under /qm/admin/api/v1 with OIDC session and per-network authority | Restrict manual grants and policy approval to administrators. |
| Viceroy backend → Intake | OAuth 2.0 client credentials over HTTPS for the private QM API | Renew service credentials as required. Both servers validate JWTs using cached public keys. |
| Viceroy backend → QM | Private unary gRPC via qm.access.v1.AccessService for targets, claims, restriction requests, grants and lookups | Use the saved purchase ID across restarts. A timed-out write has an unknown outcome. |
| qm-agent → QM | One-time pairing over HTTPS, outbound WSS, protocol qm.v1 | Reconnect with backoff and request current state. No inbound router port. |
| Viceroy → QM, later QM events → Viceroy | Viceroy polls QM for evidence initially. Later events can wake the same reconciler. | Deadlines and accounting never depend on broker delivery. |

### Shared conventions

- Use opaque UUIDs for entity IDs. The identity key is the configured issuer and immutable user subject. A single-issuer installation can persist the UUID alone if it pins the issuer. Never join by email, username, MAC or IP.
- Use RFC 3339 UTC timestamps with a Z suffix. A window includes its start and excludes its end. Durations are positive integer seconds. Servers use a clock abstraction for deterministic tests.
- JSON uses camelCase. Unknown additive fields are tolerated. Unknown protocol versions or policy operations fail explicitly. Document breaking changes behind a new API or wire version.
- For REST application POST retries, require an Idempotency-Key scoped to caller, operation and acting user. Store the normalised request fingerprint and result atomically. Return the original resource on identical replay and 409 on conflicting reuse. Retain permanent domain uniqueness for purchases, grants and ledger effects. OAuth and pairing use their own one-use semantics.
- REST failures include code, requestId and retryable. Use 400 for malformed input, 401 for invalid credentials, 403 for insufficient authority, 404 for missing or hidden objects, 409 for state conflicts and 503 for temporary dependency failure. Carry a correlation ID through logs. Exclude secrets and browsing histories.
- gRPC uses explicit deadlines, method scopes and stable request references. A successful RPC may carry a pending grant. Require installation evidence for settlement.
- Each service commits only to its own database. Persist outgoing work with the state change. A retrying worker can repeat delivery after a crash. A receiving service deduplicates before changing state. No shared table, cross-database foreign key or distributed transaction.

## Install and operate

The full distribution should offer a server archive with a Compose manifest, setup command, configuration template, migrations, compatibility matrix and upgrade notes. The administrator supplies one HTTPS origin and persistent storage. Setup generates separate secrets and database roles, registers clients, pins the issuer and creates a one-time bootstrap path. Run Intake, QM, Viceroy, a reverse proxy and a single PostgreSQL instance with three private databases. Keep the broker optional.

| Public route | Destination |
| --- | --- |
| / | Reserved for the Bureau project space |
| /viceroy/ | Viceroy pages and assets under this prefix |
| /viceroy/api/v1/* | Viceroy public REST API |
| /auth/* | Intake login, discovery and protocol endpoints |
| /qm/admin/* | QM administrator UI and authenticated REST API |
| /qm/agent/v1/* | QM pairing and WebSocket routes |

Keep the QM gRPC listener and all database ports internal. Viceroy routes member requests to QM. The QM UI talks directly to its own REST API. QM remains authoritative for the policy. Give each browser application separate session cookies and CSRF protection. The agent package installs separately on compatible OpenWrt hardware. Enter the server origin and pairing code, approve the network, claim a discovered device and run the test restriction. No extension, phone app, manual firewall edit or port forwarding on the home router.

Expose liveness and dependency readiness separately. Monitor agent heartbeat age, desired/applied revision gap, pending holds by age, unconfirmed grants and failed deliveries. Include the purchase, grant, revision and agent IDs in diagnostic views. Back up the databases, issuer key material and deployment configuration together. After a restore, pause purchases, reconcile outstanding holds and router revisions, then resume. Never replay an expired exemption or silently reset an agent's revision counter.

The standalone QM deployment omits Viceroy, its database and service credentials. It retains Intake, QM, their databases, the reverse proxy and a separately paired agent. Its readiness checks have no dependency on Viceroy.

## Event learning track

Once the purchase workflow passes its end-to-end tests, publish grant lifecycle events from QM and purchase outcomes from Viceroy using transactional outboxes. Start with a read-only history projection in Viceroy. Key by aggregate ID. Include eventId, type, schemaVersion, aggregateId, aggregateVersion, occurredAt, correlationId and payload. Consumers persist processed IDs with projection writes, ignore stale versions and reload authoritative state on a gap. Test broker downtime, redelivery after a crash and a clean projection rebuild. The broker remains outside login, debit decisions and router timers.

## Release evidence

Keep an automated clean-install test, the five failure traces in the Viceroy spec, a real-router test report and an upgrade/rollback rehearsal with each release. The release is incomplete if an offline router can extend a window, an unrelated device opens, a duplicate request costs twice, or a user needs client software. Document any gaps in domain coverage beside the resource the user selects.
