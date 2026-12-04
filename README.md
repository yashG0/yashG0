<div align="center">

<img src="assets/banner.svg" alt="Yash — Backend Engineer. Designing reliable APIs and services that hold up in production." width="100%" />

<br/>
<br/>

<a href="https://www.linkedin.com/in/yash-gaurkar-a897b3228/"><img src="https://img.shields.io/badge/Open_to-Backend_Roles-3ddc97?style=flat-square&labelColor=0a1120" alt="Open to backend roles" /></a>
&nbsp;
<a href="https://www.linkedin.com/in/yash-gaurkar-a897b3228/"><img src="https://img.shields.io/badge/LinkedIn-Yash_Gaurkar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
&nbsp;
<a href="https://github.com/yashG0?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-24292f?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>

<br/>

[About](#about) &nbsp;·&nbsp; [Now](#now) &nbsp;·&nbsp; [Architecture](#how-i-shape-a-service) &nbsp;·&nbsp; [Projects](#featured-work) &nbsp;·&nbsp; [Toolbox](#toolbox) &nbsp;·&nbsp; [Principles](#engineering-principles)

</div>

<br/>

## About

```go
type Engineer struct {
    Name      string   // Yash
    Role      string   // Backend Engineer
    Location  string   // Nagpur, India
    Languages []string // Go, Python, SQL (Rust: learning)
    Data      []string // PostgreSQL, SQLite
    Runs      string   // Fedora Linux, containers with Podman/Docker
    Cares     []string // clean APIs, reliability, security, observability
}
```

I build backend systems and developer tools. I like services that are boring to operate and easy to reason about.

<br/>

## Now

- **Building** &nbsp;→&nbsp; OLX-style marketplace backend in Go
- **Studying** &nbsp;→&nbsp; Production system design, concurrency, PostgreSQL internals
- **Exploring** &nbsp;→&nbsp; Rust and systems programming

<br/>

## How I shape a service

```mermaid
flowchart LR
    C([Client]) --> A[HTTP API]
    A --> M[Auth]
    M --> S[Service layer]
    S --> D[(PostgreSQL)]
```

Thin handlers, explicit boundaries, data access in one place, and every service containerized from day one.

<br/>

## Featured work

<table>
  <tr>
    <th align="left" width="18%">Project</th>
    <th align="left" width="50%">What it does</th>
    <th align="left" width="32%">Stack</th>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/yashG0/full-stack-job-application-tracker">Ledger</a></b></td>
    <td valign="top">Job application tracker API. JWT auth with token refresh, per-user data isolation, object-level permissions, status history and contact tracking.</td>
    <td valign="top">Django REST · PostgreSQL · React</td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/yashG0/linkpulse-website-monitoring-tool">LinkPulse</a></b></td>
    <td valign="top">Website monitoring and uptime API. GORM persistence, versioned migrations, containerized development workflow.</td>
    <td valign="top">Go · PostgreSQL · GORM · Podman</td>
  </tr>
  <tr>
    <td valign="top"><b>DevShow</b></td>
    <td valign="top">Developer showcase platform across backend, web, and mobile.<br/><a href="https://github.com/yashG0/DevShow">Backend</a> · <a href="https://github.com/yashG0/Devshow-application">Web</a> · <a href="https://github.com/yashG0/Devshow-mobile">Mobile</a></td>
    <td valign="top">Backend · Web · Mobile</td>
  </tr>
</table>

<br/>

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Rust-learning-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white" alt="Django REST" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white" alt="Fedora" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

<br/>

## Engineering principles

```yaml
ship:        something useful before something clever
interfaces:  small, explicit, boring
quality:     security, reliability, observability are design inputs
learning:    build it, break it, debug it, improve it
honesty:     say what works, what doesn't, what I'm still learning
```

<br/>

<div align="center">

**Looking for a backend engineer who ships and learns fast?**
<br/>
<a href="https://www.linkedin.com/in/yash-gaurkar-a897b3228/">Message me on LinkedIn</a>

</div>
