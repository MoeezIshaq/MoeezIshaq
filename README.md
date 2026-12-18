<img width="100%" src="./assets/banner.svg" alt="Moeez Ishaq, Software and AI Engineer" />

<div align="center">

[![Focus areas](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1500&color=22D3EE&center=true&vCenter=true&width=700&lines=Built+payment-routing+systems+at+RBC;AI+developer+tooling;LLM-powered+automation+and+RAG;Computer+Science+%26+BBA+%C2%B7+Wilfrid+Laurier)](https://moeezishaq.com)

[**Portfolio**](https://moeezishaq.com) &nbsp;·&nbsp; [**LinkedIn**](https://linkedin.com/in/moeez-ishaq) &nbsp;·&nbsp; [**Résumé**](https://moeezishaq.com/Moeez%20Ishaq%20-%20Resume.pdf) &nbsp;·&nbsp; [**Email**](mailto:moeezishaq.dev@gmail.com)

</div>

<br/>

I spent two co-op terms at **RBC**, most recently as an AI Engineer working on a Java/Spring Boot engine to replace the legacy Fircosoft payment-routing system behind roughly **$40T in annual wire transfers**. Before that I built LLM pipelines for security remediation and API documentation, and large-scale data ingestion on Databricks and Azure.

I study Computer Science and Business at **Wilfrid Laurier University** (3.9 GPA, Dean's List) and like solving real user problems with measurable results.

**Open to conversations about AI and software engineering roles.**

<br/>

<div align="center">

<img src="./profile-3d-contrib/profile-night-view.svg" alt="3D view of my GitHub contributions over the past year" width="70%" />

</div>

<br/>

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,java,r,graphql&perline=6" alt="Python, TypeScript, JavaScript, Java, R, GraphQL" />
<img src="https://skillicons.dev/icons?i=react,nodejs,spring,fastapi&perline=4" alt="React, Node.js, Spring Boot, FastAPI" />
<img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,supabase&perline=4" alt="MongoDB, PostgreSQL, MySQL, Supabase" />
<img src="https://skillicons.dev/icons?i=tensorflow,aws,azure,kubernetes,docker&perline=5" alt="TensorFlow, AWS, Azure, Kubernetes, Docker" />

<sub>Databricks · PySpark · pandas · NumPy · LangChain · RAG · Atlas Vector Search · IBM MQ · OpenShift · CI/CD<br/>Claude Code · GitHub Copilot · Cursor · Devin · MCP</sub>

</div>

<br/>

## Experience

**AI Engineer Co-op** · Royal Bank of Canada, Toronto · *Sep 2026 – Dec 2026*
- Built a log-replay pipeline with an IBM MQ capture tool that diffs 29 copybook fields against legacy replies. It matched **6,030 of 6,058 payments (99.5%)** across 19 production logs.
- Caught two rule-engine bugs (exact-vs-contains matching, an unparsed `IN` operator) by testing ~1,500 exit rules in a ~5,600-rule vendor set, reaching 0 failures.
- Built a Spec Kit extension with 16 lifecycle hooks that auto-captures token, cost and duration data across 8 SDLC phases and syncs to GA4.
- Contributed to an adoption portal (FastAPI, React, MongoDB) that scores 15,000+ repositories across 6 adoption tiers.
- Worked on the Java/Spring Boot replacement for the Fircosoft payment-routing system, implementing correspondent-bank routing logic from copybook inputs.

**Software Engineer Co-op** · Royal Bank of Canada, Toronto · *Jan 2026 – Apr 2026*
- Automated documentation for **47 internal APIs** with an LLM pipeline that publishes to Confluence via MCP, supporting an AI initiative estimated to save ~$700K a year.
- Reduced vulnerability remediation to one PR merge with a LangChain pipeline that detects, fixes, tests and raises the pull request.
- Cut Client ID Visualizer response time by ~50% by parallelizing GraphQL and REST calls with `CompletableFuture` on OpenShift.

**Data Engineer Co-op** · Mattamy Homes, Mississauga · *May 2025 – Aug 2025*
- Fixed Spark driver OOM crashes by rewriting an R `reshape2` melt in PySpark, saving 30–40 minutes per run.
- Built Databricks pipelines that normalize housing data from multiple real estate boards into a data lake, 45,000+ records a month.

<br/>

## Selected projects

### [Lab Chain-of-Custody Agent](https://github.com/SarimEkram/Custody-OS)
*Agents in Context Hackathon 2026, MongoDB*

An AI custody agent for forensic and clinical labs. Every action is auditable through an insert-only MongoDB Atlas ledger with a real-time kill switch, and a RAG audit engine lets staff search custody records in plain English. 43 FastAPI endpoints, Atlas Vector Search over 1024-dimension embeddings.

`Python` `FastAPI` `MongoDB Atlas` `React` `TypeScript`

### [AI-Powered Navigation Assistant](https://github.com/emaadqazi/NexHacks2025)
*NexHacks 2026, Carnegie Mellon University*

Voice-guided indoor navigation for visually impaired users. Spoken requests become step-by-step routes through Gemini and ElevenLabs, and live voice alerts fire within 2 seconds of an obstacle being detected.

`TypeScript` `React` `Gemini` `ElevenLabs` `Overshoot AI`

### More

| Project | What it does | Stack |
|:--|:--|:--|
| [Music Sequence Predictor](https://github.com/MoeezIshaq/Music_Predictor) | Dilated Conv1D + LSTM on Bach chorales, ~82% validation next-note accuracy | Python, TensorFlow, Keras |
| [Stocks Fantasy League](https://github.com/emaadqazi/InvestorsArena) | Fantasy league ranked by hourly Alpha Vantage market data | TypeScript, React, Supabase, Firebase |
| [Car Browsing Application](https://github.com/MoeezIshaq/carhub) | Lightning Web Components UI with Java-built SQL filtering | Java, SQL, LWC |
| [Real Estate DBMS GUI](https://github.com/MoeezIshaq/Real_Estate_DBMS_GUI) | PyQt desktop app with full CRUD and validation on MySQL | Python, PyQt, MySQL |

<br/>

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-art/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile-art/snake.svg" />
  <img alt="Snake eating my GitHub contribution graph" src="./profile-art/snake.svg" width="100%" />
</picture>

<img height="165" src="https://github-readme-stats.vercel.app/api?username=MoeezIshaq&show_icons=true&hide_border=true&bg_color=0d1117&title_color=22d3ee&icon_color=22d3ee&text_color=c9d1d9" alt="GitHub stats" />
<img height="165" src="https://streak-stats.demolab.com?user=MoeezIshaq&hide_border=true&background=0d1117&ring=22d3ee&fire=22d3ee&currStreakLabel=22d3ee&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" alt="GitHub streak" />

<sub>Public activity only. Most of my co-op work lives in private repositories.</sub>

</div>

<br/>

## Education and certifications

**Wilfrid Laurier University**, B.Sc. Computer Science and BBA (double degree), 2023–2028. GPA 3.9 / 4.0, Dean's List.

Salesforce Platform Developer I · Platform App Builder · Administrator · AI Associate<br/>
Databricks Certified Fundamentals · JPMorgan Chase Software Engineering (Forage simulation)

<br/>

<div align="center"><sub>The banner and activity graphics are generated in this repo (<code>assets/</code>, <code>.github/workflows/</code>). Released under the <a href="./LICENSE">MIT License</a>.</sub></div>
