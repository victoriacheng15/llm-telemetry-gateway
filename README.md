# LLM Telemetry Gateway

A self-hosted AI gateway that protects personal information before it reaches a language model.

Built with Go, Python, and Kubernetes, the platform combines privacy enforcement, real-time observability, and AI-assisted diagnostics to explore the operational challenges of running AI infrastructure.

![Go](https://img.shields.io/badge/Go-00ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB.svg?style=for-the-badge&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7.svg?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C.svg?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000.svg?style=for-the-badge&logo=ollama&logoColor=white)
![Chaos Mesh](https://img.shields.io/badge/Chaos%20Mesh-172D73.svg?style=for-the-badge)

## The problem

Users can unintentionally include sensitive personal information in AI prompts. Without a protective layer, that information is sent directly to the language model.

This gateway automatically detects and redacts supported personal information before inference, without requiring users to change how they interact with the model.

## How it works

```mermaid
flowchart TD
    A["User Prompt<br/>My SSN is 123-45-6789"]
    B["Go Gateway"]
    C["Python Privacy Filter"]
    D["Redacted Prompt<br/>My SSN is [REDACTED_SSN]"]
    E["Local LLM · Ollama"]
    F["Request Rejected"]

    A --> B
    B --> C
    C -->|Redaction successful| D
    D --> E
    C -->|Filter unavailable| F

    style A fill:#fee2e2,stroke:#ef4444,color:#991b1b
    style D fill:#dcfce7,stroke:#22c55e,color:#166534
    style F fill:#fee2e2,stroke:#ef4444,color:#991b1b
```

The gateway supports automatic redaction of US Social Security Numbers, Canadian Social Insurance Numbers, and 16-digit credit card numbers in supported formats.

**Privacy takes priority over availability.** If the redaction service becomes unavailable, the gateway rejects the request to prevent unfiltered prompts from reaching the model.

## Beyond privacy

- **Observability** — Monitor request latency, estimated token usage, and infrastructure health through Grafana.
- **AI-assisted diagnostics** — Analyze infrastructure anomalies using a locally hosted language model.
- **Chaos engineering** — Simulate network delays and resource pressure to evaluate platform resilience.
- **Infrastructure automation** — Provision and manage a reproducible Kubernetes environment.

## Architecture

![LLM Telemetry Gateway Architecture](./docs/assets/architecture.png)

[Explore the technical documentation →](./docs/README.md)
