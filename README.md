# Mohammad Afraz

**Senior DevOps · Site Reliability · Platform Engineering**

DevOps/SRE engineer with 5+ years of experience supporting cloud-native
infrastructure, Kubernetes platforms and production operations. My focus is building
reliable, repeatable delivery systems with infrastructure as code, observability
and operational automation.

## Engineering focus

| Area | Tools and practices |
|---|---|
| Cloud infrastructure | AWS, Azure, GCP; multi-AZ architecture and disaster recovery |
| Kubernetes & networking | EKS, AKS, Docker, Helm, Kustomize, Istio, mTLS |
| Infrastructure as code | Terraform, OpenTofu, GitOps |
| Delivery | Argo CD, Jenkins, GitHub Actions, GitLab CI |
| Reliability | SLI/SLO, error budgets, incident response, on-call, post-incident reviews |
| Observability | Datadog, Prometheus, Grafana, ELK, CloudWatch |
| Automation | Python, Bash, Linux |

## Selected projects

| Project | Focus | Validation |
|---|---|---|
| [Kube-Triage](https://github.com/mohammadafraz012/kube-triage) | Read-only Kubernetes incident diagnostics with prioritized findings and offline fixtures | [![CI](https://github.com/mohammadafraz012/kube-triage/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/kube-triage/actions/workflows/ci.yml) |
| [SLO Control Plane](https://github.com/mohammadafraz012/slo-control-plane) | Availability SLO-as-code, multi-window burn-rate alerts, Grafana dashboards and Kubernetes manifests | [![CI](https://github.com/mohammadafraz012/slo-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/slo-control-plane/actions/workflows/ci.yml) |
| [AI Incident Commander](https://github.com/mohammadafraz012/ai-incident-commander) | Evidence-constrained AIOps: incident correlation, model-assisted hypothesis ranking, runbooks and human review | [![CI](https://github.com/mohammadafraz012/ai-incident-commander/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/ai-incident-commander/actions/workflows/ci.yml) |
| [LLMOps Inference Platform](https://github.com/mohammadafraz012/llmops-inference-platform) | AI inference reliability: bounded admission, GPU/vLLM profiles, Prometheus, KEDA, Helm and GitOps | [![CI](https://github.com/mohammadafraz012/llmops-inference-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/llmops-inference-platform/actions/workflows/ci.yml) |
| [Resilient Cloud Platform](https://github.com/mohammadafraz012/resilient-cloud-platform) | Multi-region EKS, reusable OpenTofu modules, GitOps, RTO/RPO simulation and recovery safeguards | [![CI](https://github.com/mohammadafraz012/resilient-cloud-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/resilient-cloud-platform/actions/workflows/ci.yml) |
| [Cloud Cost Intelligence](https://github.com/mohammadafraz012/cloud-cost-intelligence) | Reliability-aware FinOps: workload demand estimation, safe rightsizing, capacity modeling and reproducible benchmarks | [![CI](https://github.com/mohammadafraz012/cloud-cost-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/mohammadafraz012/cloud-cost-intelligence/actions/workflows/ci.yml) |

These personal reference implementations use synthetic data and document their
operational assumptions, validation and limitations. They are separate from
employer infrastructure.

## Engineering principles

- Prefer reproducible infrastructure and reviewed, version-controlled changes.
- Measure service reliability from the customer's perspective.
- Automate routine operations while retaining safeguards for production changes.
- Treat observability, security and incident readiness as platform requirements.
- Document technical trade-offs and validate assumptions before production rollout.
