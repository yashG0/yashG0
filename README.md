&#x20;\<div align="center">

\<img src="assets/y-logo.webp" alt="Yash personal Y emblem" width="115" />

# Yash Gaurkar

### Python Backend Developer

Building APIs, backend services and developer tools with Python.

Nagpur, India

\<br/>

\<a href="[https://www.linkedin.com/in/yash-gaurkar-a897b3228/](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)">\<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square\&logo=linkedin\&logoColor=white)" />\</a>
\<a href="[https://github.com/yashG0?tab=repositories](https://github.com/yashG0?tab=repositories)">\<img src="[https://img.shields.io/badge/Projects-Explore-white?style=flat-square&logo=github&logoColor=black](https://img.shields.io/badge/Projects-Explore-white?style=flat-square\&logo=github\&logoColor=black)" />\</a>

\<br/>

[About](#about) · [Currently](#currently) · [Architecture](#architecture) · [Projects](#selected-projects) · [Stack](#technology-stack) · [Principles](#engineering-principles)

\</div>

---

## About

I'm a backend-focused developer interested in understanding how software works beneath the interface.

My primary focus is **Python**, particularly building APIs, designing application logic, working with databases, and developing maintainable backend systems.

I enjoy understanding the reasoning behind engineering decisions rather than simply making things work.

```python
from dataclasses import dataclass

@dataclass
class Developer:
    name: str = "Yash Gaurkar"
    role: str = "Python Backend Developer"
    location: str = "Nagpur, India"

    primary: tuple = ("Python", "FastAPI", "Django")
    databases: tuple = ("PostgreSQL", "SQLite")
    exploring: tuple = ("Go", "Rust", "System Design")

    interests: tuple = (
        "Backend architecture",
        "API design",
        "Database engineering",
        "Linux",
        "Developer tools",
    )
```

## Currently

- **Building:** Backend applications and developer-focused tools.
- **Learning:** Advanced Python, FastAPI, PostgreSQL and system design.
- **Exploring:** Go, concurrency and systems programming.
- **Interested in:** Clean architecture, API security, performance and reliability.

## Architecture

I prefer explicit boundaries, thin HTTP handlers, separated business logic and predictable database interactions.

```mermaid
flowchart TD
    A([Client]) --> B[FastAPI Router]
    B --> C[Authentication]
    C --> D[Service Layer]
    D --> E[Repository Layer]
    E --> F[(PostgreSQL)]

    D --> G[Business Logic]
    G --> E

    style A fill:#111827,stroke:#64748b,color:#fff
    style F fill:#1e293b,stroke:#60a5fa,color:#fff
```

My approach:

- Keep route handlers focused on HTTP concerns.
- Put business rules in the service layer.
- Separate database operations from application logic.
- Validate inputs and handle errors explicitly.
- Design security and maintainability from the beginning.

## Selected Projects

\<table>
\<tr>
\<td width="50%" valign="top">

### DevShow

**Developer showcase platform**

A platform for developers to present their profiles and projects through a single public-facing space.

- Authentication with JWT
- User and project management
- Media management
- Backend APIs and metrics

**Stack:** Python · FastAPI · PostgreSQL · React

\<br/>

\<a href="[https://github.com/yashG0/DevShow](https://github.com/yashG0/DevShow)">Backend Repository ↗\</a>

\</td>
\<td width="50%" valign="top">

### Ledger

**Job application tracker**

An API for managing job applications and tracking their progress.

- JWT authentication and token refresh
- Per-user data isolation
- Object-level permissions
- Application status history
- Contact tracking

**Stack:** Python · Django REST · PostgreSQL · React

\<br/>

\<a href="[https://github.com/yashG0/full-stack-job-application-tracker](https://github.com/yashG0/full-stack-job-application-tracker)">Repository ↗\</a>

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### LinkPulse

**Website monitoring tool**

A backend service for monitoring website availability and uptime.

- Monitoring workflows
- Database persistence
- Versioned migrations
- Containerized development

**Stack:** Go · GORM · PostgreSQL · Podman

\<br/>

\<a href="[https://github.com/yashG0/linkpulse-website-monitoring-tool](https://github.com/yashG0/linkpulse-website-monitoring-tool)">Repository ↗\</a>

\</td>
\<td width="50%" valign="top">

### ReqLab

**Native API testing workbench**

A Linux desktop application for working with HTTP APIs.

- API request management
- Response inspection
- Native GNOME interface

**Stack:** Python · GTK4 · Libadwaita

\<br/>

\<a href="[https://github.com/yashG0/reqlab](https://github.com/yashG0/reqlab)">Repository ↗\</a>

\</td> \</tr> \</table>

## Technology Stack

**Primary languages**

\<p>
\<img src="[https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white](https://img.shields.io/badge/SQL-4479A1?style=flat-square\&logo=postgresql\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white](https://img.shields.io/badge/Go-00ADD8?style=flat-square\&logo=go\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Rust-Learning-000000?style=flat-square&logo=rust&logoColor=white](https://img.shields.io/badge/Rust-Learning-000000?style=flat-square\&logo=rust\&logoColor=white)" />
\</p>

**Python ecosystem**

\<p> \<img src="[https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=flat-square\&logo=fastapi\&logoColor=white)" /> \<img src="[https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white](https://img.shields.io/badge/Django-092E20?style=flat-square\&logo=django\&logoColor=white)" /> \<img src="[https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square\&logo=sqlalchemy\&logoColor=white)" /> \</p>

**Databases and infrastructure**

\<p>
\<img src="[https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square\&logo=postgresql\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-003B57?style=flat-square\&logo=sqlite\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=flat-square\&logo=docker\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white](https://img.shields.io/badge/Podman-892CA0?style=flat-square\&logo=podman\&logoColor=white)" />
\</p>

**Development environment**

\<p>
\<img src="[https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black](https://img.shields.io/badge/Linux-FCC624?style=flat-square\&logo=linux\&logoColor=black)" />
\<img src="[https://img.shields.io/badge/CachyOS-1793D1?style=flat-square&logo=archlinux&logoColor=white](https://img.shields.io/badge/CachyOS-1793D1?style=flat-square\&logo=archlinux\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white](https://img.shields.io/badge/Git-F05032?style=flat-square\&logo=git\&logoColor=white)" />
\</p>

## Engineering Principles

```yaml
simplicity:     Prefer understandable solutions over unnecessary complexity.
architecture:   Keep responsibilities and boundaries explicit.
security:       Treat validation and authorization as fundamentals.
reliability:    Build systems that behave predictably.
learning:       Build, break, debug, understand, improve.
honesty:        Be clear about what I know and what I'm learning.
```

---

\<div align="center">

\<img src="assets/y-logo.webp" width="48" alt="Y" />

### Interested in building something meaningful?

I'm always open to connecting with developers and discussing backend engineering.

\<a href="[https://www.linkedin.com/in/yash-gaurkar-a897b3228/](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)">Connect on LinkedIn ↗\</a>

\<br/>

\<sub>Built with curiosity. Driven by understanding.\</sub>

\</div>
