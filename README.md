<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c1d95,45:4338ca,100:0891b2&height=180&section=header&text=Vivek%20Singh&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=44" width="100%" alt="Vivek Singh" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1500&color=818CF8&center=true&vCenter=true&width=780&height=40&lines=Backend-heavy+full-stack+engineer+%E2%80%94+Java+%C2%B7+TypeScript+%C2%B7+Python+%C2%B7+Go;Authorization%2C+configuration%2C+and+the+AI+pipelines+that+audit+both;Now+also%3A+an+IAM+platform+and+a+database+mock+engine" alt="What I do" />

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

Off the clock I build the same kind of thing on purpose — access control, schema-aware tooling,
anything where the hard part is a graph you have to respect. Both of the projects below started
as "this should not be this annoying to do by hand."

---

### `$ ls ./repos`

<table>
<tr>
<td width="50%" valign="top">

#### 🔨 [RelationalForge](https://github.com/vivek-alt/RelationalForge)
`Go` · `CLI` · `code generation`

[![CI](https://github.com/vivek-alt/RelationalForge/actions/workflows/ci.yml/badge.svg)](https://github.com/vivek-alt/RelationalForge/actions/workflows/ci.yml)

A deterministic database mock engine. Point it at a schema and it produces data worth testing against: raw DDL for Postgres, MySQL, SQLite and SQL Server, Prisma schemas, or Go struct tags all normalize into one intermediate representation.

Then the real work — resolving the foreign-key graph. Kahn topological ordering, Tarjan SCC detection, nullable cycles split and patched with post-insert `UPDATE`s, composite keys and composite foreign keys, Prisma's implicit many-to-many join tables synthesized on the way.

Generation is heuristic, not random: a field inferrer proposes values, an entity value registry hands out primary keys that actually exist, unique constraints retry atomically, and CHECK expressions are solved rather than cheated — including cross-column ones like `total >= subtotal`. Output streams as dialect-aware batched `INSERT`s, or goes straight into a live database through `pgx`, `mysql`, `modernc.org/sqlite` or `go-mssqldb`. Same seed, same dataset, every run.

<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> <img src="https://img.shields.io/badge/postgres%20%7C%20mysql%20%7C%20sqlite%20%7C%20mssql-818cf8?style=flat-square" alt="dialects" /> <img src="https://img.shields.io/badge/tests%20incl.%20property%20%26%20testcontainers-22d3ee?style=flat-square" alt="tests" />

</td>
<td width="50%" valign="top">

#### 🔐 [Zero-Touch IAM](https://github.com/vivek-alt/zero-touch-iam)
`Java 21` · `Spring Boot` · `PostgreSQL`

[![CI](https://github.com/vivek-alt/zero-touch-iam/actions/workflows/ci.yml/badge.svg)](https://github.com/vivek-alt/zero-touch-iam/actions/workflows/ci.yml)

A self-hosted, single-tenant identity platform built on one idea: nobody should be provisioning accounts by hand. Directory, roles and groups are records rather than compile-time authorities, so the access model stays data-driven.

The lifecycle engine is the point. An HRIS feed of `HIRE`, `MOVE` and `TERMINATION` events drives account creation, entitlement recomputation and immediate deprovisioning — keyed on employee number, so replaying the feed is idempotent instead of duplicating people.

Every mutation appends to a **hash-chained audit log**: each record carries the previous record's hash and its own, so edits and deletions are detectable, and `GET /api/audit/verify` recomputes the chain to report the first broken link. Ships as an OCI image that bootstraps a working baseline on first boot.

<img src="https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring" /> <img src="https://img.shields.io/badge/audit-tamper--evident-22d3ee?style=flat-square" alt="audit" />

</td>
</tr>
</table>

#### smaller repos

<table>
<tr>
<td width="50%" valign="top">

**[aom-checker](https://github.com/vivek-alt/aom-checker)** — `React 18` · `JavaScript`

Market arbitrage calculator for a game economy — bonus-city profit, black-market travel margin, profit per weight and ROI over thousands of items in sortable grids, entirely client-side.

The one older repo still worth a click.

</td>
<td width="50%" valign="top">

**Earlier work, kept for the record** — `Python` · `C++` · `Jupyter`

2020 coursework, unmaintained and not where I'd start reading:

- [AI-Algorithms-Python](https://github.com/vivek-alt/AI-Algorithms-Python) — A*, simulated annealing, tabu search, water-jug BFS/DFS
- [All-Programs](https://github.com/vivek-alt/All-Programs) — C++ exercise archive and DSA practice
- [python-notebooks](https://github.com/vivek-alt/python-notebooks) — seaborn practice over public datasets

</td>
</tr>
</table>

---

### `$ cat ./day-job`

At **Wells Fargo**, four years across the platform the branch network runs on:

- **Java 17 / Spring Boot** — a centralized ABAC authorization service that answers every access question in the org, backed by a Redis decision cache so entitlement changes take effect without a redeploy
- **Go (Gin)** — configuration synchronization and drift remediation: poll the apps, diff against truth, patch what moved. The first Go service the org put in production
- **Python · LangChain · LangGraph · Pinecone** — semantic audit of Jenkins and Harness manifests, catching drift a textual diff reads as noise, with a human approval gate before anything reaches production
- **MCP** — custom servers over SonarQube, Checkmarx and CVE feeds so agents can trace a finding, patch it, and generate the test that proves the patch
- **TypeScript / React / Redux Saga** — branch-facing front ends, from a token approval platform built 0→1 to waitlist and appointment workflows, plus an internal persona-switching tool that lets QA assume ABAC identities without touching the database

---

### `$ ls ./stack`

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,go,ts,react,redux,python,angular,docker,kubernetes,redis,mongodb,jenkins,githubactions,gradle,git&perline=8" alt="Tech stack" />
</p>

<p align="center"><sub>Java 17/21 · Spring Boot / Security / Data · Go (Gin) · TypeScript · React + Redux Saga · Python · Angular · OpenShift · Docker / K8s · Oracle SQL · PostgreSQL · MongoDB · Redis · IBM MQ / JMS · Pinecone · LangChain · LangGraph · MCP · OAuth 2.0 / OIDC</sub></p>

---

### `$ cat ./signal`

<div align="center">

<img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vivek-alt&theme=github_dark" alt="Contribution summary" />

<sub>Nearly all of my day job lives in private repositories — the public graph undercounts it.</sub>

</div>

<details>
<summary align="center"><sub>contribution snake</sub></summary>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vivek-alt/vivek-alt/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/vivek-alt/vivek-alt/output/github-snake.svg" width="100%" alt="Contribution snake" />
  </picture>
</div>

</details>

---

<div align="center">

**Hiring for backend, platform, or AI-infrastructure work?** → [LinkedIn](https://www.linkedin.com/in/vivek-alt/) · [itsviveksng@gmail.com](mailto:itsviveksng@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891b2,55:4338ca,100:4c1d95&height=110&section=footer" width="100%" alt="footer" />

</div>
