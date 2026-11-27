<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c1d95,45:4338ca,100:0891b2&height=180&section=header&text=Vivek%20Singh&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=44" width="100%" alt="Vivek Singh" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1500&color=818CF8&center=true&vCenter=true&width=780&height=40&lines=Backend-heavy+full-stack+engineer+%E2%80%94+Java+%C2%B7+TypeScript+%C2%B7+Python+%C2%B7+Go;18-21M+authorization+requests%2Fday+at+99.999%25+uptime;I+ship+GenAI+pipelines+that+fix+drift%2C+CVEs%2C+and+release+cadence" alt="What I do" />

`India` &nbsp;•&nbsp; `4+ years in regulated enterprise finance` &nbsp;•&nbsp; `open to backend / platform / AI-infra roles`

<a href="https://www.linkedin.com/in/vivek-alt/"><img src="https://img.shields.io/badge/LinkedIn-Vivek%20Singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:er.vivek.1698@gmail.com"><img src="https://img.shields.io/badge/Email-er.vivek.1698%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/vivek-alt?tab=repositories"><img src="https://img.shields.io/badge/Repositories-see%20all-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>
<img src="https://img.shields.io/badge/Status-immediate%20joiner-2ea043?style=flat-square" alt="Status" />

</div>

---

### `$ whoami`

```java
public record Engineer(
    String   name,    // Vivek Singh
    String[] core,    // Java 17 · Spring Boot · Go (Gin) · TypeScript · Python
    String   scale,   // 18-21M authz requests/day · 3,000+ branches · 99.999% uptime
    String   edge     // GenAI + agentic pipelines for drift, CVEs, release cadence
) {}
```

I build the boring parts of finance software until they stop being interesting: authorization
at scale, configuration that doesn't drift, releases that don't need a war room. Four years at
**Wells Fargo** on a banking platform serving **18–21M requests/day** from **3,000+ branches** at
**99.999% availability** — mostly backend, all of it shipped.

The interesting half is **AI in the delivery path**: RAG over infrastructure manifests, MCP
servers wired into SonarQube and Checkmarx, agentic remediation of real CVEs.

- **Java 17 / Spring Boot** — centralized ABAC authorization engine in front of 10+ services; Redis decision cache, G1GC tuning, P95 −20%, JUnit coverage 60% → 85%
- **Go (Gin)** — the org's first production Go service: config sync across 15+ endpoints, state-diffing in Redis, automated drift patching, incidents **−28%**
- **Python · LangChain · LangGraph · Pinecone** — semantic CI/CD drift detection over live Jenkins/Harness YAML with a Slack human-in-the-loop gate, non-compliance **−35%**
- **TypeScript / React / Redux Saga** — from a sole-developer 0→1 token approval platform to a 1,000-user pilot scaled across 3,000+ branches
- **How I work** — own it end to end, write the migration spec, measure before and after, leave the tests behind

---

### `$ cat ./impact`

| | | | |
|:---:|:---:|:---:|:---:|
| **18–21M** | **99.999%** | **3,000+** | **1.5 → 4** |
| authz requests / day | platform uptime | branches served | releases / month |

---

### `$ ls ./stack`

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,go,ts,react,redux,python,angular,docker,kubernetes,redis,mongodb,jenkins,githubactions,gradle,git&perline=8" alt="Tech stack" />
</p>

<p align="center"><sub>Java 17 · Spring Boot / Security / Data · Go (Gin) · TypeScript · React + Redux Saga · Python · Angular · OpenShift · Docker / K8s · Oracle SQL · MongoDB · Redis · IBM MQ / JMS · Pinecone · LangChain · LangGraph · MCP · OAuth 2.0 / OIDC</sub></p>

---

### `$ ls ./selected-work`

<table>
<tr>
<td width="50%" valign="top">

#### 🔐 Enterprise ABAC Authorization Engine
`Java 17` · `Spring Boot` · `Redis`

Centralized attribute-based access control microservice serving **18–21M authorization requests/day** across 10+ downstream services, with a distributed Redis decision cache on sub-30s TTL.

P50 authorization latency **−10%** without weakening the policy model.

<img src="https://img.shields.io/badge/18--21M-req%2Fday-818cf8?style=flat-square" alt="18-21M req/day" />

</td>
<td width="50%" valign="top">

#### ⚙️ Go Config Sync & Auto-Remediation
`Go` · `Gin` · `Redis`

The organization's **first production Go microservice**: polls 15+ config endpoints, state-diffs against an in-memory Redis store, and patches drift automatically.

Config-related incidents **−28%**, then expanded across 3 more pipelines.

<img src="https://img.shields.io/badge/incidents-%E2%88%9228%25-22d3ee?style=flat-square" alt="incidents -28%" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 LLM-Powered CI/CD Drift Detection
`Python` · `LangChain` · `LangGraph` · `Pinecone`

Self-healing RAG auditing pipeline that semantically parses live Jenkins and Harness YAML via webhooks, with a Slack human-in-the-loop gate before production.

Non-compliance incidents **−35%**; manual audits eliminated on 10+ pipelines.

<img src="https://img.shields.io/badge/non--compliance-%E2%88%9235%25-818cf8?style=flat-square" alt="non-compliance -35%" />

</td>
<td width="50%" valign="top">

#### 🤖 Agentic Vulnerability Remediation
`LangChain` · `MCP` · `Claude` · `Devin`

Autonomous remediation harness built on custom MCP servers over SonarQube, Checkmarx and CVE feeds, paired with AI-generated BDD/JUnit tests.

**65+** app CVEs and **100+** library vulnerabilities cleared; release cadence **1.5 → 4 per month**.

<img src="https://img.shields.io/badge/65%2B-CVEs%20closed-2ea043?style=flat-square" alt="65+ CVEs" />

</td>
</tr>
</table>

#### things you can actually read

<table>
<tr>
<td width="50%" valign="top">

**[LearnHarness Pocket](https://github.com/vivek-alt/learnharness-pocket)** — `Kotlin` · `Compose Multiplatform`

Native Android port of an AI agent harness for learning: framework-free domain core, agent loop ported from the TypeScript reference, **975 tests green**, signed release pipeline.

</td>
<td width="50%" valign="top">

**[Albion Market Checker](https://github.com/vivek-alt/aom-checker)** — `React 18` · `JavaScript`

Market arbitrage calculator for bonus cities and the black market — profit/weight, ROI, and sortable data grids over thousands of items, fully client-side.

</td>
</tr>
</table>

---

### `$ cat ./signal`

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=vivek-alt&show=stars,commits,prs,issues&show_icons=true&include_all_commits=true&hide_border=true&rank_icon=github&bg_color=0D1117&title_color=818cf8&icon_color=22d3ee&text_color=c9d1d9&border_color=30363d" alt="GitHub stats" />

<img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vivek-alt&theme=github_dark" alt="Contribution summary" />

<sub>Nearly all of my day job lives in private repositories — the public graph undercounts it.</sub>

</div>

<details>
<summary align="center"><sub>contribution snake</sub></summary>

<div align="center">
  <img src="https://raw.githubusercontent.com/vivek-alt/vivek-alt/output/github-snake-dark.svg" width="100%" alt="Contribution snake" />
</div>

</details>

---

<div align="center">

**Hiring for backend, platform, or AI-infrastructure work?** → [LinkedIn](https://www.linkedin.com/in/vivek-alt/) · [er.vivek.1698@gmail.com](mailto:er.vivek.1698@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891b2,55:4338ca,100:4c1d95&height=110&section=footer" width="100%" alt="footer" />

</div>
