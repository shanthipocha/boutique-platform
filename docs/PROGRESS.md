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

## Stage 3 so far: Istio on kind (Dec 2026)
- Istio 1.30.8 (base, istiod, gateway) installed via Argo CD app-of-apps with sync waves. istiod ~42Mi, gateway ~27Mi.
- istiod OutOfSync fixed: ignoreDifferences on the validating webhook (failurePolicy, caBundle are injected at runtime).
- Sidecar injection via namespace label in git (istio-injection=enabled); pods need a restart to get sidecars; all 12 pods 2/2.
- Strict mTLS: PeerAuthentication in deploy/base. Test: outsider pod in a no-mesh namespace got HTTP 200 before, HTTP 000 (curl exit 56) after. Loadgenerator inside the mesh: 0 failures over 901 requests.
- Latency: median ~15ms before mesh, ~39ms after (sidecar hops + laptop load). Early average inflated by warm-up.
- Lessons: kubectl run --rm can lose output (use a long-lived pod + exec); Argo CD ignoreDifferences for webhooks; label namespaces in git or selfHeal reverts them.
- Next: ingress Gateway + VirtualService, canary weights, fault injection, then Kyverno, network policies, HPA.

## Istio ingress on kind (Dec 2026)
- Gateway selector is `istio: gateway` (checked on the real gateway pod labels; Google's istio-manifests.yaml likely uses a different one).
- deploy/base/gateway.yaml: Gateway (port 80, hosts *) + VirtualService / -> frontend. Same on every cloud; only the front door differs.
- Verified: curl via gateway port-forward (8082) = HTTP 200, checkout works. Gateway in boutique ns selects pods in istio-ingress fine.
- Next: canary (frontend v1/v2 with DestinationRule subsets and 90/10 weights), fault injection, Kyverno, network policies, HPA.

## Canary and fault injection on kind (Dec 2026)
- frontend-v2 (copy of frontend, version=v2) + original patched to version=v1; DestinationRule subsets v1/v2; VirtualService weights.
- 100 requests at 90/10: 87 v1, 13 v2. At 50/50: 54/46. After git revert back to 90/10: 85/15 (pod name in the page footer identifies the version).
- Weights changed and rolled back through git (Argo CD delivers). Original pod restarts when the version label is added.
- Fault injection (2s delay on 50% of productcatalogservice calls, in deploy/overlays/kind): product page avg 35 ms -> 7.6 s, max 14 s; back to 40 ms after revert.
- Adding a 1s timeout on the same route did NOT help (avg 6.3 s, max 12 s, all HTTP 200): injected delay seems to happen before the timeout timer. To test timeouts, slow the backend itself.
- Lessons: git add -A can sweep in unrelated files; check git status first and run git log before git revert HEAD. A kustomize file not listed in resources is ignored.
- Gap: weights are shifted by hand. Automated analysis (Argo Rollouts/Flagger) needs metrics first.

## Kyverno on kind (Dec 2026)
- Kyverno chart 3.10.0 (app v1.20.0) via Argo CD, wave 3, ServerSideApply, 1 replica per controller. ~117 MiB total.
- Kyverno v1.20 REJECTS legacy kyverno.io/v1 ClusterPolicy (create/update denied). Use policies.kyverno.io/v1 ValidatingPolicy (CEL).
- Policies in platform/kyverno/policies.yaml (Audit): disallow-latest-tag, require-resource-limits, scoped to boutique via namespaceSelector. Delivered by kyverno-policies app (wave 4).
- Policy reports live in policyreports (wgpolicyk8s.io/v1alpha2). Existing Boutique resources passed both (see counts below).
- Negative test: bad-pod (nginx:latest, no limits) should FAIL both; result recorded below.
- Next: switch one policy to Deny and show a bad Deployment is refused, then network policies and HPA.
- Audit results: existing boutique resources: <paste the "reports" line here>. Negative test: bad-pod failed BOTH policies (disallow-latest-tag fail, require-resource-limits fail), so the CEL rules work.
