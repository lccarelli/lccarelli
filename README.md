<h1 align="center">Laura Carelli</h1>
<p align="center"><i>human after all 🤖</i></p>

<p align="center">
  <b>Tech Lead hands-on · Java, Kotlin, Spring Boot y Kafka sobre AWS</b><br/>
  Backend, plataforma y full stack · Argentina 🇦🇷 · remoto · ES / EN
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lccarelli/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-lccarelli-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:carelli.lc@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-carelli.lc%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

<details open>
<summary><b>🇦🇷 Español</b></summary>

Entrego iniciativas completas de punta a punta, del diseño y el código a la infraestructura y el despliegue. Hoy lidero el squad de Tiempo y Asistencia de una plataforma SaaS multi-tenant de RRHH y nómina. Antes pasé seis años en fintech, entre procesamiento de tarjetas, préstamos a comercios y billeteras digitales. Programo todos los días junto a agentes de IA, y armé el flujo de desarrollo AI-native de mi equipo.

### Lo que hago en el trabajo

Ese código es privado, así que lo cuento acá:

- **Eventos sobre Kafka:** una librería interna que se aplica como un aspecto sobre un método, con outbox transaccional, relay multi-tenant a MSK, DLQ y entrega at-least-once con deduplicación.
- **Arquitectura cloud:** la infraestructura en Terraform de un servicio de firma digital propio, con KMS, IAM cross-account, Aurora por tenant, EKS y alertas en Grafana.
- **Delivery:** servicios llevados a un template de CI/CD unificado, con preprod en EKS con Helm, producción en ECS y releases por tag.
- **Full stack:** microservicios en Java y Spring Boot, servicios NestJS sobre Kafka, Lambdas en Quarkus y Node, frontend en Angular y una app Ionic.
- **Desarrollo AI-native:** context engineering, memoria compartida de agentes y agentes programados que hacen el triage de cada ticket nuevo, con human-in-the-loop y evals.

### En producción

**Ashvattha Yoga** ([iOS](https://apps.apple.com/ar/app/ashvattha-yoga/id6761851198) · [Android](https://play.google.com/store/apps/details?id=io.snackfactory.ashvattha)): la primera app sobre **Turnify**, una plataforma de gestión para estudios que construimos con un socio. Incluye clases, tienda, cobros con Mercado Pago y lista de espera. Hice el backend reactivo en Kotlin y Spring Boot (WebFlux, R2DBC, PostgreSQL, Flyway), con JWT con roles, observabilidad con Micrometer y Loki, y tests de integración con Testcontainers. También hice la app en Flutter, con push, biometría y deep links.

### Proyectos

- 📨 [`video-eda`](https://github.com/lccarelli/video-eda): arquitectura orientada a eventos con Kafka. Spec-first con AsyncAPI, ADRs y contract testing con Pact.
- 🍲 [`banquete-app`](https://github.com/lccarelli/banquete-app): red social de recetas para iOS y Android. Ionic, Angular y Capacitor sobre Firebase, con emuladores y seed para correr local, y tests con Vitest.
- 🧘 [`sadhana`](https://github.com/lccarelli/sadhana): app Flutter de práctica de yoga. Local-first, bilingüe, con sánscrito en devanagari y prácticas modeladas como datos.
- ♟️ [`ajedrez-tdd`](https://github.com/lccarelli/ajedrez-tdd): ajedrez para dos jugadores construido con TDD, servido con Docker y Nginx.
- 🎄 [`advent-of-code`](https://github.com/lccarelli/advent-of-code): soluciones en Rust compiladas a WebAssembly, con [una visualización por día](https://lccarelli.github.io/advent-of-code/).
- 🔏 [`digital-signature-lab`](https://github.com/lccarelli/digital-signature-lab): firma digital en Go como implementación de referencia.
- 🛰️ [`observability`](https://github.com/lccarelli/observability): observabilidad distribuida en Go con OpenTelemetry, Jaeger, Grafana y Loki, e infraestructura en Terraform.
- ✂️ [`url-shortener`](https://github.com/lccarelli/url-shortener): acortador en Go con Redis sobre AWS Lambda, con [pruebas de carga en k6](https://github.com/lccarelli/url-shortener-load-test).
- ⚙️ [`archi`](https://github.com/lccarelli/archi): CLI en Rust que genera el esqueleto de un proyecto según lenguaje, framework y arquitectura.

### Cómo trabajo

- **Diagnóstico antes que código:** causa raíz, alcance y trade-offs por escrito.
- **Soluciones que escalan, no parches:** TDD cuando suma y tests de todos los casos.
- **Observable desde el día uno:** logs estructurados, métricas y alertas.
- **Documentación que sobrevive al equipo:** ADRs, runbooks y lo que aprendo queda escrito.

### Trayectoria

Workia (Tech Lead) · Clip · Pomelo · redbee Studios · Cognitiva · Technisys. Antes de la tecnología trabajé en operaciones de seguros y RRHH, y recibí el premio **Inspirational Leadership** de Zurich. Estudio en la **UTN**.

</details>

<details>
<summary><b>🇬🇧 English</b></summary>

I deliver complete initiatives end to end, from design and code to infrastructure and deployment. Today I lead the Time & Attendance squad of a multi-tenant HR and payroll SaaS platform. Before that I spent six years in fintech, across card processing, merchant lending and digital wallets. I code every day alongside AI agents, and I designed my team's AI-native development workflow.

### What I do at work

That code is private, so here's the short version:

- **Kafka events:** an internal library applied as an aspect over a method, with transactional outbox, multi-tenant relay to MSK, DLQ and at-least-once delivery with deduplication.
- **Cloud architecture:** the Terraform infrastructure for an in-house digital-signature service, with KMS, cross-account IAM, Aurora per tenant, EKS and Grafana alerts.
- **Delivery:** services moved to a unified CI/CD template, with preprod on EKS with Helm, production on ECS and tag-based releases.
- **Full stack:** Java and Spring Boot microservices, NestJS services on Kafka, Lambdas in Quarkus and Node, an Angular frontend and an Ionic app.
- **AI-native development:** context engineering, shared agent memory and scheduled agents that triage every new ticket, with human-in-the-loop and evals.

### In production

**Ashvattha Yoga** ([iOS](https://apps.apple.com/ar/app/ashvattha-yoga/id6761851198) · [Android](https://play.google.com/store/apps/details?id=io.snackfactory.ashvattha)): the first app on **Turnify**, a studio management platform I built with a partner. It covers classes, a store, Mercado Pago payments and a waitlist. I built the reactive backend in Kotlin and Spring Boot (WebFlux, R2DBC, PostgreSQL, Flyway), with role-based JWT, Micrometer and Loki observability, and Testcontainers integration tests. I also built the Flutter app, with push notifications, biometrics and deep links.

### Projects

- 📨 [`video-eda`](https://github.com/lccarelli/video-eda): event-driven architecture with Kafka. Spec-first with AsyncAPI, ADRs and contract testing with Pact.
- 🍲 [`banquete-app`](https://github.com/lccarelli/banquete-app): everyday-recipes social app for iOS and Android. Ionic, Angular and Capacitor on Firebase, with emulators and seed data to run locally, and Vitest tests.
- 🧘 [`sadhana`](https://github.com/lccarelli/sadhana): Flutter yoga practice app. Local-first, bilingual, with Sanskrit in Devanagari and practices modeled as data.
- ♟️ [`ajedrez-tdd`](https://github.com/lccarelli/ajedrez-tdd): two-player chess built test-first (TDD), served with Docker and Nginx.
- 🎄 [`advent-of-code`](https://github.com/lccarelli/advent-of-code): Rust solutions compiled to WebAssembly, with [one visualization per day](https://lccarelli.github.io/advent-of-code/).
- 🔏 [`digital-signature-lab`](https://github.com/lccarelli/digital-signature-lab): digital signatures in Go as a reference implementation.
- 🛰️ [`observability`](https://github.com/lccarelli/observability): distributed observability in Go with OpenTelemetry, Jaeger, Grafana and Loki, and infrastructure in Terraform.
- ✂️ [`url-shortener`](https://github.com/lccarelli/url-shortener): Go shortener with Redis on AWS Lambda, with [k6 load tests](https://github.com/lccarelli/url-shortener-load-test).
- ⚙️ [`archi`](https://github.com/lccarelli/archi): Rust CLI that scaffolds a project from a chosen language, framework and architecture.

### How I work

- **Diagnosis before code:** root cause, scope and trade-offs in writing.
- **Fixes that scale, not patches:** TDD where it pays off and tests for every case.
- **Observable from day one:** structured logs, metrics and alerts.
- **Docs that outlive the team:** ADRs, runbooks, and what I learn gets written down.

### Background

Workia (Tech Lead) · Clip · Pomelo · redbee Studios · Cognitiva · Technisys. Before tech I worked in insurance and HR operations and received Zurich's **Inspirational Leadership** award. I study at **UTN**.

</details>

### Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

---

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=lccarelli&hide_border=true" height="165"/>
</p>

<p align="center"><sub>i want to believe 🛸</sub></p>
