# Salary Management System

Web application for Indian office salary, advance, and reporting — built for scale (500+ employees, 50+ offices).

## Tech Stack

| Layer | Stack |
|-------|--------|
| Frontend | Next.js 15, TypeScript, Tailwind CSS, ShadCN UI, TanStack Query |
| Backend | Node.js, Express, TypeScript, JWT, RBAC |
| Database | MongoDB |

## Project Structure

```
salary-management-system/
├── backend/          # Express API
├── frontend/         # Next.js app
└── README.md
```

## Implemented Features (Phases 1–6)

- JWT authentication (access + refresh tokens)
- Super Admin & Sub Admin roles (RBAC) with office-scoped access
- Office & Sub Admin management
- **Employees** — auto code, bank & angadiya details, photo upload (local or Cloudinary)
- **Advances** — full or installment recovery
- **Salaries** — monthly generation, advance deduction, mark paid
- **Dashboard** — KPI cards, salary/advance charts, recent activity
- **Reports** — monthly salary, employee history, advance report
- **Export** — Excel & PDF for salary, employees, advances
- **Audit logs** — Super Admin activity viewer

## Quick Start

### Prerequisites

- Node.js 18+
- MongoDB running locally (or MongoDB Atlas URI)

### 1. Backend

```bash
cd backend
cp .env.example .env   # edit secrets for production
npm install
npm run seed         # creates super admin + sample offices
npm run dev          # http://localhost:5000
```

Default seed login:

- **Email:** `admin@salary.local`
- **Password:** `Admin@123`

### 2. Frontend

```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev          # http://localhost:3000
```

## API Endpoints

| Module | Endpoints |
|--------|-----------|
| Auth | `POST /login`, `/refresh`, `/logout`, `GET /me` |
| Offices | CRUD `/api/offices` |
| Users | CRUD `/api/users` (Super Admin) |
| Employees | CRUD `/api/employees`, `POST /:id/photo` |
| Advances | `GET/POST /api/advances` |
| Salaries | `GET /api/salaries`, `POST /generate`, `POST /:id/pay` |
| Dashboard | `GET /api/dashboard` |
| Reports | `/api/reports/monthly-salary`, `/employee-history`, `/advances` |
| Export | `/api/export/salary`, `/employees`, `/advances` (`?format=excel\|pdf`) |
| Audit | `GET /api/audit-logs` (Super Admin) |

## Salary Formula

```
Final Salary = Monthly Salary + Bonus + Other Addition
               - Other Deduction - Advance Deduction
```

No PF or tax deductions (per requirements).

## License

Private / internal use.
