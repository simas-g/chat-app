# Chat App

A ChatGPT-style chat interface with a React front end and an Express + PostgreSQL back end. Conversations and messages are stored in the database, so chat history survives page reloads.

The assistant's replies are placeholder responses chosen at random. The project focuses on the full-stack chat flow (UI, REST API and persistence), and a language model can be plugged in where the reply is generated (`server/lib/answers.js`).

## Features

- Start a new chat; its title is taken from the first message.
- Sidebar with all chats, newest first, and search.
- Open any previous chat and continue the conversation.
- Input validation and clear error responses from the API (400 for bad input, 404 for unknown chats).

## Tech stack

| Part | Tools |
|---|---|
| Client | React 19, Vite, Tailwind CSS 4, Radix UI, Lucide icons |
| Server | Node.js, Express 5, node-postgres (`pg`) |
| Database | PostgreSQL (tables are created on startup) |

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/api/chats` | List all chats |
| GET | `/api/chats/:id` | Get one chat with its messages |
| POST | `/api/chats` | Create a chat from a first message `{ "message": "..." }` |
| POST | `/api/chats/:id/messages` | Add a message to a chat and get the reply |

Database schema: `chats (id, name, created_at)` and `messages (id, chat_id, role, content, created_at)`, with messages deleted together with their chat.

## Running locally

**Server**

```bash
cd server
npm install
npm start
```

with a `server/.env` file:

```
PORT=3000
DATABASE_URL=postgres://user:password@host:5432/dbname
```

The server connects with SSL, so use a hosted PostgreSQL database (for example Neon or Supabase) or adjust the SSL setting in `server/lib/db.js` for a local one.

**Client**

```bash
cd client
npm install
npm run dev
```

with a `client/.env` file:

```
VITE_API_URL=http://localhost:3000
```
