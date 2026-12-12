<div align="center">

<img src="images/hero_banner.svg" alt="Hirers — a production-grade job portal backend" width="100%">

<br>

[![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring%20Security-7-6DB33F?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-Hibernate-59666C?logo=hibernate&logoColor=white)](https://spring.io/projects/spring-data-jpa)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20OAuth2-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![AWS](https://img.shields.io/badge/AWS-S3%20%C2%B7%20RDS%20%C2%B7%20SES-232F3E?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)

**[Architecture](#-system-architecture)** ·
**[Security](#-security)** ·
**[Data model](#-data--domain)** ·
**[API](#-api-reference)** ·
**[Getting started](#-getting-started)** ·
**[Deployment](#-build--deployment)** ·
**[System design PDF](docs/hirers_system_design.pdf)**

</div>

---

## ✦ Overview

**Hirers** is a backend-focused job portal that models the core workflows of a real recruitment platform — job seekers build profiles and apply, employers post and review, admins run the marketplace.

It is built with two goals in mind: ship a **realistic product**, and document **how Spring works underneath** — every request path, filter, proxy and query in this repository has a diagram that explains it.

<table>
<tr>
<td width="33%" valign="top">

**🔐 Secure by design**<br>
Stateless JWT, Google & GitHub OAuth2, email OTP verification, CSRF + CORS, breached-password screening and role-based access.

</td>
<td width="33%" valign="top">

**🧱 Clean layering**<br>
Controllers → services → Spring Data repositories, with DTOs at the edges and AOP, auditing and error handling kept out of business code.

</td>
<td width="33%" valign="top">

**☁️ Cloud-ready**<br>
Resumes and pictures on Amazon S3, MySQL on RDS, email via JavaMailSender / SES, a non-root multi-stage Docker image and Compose.

</td>
</tr>
</table>

---

## ✦ Product Scope

<table>
<tr>
<th width="25%">👤 Job Seekers</th>
<th width="25%">🏢 Employers</th>
<th width="25%">🛡️ Admins</th>
<th width="25%">⚙️ Platform</th>
</tr>
<tr>
<td valign="top">

- Register, verify email by OTP
- Sign in with password, Google or GitHub
- Profile, picture & resume upload
- Browse companies & active jobs
- Apply, track, withdraw
- Save / bookmark jobs

</td>
<td valign="top">

- Company-scoped job postings
- Create & edit jobs
- `DRAFT` → `ACTIVE` → `CLOSED`
- Review applicants
- Download resumes & photos
- Move applications through stages

</td>
<td valign="top">

- Manage companies
- Promote users to employer
- Assign employers to companies
- Search & page through users
- Triage contact messages

</td>
<td valign="top">

- Role-based access control
- Centralized exception handling
- Auditing (`createdBy` / `updatedBy`)
- AOP logging & timing
- Caffeine caching
- Actuator health & info

</td>
</tr>
</table>

---

## ✦ System Architecture

<p align="center">
  <img src="images/system_architecture.svg" alt="Hirers system architecture" width="100%">
</p>

Hirers follows a layered Spring Boot architecture that keeps HTTP concerns, business rules, persistence and infrastructure apart.

| Layer | Responsibility | Key types |
|---|---|---|
| **Edge** | DNS, routing, TLS and load balancing in front of the API | Route 53 · API Gateway · ALB |
| **Security** | CORS, CSRF, JWT verification, OAuth2 login, role checks | `HirersSecurityFilterChain`, `JwtTokenFilter` |
| **Web** | REST endpoints under `/api`, versioned by media type (`v=1.0`) | `*Controller`, `WebConfig` |
| **Service** | Business rules, transactions, DTO mapping | `*Service`, `ApplicationUtility` |
| **Persistence** | Spring Data repositories, JPQL fetch joins, auditing | `*Repository`, `BaseEntity` |
| **Infrastructure** | MySQL, S3, mail, cache, metrics | `S3StorageService`, `EmailService`, `CaffeineCacheConfig` |

---

## ✦ Request Lifecycle

<p align="center">
  <img src="images/request_lifecycle.svg" alt="End-to-end request lifecycle" width="100%">
</p>

A protected call travels **Client → Tomcat → Spring Security → DispatcherServlet → Controller → Service → Repository → MySQL** and back. Each hop has one job, which makes it obvious where authentication, validation, business rules, persistence and response building belong. Failures leave the chain early as a `401`, a `403`, or a uniform `ErrorResponseDto` from the global exception handler.

---

## ✦ Security

Security is a first-class part of Hirers rather than an isolated utility.

### Filter chain & authorization

<p align="center">
  <img src="images/security_filter_chain.svg" alt="Spring Security filter chain and authorization rules" width="100%">
</p>

Every request passes CORS, CSRF, the custom `JwtTokenFilter`, OAuth2 login handling and path-based authorization before it reaches a controller. Public paths skip JWT parsing, form login and HTTP Basic are disabled, and access-denied responses are written as JSON.

### JWT authentication

<p align="center">
  <img src="images/jwt_authentication.svg" alt="JWT login sequence" width="100%">
</p>

`POST /api/auth/login/public` authenticates through `ProviderManager` and `HirersAuthenticationProvider` — BCrypt match, local account, verified email — and `JwtUtil` returns a signed token inside `LoginResponseDto`.

### JWT implementation

<p align="center">
  <img src="images/jwt_implementation.svg" alt="JWT structure and per-request validation" width="100%">
</p>

The token is **signed by the server and verified on every protected request**. The server never trusts the payload on its own: the HMAC signature must verify against `JWT_SECRET_KEY` before the email and roles are placed in the `SecurityContext`. Tokens last 24 hours in development and 1 hour in production.

### OAuth2 social login

<p align="center">
  <img src="images/oauth2_login.svg" alt="OAuth2 social login sequence" width="100%">
</p>

Google and GitHub sign-in end in the same place as a password login: a Hirers JWT. `CustomOAuth2UserService` normalises the provider profile (falling back to GitHub's `/user/emails` for private emails) and the success handler finds or creates the user before redirecting to the frontend.

### Email verification & password reset

<p align="center">
  <img src="images/email_otp_flows.svg" alt="Email OTP verification and password reset flows" width="100%">
</p>

New accounts stay disabled until a 6-digit OTP (15-minute expiry) is confirmed. Password resets use a separate token, never reveal whether an account exists, and screen the new password against **Have I Been Pwned** before storing a fresh BCrypt hash.

### CORS — Cross-Origin Resource Sharing

<p align="center">
  <img src="images/cors.svg" alt="CORS preflight handling" width="100%">
</p>

Allowed origins, methods, headers, credentials and preflight max-age come from `app.cors.*` properties, bound by `CorsProperties` and registered for every path.

### CSRF — Cross-Site Request Forgery

<p align="center">
  <img src="images/csrf.svg" alt="CSRF protection with a cookie-to-header token" width="100%">
</p>

`CookieCsrfTokenRepository.withHttpOnlyFalse()` issues an `XSRF-TOKEN` cookie that the SPA echoes back in `X-XSRF-TOKEN`. A forged cross-site request carries the cookie but not the header, so it is rejected. Actuator endpoints are exempt so health probes keep working.

---

## ✦ Data & Domain

### Domain model

<p align="center">
  <img src="images/domain_model.svg" alt="Hirers relational data model" width="100%">
</p>

```text
User ── Role
 ├── Profile (resume & picture keys → S3)
 ├── Company ── Jobs ── Applications
 ├── Saved jobs (M:N)
 └── OTP tokens (email verification · password reset)
```

Companies and their job listings are loaded with JPQL `JOIN FETCH` to avoid the N+1 problem, and every business table inherits audit columns from `BaseEntity`.

### Application lifecycle

<p align="center">
  <img src="images/application_lifecycle.svg" alt="Job application lifecycle" width="100%">
</p>

Applications start as `PENDING` and employers move them through `IN_REVIEW` and `INTERVIEW` to `HIRED` or `REJECTED`. Job seekers can withdraw at any time. Job postings are created as `DRAFT` and toggled between `ACTIVE` and `CLOSED`.

### Media storage

<p align="center">
  <img src="images/media_storage.svg" alt="Resume and profile picture storage on Amazon S3" width="100%">
</p>

Files go to a private S3 bucket under per-user keys (`resumes/{userId}/{uuid}.pdf`). Only the key, original name and content type live in MySQL, and replacing a file deletes the previous object.

### Caching

<p align="center">
  <img src="images/caching.svg" alt="Caffeine in-process caching" width="100%">
</p>

Caffeine backs Spring's cache abstraction with three bounded caches — `jobs`, `companies` and `roles` — and company writes evict the `companies` cache.

---

## ✦ Cross-Cutting Concerns

### Aspect-oriented programming

<p align="center">
  <img src="images/aop_workflow.svg" alt="Spring AOP aspects in Hirers" width="100%">
</p>

Logging, timing, validation and audit run as aspects around the business code instead of inside it.

| Aspect | Advice | Purpose |
|---|---|---|
| `LoggingAndPerformanceAspect` | `@Around` | Method, arguments and execution time |
| `RegisterValidationAspect` | `@Before` | Registration field and breached-password checks |
| `LoginSuccessAuditAspect` | `@AfterReturning` | Audit successful logins |
| `ExceptionAuditAspect` | `@AfterThrowing` | Log every exception with context |

### Auditing

```text
Authenticated user → SecurityContext → AuditorAware → createdBy / updatedBy
```

### Exception handling

`GlobalExceptionHandler` (`@RestControllerAdvice`) turns exceptions into one consistent shape:

```json
{
  "apiPath": "uri=/api/jobs/employer",
  "errorCode": "INTERNAL_SERVER_ERROR",
  "errorMessage": "Employer not found",
  "errorTimestamp": "2026-12-12T20:15:30"
}
```

---

## ✦ API Reference

All routes are prefixed with `/api` and versioned through the media type (`Accept: application/vnd.bengj+json;v=1.0`, default `1.0`). Protected routes expect `Authorization: Bearer <JWT>`. Ownership is resolved from the token, so employer and job-seeker endpoints never trust IDs sent by the client.

<details>
<summary><b>🔑 Auth</b> — <code>/api/auth</code> · public</summary>

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/login/public` | Email + password login → JWT |
| `POST` | `/auth/register/public` | Create an unverified job-seeker account |
| `POST` | `/auth/verify-email/public` | Confirm the 6-digit OTP |
| `POST` | `/auth/resend-otp/public` | Issue a fresh verification code |
| `POST` | `/auth/forgot-password/public` | Email a password-reset code |
| `POST` | `/auth/reset-password/public` | Reset the password with the code |
| `GET` | `/csrf-token/public` | Fetch a CSRF token |
| `GET` | `/oauth2/authorization/{google\|github}` | Start social login (no `/api` prefix) |

</details>

<details>
<summary><b>👤 Job seeker</b> — <code>/api/users/…/jobseeker</code></summary>

| Method | Path | Description |
|---|---|---|
| `GET` | `/users/profile/jobseeker` | Current profile |
| `PUT` | `/users/profile/jobseeker` | Update profile — multipart `profile`, `profilePicture`, `resume` |
| `GET` | `/users/profile/picture/jobseeker` | Download profile picture |
| `GET` | `/users/profile/resume/jobseeker` | Download resume |
| `GET` | `/users/saved-jobs/jobseeker` | List saved jobs |
| `POST` | `/users/saved-jobs/{jobId}/jobseeker` | Save a job |
| `DELETE` | `/users/saved-jobs/{jobId}/jobseeker` | Remove a saved job |
| `GET` | `/users/job-applications/jobseeker` | List my applications |
| `POST` | `/users/job-applications/jobseeker` | Apply for a job |
| `DELETE` | `/users/job-applications/{jobId}/jobseeker` | Withdraw an application |

</details>

<details>
<summary><b>🏢 Employer</b> — <code>/api/jobs/…/employer</code></summary>

| Method | Path | Description |
|---|---|---|
| `GET` | `/jobs/employer` | Jobs of my company |
| `POST` | `/jobs/employer` | Create a job (starts as `DRAFT`) |
| `PUT` | `/jobs/{jobId}/employer` | Update a job |
| `PATCH` | `/jobs/{jobId}/status/employer` | Set `DRAFT` / `ACTIVE` / `CLOSED` |
| `GET` | `/jobs/applications/{jobId}/employer` | Applications for a job |
| `GET` | `/jobs/applications/{applicationId}/resume/employer` | Applicant resume |
| `GET` | `/jobs/applications/{applicationId}/picture/employer` | Applicant picture |
| `PATCH` | `/jobs/applications/employer` | Update application status & notes |

</details>

<details>
<summary><b>🛡️ Admin</b> — <code>/api/…/admin</code></summary>

| Method | Path | Description |
|---|---|---|
| `GET` | `/companies/admin` | All companies (cached) |
| `POST` | `/companies/admin` | Create a company |
| `PUT` | `/companies/{id}/admin` | Update a company |
| `DELETE` | `/companies/{id}/admin` | Delete a company |
| `GET` | `/users/page/admin` | Paged, sorted users |
| `GET` | `/users/search/admin?email=` | Find a user by email |
| `PATCH` | `/users/{userId}/role/employer/admin` | Promote to employer |
| `PATCH` | `/users/{userId}/company/{companyId}/admin` | Assign employer to company |
| `GET` | `/contacts/admin` · `/contacts/sort/admin` · `/contacts/page/admin` | Contact inbox — plain, sorted, paged |
| `PATCH` | `/contacts/{id}/status/admin` | Update message status |

</details>

<details>
<summary><b>🌐 Public</b></summary>

| Method | Path | Description |
|---|---|---|
| `GET` | `/companies/public` | Companies with their `ACTIVE` jobs |
| `POST` | `/contacts/public` | Send a contact message |
| `GET` | `/logging/public` | Logging smoke test |

</details>

---

## ✦ Technology Stack

| Layer | Technologies |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.1, Spring Framework 7 |
| Web | Spring MVC, embedded Tomcat, API versioning |
| Security | Spring Security 7, JJWT 0.13, OAuth2 Client (Google, GitHub), BCrypt, Have I Been Pwned |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Caching | Spring Cache, Caffeine |
| Storage & Mail | AWS SDK v2 (Amazon S3), JavaMailSender (SMTP / Amazon SES) |
| Observability | SLF4J / Logback, Spring AOP, Spring Boot Actuator, Amazon CloudWatch |
| Validation & Utils | Jakarta Bean Validation, Lombok, BeanUtils |
| API Docs & Testing | springdoc-openapi (Swagger UI), Postman |
| Build | Maven (wrapper included) |
| Containers | Docker (multi-stage), Docker Compose |
| Cloud | AWS — Route 53, API Gateway, Load Balancer, RDS for MySQL, S3, SES, CloudWatch |
| Frontend | React SPA (separate client) |
| Planned | Mobile app, real-time notifications, third-party job boards, ElastiCache |

---

## ✦ Getting Started

### Prerequisites

- Java 25+
- Git
- Docker & Docker Compose *(recommended)* — or a local MySQL instance
- Optional: Postman, an AWS account (S3), SMTP credentials, Google / GitHub OAuth apps

### 1 · Clone

```bash
git clone https://github.com/BenGJ10/Hirers.git
cd Hirers
```

### 2 · Configure

```bash
cp .env.example .env   # then fill in the values
```

| Variable | Purpose |
|---|---|
| `MYSQL_ROOT_PASSWORD` · `MYSQL_DATABASE` | MySQL container bootstrap |
| `MYSQL_HOST_PORT` · `BACKEND_PORT` | Host ports (defaults `3307` · `8080`) |
| `SPRING_PROFILES_ACTIVE` | Active Spring profile |
| `DATABASE_USERNAME` · `DATABASE_PASSWORD` | Datasource credentials |
| `JWT_SECRET_KEY` | HMAC signing secret — keep it long and private |

Mail, S3, OAuth2, CORS and actuator settings use the keys shown in `src/main/resources/application-prod.properties` (`spring.mail.*`, `aws.s3.bucket-name`, `aws.region`, `spring.security.oauth2.client.registration.*`, `app.cors.*`, `app.oauth2.authorized-redirect-uri`). Local `application.properties` files are kept out of the repository.

### 3 · Run

**With Docker Compose** — backend + MySQL:

```bash
docker compose up --build
```

**With Maven** — against your own MySQL:

```bash
./mvnw spring-boot:run
```

Seed the schema and reference data from `src/main/resources/sql` (`jobportal-schema.sql`, then `jobportal-data.sql`).

### 4 · Explore

| What | Where |
|---|---|
| API base | `http://localhost:8080/api` |
| Swagger UI | `http://localhost:8080/api/swagger-ui.html` |
| Health | `http://localhost:8080/hirers/actuator/health` |

---

## ✦ Build & Deployment

<p align="center">
  <img src="images/docker_deployment.svg" alt="Containerised build and deployment" width="100%">
</p>

The multi-stage `Dockerfile` resolves dependencies and packages the jar on JDK 25, then runs it on a slim JRE 25 image as a non-root `hirers` user with container-aware memory settings. Locally, Compose wires the backend to MySQL; in production the same image runs behind Route 53, API Gateway and a load balancer, backed by RDS, S3, SES and CloudWatch.

---

## ✦ System Design Document

The full design write-up is in [`docs/hirers_system_design.pdf`](docs/hirers_system_design.pdf), a 10-page PDF. It covers the architecture, request lifecycle and API design, security, authentication flows, data model, core workflows, storage and caching, deployment, trade-offs and roadmap.

---

## ✦ Project Structure

```text
src/main/java/com/bengj/hirers
├── aspect/          AOP — logging, performance, audit, registration validation
├── audit/           AuditorAware for createdBy / updatedBy
├── auth/            login, registration, OTP verification, password reset
├── cache/           Caffeine cache manager
├── company/         company controller & service
├── config/          web (prefix + API versioning), S3 client, logging endpoint
├── contact/         contact messages
├── constant/        application constants
├── dto/             request / response records
├── entity/          JPA entities + BaseEntity
├── enums/           JobApplicationStatus, AuthProvider
├── exception/       GlobalExceptionHandler
├── job/             employer job & application management
├── repository/      Spring Data repositories
├── s3/              S3 storage service
├── security/        filter chain, JWT, OAuth2, CORS, CSRF, paths
├── user/            profiles, saved jobs, applications, admin user ops
└── util/            DTO mapping & security helpers
```

---

## ✦ Engineering Focus

Hirers is built around understanding **why** Spring applications behave the way they do:

- How an HTTP request travels through Tomcat and Spring MVC
- How Spring Security intercepts requests and reconstructs a JWT identity on every call
- How authentication reaches the `SecurityContext` and how authorization decisions are made
- How controllers delegate to services, and services to repositories
- How Spring Data JPA turns repository calls into Hibernate operations and SQL
- How transactions, auditing and caching shape persistence
- How AOP proxies intercept method execution
- How CORS and CSRF fit into browser security
- How the application evolves toward a production deployment on AWS

---

## ✦ Project Philosophy

**1 · Build a realistic product.** The application models real job-platform workflows rather than isolated Spring Boot examples.

**2 · Understand the framework underneath.** The diagrams document the internal flow of Spring Boot, Spring Security, JPA, Hibernate, JWT, OAuth2, AOP and web-security mechanisms.

The result is both a **working backend application** and a **technical reference for modern Spring Boot development**.

---

## ✦ License

This project is currently maintained as a learning, engineering, and portfolio project.
