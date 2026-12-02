# ADR 001: Online Boutique, Azure then GCP then AWS

## Status
Accepted (Dec 2026)

## Context
Goal: hands-on multi-cloud architecture practice. Project 1 (Bank of Anthos) covered deploy + monitoring on 3 clouds.
Project 2 (Gitea) covered managed DB, storage, vault and workload identity on Azure.

## Decision
- App: Google Online Boutique (11 microservices, gRPC, Redis cart, load generator).
- Order: kind first (free), then Azure, GCP, AWS. AWS last because the new account is currently blocked by an SCP.
- Portable layer (same on every cloud): app manifests, Argo CD, Istio, Kyverno, monitoring.
- Cloud layer (differs): network, identity, secrets, registry, managed Redis, DNS, ingress.

## Consequences
- Each cloud ends with a "same idea, different service" comparison table.
- Capstone idea: DNS failover between two clouds.
- Each session ends with destroy + verify clean.
