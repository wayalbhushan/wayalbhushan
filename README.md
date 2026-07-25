<div align="center">

<a href="https://github.com/wayalbhushan">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=26&pause=1000&color=00FF41&center=true&vCenter=true&width=900&lines=%3E_root%40aegis%3A~%23+whoami;Bhushan+Wayal;Security+%2B+Systems+Engineer;C%2B%2B+%7C+Applied+ML+%7C+Offensive+Security;AIR+87+National+CTF+%7C+Building+ASTRA" alt="Typing SVG" />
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

I'm a final year CS student at IIIT Bhopal, and most of my time goes into figuring out how things actually work underneath rather than just using a library, but understanding why it exists in the first place. That's why NexusDB has a hand-written HNSW index instead of a wrapper around FAISS, and why Aegis DPI parses raw PCAP bytes instead of calling a packet-capture library.

Outside of building, I co-coordinate **Xploit**, IIIT Bhopal's cybersecurity club (700+ members). I design CTF challenges myself rather than just hosting them, because teaching someone to think like an attacker is a very different skill from teaching them to patch a known CVE. I hold **AIR 87 nationally** in web exploitation CTF and have competed in 25+ CTFs internationally.

Currently deep in Azure red teaming (CARTP) and rebuilding ASTRA to generate its own threat intelligence instead of relying on third-party APIs. Always happy to talk security, systems, or why your favorite library is secretly slower than it should be.

<br/>

## ⚡ Currently Building

```
[■■■■■■■■■□□] ASTRA v2: adding self-extracted C2/IOC detection + campaign correlation graph
[■■■□□□□□□□] CARTP: Altered Security's Azure Red Team certification, in progress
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
<td>Python (Flask/FastAPI), Java (Spring Boot), Node.js, Celery, Redis, Docker, GitHub Actions CI/CD, Prometheus</td>
</tr>
<tr>
<td width="30%"><b>AI / ML Infrastructure</b></td>
<td>Vector Databases (HNSW), Local LLM/RAG (Ollama), scikit-learn, SHAP Explainability, Random Forest</td>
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
<td width="30%"><b>Cloud & Networking</b></td>
<td>AWS, Azure (CARTP in progress), TCP/IP, TLS, Linux/Unix, PostgreSQL, MongoDB</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,python,java,js,ts,nodejs,react,nextjs,express,postgres,mongodb,mysql,redis,docker,aws,azure,linux,git,github,bash,vscode&theme=dark" alt="Tech Stack" />
</p>

<br/>

## 🚀 Core Projects

<table>
<tr>
<td width="15%" align="center">🔍</td>
<td>
<b><a href="https://github.com/wayalbhushan/A.S.T.R.A">ASTRA</a></b>: Android Malware Intelligence Platform<br/>
<sub>Dual-model ML ensemble (94.27% / 99.1% accuracy) + a <b>Certificate Pivot Engine</b> that correlates signing certificates across scans to expose malware campaigns sharing infrastructure, not just single-file detection. Async pipeline (Celery + Redis), SHAP explainability on every verdict, STIX 2.1 IOC export.</sub><br/>
<code>Python · Flask · Celery · Redis · PostgreSQL · Docker</code>
</td>
</tr>
<tr>
<td align="center">⚡</td>
<td>
<b><a href="https://github.com/wayalbhushan/NexusDB">NexusDB</a></b>: Bare-Metal Vector Engine & RAG<br/>
<sub>Custom HNSW index built from scratch in C++17, achieving 5.4× lower query latency than brute force. Fully offline LLM RAG pipeline via Ollama, zero cloud dependency. Custom C++ HTTP server, Next.js observability console.</sub><br/>
<code>C++17 · HNSW · SIMD/AVX · Ollama · Next.js</code>
</td>
</tr>
<tr>
<td align="center">🛡️</td>
<td>
<b><a href="https://github.com/wayalbhushan/aegis-dpi">Aegis DPI</a></b>: Multithreaded Deep Packet Inspection Engine<br/>
<sub>1 reader → 4 load-balancers → 16 workers processing 580K+ packets. Manual PCAP parsing, TLS SNI extraction, cache-line-aware lock-free concurrency (alignas(64), atomics, shared_mutex).</sub><br/>
<code>C++17 · Multithreading · Networking · CMake</code>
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
<tr>
<td align="center">🔐</td>
<td>
<b>BFV-PQC</b>: Post-Quantum Batch Authentication for IoT<br/>
<sub>BFV Homomorphic Encryption reducing IoT verification from O(N) to O(1). ~2ms stable decryption, 5.4× lower cost than Falcon. Formally validated against replay/MITM/KCI/ESL attack models under RLWE hardness. Supervised research, IIIT Bhopal.</sub><br/>
<code>Python · Pyfhel · Lattice Cryptography</code>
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
<tr>
<td align="center">🔓</td>
<td>
<b><a href="https://github.com/wayalbhushan/vaultx">VaultX</a></b>: Secure Secrets Manager<br/>
<sub>JWT with refresh cycles, 2FA, AES-256-CBC encryption at rest, automated rate-limiting and abuse detection, immutable audit logging.</sub><br/>
<code>React · Node.js · MongoDB</code>
</td>
</tr>
</table>

<br/>

## 🏆 Achievements & Leadership

- 🥇 **AIR 87 nationally** in web exploitation CTF · competed in 25+ international CTFs
- 🎯 Co-Coordinator, **Xploit**, IIIT Bhopal Cybersecurity Club (700+ members, 20+ live competitions designed & run)
- 🚩 Co-founded **RootRush CTF** (300+ participants)
- 🔐 AppSec Intern at **TCR Security**, real-world penetration testing, OWASP Top 10 remediation
- 🕵️ Information Security Intern at **NIT Bhopal**, forensic log analysis, Windows Audit Policy, incident response

<br/>

## 📊 Telemetry & Activity

<div align="center">
  <img src="https://img.shields.io/badge/Public%20Repos-7+-00FF41?style=for-the-badge&logo=github" alt="Repos"/>
  <img src="https://img.shields.io/badge/Primary%20Language-C%2B%2B%20%7C%20Python-00FF41?style=for-the-badge&logo=cplusplus" alt="Languages"/>
  <img src="https://img.shields.io/badge/Focus-Systems%20%2B%20Security-00FF41?style=for-the-badge&logo=hackthebox" alt="Focus"/>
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
