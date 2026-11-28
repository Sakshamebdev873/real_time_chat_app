# Real-Time Chat App

A full-stack chat app with one-to-one and group messaging, online presence and read receipts, built on Socket.IO with Redis pub/sub so message delivery can scale across server instances.

## Features

- **Direct messages**: send, edit and soft-delete messages
- **Group chats**: create groups, add or remove members, leave, delete, and promote members (`ADMIN` / `MEMBER` roles)
- **Live delivery** over Socket.IO (`chat-message`, `newGroupMessage` events)
- **Presence**: `userOnline` / `userOffline` broadcasts
- **Read receipts** (`MessageRead` model)
- **Redis pub/sub**: messages go through a Redis channel before being sent to sockets, so multiple API instances stay in sync
- **Auth**: register, login, logout, with access and refresh tokens (JWT)
- **Frontend**: landing page, chat window, conversation list, groups, and settings (profile, appearance, notifications)

## Tech stack

| Layer | Tech |
|---|---|
| Backend | Node.js, Express 5, TypeScript, Socket.IO, Redis |
| Database | PostgreSQL + Prisma |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS v4, Framer Motion |

## API

| Method | Route | Description |
|---|---|---|
| POST | `/api/v1/register` · `/login` · `/logout` · `/refresh` | Auth |
| GET / POST | `/api/v1/chat/show/:userId` · `/chat/create/:userId` | Read / send DMs |
| PATCH / DELETE | `/api/v1/chat/edit/:messageId` · `/chat/delete/:messageId` | Edit / delete a message |
| POST | `/api/v1/chat/group/create` | Create a group |
| POST / DELETE | `/api/v1/chat/group/add/:groupId` · `/group/remove/:groupId/:userId` | Manage members |
| PATCH | `/api/v1/chat/group/change/:groupId/:userId` | Change a member's role |
| POST / GET | `/api/v1/chat/group/send/:groupId` · `/group/show/:groupId` | Group messages |

## Getting started

Requires PostgreSQL and Redis running locally.

```bash
npm install
npx prisma migrate dev
npx tsc && npm run dev        # API

cd client && npm install && npm run dev   # frontend
```

`.env`:

```env
DATABASE_URL=postgresql://...
JWT_SECRET=your_secret
PORT=5000
```
