<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0d1117,50:003b14,100:00FF41&text=Bhushan%20Wayal&fontColor=FFFFFF&fontSize=58&fontAlignY=36&desc=Backend%20%E2%80%A2%20Security%20%E2%80%A2%20Systems%20%E2%80%A2%20AI%20Agents&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="header"/>

<a href="https://github.com/wayalbhushan"><img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=22&pause=1000&color=00FF41&center=true&vCenter=true&width=700&lines=%3E_root%40aegis%3A~%23+whoami;Final+year+CSE+%40+IIIT+Bhopal;I+build+backends+and+AI+agents...;...then+I+try+to+break+them;AIR+87+National+CTF+%7C+CARTP+Certified" alt="typing"/></a>

<p>
<a href="https://www.linkedin.com/in/bhushan-wayal-b71w44/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:wayalbhushan7144@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://bhushan-sys.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

<p>
<img src="https://img.shields.io/badge/Intern-Korelex%20AI-00C853?style=flat-square&logo=github&logoColor=white" alt="Korelex"/>
<img src="https://img.shields.io/badge/AIR%2087-National%20CTF-FF1744?style=flat-square&logo=hackthebox&logoColor=white" alt="AIR 87"/>
<img src="https://img.shields.io/badge/CARTP-Azure%20Red%20Team-0078D4?style=flat-square" alt="CARTP"/>
<img src="https://img.shields.io/badge/CNSP-Certified-FF9800?style=flat-square&logo=letsencrypt&logoColor=white" alt="CNSP"/>
<img src="https://img.shields.io/badge/Open%20to-SDE%20%7C%20Backend%20%7C%20AI-00C853?style=flat-square&logo=github&logoColor=white" alt="Open to work"/>
<img src="https://komarev.com/ghpvc/?username=wayalbhushan&style=flat-square&color=00FF41&label=Profile%20views" alt="views"/>
</p>

</div>

## About me

- I build **backend systems, AI agents and full-stack apps**, then test them the way an attacker would
- I like writing the hard part myself: a hand-made HNSW index in **NexusDB**, raw PCAP parsing in **Aegis DPI**, my own MCP server in **Warden**
- I care about proof: benchmarks, labeled eval sets and tests, not "it works on my machine"
- Co-Coordinator of **Xploit**, IIIT Bhopal's cybersecurity club (700+ members), where I design the CTF challenges myself

## Work

<table>
<tr>
<td valign="top">
<h3>Intern @ Korelex AI &nbsp;<sub>Remote · Oct 2026 to present</sub></h3>
<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,githubactions,linux&theme=dark" height="36" alt="stack"/>
<br/><br/>
<b>Led the AI-BOM (AI bill of materials) feature in KorelexOne</b>, Korelex AI's compliance platform, from research and planning to a live release. Customers see every AI model, AI package and MCP server in their code, with prioritised risks and ready-made fix prompts for AI coding assistants.

- Built <a href="https://github.com/korelex/aibom"><b>aibom</b></a>, the company's open-source AI supply-chain scanner (1,000+ automated tests, Python 3.9 to 3.14, Windows and Linux). It finds AI models in code, vulnerable AI packages, MCP config risks, leaked AI keys and unsafe model files
- Outputs **CycloneDX 1.6** AI-BOMs and **SARIF** that pins each finding to the exact line of a pull request
- Three ways to scan, each with a privacy promise: local scans with a preview of exactly what gets sent, GitHub Actions checks authenticated with **GitHub OIDC** (no stored secrets), and public repos scanned in an isolated, network-less container that is deleted afterwards
- Only allow-listed facts are accepted; a result carrying code, keys or unknown fields is refused whole. Data is append-only with row-level security between workspaces
- Hash-verified numbered releases, and every new test proven to fail without its fix

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/CycloneDX-1C2D5A?style=flat-square" alt="CycloneDX"/> <img src="https://img.shields.io/badge/SARIF-6E40C9?style=flat-square" alt="SARIF"/> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"/>
&nbsp;<a href="https://github.com/korelex/aibom"><img src="https://img.shields.io/badge/aibom-Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a>
<img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square" alt="license"/>
</td>
</tr>
</table>

## Featured projects

<table>
<tr>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/warden">Warden</a></h3>
<img src="https://skillicons.dev/icons?i=go,postgres,redis&theme=dark" height="40" alt="stack"/><br/><br/>
<b>API gateway with a built-in MCP server</b><br/><br/>
<sub>Go gateway in front of backend services that AI agents query through 3 structured MCP tools. Redis rate limiting adds under 3.5 ms per request.</sub><br/><br/>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"/><br/><br/>
<a href="https://github.com/wayalbhushan/warden"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a>
</td>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/SupportLens">SupportLens</a></h3>
<img src="https://skillicons.dev/icons?i=python,fastapi&theme=dark" height="40" alt="stack"/><br/><br/>
<b>AI customer support agent, measured properly</b><br/><br/>
<sub>Sorts messages into 8 intents, drafts replies, hands off to a human when unsure. 77.5% accuracy vs 48.3% for keywords on 200 hand-labeled messages.</sub><br/><br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/> <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq"/><br/><br/>
<a href="https://github.com/wayalbhushan/SupportLens"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a> <a href="https://supportlens-4vzrcjh9bgbw8vjkyvmbtx.streamlit.app/"><img src="https://img.shields.io/badge/Live%20Demo-00C853?style=flat-square&logo=vercel&logoColor=white" alt="Live"/></a>
</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/A.S.T.R.A">ASTRA</a></h3>
<img src="https://skillicons.dev/icons?i=python,flask,redis,postgres,sklearn&theme=dark" height="40" alt="stack"/><br/><br/>
<b>Android malware intelligence platform</b><br/><br/>
<sub>Dual Random Forest ensemble (94.27% / 99.1%) with SHAP on every verdict, plus a Certificate Pivot Engine that exposes whole malware campaigns.</sub><br/><br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask"/> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/><br/><br/>
<a href="https://github.com/wayalbhushan/A.S.T.R.A"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a>
</td>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/NexusDB">NexusDB</a></h3>
<img src="https://skillicons.dev/icons?i=cpp,nextjs&theme=dark" height="40" alt="stack"/><br/><br/>
<b>Vector database written from scratch</b><br/><br/>
<sub>Hand-written HNSW index in C++17 with 5.4x lower query latency than brute force, a custom HTTP server, and fully offline RAG.</sub><br/><br/>
<img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/><br/><br/>
<a href="https://github.com/wayalbhushan/NexusDB"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a>
</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/CursorWire">CursorWire</a></h3>
<img src="https://skillicons.dev/icons?i=react,ts&theme=dark" height="40" alt="stack"/><br/><br/>
<b>Real-time multiplayer cursors, no library</b><br/><br/>
<sub>Live cursors and reactions on the raw WebSocket API, with 100 ms interpolation, 30/sec throttling, heartbeats and sequence numbers.</sub><br/><br/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square" alt="WebSocket"/><br/><br/>
<a href="https://github.com/wayalbhushan/CursorWire"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a> <a href="https://cursor-wire.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-00C853?style=flat-square&logo=vercel&logoColor=white" alt="Live"/></a>
</td>
<td width="50%" valign="top" align="center">
<h3><a href="https://github.com/wayalbhushan/SplitLedger">SplitLedger</a></h3>
<img src="https://skillicons.dev/icons?i=django,postgres,react&theme=dark" height="40" alt="stack"/><br/><br/>
<b>Group expenses in the fewest payments</b><br/><br/>
<sub>Settles who-owes-whom in at most N-1 payments, with exact-decimal money math in one service layer and 9 tests on the settlement logic.</sub><br/><br/>
<img src="https://img.shields.io/badge/Django%20REST-092E20?style=flat-square&logo=django&logoColor=white" alt="Django REST"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"/><br/><br/>
<a href="https://github.com/wayalbhushan/SplitLedger"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code"/></a> <a href="https://split-ledger-peach.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-00C853?style=flat-square&logo=vercel&logoColor=white" alt="Live"/></a>
</td>
</tr>
</table>

## More builds

<table>
<tr>
<td width="33%" valign="top" align="center">
<a href="https://github.com/wayalbhushan/aegis-dpi"><b>Aegis DPI</b></a><br/><br/>
<img src="https://skillicons.dev/icons?i=cpp,cmake,linux&theme=dark" height="32" alt="stack"/><br/>
<sub>Multithreaded packet inspector: 16 workers, 580K+ packets, TLS SNI extraction</sub><br/><br/>
<img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17"/> <img src="https://img.shields.io/badge/Multithreading-555555?style=flat-square" alt="Multithreading"/>
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/wayalbhushan/lenny-growth-assistant"><b>Lenny Growth Assistant</b></a><br/><br/>
<img src="https://skillicons.dev/icons?i=python,fastapi,supabase&theme=dark" height="32" alt="stack"/><br/>
<sub>RAG chat agent that cites the guest and episode behind each answer</sub><br/><br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase"/> <img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API"/>
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/wayalbhushan/vaultx"><b>VaultX</b></a><br/><br/>
<img src="https://skillicons.dev/icons?i=react,nodejs,express,mongodb&theme=dark" height="32" alt="stack"/><br/>
<sub>Full-stack secrets manager with JWT rotation, 2FA and AES-256</sub><br/><br/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"/> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
</td>
</tr>
<tr>
<td width="33%" valign="top" align="center">
<a href="https://github.com/wayalbhushan/FinTrack"><b>FinTrack</b></a><br/><br/>
<img src="https://skillicons.dev/icons?i=java,spring,postgres&theme=dark" height="32" alt="stack"/><br/>
<sub>Finance REST API with multi-tenant isolation and full test suite</sub><br/><br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</td>
<td width="33%" valign="top" align="center">
<b>MeshPay</b><br/><br/>
<img src="https://skillicons.dev/icons?i=java,spring&theme=dark" height="32" alt="stack"/><br/>
<sub>Offline payments over a device mesh, idempotent settlement</sub><br/><br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
</td>
<td width="33%" valign="top" align="center">
<b>BFV-PQC</b><br/><br/>
<img src="https://skillicons.dev/icons?i=python&theme=dark" height="32" alt="stack"/><br/>
<sub>Post-quantum batch auth for IoT, O(N) to O(1) verification</sub><br/><br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Pyfhel-3776AB?style=flat-square&logo=python&logoColor=white" alt="Pyfhel"/>
</td>
</tr>
<tr>
<td width="33%" valign="top" align="center">
<b>VulnSense-Pro</b><br/><br/>
<img src="https://skillicons.dev/icons?i=python,linux&theme=dark" height="32" alt="stack"/><br/>
<sub>Network IDS: DNS exfiltration and exposed-credential detection</sub><br/><br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Multithreading-555555?style=flat-square" alt="Multithreading"/>
</td>
<td width="33%" valign="top" align="center">
<b>Nonce</b><br/><br/>
<img src="https://skillicons.dev/icons?i=react&theme=dark" height="32" alt="stack"/><br/>
<sub>TOTP authenticator that keeps secrets in Keychain and Keystore</sub><br/><br/>
<img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=white" alt="React Native"/>
</td>
<td width="33%" valign="top" align="center">
<a href="https://github.com/wayalbhushan/Identity-Reconciliation"><b>Identity Reconciliation</b></a><br/><br/>
<img src="https://skillicons.dev/icons?i=nodejs,ts,postgres&theme=dark" height="32" alt="stack"/><br/>
<sub>Merges identity records with graph components and ACID transactions</sub><br/><br/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</td>
</tr>
</table>

## Tech stack

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=go,cpp,c,python,java,ts,js,bash&theme=dark" alt="languages"/>

**Backend and frameworks**<br/>
<img src="https://skillicons.dev/icons?i=fastapi,django,flask,spring,nodejs,express,react,nextjs&theme=dark" alt="backend"/>

**Data, DevOps and cloud**<br/>
<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,supabase,docker,githubactions,aws,azure,linux,git,vercel&theme=dark" alt="devops"/>

**AI and LLMs**<br/>
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/> <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/> <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP"/> <img src="https://img.shields.io/badge/RAG-0F9D58?style=for-the-badge" alt="RAG"/> <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector"/> <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" alt="Groq"/>

**Security tooling**<br/>
<img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/> <img src="https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" alt="Metasploit"/> <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap"/> <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman"/> <img src="https://img.shields.io/badge/sqlmap-B22222?style=for-the-badge" alt="sqlmap"/> <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=for-the-badge" alt="MITRE ATT&CK"/>

</div>

## Achievements

<div align="center">

<img src="https://img.shields.io/badge/AIR%2087-National%20Web%20Exploitation%20CTF-FF1744?style=for-the-badge&logo=hackthebox&logoColor=white" alt="AIR 87"/>
<img src="https://img.shields.io/badge/CTFs-25%2B%20International-C51162?style=for-the-badge&logo=tryhackme&logoColor=white" alt="CTFs"/>
<br/>
<img src="https://img.shields.io/badge/CARTP-Altered%20Security-0078D4?style=for-the-badge" alt="CARTP"/>
<img src="https://img.shields.io/badge/CNSP-The%20SecOps%20Group-FF9800?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="CNSP"/>
<br/>
<img src="https://img.shields.io/badge/Xploit-Co--Coordinator%20%C2%B7%20700%2B%20members-00C853?style=for-the-badge&logo=github&logoColor=white" alt="Xploit"/>
<img src="https://img.shields.io/badge/RootRush-CTF%20%C2%B7%20300%2B%20players-6E40C9?style=for-the-badge" alt="RootRush"/>

</div>

<p align="center"><sub>Intern, Korelex AI (remote, current) &nbsp;•&nbsp; Information Security Intern, NIT Bhopal</sub></p>

## GitHub activity

<div align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=wayalbhushan&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00FF41&icon_color=00FF41&text_color=c9d1d9&count_private=true&rank_icon=github" alt="stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wayalbhushan&layout=compact&hide_border=true&bg_color=0d1117&title_color=00FF41&text_color=c9d1d9&langs_count=8" alt="languages"/>
<br/>
<img src="https://streak-stats.demolab.com?user=wayalbhushan&hide_border=true&background=0d1117&ring=00FF41&fire=00FF41&currStreakLabel=00FF41&sideLabels=c9d1d9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8b949e&stroke=30363d" alt="streak"/>
<br/><br/>
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=wayalbhushan&bg_color=0d1117&color=c9d1d9&line=00FF41&point=FFFFFF&area=true&area_color=00FF41&hide_border=true&title_color=00FF41" alt="activity graph"/>
<br/><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wayalbhushan/wayalbhushan/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/wayalbhushan/wayalbhushan/output/github-contribution-grid-snake.svg" alt="snake eating my contributions"/>
</picture>
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:00FF41,50:003b14,100:0d1117&section=footer" width="100%" alt="footer"/>
