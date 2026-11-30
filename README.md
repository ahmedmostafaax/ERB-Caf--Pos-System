# GODZ Café POS

Full-stack restaurant POS and ordering system with real-time kitchen/bar boards, QR table ordering, online ordering, cash sessions, attendance, and reports.

## Features

- Front desk POS for dine-in, takeaway, and delivery
- Customer ordering by QR code per table (/table/:tableNo) and an online ordering page (/order)
- Order tracking for customers through a public link (/track/:token)
- Kitchen and bar production boards
- Real-time updates with Socket.io
- Service calls and staff calls with sound alerts
- Admin: menu, categories, combos, offers, coupons, tables, users, settings
- Cash sessions, attendance, inventory, waste log, and reports
- Customer accounts, favorites, and a busy mode
- Payment gateway modal (Kashier / InstaPay / Wallet). The UI and the pay-gateway endpoints exist, real gateway keys still need to be added
- Arabic and English UI (i18next)
- Redis is optional

## Roles

admin, front (cashier), kitchen, bar

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, TypeScript, Vite, React Router, Tailwind CSS v4, Axios, i18next, Socket.io client |
| Backend | Node.js (ES modules), Express, Socket.io, Joi, JWT, bcryptjs, Multer |
| Database | MongoDB (Mongoose) |
| Cache | Redis via ioredis (optional) |
| Deploy | Docker, docker-compose |

## Project Structure


backend/    Express API (src/modules/*), Mongoose models (database/models), seed.js
frontend/   React + Vite app (src/pages, components, contexts, i18n)
scripts/    EC2 setup script
Dockerfile, docker-compose.yml


## Getting Started

Requirements: Node.js 18+, MongoDB, Redis (optional).

bash
# Backend
cd backend
npm install
# create backend/.env (see Environment below)
npm run dev          # http://localhost:3001

# Frontend (new terminal)
cd frontend
npm install
npm run dev          # http://localhost:5173


Seed demo data (categories, menu, tables, users, coupons) from backend/:

bash
node seed.js


### Demo accounts (created by the seed)

| Role | Username | Password |
|------|----------|----------|
| Admin | ahmed | ahmed123 |
| Cashier | cashier | cashier123 |
| Kitchen | kitchen | kitchen123 |
| Bar | bar | bar123 |

Change these before any real deployment.

## Environment

| Variable | Description |
|----------|-------------|
| PORT | API port (default 3001) |
| MONGO_URI | MongoDB connection string |
| REDIS_URL | Redis URL (optional) |
| JWT_SECRET | Secret for signing tokens |
| JWT_EXPIRES_IN | Token lifetime (for example 7d) |
| FRONTEND_URL | Allowed CORS origin |
| ADMIN_SETUP_KEY | Key used by the admin setup flow |
| FRONTEND_DIST | Path to the built frontend, if served by the API |

## Docker

bash
docker compose up --build


Starts the app on port 3001 with MongoDB 7 and Redis 7. Set JWT_SECRET and FRONTEND_URL in your environment first.

## API

Base path /api: auth, customer, categories, menu, tables, orders, users, settings, offers, coupons, attendance, table-sessions, staff-calls, service-calls, waste, cash, reports, inventory, delivery, combos, favorites.

## Author

Ahmed Mostafa - [GitHub](https://github.com/ahmedmostafaax)
