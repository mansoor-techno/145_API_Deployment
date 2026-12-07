# 145_API_Deployment — Praktikum 10

REST API for comics (komik) with JWT authentication, built with Express, Sequelize and PostgreSQL, deployed to **Vercel** with a **Supabase** database.

- **Vercel link:** https://145-api-deployment.vercel.app
- **API base:** https://145-api-deployment.vercel.app/api
- **GitHub:** https://github.com/mansoor-techno/145_API_Deployment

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

## Vercel dashboard

![Vercel dashboard](screenshots/vercel-dashboard.jpg)

## Postman tests (Vercel URL)

### 1. Register — `POST /api/register`
![Register](screenshots/postman-01-register.jpg)

### 2. Login — `POST /api/login`
![Login](screenshots/postman-02-login.jpg)

### 3. Create komik — `POST /api/komik`
![Create komik](screenshots/postman-03-post-komik.jpg)

### 4. Get all komik — `GET /api/komik`
![Get all komik](screenshots/postman-04-get-all-komik.jpg)

### 5. Get komik by id — `GET /api/komik/1`
![Get komik by id](screenshots/postman-05-get-komik-by-id.jpg)

### 6. Update komik — `PUT /api/komik/1`
![Update komik](screenshots/postman-06-put-komik.jpg)

### 7. Delete komik — `DELETE /api/komik/1`
![Delete komik](screenshots/postman-07-delete-komik.jpg)

## Deployment environment variables (Vercel)

- `POSTGRES_URL` — from the Supabase database (Vercel Storage)
- `JWT_SECRET`
- `JWT_EXPIRES`
- `NODE_ENV=production`

## Run locally

1. `npm install`
2. Copy `.env.example` to `.env` and fill in your database password.
3. Create a PostgreSQL database named `perpustakaan`.
4. `npm start` (server runs at http://localhost:3000)
