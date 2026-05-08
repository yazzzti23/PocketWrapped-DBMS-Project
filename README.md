# Pocket Wrapped

A personal activity tracker that gives you a Spotify Wrapped-style year-in-review for the things you actually care about — books you've read, movies you've watched, and places you've traveled. Log your activities throughout the year, then hit the Year Recap to see it all come together in a slide-by-slide summary.

This started as a DBMS course project — the database design, stored procedures, and triggers are all ours. We just didn't want to stop at SQL scripts and a report, so we threw a full frontend and backend on top to make it something you could actually use and show off. AI helped with that part.

---

## What it does

- **Log activities** — mark books as completed, movies as watched, and destinations as visited, with optional ratings and durations
- **Dashboard** — see your stats at a glance: total events, hours spent, activity distribution by type, sub-genre breakdowns, and a monthly activity timeline
- **Insights** — drill into your patterns across books, movies, and travel for any given year
- **Year Recap** — a swipeable, slide-based summary of your year (think Spotify Wrapped but for your life)
- **Recommendations** — personalized suggestions for books, movies, and destinations based on your logged preferences, powered by MySQL stored procedures

---

## Tech Stack

**Frontend**
- React 19 + Vite
- React Router v7
- Tailwind CSS v4
- Recharts (for dashboard charts)
- Axios

**Backend**
- Node.js + Express 5
- MySQL 8 (with stored procedures for recommendations and insights)
- JWT authentication
- bcrypt for password hashing
- Zod for validation

**Infrastructure**
- Docker + Docker Compose (spins up the MySQL database)

---

## Project Structure

```
Pocket_Wrapped/
│
├── docker-compose.yml           # MySQL database container
│
├── database/
│   ├── 01_schema.sql            # Tables, triggers, stored procedures
│   ├── 02_seed.sql              # Initial data
│   └── 03_patch.sql             # DB patches
│
├── backend/
│   ├── server.js                # Express app entry point
│   ├── config/db.js             # MySQL connection pool
│   ├── middleware/auth.js       # JWT auth middleware
│   ├── routes/
│   │   ├── auth.js              # Register / Login
│   │   ├── events.js            # Log events, stats, distribution
│   │   ├── content.js           # Books, movies, destinations catalog
│   │   ├── insights.js          # Yearly insights (calls stored procedure)
│   │   └── recommendations.js   # Personalized recommendations
│   └── generate_dummy_data.js   # Seed script for testing
│
└── frontend/
    ├── src/
    │   ├── App.jsx              # Routes + protected route wrapper
    │   ├── context/AuthContext.jsx   # Auth state + axios instance
    │   ├── components/NeoNav.jsx     # Navigation bar
    │   └── pages/
    │       ├── LoginPage.jsx
    │       ├── RegisterPage.jsx
    │       ├── DashboardPage.jsx        # Stats + charts
    │       ├── AddEventPage.jsx         # Log a new activity
    │       ├── InsightsPage.jsx         # Year insights
    │       ├── YearRecapPage.jsx        # Wrapped-style slideshow
    │       └── RecommendationsPage.jsx
    └── public/
```

---

## Getting Started

### Prerequisites
- Node.js
- Docker (for the database)

### 1. Start the database

```bash
docker-compose up -d
```

This starts a MySQL 8 container on port 3306 and auto-runs all the SQL files in `/database` to set up the schema, triggers, and stored procedures.

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=root
DB_NAME=content_analytics
JWT_SECRET=your_secret_here
PORT=5000
```

Start the server:

```bash
node server.js
```

### 3. Set up the frontend

```bash
cd frontend
npm install
npm run dev
```

The app will be at `http://localhost:5173`.

---

## API Overview

All routes except `/auth/register` and `/auth/login` require a JWT Bearer token.

| Method | Endpoint | What it does |
|--------|----------|-------------|
| POST | `/auth/register` | Create account |
| POST | `/auth/login` | Login, returns JWT |
| GET | `/events/stats` | Dashboard stat cards |
| GET | `/events/distribution` | Activity breakdown by type |
| GET | `/events/performance` | Activity over time |
| GET | `/events/subdistribution/:type` | Sub-genre breakdown |
| POST | `/events` | Log a new activity |
| PATCH | `/events/:id/rating` | Update rating |
| GET | `/insights/:year` | Full yearly insights |
| GET | `/recommendations/books` | Book recommendations |
| GET | `/recommendations/movies` | Movie recommendations |
| GET | `/recommendations/travel` | Travel recommendations |

---

## A note on how we built this

The database side — schema design, stored procedures, triggers, all of it — was done by us as part of a DBMS course project. The frontend and backend were built on top of that to turn it into an actual usable app, and that's where AI came into the picture. We used it to move faster on the parts that weren't the core of the assignment.