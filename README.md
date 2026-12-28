<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Santiago Aispur: full stack developer" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/santiago-aispur-300572207/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Santiago%20Aispur-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <img alt="Open to junior and intern roles" src="https://img.shields.io/badge/Open%20to-Junior%20Full%20Stack%20%C2%B7%20Intern-2ea043?style=for-the-badge">
  <img alt="Remote or Quito, Ecuador" src="https://img.shields.io/badge/Remote%20%C2%B7%20Quito-Ecuador-555?style=for-the-badge">
</p>

I'm a 7th-semester Computer Science student at Yachay Tech University and a **full stack developer**: I build the frontend, the API and the database behind it, and the mobile app when there is one, from **React / Next.js and React Native to Python (Flask, FastAPI) and PostgreSQL**. I also take apps past "it works on my machine": **Docker, CI pipelines and tests that catch regressions.** Every public repo below runs its tests and a secret scan in GitHub Actions on each push.

## 🌐 Running in production

<table>
<tr>
<td width="50%" valign="top">
<a href="https://hackthefest.yachaytech.edu.ec"><img src="assets/compufest.png" alt="CompuFest event app screenshots" width="100%"></a>
</td>
<td width="50%" valign="top">

### [CompuFest 2026 · Hackathon Edition](https://hackthefest.yachaytech.edu.ec) ↗
Registration, payments and on-site operations for Yachay Tech's hackathon (9–11 Dec 2026). I was **Scrum Master** and the top committer (156 of 275 commits on the web platform, 83 of 121 on the mobile app).

- **Web:** Next.js + React frontend (registration, teams, payments, admin and staff panels) with end-to-end tests
- **API:** Flask routes, models and migrations on PostgreSQL, transactional email, backend test suite
- **Mobile:** Expo / React Native staff app: **QR check-in for every participant** and 248 meal redemptions
- **Live at** [hackthefest.yachaytech.edu.ec](https://hackthefest.yachaytech.edu.ec) for 65 participants · 31 teams · 11 institutions; Docker Compose behind Nginx with TLS, GitHub Actions CI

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
- **420+ tests** · 5 CI jobs, including a container health check

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/iceorsantiago/food-bank-imbabura"><img src="assets/food-bank.png" alt="Kernel Nutritivo screenshot" width="100%"></a>

### [Kernel Nutritivo](https://github.com/iceorsantiago/food-bank-imbabura) · 🥈 2nd place
Food traceability and automatic donor reports for the Imbabura Food Bank. Team Red Bytes, 2026.

**My part:** PostgreSQL schema, ETL, simulated dataset, repository setup and the initial frontend scaffold.

- Python ETL into PostgreSQL; the team's Flask API with server-side roles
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
- **470+ unit tests** · `.deb` packaging · `doctor.sh` health check
- **[StudyFlow Lite](https://github.com/iceorsantiago/studyflow-lite)**: separate app for laptops without a graphics card, local AI only, Linux and Windows (not released yet, builds from source)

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

<sub>**Other courses:** Computer Architecture · Databases · Web Development · Advanced Programming (C/C++) · Neural Networks · Computational Logic · Numerical Methods · Multilinear Algebra</sub>

</td>
</tr>
</table>

## 🛠️ What I work with

<p>
  <img alt="React, Next.js, TypeScript, JavaScript, HTML, CSS, Tailwind, Vite, Node.js, Electron, Python, Flask, FastAPI, PostgreSQL, Docker, GitHub Actions, Git, Linux, C++, PyTorch" src="https://skillicons.dev/icons?i=react,nextjs,ts,js,html,css,tailwind,vite,nodejs,electron,py,flask,fastapi,postgres,docker,githubactions,git,linux,cpp,pytorch&perline=10">
</p>

| Area | In practice |
|---|---|
| **Frontend** | React, Next.js, TypeScript, Vite; responsive PWAs; accessible UI |
| **Mobile** | React Native with Expo (Android builds, QR scanning) |
| **Backend** | Python (Flask, FastAPI), Node.js, REST APIs, auth and roles, transactional email |
| **Data** | PostgreSQL, SQLAlchemy, migrations, ETL from Excel/CSV, reports |
| **Desktop** | Electron with a sandboxed renderer and validated IPC |
| **Testing** | Unit and end-to-end suites (pytest, Node test runner, Playwright), shared fixtures across languages |
| **Shipping** | Docker and Docker Compose, GitHub Actions CI, gitleaks secret scanning; Linux (Debian) daily |

<p align="center"><sub>Reach me on <a href="https://www.linkedin.com/in/santiago-aispur-300572207/">LinkedIn</a>.</sub></p>
