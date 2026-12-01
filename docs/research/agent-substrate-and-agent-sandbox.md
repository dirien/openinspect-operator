# Agent Substrate and agent-sandbox as sandbox providers: feasibility report

Brief: GitHub issue #7, "Investigate Agent Substrate and agent-sandbox as
sandbox providers". This is a report only. It does not implement a provider,
does not propose patching upstream (EPIC1 D2), and does not propose an
operator-owned sandbox API (EPIC1 D1). Procedure and vocabulary follow
[ADDING_SANDBOX_PROVIDER.md](../ADDING_SANDBOX_PROVIDER.md) and
[EPIC1.md](../EPIC1.md).

## Summary

| Project | Recorded revision | Verdict | Main reason |
|---|---|---|---|
| Agent Substrate | `v1.0.1` (`20778a6dbb01f13024642851bb592bf67c9fec05`) | **Blocked on upstream** | Not a `SandboxBackendName` at the pin. Its actor lifecycle (create, suspend, resume, delete, memory snapshots) maps well onto upstream's persistent-resume path. Gaps that upstream's adapter design has to close: actors carry no labels, per-session env, public tunnel URLs, egress for the bridge WebSocket, and a gRPC API that is not exposed outside the cluster by default. |
| Kubernetes agent-sandbox | `v1.0.12` (`4863a629bd6ea0c53a70c1712c46058f4b46f81b`) | **Blocked on upstream** (structural risk: becomes *not a fit* if the kube-apiserver may not be exposed to the Worker) | Not a `SandboxBackendName` at the pin. Its only lifecycle API is the kube-apiserver (CRDs). The Cloudflare Worker would need a public kube-apiserver endpoint and cluster credentials. Snapshots are GKE-only. Stop and resume (`operatingMode`) and labels are native. |

Neither project is *supported now*. Both need runtime support in
`ColeMurray/background-agents` first, and then a pin bump in this repository
(EPIC1 D3). The Worker-to-cluster reachability question is left open for the
owner. See [Open item](#open-item-worker-to-cluster-reachability).

## Scope and method

- Upstream contract: read at the pinned revision
  `ce2be05f5310a8f7b9c1bc328a176534ced63d75`
  (`third_party/background-agents/UPSTREAM_COMMIT`).
- External projects: the latest release tag of each on 2026-12-01, read at
  that tag's commit. Every external link below is pinned to that commit SHA.
- Operator side: the procedure in
  [ADDING_SANDBOX_PROVIDER.md](../ADDING_SANDBOX_PROVIDER.md), the operator
  contract in `internal/sandbox/provider/provider.go`, and the finalization
  reference implementation in `internal/controller/daytonasweep.go`,
  `internal/sandbox/provider/daytona/daytona.go` and
  `cleanupDaytonaProvider` in `internal/controller/openinspect_controller.go`.
- No prototype was deployed (out of scope). Statements marked **(verify)**
  are assumptions that a prototype or the upstream adapter author must
  confirm.

## Recorded revisions

| Project | Repository | Tag | Commit | Published | License |
|---|---|---|---|---|---|
| Agent Substrate | `agent-substrate/substrate` | `v1.0.1` | [`20778a6dbb01f13024642851bb592bf67c9fec05`](https://github.com/agent-substrate/substrate/tree/20778a6dbb01f13024642851bb592bf67c9fec05) | 2026-11-20 | Apache-2.0 |
| agent-sandbox | `kubernetes-sigs/agent-sandbox` | `v1.0.12` | [`4863a629bd6ea0c53a70c1712c46058f4b46f81b`](https://github.com/kubernetes-sigs/agent-sandbox/tree/4863a629bd6ea0c53a70c1712c46058f4b46f81b) | 2026-11-20 | Apache-2.0 |
| Open-Inspect (upstream) | `ColeMurray/background-agents` | n/a (pin) | `ce2be05f5310a8f7b9c1bc328a176534ced63d75` | n/a | n/a |

## 1. Upstream provider contract

### 1.1 Gate

- `third_party/background-agents/packages/control-plane/src/sandbox/provider-name.ts:5`
  defines `type SandboxBackendName = "modal" | "daytona" | "vercel" | "opencomputer" | "e2b"`.
  `resolveSandboxBackendName` throws `Unsupported SANDBOX_PROVIDER` for any
  other value (`provider-name.ts:35`).
- `third_party/background-agents/packages/control-plane/src/sandbox/provider-factory.ts:157-173`
  switches over exactly those five names to build a provider from Worker env.
- `third_party/background-agents/packages/control-plane/src/image-builds/provider-policy.ts:24-41`
  allows repository and environment image builds only for `modal`, `vercel`
  and `opencomputer`.

A new backend therefore needs (a) a new `SandboxBackendName` member, (b) a
factory branch with its Worker env contract, and (c) an adapter that
implements `SandboxProvider`. All three live upstream.

### 1.2 Operations upstream needs from a backend

The interface is `SandboxProvider` in
`third_party/background-agents/packages/control-plane/src/sandbox/provider.ts:393-444`.
Optional methods are gated by `SandboxProviderCapabilities` (`provider.ts:19-28`)
and by the lifecycle manager
(`third_party/background-agents/packages/control-plane/src/sandbox/lifecycle/manager.ts:367`,
`:389`, `:396`, `:1035-1042`).

| # | Operation | Signature (at the pin) | Expected semantics |
|---|---|---|---|
| U1 | Create | `createSandbox(config: CreateSandboxConfig): Promise<CreateSandboxResult>` (`provider.ts:48-126`) | Boot a sandbox from the base artifact (or `prebuiltImageId`). Deliver the per-session environment: `SANDBOX_ID`, `CONTROL_PLANE_URL`, `SANDBOX_AUTH_TOKEN`, `SESSION_CONFIG`, user secrets, SCM identity. See `buildSandboxEnvVars`, `third_party/background-agents/packages/control-plane/src/sandbox/sandbox-env.ts:184-226`. Attach ownership labels. Return `providerObjectId`, status, and optional `codeServerUrl`/`codeServerPassword`/`ttydUrl`/`tunnelUrls`. Throw `SandboxProviderError` classified `transient` or `permanent` (`provider.ts:306-365`). |
| U2 | Restore | `restoreFromSnapshot?(config: RestoreConfig): Promise<RestoreResult>` (`provider.ts:131-190`). Gate: `supportsRestore` | Boot a new sandbox from a snapshot image ID with a fresh session environment. Only Modal implements it (`providers/modal-provider.ts:136`). |
| U3 | Snapshot | `takeSnapshot?(config: SnapshotConfig): Promise<SnapshotResult>` (`provider.ts:195-216`). Gate: `supportsSnapshots` | Filesystem snapshot of a running sandbox by `providerObjectId`. Returns an image ID for U2. Only Modal (`providers/modal-provider.ts:194`). |
| U4 | Resume | `resumeSandbox?(config: ResumeConfig): Promise<ResumeResult>` (`provider.ts:221-256`). Gate: `supportsPersistentResume` | Bring a stopped sandbox back in place. `success:false, shouldSpawnFresh:true` when it no longer exists or is not resumable. Re-issue tunnel URLs. Used by Daytona and E2B. |
| U5 | Stop | `stopSandbox?(config: StopConfig): Promise<StopResult>` (`provider.ts:261-280`). Gate: `supportsExplicitStop` | Idempotent stop by `providerObjectId` with a `reason`. Already-gone counts as success. E2B kills instead of pausing for terminal reasons such as `connecting_timeout` (`providers/e2b-provider.ts:233-257`). |
| U6 | Port resolution | `resolveServicePorts(settings)` and `resolveTunnelPorts(ports)` (`third_party/background-agents/packages/control-plane/src/sandbox/providers/port-resolution.ts:16-37`) | Not a provider method. Shared defaulting for the code-server and terminal ports, and validation of user tunnel ports capped at `MAX_TUNNEL_PORTS`. Each adapter must turn every resolved port into a URL the user's browser can open: Daytona through signed preview URLs (`daytona-rest-client.ts:152`), E2B through `<port>-<id>.<domain>` hostnames (`e2b-rest-client.ts:218`). |

Operations adapters perform internally (not interface methods, but every
existing adapter needs them):

| # | Internal operation | Evidence | Note |
|---|---|---|---|
| I1 | Get sandbox state by ID, with a distinct not-found | `daytona-rest-client.ts:136`, `e2b-provider.ts:159-173` | Drives U4's `shouldSpawnFresh` decision. |
| I2 | Start or recover a stopped or errored sandbox | `daytona-rest-client.ts:140`, `:148` | The U4 implementation. |
| I3 | Kill on failed create | `e2b-provider.ts:124-136` | Avoids leaking a sandbox that never got its environment. |
| I4 | Post-create environment delivery | `e2b-provider.ts:105-123`, `e2b-rest-client.ts:135-192` | Needed when the backend cannot set per-sandbox env at create (E2B writes an env file through its in-sandbox agent). |
| I5 | Labels or metadata at create | `daytona-provider.ts:209-218`, `e2b-provider.ts:259-270` | `openinspect_framework=open-inspect`, `openinspect_session_id`, `openinspect_expected_sandbox_id`, optional `openinspect_repo`. The operator's D8 ownership depends on them. |
| I6 | Exec | `opencomputer-rest-client.ts:367` (`startRuntime`) | **Not** part of `SandboxProvider`. Only OpenComputer uses exec, internally, to start the runtime. A backend whose image starts the runtime from its entrypoint does not need exec. |

Runtime callback path: the sandbox runtime dials the control plane. The
bridge converts `CONTROL_PLANE_URL` to `wss://` and holds a WebSocket to the
session Durable Object
(`third_party/background-agents/packages/sandbox-runtime/src/sandbox_runtime/bridge.py:265`).
Git credentials are brokered per request through the control plane
(`sandbox-env.ts:216-225`). The sandbox therefore needs outbound HTTPS **and
WebSocket** egress to the Worker hostname.

### 1.3 Reachability requirements from the contract

1. Worker to provider API: the control plane is a Cloudflare Worker, and
   every U1–U5 call is a `fetch()` over public HTTPS. ClusterIP Services and
   a private kube-apiserver are unreachable.
2. Sandbox to Worker: outbound HTTPS plus a long-lived `wss://` connection.
3. Browser to sandbox: `codeServerUrl`, `ttydUrl` and `tunnelUrls` are
   handed to users, so they must resolve and authenticate from a browser.
   The browser cannot add custom request headers to them.

## 2. Agent Substrate (`v1.0.1`)

Base URL for citations:
`https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/`
(abbreviated `S/` below).

### 2.1 Primitives

- **Actors and workers.** Substrate maps many *actors* (stateful workloads)
  onto a smaller pool of warm *worker* pods, and suspends idle actors out of
  memory ([S/docs/concepts/architecture.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/concepts/architecture.md)).
  Actor and Worker records live in Substrate's PostgreSQL state store, not
  in the kube-apiserver. `WorkerPool` and `SandboxConfig` are Kubernetes CRDs
  owned by the Substrate admin.
- **Actor lifecycle.** `CreateActor` registers the actor as `SUSPENDED`.
  `ResumeActor` restores it onto a worker (`RUNNING`). `SuspendActor`
  checkpoints and frees the worker. `DeleteActor` terminates and removes it.
  `RevertActor` returns it to its last durable snapshot
  ([S/docs/concepts/architecture.md#L400](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/concepts/architecture.md#L400)).
  States: `RESUMING, RUNNING, SUSPENDING, SUSPENDED, CRASHED, DELETING, REVERTING`
  ([S/api/ateapi/v1/ateapi.proto#L879](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L879)).
- **Snapshot and resume.** Snapshot fidelity is `VOLUMES`, `ROOTFS` or
  `MEMORY` (the default). Snapshots are written to GCS or S3 through an
  object-store plugin
  ([S/docs/concepts/architecture.md#L535](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/concepts/architecture.md#L535)).
  *Tags* are atespace-scoped, immutable snapshot copies. `CreateActor` can
  seed an actor from a tag (`source_tag`,
  [S/api/ateapi/v1/ateapi.proto#L538](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L538)).
- **ActorTemplate.** An immutable actor definition stored through the
  Substrate API, not as a Kubernetes object. Containers must use an image
  **pinned by digest**. Env is set per container (at most 32 variables).
  The template controller builds a **golden snapshot** that first-run actors
  restore from
  ([S/api/ateapi/v1/ateapi.proto#L1153](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L1153),
  [#L1243](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L1243),
  [#L1326](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L1326)).
  `DeleteActorTemplate` also deletes the golden actor and golden tag
  ([#L220](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L220)).
- **Atespaces.** The global (non-Kubernetes) isolation and policy boundary.
  Actors are addressed as `(atespace, name)`. `DeleteAtespace` returns
  `FailedPrecondition` while actors or tags remain
  ([#L202](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L202)).
- **Ingress router (`atenet-router`).** Envoy plus ext_proc. A caller selects
  the actor with the `ate-target-actor: <atespace>/<actor>` header. The
  router resumes the actor on demand and tunnels to the worker. Ports other
  than 80 are reached through HTTP `CONNECT <actor>:<port>`
  ([S/docs/concepts/architecture.md#L349](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/concepts/architecture.md#L349)).
  Only clients whose SPIFFE ID is in `ingressAllowedSPIFFEIDs` are admitted.
  With no value set, the router admits nothing
  ([S/docs/guides/operator-install.md#L393](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/operator-install.md#L393)).
- **Egress gateway (`atenet-egress`).** Default-deny, with per-actor
  `EgressPolicy` rules. Plain WebSocket egress is **blocked**. TLS whose SNI
  matches a `tls_passthrough` rule is relayed uninspected, "so WebSocket ...
  gets through"
  ([S/docs/guides/egress-traffic.md#L44-L45](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/egress-traffic.md#L44-L45)).
  A template's `golden_egress_policy` applies only to the golden actor.
  Other actors do not inherit it (`ateapi.proto`, `ActorTemplate.golden_egress_policy`).
  Credentials can be injected at the gateway so they never enter the sandbox.
- **Client API.** The gRPC service `substrate.ateapi.v1.Control`
  ([S/api/ateapi/v1/ateapi.proto#L25](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L25)).
  Generated Go stubs are in `go.ate.dev/substrate/api/ateapi/v1`
  (`ateapi_grpc.pb.go`). Authentication is a SPIFFE client certificate or an
  `authorization: Bearer <JWT>` from a trusted OIDC issuer. Authorization is
  per atespace through an embedded OpenFGA model
  ([S/docs/guides/authentication.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/authentication.md)).
  **Public exposure:** "Reaching `ate-api-server` from outside its cluster.
  The install doesn't expose it"
  ([#L412](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/authentication.md#L412)).
  The serving certificate names only in-cluster Service DNS names under a
  private CA ([#L267](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/authentication.md#L267)).
  The threat model (T-09) says to keep the API and gateways off the internet
  ([S/docs/security/threat-model.md#L130](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/security/threat-model.md#L130)).

### 2.2 Operation mapping

Legend: **native**: one primitive does it. **composition**: achievable by
combining primitives in the upstream adapter. **missing**: no primitive at
this revision.

| # | Upstream operation | Substrate primitive | Rating | Notes |
|---|---|---|---|---|
| U1 | Create | `CreateActor` (template ref) + `ResumeActor` | composition | The actor record has **no per-actor env** (env exists only on the immutable `ActorTemplate` containers). The golden snapshot is captured before any session exists. Per-session env (`SANDBOX_AUTH_TOKEN`, `SESSION_CONFIG`, user secrets) therefore needs a post-resume delivery step through the router into the actor, the I4 pattern E2B uses, which also needs a receiving endpoint in the runtime image. A template per session is the alternative and works against Substrate's design. Each actor also needs its own `EgressPolicy` (`CreateActorEgressPolicy`) allowing the Worker host (`tls_passthrough` for the bridge WebSocket), SCM hosts and LLM APIs. |
| U2 | Restore | `CreateActor` with `source_tag` | composition | Needs a tag per snapshot. Unnecessary if the adapter uses U4/U5 (as Daytona and E2B do). |
| U3 | Snapshot | `SuspendActor` then `CreateTag` | composition | Same remark as U2. Snapshot fidelity defaults to `MEMORY`, which exceeds what upstream expects. |
| U4 | Resume | `ResumeActor` (state from `GetActor`, gRPC `NotFound` → `shouldSpawnFresh`) | native | Memory-fidelity resume keeps the process tree. The bridge WebSocket still drops and must reconnect, which the bridge already does (`bridge.py` reconnect loop). |
| U5 | Stop | `SuspendActor` (resumable). `DeleteActor` for terminal reasons | native | `SuspendActor` on a suspended actor is a no-op, and `DeleteActor` on an absent actor returns `NotFound`. Both are idempotent once the adapter maps them. |
| U6 | Port resolution / tunnel URLs | `atenet-router` + `ate-target-actor` header + `CONNECT` for other ports | missing (as a browser URL) | The router selects actors by header, admits only allow-listed SPIFFE clients, and is not internet-facing by default. No primitive yields a per-actor public URL that a browser can open. Code-server, ttyd and tunnel ports need an owner-chosen front end (see the Open item). |
| I1 | Get state | `GetActor` → `ActorStatus.state` | native | |
| I3 | Kill on failed create | `DeleteActor` | native | |
| I5 | Labels | none: `ResourceMetadata` holds only atespace, name, uid, version and timestamps ([#L412](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L412)) | missing | Ownership must be encoded in `(atespace, name)`. See 2.4. |
| I6 | Exec | none in `Control` | not needed | The runtime image starts the runtime from its entrypoint. |
| — | Transport from the Worker | gRPC over mTLS or JWT, private CA | missing (for a Worker) | **(verify)** The Worker `fetch()` cannot carry native gRPC (HTTP/2 trailers) and cannot trust a private CA. A public, gRPC-Web, Connect or JSON front end with a public certificate would be needed. That is part of the Open item. |

### 2.3 Capability matrix (operator-side, ADDING_SANDBOX_PROVIDER.md)

| Capability | Status | Operation / evidence |
|---|---|---|
| Authentication | Supported | Go gRPC client from `go.ate.dev/substrate/api/ateapi/v1` with per-call bearer credentials and an explicit TLS root (the serving CA), both built per CR. No global process state. Credential: an audience-scoped ServiceAccount token (same cluster) or a token from an issuer the Substrate admin trusts (other cluster). |
| Base artifact | Supported by composition | Build/find: `CreateActorTemplate` named from the runtime digest. Inspect: `GetActorTemplate` → `status.golden_snapshot_status` (`golden_tag` set = ready, non-empty `error_message` = terminal failure). Version: templates are immutable, which matches D6 digest naming. Delete: `DeleteActorTemplate` (removes the golden actor and tag). The **image must already exist in a registry, pinned by digest**. Substrate does not build images. |
| List | Supported, with a caveat | `ListActors(atespace, ListOptions{page_size ≤ 1000, page_token})` ([#L2250](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto#L2250)). No server-side filter. The API promises only "soft" guarantees, so actors "may be missed or duplicated" during pagination. Cleanup must re-list after deleting and confirm that nothing owned remains. |
| Terminate | Supported | `DeleteActor` terminates a running workload, detaches volumes and frees the worker. `NotFound` means already absent. |
| Metadata | **Missing** | Actors have no labels or annotations. The upstream labels in I5 cannot be stored. Ownership can only come from the atespace and the actor name. |
| State | Supported | `ActorState` enum. Absent is gRPC `NotFound`. `UNSPECIFIED` and transport errors are unknown, so the finalizer is retained. |
| Pagination | Supported | Page tokens. Bound the loop the same way as Daytona's `maxListItems`. |
| Rate limiting | Partial **(verify)** | gRPC `ResourceExhausted` or `Unavailable`. Whether a retry delay is sent (for example `RetryInfo`) is not documented at this revision. |

### 2.4 Ownership and finalization

D8 requires intersecting the provider's `openinspect_session_id` with the
session IDs in the CR-owned D1 `sessions` table (`cf.D1SessionIDs`, which
runs `SELECT id FROM sessions`). The Daytona reference
(`internal/sandbox/provider/daytona/daytona.go`, `ListOwnedSandboxes`) lists
by the framework label, re-checks both labels locally, finishes the listing
before deleting anything, and fails closed on any listing error.

- Substrate cannot store the labels. D8 is only achievable if the
  **upstream adapter** encodes the session ID into the actor name
  (`k8s-short-name` format), or into a value derivable from D1. The operator
  would then parse names and intersect. That is a naming contract upstream
  must commit to. The operator cannot impose it (D2).
- A dedicated atespace per installation, created by the operator as an
  installer-side resource, would scope listing. It is defense in depth, not
  ownership evidence under D8. `DeleteAtespace` refuses while actors or tags
  remain, which gives a natural fail-closed final check before the operator
  deletes the atespace.
- Fail closed: list errors, `UNSPECIFIED` states and transport errors all
  return an error and keep the finalizer, as `cleanupDaytonaProvider` does.
  Because pagination is "soft", finalization should loop
  list → delete owned → list again until a full pass finds no owned actor.
- The order in ADDING_SANDBOX_PROVIDER.md is unchanged: Workers first, then
  the D1 read, the actor sweep, the template (base artifact) and atespace
  deletion, then KV, R2, and D1 last.

## 3. Kubernetes agent-sandbox (`v1.0.12`)

Base URL for citations:
`https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/`
(abbreviated `A/` below).

### 3.1 Primitives

- **`Sandbox` CRD** (`agents.x-k8s.io/v1beta1`). A singleton, stateful pod
  with a stable identity, an optional headless Service, and PVCs from
  `volumeClaimTemplates`. `lifecycle.shutdownTime`/`shutdownPolicy` handle
  expiry. `operatingMode: Running | Suspended` deletes the pod but keeps the
  object and its PVCs, and resuming creates a new pod that reattaches them.
  Status carries `Ready`/`Suspended` conditions, `podIPs`, `serviceFQDN` and
  `nodeName`
  ([A/docs/api.md#L198](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/api.md#L198),
  [#L221](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/api.md#L221)).
  Standard `metadata.labels` apply.
- **Templates** (`extensions.agents.x-k8s.io/v1beta1`). `SandboxTemplate`
  holds the pod template, a managed default-deny `networkPolicy` (default
  egress: public internet only, RFC1918 and metadata blocked), and
  `envVarsInjectionPolicy` (default `Disallowed`)
  ([A/docs/api.md#L478](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/api.md#L478)).
- **Warm pools and claims.** `SandboxWarmPool` keeps N pre-warmed sandboxes
  from a template. A `SandboxClaim` adopts one. Claim `env` forces a cold
  start. Claim pod labels (`additionalPodMetadata`) must use a domain from
  an allowlist, `sandbox.users.io` by default
  ([A/docs/api.md#L387](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/api.md#L387),
  [A/docs/configuration.md#L336](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/configuration.md#L336)).
- **Snapshots.** Not part of the core API. The documented flow is GKE Pod
  Snapshots (`podsnapshot.gke.io`) on GKE Autopilot with gVisor, driven
  only by the Python SDK
  ([A/site/content/docs/sandbox/snapshots/_index.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/site/content/docs/sandbox/snapshots/_index.md)).
- **SDK / HTTP API.** The Go SDK (`sigs.k8s.io/agent-sandbox/clients/go/sandbox`)
  manages the `SandboxClaim` lifecycle through Kubernetes clientsets. It
  requires a kubeconfig or in-cluster config "even in Direct URL mode"
  ([A/clients/go/README.md#L24](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/clients/go/README.md#L24)).
  The `sandbox-router` is data plane only. It routes by `X-Sandbox-ID` /
  `X-Sandbox-Namespace` / `X-Sandbox-Port` headers and "**never** creates or
  looks up Sandbox resources"
  ([A/sandbox-router/README.md#L25](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/sandbox-router/README.md#L25)).
  `sandboxd` (process exec and filesystem inside the pod) is optional.
  **There is no network lifecycle API outside the kube-apiserver.**

### 3.2 Operation mapping

| # | Upstream operation | agent-sandbox primitive | Rating | Notes |
|---|---|---|---|---|
| U1 | Create | `POST` a `Sandbox` (pod template from the base artifact, env, labels), or a `SandboxClaim` against a warm pool | composition | A direct `Sandbox` takes per-session env and arbitrary labels. Env values (`SANDBOX_AUTH_TOKEN`, user secrets) then sit in the CR spec in etcd, unless the adapter also creates a `Secret` and references it. Claims need `envVarsInjectionPolicy: Allowed`, lose the warm-pool benefit when env is set, and cannot propagate `openinspect_*` pod labels without an allowlist change. Readiness is the `Ready` condition (poll or watch). |
| U2 | Restore | none in core | missing | GKE-only Pod Snapshots, Python SDK only. |
| U3 | Snapshot | none in core | missing | As U2. |
| U4 | Resume | `PATCH spec.operatingMode: Running` | native | PVC data survives and process memory does not, which matches Daytona's stop and start semantics. Absent object → `shouldSpawnFresh`. |
| U5 | Stop | `PATCH spec.operatingMode: Suspended`. `DELETE` for terminal reasons | native | Idempotent. A 404 counts as already stopped. |
| U6 | Port resolution / tunnel URLs | `sandbox-router` behind a Gateway, header-routed | missing (as a browser URL) | Browsers cannot send `X-Sandbox-*` headers. Per-sandbox hostnames would mean extra Gateway API routes per sandbox (composition, plus extra RBAC). |
| I1 | Get state | `GET` the `Sandbox` → conditions | native | |
| I3 | Kill on failed create | `DELETE` | native | |
| I5 | Labels | `metadata.labels` on `Sandbox` | native | Label values are limited to 63 characters. **(verify)** that the session ID fits. |
| I6 | Exec | `sandboxd` gRPC `ProcessService` | not needed | |
| — | Transport from the Worker | kube-apiserver REST (JSON over HTTPS) with a bearer token | composition, gated by reachability | The protocol is plain HTTPS/JSON and works from `fetch()`. The endpoint must be public, its certificate must be trusted by the Worker (**verify**: typical cluster CAs are private), and the Worker must hold a cluster credential. |
| — | Sandbox → Worker egress | managed NetworkPolicy allows public internet egress by default | native | The Worker hostname is public, so `wss://` is not blocked by the default policy. |

### 3.3 Capability matrix (operator-side)

| Capability | Status | Operation / evidence |
|---|---|---|
| Authentication | Supported | controller-runtime client built per CR from a `rest.Config`: in-cluster ServiceAccount (same cluster) or a kubeconfig from a `SecretKeyRef` (other cluster). Kubeconfig **exec credential plugins must be rejected**, because they spawn subprocesses (ADDING_SANDBOX_PROVIDER.md rules). |
| Base artifact | Supported by composition | Build/find: `SandboxTemplate` (and optionally a `SandboxWarmPool`) named from the runtime digest. Inspect: object exists, plus warm pool `readyReplicas` if one is used. Version: digest-named templates. Delete: delete the template and pool. The **image itself must already exist in a registry**. agent-sandbox does not build images. |
| List | Supported | `LIST sandboxes` (and `sandboxclaims`) with selector `openinspect_framework=open-inspect` in the configured namespace. Re-check labels locally. |
| Terminate | Supported | `DELETE` the `Sandbox` (or its claim). 404 means absent. PVCs are garbage-collected through owner references. |
| Metadata | Supported (direct `Sandbox`) / restricted (claims) | Native Kubernetes labels. Claim pod labels are limited by the domain allowlist. |
| State | Supported | 404 = absent. `Ready=False` while pending. `Ready=True` = ready. `SandboxExpired` / failure reasons = failed. Anything else = unknown. |
| Pagination | Supported | `limit` / `continue`. Bound it like `maxListItems`. |
| Rate limiting | Supported | API Priority and Fairness returns `429` with `Retry-After`, and client-go honors it. |

### 3.4 Ownership and finalization

- Labels are native. If the upstream adapter applies the same I5 labels to
  `Sandbox` objects, finalization becomes the Daytona sweep almost one to
  one: list by the framework label, intersect `openinspect_session_id` with
  D1, delete, and re-list to confirm absence. Fail-closed handling is
  identical: list errors, a missing kubeconfig, or `Forbidden` keep the
  finalizer, and `deletionPolicy: Orphan` remains the only way to skip.
- Namespace scoping (one namespace per installation) is natural defense in
  depth. It does not replace D8 evidence.
- If upstream creates `Secret` objects for session env, those are owned
  resources too. Owner references from the `Sandbox` would let Kubernetes GC
  remove them. The operator should verify that with a re-list rather than
  assume it.

## 4. Operator work mapping (implementation steps 1–10)

Common premise for both projects: everything below starts only after the
pinned upstream revision has the backend in `SandboxBackendName`, and the
work is installer, base-artifact and cleanup only (EPIC1 D4).

| Step | Agent Substrate | agent-sandbox |
|---|---|---|
| 1. SDK / typed client | Pin `go.ate.dev/substrate` at the release tag and use its generated gRPC client. Wrap it in a small adapter with per-call credentials, an explicit CA, deadlines, and gRPC-code-to-retry classification. Tests with an in-process gRPC server (the `httptest.Server` equivalent). | Pin `sigs.k8s.io/agent-sandbox` for the API types only and use the controller-runtime client the operator already has. Tests with envtest plus the agent-sandbox CRDs. |
| 2. CRD configuration | `SubstrateSandboxSpec`: API endpoint, TLS server name, CA `SecretKeyRef`, token `SecretKeyRef` (or "use operator ServiceAccount token, audience X"), atespace (default derived from `deploymentName`), optional template overrides (resources, worker selector). Plus the provider enum value. | `AgentSandboxSpec`: optional kubeconfig `SecretKeyRef` (empty = same cluster), target namespace, runtime class, resources, optional warm pool size. Plus the provider enum value. |
| 3. Validation | Reject a missing CA or token. The image override must be digest-pinned (Substrate requires it). Atespace must be a valid short name. | Reject kubeconfigs with exec plugins. The namespace must be a DNS-1123 label. Warm pool settings only when claims are used. |
| 4. Secret watches | Token and CA refs in `referencesSecret`. | Kubeconfig ref in `referencesSecret`. |
| 5. Artifact adapter | `EnsureBaseArtifact` = `CreateActorTemplate` (digest-named) and wait for the golden snapshot. `Inspect` = `GetActorTemplate`. `Delete` = `DeleteActorTemplate`. `ListOwnedSandboxes` = `ListActors` + name parsing + D1 intersection. `TerminateSandbox` = `DeleteActor`. | `EnsureBaseArtifact` = apply the `SandboxTemplate` (+ `SandboxWarmPool`). `Inspect` = get + readiness. `Delete` = delete both. `ListOwnedSandboxes` = label-selected list + D1 intersection. `TerminateSandbox` = delete the `Sandbox`. |
| 6. Async builds | The runtime-build Job runs `/runtime-builder` with the Substrate adapter. It succeeds only after `golden_tag` is set, and fails terminally on `error_message`. D6 rollout: new digest-named template, flip, grace period, delete. | The runtime-build Job is almost trivial (object apply + readiness). It could run in-process, but keeping the Job keeps one code path and D6 semantics. |
| 7. Control-plane injection | `SANDBOX_PROVIDER=<new name>` plus whatever env contract upstream defines: endpoint, credential, atespace, template name taken from **status**. | `SANDBOX_PROVIDER=<new name>` plus upstream's contract: API server URL, credential, namespace, template name from status. |
| 8. Finalization | `<provider>sweep.go`: D1 read → list/delete/re-list → template delete → atespace delete (fails while anything remains). Hook in `cleanupProviderSandboxes`. | `<provider>sweep.go`: D1 read → label list/delete/re-list. Template and pool deletion via step 5. Hook in `cleanupProviderSandboxes`. |
| 9. Status / conditions | `status.sandboxRuntime` with template name and digest. `RuntimeReady` from the golden snapshot. `ProviderAppReady` trivially `True` (no provider app). | Same shape. `RuntimeReady` from template (and pool) readiness. `ProviderAppReady` trivially `True`. |
| 10. Samples / wiring | `config/samples/..._substrate.yaml`, Secret examples, README, Helm sync. No new Kubernetes RBAC kinds if the operator only talks to the Substrate API (see RBAC below). | `config/samples/..._agentsandbox.yaml`, Secret examples, README, new RBAC markers, `make manifests generate helm-sync`. |

### 4.1 In-cluster differences

- **Same cluster as the operator.** agent-sandbox can use the operator's own
  ServiceAccount, which means RBAC on the operator ClusterRole. Substrate can
  use an audience-scoped projected or `TokenRequest` token for the operator
  ServiceAccount, read the serving CA from `ClusterTrustBundles`, and dial
  `api.ate-system.svc` directly. In-cluster reachability from the
  **operator** is easy. It does not help the **Worker**, which is still
  outside the cluster.
- **Different cluster.** Credentials become a kubeconfig Secret
  (agent-sandbox) or an OIDC token plus copied CA (Substrate, after the
  Substrate admin trusts the issuer and opens the API to that peer, per
  authentication.md). Rotation becomes the user's job, and the operator must
  surface expired credentials as `CredentialsUnavailable` rather than
  treating them as "nothing to clean up".
- **Credential type.** Both replace an API key with a Kubernetes-style
  identity. The rule "pass credentials explicitly, never via process env"
  still holds. Kubeconfig exec plugins and cloud auth helpers are excluded
  by the no-subprocess rule, so only static tokens and client certificates
  qualify.

### 4.2 RBAC the operator would need

| Project | Kubernetes RBAC (operator ClusterRole or target-cluster Role) | Provider-side authorization |
|---|---|---|
| Agent Substrate | None for actors or templates (they are not Kubernetes objects). Optionally `serviceaccounts/token: create` to mint audience-scoped tokens, and `certificates.k8s.io/clustertrustbundles: list` to read the serving CA (same cluster). Do **not** take `workerpools.ate.dev`: worker capacity belongs to the Substrate admin. | An OpenFGA access policy granting the operator principal create/get/delete on templates, list/delete on actors, and create/delete on the installation atespace. Upstream's Worker principal needs actor create/resume/suspend/delete in the same atespace. |
| agent-sandbox | `agents.x-k8s.io/sandboxes: get, list, watch, delete`. `extensions.agents.x-k8s.io/sandboxtemplates, sandboxwarmpools: get, list, watch, create, update, patch, delete`. `extensions.agents.x-k8s.io/sandboxclaims: get, list, delete` if upstream uses claims. Namespaced where possible. | Upstream's Worker identity needs `sandboxes: create, get, patch, delete` (plus `secrets: create, delete` if env goes through Secrets) in the target namespace. If the operator provisioned that identity, it would also need `serviceaccounts`, `roles` and `rolebindings` write access, and Kubernetes escalation rules would require it to hold every granted permission itself. Leaving that identity to the user is the smaller footprint. |

### 4.3 Base artifact build by the runtime-build Job

Both projects consume an **OCI image from a registry**. Neither builds
images (unlike Daytona's declarative snapshot build used today in
`internal/sandbox/provider/daytona/daytona.go`). Options, in increasing
cost:

1. Use the release-coupled `ghcr.io/dirien/openinspect-sandbox-runtime:<version>`
   image (EPIC1 §3), resolved to its digest, as the template image. The
   runtime-build Job then only creates and awaits the provider object
   (Substrate: `ActorTemplate` and golden snapshot; agent-sandbox:
   `SandboxTemplate` and pool). `spec.sandbox.runtime.image` stays the
   override and must be digest-pinned for Substrate.
2. Build from the canonical runtime manifest in the Job with a Go library
   (no Docker or buildah CLI) and push to a user-configured registry. That
   adds registry credentials and a push target to the CRD.

Option 1 matches the "managed by default, reference as override" rule
without new credentials, provided the published runtime image carries
whatever in-image hook upstream's adapter needs (for example the I4
env-delivery endpoint for Substrate).

## 5. Verdicts

### Agent Substrate: blocked on upstream

- Not in `SandboxBackendName` at `ce2be05f`, so no `SANDBOX_PROVIDER` value
  can select it, and D1/D2 rule out a shim or a patch.
- The fit is otherwise good. It is a real API designed for "higher-level
  systems", with native resume and stop, memory snapshots, idempotent delete,
  pagination, Go stubs, and immutable digest-named templates that suit D6.
- Upstream's adapter design must resolve, in order of difficulty: Worker
  transport and exposure (gRPC, private CA, API not internet-facing by
  default, T-09); browser-reachable tunnel URLs; per-session env delivery
  (no per-actor env); per-actor egress policy with `tls_passthrough` for the
  bridge WebSocket; and a session-ID-bearing actor naming scheme, because
  actors have no labels (needed for D8).

### agent-sandbox: blocked on upstream (risk: not a fit)

- Not in `SandboxBackendName` at `ce2be05f`.
- Its only lifecycle API is the kube-apiserver. An upstream adapter would
  call the kube-apiserver from the Cloudflare Worker with a cluster
  credential. That is technically possible (plain HTTPS/JSON), but only if
  the owner accepts a publicly reachable kube-apiserver with a
  publicly trusted certificate and a Worker-held credential. If the Open
  item decision rules that out, no path remains without an operator-side API
  (forbidden by D1), and the verdict becomes **not a fit**.
- Native labels, stop/resume, listing and deletion make the operator side
  (artifact + cleanup) the simplest of all candidates. Snapshots are
  GKE-only, so upstream would use the persistent-resume path like Daytona.

## 6. Smallest next step per project

- **Agent Substrate.** Open a design issue in `ColeMurray/background-agents`
  proposing a Substrate backend (new `SandboxBackendName` member and factory
  branch). It should list the five design points in section 5 and ask
  upstream to choose the Worker transport (for example a gRPC-Web, Connect or
  JSON front end on a public endpoint). In parallel and optionally, ask
  `agent-substrate/substrate` whether actor labels or annotations are
  planned, because that would let upstream reuse its existing I5 labels and
  keep D8 identical to Daytona. Nothing changes in this repository until a
  pinned upstream revision contains the backend.
- **agent-sandbox.** First get the owner decision on the Open item, in
  particular whether a public kube-apiserver endpoint plus a Worker-held
  credential is acceptable. Only if it is, open the equivalent design issue
  upstream: a backend that creates labeled `Sandbox` objects through the
  Kubernetes REST API, uses `operatingMode` for stop and resume, and exposes
  ports through owner-chosen ingress. If it is not acceptable, record
  agent-sandbox as *not a fit* in this report and close the track.

## Open item: Worker-to-cluster reachability

This needs an owner decision. This report states the requirement and the
options. It does not settle them.

Requirement:

1. The Cloudflare Worker control plane must reach the provider's lifecycle
   API over **public HTTPS**, with a certificate the Worker trusts, using a
   request shape `fetch()` supports. For Substrate that means
   `ate-api-server` or a front end for it. For agent-sandbox it means the
   kube-apiserver.
2. Sandboxes must reach the Worker over outbound HTTPS and `wss://`
   (Substrate: an egress policy with `tls_passthrough` for the Worker
   hostname. agent-sandbox: allowed by the default managed policy).
3. Users' browsers must reach per-sandbox code-server, ttyd and tunnel
   ports through URLs that need no custom headers.
4. Someone owns authentication, rotation and rate limiting for each exposed
   endpoint, and it does not become an operator-owned sandbox API (D1).

Options (not ranked):

| Option | What is exposed | Notes |
|---|---|---|
| A. Cluster ingress / Gateway with a public certificate | The provider API (Substrate API front end or kube-apiserver) and a per-sandbox hostname scheme for ports | Owned by the cluster admin. Substrate's T-09 advises against internet exposure without an identity-aware WAF. Exposing a kube-apiserver to the internet is a significant security posture decision. |
| B. Tunnel (for example Cloudflare Tunnel or Access in front of a cluster Service) | The same endpoints, without public inbound ports | Keeps the origin private and puts identity in front of it. The Worker authenticates to the tunnel (service token or mTLS). The operator could install a tunnel connector as a Deployment, which is an installer action, but who owns the tunnel account and policy is a product decision. |
| C. Provider-hosted gateway | A gateway shipped by the provider project (Substrate's replaceable ingress, agent-sandbox's router + Gateway) | Neither project ships a public lifecycle gateway at the recorded revisions. The routers only cover the data plane and use header-based routing. |
| D. Do not expose; treat these backends as unsupported for a Worker-hosted control plane | Nothing | Leaves Modal and Daytona as the self-hostable story. For agent-sandbox this is the *not a fit* outcome. |

Whichever option is chosen must not add an operator-owned API in the
session path (D1). An option that requires one is out of bounds.

## Assumptions to verify

- Cloudflare Worker `fetch()` cannot speak native gRPC (HTTP/2 trailers) or
  trust a private CA for outbound requests. Both points affect Substrate,
  and the CA point also affects agent-sandbox.
- Upstream session ID length and character set fit Kubernetes label values
  (63 characters) and Substrate's `k8s-short-name` actor names.
- Whether deleting a Substrate `ActorTemplate` that live actors still
  reference is rejected or allowed (affects D6 grace-period GC).
- Whether Substrate returns retry delay details with `ResourceExhausted`.

## References

Upstream (pinned `ce2be05f5310a8f7b9c1bc328a176534ced63d75`):

- `third_party/background-agents/packages/control-plane/src/sandbox/provider.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/provider-name.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/provider-factory.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/providers/daytona-provider.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/daytona-rest-client.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/providers/e2b-provider.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/e2b-rest-client.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/providers/port-resolution.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/providers/modal-provider.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/opencomputer-rest-client.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/sandbox-env.ts`
- `third_party/background-agents/packages/control-plane/src/sandbox/lifecycle/manager.ts`
- `third_party/background-agents/packages/control-plane/src/image-builds/provider-policy.ts`
- `third_party/background-agents/packages/sandbox-runtime/src/sandbox_runtime/bridge.py`

Operator:

- `docs/ADDING_SANDBOX_PROVIDER.md`, `docs/EPIC1.md` (D1–D8, §3)
- `internal/sandbox/provider/provider.go`
- `internal/sandbox/provider/daytona/daytona.go`
- `internal/controller/daytonasweep.go`
- `internal/controller/openinspect_controller.go` (`cleanupProviderSandboxes`, `cleanupDaytonaProvider`)

Agent Substrate (`20778a6dbb01f13024642851bb592bf67c9fec05`):

- [api/ateapi/v1/ateapi.proto](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/api/ateapi/v1/ateapi.proto)
- [docs/concepts/architecture.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/concepts/architecture.md)
- [docs/guides/authentication.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/authentication.md)
- [docs/guides/egress-traffic.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/egress-traffic.md)
- [docs/guides/operator-install.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/guides/operator-install.md)
- [docs/security/threat-model.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/security/threat-model.md)
- [docs/security/extensibility.md](https://github.com/agent-substrate/substrate/blob/20778a6dbb01f13024642851bb592bf67c9fec05/docs/security/extensibility.md)

agent-sandbox (`4863a629bd6ea0c53a70c1712c46058f4b46f81b`):

- [docs/api.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/api.md)
- [docs/configuration.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/docs/configuration.md)
- [clients/go/README.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/clients/go/README.md)
- [sandbox-router/README.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/sandbox-router/README.md)
- [packages/sandboxd/USER_GUIDE.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/packages/sandboxd/USER_GUIDE.md)
- [site/content/docs/sandbox/snapshots/_index.md](https://github.com/kubernetes-sigs/agent-sandbox/blob/4863a629bd6ea0c53a70c1712c46058f4b46f81b/site/content/docs/sandbox/snapshots/_index.md)
