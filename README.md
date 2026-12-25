# Oleksandr (Lex) Svirskyi

**AI Systems & Platform Architect | Systems Engineer**

Kyiv, Ukraine (Remote) · [nsproject.space](https://nsproject.space) · [LinkedIn](https://www.linkedin.com/in/insidebeside) · [architect@nsproject.space](mailto:architect@nsproject.space)

Systems architect and engineer working in production IT since 2017. I design and build self-hosted AI infrastructure, GPU inference stacks, and distributed systems for regulated and data-resident environments. My core focus is the boundary between probabilistic models and deterministic business processes: strict validation, explicit write gates, bounded failure modes, and predictable degradation paths.

---

## Systems Architecture Vertical

```mermaid
flowchart LR
  subgraph L1["Database Internals"]
    DB1["PostgreSQL / pgvector"]
    DB2["C numerical stability & indexing"]
  end

  subgraph L2["Inference Runtime"]
    INF1["vLLM / CUDA / Quantization"]
    INF2["Kernel & KV-cache profiling"]
  end

  subgraph L3["Platform Control Plane"]
    PLT1["Kubernetes / FluxCD / Cilium"]
    PLT2["Zero-trust GitOps & Kyverno"]
  end

  subgraph OUT["Deterministic Boundary"]
    DET["Write gates, validation,<br/>bounded degradation"]
  end

  L1 --> OUT
  L2 --> OUT
  L3 --> OUT
```

---

## Selected Engineering Proof

| Domain | Proof of Work | Engineering Scope |
| --- | --- | --- |
| **Inference Systems & CUDA Research** | [`vllm-quant-breakpoint-bench`](https://github.com/insidebeside/vllm-quant-breakpoint-bench) | Empirical root-cause analysis of vLLM quantization, KV-cache memory layout, and CUDA kernel behavior across Ampere and Blackwell GPUs (`A100`, `B200`, `RTX PRO 6000`), backed by raw JSONL telemetry, open-loop Poisson serving profiles, fail-closed integrity auditing, and SHA-256 provenance. |
| **AI Platform Engineering** | [`k8s-ai-gitops-blueprint`](https://github.com/insidebeside/k8s-ai-gitops-blueprint) | Reference progressive-activation GitOps platform on Kubernetes (`k0s`), FluxCD, Cilium/eBPF, CloudNativePG, Bitnami Sealed Secrets, enforceable Kyverno admission policies, default-deny NetworkPolicies, hardened fail-closed FastAPI services, and opt-in PostgreSQL and GPU/vLLM overlays. |
| **Database Internals & Open Source** | [`pgvector/pgvector#1105`](https://github.com/pgvector/pgvector/pull/1105) | Numerical stability fix for `float32` cosine similarity in PostgreSQL `pgvector` C internals (`vector` and `sparsevec`). Preserves the fast `float32` hot path while isolating overflow/underflow edge cases into a `double` precision fallback, verified with HNSW/IVFFlat regression tests and MPFR differential checks. |

---

## Architectural Principles

- **Probabilistic models do not mutate state directly:** Explicit schema validation, idempotency keys, and deterministic write gates sit between model output and business records.
- **Empirical profiling over benchmark folklore:** Performance claims require kernel-level root-cause evidence, raw request telemetry, and reproducible checksummed artifacts.
- **Fail-closed by default:** Integrity checks, network boundaries, admission policies, and readiness probes fail closed rather than silently passing degraded or unconfigured state.
- **Regulation as engineering constraints:** EU AI Act, DORA, NIS2, and GDPR map directly to concrete data-residency, auditability, supply-chain, and recovery controls.

---

## Technical Scope

| Domain | Stack & Engineering Focus |
| --- | --- |
| **GPU Inference & Runtime** | `vLLM`, `Triton`, `TGI`, CUDA kernel profiling, `AWQ`/`FP8`/`INT8` quantization, tensor parallelism, NVLink, KV-cache tuning, continuous batching, model routing |
| **Platform & Infrastructure** | `Kubernetes (k0s)`, `FluxCD`/GitOps, `Cilium`/eBPF/Hubble, `Kustomize`, `Helm`, `CloudNativePG`, Linux bare-metal & self-hosted clusters, `Prometheus`, `Grafana`, `Loki` |
| **Distributed Systems & Data** | `Temporal`, `PostgreSQL`, `pgvector`, `Qdrant`, `Kafka`, `RabbitMQ`, `Redis`, `MinIO`/S3, `Python`/`FastAPI`, `C#`/`.NET Core`, transactional outbox, bounded retries, write gates |
| **Security & Governance** | Zero Trust, default-deny NetworkPolicies, `Kyverno`/`OPA`, RBAC, Sealed Secrets, `SOPS`, SBOM/Cosign, EU AI Act, DORA, NIS2, GDPR |

---

## Track Record, Research & Credentials

- **Commercial AI & Distributed Backends (2019-2024):** Designed and delivered a commercial NDA AI, voice, and data platform (handed over to two client maintainers with 1+ year of production operation post-handover) and B2B FinTech event-driven backends.
- **Public Healthcare Infrastructure (2017-2019):** Led the regional technical implementation of Ukraine's national eHealth system across 16 healthcare sites (300+ staff).
- **Research & Responsible Disclosure:** Author of the *Digital Resilience Manifesto 2026* (123-page architecture guide mapping EU AI Act, DORA, NIS2, and GDPR to concrete engineering controls). Independently reproduced and responsibly disclosed an AI security vector through Google, the Ministry of Digital Transformation of Ukraine, and Cyber Police channels.
- **Credentials:** Microsoft Applied Skills: Secure AI Solutions in the Cloud (Nov 2026).
