# FitForge: SweatSquad Showdown

A full-stack group fitness challenge app based on the supplied hackathon brief.

## Features
- Workout logger for Running, Cycling, Push-ups and Gym
- MET-based points engine: `duration × MET × intensity multiplier`
- Squad creation and invite-code joining (4–6 members)
- Daily, weekly and monthly squad/member leaderboard
- Automatic badges and personal trophy case
- Seven-day progress charts
- Activity feed with high-five reactions
- Weekly squad boss battle
- Demo data for five squads and twenty members
- Daily logging sanity limit (maximum 180 minutes)

## Requirements
- Node.js 18+
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the Vite URL shown in the terminal (normally http://localhost:5173).
The API runs at http://localhost:4000.

## Demo login
Choose any user from the profile selector. Demo users:
- Alex Morgan
- Sam Rivera
- Jordan Lee
- Taylor Kim
- Casey Patel

The app starts with five sample squads and seeded workout history.

## Production build
```bash
npm run build
npm start
```
The Express server serves the built frontend when `client/dist` exists.

## API overview
- `GET /api/state` – complete demo state
- `POST /api/workouts` – log a workout
- `POST /api/squads` – create a squad
- `POST /api/squads/join` – join using invite code
- `POST /api/feed/:id/highfive` – react to feed item
- `GET /api/leaderboard?period=weekly` – leaderboard

## Notes
The project uses a lightweight JSON file store in `server/data/db.json` so it can run without a database service. MET values and intensity multipliers are demo defaults and can be adjusted in `server/src/points.ts`. This is a hackathon starter, not a medical or wearable-device validation system.
