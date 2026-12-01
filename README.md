# Online Poll API
 
A REST API for creating polls and collecting votes, with real-time vote updates over WebSockets. Poll owners sign in to manage their polls; anyone with a poll's option IDs can vote without an account.
 
Built with Express 5, TypeScript, Prisma and PostgreSQL.
 
## Features
 
- **Auth with JWT**: sign in with a username and password, or use the one-click demo account. The token is set as an `httpOnly` cookie and also returned in the response body; both cookie and `Authorization: Bearer <token>` are accepted.
- **Poll management**: create, list, view, edit and delete your own polls. Only the owner can access or change a poll.
- **Public voting**: anyone can vote on a poll without signing in, choosing one or more options.
- **Live results**: new votes are pushed to connected clients with Socket.IO.
- **Request validation**: poll payloads are validated with Zod.
- **Demo limits**: the demo account is capped to keep the public demo tidy (see [Demo account](#demo-account)).
## Tech stack
 
| Area | Tools |
| --- | --- |
| Runtime / framework | Node.js, Express 5, TypeScript (ES modules) |
| Database | PostgreSQL via Prisma ORM |
| Auth | `jsonwebtoken`, `bcryptjs`, `cookie-parser` |
| Validation | Zod |
| Real-time | Socket.IO |
| IDs | `nanoid` (10-character lowercase IDs) |
 
## Getting started
 
### Prerequisites
 
- Node.js 18 or newer
- A running PostgreSQL database
### Installation
 
```bash
git clone https://github.com/anes-webdev/online-poll-api-express.git
cd online-poll-api-express
npm install        # also runs `prisma generate`
cp .env.example .env
```
 
Edit `.env` with your own values (see [Environment variables](#environment-variables)), then apply the database migrations:
 
```bash
npx prisma migrate deploy
```
 
### Run in development
 
```bash
npm run dev
```
 
The server starts on **http://localhost:5001** and restarts on file changes.
 
### Build and run for production
 
```bash
npm run build      # compiles TypeScript to dist/
npm start          # runs dist/server.js
```
 
## Environment variables
 
| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string, e.g. `postgresql://user:password@localhost:5432/db_name` |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWTs |
| `CLIENT_URL` | Yes | Frontend origin allowed by CORS and Socket.IO, e.g. `http://localhost:5173` |
| `NODE_ENV` | No | Set to `production` to mark the auth cookie `secure` and reduce Prisma logging. In `development`, Prisma logs queries. |
| `JWT_EXPIRES_IN` | No | Token lifetime, e.g. `7d` (default: `7d`) |
 
The port is currently fixed at `5001`.
 
## Scripts
 
| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server with `tsx watch` |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run the compiled server |
| `npm run seed:users` | Run `prisma/seed.ts` |
 
## Users
 
There is no signup endpoint. Create users directly in the `User` table. Each user has a `username` (unique), a `password`, and a `role` of `user`, `admin` or `demo` (default: `demo`).
 
To use the demo sign-in endpoint, create a user whose username is `demo`.
 
## API reference
 
Authenticated routes need either the `JWT` cookie or an `Authorization: Bearer <token>` header.
 
### Auth
 
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/signin` | No | Body: `{ "username", "password" }`. Returns the token and sets the `JWT` cookie. |
| `POST` | `/auth/demo-signin` | No | Signs in as the `demo` user. No body needed. |
| `POST` | `/auth/logout` | No | Clears the `JWT` cookie. |
 
### Polls
 
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/polls` | Yes | List your polls, each with a `participantsCount`. |
| `POST` | `/polls` | Yes | Create a poll. |
| `GET` | `/polls/:id` | Owner | Get a poll with its options. |
| `PUT` | `/polls/:id` | Owner | Update a poll's `title` and `description`. |
| `DELETE` | `/polls/:id` | Owner | Delete a poll and its options, participants and votes. |
| `GET` | `/polls/:id/votes` | No | Get a poll's results: each option with its voters, and each participant with their choices. |
 
**Create poll body**
 
```json
{
  "title": "Favourite language?",
  "description": "Pick the one you enjoy most",
  "options": [{ "name": "TypeScript" }, { "name": "Python" }]
}
```
 
Validation rules: `title` is 3–40 characters, `description` is 3–255 characters, and at least two `options` are required when creating. Validation failures return `400` with a `message`.
 
### Votes
 
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/polls/votes` | No | Register a vote. |
 
**Body**
 
```json
{
  "participantName": "Sam",
  "optionIds": ["abcdefghij", "klmnopqrst"]
}
```
 
All `optionIds` must belong to the same poll. Each vote creates a new participant and broadcasts a `new-vote` event to that poll's room.
 
## Real-time events (Socket.IO)
 
Connect a Socket.IO client to the same host and port as the API.
 
| Direction | Event | Payload | Description |
| --- | --- | --- | --- |
| Client → server | `join-poll` | `pollId` | Subscribe to a poll's updates |
| Client → server | `leave-poll` | `pollId` | Unsubscribe |
| Server → client | `new-vote` | `{ id, name, choices: [{ id, name }] }` | A participant just voted |
 
```js
import { io } from "socket.io-client";
 
const socket = io("http://localhost:5001", { withCredentials: true });
socket.emit("join-poll", pollId);
socket.on("new-vote", (vote) => console.log(vote));
```
 
## Demo account
 
Users with the `demo` role are limited to:
 
- **10 polls** per user
- **30 participants** (votes) per poll
Exceeding either limit returns `403`. The limits are defined in `src/constants/limits.ts`.
 
## Data model
 
- **User**: `id`, `username`, `password`, `role`
- **Poll**: `id`, `title`, `description`, `createdAt`, `lastModifiedAt`, `createdBy` (user)
- **Option**: `id`, `name`, belongs to a poll
- **Participant**: `id`, `name`, `createdAt`, belongs to a poll
- **Vote**: links a participant to an option; unique per option and participant
Deleting a user deletes their polls, and deleting a poll deletes its options, participants and votes. The full schema is in `prisma/schema.prisma`.
 
## Project structure
 
```
prisma/
  schema.prisma        Database schema
  migrations/          SQL migrations
  seed.ts              Seed script
src/
  server.ts            App entry point, middleware, graceful shutdown
  config/              Prisma client (db.ts) and Socket.IO setup (socket.ts)
  constants/           Demo-account limits
  controllers/         Auth, poll and vote handlers
  routes/              Route definitions
  middleware/          Auth, poll ownership and request validation
  validators/          Zod schemas
  mappers/             Response formatting for poll results
  types/               Shared TypeScript types
  utils/               ID and token helpers
```
 
