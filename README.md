# Thoughts

**A full-stack social platform for sharing short posts ("thoughts") with photos and videos, following people, chatting in real time, and talking to an AI assistant.**

**Live demo:** https://thoughts-social.vercel.app

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/feed.jpg" alt="For You feed with a text post, likes and Ask Lotus button" width="220"><br><sub><b>For You feed</b><br>likes, comments, Ask Lotus</sub></td>
    <td align="center"><img src="docs/screenshots/media-post.jpg" alt="Post with a multi-image carousel" width="220"><br><sub><b>Media posts</b><br>multi-image carousel</sub></td>
    <td align="center"><img src="docs/screenshots/profile.jpg" alt="User profile with thoughts, followers and following counts" width="220"><br><sub><b>Profile</b><br>stats, bio, posts</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/lotus-welcome.jpg" alt="Lotus AI assistant welcome screen" width="220"><br><sub><b>Lotus</b><br>AI assistant</sub></td>
    <td align="center"><img src="docs/screenshots/lotus-chat.jpg" alt="Lotus chat with streaming reply, copy, regenerate and suggestions" width="220"><br><sub><b>Lotus chat</b><br>copy, regenerate, follow-ups</sub></td>
    <td></td>
  </tr>
</table>

---

## Features

**Accounts and security**
- Register and log in with email and password, or sign in with Google (OAuth 2.0)
- Short-lived JWT access tokens (15 minutes) with rotating refresh tokens (7 days) stored in MongoDB
- Silent session restore and automatic token refresh in the frontend
- CSRF protection, HTML and NoSQL-operator sanitising, security headers (helmet), validation (Joi and Zod) and rate limiting

**Social**
- Create, edit and delete thoughts with up to 10 images or videos (Cloudinary), shown in a swipeable carousel
- Likes, comments and one-level replies
- Follow and unfollow with followers and following lists
- Feed with "For you" and "Following" tabs, cursor-based infinite scroll
- Search for users
- Stories that expire after 24 hours
- Notifications for likes, comments and follows (expire after 24 hours)
- User profiles with avatar, bio, website and social links

**Messaging**
- One-to-one real-time chat with Socket.IO
- Typing indicator, online status, delivered and seen states
- Reply to a message, delete for me or for everyone
- Optimistic UI with idempotent sends (a retried message is never duplicated)

**Lotus (AI assistant)**
- Streaming answers over Server-Sent Events, with stop and regenerate
- Three response styles: friendly, professional, creative
- Post actions: explain, suggest a comment, suggest a reply, summarise a discussion (an "Ask Lotus" button sits on every post)
- Copy a reply, regenerate it, or send it to the composer with "Use in Thoughts"; follow-up suggestion chips

---

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query, Zustand (with Immer), Axios, socket.io-client, Vitest |
| Backend | Node.js, Express 5, Mongoose 9, Socket.IO, Passport (Google OAuth), JSON Web Tokens, bcryptjs, Multer, Joi, Zod, node-cron, winston |
| Database | MongoDB Atlas |
| Media | Cloudinary |
| Optional | Redis (shared rate-limit counters) |
| Hosting | Vercel (frontend), Render (backend) |

---

## Architecture

```mermaid
flowchart LR
  B[Browser: React SPA on Vercel] -->|/api rewrite| API[Express API on Render]
  B -->|WebSocket| IO[Socket.IO on Render]
  API --> DB[(MongoDB Atlas)]
  API --> CL[Cloudinary]
  API --> AI[LLM provider for Lotus]
  IO --> DB
  API -.optional.-> R[(Redis)]
```

- The frontend calls `/api/*`. `vercel.json` rewrites those requests to the Render backend, so the browser sees one origin.
- Vercel cannot proxy WebSocket upgrades, so the Socket.IO client connects directly to the backend.
- The backend is layered: **routes, controllers, services, repositories, models**. Controllers handle HTTP, services hold business rules, repositories contain database queries.
- Background jobs (node-cron): a nightly follower-count repair and a story cleanup every 10 minutes.

### Authentication flow

1. `POST /api/auth/login` returns a 15-minute access token and sets an httpOnly refresh cookie.
2. The frontend keeps the access token in memory and sends it as `Authorization: Bearer ...`.
3. On `401`, an Axios interceptor calls `POST /api/auth/refresh` once, queues other failed requests, then replays them with the new token.
4. Every refresh deletes the old refresh token and issues a new one (rotation).

### Data model

`User`, `Thought`, `Like`, `Comment`, `Follow`, `RefreshToken`, `Conversation`, `Message`, `Notification`, `Story`, `LotusConversation`, `LotusMessage`

Likes, comments and follows are separate collections with compound unique indexes instead of arrays inside documents. Counters use atomic `$inc`. Following runs inside a MongoDB transaction with retry.

---

## Project structure

```
Thoughts/
├── Backend/
│   ├── src/
│   │   ├── server.js            # HTTP server, Socket.IO, cron jobs
│   │   ├── app.js               # middleware order, routes, error handler
│   │   ├── config/              # db, cloudinary, passport
│   │   ├── routes/              # auth, users, thoughts, likes, comments,
│   │   │                        # conversations, messages, notifications, stories, lotus
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── models/
│   │   ├── middleware/          # auth, csrf, sanitize, validate, upload, rate limiter
│   │   ├── sockets/             # socket manager and message handlers
│   │   ├── jobs/                # follow-count sync, story cleanup
│   │   └── utils/
│   └── testing/                 # node:test files and manual scripts
└── Frontend/thoughts-frontend/
    └── src/
        ├── pages/               # Feed, Explore, Profile, Chat, Lotus, Activity, ...
        ├── components/          # ThoughtCard, chat, stories, lotus, ui (shadcn)
        ├── hooks/               # useAuth, useChatSocket, useActivityBadge, ...
        ├── lib/api.ts           # Axios instance, interceptors, CSRF and token logic
        ├── services/            # socket and chat API clients
        └── store/               # Zustand chat store
```

---

## Getting started

### Prerequisites

- Node.js 24.12.0 (see `engines` in `Backend/package.json`)
- A MongoDB database. Transactions need a replica set, so MongoDB Atlas (free tier) is the easiest option.
- A Cloudinary account
- Google OAuth credentials (only needed for Google login)
- A Gemini API key from Google AI Studio (only needed for Lotus)

### 1. Backend

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/<db>
JWT_SECRET=use-a-long-random-string
FRONTEND_URL=http://localhost:8080

CLOUD_NAME=your-cloud-name
CLOUD_API_KEY=your-cloudinary-key
CLOUD_API_SECRET=your-cloudinary-secret

GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback

GEMINI_API_KEY=your-google-ai-studio-key

# Optional
# OAUTH_SUCCESS_REDIRECT=http://localhost:8080
# LOTUS_MODEL=gemini-3.5-flash-lite
# LOTUS_API_URL=...        LOTUS_API_KEY=...
# REDIS_URL=redis://localhost:6379
```

Run it:

```bash
npm run dev
```

### 2. Frontend

```bash
cd Frontend/thoughts-frontend
npm install
```

Create `Frontend/thoughts-frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

```bash
npm run dev
```

Open http://localhost:8080.

> Never commit `.env` files. Provider keys belong only in backend environment variables, never in `VITE_` variables.

### Scripts

| Where | Command | Purpose |
| --- | --- | --- |
| Backend | `npm run dev` | Start with nodemon |
| Backend | `npm start` | Start in production mode |
| Backend | `npm run test:message` | Run message idempotency and unread-count tests |
| Frontend | `npm run dev` | Vite dev server on port 8080 |
| Frontend | `npm run build` | Production build |
| Frontend | `npm test` | Run Vitest tests |
| Frontend | `npm run lint` | ESLint |

---

## API overview

All routes are under `/api`. Write requests need a CSRF token (`GET /api/csrf-token`, sent as the `CSRF-Token` header) except login, register, logout and refresh.

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`; `GET /auth/google`, `/auth/google/callback` |
| Users | `GET` and `PATCH /users/me`; `GET /users/search?q=`; `GET /users/username/:username` (+ `/thoughts`, `/followers`, `/following`); `POST /users/:id/follow`, `/unfollow` |
| Thoughts | `POST` and `GET /thoughts` (query: `feed` = for-you or following, `cursor`, `limit`); `GET`, `PUT`, `DELETE /thoughts/:id`; `GET` and `POST /thoughts/:id/comments` |
| Likes and comments | `POST /likes/toggle/:thoughtId`; `PUT` and `DELETE /comments/:id` |
| Chat | `GET /conversations`; `POST /conversations/create`; `GET` and `POST /messages/:conversationId`; `DELETE /messages/:conversationId/:messageId` |
| Notifications | `GET /notifications`, `/notifications/unread-count`; `PATCH /notifications/read-all` |
| Stories | `GET` and `POST /stories`; `POST /stories/:id/view`; `DELETE /stories/:id` |
| Lotus | `/lotus/conversations` (CRUD), `POST /lotus/conversations/:id/messages` (SSE), `/regenerate`, `/lotus/preferences` |

**Socket.IO events:** `send_message`, `typing`, `mark_as_seen`, `join_conversation`, `leave_conversation`, `get_presence` (client to server); `receive_message`, `message_delivered`, `message_seen`, `typing_indicator`, `user_online`, `user_offline`, `message_deleted`, `message_deleted_for_me` (server to client).

---

## Lotus AI setup

Lotus uses Gemini's OpenAI-compatible chat endpoint by default. Set `GEMINI_API_KEY` in the backend environment. The default model is `gemini-3.5-flash-lite`; `LOTUS_MODEL`, `LOTUS_API_URL` and `LOTUS_API_KEY` can override the model and endpoint. These settings are backend-only.

- Conversations and messages are stored in `LotusConversation` and `LotusMessage`; the selected style is stored in `User.lotusMode`.
- Generation is limited to 10 requests per signed-in user per minute; messages are limited to 2,000 characters.
- Per-post actions fetch the post on the backend and respect private-profile access; summaries include at most 30 comments.
- The provider call has a 30-second timeout and retries when the provider reports it is busy. Closing the browser tab cancels the upstream request and saves the partial answer.
- Groq fallback, image understanding, voice and web search are not enabled.

---

## Deployment

- **Frontend (Vercel):** `vercel.json` rewrites `/api/*` to the Render backend and all other routes to `index.html`.
- **Backend (Render):** set the environment variables listed above. `npm start` runs with `NODE_ENV=production`.
- **Database:** MongoDB Atlas. If automatic index creation is disabled in production, create the model indexes before serving traffic.

---

## Testing

- Frontend: Vitest and Testing Library (components, chat store, chat API, helpers)
- Backend: `node:test` for message idempotency and unread counts, plus manual scripts in `Backend/testing/`

---

## Known limitations and roadmap

- Runs as a single backend instance: online presence and Socket.IO state are in memory. Next step: Socket.IO Redis adapter.
- "For you" feed is newest-first without ranking; a timeline built ahead of time would scale better.
- Chat is one-to-one only (no group chats).
- User search only (no post search or hashtags); search uses a regular expression.
- Private accounts are only enforced for stories and Lotus so far.
- No email verification or password reset yet.
- Planned: direct signed uploads to Cloudinary, refresh-token reuse detection, real-time notifications over sockets, more automated tests.

---

## What I learned

- Designing authentication across two domains: access token in memory, httpOnly refresh cookie, CSRF tokens and a refresh queue in one Axios interceptor
- Keeping data correct under concurrency with unique indexes, atomic updates and transactions
- Building reliable real-time features: acknowledgements, idempotency keys and optimistic UI
- Streaming responses with Server-Sent Events and cancelling work when the client disconnects
- Debugging real production problems (CORS, cookies on mobile browsers, environment variables)

---

## Author

**Kamal Dhakad** - Aspiring Software Engineer | Full-Stack Developer

- GitHub: https://github.com/kamaldkd
- LinkedIn: https://linkedin.com/in/kamaldhakad

If you like this project, please give it a star.
