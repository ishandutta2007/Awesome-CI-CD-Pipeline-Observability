<div align="center">

<img src="assets/banner.svg" alt="Awesome CI/CD Pipeline Observability Banner" width="100%"/>

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-CI-CD-Pipeline-Observability?style=for-the-badge&color=gold)](https://github.com/ishandutta2007/Awesome-CI-CD-Pipeline-Observability/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-CI-CD-Pipeline-Observability?style=for-the-badge&color=blue)](https://github.com/ishandutta2007/Awesome-CI-CD-Pipeline-Observability/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome CI/CD Pipeline Observability



> 🌟 A curated directory of leading CI/CD Pipeline Observability platforms, flaky test & merge-queue analytics tools, Software Engineering Intelligence (SEI) suites, and open-source OpenTelemetry CI/CD trace exporters, DORA metrics platforms, and build observability engines.



---



## 📌 Overview



As AI coding assistants multiply pull request volume and parallelized test matrices, slow builds, runner queue starvation, and flaky tests have become major engineering bottlenecks. Modern **CI/CD Pipeline Observability** instruments every pipeline run, job step, test suite, and deployment event using **OpenTelemetry `cicd.*` semantic conventions**, distributed trace flamegraphs, and **DORA / SPACE** engineering metrics.



This repository tracks the modern CI/CD pipeline observability stack across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise CI/CD visibility platforms, high-cardinality observability suites, flaky test & merge queue analyzers, and SEI platforms (e.g., Datadog CI Visibility, GitHub Actions Insights, Honeycomb, CircleCI Insights, Jellyfish, LinearB, Swarmia, Sleuth, Trunk.io, BuildPulse).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted OpenTelemetry CI/CD exporters, OpenTelemetry-native APM backends (`SigNoz`, `Jaeger`, `Grafana Tempo`), DORA engineering data lakes (`Apache DevLake`, `Middleware`, `Four Keys`), and Prometheus CI exporters.



---



## 📑 Table of Contents



- [💡 Core CI/CD Pipeline Observability Concepts](#-core-cicd-pipeline-observability-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core CI/CD Pipeline Observability Concepts



| Concept / Standard | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **OpenTelemetry CI/CD Tracing** | `cicd.pipeline.*` Semantic Conventions & Waterfall Spans | 📡 Instrumenting build pipelines, parallel matrix jobs, and test steps as distributed traces to isolate queue latency and cache misses. |

| **Flaky Test & Merge Queue Analytics** | Non-Deterministic Failure Quarantine & Impact Selection | 🧪 Detecting tests that oscillate on identical commits, auto-quarantining flaky suites, and optimizing merge queue throughput. |

| **DORA & Developer Experience Metrics** | Deployment Frequency, Lead Time, CFR, MTTR & PR Cycle Time | 📊 Connecting CI/CD pipeline execution speed and reliability directly to developer velocity and production stability. |



---



## 📊 Sector Overview & Market Dynamics



> The global CI/CD tools market is valued at approximately **$13.2 billion** in 2026 and is projected to exceed **$22.9 billion by 2033** (**8.2% CAGR**), alongside a rapidly expanding **Software Engineering Intelligence (SEI)** and CI observability segment. The sector is **moderately fragmented** rather than winner-take-all: observability leaders (**Datadog CI Visibility**, **Honeycomb**) and native CI platforms (**GitHub Actions Insights**, **CircleCI Insights**) provide deep step-level flamegraphs and test optimization, developer productivity platforms (**Jellyfish**, **LinearB**, **Swarmia**, **Sleuth**, **Trunk.io**) tackle flaky tests and PR flow, and open-source stacks (**SigNoz**, **Grafana**, **Apache DevLake**, **Middleware**, **OpenTelemetry**) enable vendor-neutral pipeline telemetry.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial CI/CD Pipeline Observability, Flaky Test Analytics, and Software Engineering Intelligence (SEI) platforms. Platforms are **sorted by size (market cap/valuation/scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Pipeline & Telemetry Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[GitHub Actions Insights (Microsoft)](https://github.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🐙 Organization-wide workflow run metrics, failure rate breakdowns, runner queue time analytics, and OTel trace export actions. | Native GitHub repos, hosted & self-hosted runners, OpenTelemetry exporters | **Included in Actions / Enterprise** (Team **$4/user/mo**; Enterprise **$21/user/mo**) | **Permanent Free Tier**: Unlimited minutes for public repos + **2,000 CI/CD minutes/mo** for private repos |

| **[Datadog CI Visibility](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Step-level pipeline flamegraphs, runner saturation alerts, commit-correlated regressions, flaky test tracking, and Intelligent Test Runner. | GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite, Azure DevOps, Argo CD | **$8/active committer/month** (CI Pipeline Visibility; **$20/committer/mo** for Test Optimization) | **Permanent Free Tier** (limited core monitoring) + **14-day full-feature free trial** including CI Visibility |

| **[CircleCI Insights](https://circleci.com)** | **$1.7B Valuation** ($315M+ raised, Series F unicorn) | ⚡ Native workflow & job duration dashboards, credit burn analytics, flaky test detection, and OpenTelemetry OTLP trace export. | GitHub, GitLab, Bitbucket, Datadog, Honeycomb, OpenTelemetry collectors | **$15/month** (Performance plan base + compute credits; Scale custom) | **Permanent Free Tier**: Up to **6,000 build minutes/month** (30,000 credits) & **5 active users** |

| **[Jellyfish](https://jellyfish.co)** | **$1B+ Valuation** ($114M+ raised, Series C unicorn) | 🪼 Engineering Management & SEI platform correlating CI/CD delivery velocity, AI coding tool impact, and R&D investment allocation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, Jenkins, Datadog | **Quote-based** (Seat + module pricing; ~$57.5k median annual contract for 50–150 seats) | **No permanent free tier**; tailored executive demo and historical data benchmark |

| **[Honeycomb](https://honeycomb.io)** | **~$500M+ Est. Valuation** ($150M+ raised, Series D) | 🐝 High-cardinality distributed tracing & BubbleUp anomaly engine widely used via OTel (`buildevents` / OTLP) to debug complex CI builds. | OpenTelemetry OTLP, GitHub Actions, CircleCI, Buildkite, Jenkins, GitLab CI | **$130/month** (Pro plan starting at 100M events/mo; Enterprise custom-quoted) | **Permanent Free Tier**: **20 million events/month** free forever with full BubbleUp trace analysis |

| **[LinearB](https://linearb.io)** | **~$300M+ Est. Valuation** ($71M+ raised, Series B) | 📈 Software Delivery Management platform tracking PR cycle time, deploy frequency, CI bottlenecks, and `gitStream` workflow automation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, GitHub Actions, Slack | **$29/contributor/month** (Essentials, 50-user min; **$59/user/mo** Enterprise, 100-user min) | **No permanent free tier**; **45-day free trial** with full DORA and cycle-time diagnostics |

| **[Swarmia](https://swarmia.com)** | **~$100M+ Est. Valuation** (€10M+ raised; profitable SaaS) | 🐝 Engineering effectiveness & developer experience platform tracking DORA metrics, PR review bottlenecks, batch sizes, and team flow. | GitHub, GitLab, Jira, Linear, Slack, GitHub Actions | **$20/contributor/month** (Standard plan; **$35/contributor/month** Enterprise) | **Permanent Free Tier**: Free forever for organizations with up to **9 contributors** + **14-day trial** |

| **[Sleuth](https://sleuth.io)** | **~$100M+ Est. Valuation** ($24M+ raised, Series A) | 🕵️ Deployment-centric DORA metrics and change-failure tracking platform monitoring every deploy across CI/CD and production health. | GitHub Actions, CircleCI, Jenkins, GitLab, Buildkite, Datadog, PagerDuty, Sentry | **~$25–$45/contributor/month** (Team & Enterprise tiers based on active contributors) | **Permanent Free Tier**: Free tier for small teams/open-source + **14-day free trial** |

| **[Trunk.io](https://trunk.io)** | **~$100M+ Est. Valuation** ($25M+ raised, Series A; a16z backed) | 🪵 Developer experience suite featuring **Flaky Tests** analytics/quarantine, impact-aware **Merge Queue**, and unified **Check** linting. | GitHub, GitHub Actions, CircleCI, Jenkins, Buildkite, GitLab, JUnit/Bazel | **$25/contributor/month** (Flaky Tests / Merge Queue tiers; Enterprise custom) | **Permanent Free Tier**: Free for public open-source repos + **14-day free trial** for private teams |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository & GitHub_Stars | Primary Focus | Key CI/CD & Observability Capabilities | License |
|:---|:---|:---|:---|
| 📊 **[grafana/grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | **Unified Observability Dashboards** | Visualizes CI/CD Prometheus metrics, runner utilization, DORA KPIs, and OpenTelemetry traces from Tempo/Jaeger. | AGPL-3.0 |
| 🔥 **[SigNoz/signoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) | **OpenTelemetry-Native APM** | Self-hosted ClickHouse-backed APM for ingesting OpenTelemetry `cicd.*` pipeline traces, logs, and build step flamegraphs. | MIT |
| 🔎 **[jaegertracing/jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) | **Distributed Tracing Platform** | CNCF graduated distributed tracing backend used to inspect multi-stage CI/CD pipeline waterfalls and job dependencies. | Apache-2.0 |
| ⏱️ **[grafana/tempo](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers) | **High-Scale Trace Backend** | Cost-effective, object-storage-backed OpenTelemetry trace store for long-term CI/CD build trace retention. | AGPL-3.0 |
| 🌊 **[apache/incubator-devlake](https://github.com/apache/incubator-devlake)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/incubator-devlake?style=social&color=white)](https://github.com/apache/incubator-devlake/stargazers) | **Dev Data Lake & DORA Metrics** | Aggregates GitHub Actions, GitLab CI, Jenkins, and Jira data into standardized DORA and engineering velocity dashboards. | Apache-2.0 |
| 🔑 **[GoogleCloudPlatform/fourkeys](https://github.com/GoogleCloudPlatform/fourkeys)** [![GitHub_Stars](https://img.shields.io/github/stars/GoogleCloudPlatform/fourkeys?style=social&color=white)](https://github.com/GoogleCloudPlatform/fourkeys/stargazers) | **DORA Four Keys Pipeline** | Event-driven data pipeline (Cloud Run + BigQuery) measuring Deployment Frequency, Lead Time, CFR, and MTTR. | Apache-2.0 |
| 🛠️ **[middlewarehq/middleware](https://github.com/middlewarehq/middleware)** [![GitHub_Stars](https://img.shields.io/github/stars/middlewarehq/middleware?style=social&color=white)](https://github.com/middlewarehq/middleware/stargazers) | **Open-Source DORA & PR Analytics** | Self-hosted engineering intelligence platform tracking DORA metrics, PR cycle times, and CI/CD bottlenecks. | Apache-2.0 |
| 🦊 **[mvisonneau/gitlab-ci-pipelines-exporter](https://github.com/mvisonneau/gitlab-ci-pipelines-exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/mvisonneau/gitlab-ci-pipelines-exporter?style=social&color=white)](https://github.com/mvisonneau/gitlab-ci-pipelines-exporter/stargazers) | **Prometheus CI Exporter** | Exports GitLab CI/CD pipeline, job, and runner queue metrics to Prometheus for real-time alerting and SLOs. | Apache-2.0 |
| 📡 **[equinix-labs/otel-cli](https://github.com/equinix-labs/otel-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/equinix-labs/otel-cli?style=social&color=white)](https://github.com/equinix-labs/otel-cli/stargazers) | **CLI OpenTelemetry Span Emitter** | Lightweight CLI for instrumenting shell scripts, Makefiles, and CI/CD pipeline steps with OTLP trace spans. | Apache-2.0 |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-CI-CD-Pipeline-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-CI-CD-Pipeline-Observability&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome CI/CD Pipeline Observability**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and engineering community
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Whether you want to add a new CI/CD observability platform, OpenTelemetry exporter, DORA metrics tool, or update pricing/Stars_Counts, please open a Pull Request or submit an Issue.

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
