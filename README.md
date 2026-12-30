<div align="center">

# UNIverse

[![CI](https://img.shields.io/github/actions/workflow/status/janamirashed/UNIverse/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/janamirashed/UNIverse/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-20-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<sub>
<a href="#demo"><b>Demo</b></a> &nbsp;·&nbsp;
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#project-structure">Structure</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

A comprehensive university management system covering enrollment, scheduling, grading, and role-based access for students, faculty, and supervisors.

## Overview

UNIverse is a full-stack university management system with three distinct role-based interfaces (student, faculty, and supervisor), each with its own dashboard, permissions, and feature set. The backend exposes a RESTful API built with Spring Boot and Spring Data JPA, and the frontend is an Angular SPA with role-specific routing and views.

## Demo

https://github.com/user-attachments/assets/99dd1d67-a258-4fe0-9f6f-d5f1e468c08a

## Features

- **Students:** View enrolled courses and lecture materials, submit assignments, track deadlines, access grades, and receive announcements
- **Faculty (Doctors and TAs):** Manage assigned courses, create and grade assignments, upload lecture materials, and post announcements
- **Supervisors:** Coordinate courses across departments, manage faculty assignments, and monitor department operations

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.2, Spring Data JPA, Spring Security |
| Database | H2 (development), MySQL (production) |
| Frontend | Angular 20, TypeScript 5.9 |
| API | RESTful HTTP |
| Build & CI | Maven, Angular CLI, GitHub Actions |

## Project Structure

<details>
<summary><b>View directory tree</b></summary>

```text
UNIverse/
├── .github/workflows/
│   └── ci.yml                                # Backend Maven compile workflow
├── assets/
│   ├── demo_video/Demo_video_UNIverse.mp4    # Recorded demo video
│   └── ui/                                   # Auth and role screenshots
├── backend/
│   ├── src/main/java/                        # Controllers, services, entities, security
│   ├── src/main/resources/                   # Spring configuration
│   ├── src/test/java/                        # Backend tests
│   └── pom.xml
├── data/                                     # Local H2 database file
├── frontend/
│   ├── src/app/
│   │   ├── core/
│   │   └── features/
│   └── package.json
├── BACKEND_SETUP.md
└── IMPLEMENTATION_SUMMARY.md
```

</details>

## Running Locally

**Prerequisites:** Java 17+, Maven 3.8+, Node.js 18+

```bash
# Backend (http://localhost:8080/api)
cd backend
./mvnw spring-boot:run

# Frontend (http://localhost:4200)
cd frontend
npm install
npm start
```

## Authors

Jana Rashed · Esraa AbdElhay · Nour El Saraf · Mohamed Wahban · Yousef Rashidy

---

<div align="center">
<sub>
<strong>Jana Rashed</strong> &nbsp;·&nbsp;
<a href="https://github.com/janamirashed">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/jana-rashed/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://janamirashed.github.io/my-portfolio/">Portfolio</a>
</sub>
</div>
