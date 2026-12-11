# Research: Agent Substrate and agent-sandbox as sandbox providers

> **Status:** research report only. This document adds no provider, CRD
> field, RBAC rule, or upstream change. It evaluates two Kubernetes-native
> sandbox projects against the upstream provider contract and against this
> operator's installer rules in [ADDING_SANDBOX_PROVIDER.md](../ADDING_SANDBOX_PROVIDER.md)
> and [EPIC1.md](../EPIC1.md).

## Summary

| Project | Studied at | Verdict | Smallest next step |
|---|---|---|---|
| Agent Substrate | `v1.0.1` (`20778a6dbb01f13024642851bb592bf67c9fec05`) | **Blocked on upstream.** The fit is also conditional: there are three structural gaps (no actor labels, no per-actor environment, and an API surface that is not designed for internet exposure) | A design issue on `ColeMurray/background-agents` for a Substrate backend. It must settle how per-session configuration reaches the actor and how the actor name carries the session ID. In parallel, a feature request to Substrate for actor labels |
| Kubernetes agent-sandbox | `v1.0.14` (`1f2d5c53f9a2b70500358ca7b178ac7684625a88`) | **Blocked on upstream.** It is the closer fit: labels, list, delete, suspend/resume, and templates are native Kubernetes primitives | An issue or PR on `ColeMurray/background-agents` that adds an agent-sandbox backend to `SandboxBackendName` with an adapter in `providers/`. Its prerequisite is the Worker-to-cluster reachability decision (see [Reachability](#worker-to-cluster-reachability-open-item)) |

Neither project can be *supported now*. The pinned upstream control plane
accepts exactly five backends, and neither project is one of them (see
[Upstream gate](#upstream-gate)). EPIC1 D1 and D2 rule out the two
workarounds: patching upstream and an operator-owned sandbox API. Runtime
support must land upstream first. After that, the operator bumps the pin
(D3) and adds the installer, base-artifact, and cleanup work mapped in
[Operator work mapping](#operator-work-mapping-steps-110).

## Recorded references

| Source | Ref | Commit | Notes |
|---|---|---|---|
| Upstream Open-Inspect (`ColeMurray/background-agents`) | pin in `third_party/background-agents/UPSTREAM_COMMIT` | `ce2be05f5310a8f7b9c1bc328a176534ced63d75` | All upstream citations below are paths under `third_party/background-agents/` at this commit |
| Agent Substrate (`agent-substrate/substrate`) | release `v1.0.1` (latest non-prerelease on 2026-12-11; `v1.1.0-rc.2` is a prerelease) | `20778a6dbb01f13024642851bb592bf67c9fec05` | Apache-2.0, declared 1.0 API stability ([README][sub-readme]) |
| Kubernetes agent-sandbox (`kubernetes-sigs/agent-sandbox`) | release `v1.0.14` (latest on 2026-12-11) | `1f2d5c53f9a2b70500358ca7b178ac7684625a88` | Apache-2.0, SIG Apps; API group `agents.x-k8s.io/v1beta1` ([README][as-readme]) |

All external links in this report point at those tags.

## Upstream provider contract at the pin

### Upstream gate

- `third_party/background-agents/packages/control-plane/src/sandbox/provider-name.ts:5`
  declares `type SandboxBackendName = "modal" | "daytona" | "vercel" | "opencomputer" | "e2b"`.
- `resolveSandboxBackendName` (`provider-name.ts:12-36`) maps an empty
  value to `modal`, accepts the five names, and otherwise throws
  `` `Unsupported SANDBOX_PROVIDER: ${value}` ``.
- `createSandboxProviderFromEnv` (`.../sandbox/provider-factory.ts:193-209`)
  switches over exactly those five backends. Each one reads its own Worker
  environment variables (for example Daytona `DAYTONA_API_URL`,
  `DAYTONA_API_KEY`, `DAYTONA_BASE_SNAPSHOT` at `provider-factory.ts:127-156`).
- Repository image builds use a narrower gate:
  `.../image-builds/model.ts:23` (`ImageBuildProvider = "modal" | "vercel" | "opencomputer"`)
  and `.../image-builds/provider-policy.ts:23-41`.

A new backend therefore needs an upstream change in at least
`provider-name.ts`, `provider-factory.ts`, the `Env` type, and a new
adapter under `providers/`. Under D2 the operator cannot make that change.

### Operations upstream needs from a backend

Paths below are relative to
`third_party/background-agents/packages/control-plane/src/sandbox/`.

The interface is `SandboxProvider` (`provider.ts:393-444`). Only
`createSandbox` is mandatory. The other operations are optional methods
that `SandboxProviderCapabilities` (`provider.ts:19-28`) gates.

| Operation | Exact signature | Gate | Expected semantics |
|---|---|---|---|
| Create | `createSandbox(config: CreateSandboxConfig): Promise<CreateSandboxResult>` | always | Boot a sandbox from the base artifact (or `config.prebuiltImageId`) with the per-session environment. Return the logical `sandboxId`, the provider's `providerObjectId` (stored and used for every later call), a status, and optional `codeServerUrl`/`codeServerPassword`/`ttydUrl`/`tunnelUrls` (`provider.ts:48-126`). Throw `SandboxProviderError` classified `transient` or `permanent` (`provider.ts:298-365`) |
| Restore | `restoreFromSnapshot?(config: RestoreConfig): Promise<RestoreResult>` | `supportsRestore` | Boot a new sandbox from `snapshotImageId` with a fresh session environment (`provider.ts:131-190`). The lifecycle manager chooses it when a snapshot exists and the sandbox is `stopped`/`stale`/`failed` (`lifecycle/decisions.ts:236-241`) |
| Resume | `resumeSandbox?(config: ResumeConfig): Promise<ResumeResult>` | `supportsPersistentResume` | Restart a stopped sandbox in place by `providerObjectId`. Return `shouldSpawnFresh: true` when it no longer exists (`provider.ts:221-256`; Daytona `providers/daytona-provider.ts:111-170`). This decision takes priority over restore (`lifecycle/decisions.ts:226-232`) |
| Snapshot | `takeSnapshot?(config: SnapshotConfig): Promise<SnapshotResult>` | `supportsSnapshots` | Capture the filesystem of `providerObjectId` and return an `imageId` that restore can consume later (`provider.ts:195-216`) |
| Stop | `stopSandbox?(config: StopConfig): Promise<StopResult>` | `supportsExplicitStop` | Stop by `providerObjectId` for a `reason` (inactivity, heartbeat, `connecting_timeout`, …). Absence counts as success (`provider.ts:261-280`; `providers/daytona-provider.ts:172-187`). With `supportsPersistentResume` the stop must keep state for a later resume (`lifecycle/manager.ts:1034-1043`). E2B kills instead of pausing for terminal reasons (`providers/e2b-provider.ts:58`, `:233-257`) |
| Port / preview resolution | no interface method. It is part of create/resume results | `config.codeServerEnabled`, `config.sandboxSettings.tunnelPorts` | Resolve the code-server port and up to `MAX_TUNNEL_PORTS` user ports (`providers/port-resolution.ts:16-37`) to **browser-reachable HTTPS URLs**. Daytona requests signed preview URLs per port (`daytona-rest-client.ts:152-162`, expiry at `providers/daytona-provider.ts:293-296`). E2B derives hostnames deterministically (`providers/e2b-provider.ts:272-298`) |
| Session environment delivery | no interface method. It is part of create/restore | always | Deliver the map from `buildSandboxEnvVars` (`sandbox-env.ts:184-228`): `SANDBOX_ID`, `CONTROL_PLANE_URL`, `SANDBOX_AUTH_TOKEN`, `SESSION_CONFIG`, `REPO_OWNER`, `REPO_NAME`, `CODE_SERVER_*`, `VCS_*`, plus user secrets. Daytona passes it in the create body. E2B cannot, because its template start command runs at build time. E2B therefore writes the env file into the sandbox after create and kills the sandbox if that write fails (`providers/e2b-provider.ts:105-136`) |
| Ownership labels | no interface method. It is part of create | always | Attach `openinspect_framework=open-inspect`, `openinspect_session_id=<sessionId>`, `openinspect_expected_sandbox_id=<sandboxId>`, and optionally `openinspect_repo=<owner>/<name>` (`providers/daytona-provider.ts:209-218`, `providers/e2b-provider.ts:259-270`) |
| Error classification | `SandboxProviderError(message, errorType, cause)` | always | Only `permanent` errors count toward the spawn circuit breaker. 502/503/504 and network errors are `transient` (`provider.ts:298-365`). E2B also classifies 429 as `transient` (`providers/e2b-provider.ts:308-317`) |

**Exec is not part of the contract.** No method runs commands in a
sandbox. The only post-create in-sandbox action at the pin is E2B's env-file
write, which exists because E2B cannot set env at create time.

Identifier shapes matter for Kubernetes-backed providers:

- The session ID is `generateId()` (`packages/control-plane/src/routes/session-create.ts:207`),
  which is 16 random bytes in hex, 32 characters (`packages/control-plane/src/auth/crypto.ts:86-91`).
  It becomes the session name (`packages/control-plane/src/session/initialize.ts:167`)
  that the lifecycle manager passes as `sessionId` (`lifecycle/manager.ts:773`, `:908`, `:1081`).
  This value is a valid Kubernetes label value and DNS label.
- The logical sandbox ID is `sandbox-<repo_owner>-<repo_name>-<epoch ms>`
  (`lifecycle/manager.ts:212-217`). It can exceed 63 characters and contain
  characters that DNS labels reject. A Kubernetes-backed adapter must
  derive a DNS-1123 name instead of using it verbatim.

### Runtime and network requirements

- The control plane is a **Cloudflare Worker**. Every provider call is a
  `fetch()` to a provider API: Daytona uses bearer-token REST with
  per-operation timeouts (`daytona-rest-client.ts:168-217`). The provider API
  must therefore be reachable over **public HTTPS** with a credential that
  can live in a Worker secret. In-cluster endpoints (ClusterIP Services, a
  private kube-apiserver, headless gRPC Services) are not reachable from
  the Worker.
- Cloudflare Workers' `fetch` does not expose HTTP response trailers.
  Native gRPC needs trailers, so a gRPC-only provider API needs gRPC-Web,
  Connect, or a REST front before a Worker can call it.
- The sandbox must reach the Worker. The bridge opens
  `wss://<CONTROL_PLANE_URL>/sessions/<session_id>/ws?type=sandbox`
  (`packages/sandbox-runtime/src/sandbox_runtime/bridge.py:263-266`). The git
  credential helper calls back to `CONTROL_PLANE_URL` over HTTPS
  (`packages/sandbox-runtime/src/sandbox_runtime/credentials/git_credential_helper.py:81`).
  Sandboxes also need egress to the SCM host, LLM APIs, and package
  registries.
- Browser users open `codeServerUrl`/`tunnelUrls`/`ttydUrl` directly, so
  those URLs must be public, must support WebSockets, and must not need
  custom request headers.

## Agent Substrate (`v1.0.1`)

### Primitives studied

- **Actors and workers.** A large set of stateful *actors* is multiplexed
  onto a smaller pool of pre-started *worker* Pods. Actors are records in
  `ate-api-server`'s PostgreSQL store, not Kubernetes objects. `WorkerPool`
  and `SandboxConfig` are CRDs ([architecture: API Resource Models][sub-arch-models]).
  Every actor runs under gVisor or a Cloud Hypervisor microVM.
- **Snapshot and resume.** `SuspendActor` checkpoints memory, rootfs, and
  volumes, keeps a node-local copy, and uploads it to object storage either
  synchronously or asynchronously. `ResumeActor` restores the snapshot onto
  any free worker. States are `SUSPENDED → RESUMING → RUNNING → SUSPENDING →
  SUSPENDED`, plus `CRASHED`, `DELETING`, and `REVERTING`
  ([architecture: Actor Lifecycle][sub-arch-lifecycle], [`ActorState`][sub-proto-state]).
  *Tags* copy a suspended actor's snapshot under a stable atespace-scoped
  name, and `CreateActor` can seed a new actor from a tag
  ([`Tag`][sub-proto-tag], [kubectl-ate snapshots][sub-kubectl]).
- **ActorTemplates and golden snapshots.** An `ActorTemplate` is an ate API
  record (not a CRD) with up to 10 containers. Container images must be
  pinned by digest. Env is template-level only, at most 32 variables
  ([`Container`][sub-proto-container]). The template controller boots a
  golden actor, snapshots it, tags it, and reports
  `status.golden_snapshot_status.golden_tag` or a terminal `error_message`
  ([`ActorTemplate`][sub-proto-template], [`GoldenSnapshotStatus`][sub-proto-golden]).
- **Atespaces.** These are namespaces for actors, templates, and tags, with
  per-atespace OpenFGA access policies. `DeleteAtespace` deletes only an
  *empty* atespace and returns `FailedPrecondition` while actors or tags
  remain ([Control service][sub-proto-service]).
- **Ingress router (`atenet-router`).** This is Envoy plus `ext_proc`. A
  caller names the target in `ate-target-actor: <atespace>/<actor>`. The
  router resumes the actor on demand and tunnels to the worker over mTLS.
  Ports other than 80 are reached with HTTP `CONNECT <actor>:<port>`
  ([architecture: Networking Stack][sub-arch-net]). Callers are admitted
  only by SPIFFE ID in `ingressAllowedSPIFFEIDs`, and that list has no
  default ([operator install: Ingress to actors][sub-install-ingress]).
- **Egress gateway (`atenet-egress`).** This is default-deny. An actor with
  no egress policy gets `NXDOMAIN` for every name. WebSockets are blocked
  unless they run inside TLS that matches a `tls_passthrough` rule. The
  gateway can inject credentials outside the sandbox
  ([egress traffic][sub-egress-traffic], [network egress contract][sub-egress-contract]).
  Golden-actor egress policies are not inherited by other actors
  ([`ActorTemplate.golden_egress_policy`][sub-proto-template]).
- **Client API.** `ate-api-server` serves the gRPC `Control` service
  ([proto][sub-proto-service]), and generated Go stubs ship in
  `go.ate.dev/substrate/api/ateapi/v1`. Authentication is a SPIFFE client
  certificate or a bearer JWT from a configured issuer: Kubernetes
  ServiceAccount tokens, OIDC, or other clusters' issuers
  ([authentication][sub-authn]). Authorization is per atespace
  ([authorization][sub-authz]). The install does not expose the API
  outside its cluster ([authentication: Pods in another cluster][sub-authn-remote]).
  The threat model (T-09) advises keeping the API and gateways off the
  internet and fronting them with an identity-aware WAF if external access
  is required ([threat model][sub-threat]). At `v1.0.1` there is no
  REST/Connect/gRPC-Web surface: `grpc-gateway` appears only as an indirect
  dependency in [`go.mod`][sub-gomod].

### Operation mapping

| Upstream operation | Substrate primitive | Mapping |
|---|---|---|
| `createSandbox` | `CreateActor` (atespace, DNS-label name, `actor_template`) → `CreateActorEgressPolicy` → `ResumeActor` | **Composition.** The actor resource has no env field ([`Actor`][sub-proto-actor]), and template env is static and capped at 32. Per-session env (`SANDBOX_AUTH_TOKEN`, `SESSION_CONFIG`, user secrets) must reach the actor after resume through the ingress router, for example via a launcher in the image that waits for a configuration request on port 80. Upstream E2B uses the same pattern with an envd file write (`providers/e2b-provider.ts:105-123`). Each actor also needs its own egress policy, or it cannot resolve the control plane |
| `resumeSandbox` | `ResumeActor` | **Native.** A memory snapshot preserves the process tree, so the bridge only reconnects. `NOT_FOUND` maps to `shouldSpawnFresh` |
| `stopSandbox` | `SuspendActor` (persistent stop); `DeleteActor` (terminal reasons) | **Native** |
| `takeSnapshot` | `SuspendActor` (`DURABILITY_MODE_SYNCHRONOUS`) + `CreateTag` | **Composition.** The snapshot suspends the actor, unlike a live filesystem snapshot. Upstream calls it on the inactivity/stop path, so the behavior is close |
| `restoreFromSnapshot` | `CreateActor` with `source_tag` + resume + env delivery | **Composition** (same env-delivery gap as create) |
| Port / preview resolution | `atenet-router` `CONNECT <actor>:<port>` with a SPIFFE client certificate | **Missing.** No per-port public URL exists, and browsers cannot present SPIFFE certificates or `ate-target-actor` headers. A public, authenticated gateway that maps host/path to actor and port would be required |
| Session env / exec | none (no exec or file API; metadata projection covers only name/atespace/UID, see [`ActorMetadataField`][sub-proto-metafield]) | **Missing.** Only reachable through the composition described under create |
| Ownership labels | `ResourceMetadata` has atespace, name, uid, version, and timestamps, but **no labels** ([`ResourceMetadata`][sub-proto-meta]) | **Missing.** Composition is possible: an atespace per installation plus an actor name derived from the 32-hex session ID |
| Error classification | gRPC status codes | **Native.** `UNAVAILABLE`/`DEADLINE_EXCEEDED`/`RESOURCE_EXHAUSTED` (no worker capacity) are transient. `INVALID_ARGUMENT`/`PERMISSION_DENIED`/`UNAUTHENTICATED` are permanent |

### Capability matrix (operator-side, ADDING_SANDBOX_PROVIDER "Required provider capabilities")

| Capability | Substrate API or resource | Assessment |
|---|---|---|
| Authentication | Bearer JWT (ServiceAccount token with audience `api.ate-system.svc`, or OIDC) or SPIFFE mTLS, passed per gRPC call; CA from the `servicedns.podcert.ate.dev/identity` trust bundle ([authentication][sub-authn]) | Supported without global state. Tokens are short-lived, so a static `SecretKeyRef` token goes stale (see [credentials](#in-cluster-and-remote-cluster-differences)) |
| Base artifact | `CreateActorTemplate` (image pinned by digest) / `GetActorTemplate` (`status.golden_snapshot_status`) / `DeleteActorTemplate` / `ListActorTemplates` | **Native.** Build means creating the template, after which the controller builds the golden snapshot asynchronously. Inspect reads `golden_tag` (Ready) or `error_message` (Failed). Templates are immutable, so digest naming fits D6 |
| List | `ListActors(atespace)` | Supported per atespace. There is no server-side filter beyond atespace |
| Terminate | `DeleteActor` (terminates the workload, detaches volumes, releases the worker); `DeleteTag`; `DeleteAtespace` (empty only) | Supported. `NOT_FOUND` counts as absent |
| Metadata | None. Actors carry no labels | **Gap.** Ownership can only come from atespace and name conventions |
| State | `NOT_FOUND`; `ActorState` `RESUMING`/`RUNNING`/`SUSPENDING`/`SUSPENDED`/`CRASHED`/`DELETING`/`REVERTING` | Supported (absent, pending, ready, failed, and unknown are all distinguishable) |
| Pagination | `ListOptions.page_size` (≤ 1000) / `next_page_token` ([`ListOptions`][sub-proto-listopts]). Pagination is "soft": actors may be missed or duplicated while state changes ([`ListActorsRequest`][sub-proto-listactors]) | Supported with a bounded guard. The soft guarantee needs a confirm-empty step (below) |
| Rate limiting | No documented client rate limit or retry-after metadata. `RESOURCE_EXHAUSTED` signals capacity | Partial. Treat as retryable with controller backoff |

### Ownership and finalization

- **Labels:** upstream labels cannot be attached, so a sweep cannot filter
  on `openinspect_session_id`.
- **Possible substitute:** suppose the upstream adapter (a) uses one atespace
  per installation and (b) names each actor deterministically from the
  session ID. The 32-hex ID fits a DNS label, but restores and respawns need
  a suffix scheme. Then `ListActors(atespace)`, plus parsing the session ID
  out of the name, plus intersecting with the CR-owned D1 `sessions` table,
  reproduces D8 ownership. Both conventions would be upstream design
  choices. The operator could not impose them.
- **Golden actors:** these temporary actors appear in actor lists
  ([api guide: The Golden Snapshot][sub-golden]). Their names never
  intersect D1 session IDs, so the intersection already excludes them. The
  sweep must still leave them to the template controller.
- **Fail-closed:** possible, and stronger than Daytona. After deleting owned
  actors and tags, a final `DeleteAtespace` returns `FailedPrecondition` if
  anything remains, so the finalizer stays. That only holds if the
  atespace is dedicated to one CR. A shared atespace degrades to the D1
  intersection alone, plus a name convention that is weaker evidence than
  labels.
- The `D1SessionIDs` "found=false → skip" degradation
  (`internal/controller/openinspect_controller.go` `cleanupDaytonaProvider`)
  would apply unchanged.

**Assessment:** not safe for managed multi-tenant cleanup *unless* upstream
adopts the per-installation atespace and name conventions. Substrate actor
labels would remove this caveat.

## Kubernetes agent-sandbox (`v1.0.14`)

### Primitives studied

- **`Sandbox` CRD** (`agents.x-k8s.io/v1beta1`, namespaced). It holds a full
  `podTemplate`, `volumeClaimTemplates`, optional headless Service,
  `shutdownTime`/`shutdownPolicy`, and
  `operatingMode: Running|Suspended`. Suspended deletes the Pod but keeps
  the object and its PVCs, and resume creates a new Pod that reattaches the
  PVCs ([`SandboxSpec`][as-spec], [`Lifecycle`][as-lifecycle]). The
  conditions are `Ready`, `Suspended`, `PodScheduled`, and `Finished`, with
  reasons such as `PodStateUnknown`, `PodFailed`, and `SandboxExpired`
  ([conditions][as-conditions]). Names may be up to 63 characters when a
  Service is requested ([CEL rule][as-namerule]).
- **Templates and warm pools.** `SandboxTemplate` shares the blueprint and
  manages a per-template NetworkPolicy. The default policy admits ingress
  from the router only and allows egress to the public internet only
  ([`SandboxTemplateSpec`][as-template]). `SandboxWarmPool` keeps
  pre-started sandboxes ([`SandboxWarmPoolSpec`][as-warmpool]).
  `SandboxClaim` adopts one. Setting claim `env` forces a cold start, and
  claim pod labels must carry an allowlisted domain prefix (default
  `sandbox.users.io`) ([`SandboxClaimSpec`][as-claim]).
- **Snapshots.** At `v1.0.14` there are none. The suspend/resume KEP
  explicitly excludes the Snapshot API ([KEP-694][as-kep694]).
- **SDKs.** The Go SDK and typed clientset ship in the root module
  `sigs.k8s.io/agent-sandbox` ([Go SDK][as-gosdk]). The TypeScript SDK uses
  `@kubernetes/client-node` against the kube-apiserver plus a router
  connection ([TypeScript README][as-ts-readme], [package.json][as-ts-pkg]).
  `sandboxd` is an optional in-sandbox daemon that provides process and file
  APIs ([sandboxd guide][as-sandboxd]).
- **Network API outside the kube-apiserver.** The only one is
  `sandbox-router`, a stateless **data-plane** reverse proxy. It "never
  creates or looks up Sandbox resources" ([router: Where it sits][as-router-where]).
  It routes by `X-Sandbox-*` headers or, with `--path-routing-prefix`, by
  `<prefix>/<namespace>/<id>/<port>/…` paths that browsers and WebSockets
  can use ([router: WebSockets and path routing][as-router-ws]). Its authz
  modes are `allow-all` (the default), `tokenreview`, and `scoped-token`
  ([router: Authorization][as-router-authz]). The project ships an optional
  Gateway API example for external exposure. **Lifecycle (create, suspend,
  resume, delete) is available only through the kube-apiserver.**

### Operation mapping

| Upstream operation | agent-sandbox primitive | Mapping |
|---|---|---|
| `createSandbox` | `POST` a `Sandbox` (kube REST) whose `podTemplate` uses the runtime image digest, plus a per-session `Secret` referenced through `envFrom` | **Native** create. Env delivery is **composition**: a per-session Secret keeps `SANDBOX_AUTH_TOKEN` and user secrets out of the readable `Sandbox` spec. Upstream labels go on `metadata.labels` unchanged (`openinspect_framework` is a valid unprefixed label key). The name must be derived DNS-safely, not taken from `sandboxId` verbatim |
| `resumeSandbox` | patch `spec.operatingMode: Running`, then wait for `Ready=True` | **Composition.** The Pod is new, so processes and the root filesystem are lost. Only `volumeClaimTemplates` persist, so the workspace and agent state directories must live on a PVC. Daytona's in-place start (`providers/daytona-provider.ts:111-170`) has similar "restart processes, keep disk" semantics |
| `stopSandbox` | patch `spec.operatingMode: Suspended` (persistent); `DELETE` the Sandbox (terminal reasons) | **Native** |
| `takeSnapshot` | none at `v1.0.14` | **Missing.** Upstream treats this as optional; Daytona and E2B also set `supportsSnapshots: false` |
| `restoreFromSnapshot` | none at `v1.0.14` | **Missing** (optional) |
| Port / preview resolution | `sandbox-router` path routing: `https://<public-router>/<prefix>/<namespace>/<name>/<port>/` | **Composition.** The URLs are deterministic, like E2B's `getHostnameForPort`, and WebSockets and code-server work. This requires a publicly exposed router. Sandboxes share one origin, which the router itself documents as collision avoidance, not isolation |
| Session env / exec | Pod env/`envFrom`; optional `sandboxd` process/file APIs | **Native** (not needed beyond env) |
| Ownership labels | `metadata.labels` on `Sandbox` | **Native** |
| Error classification | Kubernetes status codes: 409/429/5xx/timeouts are transient; 400/401/403/422 are permanent | **Native** |

### Capability matrix (operator-side)

| Capability | agent-sandbox API or resource | Assessment |
|---|---|---|
| Authentication | A `rest.Config` built per CR: an in-cluster ServiceAccount, or a kubeconfig/bearer token/client certificate from a Secret | Supported without global state. Exec-plugin kubeconfigs (cloud auth helpers) are subprocesses and are therefore disallowed |
| Base artifact | Release runtime image (by digest) + a digest-named `SandboxTemplate` (and optionally a `SandboxWarmPool`) via `create`/`get`/`delete` | **Native.** Inspect checks that the template exists (and that the warm pool is ready, if one is used). The image itself is already a release artifact (`.github/workflows/release.yml` publishes `ghcr.io/dirien/openinspect-sandbox-runtime`) |
| List | `list sandboxes.agents.x-k8s.io` with `labelSelector=openinspect_framework=open-inspect` | **Native** server-side filtering |
| Terminate | `delete` Sandbox. PVCs are owned and garbage-collected with it ([`SandboxBlueprint.volumeClaimTemplates`][as-spec]) | **Native**, idempotent (404 means absent) |
| Metadata | `metadata.labels` | **Native** |
| State | 404; `Ready` / `Suspended` / `PodScheduled` / `Finished` conditions; `PodStateUnknown` | Supported |
| Pagination | `limit` / `continue` | **Native**, with a bounded guard |
| Rate limiting | API Priority and Fairness `429` + `Retry-After`, which client-go honors | **Native** |

### Ownership and finalization

- **Labels:** if the upstream adapter keeps its current label set, the
  existing D8 design carries over almost line for line from
  `internal/controller/daytonasweep.go`. The steps are: list with the
  framework label, finish the listing before deleting, recheck labels
  locally, intersect `openinspect_session_id` with D1 session IDs, delete
  each owned sandbox, and tolerate 404.
- **Fail-closed:** possible. Every error (403, 5xx, timeout, DNS) keeps the
  finalizer. A dedicated namespace per CR would add defense in depth but
  would not replace D8: the framework label is shared by every
  installation that uses the namespace.
- **Cascade:** per-session Secrets, if the adapter creates them, must have
  an owner reference to the `Sandbox` (or carry the same labels) so that
  deleting the Sandbox cascades to them.

**Assessment:** meets the ownership contract natively, provided the upstream
adapter attaches the same labels it attaches for Daytona and E2B.

## Worker-to-cluster reachability (open item)

**This is an owner decision. This report lists the options and does not
choose one.**

Requirements derived from [Runtime and network requirements](#runtime-and-network-requirements):

1. The Cloudflare Worker must reach a sandbox **lifecycle API** over public
   HTTPS with a credential that can be stored as a Worker secret. For
   agent-sandbox that API is the kube-apiserver. For Substrate it is
   `ate-api-server`, which is gRPC-only.
2. Browsers must reach per-sandbox **preview URLs** (code-server, ttyd,
   tunnel ports) over public HTTPS with WebSockets and without custom
   headers.
3. Sandboxes must reach the Worker (`wss://` bridge, HTTPS callbacks) and
   public SCM, LLM, and package hosts. agent-sandbox's default template
   NetworkPolicy allows public egress. Substrate requires a per-actor
   egress policy with at least a `tls_passthrough` rule for the
   control-plane host, because the bridge is a WebSocket.
4. Under D1, whatever carries this traffic must not be an operator-owned
   sandbox API or a proxy in the session path.

| Option | Shape | Trade-offs |
|---|---|---|
| Cluster ingress | Gateway API / Ingress / LoadBalancer with public TLS in front of the router (agent-sandbox ships a GKE Gateway example) and, for lifecycle, a public kube-apiserver endpoint or a public front for `ate-api-server` | Standard Kubernetes tooling. It exposes control APIs to the internet, which Substrate's T-09 advises against, and a kube-apiserver bearer token in a Worker is a cluster-scoped credential. Cloudflare egress IPs are too broad for meaningful IP allowlists |
| Tunnel | An outbound-only tunnel from the cluster (for example Cloudflare Tunnel) that publishes the lifecycle API and router hostnames, optionally behind service-token access policies | No inbound firewall openings, and the tunnel provider matches the Worker's vendor. It adds a component someone must own, rotate, and monitor. It does not solve Substrate's gRPC transport or SPIFFE-only router admission |
| Provider-hosted gateway | The provider installation exposes its own authenticated public front: the router with `scoped-token` authz; for Substrate, an identity-aware gateway with an admitted SPIFFE identity that fronts `atenet-router` and `ate-api-server` and serves gRPC-Web/Connect | Matches the SaaS-provider model the operator already assumes (a public API owned by the provider). It is provider-side work outside this operator, and the gateway is in the session path, so it must not be operator-owned (D1) |
| Same-cluster shortcut | None. Running the operator in the same cluster does not help: the Worker is outside the cluster regardless | — |

Questions the owner must answer: who owns and operates the public route;
which credential the Worker holds (scope, rotation, revocation); whether an
operator-*installed* but provider-*owned* tunnel or ingress counts as a D1
middleman; and the per-session isolation model for shared-origin preview
URLs.

## Operator work mapping (steps 1–10)

This section applies only **after** upstream drives the backend at a pinned
revision. It assumes the cluster admin installs the provider (agent-sandbox
controller, Substrate) beforehand, in the same way a SaaS account is a
prerequisite today. Installing the provider is not operator scope.

| Step | Agent Substrate | agent-sandbox |
|---|---|---|
| 1. SDK / typed client | Generated gRPC stubs `go.ate.dev/substrate/api/ateapi/v1` (pinned `v1.0.x`). Per-call bearer credentials; server name `api.ate-system.svc`; CA from config | `sigs.k8s.io/agent-sandbox` API types registered in a dedicated scheme, used through a controller-runtime client built from a per-CR `rest.Config`. Never the manager's cached client for a remote cluster |
| 2. CRD configuration | e.g. `apiEndpoint`, `serverName`, `caBundleSecretRef`, `tokenSecretRef`, `atespace` (default derived from the CR), `actorTemplate` (empty means managed) | e.g. `namespace`, `kubeconfigSecretRef` (empty means the operator's own cluster), `sandboxTemplate` (empty means managed), `routerURL` (input, not discoverable). Add the enum value only together with the artifact and cleanup work |
| 3. Validation | Required endpoint, CA, and credential refs; DNS-label atespace | Namespace and template are DNS labels. A kubeconfig must not use exec plugins (no subprocesses) |
| 4. Secret watches | Token and CA refs in `referencesSecret` | Kubeconfig/token ref in `referencesSecret` |
| 5. Artifact adapter | `EnsureBaseArtifact`: `CreateActorTemplate` named `oi-<uid>-<digest>` with the release runtime image by digest. `Inspect`: golden snapshot status. `Delete`: `DeleteActorTemplate` (which also collects its golden tag). `ListOwnedSandboxes`: `ListActors(atespace)` + name parsing + D1 intersection. `TerminateSandbox`: `DeleteActor` | `Ensure`: create `SandboxTemplate` `oi-<uid>-<digest>` (optional warm pool). `Inspect`: get (+ warm pool readiness). `Delete`: delete. `ListOwnedSandboxes`: label-selected list + local recheck + D1 intersection. `TerminateSandbox`: delete Sandbox |
| 6. Async build | The runtime-build Job creates the template and waits for `golden_tag` or `error_message`. No image build: the template references `ghcr.io/dirien/openinspect-sandbox-runtime@<digest>` | The runtime-build Job is nearly trivial (object creation). Keep it for D6 digest naming and uniform status. No image build. In both cases replaying the manifest or `BaseImageOverride` into a *new* image would need an in-cluster OCI builder, which no SDK-only path provides. Supporting only the published runtime image (or a user-supplied image reference) avoids this |
| 7. Control-plane injection | Variable names come from the future upstream adapter (unknown today, D3). Secret bindings for the Worker's Substrate credential | Same. The Worker's credential is a kube-apiserver token, distinct from the operator's |
| 8. Finalization | `<provider>sweep.go`: delete owned actors and tags, then `DeleteAtespace` as the confirm-empty check. Keep the finalizer on any error. Register in `cleanupProviderSandboxes` | `<provider>sweep.go` mirroring `daytonasweep.go` |
| 9. Status and conditions | `RuntimeReady` from golden snapshot status; `ProviderAppReady` trivially `True` | `RuntimeReady` from template (+ warm pool); `ProviderAppReady` trivially `True` |
| 10. Samples and RBAC | Sample CR, Secret examples, README; RBAC below | Sample CR, Secret examples, README; RBAC below |

### RBAC the operator would need

**agent-sandbox, same cluster.**

- `agents.x-k8s.io/sandboxes`: `get;list;watch;delete`. This covers
  finalization only. Under D4 the operator never creates session
  sandboxes.
- `extensions.agents.x-k8s.io/sandboxtemplates` and `sandboxwarmpools`:
  `get;list;watch;create;update;patch;delete`.
- If the operator also provisions the Worker's identity (a namespaced
  ServiceAccount, plus a Role allowing `sandboxes`
  `create;get;patch;delete` and `secrets` `create;delete`, plus a
  RoleBinding), it needs `serviceaccounts`, `roles`, `rolebindings`, and
  `serviceaccounts/token` (`create`). It must also hold every permission it
  grants, because Kubernetes blocks privilege escalation. Whether the
  operator should mint a credential for a Worker at all is part of the
  reachability decision.

**agent-sandbox, remote cluster.** There is no new local RBAC. The
kubeconfig identity needs the same verbs in the remote namespace.

**Substrate.** Actors and templates are not Kubernetes objects, so there is
no Kubernetes RBAC for them. Instead:

- an ate access policy grants the operator's principal ownership of its
  atespace;
- `CreateAtespace` needs a global grant ([authorization][sub-authz]);
- the operator's namespace needs the `ate.dev/api-access=true` label in the
  same cluster, because the install's NetworkPolicy admits only such
  namespaces;
- if the operator mints short-lived ServiceAccount tokens for itself, it
  needs `serviceaccounts/token` `create`. `WorkerPool`/`SandboxConfig`
  CRDs remain the Substrate admin's job.

### In-cluster and remote-cluster differences

- **Same cluster.** The operator can use its in-cluster identity: a
  ServiceAccount token with audience `api.ate-system.svc` for Substrate,
  and its own RBAC for agent-sandbox. That removes a credential Secret but
  ties RBAC grants to the operator Deployment (Helm chart change). The
  Worker still needs the public route. Co-location does not remove the
  reachability requirement.
- **Remote cluster.**
  - agent-sandbox needs a kubeconfig Secret with a static bearer token or
    client certificate, because exec plugins are excluded.
  - Substrate needs a token from an issuer that `ate-api-server` trusts,
    plus a copied serving CA that must be re-copied when the CA rotates
    ([authentication: Pods in another cluster][sub-authn-remote]).
- **Credentials versus API keys.** Kubernetes ServiceAccount tokens and OIDC
  JWTs expire, unlike Daytona/Modal API keys.
  - A static token in a `SecretKeyRef` eventually fails finalization. By
    design, that failure keeps the finalizer, so the token must be renewed
    before deletion can finish. Alternatively, the operator mints a token
    via the TokenRequest API on demand.
  - A kubeconfig or kube token is cluster-scoped authority. It must never
    appear in status, events, or logs, and remote identities should be
    namespace-scoped.

### Base artifact via the runtime-build Job

- Both projects consume an **OCI image by digest**. The release workflow
  already publishes and signs `ghcr.io/dirien/openinspect-sandbox-runtime`
  per release (EPIC1 section 3).
- The runtime-build Job therefore registers that image instead of building
  it:
  - agent-sandbox: a `SandboxTemplate` and optionally a warm pool.
  - Substrate: an `ActorTemplate`, whose golden snapshot Substrate builds.
- The Job's success criterion stays the same: exit successfully only when
  the remote artifact is usable.
- Substrate adds one complication. A `MEMORY` golden snapshot captures a
  *running* entrypoint that has no session env yet, and `ROOTFS`/`VOLUMES`
  fidelity or a disabled golden snapshot still boot with template-level env
  only ([api guide: The Golden Snapshot][sub-golden]). Either way the runtime
  image's `ENTRYPOINT ["python", "-m", "sandbox_runtime.entrypoint"]`
  (`Dockerfile.runtime`) would need the upstream-side launcher described
  above. That launcher belongs upstream, not here.

## Verdicts and smallest next steps

### Agent Substrate: blocked on upstream

**Reasons.**

- It is absent from `SandboxBackendName`, so the control plane throws
  `Unsupported SANDBOX_PROVIDER` for it.
- Its lifecycle model matches upstream closely. Suspend/resume, snapshot
  tags, and template golden snapshots map natively or by composition, and
  it is the only candidate that could support all four capability flags.
- Three gaps decide whether an upstream adapter is viable at all:
  - there is no per-actor env, so session configuration must be pushed
    in after resume;
  - actors have no labels, so ownership depends on atespace and name
    conventions;
  - the API is gRPC-only and, by design, not internet-facing, and the
    router admits only SPIFFE-authenticated callers. A Worker therefore
    needs a provider-side gateway.
- If upstream will not adopt the atespace and name conventions, the project
  becomes **not a fit** for managed cleanup until Substrate adds actor
  labels.

**Smallest next step.** Open a design issue on `ColeMurray/background-agents`
that proposes a `substrate` backend:

- a `SandboxBackendName` entry and a `providers/substrate-provider.ts`
  adapter;
- a launcher-based per-session configuration delivery, with the E2B
  precedent;
- one atespace per installation and actor names derived from session IDs;
- a statement of the gRPC-Web/gateway prerequisite.

Optionally, in parallel, file a feature request on `agent-substrate/substrate`
for actor labels and per-actor env. That would let an adapter follow the
Daytona/E2B label pattern unchanged.

### Kubernetes agent-sandbox: blocked on upstream

**Reasons.**

- It is absent from `SandboxBackendName`.
- Its primitives map cleanly:
  - labels, label-selected list, delete, state conditions, pagination, and
    APF rate limiting are native;
  - persistent stop/resume is native, with PVC-backed state;
  - template-based base artifacts fit the existing runtime image.
- Snapshots are missing but optional upstream.
- The blocking items are external to the operator: the upstream adapter
  and a public route to the kube-apiserver and the router, which is the
  open reachability decision.

**Smallest next step.** Open an issue (or PR, if maintainers agree) on
`ColeMurray/background-agents` that adds an `agent-sandbox` backend:

- extend `SandboxBackendName`/`resolveSandboxBackendName` and
  `createSandboxProviderFromEnv`;
- add a fetch-based kube REST client and `providers/agent-sandbox-provider.ts`:
  - `Sandbox` create, operating-mode patch, and delete;
  - per-session Secret;
  - Daytona/E2B label set;
  - router path-routing preview URLs;
  - `supportsPersistentResume`/`supportsExplicitStop` true and snapshots
    false;
- document the reachability prerequisite.

Settle the reachability decision first, because it defines the env
variables and the credential the adapter reads.

### Not proposed here (EPIC1 D1, D2)

- No patch, fork, or local modification of upstream. Every upstream change
  above is a contribution that upstream maintainers would own and land.
- No operator-owned sandbox API, shim, or session-path proxy.
- No CRD enum value, Go code, RBAC marker, Helm change, or sample until a
  pinned upstream revision drives the backend (D3).

## Re-evaluation triggers

Revisit this report when any of these change:

- the pin moves to an upstream revision whose `provider-name.ts` lists either
  backend;
- Substrate adds actor labels, per-actor env, or a Connect/gRPC-Web API;
- agent-sandbox ships a Snapshot API or a lifecycle API outside the
  kube-apiserver;
- the reachability owner decision is made.

[sub-readme]: https://github.com/agent-substrate/substrate/blob/v1.0.1/README.md
[sub-gomod]: https://github.com/agent-substrate/substrate/blob/v1.0.1/go.mod#L167
[sub-arch-models]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/concepts/architecture.md#api-resource-models
[sub-arch-net]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/concepts/architecture.md#networking-stack-atenet--atunnel
[sub-arch-lifecycle]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/concepts/architecture.md#actor-lifecycle
[sub-proto-service]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L24-L262
[sub-proto-meta]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L412-L477
[sub-proto-actor]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L538-L583
[sub-proto-state]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L879-L889
[sub-proto-tag]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L1085-L1117
[sub-proto-template]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L1153-L1217
[sub-proto-golden]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L1243-L1262
[sub-proto-container]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L1326-L1396
[sub-proto-metafield]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L1593-L1631
[sub-proto-listopts]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L2100-L2115
[sub-proto-listactors]: https://github.com/agent-substrate/substrate/blob/v1.0.1/api/ateapi/v1/ateapi.proto#L2248-L2269
[sub-golden]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/reference/api-guide.md#the-golden-snapshot
[sub-kubectl]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/reference/kubectl-ate.md#actor-snapshots
[sub-install-ingress]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/operator-install.md#ingress-to-actors
[sub-egress-traffic]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/egress-traffic.md
[sub-egress-contract]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/network-egress.md
[sub-authn]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/authentication.md
[sub-authn-remote]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/authentication.md#pods-in-another-cluster
[sub-authz]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/guides/authorization.md
[sub-threat]: https://github.com/agent-substrate/substrate/blob/v1.0.1/docs/security/threat-model.md
[as-readme]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/README.md
[as-spec]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/api/v1beta1/sandbox_types.go#L296-L384
[as-lifecycle]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/api/v1beta1/sandbox_types.go#L398-L420
[as-conditions]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/api/v1beta1/sandbox_types.go#L50-L157
[as-namerule]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/api/v1beta1/sandbox_types.go#L466
[as-template]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/extensions/api/v1beta1/sandboxtemplate_types.go#L99-L152
[as-warmpool]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/extensions/api/v1beta1/sandboxwarmpool_types.go#L40-L63
[as-claim]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/extensions/api/v1beta1/sandboxclaim_types.go#L114-L148
[as-kep694]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/docs/keps/694-kep-for-suspend-and-resume-for-beta/README.md
[as-gosdk]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/clients/go/README.md
[as-ts-readme]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/clients/typescript/agentic-sandbox-client/README.md
[as-ts-pkg]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/clients/typescript/agentic-sandbox-client/package.json#L46-L49
[as-sandboxd]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/packages/sandboxd/USER_GUIDE.md
[as-router-where]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/sandbox-router/README.md#where-it-sits
[as-router-ws]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/sandbox-router/README.md#websockets-and-other-protocol-upgrades
[as-router-authz]: https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.14/sandbox-router/README.md#authorization
