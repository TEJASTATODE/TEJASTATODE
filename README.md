<h1 align="center">Hi 👋, I'm Tejas Tatode</h1>

<h3 align="center">Full Stack Developer · AI/ML Engineer building real-world LLM infrastructure</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00B4D8&center=true&vCenter=true&width=650&lines=Product+Developer+Intern+%40+KiwiStays;LLM+Infrastructure+%7C+Agentic+RAG+%7C+Full+Stack;Building+scalable+AI-powered+systems;Design+Patent+Holder+%E2%80%A2+SIH+2025+Institute+Winner;250%2B+DSA+Problems+Solved" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/TEJASTATODE">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:tejastatode449@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/TEJASTATODE">
    <img src="https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=TEJASTATODE&label=Profile%20Views&color=0e75b6&style=for-the-badge" alt="profile views" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📍_Nagpur,_India-333333?style=flat-square" />
  <img src="https://img.shields.io/badge/🎓_B.Tech_CSE_(AI_%26_ML)-333333?style=flat-square" />
  <img src="https://img.shields.io/badge/CGPA-8.11%2F10-success?style=flat-square" />
</p>

---

### 🚀 About Me

```yaml
role: "Product Developer Intern @ KiwiStays"
education: "B.Tech CSE (AI & ML), Ramdeobaba University, Nagpur — 2023 to 2027"
focus: ["LLM Infrastructure", "Agentic RAG", "Semantic Caching", "High-Performance Backends"]
learning: ["Distributed Systems", "Vector Search", "System Design"]
achievements:
  - "🏅 Design Patent Holder, Govt. of India (No. 481777-001)"
  - "🏆 Smart India Hackathon (SIH 2025) — Institute Winner"
  - "🧩 250+ DSA problems across LeetCode, CodeChef (2★), GFG, HackerRank"
open_to: ["LLM Tooling", "AI Agents", "Scalable Web Systems"]
contact: "tejastatode449@gmail.com"
```

---

### 💼 Work Experience

<table width="100%">
<tr>
<td width="70px" align="center">🛠️</td>
<td>

**Product Developer Intern — [KiwiStays](https://github.com/TEJASTATODE)** &nbsp; <sub>`Jun 2026 – Present`</sub>
&nbsp;&nbsp;<img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/Supabase-181818?style=flat-square&logo=supabase&logoColor=3ECF8E"/> <img src="https://img.shields.io/badge/Node.js-6DA55F?style=flat-square&logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white"/>

Working on the core product for a short-term rental platform end-to-end — from booking UX to the backend and internal marketing tooling.

- 🏠 Built core booking, listing, and CRM features in **React** on top of **Supabase (PostgreSQL)**, currently supporting **70+ active property listings** in production.
- ⚙️ Designed and shipped **serverless functions & REST APIs** that power the booking workflow, listing management, and internal CRM tools used by the ops team.
- 📈 Built a **Meta Graph API** data pipeline in **Node.js + PostgreSQL** that ingests ad performance data, paired with a **React dashboard** giving the marketing team real-time visibility into **revenue, ROAS, and campaign performance** — replacing manual spreadsheet reporting.

</td>
</tr>
<tr>
<td align="center">🎮</td>
<td>

**Full Stack Developer Intern — PiggyPath** &nbsp; <sub>`Jan 2026 – Apr 2026`</sub>
&nbsp;&nbsp;<img src="https://img.shields.io/badge/Node.js-6DA55F?style=flat-square&logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-DD0031?style=flat-square&logo=redis&logoColor=white"/> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>

Built the engagement layer of a gamified consumer app — the parts that keep **1,000+ active users** coming back daily.

- 🎯 Built gamified dashboards — **XP, streaks, and leaderboards** — backed by **Node.js REST APIs**, serving **1,000+ active users**.
- 🚀 Introduced **Redis caching** and async job processing to cut database load and eliminate failures during peak-traffic spikes.
- 🏆 Engineered a **queue-based leaderboard system** to keep concurrent rank updates accurate under load, without race conditions.
- 🕹️ Shipped **4 Firebase-powered mini-games** with real-time progress sync back to the main dashboard.

</td>
</tr>
</table>

---

### 🛠️ Featured Projects

#### 🌐 LLM Gateway — *Multi-Provider AI as Infrastructure*

<p>
<a href="https://github.com/TEJASTATODE"><img src="https://img.shields.io/badge/GitHub-Repo-121011?logo=github&style=flat-square"/></a>
<img src="https://img.shields.io/badge/Cost_Reduction-90%25-success?style=flat-square"/>
<img src="https://img.shields.io/badge/Cache_Hit_Rate-66%25-blue?style=flat-square"/>
<img src="https://img.shields.io/badge/Latency-8.8s_→_19ms-orange?style=flat-square"/>
<img src="https://img.shields.io/badge/Tests-51_passing-brightgreen?style=flat-square"/>
</p>

`FastAPI` `Redis` `Qdrant` `PostgreSQL` `Docker` `GitHub Actions`

A production-style API gateway that sits in front of multiple LLM providers so callers never have to think about routing, cost, or provider outages.

- 🔀 **Unified routing** across **Gemini, Groq, and OpenAI** with tiered model selection (cheap model first, escalate on complexity) — cutting per-query cost by up to **90%**.
- ⚡ **Semantic caching layer**: context-aware cache keys + domain-adaptive similarity thresholds (**Qdrant** for vector similarity, **Redis** for hot storage) → **66% cache hit rate**, dropping response time from **8.8s to 19ms** on cache hits.
- 🛡️ **Resilience layer**: per-provider circuit breakers that detect failures and automatically fail over to a healthy provider — **zero downtime** during simulated provider outages.
- 📊 **Observability**: async logging pipeline feeding a **React analytics dashboard** for request volume, latency distribution, and cache-hit trends.
- ✅ **Quality**: **51 unit + integration tests** covering routing logic, cache correctness, and failover behavior, wired into a **GitHub Actions CI/CD** pipeline that blocks merges on failing tests.

<details>
<summary><b>Why it matters</b></summary>
<br/>
Most teams calling LLM APIs directly eat full-price latency and cost on every repeated or near-duplicate query. This gateway sits in the middle as infrastructure — so any app behind it gets caching, failover, and cost control for free, without changing its own code.
</details>

---

#### 🤖 Support Copilot — *Agentic AI Customer Support Platform*

<p>
<a href="https://github.com/TEJASTATODE"><img src="https://img.shields.io/badge/GitHub-Repo-121011?logo=github&style=flat-square"/></a>
<img src="https://img.shields.io/badge/Retrieval_Accuracy-83%25-success?style=flat-square"/>
<img src="https://img.shields.io/badge/MCP_Tools-8%2B-blue?style=flat-square"/>
<img src="https://img.shields.io/badge/Docker_Services-7-orange?style=flat-square"/>
</p>

`LangGraph` `pgvector` `MCP` `FastAPI` `Langfuse` `Docker`

An end-to-end agentic support system: an agent that can actually retrieve, decide, and act — with safety rails for the actions that matter.

- 🧠 **Agentic RAG engine** built with **LangGraph**, combining vector + keyword retrieval (**pgvector, RRF fusion**) for **83% retrieval accuracy**, with **human-in-the-loop checkpointing** before high-risk actions like refunds or cancellations.
- 🔌 **MCP server** exposing **8+ idempotent tools**, backed by a **3-tier memory system** (short-term, episodic, semantic) so the agent keeps persistent context across sessions and never double-executes an action.
- ⏱️ **Automated workflows**: a **Redis/arq** background scheduler auto-triages incoming tickets and monitors SLAs every 5 minutes, no manual intervention required.
- 🔐 **Security**: strict **JWT-based RBAC**, protecting every tool call the agent can make.
- 🐳 **DevOps**: multi-stage **Docker** deployment across **7 services**, full **Langfuse** tracing for LLM observability, and dedicated **prompt-injection defense evaluation**.

<details>
<summary><b>Why it matters</b></summary>
<br/>
Giving an LLM agent real tools (refunds, cancellations, ticket updates) is risky without guardrails. This project's checkpointing, idempotent MCP tools, and RBAC exist specifically so the agent can act autonomously on low-risk tasks while a human stays in the loop for anything irreversible.
</details>

---

### 💻 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,cpp,c,java,mysql&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=react,nodejs,express,fastapi,html,css&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis&theme=dark" />
  <img src="https://img.shields.io/badge/Qdrant-DC2626?style=for-the-badge" />
  <br/>
  <img src="https://skillicons.dev/icons?i=aws,docker,kafka,githubactions,vercel,git,postman&theme=dark" /><br/>
  <img src="https://img.shields.io/badge/LangGraph-1C1C1C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG_%26_Embeddings-412991?style=for-the-badge" />
  <img src="https://skillicons.dev/icons?i=tensorflow,opencv&theme=dark" />
</p>

---

### 🧪 Testing & QA

<p align="center">
  <img src="https://img.shields.io/badge/Unit_%26_Integration_Tests-51_passing-brightgreen?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Security_Testing-Prompt_Injection_Eval-critical?style=for-the-badge"/>
</p>

Testing isn't an afterthought in these projects — it's part of how they're shipped:

| Practice | Where it's applied |
|---|---|
| ✅ **Unit & integration testing** | 51 passing tests covering routing, caching, and failover logic in **LLM Gateway** |
| 🔁 **CI/CD gating** | GitHub Actions pipelines that block merges on failing tests, on both major projects |
| 🛡️ **Adversarial / security testing** | Dedicated **prompt-injection defense evaluation** for **Support Copilot**, verifying malicious inputs can't hijack agent tool calls |
| 🧯 **Resilience testing** | Simulated provider outages to validate circuit-breaker failover with zero downtime |
| 📈 **Observability-driven QA** | **Langfuse** tracing and async logging dashboards used to catch regressions in latency, accuracy, and cache correctness in production-like conditions |

---

### 🏆 Achievements & Leadership

| | |
|---|---|
| 📜 **Design Patent Registered** | No. 481777-001 · Govt. of India, Designs Act 2000 — GPS-based microcontroller for real-time location, speed & violation monitoring |
| 🚀 **Smart India Hackathon (SIH 2025)** | Selected at institute level, competing on real-world student innovation problem statements |
| 🧩 **250+ DSA Problems Solved** | LeetCode · CodeChef (2★) · GeeksforGeeks · HackerRank |
| 🎤 **Event Manager, Codebreakers Club** | Organized **HackSphere 2.0** (500+ participants); ran AI & Web3 student workshops |

---

### 📊 GitHub Analytics

<p align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=TEJASTATODE&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&show_icons=true" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TEJASTATODE&theme=tokyonight&hide_border=true&layout=compact" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=TEJASTATODE&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=TEJASTATODE&theme=tokyonight&no-frame=true&row=1&column=6" />
</p>

<details>
<summary align="center"><b>🐍 Snake Contribution Graph</b></summary>
<br>
<p align="center">
  <img src="https://raw.githubusercontent.com/TEJASTATODE/TEJASTATODE/output/snake.svg" alt="snake animation" />
</p>
</details>

---

<p align="center">
  <i>"Building real-world AI infrastructure and full-stack systems — one commit at a time."</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?color=blue&label=Reach%20me&query=%24.email&url=https://api.github.com/users/TEJASTATODE&style=for-the-badge&logo=gmail&logoColor=white" />
</p>
