<p align="center">
  <img src="https://images.unsplash.com/photo-1722196798537-3dec69228f54?w=1600&h=640&fit=crop&crop=focalpoint&fp-x=0.5&fp-y=0.4&q=80&fm=jpg" alt="A lighthouse sending beams of light across the night sky" width="100%">
</p>

<p align="center"><i>Keeping the lights on, one server at a time.</i></p>

<p align="center">
  <img src="./welcome.svg" alt="Welcome. Eridjon Krrashi, IT Operations and Backend Engineer. Open to work: IT support, NOC, Linux, junior DevOps." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/eridjon-krrashi-19a5582b8"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:eridjonkrrashi84@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hello-1f6feb?style=for-the-badge" alt="Email"></a>
  <a href="https://youtu.be/lXCiAZh3QTA"><img src="https://img.shields.io/badge/YouTube-Watch_my_demo-c4302b?style=for-the-badge" alt="Demo video"></a>
</p>

## Featured projects

### [Resilience Board](https://github.com/eridjonkrrashi/resilience-board)

**It breaks a Kubernetes cluster on purpose, then measures how fast it heals.**

<a href="https://youtu.be/lXCiAZh3QTA"><img src="https://raw.githubusercontent.com/eridjonkrrashi/resilience-board/main/docs/images/resilience-board-dashboard.png" alt="Resilience Board dashboard" width="100%"></a>

- Injects pod failures, tracks the replacement pods and records recovery time
- Exposes Prometheus metrics through a FastAPI service
- Was deployed on AWS EC2 with k3s, ECR and IAM-based image pulls

`Python` `FastAPI` `Kubernetes` `AWS` `Prometheus` · [Watch the demo](https://youtu.be/lXCiAZh3QTA) · [Code](https://github.com/eridjonkrrashi/resilience-board)

### [DevLaunch IDP](https://github.com/eridjonkrrashi/devlaunch-idp)

**A self-service portal where teams deploy apps to Kubernetes without touching YAML.**

[![CI](https://github.com/eridjonkrrashi/devlaunch-idp/actions/workflows/ci.yml/badge.svg)](https://github.com/eridjonkrrashi/devlaunch-idp/actions/workflows/ci.yml)

- Deploy, scale, roll back and read logs from a React dashboard
- Separate namespace, API keys, quotas and audit log for each project
- Automatic rollback when a release keeps crashing

`C# / .NET 9` `React` `PostgreSQL` `Helm` `Grafana` · [Code](https://github.com/eridjonkrrashi/devlaunch-idp)

### More to explore

| Project | What it shows |
| --- | --- |
| [Threat Intelligence Search Engine](https://github.com/eridjonkrrashi/parallel-threat-intelligence-search-engine) | Crawls and indexes security sources in parallel, then compares it with the sequential version (Python) |
| [Parallel PageRank](https://github.com/eridjonkrrashi/parallel-pagerank-simulation) | Benchmarks that show when multiprocessing helps, and when it makes things slower (Python) |

## Real problems I've worked on

<details>
<summary><b>Services kept restarting on 7 servers. Why?</b></summary>
<br>
I traced recurring PostgreSQL and Apache restarts to scheduled <code>unattended-upgrades</code> runs, and gave the developers read-only commands so they could check it themselves.
</details>

<details>
<summary><b>A high-swap alert lasted 3 days. Was the server running out of memory?</b></summary>
<br>
No. Idle pages were swapped out during nightly disk-heavy jobs, while available RAM stayed above 79%.
</details>

<details>
<summary><b>Two hosts in monitoring looked oddly similar.</b></summary>
<br>
They were the same server, monitored twice under two host names.
</details>

## Experience

- **2RM Lab**, Junior Backend Developer (Sep – Dec 2026): monitored 48 Ubuntu production servers with Zabbix, triaged alerts, found root causes and wrote incident reports.
- **Resourcing Life Science**, London, remote, Data Engineering Intern (Dec 2025 – May 2026): built and debugged Python data pipelines on PostgreSQL and AWS.
- **Epoka University**, BSc Software Engineering (July 2026)

## Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,python,fastapi,docker,kubernetes,aws,prometheus,grafana,githubactions,postgres,cs,dotnet,react,php&perline=8" alt="Linux, Ubuntu, Bash, Python, FastAPI, Docker, Kubernetes, AWS, Prometheus, Grafana, GitHub Actions, PostgreSQL, C#, .NET, React, PHP">
</p>

## Learning now

- **AWS Solutions Architect – Associate (SAA-C03)**: in progress
- **Anthropic certificates**: Building with the Claude API · Introduction to MCP · AI Fluency · Claude Platform 101

---

<p align="center">Have a server that misbehaves or a role that fits? <a href="mailto:eridjonkrrashi84@gmail.com"><b>Write to me.</b></a></p>

<sub>Lighthouse photo: <a href="https://unsplash.com/photos/a-bright-light-shines-brightly-in-the-night-sky-29TzUQFI39o">Luca Severin on Unsplash</a></sub>
