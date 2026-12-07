# 145_JWT

REST API for comics (komik) with JWT authentication, built with Express, Sequelize and PostgreSQL.

## Setup

1. `npm install`
2. Copy `.env.example` to `.env` and fill in your database password.
3. Create a PostgreSQL database named `perpustakaan`.
4. `npm start` (server runs at http://localhost:3000)

## Endpoints

| Method | Path | Auth |
|--------|------|------|
| POST | /api/register | - |
| POST | /api/login | - |
| GET | /api/komik | - |
| GET | /api/komik/:id | - |
| POST | /api/komik | Bearer token |
| PUT | /api/komik/:id | Bearer token |
| DELETE | /api/komik/:id | Bearer token |
