<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c1d95,45:4338ca,100:0891b2&height=180&section=header&text=Vivek%20Singh&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=44" width="100%" alt="Vivek Singh" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1500&color=818CF8&center=true&vCenter=true&width=780&height=40&lines=Backend-heavy+full-stack+engineer+%E2%80%94+Java+%C2%B7+TypeScript+%C2%B7+Python+%C2%B7+Go;Authorization%2C+configuration%2C+and+the+AI+pipelines+that+audit+both;Enterprise+banking+systems+%E2%80%94+mostly+backend%2C+all+of+it+shipped" alt="What I do" />

`India` &nbsp;•&nbsp; `4+ years building enterprise financial systems` &nbsp;•&nbsp; `open to backend / platform / AI-infra roles`

<a href="https://www.linkedin.com/in/vivek-alt/"><img src="https://img.shields.io/badge/LinkedIn-Vivek%20Singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:itsviveksng@gmail.com"><img src="https://img.shields.io/badge/Email-itsviveksng%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/vivek-alt?tab=repositories"><img src="https://img.shields.io/badge/Repositories-see%20all-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>
<img src="https://img.shields.io/badge/Status-immediate%20joiner-2ea043?style=flat-square" alt="Status" />

</div>

---

### `$ whoami`

```java
public record Engineer(
    String   name,    // Vivek Singh
    String[] core,    // Java 17 · Spring Boot · Go (Gin) · TypeScript · Python
    String   domain,  // enterprise banking: authorization, branch ops, delivery tooling
    String   thing    // AI pipelines that audit infrastructure and fix what breaks
) {}
```

I build the boring parts of finance software until they stop being interesting: authorization
that every service can trust, configuration that stays where it was put, and releases that don't
need a war room. Four years at **Wells Fargo**, most of it in the seam between the services the
branch network runs on and the delivery machinery that ships them.

Lately the interesting half is **AI in the delivery path** — RAG over infrastructure manifests,
MCP servers wired into the security toolchain, agents that remediate instead of suggesting.

- **Java 17 / Spring Boot** — a centralized ABAC authorization service that answers every access question in the org, backed by a Redis decision cache so entitlement changes propagate without a redeploy
- **Go (Gin)** — configuration synchronization and drift remediation: poll the apps, diff against truth, patch what moved. The first Go service the org put in production
- **Python · LangChain · LangGraph · Pinecone** — semantic audit of Jenkins and Harness manifests, catching drift that a textual diff reads as noise, with a human approval gate before anything reaches production
- **TypeScript / React / Redux Saga** — branch-facing front ends, from a token approval platform built 0→1 to waitlist and appointment workflows across the branch network
- **How I work** — own it end to end, write the migration spec first, measure before and after, leave the tests behind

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

One place where access decisions get made. Services ask, the engine answers — resolving a user's attributes, branch jurisdiction and function authorities against a policy model instead of every application reimplementing its own permission checks.

A distributed Redis cache holds decisions on short TTLs, so a revoked entitlement stops working quickly while the hot path stays cheap. Ten-plus downstream services depend on it.

<img src="https://img.shields.io/badge/platform-service-818cf8?style=flat-square" alt="platform service" /> <img src="https://img.shields.io/badge/multi--tenant%20policy-22d3ee?style=flat-square" alt="policy" />

</td>
<td width="50%" valign="top">

#### ⚙️ Go Config Sync & Auto-Remediation
`Go` · `Gin` · `Redis`

Configuration drift is quiet: a value changes in one environment, nobody notices, and a deploy behaves differently than the last one. This service polls the config endpoints of every registered application, keeps an in-memory snapshot in Redis, and diffs what it finds against what should be there.

When it finds divergence it patches it, records the change, and moves on — so drift gets fixed before it becomes an incident. Written as the org's first production Go service.

<img src="https://img.shields.io/badge/auto--remediation-818cf8?style=flat-square" alt="auto remediation" /> <img src="https://img.shields.io/badge/state%20diffing-22d3ee?style=flat-square" alt="state diffing" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 LLM-Powered CI/CD Drift Detection
`Python` · `LangChain` · `LangGraph` · `Pinecone`

Jenkins and Harness manifests drift in ways textual diffing reads as noise: a stage renamed, a credential reference moved, an approval step quietly dropped. Rule-based tools can't tell those apart from cosmetic edits.

This pipeline embeds pipeline configurations in Pinecone, retrieves semantically similar baselines, and asks an LLM whether the difference changes what the pipeline actually does. Production changes wait behind a Slack human-in-the-loop gate, and the audit trail writes itself.

<img src="https://img.shields.io/badge/RAG%20audit-818cf8?style=flat-square" alt="RAG audit" /> <img src="https://img.shields.io/badge/human--in--the--loop-22d3ee?style=flat-square" alt="HITL" />

</td>
<td width="50%" valign="top">

#### 🤖 Agentic Vulnerability Remediation
`LangChain` · `MCP` · `Claude` · `Devin`

Custom MCP servers expose SonarQube, Checkmarx and CVE feeds to Claude and Devin, so an agent can read a finding, trace it to the offending code, propose a patch, and generate the regression test that proves it worked.

The loop runs unattended in the background of a release instead of queueing behind a human triaging a scanner report. Paired with AI-assisted BDD and JUnit generation so coverage rises as the fixes land.

<img src="https://img.shields.io/badge/MCP%20servers-818cf8?style=flat-square" alt="MCP" /> <img src="https://img.shields.io/badge/agent%20harness-22d3ee?style=flat-square" alt="agent harness" />

</td>
</tr>
</table>

#### also built

**Role-Impersonation Switcher** — `Java` · `Spring Boot` · `React` · `Redis` — internal utility that lets a developer or tester switch ABAC personas, branch jurisdictions and function authorities at runtime through custom auth headers and Redis session injection, with no database mutation and no seeded test accounts.

**AI Resume Generator & Application Tracker** — `TypeScript` · `React` · `WebExtensions` · LLM APIs — privacy-first, zero-backend take on the job hunt: a BYOK client and browser extension that parse a live job description, map it against a master career profile, generate an ATS-oriented resume, and track the pipeline.

#### things you can actually read

<table>
<tr>
<td width="50%" valign="top">

**[LearnHarness Pocket](https://github.com/vivek-alt/learnharness-pocket)** — `Kotlin` · `Compose Multiplatform`

Native Android port of an AI agent harness that teaches a difficult subject one reasoning step at a time: a framework-free domain core, the agent loop ported from the TypeScript reference, and a test suite carried across with it.

</td>
<td width="50%" valign="top">

**[Albion Market Checker](https://github.com/vivek-alt/aom-checker)** — `React 18` · `JavaScript`

Market arbitrage calculator for a game economy — bonus-city profit, black-market travel margin, profit per weight and ROI over thousands of items, in sortable grids that run entirely in the browser.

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

**Hiring for backend, platform, or AI-infrastructure work?** → [LinkedIn](https://www.linkedin.com/in/vivek-alt/) · [itsviveksng@gmail.com](mailto:itsviveksng@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891b2,55:4338ca,100:4c1d95&height=110&section=footer" width="100%" alt="footer" />

</div>
