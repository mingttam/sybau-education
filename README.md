# 🎓 Sybau Education — Monorepo

This repository consolidates all subprojects of the **Sybau Education** system.  
Each module resides in its own folder and preserves its full Git commit history.

## 📁 Folder Structure

sybau-education/
│
├── javaspringboot-course-project/ # Backend API (Spring Boot)
├── nextjs-course-project/ # Main web app (Next.js)
├── reactjs-course-project/ # Admin dashboard (React)
└── pdf_convert/ # PDF conversion service (Nodejs)

## 🔗 Original Repositories

| Module           | Description             | Original Repo                                                                                 |
| ---------------- | ----------------------- | --------------------------------------------------------------------------------------------- |
| Java Spring Boot | Core backend service    | [🔗 javaspringboot-course-project](https://github.com/mingttam/javaspringboot-course-project) |
| Next.js          | Main website frontend   | [🔗 nextjs-course-project](https://github.com/mingttam/nextjs-course-project)                 |
| ReactJS          | Admin dashboard         | [🔗 reactjs-course-project](https://github.com/mingttam/reactjs-course-project)               |
| PDF Convert      | File conversion service | [🔗 pdf_convert](https://github.com/mingttam/html-to-image)                                   |

## 🚀 Quick Start (Local)

### 1. Backend (Spring Boot)

```bash
cd javaspringboot-course-project
./mvnw spring-boot:run
```

### 2. Frontend (Next.js)

```bash
cd nextjs-course-project
npm install
npm run dev
```

### 3. Dashboard (React)

```bash
cd reactjs-course-project
npm install
npm run dev
```

### 4. PDF Service

```bash
cd pdf_convert
npm install
npm start

Each subproject retains its original commit history.

This monorepo is used for centralized management and collaboration.

Any future updates should be made within the appropriate subfolder.

© 2025 — Sybau Education Project
```
