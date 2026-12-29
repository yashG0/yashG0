&#x20;\<div align="center">

\<img src="assets/y-logo.webp" alt="Yash personal Y emblem" width="110" />

# Yash Gaurkar

### Python Backend Developer

Building APIs, backend systems and developer tools with Python.

Nagpur, India

\<br/>

\<a href="[https://www.linkedin.com/in/yash-gaurkar-a897b3228/](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)">
&#x20; \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square\&logo=linkedin\&logoColor=white)" alt="LinkedIn" />
\</a>
\<a href="[https://github.com/yashG0?tab=repositories](https://github.com/yashG0?tab=repositories)">
&#x20; \<img src="[https://img.shields.io/badge/GitHub-Projects-24292f?style=flat-square&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-Projects-24292f?style=flat-square\&logo=github\&logoColor=white)" alt="GitHub Projects" />
\</a>

\<br/>\<br/>

\<a href="#about">About\</a> ·
\<a href="#currently">Currently\</a> ·
\<a href="#architecture">Architecture\</a> ·
\<a href="#selected-projects">Projects\</a> ·
\<a href="#technology-stack">Stack\</a> ·
\<a href="#engineering-principles">Principles\</a>

\</div>

---

## About

I'm a backend-focused developer interested in understanding how software works beneath the interface.

My primary focus is **Python**, especially API development, application architecture, database design and building maintainable backend systems.

I enjoy solving problems, understanding engineering decisions and building tools that are genuinely useful.

```python
from dataclasses import dataclass

@dataclass
class Developer:
    name: str = "Yash Gaurkar"
    role: str = "Python Backend Developer"
    location: str = "Nagpur, India"

    primary: tuple = (
        "Python",
        "FastAPI",
        "Django",
    )

    databases: tuple = (
        "PostgreSQL",
        "SQLite",
    )

    exploring: tuple = (
        "Go",
        "Rust",
        "System Design",
    )

    interests: tuple = (
        "Backend Architecture",
        "API Design",
        "Database Engineering",
        "Linux",
        "Developer Tools",
    )
```

## Currently

- **Building** — Backend applications and developer-focused tools.
- **Learning** — Advanced Python, FastAPI, PostgreSQL and system design.
- **Exploring** — Go, concurrency and systems programming.
- **Interested in** — API security, clean architecture, performance and reliability.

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
```

My approach:

- Keep route handlers focused on HTTP concerns.
- Put business rules in the service layer.
- Separate database operations from application logic.
- Validate inputs and handle errors explicitly.
- Consider security and maintainability from the beginning.

## Selected Projects

\<table>
\<tr>
\<td width="50%" valign="top">

\<h3>DevShow\</h3>

**Developer showcase platform**

A platform for developers to present their profiles and projects through a single public-facing space.

- JWT authentication
- User and project management
- Media management
- Backend APIs and metrics

**Stack:** Python · FastAPI · PostgreSQL · React

\<a href="[https://github.com/yashG0/DevShow](https://github.com/yashG0/DevShow)">Backend Repository ↗\</a>

\</td>
\<td width="50%" valign="top">

\<h3>Ledger\</h3>

**Job application tracker**

An API for managing job applications and tracking their progress.

- JWT authentication and token refresh
- Per-user data isolation
- Object-level permissions
- Application status history
- Contact tracking

**Stack:** Python · Django REST · PostgreSQL · React

\<a href="[https://github.com/yashG0/full-stack-job-application-tracker](https://github.com/yashG0/full-stack-job-application-tracker)">Repository ↗\</a>

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

\<h3>ReqLab\</h3>

**Native API testing workbench**

A Linux desktop application for working with HTTP APIs.

- API request management
- Response inspection
- Native GNOME interface

**Stack:** Python · GTK4 · Libadwaita

\<a href="[https://github.com/yashG0/reqlab](https://github.com/yashG0/reqlab)">Repository ↗\</a>

\</td> \<td width="50%" valign="top">

\<h3>LinkPulse\</h3>

**Website monitoring tool**

A backend service for monitoring website availability and uptime.

- Website monitoring
- Database persistence
- Versioned migrations
- Containerized development

**Stack:** Go · GORM · PostgreSQL · Podman

\<a href="[https://github.com/yashG0/linkpulse-website-monitoring-tool](https://github.com/yashG0/linkpulse-website-monitoring-tool)">Repository ↗\</a>

\</td> \</tr> \</table>

## Technology Stack

**Languages**

\<p>
\<img src="[https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)" alt="Python" />
\<img src="[https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white](https://img.shields.io/badge/SQL-4479A1?style=flat-square\&logo=postgresql\&logoColor=white)" alt="SQL" />
\<img src="[https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white](https://img.shields.io/badge/Go-00ADD8?style=flat-square\&logo=go\&logoColor=white)" alt="Go" />
\<img src="[https://img.shields.io/badge/Rust-Learning-000000?style=flat-square&logo=rust&logoColor=white](https://img.shields.io/badge/Rust-Learning-000000?style=flat-square\&logo=rust\&logoColor=white)" alt="Rust" />
\</p>

**Python Ecosystem**

\<p>
\<img src="[https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=flat-square\&logo=fastapi\&logoColor=white)" alt="FastAPI" />
\<img src="[https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white](https://img.shields.io/badge/Django-092E20?style=flat-square\&logo=django\&logoColor=white)" alt="Django" />
\</p>

**Databases & Infrastructure**

\<p>
\<img src="[https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square\&logo=postgresql\&logoColor=white)" alt="PostgreSQL" />
\<img src="[https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-003B57?style=flat-square\&logo=sqlite\&logoColor=white)" alt="SQLite" />
\<img src="[https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=flat-square\&logo=docker\&logoColor=white)" alt="Docker" />
\<img src="[https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white](https://img.shields.io/badge/Podman-892CA0?style=flat-square\&logo=podman\&logoColor=white)" alt="Podman" />
\</p>

**Development Environment**

\<p> \<img src="[https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black](https://img.shields.io/badge/Linux-FCC624?style=flat-square\&logo=linux\&logoColor=black)" alt="Linux" /> \<img src="[https://img.shields.io/badge/CachyOS-1793D1?style=flat-square&logo=archlinux&logoColor=white](https://img.shields.io/badge/CachyOS-1793D1?style=flat-square\&logo=archlinux\&logoColor=white)" alt="CachyOS" /> \<img src="[https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white](https://img.shields.io/badge/Git-F05032?style=flat-square\&logo=git\&logoColor=white)" alt="Git" /> \</p>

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

\<img src="assets/y-logo.webp" alt="Y" width="45" />

### Interested in building something meaningful?

Always open to connecting with developers and discussing backend engineering.

\<a href="[https://www.linkedin.com/in/yash-gaurkar-a897b3228/](https://www.linkedin.com/in/yash-gaurkar-a897b3228/)">
&#x20; Connect on LinkedIn ↗
\</a>

\<br/>\<br/>

\<sub>Built with curiosity. Driven by understanding.\</sub>

\</div>
