# Dev Exchange

Dev Exchange is a full-stack developer knowledge and community platform with a retro terminal-inspired interface. It supports accounts, Markdown posts, drafts and publishing, comments, voting, reputation logs, profiles, RSS feeds, dashboard analytics, and login session history.

The project combines a React/Vite frontend with an Express and Prisma/PostgreSQL backend. It can run locally as two services or be deployed to Vercel as a serverless Express API with a Vite frontend.

## Features

- Account registration and login with JWT bearer authentication
- Rich Markdown post editor with live preview, tags, image Markdown support, and draft/published states
- Searchable, paginated public post feed
- Post detail pages with nested comment data, views, likes, and dislikes
- User profiles with biography, specialization, profile image, location, and social links
- Profile reviews and reputation score history
- Personal dashboard with post counts, views, likes, drafts, RSS link, reputation, and recent login sessions
- System statistics and top contributor data
- Per-user RSS feeds
- Retro Windows-style UI built with React, Tailwind CSS, and reusable UI components

## Tech Stack

### Frontend

- React 19
- React Router 7
- Vite 6
- Tailwind CSS 4
- Radix UI and shadcn-style components
- Lucide icons
- React Markdown with GFM and raw HTML support
- Recharts and Motion

### Backend

- Node.js
- Express 5
- TypeScript / `tsx`
- Prisma 7
- PostgreSQL via `pg` and `@prisma/adapter-pg`
- Zod validation
- bcrypt password hashing
- JSON Web Tokens

## Requirements

- Node.js 18 or newer
- npm
- A PostgreSQL database

## Environment Variables

Create a `.env` file in the project root:

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public"
JWT_SECRET="replace-with-a-long-random-secret"
PORT=5000
NODE_ENV=development
```

Create a local frontend environment file, for example `.env.local`:

```dotenv
VITE_API_BASE_URL="http://localhost:5000/api"
```

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string used by Prisma. |
| `JWT_SECRET` | Yes for production | Secret used to sign and verify JWTs. Keep this value private. |
| `PORT` | No | Express port; defaults to `5000`. |
| `NODE_ENV` | No | Use `development` or `production`; affects CORS, cookie security, and Prisma logging. |
| `VITE_API_BASE_URL` | No | API prefix; defaults to `/api`. For split local servers, use `http://localhost:5000/api`. |

When deployed behind Vercel rewrites, `/api` is the recommended `VITE_API_BASE_URL` or it can be omitted entirely.

## Installation

```bash
npm install
npm run prisma:generate
npm run prisma:migrate
```

Prisma migrations are stored in `prisma/migrations`. If this is a new database, `prisma:migrate` creates the database schema interactively.

## Running Locally

Start the backend in one terminal:

```bash
npm run server
```

The API listens on `http://localhost:5000` by default.

Start the frontend in a second terminal:

```bash
npm run dev
```

Open `http://localhost:5173`.

You can also start the backend without nodemon:

```bash
npm start
```

## API Overview

The Express server exposes all application routes beneath `/api`.

| Area | Example endpoints |
| --- | --- |
| Authentication | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout` |
| Posts | `GET /api/posts`, `GET /api/posts/:id`, `POST /api/posts`, `PATCH /api/posts/:id`, `DELETE /api/posts/:id` |
| Voting | `POST /api/posts/:id/vote`, `GET /api/posts/:id/vote-status`, `PATCH /api/posts/:id/view` |
| Comments | `GET /api/posts/:postId/comments`, `POST /api/posts/:postId/comments` |
| Profiles | `GET /api/profile/:id`, `GET /api/profile/info/:id`, `PUT /api/profile/info/:id`, `GET/POST /api/profile/:id/reviews` |
| Dashboard data | `GET /api/sessions/:userId`, `GET /api/reputation/:userId`, `GET /api/posts/user/:id` |
| System | `GET /api/system/stats`, `GET /api/system/contributors` |
| RSS | `GET /api/rss/:userId` |

Protected endpoints expect:

```http
Authorization: Bearer <jwt-token>
```

Tokens are issued on login and stored by the React auth context in browser local storage. The backend login also sets an HttpOnly token cookie.

## Database Schema

Prisma defines the following main entities:

- `User` — account, profile fields, reputation, and relations
- `ProfileInfo` — location and social/profile links
- `Post` — Markdown content, status, tags, views, and image URL
- `Comment` — post comments and nested replies
- `PostVote` — one like/dislike vote per user and post
- `ReputationLog` — reputation changes and reasons
- `Review` — ratings and comments about users
- `Session` — recent login IP, browser, and operating system data
- `SystemStats` — cached system/user/post/storage totals

Useful Prisma commands:

```bash
npm run prisma:generate
npm run prisma:migrate
npm run prisma:studio
```

## Frontend Routes

| Route | Page | Access |
| --- | --- | --- |
| `/` | Public post archive and search | Public |
| `/post/:id` | Post and comments | Public |
| `/new` | Markdown post editor | Private |
| `/edit/:id` | Edit a post | Private route wrapper |
| `/profile/:id` | User profile and posts | Public |
| `/profile/rss/:id` | Per-user RSS view | Public |
| `/dashboard` | User dashboard | Private |
| `/login` | Login | Public-only |
| `/signup` | Registration | Public-only |

## Build

Create a production frontend build:

```bash
npm run build
```

The build runs Prisma generation and emits the Vite application to `dist`.

## Vercel Deployment

The included `vercel.json` rewrites `/api/*` to the Express serverless handler in `api/index.ts` and all other routes to `index.html` for React Router.

In the Vercel project settings:

1. Set `DATABASE_URL` to the production PostgreSQL connection string.
2. Set `JWT_SECRET` to a strong random value.
3. Set `NODE_ENV=production`.
4. Optionally set `VITE_API_BASE_URL=/api` during the build.

The server export in `api/index.ts` makes `server/server.ts` available as the serverless API entry point.

## Project Structure

```text
api/                  Vercel serverless entry point
server/
  server.ts           Express app and local server startup
  routes/             API route definitions
  controllers/        Request handlers and business logic
  middleware/         JWT authentication middleware
  lib/                Prisma/database setup
prisma/
  schema.prisma       Database models and enums
  migrations/         SQL migration history
src/
  main.tsx            Frontend entry point
  app/                Router, app shell, auth context, application pages
  components/         Layout and reusable UI components
  lib/                Frontend API helper
  pages/              Public/profile pages
  styles/             Tailwind and application styles
share-types/          Shared TypeScript types
public/               Static assets
```

## Notes

- `POST /api/posts` and voting/profile update routes use bearer JWT authentication.
- Login supports both a returned token and an HttpOnly cookie, but API middleware currently authenticates the bearer token in the `Authorization` header.
- Set a real `JWT_SECRET` in every environment; the source contains development fallbacks only for local convenience.
- The RSS feed link is available from profile/dashboard areas and is served at `/api/rss/:userId`.

## Acknowledgments

This project includes UI components derived from shadcn/ui and Unsplash imagery. See [ATTRIBUTIONS.md](ATTRIBUTIONS.md) for details.
