<h1 align="center">Santiago Aispur</h1>

<p align="center">
  <b>Aspiring DevOps engineer and software developer</b><br>
  Computer Science student at Yachay Tech University · Urcuquí, Ecuador
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/iceorsantiago/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-iceorsantiago-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/iceorsantiago"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-iceorsantiago-181717?logo=github&logoColor=white"></a>
</p>

---

### About

I'm in my 7th semester of Computer Science. I use Linux (Debian 13) as my daily driver,
and I like the part of software that comes after "it works on my machine": repeatable builds,
containers, CI pipelines, tests that catch regressions, and documentation that says what was
and wasn't verified.

I'm looking for a **Junior DevOps**, **DevOps intern** or **junior backend / software developer** role.

### What I work on

- **Linux:** Debian daily driver, shell scripts for install and health checks that run without root
- **Containers:** multi-stage Docker images, non-root users, healthchecks
- **CI/CD:** GitHub Actions running tests and secret scanning (gitleaks) on every push
- **Testing:** unit and end-to-end suites, shared test fixtures across languages
- **Backend:** Python with FastAPI and Flask, PostgreSQL, Node.js
- **Frontend and desktop:** React, React Native with Expo, Electron

### Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/iceorsantiago/ouh-llama">Ouh Llama</a></h4>
      <p>Desktop chat for local Ollama models. Nothing leaves the machine: the app only talks to Ollama on loopback.</p>
      <ul>
        <li>Hardened Electron: sandboxed renderer, strict CSP, validated IPC</li>
        <li>Crash-safe storage: atomic writes, backups, schema migrations</li>
        <li>Tool-calling agent mode with an approval step before each command</li>
        <li>179 unit tests and 13 end-to-end suites against a mock Ollama</li>
        <li>GitHub Actions CI with gitleaks secret scanning</li>
      </ul>
      <p><sub>Electron · Node.js · JavaScript · Bash · GitHub Actions</sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/iceorsantiago/uv-traffic-light">UV Willak</a></h4>
      <p>UV-index traffic light for Urcuquí, Ecuador, with health and farming advice. Built as team lead for the YOSW 2026 Ideathon (challenge 6).</p>
      <ul>
        <li>FastAPI backend (114 tests), React PWA (88 tests), Expo Android app (219 tests)</li>
        <li>One contract fixture file checked by both the Python and TypeScript suites</li>
        <li>SMS/WhatsApp pull model for fields without internet, with typo-tolerant commands</li>
        <li>Multi-stage Docker image, non-root user, healthcheck, Render blueprint</li>
        <li>Reproducible analysis of historical UV data (2023 to 2025)</li>
      </ul>
      <p><sub>Python · FastAPI · TypeScript · React · React Native · Expo · Docker</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/iceorsantiago/food-bank-imbabura">Food bank app for Imbabura</a></h4>
      <p><b>2nd place</b>, Hackathon de Innovación Aplicada (Yachay Tech, Sep 2026), team Red Bytes. Prototype for the Imbabura food bank: load its traceability workbook once and get every donor's report with no manual work.</p>
      <ul>
        <li>Python ETL into PostgreSQL, Flask API with role-based access checked on the server</li>
        <li>Per-donor reports generated on upload: Excel, CSV, PDF and a Power BI model</li>
        <li>QR labels to trace each food lot through its checkpoints</li>
        <li>pytest and Node tests, plus headless-browser scripts that walk every route</li>
      </ul>
      <p><sub>React · Vite · Python · Flask · PostgreSQL · Docker Compose</sub></p>
    </td>
    <td width="50%" valign="top">
      <h4>Leadership and results</h4>
      <ul>
        <li><b>1st place at Yachay Tech</b>, IEEEXtreme Programming Competition 2026</li>
        <li><b>2nd place</b>, Hackathon de Innovación Aplicada 2026 (food bank app)</li>
        <li>President, Computer Science Club, Yachay Tech (2026)</li>
        <li>Coordinator and Scrum Master, CompuFest 2026 and its Hackathon Edition</li>
        <li>IEEE and IEEE Computational Intelligence Society student member</li>
      </ul>
    </td>
  </tr>
</table>

### Coursework

University assignments, labelled as coursework in each repo.

| Repo | Course | What it shows |
|---|---|---|
| [distributed-physics-simulator](https://github.com/iceorsantiago/distributed-physics-simulator) | Operating Systems | C++17 coordinator and workers over a length-prefixed TCP protocol; OpenMP threads vs `fork` + shared `mmap` on a Raspberry Pi and an x86 container; sanitizer builds, fault-injection tests |
| [reinforcement-learning-coursework](https://github.com/iceorsantiago/reinforcement-learning-coursework) | Intelligent Agents | Tabular RL vs DQN over 10 seeds, dynamic programming, Monte Carlo, SARSA / Q-learning labs, a LangGraph agent |
| [computer-networks-coursework](https://github.com/iceorsantiago/computer-networks-coursework) | Computer Networks | A verifier that checks whether an LLM's vulnerability "fix" holds up over a networked API pipeline (96 tests); TCP client/server in Docker |

### Tech I've used in these projects

<p>
  <a href="https://skillicons.dev">
    <img alt="Linux, Debian, Bash, Docker, GitHub Actions, Git, Node.js, Electron, JavaScript, TypeScript, Python, FastAPI, Flask, PostgreSQL, React, Vite, C++, PyTorch, Raspberry Pi" src="https://skillicons.dev/icons?i=linux,debian,bash,docker,githubactions,git,nodejs,electron,js,ts,py,fastapi,flask,postgres,react,vite,cpp,pytorch,raspberrypi&perline=10">
  </a>
</p>

### Contact

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/iceorsantiago/).
