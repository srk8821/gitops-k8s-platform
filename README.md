# gitops-k8s-platform

A GitOps-managed Kubernetes platform: the declarative source of truth for a self-hosted
cluster running a full enterprise-patterned application stack. [Argo CD](https://argo-cd.readthedocs.io/)
continuously reconciles the cluster to match this repository — no imperative `kubectl apply`
in day-to-day operation.

This is the **platform/deployment layer**. It mirrors the separation practiced in the
companion Azure repos ([`terraform-azure-aks`](../aks), [`bookstack-terraform`](../bookstack-terraform),
[`bookstack-kubernetes`](../bookstack-kubernetes)): infrastructure and application delivery
are distinct concerns in distinct repos.

## Cluster

- **k3s** — lightweight, CNCF-conformant Kubernetes, single always-on node
- **Traefik** (bundled with k3s) — ingress controller, host-based routing for all apps
- **Cloudflare Tunnel** — secure edge exposure for public apps, zero inbound ports opened
- **Pi-hole** (host-level) — split-horizon DNS for LAN-only internal apps under `*.corp.example.org` (`example.org` reserved for documentation by RFC 2606)
- **Argo CD** — GitOps control plane reconciling this repo

## Exposure model

| Tier | Apps | How it's reached |
|---|---|---|
| **Public** | Rocket.Chat, BookStack, OpenProject | Public `*.example.org` DNS + Cloudflare Tunnel route |
| **Private (LAN-only)** | Vault, Gitea, Terrakube, Jenkins, Argo CD | `*.corp.example.org`, resolved only by Pi-hole; **no** public DNS record, **no** tunnel route — genuinely unreachable off-network |

> All domains in this repo are neutral placeholders (`example.org` / `corp.example.org`). Real
> hostnames are supplied at deploy time and never committed.

Private apps can later be selectively shared with a specific external user via Cloudflare
Access (authenticated) or Tailscale (private mesh) without changing the app's manifests.

## Repository layout

```
apps/                 # one folder per application (the desired cluster state)
  hello/              # throwaway workload proving the GitOps sync loop
argocd/               # Argo CD Application objects (the "what to sync" definitions)
```

## Secrets

**No plaintext secrets are ever committed to this repo.** Manifests contain only
identifiers (hostnames, structure), never credentials. Real secrets are stored in
**HashiCorp Vault** and injected into the cluster at runtime — the same pattern used
with External Secrets Operator + Azure Key Vault in the companion AKS project.

## Bootstrap

Argo CD is installed once (imperatively), then everything else flows through Git:

```bash
# 1. edit argocd/hello-application.yaml — set your GitHub username in repoURL
# 2. apply the Application once by hand (bootstrap):
kubectl apply -f argocd/hello-application.yaml
# 3. Argo CD now watches apps/hello/ and keeps the cluster in sync automatically
```
