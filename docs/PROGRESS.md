# Online Boutique multi-cloud: progress

Order: Azure, then GCP, then AWS. Local (kind) first.

## Stages
- [x] 1. Plan, repo, ADR 001
- [x] 2. kind + Argo CD
- [ ] 3. Istio, Kyverno, HPA
- [ ] 4. Azure Terraform
- [ ] 5. CI/CD with OIDC
- [ ] 6. Observability, alerts, failure drill
- [ ] 7. Backup and DR
- [ ] 8. Destroy, runbook
- [ ] 9. GCP, then AWS

## Stage 2 so far (kind, Dec 2026)
- Own cluster: kind-boutique.
- Release v0.10.7: use release/kubernetes-manifests.yaml (kubernetes-manifests/ is the dev copy with placeholder image names).
- Images: us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/*:v0.10.7, all pullable. docker manifest inspect cannot check tag+digest refs.
- Deployed via kustomize: deploy/base + deploy/overlays/kind. 12 pods, ~300 MiB. Order flow tested; loadgenerator 0% failures.
- Lesson: kubectl context is shared by every terminal; check it before anything that changes state.
- Next: Argo CD (GitOps), then Istio, Kyverno, HPA.

## Argo CD on kind (Dec 2026)
- Chart argo-cd 10.20.4 (app v3.6.4), dex + notifications off, server.insecure for port-forward. Chart downloaded with helm pull (IPv6 sysctl first).
- Application boutique-kind: auto sync, prune, selfHeal, source deploy/overlays/kind on main.
- kind overlay deletes frontend-external (LoadBalancer stays Progressing on kind).
- Verified: GitOps loop (push, cluster follows). Drift test (deleted cartservice, Argo CD recreated it), GitOps scale (frontend 1 to 2 via git) and rollback (git revert) all verified.
- Gap: the Application itself was applied with kubectl (bootstrap); app-of-apps later.

## Stage 3 pre-checks: Istio (Dec 2026)
- Pin istio/base, istio/istiod, istio/gateway all to 1.30.8. Images: registry.istio.io/release/pilot:1.30.8 and proxyv2:1.30.8 both pullable.
- helm search repo takes ONE term (two names returned nothing).
- Target flow: DNS -> cloud LB -> Istio ingress gateway -> Gateway/VirtualService -> k8s Services -> pods (app + sidecar).
- Cloud-specific: LB, DNS, TLS certs, registry, managed Redis, secrets, identity. Portable: Helm, Istio, Argo CD, canary weights, monitoring.
- Plan: install base -> istiod -> gateway via Argo CD (sync waves), inject sidecars in boutique, strict mTLS + prove a non-mesh pod is refused, canary weights, fault injection.
- Optional later: Argo Rollouts for automated canary (read its Istio docs first).
