<h1 align="center">Aadesh Malani</h1>

<p align="center">
  Backend engineer working on data-intensive systems.<br>
  Currently going deep on distributed systems fundamentals, and publishing the notes as I go.
</p>

<p align="center">
  <a href="https://thequantummenece.github.io/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=googlechrome&logoColor=6ED6D6" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/aadesh-malani/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"></a>
  <a href="https://leetcode.com/u/thequantumguy/"><img src="https://img.shields.io/badge/LeetCode-0D1117?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode"></a>
  <a href="https://codeforces.com/profile/thequantumguy"><img src="https://img.shields.io/badge/Codeforces-0D1117?style=for-the-badge&logo=codeforces&logoColor=1F8ACB" alt="Codeforces"></a>
  <a href="https://thequantummenece.itch.io/"><img src="https://img.shields.io/badge/itch.io-0D1117?style=for-the-badge&logo=itchdotio&logoColor=FA5C5C" alt="itch.io"></a>
</p>

---

## What I work on

Software Engineer at **Innovaccer**, building backend services and distributed data pipelines. In practice: Django and DRF, Celery task orchestration on Redis, multi-database routing across PostgreSQL and Snowflake, and forecasting engines over healthcare claims data at multi-tenant scale. C++ for algorithms and contest problem-solving.

The layer I find most interesting is where algorithms meet architecture — why a system reaches for quorum agreement instead of synchronous replication, where a consistency model actually breaks under partition, what an index really costs you on the write path.

<br>

## Currently learning

A structured, self-directed curriculum with three tracks running in parallel. I write every topic up rather than passively reading.

| Track | Primary sources | Where I am |
| :--- | :--- | :--- |
| **Distributed Systems** | *Designing Data-Intensive Applications* (2nd ed.) &middot; *Building Microservices* | Replication and consistency, linearizability, Raft leader election and log replication |
| **Algorithms** | *Introduction to Algorithms* (CLRS) &middot; *Graph Algorithms* (Needham) | Binary search on answer space, two pointers and sliding window, monotonic stack and deque, prefix sums, recursion and trees. Graphs and DP next |
| **Operating Systems** | Virtualization &rarr; concurrency &rarr; persistence | Process abstraction and CPU virtualization |

System design notes, written up lecture by lecture: **[thequantummenece/System_Design](https://github.com/thequantummenece/System_Design)**

<br>

## Selected projects

### [Stockloss](https://github.com/thequantummenece/StockLoss) &nbsp;<img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB"> <img src="https://img.shields.io/badge/Django-0D1117?style=flat-square&logo=django&logoColor=44B78B"> <img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1"> <img src="https://img.shields.io/badge/Redis-0D1117?style=flat-square&logo=redis&logoColor=FF4438">

Full-stack stock investing and social platform. Django 5.2 across 6 decoupled apps with 58 tests, serving live US and NSE/BSE market data through a cached service layer with concurrent fetches, plus portfolio tracking, communities, a friends graph, and real-time 1:1 chat.

The part worth reading is the ORM work: `F()` expressions to eliminate update race conditions, `aggregate()` and annotations to kill N+1 queries, enforced by a regression test that asserts an **O(1) inbox query count regardless of friend count**. Hardened with CSRF, SSRF-safe symbol whitelisting, a cache-backed rate limiter, Sentry, and Docker; migrated SQLite to PostgreSQL with Redis and Celery cache warming.

### [Two Balls](https://github.com/thequantummenece/Two_balls) &nbsp;<img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB"> <img src="https://img.shields.io/badge/Pygame-0D1117?style=flat-square&logo=python&logoColor=8FD400"> <img src="https://img.shields.io/badge/WebAssembly-0D1117?style=flat-square&logo=webassembly&logoColor=654FF0">

Procedural maze puzzle engine, compiled to WebAssembly via pygbag and playable in the browser — **[play it here](https://thequantummenece.itch.io/)**.

Six maze-generation algorithms (Recursive Backtracker, Prim, Kruskal, Recursive Division, Eller, Binary Tree) behind a single factory interface. A BFS pursuit AI using parent-pointer reconstruction at **O(V+E) time and O(V) memory**, recalculating six times per second, plus a double-BFS graph-diameter search to place spawn points at maximum maze distance. A 60Hz fixed-timestep accumulator decouples physics from render framerate, and the codebase splits into 8 layered packages with zero game logic in the rendering layer.

### [Portfolio site](https://thequantummenece.github.io/) &nbsp;<img src="https://img.shields.io/badge/Three.js-0D1117?style=flat-square&logo=threedotjs&logoColor=FFFFFF"> <img src="https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F7DF1E">

Interactive 3D portfolio built with Three.js, deployed on GitHub Pages.

<br>

## Tech

**Languages**

<img src="https://img.shields.io/badge/C++-0D1117?style=flat-square&logo=cplusplus&logoColor=00599C"> <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB"> <img src="https://img.shields.io/badge/SQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1"> <img src="https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F7DF1E">

**Backend**

<img src="https://img.shields.io/badge/Django-0D1117?style=flat-square&logo=django&logoColor=44B78B"> <img src="https://img.shields.io/badge/DRF-0D1117?style=flat-square&logo=django&logoColor=A30000"> <img src="https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=009688"> <img src="https://img.shields.io/badge/Celery-0D1117?style=flat-square&logo=celery&logoColor=37814A"> <img src="https://img.shields.io/badge/Gunicorn-0D1117?style=flat-square&logo=gunicorn&logoColor=499848">

**Data**

<img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1"> <img src="https://img.shields.io/badge/Snowflake-0D1117?style=flat-square&logo=snowflake&logoColor=29B5E8"> <img src="https://img.shields.io/badge/Redis-0D1117?style=flat-square&logo=redis&logoColor=FF4438"> <img src="https://img.shields.io/badge/pandas-0D1117?style=flat-square&logo=pandas&logoColor=E7EAF3"> <img src="https://img.shields.io/badge/NumPy-0D1117?style=flat-square&logo=numpy&logoColor=4DABCF">

**Infrastructure and observability**

<img src="https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED"> <img src="https://img.shields.io/badge/Kubernetes-0D1117?style=flat-square&logo=kubernetes&logoColor=326CE5"> <img src="https://img.shields.io/badge/AWS-0D1117?style=flat-square&logo=amazonwebservices&logoColor=FF9900"> <img src="https://img.shields.io/badge/Azure-0D1117?style=flat-square&logo=microsoftazure&logoColor=0078D4"> <img src="https://img.shields.io/badge/GitLab_CI-0D1117?style=flat-square&logo=gitlab&logoColor=FC6D26"> <img src="https://img.shields.io/badge/OpenTelemetry-0D1117?style=flat-square&logo=opentelemetry&logoColor=F5A800"> <img src="https://img.shields.io/badge/Sentry-0D1117?style=flat-square&logo=sentry&logoColor=8B5CF6">

**Frontend**

<img src="https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=61DAFB"> <img src="https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=38BDF8"> <img src="https://img.shields.io/badge/Three.js-0D1117?style=flat-square&logo=threedotjs&logoColor=FFFFFF">

<br>

## Problem solving

<p align="center">
  <img src="https://leetcard.jacoblin.cool/thequantumguy?theme=nord&font=Karla&ext=heatmap" alt="LeetCode stats" width="500">
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=thequantummenece&show_icons=true&hide_border=true&bg_color=00000000&title_color=6ED6D6&text_color=8B95A5&icon_color=FFA116&hide=issues" alt="GitHub stats" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=thequantummenece&layout=compact&hide_border=true&bg_color=00000000&title_color=6ED6D6&text_color=8B95A5&langs_count=6" alt="Top languages" height="165">
</p>
