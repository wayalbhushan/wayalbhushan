<div align="center">

<a href="https://github.com/wayalbhushan">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=26&pause=1000&color=00FF41&center=true&vCenter=true&width=900&lines=%3E_root%40aegis%3A~%23+whoami;Bhushan+Wayal;Backend+%2B+Security+%2B+Systems+Engineer;Go+%7C+C%2B%2B+%7C+Python+%7C+AI+Agents;AIR+87+National+CTF+%7C+CARTP+Certified" alt="Typing SVG" />
</a>

<p>
  <a href="https://www.linkedin.com/in/bhushan-wayal-b71w44/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:wayalbhushan7144@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://bhushan-sys.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Final%20Year%20CSE-IIIT%20Bhopal-00FF41?style=flat-square" alt="IIIT Bhopal"/>
  <img src="https://img.shields.io/badge/AIR%2087-Web%20Exploitation%20CTF-red?style=flat-square" alt="AIR 87"/>
  <img src="https://img.shields.io/badge/CARTP-Certified-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="CARTP"/>
  <img src="https://img.shields.io/badge/CNSP-Certified-orange?style=flat-square" alt="CNSP"/>
  <img src="https://img.shields.io/badge/Open%20to-SDE%20%7C%20Backend%20%7C%20AI%20roles-00FF41?style=flat-square" alt="Open to work"/>
</p>

</div>

---

### `$ cat about.txt`

I'm a final year CS student at IIIT Bhopal who likes to understand how things work underneath before using them. That's why NexusDB has a hand-written HNSW index instead of a FAISS wrapper, why Aegis DPI parses raw PCAP bytes itself, and why Warden ships its own MCP server.

- 🔧 I build **backend systems, AI agents and full-stack apps**, and I test them like an attacker would
- 🧪 I care about proof: benchmarks, eval sets and tests, not just "it works on my machine"
- 🛡️ Co-Coordinator of **Xploit**, IIIT Bhopal's cybersecurity club (700+ members), where I design CTF challenges myself
- 💬 Happy to talk backend design, security, or why your favorite library is slower than it should be

---

### `$ ls ./featured`

<table>
<tr>
<td width="50%" valign="top">

#### 🔑 [Warden](https://github.com/wayalbhushan/warden)
**API gateway with a built-in MCP server**

A Go gateway in front of backend services that AI agents can query through 3 structured MCP tools. Redis sliding-window rate limiting adds under **3.5 ms** per request, and all 7 build phases were tested on their own, failure cases included.

`Go` `PostgreSQL` `Redis` `MCP`

</td>
<td width="50%" valign="top">

#### 🎧 [SupportLens](https://github.com/wayalbhushan/SupportLens) &nbsp;·&nbsp; [Live ↗](https://supportlens-4vzrcjh9bgbw8vjkyvmbtx.streamlit.app/)
**AI customer support agent, measured properly**

Sorts each message into 8 intents, drafts a reply, and hands off to a human when unsure. Scored **77.5%** intent accuracy against 48.3% for keyword matching, on a hand-labeled set of 200 real messages with an LLM-as-judge. 47 pytest tests.

`Python` `FastAPI` `Gemini` `Groq`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🔍 [ASTRA](https://github.com/wayalbhushan/A.S.T.R.A)
**Android malware intelligence platform**

Dual-model Random Forest ensemble (**94.27% / 99.1%** accuracy) with SHAP explanations on every verdict. A Certificate Pivot Engine links apps signed by the same certificate to expose whole campaigns. Async Celery + Redis pipeline, STIX 2.1 export.

`Python` `Flask` `Celery` `Redis` `PostgreSQL`

</td>
<td width="50%" valign="top">

#### ⚡ [NexusDB](https://github.com/wayalbhushan/NexusDB)
**Vector database written from scratch**

Custom HNSW index in C++17 with **5.4x** lower query latency than brute force, a hand-written HTTP server, and a fully offline RAG pipeline through Ollama. Next.js console for watching it work.

`C++17` `HNSW` `SIMD/AVX` `Ollama`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🖱️ [CursorWire](https://github.com/wayalbhushan/CursorWire) &nbsp;·&nbsp; [Live ↗](https://cursor-wire.vercel.app/)
**Real-time multiplayer cursors, no library**

Everyone in a room sees each other's cursors and reactions live, on the raw WebSocket API. 100 ms interpolation, 30/sec throttling, a 10 s heartbeat, retry with backoff, and sequence numbers to drop late packets.

`React` `TypeScript` `WebSocket`

</td>
<td width="50%" valign="top">

#### 💸 [SplitLedger](https://github.com/wayalbhushan/SplitLedger) &nbsp;·&nbsp; [Live ↗](https://split-ledger-peach.vercel.app/)
**Group expenses settled in the fewest payments**

Turns who-owes-whom into at most N-1 payments for N people. Django REST Framework on PostgreSQL with a React front end, exact-decimal money math in one service layer, and 9 tests on the settlement logic.

`Django REST` `PostgreSQL` `React`

</td>
</tr>
</table>

---

### `$ ls ./more-projects`

| Project | What it is | Stack |
|---|---|---|
| 🛡️ [**Aegis DPI**](https://github.com/wayalbhushan/aegis-dpi) | Multithreaded packet inspector: 1 reader, 4 load balancers, 16 workers, 580K+ packets, TLS SNI extraction, lock-free design | `C++17` `CMake` |
| 📚 [**Lenny Growth Assistant**](https://github.com/wayalbhushan/lenny-growth-assistant) | RAG chat agent over podcast transcripts that cites the guest and episode behind every answer | `FastAPI` `Supabase` `pgvector` `Ollama` |
| 🔓 [**VaultX**](https://github.com/wayalbhushan/vaultx) | Full-stack secrets manager with JWT refresh rotation, 2FA and AES-256; I found and fixed a 2FA bypass and an IDOR in my own code | `React` `Node.js` `MongoDB` |
| 💰 [**FinTrack**](https://github.com/wayalbhushan/FinTrack) | Personal finance REST API with multi-tenant isolation, JWT blacklisting and unit, integration and E2E tests | `Java` `Spring Boot` `PostgreSQL` |
| 📱 **MeshPay** | Offline payments over a simulated device-to-device mesh, with hybrid RSA-OAEP/AES-GCM encryption and idempotent settlement | `Java` `Spring Boot` |
| 🔐 **BFV-PQC** | Post-quantum batch authentication for IoT using BFV homomorphic encryption, O(N) to O(1) verification (supervised research) | `Python` `Pyfhel` |
| 🕵️ **VulnSense-Pro** | Network IDS with a multithreaded TUI, entropy-based DNS exfiltration detection and exposed-credential sniffing | `Python` |
| 🔑 **Nonce** | TOTP authenticator app that keeps secrets in the OS Keychain and Keystore | `React Native` |
| 🔗 [**Identity Reconciliation**](https://github.com/wayalbhushan/Identity-Reconciliation) | Merges fragmented identity records with graph connected components, ACID transactions to block race conditions | `Node.js` `TypeScript` `Postgres` |

---

### `$ cat stack.txt`

**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=go,cpp,c,python,java,ts,js,bash&theme=dark" alt="Languages"/>
</p>

**Backend, Frontend and Data**
<p>
  <img src="https://skillicons.dev/icons?i=fastapi,django,flask,spring,nodejs,express,react,nextjs,postgres,mongodb,redis,supabase&theme=dark" alt="Backend and data"/>
</p>

**DevOps and Cloud**
<p>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,aws,azure,linux,git,vercel&theme=dark" alt="DevOps"/>
</p>

**AI and Security:** RAG, MCP, embeddings, LLM evaluation, Ollama, Gemini, Groq, scikit-learn, SHAP &nbsp;|&nbsp; Burp Suite, VAPT, malware analysis, MITRE ATT&CK, deep packet inspection

---

### `$ cat achievements.log`

- 🥇 **AIR 87 in India** in web exploitation CTF, plus 25+ international CTFs
- 🎯 **Co-Coordinator, Xploit** (IIIT Bhopal cybersecurity club, 700+ members, 20+ live competitions run)
- 🚩 Built and ran **RootRush**, a CTF with 300+ participants
- 🔰 **CARTP** (Certified Red Team Professional for Azure), Altered Security
- 🛡️ **CNSP** (Certified Network Security Practitioner), The SecOps Group
- 💼 **Penetration Tester**, TCR Security &nbsp;|&nbsp; **Information Security Intern**, NIT Bhopal

---

### `$ ./stats --live`

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=wayalbhushan&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00FF41&icon_color=00FF41&text_color=c9d1d9&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wayalbhushan&layout=compact&hide_border=true&bg_color=0d1117&title_color=00FF41&text_color=c9d1d9" alt="Top languages"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=wayalbhushan&hide_border=true&background=0d1117&ring=00FF41&fire=00FF41&currStreakLabel=00FF41&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" alt="Streak"/>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake.svg" alt="snake animation"/>
  </picture>
</p>

<div align="center">
  <i>"I build the tools that run the backend, then I try to break them."</i>
  <br/><br/>
  <img src="https://komarev.com/ghpvc/?username=wayalbhushan&style=flat-square&color=00FF41" alt="Profile views"/>
</div>
