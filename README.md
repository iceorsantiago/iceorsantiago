<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Santiago Aispur: aspiring DevOps engineer and software developer" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/santiago-aispur-300572207/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Santiago%20Aispur-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <img alt="Open to junior and intern roles" src="https://img.shields.io/badge/Open%20to-Junior%20DevOps%20%C2%B7%20Intern-2ea043?style=for-the-badge">
  <img alt="Remote or Quito, Ecuador" src="https://img.shields.io/badge/Remote%20%C2%B7%20Quito-Ecuador-555?style=for-the-badge">
</p>

I'm a 7th-semester Computer Science student at Yachay Tech University. Linux (Debian 13) is my daily driver, and I care about what happens after "it works on my machine": **repeatable builds, containers, CI pipelines, tests that catch regressions, and docs that say what was and wasn't verified.** Every public repo below runs its tests and a secret scan in GitHub Actions on each push.

## 🌐 Running in production

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hackthefest.yachaytech.edu.ec"><img src="assets/compufest.png" alt="CompuFest event app screenshots" width="100%"></a>
</td>
<td width="50%" valign="top">

### [CompuFest 2026 · Hackathon Edition](https://hackthefest.yachaytech.edu.ec) ↗
Registration, payments and on-site operations for Yachay Tech's hackathon (9–11 Dec 2026). I was **Scrum Master** and the top committer (156 of 275 commits on the web platform, 83 of 121 on the mobile app).

- **Live at** [hackthefest.yachaytech.edu.ec](https://hackthefest.yachaytech.edu.ec): Docker Compose stack (PostgreSQL · Flask API · Next.js) behind **Nginx with TLS, rate limiting and security headers**
- **Ops:** `pg_dump` backup script for cron (retention, off-site copy), health endpoint, post-deploy smoke test, GitHub Actions CI
- **Real load:** 65 participants · 31 teams · 11 institutions; the Expo staff app did **QR check-in for every participant** and 248 meal redemptions

<sub>Source is private (university event). Team: Ariel Pincay (backend and container setup), William Garzon and others.</sub>

</td>
</tr>
</table>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/iceorsantiago/ouh-llama"><img src="assets/ouh-llama.png" alt="Ouh Llama screenshot" width="100%"></a>

### [Ouh Llama](https://github.com/iceorsantiago/ouh-llama)
Private desktop chat for local Ollama models. Nothing leaves the machine.

- Hardened Electron: sandboxed renderer, strict CSP, validated IPC, fuses
- Crash-safe storage: atomic writes, backups, migrations
- Tool-calling agent with approval cards; refuses `sudo`
- **179 unit tests** · 13 e2e suites · CI + gitleaks

</td>
<td width="50%" valign="top">

<a href="https://github.com/iceorsantiago/uv-traffic-light"><img src="assets/uv-willak-phone.png" alt="UV Willak screenshot" width="100%"></a>

### [UV Willak](https://github.com/iceorsantiago/uv-traffic-light)
UV-index traffic light for Urcuquí, Ecuador. YOSW 2026 Ideathon, team lead.

- FastAPI API · Expo Android app · React PWA · SMS for offline farms
- One contract fixture file shared by the Python and TypeScript tests
- Multi-stage Docker image, non-root, health check, Render blueprint
- **421 tests** · 5 CI jobs, including a container health check

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/iceorsantiago/food-bank-imbabura"><img src="assets/food-bank.png" alt="Kernel Nutritivo screenshot" width="100%"></a>

### [Kernel Nutritivo](https://github.com/iceorsantiago/food-bank-imbabura) · 🥈 2nd place
Food traceability and automatic donor reports for the Imbabura Food Bank. Team Red Bytes, 2026.

- Python ETL into PostgreSQL, Flask API with server-side roles
- Excel, CSV, PDF and Power BI reports per donor; QR lot tracing
- Docker Compose stack · **181 backend + 28 frontend tests** · CI

</td>
<td width="50%" valign="top">

<a href="https://github.com/iceorsantiago/studyflow"><img src="assets/studyflow.png" alt="StudyFlow screenshot" width="100%"></a>

### [StudyFlow](https://github.com/iceorsantiago/studyflow)
Local-first study and time tracker for Linux, with local AI through Ollama.

- Privacy enforced in the main process: cloud AI refused until consent; keys sealed by the system keyring
- Encrypted data file option, daily snapshots, recovery screen
- CI on every push: tests, lint, `npm audit`, gitleaks, Windows/Linux build matrix; release workflow with SHA256 sums + SBOM
- **463 unit tests** · `.deb` packaging · `doctor.sh` health check

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### 🏆 Leadership & results

- 🥇 **1st place at Yachay Tech**, IEEEXtreme Programming Competition 2026
- 🥈 **2nd place**, Hackathon de Innovación Aplicada 2026
- **President**, Computer Science Club, Yachay Tech
- **Coordinator & Scrum Master**, CompuFest 2026 and its Hackathon Edition
- IEEE and IEEE Computational Intelligence Society student member
</td>
<td width="50%" valign="top">

### 🎓 Coursework

| Repo | Course |
|---|---|
| [distributed-physics-simulator](https://github.com/iceorsantiago/distributed-physics-simulator)<br><sub>C++17 · OpenMP vs fork+mmap · TCP · Raspberry Pi</sub> | Operating Systems |
| [computer-networks-coursework](https://github.com/iceorsantiago/computer-networks-coursework)<br><sub>LLM fix verifier over a networked API · sockets · Docker</sub> | Computer Networks |
| [reinforcement-learning-coursework](https://github.com/iceorsantiago/reinforcement-learning-coursework)<br><sub>Tabular RL vs DQN · 10 seeds · LangGraph agent</sub> | Intelligent Agents |

<sub>**Also completed:** Operating Systems · Computer Networks · Computer Architecture · Databases · Web Development · Advanced Programming (C/C++) · Neural Networks · Computational Logic · Numerical Methods · Multilinear Algebra</sub>

</td>
</tr>
</table>

## 🛠️ What I work with

<p>
  <img alt="Linux, Debian, Bash, Docker, GitHub Actions, Git, Python, FastAPI, Flask, PostgreSQL, Node.js, TypeScript, JavaScript, React, Electron, Vite, C++, PyTorch, Raspberry Pi" src="https://skillicons.dev/icons?i=linux,debian,bash,docker,githubactions,git,py,fastapi,flask,postgres,nodejs,ts,js,react,electron,vite,cpp,pytorch,raspberrypi&perline=10">
</p>

| Area | In practice |
|---|---|
| **CI/CD** | GitHub Actions: tests, lint, typecheck, Docker build and health check, gitleaks secret scanning |
| **Containers** | Multi-stage images, non-root users, health checks, Docker Compose stacks |
| **Linux** | Daily Debian user; install and health-check scripts that run without root, checked with shellcheck |
| **Testing** | Unit and end-to-end suites, shared fixtures across languages, sanitizer and fault-injection builds |
| **Backend** | Python (FastAPI, Flask), PostgreSQL, SQLAlchemy, Node.js |

<p align="center"><sub>Reach me on <a href="https://www.linkedin.com/in/santiago-aispur-300572207/">LinkedIn</a>.</sub></p>
