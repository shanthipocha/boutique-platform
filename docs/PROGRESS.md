# Online Boutique multi-cloud: progress

Order: Azure, then GCP, then AWS. Local (kind) first.

## Stages
- [x] 1. Plan, repo, ADR 001
- [ ] 2. kind + Argo CD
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
