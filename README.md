# PakTech Connect — Full-Stack MEAN Application

Centralized platform where university students across Pakistan can discover **hackathons, tech workshops, webinars, conferences, developer meetups, and coding competitions** in one place.

## Tech Stack

- **Frontend**: Angular 21 (Standalone Components, Signals, Router, SCSS, Lucide Icons)
- **Backend**: Node.js, Express.js, TypeScript, Zod validation, JWT + Firebase Admin SDK
- **Database**: MongoDB with Mongoose ODM (`User`, `Event`, `SavedEvent`, `Notification`, `NewsletterSubscriber`)
- **Google Ecosystem**: Firebase Authentication, Firebase Cloud Messaging (FCM), Google Gemini API (`@google/genai`), Google Cloud Run & Cloud Scheduler ready

## Project Structure

- `backend/` — Express + TypeScript REST API, Mongoose models, Zod validators, Firebase Admin verification, FCM push service, Gemini discovery pipeline, and `Dockerfile` for Cloud Run.
- `frontend/` — Angular standalone application matching the PakTech Connect dashboard design, with all 9 pages (`Dashboard`, `Explore Events`, `Event Details`, `Calendar`, `Saved Events`, `Notifications`, `User Profile`, `Settings`, `Login / Register`).

## Quick Start (Local Development)

### 1. Start MongoDB
Ensure MongoDB is running locally on `mongodb://127.0.0.1:27017` (or set `MONGODB_URI` in `backend/.env`).

### 2. Backend API
```bash
cd backend
cp .env.example .env
npm install
npm run dev
```
The API starts on `http://localhost:8080` and automatically seeds sample showcase events if the database is empty.

### 3. Angular Frontend
```bash
cd frontend
npm install
npm start
```
Open `http://localhost:4200`.

## Firebase & Gemini Configuration

- **Backend (`backend/.env`)**:
  - `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`: Enables Firebase ID token verification and FCM push notifications.
  - `GEMINI_API_KEY`: Enables `POST /api/discovery/run` to discover upcoming events via Gemini.
  - `DISCOVERY_CRON_SECRET`: Shared secret header (`x-discovery-secret`) for Google Cloud Scheduler jobs in production.
- **Frontend (`frontend/src/environments/environment.ts` & `environment.development.ts`)**:
  - Add your public Firebase Web App config (`apiKey`, `authDomain`, `projectId`, `messagingSenderId`, `appId`, `vapidKey`) to enable Google Sign-In and browser push notifications.
# paktech-connect
