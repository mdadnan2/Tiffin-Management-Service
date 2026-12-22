# Tiffin Management System

A full-stack meal and tiffin management application that helps users schedule meals, manage meal consumption, track spending, and view analytics. It includes separate user and admin experiences.

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge&logo=vercel)](https://tiffin360.vercel.app/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

## Live Application

- **Live Demo:** https://tiffin360.vercel.app/
- **API Documentation:** https://tiffin-management-system-4uoa.onrender.com/api/docs#/

## Application Screenshots

### Login
![Tiffin Management Login](./screenshots/login.png)

### Registration
![Tiffin Management Registration](./screenshots/register-page.png)

### User Dashboard
![Tiffin Management Dashboard](./screenshots/dashboard.png)

### Meal Management
![Tiffin Management Meal Scheduling](./screenshots/meal-management.png)

### Analytics Dashboard
![Tiffin Management Analytics](./screenshots/analytics.png)

### Admin Dashboard
![Tiffin Management Admin Dashboard](./screenshots/admin-dashboard.png)

## Key Features

### Authentication and Access Control
- JWT-based authentication with access and refresh tokens.
- Password hashing using bcrypt.
- Role-based access for USER and ADMIN.
- Protected routes and authentication guards.

### Meal Management
- Create, update, and cancel meal records.
- Schedule meals for individual or multiple days.
- Select dates and meal types.
- Support for breakfast, lunch, dinner, and custom meals.
- Add notes and special instructions.
- Filter meals by date and scheduling preferences.

### Dashboard and Analytics
- User dashboard with meal consumption statistics.
- Monthly and weekly spending summaries.
- Meal-type distribution.
- Average meal cost and total spending.
- Calendar-based meal overview.

### Dynamic Pricing
- Per-user meal pricing.
- Price history tracking.
- Meal cost calculation.
- Spending summaries.

### Admin Dashboard
- View registered users.
- Monitor meal statistics.
- View user-level meal summaries.
- Review total meals and revenue statistics.

### User Interface
- Responsive application interface.
- Dark mode support.
- Interactive calendar.
- Framer Motion animations.
- Toast notifications and loading states.

## Technology Stack

### Backend
| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| NestJS 10 | Backend framework |
| TypeScript | Programming language |
| Prisma 5 | ORM |
| PostgreSQL | Relational database |
| Passport and JWT | Authentication |
| bcryptjs | Password hashing |
| class-validator | Request validation |
| Swagger | API documentation |

### Frontend
| Technology | Purpose |
|---|---|
| Next.js 14 | React framework |
| React 18 | UI library |
| TypeScript | Programming language |
| Tailwind CSS | Styling |
| Axios | HTTP requests |
| Framer Motion | Animations |
| Recharts | Data visualization |
| Lucide React | Icons |
| Sonner | Toast notifications |

### Deployment and Tools
- Vercel – Frontend hosting
- Render – Backend hosting
- Neon PostgreSQL – Database hosting
- Git and GitHub – Version control

## Application Architecture

The application is organized into separate frontend and backend projects.

```text
Tiffin-Management-Service/
├── backend/
│   ├── src/
│   ├── prisma/
│   └── package.json
│
├── frontend/
│   ├── app/
│   ├── components/
│   └── package.json
│
├── screenshots/
│   ├── login.png
│   ├── register-page.png
│   ├── dashboard.png
│   ├── meal-management.png
│   ├── analytics.png
│   └── admin-dashboard.png
│
├── docker-compose.yml
├── render.yaml
└── README.md
```

## API Documentation

Interactive API documentation is available through Swagger:

[Open Tiffin Management API Documentation](https://tiffin-management-system-4uoa.onrender.com/api/docs#/)

### Main API Endpoints

#### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/auth/refresh` | Refresh access token |
| GET | `/auth/me` | Get current user |

#### Meals

| Method | Endpoint | Description |
|---|---|---|
| POST | `/meals` | Create a meal |
| POST | `/meals/bulk` | Schedule multiple meals |
| GET | `/meals` | Retrieve meals |
| GET | `/meals/calendar` | Retrieve calendar data |
| PATCH | `/meals/:id` | Update a meal |
| DELETE | `/meals/:id` | Cancel a meal |

#### Dashboard

| Method | Endpoint | Description |
|---|---|---|
| GET | `/dashboard` | User dashboard |
| GET | `/dashboard/monthly` | Monthly statistics |
| GET | `/dashboard/weekly` | Weekly statistics |

#### Admin

| Method | Endpoint | Description |
|---|---|---|
| GET | `/admin/users` | List users |
| GET | `/admin/users/:id/summary` | View user summary |

## Getting Started

### Prerequisites

- Node.js 18 or later
- PostgreSQL
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/mdadnan2/Tiffin-Management-Service.git
cd Tiffin-Management-Service
```

### 2. Configure the Backend

```bash
cd backend
npm install
```

Create a `.env` file using the repository's environment configuration example and configure the required database and authentication variables.

Run database migrations and seed data:

```bash
npm run migrate
npm run seed
```

Start the backend development server:

```bash
npm run start:dev
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create `.env.local` using the frontend environment configuration example and configure the backend API URL.

Start the frontend:

```bash
npm run dev
```

### 4. Open the Application

- Frontend: http://localhost:3000
- Backend: http://localhost:3001
- Swagger: http://localhost:3001/api/docs

## Available Scripts

### Backend

| Command | Description |
|---|---|
| `npm run start:dev` | Start development server |
| `npm run build` | Build backend |
| `npm run start:prod` | Start production build |
| `npm run migrate` | Run Prisma migrations |
| `npm run seed` | Seed database |
| `npm test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run prisma:studio` | Open Prisma Studio |

### Frontend

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build frontend |
| `npm run start` | Start production server |
| `npm run lint` | Run Next.js lint |

## Security

- JWT-based authentication.
- Password hashing.
- Role-based authorization.
- Protected backend routes.
- Request validation.
- Prisma ORM for database access.

## Deployment

The application is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** Neon PostgreSQL

The repository also includes deployment configuration and Docker Compose setup for development and deployment workflows.

## Author

**Mohammad Adnan**

- GitHub: https://github.com/mdadnan2
- LinkedIn: https://www.linkedin.com/in/mohammadadnan01/
- Portfolio: https://www.mdadnan.site/

---

**Tiffin Management System** — Full-stack meal scheduling, management, and analytics application.
