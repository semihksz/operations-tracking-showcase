[🇹🇷 Türkçe](README.md) | 🇬🇧 English

# Branch Operations Tracking Panel

![Next.js 16](https://img.shields.io/badge/Next%2Ejs_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-1F2937?style=for-the-badge&logo=drizzle&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![shadcn ui](https://img.shields.io/badge/shadcn_ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Overview

A modern web application, with server and interface in one codebase, for **tracking from one panel** the food-delivery platform operations of multiple restaurant branches.

## 📊 Scale

| 170+ files | 120+ TypeScript files | Full-stack TypeScript |
| :---: | :---: | :---: |

## 📈 Development statistics

| 29 pull requests | 35 issues | 26 branches |
| :---: | :---: | :---: |

## 🧩 Application layers

| Layer | Responsibility | Technology |
| --- | --- | --- |
| Interface | Pages and reusable components | React 19, shadcn/ui, Base UI |
| Server | Server-side actions and sessions | Next.js 16, JOSE |
| Data | Schema, queries and migrations | Drizzle ORM, PostgreSQL |
| Validation | Input checking | Zod |

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Application | Next.js 16, React 19, TypeScript |
| Database | PostgreSQL 17, Drizzle ORM, Drizzle Kit |
| UI | Tailwind CSS, shadcn/ui, Base UI, Lucide, Sonner, dark/light theme |
| Auth and validation | JOSE, Zod |
| Data import | read-excel-file |
| Quality and environment | ESLint, GitHub Actions, Docker Compose |

## ⚙️ Engineering approach

- End-to-end type safety: TypeScript from database to interface
- Schema changes managed with migrations
- Automated checks with GitHub Actions

## 🔄 Development and release process

```mermaid
flowchart LR
    A[Issue] --> B[Development] --> C[Pull request] --> D[Review and testing] --> E[Staging] --> F[Production]
```

| Stage | What happens |
| --- | --- |
| Planning | Work is defined and an issue is opened |
| Development | The change is made on a separate branch |
| Quality control | The pull request is tested |
| Staging | The change is verified in a production-like environment |
| Production | The approved version is released |

## 👤 My role: Technical Team Lead

I managed the flow from defining the work to putting it live:

- **Planning:** Turning needs into issues
- **Quality control:** Testing pull requests
- **Staging releases:** Deploying changes to staging and verifying them
- **Production releases:** Shipping approved versions

---

> 🔒 This is a private codebase. Source code, business logic and client information are not shared.
