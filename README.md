<div align="center">

# UNIverse

**A comprehensive university management system covering enrollment, scheduling, grading, and role-based access for students, faculty, and administrators.**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<sub>
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#demo">Demo</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

## Overview

UNIverse is a full-stack university management system with three distinct role-based interfaces (student, faculty, and supervisor), each with its own dashboard, permissions, and feature set. The backend exposes a RESTful API built with Spring Boot and Spring Data JPA, and the frontend is an Angular SPA with role-specific routing and views.

---

## Demo

https://github.com/user-attachments/assets/99dd1d67-a258-4fe0-9f6f-d5f1e468c08a

---

## Features

**Students**
- View enrolled courses and lecture materials
- Submit assignments and track deadlines
- Access grades and academic progress
- Receive announcements and event notifications

**Faculty (Doctors and TAs)**
- Manage assigned courses
- Create and grade assignments
- Upload lecture materials and post announcements

**Supervisors**
- Coordinate courses across departments
- Manage faculty assignments
- View system performance metrics and oversee department operations

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.x, Spring Data JPA |
| Database | H2 (development), MySQL/PostgreSQL (production) |
| Frontend | Angular 17+, TypeScript |
| API | RESTful HTTP |
| Build | Maven, Angular CLI |

---

## Running Locally

**Prerequisites:** Java 17+, Maven 3.8+, Node.js 18+

**Backend**
```bash
cd backend
mvn spring-boot:run
```
API available at `http://localhost:8080/api`

**Frontend**
```bash
cd frontend
npm install
ng serve
```
App available at `http://localhost:4200`

---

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
