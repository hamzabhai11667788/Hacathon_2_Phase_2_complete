# Hacathon_2_Phase_2_complete
# Hackathon Todo App – Phase II 🚀

A Full-Stack Todo Application built for **Hackathon Phase II** using a
**spec-driven development approach** with **Claude Code + Spec-Kit Plus**.

This repository currently contains the **frontend scaffold**.
The backend and full authentication flow are under active development.

---

## 🧠 Project Overview

The goal of this project is to transform a basic console-based todo app
into a **modern, multi-user web application** with:

- Persistent storage
- Secure authentication
- RESTful APIs
- Clean, scalable architecture

The project follows the official Hackathon Phase II specification.

---

## 🛠 Tech Stack (Planned & In Progress)

### Frontend
- **Next.js 16 (App Router)**
- TypeScript
- Tailwind CSS
- React Hook Form
- Zod
- TanStack Query
- Better Auth (JWT-based authentication)

### Backend (In Progress)
- FastAPI (Python)
- SQLModel (ORM)
- Neon Serverless PostgreSQL
- JWT Authentication (Better Auth integration)

---

## 🔐 Authentication Strategy

- User authentication handled on the frontend using **Better Auth**
- JWT tokens issued on login
- Tokens attached to API requests via `Authorization: Bearer`
- Backend verifies JWT and enforces user-level data isolation

---

## 📁 Project Structure



