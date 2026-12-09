<div align="center">
  <img src="./assets/placehub-banner.svg" alt="PlaceHub — campus placement management" width="100%" />

  <p><strong>A campus placement portal for students, placement officers, and management teams.</strong></p>

  <img src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 20 or newer" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB and Mongoose" />
</div>

---

## About PlaceHub

PlaceHub brings the college placement cycle into one web application. Students can maintain placement profiles, browse opportunities, apply, and follow application updates. Placement and management teams can manage listings, candidates, announcements, and reporting.

## Features

- **Student portal:** profile and resume management, job applications, internships, notices, and application tracking.
- **Placement team tools:** company and job management, candidate review, interview updates, and communications.
- **Management tools:** placement administration, user management, and reporting.
- **Super admin tools:** manage placement and management accounts.
- **Supporting services:** email OTP, Cloudinary uploads, and role-based access.

## Technology

| Area | Stack |
| --- | --- |
| Frontend | React, Vite, Bootstrap, Tailwind CSS |
| API | Node.js, Express |
| Data | MongoDB, Mongoose |
| Files | Cloudinary |
| Email | Brevo transactional API |

## Run locally

### Prerequisites

- Node.js 20.19 or newer and npm
- A MongoDB connection string
- Cloudinary credentials for file uploads
- Brevo API credentials and a verified sender for email features

### 1. Get the source and configure the API

```bash
git clone https://github.com/ankush-sharma588/Campus.git
cd Campus
cp backend/.env.example backend/.env
```

Edit `backend/.env` with your MongoDB, Cloudinary, and email settings. Set a unique `JWT_SECRET` and `OTP_SECRET`; set `BOOTSTRAP_ADMIN_PASSWORD` only in your local environment for the first administrator setup. Never commit real credentials.

### 2. Configure the frontend

Copy the checked-in frontend environment template:

```bash
cp frontend/.env.example frontend/.env
```

The template points to `http://localhost:4518`; use the API origin without an `/api` suffix.

### 3. Install dependencies and start both apps

In separate terminals:

```bash
cd backend
npm ci
npm run dev
```

```bash
cd frontend
npm ci
npm run dev
```

The API listens on port `4518`; Vite prints the frontend URL when it starts. The checked-in lockfiles keep local installs reproducible.

## Deployment

The root [Render Blueprint](./render.yaml) defines the API and static frontend services. Configure the values marked `sync: false` in the Render dashboard. After the services are created, set:

- `VITE_BACKEND_URL` on the frontend to the API's public origin.
- `CLIENT_URL` on the API to the exact deployed frontend origin.
- `FRONTEND_URL` to the public frontend origin used in email links.

The backend also has a Vercel function configuration in [backend/vercel.json](./backend/vercel.json). For a complete deployment, uploads, and service configuration, use the Render Blueprint as the starting point.

## Docker

The [Docker Compose file](./docker-compose.yaml) runs MongoDB, the API, and the frontend. Copy both environment templates, then set a long, URL-safe local MongoDB password in the root `.env` file:

```bash
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
# Edit .env and backend/.env before starting the containers.
docker compose up --build
```

Compose passes `/api` to the frontend build and Nginx proxies those requests to the API container. The MongoDB credentials in the root `.env` file are local development credentials only. Review storage, networking, and secrets before using any container setup outside your own machine.

## Project documentation

- [Email notification setup](./EMAIL_NOTIFICATIONS.md)
- [OTP and authentication security](./OTP_SECURITY.md)
- [Kubernetes deployment notes](./kubernetes/README.md)

> The Kubernetes manifests are an experimental draft. Use the Render Blueprint for the documented deployment path.

## Security

Keep `.env` files, database credentials, API keys, and signing secrets out of Git. Use unique secrets for JWT and OTP signing, and store production credentials in the hosting provider's secret manager.
