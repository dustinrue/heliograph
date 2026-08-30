# Kubernetes deployment example

Plain manifests (bundled as a `kustomization.yaml`, but every file also works
with a plain `kubectl apply -f`) for running Heliograph on Kubernetes with a
dedicated TimescaleDB — extracted from a real GitOps (Flux CD) deployment and
genericized. Unlike the [Docker Compose examples](../) one directory up, this
is one way to do it, not an official, maintained deployment path — read
through the files and adjust anything that doesn't match your cluster before
applying.

## What's here

| File | Purpose |
|---|---|
| `namespace.yaml` | the `heliograph` namespace |
| `secret.example.yaml` | **documentation only** — real secrets are created out-of-band, see below |
| `timescaledb-{pvc,deployment,service}.yaml` | a dedicated TimescaleDB instance for this app |
| `config-configmap.yaml` | the YAML target tree — see [`../../docs/alerting.md`](../../docs/alerting.md) for the `alerts:` block |
| `deployment.yaml` | the `smoked` collector itself |
| `service.yaml` | the dashboard/API, ClusterIP on port 80 → `:8087` |
| `ingress.yaml` | example only — put real access control in front (see the file's comments) |
| `service-agent-nodeport.yaml` / `service-agent-loadbalancer.yaml` | **pick one** — exposes the federation agent mTLS listener; see below |

## Setup

1. Create the real secret before applying anything that references it (`deployment.yaml`
   and `timescaledb-deployment.yaml` both read from it) — see the instructions in
   `secret.example.yaml`. It's deliberately not part of `kustomization.yaml`.
2. Edit `timescaledb-pvc.yaml`'s `storageClassName` for your cluster.
3. Edit `ingress.yaml` (or delete it and expose `service.yaml` your own way) — the
   dashboard is unauthenticated, so this is the layer that actually gates access.
4. Decide whether you need federation (remote `smoke-agent` vantages) at all. If not,
   drop the `SMOKED_AGENT_ADDR`/`SMOKED_AGENT_HOSTNAME` env vars from `deployment.yaml`
   and remove `service-agent-nodeport.yaml` from `kustomization.yaml`. If yes, see below.
5. `kubectl apply -k .` (or `kubectl apply -f <each file>` individually).

Once it's up, manage real monitoring targets from the admin UI's Config tab
(`SMOKED_ADMIN_PASSWORD` in the secret) rather than editing the ConfigMap —
`config-configmap.yaml` intentionally ships just one harmless loopback
placeholder target (smoked refuses to start with zero targets defined at all).

## Federation agent access: two methods, one caveat

Exposing `smoked`'s dedicated mTLS listener (`:8443`, for remote `smoke-agent`
vantages — see [`../../docs/federation.md`](../../docs/federation.md)) to the
internet needs a Service, and there are two reasonable choices with a real
tradeoff between them:

- **`service-agent-loadbalancer.yaml`** (`type: LoadBalancer`) — the more
  "normal" Kubernetes-native choice, giving the listener its own stable IP.
  Works great if your LoadBalancer implementation's IP is something you can
  actually route to from outside the cluster — e.g. the remote vantage is on
  your own network/VPN, or your router/firewall lets you port-forward to an
  arbitrary IP.
- **`service-agent-nodeport.yaml`** (`type: NodePort`) — exposes the listener
  on every node's own real IP instead of a virtual one.

**Why both exist here:** in the deployment this was extracted from, the
LoadBalancer approach (MetalLB) didn't work — a typical consumer router's
port-forwarding UI only lets you choose a destination from its DHCP client
list, and a MetalLB (or any ARP-announced) LoadBalancer VIP never DHCPs, so it
never shows up as a selectable target. Switching to NodePort fixed it: every
cluster node already has a real, DHCP'd IP the router's UI can target, and
kube-proxy forwards from there to wherever the pod actually is (so the router
rule survives the pod being rescheduled).

If your router (or firewall) *can* forward to an arbitrary IP, prefer
`service-agent-loadbalancer.yaml` — it's the more idiomatic choice. Reach for
`service-agent-nodeport.yaml` if you hit the same DHCP-list limitation.
Either way, `SMOKED_AGENT_HOSTNAME` in `deployment.yaml` must match whatever
hostname/IP the remote agent will actually connect to.
