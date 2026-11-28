<div align="center">

# Hi, I'm Orlando 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1500&color=BD93F9&center=true&vCenter=true&width=700&lines=Tech+Lead+%C2%B7+Legacy+Modernization+%C2%B7+Cloud+Architecture;Connecting+legacy+cores+to+Azure+with+API-led+design;Python+%C2%B7+Java+%C2%B7+PostgreSQL+%C2%B7+Serverless)](https://orlandomyjourney.dev/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/orlandomyjourney/)
[![Website](https://img.shields.io/badge/Web-orlandomyjourney.dev-bd93f9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://orlandomyjourney.dev/)
[![Resume](https://img.shields.io/badge/Resume-PDF-44475a?style=for-the-badge&logo=readthedocs&logoColor=white)](https://orlandomyjourney.dev/cv/Orlando-Guzman-Resume.pdf)

</div>

---

## 🌎 About me

I'm a **Tech Lead** and Telematics Engineer based in Mexico City, with 3+ years in insurance IT. At **AXA Seguros** I lead a team of 9 developers on a **legacy modernization project**: a core insurance system built on **Progress OpenEdge** (ABL/4GL) is exposed as REST services and connected to cloud-native components on Azure.

I believe legacy systems are not something to throw away: they hold years of business knowledge. My focus is on **connecting them safely to the modern world**: API-led design, queues, serverless, microservices and resilience patterns, without stopping the business.

I also speak at universities and tech events (Anáhuac, IPN, Talent Land, Microsoft) and was a **Microsoft Learn Gold Student Ambassador**, teaching Azure to students.

## 🇲🇽 Sobre mí

Soy **Tech Lead** e ingeniero en Telemática en CDMX, con más de 3 años en TI de seguros. En **AXA Seguros** lidero a un equipo de 9 desarrolladores en un **proyecto de modernización de legado**: un sistema core de seguros en **Progress OpenEdge** (ABL/4GL) se expone como servicios REST y se conecta con componentes cloud-native en Azure.

Creo que los sistemas legados no se tiran: guardan años de conocimiento del negocio. Mi enfoque es **conectarlos de forma segura con lo moderno**: diseño API-led, colas, serverless, microservicios y patrones de resiliencia, sin detener la operación.

He dado charlas en Anáhuac, IPN, Talent Land y Microsoft, y fui **Microsoft Learn Gold Student Ambassador** enseñando Azure a estudiantes.

---

## 🎯 What I'm building towards / Hacia dónde voy

- **Cloud Solutions Architect** for systems with frontend, backend, data and AI, working remotely with international teams.
- Mastering **cloud architecture, migrations and resilient design decisions** (Azure first, AWS next).
- Growing as a **technical leader**: documented decisions, honest trade-offs, teams that ship.
- Launching my own **SaaS products with Python**.

## 🧭 Architecture I work with / Arquitectura con la que trabajo

```mermaid
flowchart LR
    FE[Frontend<br/>Angular / React] --> API[API Gateway<br/>API-led: Experience · Process · System]
    API --> MS[Microservices<br/>Java 21 + Quarkus]
    API --> ORQ[Orchestration<br/>Azure Logic Apps]
    ORQ --> FN[Azure Functions<br/>Python]
    ORQ --> SB[Azure Service Bus<br/>queues & retries]
    MS --> PG[(PostgreSQL / Azure SQL)]
    SB --> FN
    API --> CORE[Legacy Core<br/>Progress OpenEdge<br/>REST / SOAP via AppServer]
    FN -. health check .-> CORE
```

Typical concerns: idempotency, retries and dead-letter handling when the legacy core is unavailable, traceability with UUIDs, OAuth 2.0 and rate limiting at the gateway, secure network boundaries, CI/CD and test coverage.

> Generic pattern. Company-specific details stay private. / Patrón genérico; los detalles de la empresa son privados.

---

## 🛠️ Tech stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Progress ABL](https://img.shields.io/badge/Progress%20OpenEdge-ABL%2F4GL-5CB85C?style=flat)

**Backend & Frameworks**
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat&logo=quarkus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js%20%2F%20Express-339933?style=flat&logo=nodedotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)

**Cloud & DevOps**
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat&logo=redhatopenshift&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat&logo=sonarqubeserver&logoColor=white)

**Data & Integration**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Azure SQL](https://img.shields.io/badge/Azure%20SQL-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![MuleSoft](https://img.shields.io/badge/MuleSoft%20API%20Manager-00A1E0?style=flat&logo=mulesoft&logoColor=white)
![Azure Service Bus](https://img.shields.io/badge/Service%20Bus-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI%20%2F%20Swagger-6BA539?style=flat&logo=openapiinitiative&logoColor=white)

**Azure services I've used in real projects:** Logic Apps, Functions, Service Bus, Static Web Apps, Web Apps.

---

## 📜 Certifications & learning / Certificaciones y formación

| Type | Name |
|---|---|
| **Certification** | Microsoft Azure Fundamentals (AZ-900) · Scrum Fundamentals Certified (SFC), SCRUMstudy |
| **LinkedIn Learning (2026)** | Software Architecture Foundations · Software Architecture: From Developer to Architect |
| **Platzi (2026)** | Fundamentals of AI Agents · Technology Management · Claude Code for Programmers · Git and GitHub |
| **Studying now** | AZ-104 (Azure Administrator) · TOGAF |

---

## 🚀 Projects & code / Proyectos y código

| Project | What it is | Tech |
|---|---|---|
| [**Personal website**](https://github.com/orlandomyjourney/orlandomyjourney_web) · [orlandomyjourney.dev](https://orlandomyjourney.dev/) | Bilingual (EN/ES) personal site, prerendered to static HTML, with CI/CD and a custom domain | Angular · TypeScript · SCSS · GitHub Actions |
| **SaaS for nutritionists & personal trainers** *(in development)* | Multi-role platform (admin, professional, patient) with subscriptions and appointments. 3-layer backend, JWT auth (access + refresh cookie), MinIO for files, CI/CD with GitHub Actions, designed to self-host on a Raspberry Pi (ARM64) | Python · FastAPI · PostgreSQL · React + TS · Docker |
| **yt-box** *(personal)* | Dockerized video downloader: Python backend + Angular dark-theme frontend with login, running on a Raspberry Pi and reachable privately through Tailscale | Python · yt-dlp · Angular · Docker · Tailscale |
| **Second brain with Claude** *(personal)* | Local MCP server that connects my Obsidian vault with Claude, synced to a Raspberry Pi with Syncthing for mobile access | Python · MCP · Obsidian · Syncthing |
| **Autonomous UAV with computer vision & LoRa** *(degree project, 2022–2023)* | Drone built from scratch: pick a point on a map, it flies there, avoids obstacles with YOLOv3-tiny on a Raspberry Pi 4 and reports its position every second over LoRa, without Wi-Fi or cellular coverage | Python · Flask · YOLOv3-tiny · LoRa SX1276 · Pixhawk / MAVLink |
| **Legacy → near real-time analytics** *(architecture design)* | Design to move data from a transactional Progress database to OLAP / Power BI using a read-only replica + ETL, avoiding lock contention on the production DB | Progress Replication · ODBC/JDBC · PostgreSQL · Power BI |

> Company code is private. The projects above are personal work or architecture patterns I can discuss openly.
>
> El código de la empresa es privado. Los proyectos de arriba son personales o patrones de arquitectura que sí puedo compartir.

---

## ✍️ Sharing what I learn / Compartiendo lo que aprendo

I write on LinkedIn about software architecture, legacy modernization and becoming a Tech Lead:

- *Monolith ≠ Bad*: when a monolith is the right pattern
- Messaging and orchestration: not everything deserves a queue
- Idempotency, retries and resilience when the legacy core goes down
- API-led connectivity and refining user stories between BAs and developers
- What I'm learning about AI agents and Claude Code: controls in the code, not in the prompt

🌐 **Web:** [orlandomyjourney.dev](https://orlandomyjourney.dev/)
💼 **LinkedIn:** [linkedin.com/in/orlandomyjourney](https://www.linkedin.com/in/orlandomyjourney/)

---

<div align="center">

*Let's talk about legacy modernization, cloud architecture or Python SaaS. / Hablemos de modernización de legados, arquitectura cloud o SaaS con Python.*

</div>
