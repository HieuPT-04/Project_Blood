<div align="center">
  <h1>Project Blood</h1>
  <p><strong>Full-stack blood donation management platform connecting donors, recipients, and blood bank administrators.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
    <img src="https://img.shields.io/badge/Spring_Boot-3.5.0-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6" />
    <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/Ant_Design-5-0170FE?style=flat-square&logo=antdesign&logoColor=white" alt="Ant Design" />
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#tech-stack">Tech Stack</a> ·
    <a href="#getting-started">Getting Started</a>
  </p>
</div>

---

## Overview

**Project Blood** is a full-stack web application for managing blood donation operations end-to-end. It supports **Guests**, **Donors / Recipients**, and **Administrators**, covering blood donation campaigns, donation and receive requests, blood type compatibility matching, blood unit warehouse inventory, nearby donor lookup on an interactive map, blogs, notifications, and support tickets.

## Features

| Role | Highlights |
| :--- | :--- |
| **Guest** | Public landing pages, blood type compatibility overview, donation process info, about & contact pages. |
| **Donor / User** | JWT registration & login, profile management, submit & track donation/receive requests, browse campaigns, **Near Me** interactive map (Leaflet), blogs, notifications, and support tickets. |
| **Admin** | Analytics dashboard, user & staff management, blood type & compatibility rules, donation/receive request approval workflows, blood unit warehouse tracking (testing & cancellation), campaigns, notifications, blogs, and support tickets. |

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 3.5.0, Spring Security, JWT (`jjwt`), Spring Data JPA/Hibernate, Hibernate Validator, Jakarta Mail, Lombok, Maven (`mvnw`) |
| **Frontend** | React 19, JavaScript, Vite 6, React Router DOM 7, Ant Design 5, Axios, Leaflet / React Leaflet, Recharts, Slate / TinyMCE, dayjs, ESLint |
| **Database** | MySQL 8 (includes SQL schema & seed dump) |

## Project Structure

```text
Project_Blood/
├── backend/    # Spring Boot REST API & SQL dump
└── frontend/   # React + Vite SPA
```

## Getting Started

**Prerequisites:** JDK 21 · Node.js & npm · MySQL 8

### 1. Database

Create a MySQL database named `blooddonate` and optionally import the included dump:

```bash
mysql -u root -p blooddonate < backend/dump-blooddonate-202506182219.sql
```

### 2. Backend

Update database credentials in `backend/src/main/resources/application.properties` if needed, then run:

```bash
cd backend
./mvnw spring-boot:run
```

> On Windows PowerShell, use `.\mvnw.cmd spring-boot:run`. API runs at `http://localhost:8080`.

### 3. Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

<details>
<summary><strong>Build, Lint & Test Commands</strong></summary>

```bash
# Backend
cd backend && ./mvnw test && ./mvnw package

# Frontend
cd frontend && npm run lint && npm run build
```

</details>
