<div align="center">

<img src="assets/banner.svg" alt="Yash — Backend Engineer. Designing reliable APIs and services that hold up in production." width="100%" />

<br/>

[![Open to backend roles](https://img.shields.io/badge/Open_to-Backend_Roles-3ddc97?style=for-the-badge&labelColor=0a1120)](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yash_Gaurkar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)
[![Repositories](https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yashG0?tab=repositories)

</div>

---

## `$ whoami`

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

> I build backend systems and developer tools. I like services that are boring to operate and easy to reason about.

---

## 🚧 In progress

| | |
|---|---|
| **Building** | OLX-style marketplace backend in Go |
| **Studying** | Production system design · concurrency · PostgreSQL internals |
| **Exploring** | Rust and systems programming |

---

## 🧱 How I shape a service

```mermaid
flowchart LR
    C([Client]) --> A[HTTP API<br/>Go · FastAPI · DRF]
    A --> M[Auth<br/>JWT · permissions]
    M --> S[Business logic]
    S --> D[(PostgreSQL)]
    A -. logs · health checks .-> O[Observability]
    subgraph Container
        A
        M
        S
    end
```

Thin handlers, explicit boundaries, data access in one place, and every service containerized from day one.

---

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### Ledger
**Job application tracker API**

Django REST Framework · PostgreSQL · React

- JWT auth with token refresh
- Per-user data isolation, object-level permissions
- Status history and contact tracking

[**Repository →**](https://github.com/yashG0/full-stack-job-application-tracker)

</td>
<td width="50%" valign="top">

### LinkPulse
**Website monitoring and uptime API**

Go · PostgreSQL · GORM · Podman

- Persistence with GORM
- Versioned database migrations
- Containerized development workflow

[**Repository →**](https://github.com/yashG0/linkpulse-website-monitoring-tool)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### DevShow
**Developer showcase platform: backend, web, and mobile**

[Backend](https://github.com/yashG0/DevShow) · [Web frontend](https://github.com/yashG0/Devshow-application) · [Mobile app](https://github.com/yashG0/Devshow-mobile)

</td>
</tr>
</table>

---

## 🧰 Toolbox

| | |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-learning-000000?style=flat-square&logo=rust&logoColor=white) |
| **Frameworks** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django REST](https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Infra & tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Fedora](https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 🧭 Engineering principles

```yaml
ship:        something useful before something clever
interfaces:  small, explicit, boring
quality:     security, reliability, observability are design inputs
learning:    build it, break it, debug it, improve it
honesty:     say what works, what doesn't, what I'm still learning
```

---

<div align="center">

**Looking for a backend engineer who ships and learns fast?**
[Message me on LinkedIn](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)

</div>
