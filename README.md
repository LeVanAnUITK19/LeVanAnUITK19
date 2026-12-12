# Le Van An

**Software Engineering Student | Full-Stack Mobile Developer | AWS Certified | DevOps & Cloud Engineering**

I am seeking a **DevOps or Cloud Engineering internship** in Ho Chi Minh City. I build projects in infrastructure automation, CI/CD, observability and site reliability engineering (SRE), alongside Flutter apps and backend services.

**Education** · Bachelor of Software Engineering, University of Information Technology (VNU-HCM), 2024–2028

[LinkedIn](https://www.linkedin.com/in/levanan19) · [University email](mailto:24520051@gm.uit.edu.vn)

## Featured projects

### 1. TrekViet · Microservices and cloud infrastructure design

[Backend repository](https://github.com/LeVanAnUITK19/Backend-TrekVN) · [Google Play](https://play.google.com/store/apps/details?id=com.trekviet.app&hl=vi)

TrekViet supports hiking discovery and trip tracking. Its gateway routes requests to authentication, trekking, check-in, community and Python agent services. The backend repository includes Docker builds, service-specific CI, observability configuration and Terraform for a proposed single-host AWS environment.

<details>
<summary>Architecture and Android screenshots</summary>

```mermaid
flowchart TD
    Client[Mobile and web clients] --> Gateway[API gateway]
    Gateway --> Auth[Auth service]
    Gateway --> Trekking[Trekking service]
    Gateway --> CheckIn[Check-in service]
    Gateway --> Community[Community service]
    Gateway --> Agent[Python agent service]
```

<a href="https://play.google.com/store/apps/details?id=com.trekviet.app&amp;hl=vi"><img src="https://play-lh.googleusercontent.com/pcsb/AEecphblJufiaJE6xnzUQVDxxAeRtsoqiZinWqleStKw8dectvfahv3LDIB54m6aDL8TcnhaEh5l30kX9ykTBq15P5egg2PWKJM=w526-h296" width="185" alt="TrekViet Android screenshot from Google Play"> <img src="https://play-lh.googleusercontent.com/pcsb/AEecphbd4Q8e_sfsUoBdmxdB_IaXvjuOLKIEYYEvbs7lvVXr2rNHGcdgT4joibeO3b-dqCQrM7WCmxU-54kRvGLh8yUXHcxaUB7h=w526-h296" width="185" alt="Second TrekViet Android screenshot from Google Play">
<br>
<img src="assets/trekviet/trail-details.webp" width="185" alt="TrekViet trail details screen"> <img src="assets/trekviet/gps-navigation.webp" width="185" alt="TrekViet outdoor GPS navigation screen"> <img src="assets/trekviet/community.webp" width="185" alt="TrekViet community screen"></a>

</details>

### 2. XSMN · Full-stack mobile, DevOps and performance engineering

[Repository](https://github.com/LeVanAnUITK19/XSMN) · [Google Play](https://play.google.com/store/apps/details?id=com.myapp.kqxs.miennam&hl=vi) · [API request flow](https://github.com/LeVanAnUITK19/XSMN/blob/main/docs/request_flow.png)

XSMN collects, synchronizes and serves Southern Vietnam lottery results to a Flutter app. The project brings together mobile development, backend delivery, caching, observability and performance testing.

| Engineering area | Implementation |
| --- | --- |
| Full-stack mobile | Flutter client and a Node.js/Express REST API backed by MongoDB |
| Request performance | Redis cache-aside and HTTP cache headers. The k6 script references a Cloudflare Worker. Deployed edge cache rules and hit rates have yet to be verified. |
| Automated ingestion | Scheduled GitHub Actions and a crawler collect results, validate data and submit updates to the API |
| Software delivery | Docker, Docker Compose and GitHub Actions CI/CD |
| Observability and load testing | Prometheus metrics, Grafana dashboards and k6 normal, stress and spike workloads |

**Measurement status** · Benchmark figures are pending verification against raw runs with a recorded workload, environment and cache state.

<details>
<summary>Architecture and Android screenshots</summary>

```mermaid
flowchart TD
    App[Flutter Android app] --> API[Express REST API]
    Crawler[Scheduled results crawler] --> API
    API --> Cache[Redis cache]
    API -->|Cache miss| Database[MongoDB]
    Prometheus -->|Scrapes metrics| API
    Grafana --> Prometheus
```

<a href="https://play.google.com/store/apps/details?id=com.myapp.kqxs.miennam&amp;hl=vi"><img src="https://play-lh.googleusercontent.com/TjlcUn_IBcCLDrJ_5QywJw5810v0Rb593K4fEF0oOs15JRn8SROcJfh_EufvYXJgdb40QgmfIxGPNV3fhw3u=w526-h296" width="185" alt="XSMN Android screenshot from Google Play"> <img src="https://play-lh.googleusercontent.com/fljvPOpx4__kPClOjTbW-Sk8afbSVyC6ibezO_veYPSf-7QNrDaMfVSkze3yv2cZ3KG13wTtwf2E3c0PPOgwFQY=w526-h296" width="185" alt="Second XSMN Android screenshot from Google Play"></a>

</details>

### 3. OpsPilot AI · AIOps, SRE and infrastructure automation

[Repository](https://github.com/LeVanAnUITK19/OpsPilot-AI) · [Release rehearsal and benchmarks](https://github.com/LeVanAnUITK19/OpsPilot-AI/blob/main/docs/PORTFOLIO.md) · [Milestone evidence](https://github.com/LeVanAnUITK19/OpsPilot-AI/blob/main/PLANS.md) · [GitHub Actions run](https://github.com/LeVanAnUITK19/OpsPilot-AI/actions/runs/48939091186)

OpsPilot AI is an infrastructure operations platform for incident triage and performance analysis. A LangGraph AI agent investigates alerts using scoped Kubernetes, Prometheus and Loki evidence. Operators can request a policy-scoped sandbox restart, obtain independent approval, verify workload readiness and export an auditable incident report.

- **Infrastructure and observability** · Docker Compose and Helm packaging, Kubernetes discovery, Alertmanager ingestion and environment-scoped telemetry.
- **Security and delivery** · Role-based access control, independent approvals, audit records, and GitHub Actions with Trivy repository and image checks.
- **Performance engineering** · A bounded k6 sandbox, cache/CDN analytics and scaling observations. Stack includes React, TypeScript, FastAPI, PostgreSQL, Redis and LangGraph.

<details>
<summary>Architecture, release evidence and screenshots</summary>

```mermaid
flowchart TD
    Operator[React console] --> API[FastAPI]
    Alert[Alertmanager] --> API
    API --> DB[PostgreSQL and Redis]
    API --> Agent[LangGraph investigation worker]
    Agent --> Evidence[Kubernetes, Prometheus and Loki]
    API --> Approval[Independent approval]
    Approval --> Restart[Sandbox restart]
    Restart --> Verify[Readiness verification]
```

| Evidence | Observed result | Scope |
| --- | --- | --- |
| k6 authenticated incident list | **127.92 ms p95** on local WSL and **48.26 ms p95** on a GitHub-hosted runner | 20 viewer sessions and 240 HTTP 200 responses per run. Host environments differ. |
| Root cause assessment | **20/20** expected outcomes, including **5** inconclusive cases | Curated synthetic evaluation of the deterministic assessor. |
| Release rehearsal | Approved sandbox restart and readiness verification | Disposable k3d/K3s and Docker Compose fixtures. |

The linked CI run passed the release rehearsal and security scans. Its separate connector provider job failed. Live cloud integrations and production behavior remain unverified.

<a href="https://github.com/LeVanAnUITK19/OpsPilot-AI/blob/main/assets/portfolio/01-incident-timeline.png"><img src="https://raw.githubusercontent.com/LeVanAnUITK19/OpsPilot-AI/main/assets/portfolio/01-incident-timeline.png" width="350" alt="OpsPilot AI incident timeline from the release rehearsal"></a>
<a href="https://github.com/LeVanAnUITK19/OpsPilot-AI/blob/main/assets/portfolio/03-verification.png"><img src="https://raw.githubusercontent.com/LeVanAnUITK19/OpsPilot-AI/main/assets/portfolio/03-verification.png" width="350" alt="OpsPilot AI workload readiness verification from the release rehearsal"></a>

</details>

## Supporting projects

- [Nông Sản Việt](https://github.com/LeVanAnUITK19/GiaNongSan-App) — Agricultural price tracking and local farm records with Flutter, SQLite and a Node.js market data API.
- **Quản Lý Mùa Vụ** — Offline Flutter and SQLite app for crop seasons, agricultural diaries, expenses, sales and backup and restore. Source is currently private.
- [Vietnam Fuel Prices](https://github.com/LeVanAnUITK19/XangDau-APP) — Flutter app for fuel prices, price history and trip cost estimates.
- [TrekViet admin portal](https://github.com/LeVanAnUITK19/web-admin-TrekVN) — React and TypeScript administration interface.

## Technology stack

| Area | Tools and practices |
| --- | --- |
| Full-stack mobile | Flutter, Dart, Android, SQLite, REST integrations |
| Backend engineering | Node.js, Express, Fastify, MongoDB, Redis |
| Web development | React, TypeScript, Vite |
| DevOps and cloud | Docker, Docker Compose, Kubernetes (K3s), Helm, GitHub Actions, Terraform, Trivy |
| Observability and performance | Prometheus, Grafana, Loki, Alertmanager, k6 |
| AIOps and backend | Python, FastAPI, LangGraph, PostgreSQL, Redis |

**Currently learning** · Operating services on AWS, K3s deployments and GitOps with Argo CD.

## Certifications

| [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/766c74ad-a42d-4de8-b6ff-bc0137223816/public_url) | [AWS Certified Cloud Practitioner](https://www.credly.com/badges/819ac2c0-e834-4afe-9f57-67d1991d3abb/public_url) |
| :---: | :---: |
| <a href="https://www.credly.com/badges/766c74ad-a42d-4de8-b6ff-bc0137223816/public_url"><img src="https://images.credly.com/images/0e284c3f-5164-4b21-8660-0d84737941bc/linkedin_thumb_image.png" width="96" alt="AWS Solutions Architect – Associate badge"></a> | <a href="https://www.credly.com/badges/819ac2c0-e834-4afe-9f57-67d1991d3abb/public_url"><img src="https://images.credly.com/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/linkedin_thumb_image.png" width="96" alt="AWS Cloud Practitioner badge"></a> |

[Software Deployment with Scrum — Axon Active](https://verified.sertifier.com/en/verify/28261371711236/)
