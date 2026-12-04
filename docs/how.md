---
description: How a tacplus fleet works, hop by hop. Identity and tokens, routing to a tenant's instance, where state lives, how a cluster comes up.
---

# How a fleet works

A fleet is a set of generated services running together on one Kubernetes
cluster under one trust domain, deployed from a pipeline. This page follows the
four things every fleet does: give each service an identity, route a call,
keep state, and come up from nothing. The repositories named here are
described in [The pieces](pieces.md).

```mermaid
flowchart TB
  subgraph edge [Edge]
    gw[gateway]
    oauth[oauth]
  end
  subgraph control [Control plane]
    kernel[kernel]
    opa[opa]
  end
  subgraph data [Data plane]
    bus[eventbus]
    stratum[stratum]
    blob[blobstore]
  end
  subgraph yours [Your services]
    a[service A]
    b[service B, per tenant]
  end
  user([user]) --> gw
  gw --> a
  gw --> b
  gw --> oauth
  oauth --> kernel
  kernel --> opa
  a --> kernel
  b --> kernel
  a --> bus
  b --> bus
  bus --> stratum
  a --> blob
  pipe[[deployment pipeline]] -. system config, certificate .-> kernel
  kernel -. gateway config, certificate .-> gw
```

## 1. Identity and tokens

Every principal in a fleet has a SPIFFE identity under the fleet's trust
domain, and the identity is derived from the token's claims, never carried
loose. The layout is fixed:

| Who | Identity |
|---|---|
| A shared service | `spiffe://<td>/system[/<location>...]/services/<name>` |
| A tenant's instance of a service | `spiffe://<td>/tenants/<tid>/services/<name>` |
| A user inside a tenant | `spiffe://<td>/tenants/<tenant>/users/<user>` |
| A user outside every tenant | `spiffe://<td>/users/<xid>` |
| A workload a service spawned | the parent's identity plus `/workloads/<name>` |

**The kernel is the one token authority.** It signs every service-to-service
and client-to-service token and issues ordinary service TLS certificates.
Nothing else in the fleet holds a signing key; oauth, for example, has none.

**A service bootstraps from its Kubernetes identity.** At start, the generated
ServiceManager reads the pod's projected service-account token and presents
it to the kernel. The kernel verifies it with the Kubernetes TokenReview API,
maps the namespace and service account to a registered delegate, and mints a
refresh token and an access token. When the service needs to call another
service, it exchanges the refresh token for an access token with that
service's audience. All of this is generated; the handler never sees a token.

**The kernel's own certificate comes from the deploy.** Before the kernel can
mint anything it needs a certificate. The operator signs it under the cluster
CA when it renders the deployment, from PKI material the pipeline keeps, and
delivers it as part of the kernel's configuration. Nothing in the running
fleet signs a kernel certificate.

**Users come in through oauth.** oauth is the only service that validates
tokens not issued by the kernel. It brokers the login with the identity
provider, then asks the kernel to mint the user's token. The kernel asks opa to
turn the provider's claims into entitlements before it signs. Clients that
exist before any tenant does use a credential pair the operator renders into
the kernel's bootstrap config.

**Authorization is in the proto.** Each rpc's annotations say which principal
type may call it, whether it is exposed to users or only to services, and
which field names the tenant it is scoped to. The generated server wrapper
enforces that before the handler runs. A service that calls another must
declare the dependency, and the fleet build stamps each service's allowed
caller list from what the fleet actually contains.

## 2. Routing a call

**The gateway is the edge.** It terminates TLS, speaks REST and gRPC, and
proxies to the services behind it. For every message it extracts the frame,
deserializes it, validates it against the same annotations the server will
check, verifies the token and that its audience matches the target, records a
trace, and forwards the bytes. The REST side is generated: the gateway's
routes table comes out of the same compile as the services. Backend
connections use mTLS with the cluster CAs, bootstrap and the live ones the
kernel publishes.

**It knows where every instance is from the kernel.** The gateway watches the
kernel's service-health state and keeps a live map of healthy endpoints. A
request is matched against the routes table, or falls back to routing by
SPIFFE path. Nothing is configured by hand when a service scales.

**A tenant-owned service is routed by a field of the request.** Some services
run once per tenant. Every tenant has an id, its tid: eight characters, minted
by the kernel. The operator deploys a tenant's instance as `<service>-<tid>`,
and the instance's SPIFFE identity carries that tid. Each rpc of such a service
declares a route field, and a call names its target tenant there, by tid. The
gateway sends the call to that tenant's instance; a call with no tid in the
field is refused, never guessed from the caller's token. The instance then
checks at its own door that the caller belongs to its tenant: the caller's
tenant is the `tid` claim the kernel stamped in its token. [tenantecho](https://github.com/tacplus-dev/tenantecho) exists
to prove this: its reply names the tenant that served it and the tenant that
called, and a mismatch is visible in the response.

**The public certificate arrives with the configuration.** The fleet does not
obtain certificates. The deployment's pipeline checks the certificate on every
run and, when it is missing or due for renewal, obtains a new one as a step of
its own (from Let's Encrypt over DNS-01, say, or one signed by someone else).
The certificate is part of the gateway's configuration in the system config
the pipeline deploys. The kernel delivers a new config through its refresh,
and every gateway swaps the certificate without a restart.

## 3. State

There are three kinds of state in a fleet, and a service declares which kind
each piece of its state is.

**Live state is hosted in the kernel.** A state root labelled `kernel` lives in
the kernel's in-memory cluster, behind generated get, set and watch services.
Service configuration, service health, the policy state opa reads: all of it
is here, and every reader watches rather than polls. The kernel holds no user data and does no durability beyond
its own identity snapshot and lock log. It is the fleet's working memory, not
its disk.

**Durable records go through the event bus into stratum.** A record type
declared in a proto gets a topic. A service writes a record by publishing it;
there is no write rpc, because stratum subscribes to every record topic and
stores what arrives. Records are event-sourced and the read plane is
read-only. Stratum keeps them with three durability legs: in-memory
replication, the writers' own volumes with a redo log and checkpoints, and the
event log itself. Reads go through a generated query plane, and a service may
read only the rows it declared it may read. The bus is embedded Kafka in KRaft
mode; it takes no client connections, every publish and subscribe is a
generated, authenticated call.

**Bytes go to the blob store.** Content-addressed, mirrored across two pods
with their own volumes, uploaded and fetched over paths the gateway proxies,
with the metadata kept as stratum records.

**System config comes from the pipeline; tenant config is state.** The
deployment's configuration, every service's settings, pins, trust material
and certificate, comes only from the deployment's pipeline. It is held in
kernel state, and nothing in the platform can write it: a change is a new
config the pipeline deploys. A tenant's configuration is the other way round.
It is durable state held in the deployment, in that tenant's own kernel state
and its own stratum, and it changes through typed, authorized writes, each a
new version. Ideally a tenant manages it with a pipeline too, but that is not
required, because not every tenant is technical.

## 4. Standing up a cluster

**A service is generated alone; a fleet is declared in a deployment repo.** Each
service compiles in its own repository against its own proto, the system
contract and the protos of its declared dependencies. A fleet is one
`fleet.yaml` in a deployment repository: the registries it trusts, the
tacplus version floor, and for each service the repository that implements it.

**`tacplus fleet build` resolves the fleet.** It unions the registries, resolves
every service's implementation at its version, checks that every dependency
of every service is present, merges all the protos into one tree, stamps the
caller lists, runs the whole-fleet checks, and writes `fleet.lock`: the exact
commit of every registry and service. Service binaries are not built here;
each builds in its own repository from the lock's commit.

**The operator renders the cluster.** The operator is a library a deployment
repository builds its own operator from, against its own merged protos, so the
binary knows exactly the services its fleet runs. It generates Helm charts for
every service and either applies them to a live cluster or writes them to
disk. Its inputs are an `operator.yaml` with the topology, FQDN, tenants,
optional services and root credential pairs, and a `crypto.yaml` with the PKI
material that is never committed. It reads the kernel's tenant records and
renders a per-tenant instance of every tenant-owned service.

**The pipeline deploys; the boot order follows the identity story.** The
deployment's pipeline obtains or renews the public certificate if it is due,
and hands the operator the configuration, certificate included, to apply. The
kernel comes up with the certificate the operator signed for it and starts
hosting state and every service's configuration. Every other service bootstraps through its generated
ServiceManager against the kernel, obtains its tokens and TLS, and registers
its health. The gateway watches that health and starts routing.

[Run a fleet](run.md) does this on a disposable cluster.
