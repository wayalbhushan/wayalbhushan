<div align="center">

<a href="https://github.com/wayalbhushan">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=26&pause=1000&color=00FF41&center=true&vCenter=true&width=900&lines=%3E_root%40aegis%3A~%23+whoami;Bhushan+Wayal;Security+%2B+Backend+%2B+Systems+Engineer;C%2B%2B+%7C+Go+%7C+Applied+ML+%7C+Offensive+Security;AIR+87+National+CTF+%7C+Building+ASTRA" alt="Typing SVG" />
</a>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?color=00FF41&label=Profile%20Views&query=count&url=https://api.countapi.xyz/hit/wayalbhushan/github-readme&style=for-the-badge" alt="Profile Views"/>
  <img src="https://img.shields.io/badge/Final%20Year-IIIT%20Bhopal-00FF41?style=for-the-badge" alt="IIIT Bhopal"/>
  <img src="https://img.shields.io/badge/AIR%2087-Web%20Exploitation%20CTF-red?style=for-the-badge" alt="AIR 87"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bhushan-wayal-b71w44/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:wayalbhushan7144@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://bhushan-sys.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://github.com/wayalbhushan" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-24292E?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

</div>

<br/>

I'm a final year CS student at IIIT Bhopal, and most of my time goes into figuring out how things actually work underneath rather than just using a library, but understanding why it exists in the first place. That's why NexusDB has a hand-written HNSW index instead of a wrapper around FAISS, why Aegis DPI parses raw PCAP bytes instead of calling a packet-capture library, and why Warden ships its own MCP server instead of bolting one on from a template.

Outside of building, I co-coordinate **Xploit**, IIIT Bhopal's cybersecurity club (700+ members). I design CTF challenges myself rather than just hosting them, because teaching someone to think like an attacker is a very different skill from teaching them to patch a known CVE. I built and ran **RootRush**, a CTF with 300+ participants, from scratch. I hold **AIR 87 nationally** in web exploitation CTF and have competed in 25+ CTFs internationally.

Lately I've been spending as much time on backend and AI-agentic systems as on security: building API gateways with MCP servers, RAG agents, and full-stack apps, while still keeping the same habit of writing the hard part myself instead of reaching for a library.

<br/>

## ⚡ Currently Building

```
[■■■■■■■■■□□] ASTRA v2: adding self-extracted C2/IOC detection + campaign correlation graph
[■■■■■■■■■■] CARTP: Altered Security's Azure Red Team certification — passed
[■■■■■■■■■■] CNSP: Certified Network Security Practitioner — passed
[■■□□□□□□□□] Writing technical breakdowns of ASTRA's architecture: first post coming soon
```

<br/>

## 🛠️ Engineering & Security Arsenal

<table>
<tr>
<td width="30%"><b>Systems & Core</b></td>
<td>C/C++17, Multithreading, Lock-Free Concurrency, SIMD (AVX), Cache Optimization, Memory Internals</td>
</tr>
<tr>
<td width="30%"><b>Backend & Infra</b></td>
<td>Go, Python (Flask/FastAPI), Java (Spring Boot), Node.js/Express, Django REST Framework, Celery, Redis, Docker, GitHub Actions CI/CD, Prometheus</td>
</tr>
<tr>
<td width="30%"><b>Frontend & Real-Time</b></td>
<td>React, TypeScript, WebSocket, React Native, Next.js</td>
</tr>
<tr>
<td width="30%"><b>AI / ML & Agentic</b></td>
<td>Vector Databases (HNSW, pgvector), RAG, MCP, Local LLM (Ollama), Gemini, Groq, scikit-learn, SHAP Explainability, Random Forest</td>
</tr>
<tr>
<td width="30%"><b>Offensive Security</b></td>
<td>VAPT, Deep Packet Inspection, Malware Analysis, MITRE ATT&CK, STIX 2.1, Burp Suite, Reverse Engineering</td>
</tr>
<tr>
<td width="30%"><b>Cryptography</b></td>
<td>Post-Quantum Cryptography, BFV Homomorphic Encryption, RLWE, JWT, AES-256</td>
</tr>
<tr>
<td width="30%"><b>Cloud & Databases</b></td>
<td>AWS, Azure (CARTP certified), TCP/IP, TLS, Linux/Unix, PostgreSQL, MongoDB, Supabase</td>
</tr>
<tr>
<td width="30%"><b>AI-Assisted Development</b></td>
<td>Claude, Google Antigravity as daily coding and architecture tools</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,python,go,java,js,ts,nodejs,react,nextjs,express,django,postgres,mongodb,mysql,redis,docker,aws,azure,linux,git,github,bash,vscode&theme=dark" alt="Tech Stack" />
</p>

<br/>

## 🚀 Core Projects

### Security & Systems

<table>
<tr>
<td width="15%" align="center">🔍</td>
<td>
<b><a href="https://github.com/wayalbhushan/A.S.T.R.A">ASTRA</a></b>: Android Malware Intelligence Platform<br/>
<sub>Dual-model ML ensemble (94.27% / 99.1% accuracy) plus a <b>Certificate Pivot Engine</b> that correlates signing certificates across scans to expose malware campaigns sharing infrastructure, not just single-file detection. Async pipeline (Celery + Redis), SHAP explainability on every verdict, STIX 2.1 IOC export.</sub><br/>
<code>Python · Flask · Celery · Redis · PostgreSQL · Docker</code>
</td>
</tr>
<tr>
<td align="center">🛡️</td>
<td>
<b><a href="https://github.com/wayalbhushan/aegis-dpi">Aegis DPI</a></b>: Multithreaded Deep Packet Inspection Engine<br/>
<sub>1 reader to 4 load-balancers to 16 workers processing 580K+ packets. Manual PCAP parsing, TLS SNI extraction, cache-line-aware lock-free concurrency (alignas(64), atomics, shared_mutex).</sub><br/>
<code>C++17 · Multithreading · Networking · CMake</code>
</td>
</tr>
<tr>
<td align="center">🕵️</td>
<td>
<b><a href="https://github.com/wayalbhushan/VulnSense-Pro">VulnSense-Pro</a></b>: Network IDS & Traffic Auditor<br/>
<sub>Multithreaded TUI that watches live traffic for Shannon-entropy DNS exfiltration patterns and sniffs for exposed JWT and AWS credentials in plaintext requests.</sub><br/>
<code>Python · Multithreading · Networking</code>
</td>
</tr>
<tr>
<td align="center">🔐</td>
<td>
<b>BFV-PQC</b>: Post-Quantum Batch Authentication for IoT<br/>
<sub>BFV Homomorphic Encryption reducing IoT verification from O(N) to O(1). ~2ms stable decryption, 5.4x lower cost than Falcon. Formally validated against replay/MITM/KCI/ESL attack models under RLWE hardness. Supervised research, IIIT Bhopal.</sub><br/>
<code>Python · Pyfhel · Lattice Cryptography</code>
</td>
</tr>
</table>

### Backend & AI-Agentic

<table>
<tr>
<td width="15%" align="center">⚡</td>
<td>
<b><a href="https://github.com/wayalbhushan/NexusDB">NexusDB</a></b>: Bare-Metal Vector Engine & RAG<br/>
<sub>Custom HNSW index built from scratch in C++17, achieving 5.4x lower query latency than brute force. Fully offline LLM RAG pipeline via Ollama, zero cloud dependency. Custom C++ HTTP server, Next.js observability console.</sub><br/>
<code>C++17 · HNSW · SIMD/AVX · Ollama · Next.js</code>
</td>
</tr>
<tr>
<td align="center">🔑</td>
<td>
<b><a href="https://github.com/wayalbhushan/warden">Warden</a></b>: API Gateway with an MCP Server<br/>
<sub>Go gateway in front of backend services exposing scan data to AI agents through a real MCP server with 3 structured tool calls. Rate limiting on a Redis sliding window adds under 3.5ms per request; all 7 build phases tested independently, failure cases included.</sub><br/>
<code>Go · PostgreSQL · Redis · MCP</code>
</td>
</tr>
<tr>
<td align="center">🎧</td>
<td>
<b><a href="https://github.com/wayalbhushan/SupportLens">SupportLens</a></b>: AI Customer Support Agent &nbsp;·&nbsp; <a href="https://supportlens-4vzrcjh9bgbw8vjkyvmbtx.streamlit.app/">Live</a><br/>
<sub>Classifies each incoming message into one of 8 intents, drafts a reply from approved past replies, and escalates to a human when unsure. Evaluated against a hand-built gold-labeled set of 200 real messages using a calibrated LLM-as-judge: 77.5% intent accuracy versus 48.3% for plain keyword matching. 47 pytest tests, full eval reruns in under 2 minutes with cached model outputs.</sub><br/>
<code>Python · FastAPI · Gemini · Groq</code>
</td>
</tr>
<tr>
<td align="center">📚</td>
<td>
<b><a href="https://github.com/wayalbhushan/lenny-growth-assistant">Lenny Growth Assistant</a></b>: RAG Chat Agent<br/>
<sub>Answers growth questions from podcast transcripts using retrieval-augmented generation, cites the guest and episode behind every answer, and says plainly when the transcripts don't cover something. Chunks and embeds transcripts with nomic-embed-text into Supabase/pgvector, with a toggle between a local Ollama model and Claude for side-by-side output comparison.</sub><br/>
<code>Python · FastAPI · Supabase · pgvector · Ollama</code>
</td>
</tr>
<tr>
<td align="center">💰</td>
<td>
<b><a href="https://github.com/wayalbhushan/FinTrack">FinTrack</a></b>: Personal Finance REST API<br/>
<sub>Production Spring Boot API with Spring Security multi-tenant isolation (zero IDOR), JWT with token blacklisting, full unit/integration/E2E test suite, auto-resolving schema migrations.</sub><br/>
<code>Java · Spring Boot · PostgreSQL · Docker</code>
</td>
</tr>
</table>

### Full-Stack & Product

<table>
<tr>
<td width="15%" align="center">💸</td>
<td>
<b><a href="https://github.com/wayalbhushan/SplitLedger">SplitLedger</a></b>: Group Expense App &nbsp;·&nbsp; <a href="https://split-ledger-peach.vercel.app/">Live</a><br/>
<sub>Turns a messy set of who-owes-whom into at most N-1 payments for N people. Django REST Framework API on PostgreSQL with a React front end, exact-decimal money math in a single service layer, inline validation, and 9 automated tests on the core settlement logic. Deployed on Render and Vercel.</sub><br/>
<code>Django REST Framework · PostgreSQL · React</code>
</td>
</tr>
<tr>
<td align="center">🖱️</td>
<td>
<b><a href="https://github.com/wayalbhushan/CursorWire">CursorWire</a></b>: Real-Time Multiplayer Web App &nbsp;·&nbsp; <a href="https://cursor-wire.vercel.app/">Live</a><br/>
<sub>Everyone in a room sees everyone else's cursor and emoji reactions move live, built on the native WebSocket API with no real-time library. Smooths a shaky network by interpolating cursors over a 100ms window and throttling updates to 30/sec; a 10-second heartbeat and backoff up to 5 retries handle drops, with sequence numbers discarding late packets.</sub><br/>
<code>React · TypeScript · WebSocket</code>
</td>
</tr>
<tr>
<td align="center">🔓</td>
<td>
<b><a href="https://github.com/wayalbhushan/vaultx">VaultX</a></b>: Secure Secrets Manager<br/>
<sub>JWT with refresh cycles, 2FA, AES-256 encryption at rest, rate limiting, and an activity log of every significant action. Audited after launch and fixed a 2FA bypass and an IDOR found in my own code.</sub><br/>
<code>React · Node.js · MongoDB</code>
</td>
</tr>
<tr>
<td align="center">📱</td>
<td>
<b><a href="https://github.com/wayalbhushan/MeshPay">MeshPay</a></b>: Offline Mesh-Network Payments<br/>
<sub>Device-to-device payments over a simulated mesh network with no internet needed. Hybrid RSA-OAEP/AES-GCM encryption, atomic idempotent settlement so a retried payment never double-charges, and concurrency tests to prove it.</sub><br/>
<code>Java · Spring Boot</code>
</td>
</tr>
<tr>
<td align="center">🔑</td>
<td>
<b><a href="https://github.com/wayalbhushan/Nonce">Nonce</a></b>: TOTP Authenticator App<br/>
<sub>React Native authenticator storing TOTP seeds in the OS Keychain/Keystore instead of plain storage, generating standard 30-second rotating codes offline.</sub><br/>
<code>React Native · Keychain/Keystore</code>
</td>
</tr>
<tr>
<td align="center">🔗</td>
<td>
<b><a href="https://github.com/wayalbhushan/Identity-Reconciliation">Identity Reconciliation</a></b>: Concurrency Resolution Engine<br/>
<sub>Merges fragmented identity clusters via graph connected-components. Strict ACID transactions in Postgres to prevent TOCTOU race conditions.</sub><br/>
<code>Node.js · TypeScript · Postgres</code>
</td>
</tr>
</table>

<br/>

## 🏆 Achievements & Leadership

- 🥇 **AIR 87 nationally** in web exploitation CTF &middot; competed in 25+ international CTFs
- 🎯 Co-Coordinator, **Xploit**, IIIT Bhopal Cybersecurity Club (700+ members, 20+ live competitions designed and run)
- 🚩 Built and ran **RootRush**, a CTF with 300+ participants
- 🔰 **Certified Red Team Professional for Azure (CARTP)**, Altered Security
- 🛡️ **Certified Network Security Practitioner (CNSP)**, The SecOps Group
- 🔐 Penetration Tester at **TCR Security**, real-world black-box/gray-box testing, OWASP Top 10 remediation
- 🕵️ Information Security Intern at **NIT Bhopal**, forensic log analysis, Windows Audit Policy, incident response

<br/>

## 📊 Telemetry & Activity

<div align="center">
  <img src="https://img.shields.io/badge/Public%20Repos-12+-00FF41?style=for-the-badge&logo=github" alt="Repos"/>
  <img src="https://img.shields.io/badge/Primary%20Languages-C%2B%2B%20%7C%20Go%20%7C%20Python-00FF41?style=for-the-badge&logo=cplusplus" alt="Languages"/>
  <img src="https://img.shields.io/badge/Focus-Backend%20%2B%20Security%20%2B%20AI-00FF41?style=for-the-badge&logo=hackthebox" alt="Focus"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/CTF%20Rank-AIR%2087%20National-red?style=for-the-badge" alt="CTF Rank"/>
  <img src="https://img.shields.io/badge/CTFs%20Played-25%2B%20International-red?style=for-the-badge" alt="CTFs"/>
</div>

<br/>

## 🐍 Contribution Watchdog

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake.svg" alt="snake animation"/>
  </picture>
</p>

<br/>

<div align="center">
  <i>"I build the tools that secure the backend, then I push them to their breaking point."</i>
</div>

<br/>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=wayalbhushan&style=flat-square&color=00FF41" alt="Profile Views"/>
</div>
