# Awesome-CI-CD-Pipeline-Observability

# Top CI/CD Pipeline Observability Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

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

> The global CI/CD tools market is valued at approximately **$13.2 billion** in 2026 and is projected to exceed **$22.9 billion by 2033** (**8.2% CAGR**), alongside a rapidly expanding **Software Engineering Intelligence (SEI)** and CI observability segment. Observability leaders (**Datadog CI Visibility**, **Honeycomb**) and native CI platforms (**GitHub Actions Insights**, **CircleCI Insights**) provide deep step-level flamegraphs and test optimization, developer productivity platforms (**Jellyfish**, **LinearB**, **Swarmia**, **Sleuth**, **Trunk.io**, **BuildPulse**) tackle flaky tests and PR flow, and open-source stacks (**SigNoz**, **Grafana**, **Apache DevLake**, **Middleware**, **OpenTelemetry**) enable vendor-neutral pipeline telemetry.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial CI/CD Pipeline Observability, Flaky Test Analytics, and Software Engineering Intelligence (SEI) platforms. Platforms are **sorted by size (market cap/valuation/scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Pipeline & Telemetry Integrations | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[GitHub Actions Insights (Microsoft)](https://github.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🐙 Organization-wide workflow run metrics, failure rate breakdowns, runner queue time analytics, and OTel trace export actions. | Native GitHub repos, hosted & self-hosted runners, OpenTelemetry exporters | **Included in Actions / Enterprise** (Team **$4/user/mo**; Enterprise **$21/user/mo**) | **Permanent Free Tier**: Unlimited minutes for public repos + **2,000 CI/CD minutes/mo** for private repos |
| **[Datadog CI Visibility](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Step-level pipeline flamegraphs, runner saturation alerts, commit-correlated regressions, flaky test tracking, and Intelligent Test Runner. | GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite, Azure DevOps, Argo CD | **Per-committer / host** (Metered by active CI committers & test optimization usage) | **Permanent Free Tier** (limited core monitoring) + **14-day full-feature free trial** including CI Visibility |
| **[CircleCI Insights](https://circleci.com)** | **$1.7B Valuation** ($315M+ raised, Series F unicorn) | ⚡ Native workflow & job duration dashboards, credit burn analytics, flaky test detection, and OpenTelemetry OTLP trace export. | GitHub, GitLab, Bitbucket, Datadog, Honeycomb, OpenTelemetry collectors | **$15/month** (Performance plan base + compute credits; Scale custom) | **Permanent Free Tier**: Up to **6,000 build minutes/month** (30,000 credits) & **5 active users** |
| **[Jellyfish](https://jellyfish.co)** | **$1B+ Valuation** ($114M+ raised, Series C unicorn) | 🪼 Engineering Management & SEI platform correlating CI/CD delivery velocity, AI coding tool impact, and R&D investment allocation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, Jenkins, Datadog | **Quote-based** (Seat + module pricing; ~$57.5k median annual contract for 50–150 seats) | **No permanent free tier**; tailored executive demo and historical data benchmark |
| **[Honeycomb](https://honeycomb.io)** | **~$500M+ Est. Valuation** ($150M+ raised, Series D) | 🐝 High-cardinality distributed tracing & BubbleUp anomaly engine widely used via OTel (`buildevents` / OTLP) to debug complex CI builds. | OpenTelemetry OTLP, GitHub Actions, CircleCI, Buildkite, Jenkins, GitLab CI | **$130/month** (Pro plan starting at 100M events/mo; Enterprise custom-quoted) | **Permanent Free Tier**: **20 million events/month** free forever with full BubbleUp trace analysis |
| **[LinearB](https://linearb.io)** | **~$300M+ Est. Valuation** ($71M+ raised, Series B) | 📈 Software Delivery Management platform tracking PR cycle time, deploy frequency, CI bottlenecks, and `gitStream` workflow automation. | GitHub, GitLab, Bitbucket, Jira, Linear, CircleCI, GitHub Actions, Slack | **$29/contributor/month** (Essentials, 50-user min; **$59/user/mo** Enterprise, 100-user min) | **No permanent free tier**; **45-day free trial** with full DORA and cycle-time diagnostics |
| **[Swarmia](https://swarmia.com)** | **~$100M+ Est. Valuation** (€10M+ raised; profitable SaaS) | 🐝 Engineering effectiveness & developer experience platform tracking DORA metrics, PR review bottlenecks, batch sizes, and team flow. | GitHub, GitLab, Jira, Linear, Slack, GitHub Actions | **$20/contributor/month** (Standard plan; **$35/contributor/month** Enterprise) | **Permanent Free Tier**: Free forever for organizations with up to **9 contributors** + **14-day trial** |
| **[Sleuth](https://sleuth.io)** | **~$100M+ Est. Valuation** ($24M+ raised, Series A) | 🕵️ Deployment-centric DORA metrics and change-failure tracking platform monitoring every deploy across CI/CD and production health. | GitHub Actions, CircleCI, Jenkins, GitLab, Buildkite, Datadog, PagerDuty, Sentry | **~$25–$45/contributor/month** (Team & Enterprise tiers based on active contributors) | **Permanent Free Tier**: Free tier for small teams/open-source + **14-day free trial** |
| **[Trunk.io](https://trunk.io)** | **~$100M+ Est. Valuation** ($25M+ raised, Series A; a16z backed) | 🪵 Developer experience suite featuring **Flaky Tests** analytics/quarantine, impact-aware **Merge Queue**, and unified **Check** linting. | GitHub, GitHub Actions, CircleCI, Jenkins, Buildkite, GitLab, JUnit/Bazel | **$25/contributor/month** (Flaky Tests / Merge Queue tiers; Enterprise custom) | **Permanent Free Tier**: Free for public open-source repos + **14-day free trial** for private teams |
