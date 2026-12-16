# Hi, I'm Oliver Díaz 👋

<img src="./bannerprofile.png" alt="Banner" style="border: 1px solid #333; border-radius: 10px; width: 100%;">

## Full Stack Developer | Java · Spring Boot · Node.js · React · Angular

I'm a Full Stack Developer working across backend and frontend: **Java and Spring Boot** on the backend, **Node.js, NestJS and Express** for APIs and services, and **React, Next.js and Angular** on the frontend. I build REST APIs, work with relational and NoSQL databases, and care about automated testing, software architecture and deployment.

---

## 🧑‍💻 About Me

I'm a Computer Science student at the Universidad Autónoma de Santo Domingo (UASD), currently finishing my Licenciatura en Informática. I develop both frontend and backend applications — Java/Spring Boot and Node.js on the backend, React, Next.js and Angular on the frontend — and I've built complete portfolio projects with testing, documentation and real deployments.

My work ranges from a modular monolith banking API in Java to a bilingual news platform running in production and a multi-service e-commerce ecosystem.

---

## 🚀 Tech Stack

<table style="border: none; background-color: inherit;">
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;"><strong>Backend</strong></td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="50" height="50" title="Java 21">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" width="50" height="50" title="Spring Boot">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="50" height="50" title="Node.js">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nestjs/nestjs-original.svg" width="50" height="50" title="NestJS">
      <img src="https://skillicons.dev/icons?i=express" width="50" height="50" title="Express">
      <br><sub>Java 21 · Spring Boot · Node.js · NestJS · Express</sub>
    </td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;"><strong>Frontend</strong></td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="50" height="50" title="JavaScript">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="50" height="50" title="TypeScript">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="50" height="50" title="React">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" width="50" height="50" title="Next.js">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/angular/angular-original.svg" width="50" height="50" title="Angular">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="50" height="50" title="HTML5">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="50" height="50" title="CSS3">
      <br><sub>JavaScript · TypeScript · React · Next.js · Angular · HTML/CSS</sub>
    </td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;"><strong>Databases</strong></td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="50" height="50" title="PostgreSQL">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" width="50" height="50" title="MongoDB">
      <br><sub>PostgreSQL · MongoDB</sub>
    </td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;"><strong>Testing</strong></td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jest/jest-plain.svg" width="50" height="50" title="Jest">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/playwright/playwright-original.svg" width="50" height="50" title="Playwright">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitest/vitest-original.svg" width="50" height="50" title="Vitest">
      <br><sub>JUnit 5 · Mockito · Testcontainers · Playwright · Jest · Vitest</sub>
    </td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;"><strong>Tools & DevOps</strong></td>
  </tr>
  <tr style="border: none; background-color: inherit;">
    <td style="border: none; background-color: inherit;">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" width="50" height="50" title="GitHub Actions">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="50" height="50" title="Git">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="50" height="50" title="Docker">
      <br><sub>Git · GitHub Actions · Docker · Maven · Flyway · CI/CD</sub>
    </td>
  </tr>
</table>

---

## ⭐ Featured Projects

### 🏦 1. Banco El Capital — Java Backend

A modular monolith banking API built as a long-term portfolio project, designed to evolve progressively in architectural complexity.

**Stack:** Java 21 · Spring Boot 3.5 · Spring Data JPA · PostgreSQL 16 · Flyway · Maven · JUnit 5 · Mockito · Testcontainers · ArchUnit

- **Modular architecture** — internal modules (`accounts`, `customers`, `financialops`, `beneficiaries`, `audit`) with boundaries enforced by ArchUnit tests.
- **Financial-grade API design** — idempotent operations (`Idempotency-Key` + SHA-256), transactional transfers with double authorization and deterministic lock ordering, consistent error handling per module.
- **Serious testing** — unit tests with JUnit 5/Mockito, PostgreSQL integration tests with Testcontainers, and a CI gate that fails if integration tests are skipped.

> **Honest note:** identity/authorization currently uses an explicit MVP mechanism (actor headers). Production-grade Spring Security is planned, not yet implemented.

[View Repository](https://github.com/oliverdiaz873/banco-el-capital)

---

### 📰 2. Newshub — Full-Stack Platform

A bilingual (Spanish/English) news platform with a public storefront, an editorial back-office, and a REST API — developed end to end and deployed in production. First stable release: [v1.0.0](https://github.com/oliverdiaz873/newshub/releases/tag/v1.0.0).

**Stack:** NestJS 11 · Node.js · Prisma · PostgreSQL · Next.js 16 · React 19 · TypeScript · JWT · Playwright · Docker

- **Complete product** — editorial workflow (draft → review → published), scheduling, version history, audit log, and outbound syndication.
- **Real security** — JWT access tokens with rotating HttpOnly refresh cookies, role-based access (`admin`, `editor`, `reviewer`), CSRF protection, throttling.
- **Tested end to end** — Jest unit/integration tests, API E2E specs, and a Playwright suite; multi-job CI with security audit gates.

**Live:** [Storefront](https://newshub-web-two.vercel.app) · [Editorial Dashboard](https://newshub-dashboard-blue.vercel.app) · [API](https://newshub-mc3o.onrender.com)

[View Repository](https://github.com/oliverdiaz873/newshub)

---

### 🛒 3. Hipermercado Superior — Full-Stack E-commerce Ecosystem

A coordinated multi-service e-commerce platform: one backend API consumed by two customer storefronts and an admin dashboard, with a centralized E2E testing harness.

**Stack:** Node.js · Express · TypeScript · MongoDB · JWT · Angular · Next.js · Playwright · Docker · GitHub Actions

- **Ecosystem, not a single app** — API + Next.js storefront + Angular storefront + admin dashboard + independent Playwright E2E harness, orchestrated across repositories.
- **Cross-app validation** — the E2E suite tests full flows (frontend → API → persistence → dashboard) against the whole ecosystem.
- **Deployed frontends** — storefronts and dashboard live on Vercel; infrastructure documented in a dedicated repository.

**Live:** [Next.js Storefront](https://superior-hypermarket-storefront-nex.vercel.app) · [Angular Storefront](https://superior-hypermarket-storefront-ang.vercel.app) · [Admin Dashboard](https://superior-hypermarket-dashboard.vercel.app)

[Infrastructure & Architecture Docs](https://github.com/oliverdiaz873/superior-hypermarket-infrastructure) · [API](https://github.com/oliverdiaz873/superior-hypermarket-api) · [E2E Harness](https://github.com/oliverdiaz873/superior-hypermarket-e2e)

---

## 🎓 Education

**Universidad Autónoma de Santo Domingo (UASD)** — Licenciatura en Informática · Student in final year

---

## 📈 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=oliverdiaz873&show_icons=true&theme=default)

---

## 📫 Open to Work

I'm looking for **Junior Full-Stack / Backend roles** — remote, hybrid or on-site.

[GitHub Profile](https://github.com/oliverdiaz873) · [All Repositories](https://github.com/oliverdiaz873?tab=repositories)
