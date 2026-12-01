# GODZ Cafe POS

Full-stack restaurant and cafe POS with QR table ordering, online ordering, live kitchen and bar boards, cash sessions, attendance and reports. Arabic and English.

*Live demo:* https://cafe-pos-whtg.onrender.com

> The demo runs on a free Render instance and sleeps when idle. The first request after a quiet period can take around 20 seconds. After that it is fast.

## Features

- Front-desk POS for dine-in, takeaway and delivery
- Customers order from a QR code per table (/table/:tableNo) or from an online ordering page (/order)
- Public order tracking link (/track/:token)
- Kitchen and bar production boards with real-time updates (Socket.IO)
- Service calls and staff calls with sound alerts
- Admin: menu, categories, combos, offers, coupons, tables, users, settings
- Cash sessions, attendance, inventory, waste log and reports
- Customer accounts, favorites and a busy mode
- Payment gateway modal (Kashier / InstaPay / Wallet). The UI and the pay-gateway endpoints exist, but real gateway keys are not wired in yet
- Arabic and English UI (i18next)
- Redis support is optional

## Roles

admin, front (cashier), kitchen, bar

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, TypeScript, Vite, React Router, Tailwind CSS v4, Axios, i18next, Socket.IO client |
| Backend | Node.js (ES modules), Express, Socket.IO, Joi, JWT, bcryptjs, Multer, express-rate-limit |
| Database | MongoDB (Mongoose) |
| Cache | Redis via ioredis (optional) |
| Deploy | Docker, docker-compose |

## Project Structure


backend/    Express API (src/modules/*), Mongoose models (database/), seed.js
frontend/   React + Vite app (pages, components, contexts, i18n)
scripts/    Server setup script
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


Load demo data (categories, menu, tables, users, coupons) from backend/:

bash
node seed.js


The seed prints the demo logins in the terminal. Change them before any real use.

## Environment

| Variable | Description |
|----------|-------------|
| PORT | API port (default 3001) |
| MONGO_URI | MongoDB connection string |
| REDIS_URL | Redis URL (optional) |
| JWT_SECRET | Secret for signing tokens |
| JWT_EXPIRES_IN | Token lifetime, for example 7d |
| FRONTEND_URL | Allowed CORS origin |
| ADMIN_SETUP_KEY | Key used by the admin setup flow |
| FRONTEND_DIST | Path to the built frontend, if the API serves it |

## Docker

bash
docker compose up --build


Starts the app on port 3001 with MongoDB 7 and Redis 7. Set JWT_SECRET and FRONTEND_URL in your environment first.

## API

Base path /api: auth, customer, categories, menu, tables, orders, users, settings, offers, coupons, attendance, table-sessions, staff-calls, service-calls, waste, cash, reports, inventory, delivery, combos, favorites. A health check is at /health.

## Author

Ahmed Mostafa - [GitHub](https://github.com/ahmedmostafaax)
