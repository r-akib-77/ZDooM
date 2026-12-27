<div align="center">

# 🎯 ZDooM

### Real-time chat & video calling, built for language exchange

[![Live Demo](https://img.shields.io/badge/Live_Demo-zdoom.onrender.com-22c55e?style=for-the-badge&logo=render&logoColor=white)](https://zdoom.onrender.com)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Stream](https://img.shields.io/badge/Stream_Chat_%26_Video-00C8FF?style=for-the-badge&logo=stream&logoColor=white)](https://getstream.io/)

A full-stack chat and video calling application. Find people learning your native language, send friend requests, chat in real time, and jump into a one-on-one video call — all in a clean, responsive interface with 30+ themes.

</div>

![ZDooM hero](frontend/src/asset/hero.png)

---

## 📖 Overview

**ZDooM** is a modern MERN-stack communication app built around **language exchange**. Each user completes a short onboarding form (bio, location, native language, learning language), then discovers and connects with other users.

| Area | What you get |
| --- | --- |
| 🔐 **Auth** | Email + password signup/login, bcrypt-hashed passwords, 7-day JWT in an `httpOnly` cookie |
| 🧑‍🤝‍🧑 **Friends** | Recommended users (same-language matching data), send / accept friend requests, friends list |
| 💬 **Real-time chat** | Stream Chat powered 1-to-1 messaging with read receipts and image attachments |
| 📹 **Video calls** | Stream Video powered one-on-one calls from any chat |
| 🔔 **Notifications** | Incoming and outgoing friend-request views |
| 🎨 **Theming** | 30+ DaisyUI themes with light/dark toggle, persisted in Zustand |
| 📱 **Responsive** | Mobile-first layout with collapsible navigation |

---

## 🧭 Architecture

```mermaid
flowchart LR
    Client["Browser · React 19 + Vite"]

    subgraph FE["Frontend"]
        UI["Pages: Home · Chat · Call · Friends · Onboarding"]
        Query["TanStack Query + Zustand"]
        Axios["axios (withCredentials)"]
    end

    subgraph BE["Express API"]
        AuthR["/api/auth"]
        UserR["/api/users"]
        ChatR["/api/chat"]
        MW["protectRoute — JWT cookie verify"]
        Ctrl["Controllers"]
    end

    subgraph Data["Storage"]
        Mongo[("MongoDB<br/>users · friendrequests")]
    end

    subgraph Stream["Stream Cloud"]
        SChat["Stream Chat"]
        SVideo["Stream Video"]
    end

    UI --> Query --> Axios --> AuthR & UserR & ChatR
    AuthR --> MW
    UserR --> MW
    ChatR --> MW
    MW --> Ctrl --> Mongo
    Ctrl --> SChat
    Client <--> SChat
    Client <--> SVideo
```

---

## 🔄 Flows

### Signup, onboarding & auth

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as React App
    participant API as Express API
    participant DB as MongoDB
    participant ST as Stream

    U->>FE: Submit signup (email, password, fullName)
    FE->>API: POST /api/auth/signup
    API->>DB: check unique email · create user (bcrypt hash)
    API->>ST: upsertStreamUser (id, name, avatar)
    API-->>FE: 201 + Set-Cookie jwt (httpOnly, 7d)
    FE->>API: GET /api/auth/me
    API-->>FE: current user (isOnBoarded=false)
    FE->>U: Redirect to onboarding

    U->>FE: Complete profile (bio, location, languages)
    FE->>API: POST /api/auth/onboard
    API->>DB: update user, set isOnBoarded=true
    API->>ST: upsertStreamUser (updated profile)
    API-->>FE: 200 updated user
    FE->>U: Enter Home

    U->>FE: Logout
    FE->>API: POST /api/auth/logout
    API-->>FE: 200 clear jwt cookie
```

### Friend request flow

```mermaid
flowchart TD
    Start(["Home · recommended users"]) --> Pick["Pick a user"]
    Pick --> Req["POST /api/users/friend-request/:id"]
    Req --> Valid{"Valid request?"}
    Valid -- "self / already friends / duplicate" --> E400["400 Bad Request"]
    Valid -- "recipient missing" --> E404["404 Not Found"]
    Valid -- ok --> Created["Create FriendRequest<br/>status: pending · 201"]
    Created --> Other["Recipient opens Notifications"]
    Other --> Accept["PUT /api/users/friend-request/:id/accept"]
    Accept --> Auth{"Recipient is the current user?"}
    Auth -- no --> E403["403 Forbidden"]
    Auth -- yes --> Friends["Mark accepted<br/>add each other to friends[]"]
    Friends --> Done(["Start chatting or call"])
```

### Video call setup

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant FE as CallPage
    participant API as Express API
    participant ST as Stream Video

    Caller->>FE: Open /call/:id from a chat
    FE->>API: GET /api/chat/token
    API->>API: generateStreamToken(userId)
    API-->>FE: Stream token
    FE->>ST: Create StreamVideoClient (user + token)
    FE->>ST: Join call `:id`
    ST-->>Caller: Audio / video stream
```

---

## 🗃️ Data Model

```mermaid
erDiagram
    USER ||--o{ FRIEND_REQUEST : sends
    USER ||--o{ FRIEND_REQUEST : receives
    USER }o--o{ USER : "friends[]"

    USER {
        ObjectId _id
        string fullName
        string email UK
        string password "bcrypt hash"
        string bio
        string profilePic
        string nativeLanguage
        string learningLanguage
        string location
        boolean isOnBoarded "default false"
        ObjectId[] friends
        Date createdAt
        Date updatedAt
    }

    FRIEND_REQUEST {
        ObjectId _id
        ObjectId sender FK
        ObjectId recipient FK
        string status "pending | accepted"
        Date createdAt
        Date updatedAt
    }
```

- **Users** are stored in MongoDB with hashed passwords and a `friends` array of user references.
- **Friend requests** live in their own collection; accepting one adds both users to each other's `friends` array via `$addToSet`.
- Chat messages and call state are managed by **Stream**, not MongoDB.

---

## 📡 API Reference

Base URL: `http://localhost:5001/api` (dev) · `/api` (production, served by Express)

### Auth

| Method | Endpoint | Auth | Body | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | — | `{ email, password, fullName }` | Register a user, create Stream user, set `jwt` cookie |
| `POST` | `/api/auth/login` | — | `{ email, password }` | Verify credentials and set `jwt` cookie |
| `POST` | `/api/auth/logout` | — | — | Clear the `jwt` cookie |
| `POST` | `/api/auth/onboard` | JWT | `{ fullName, bio, location, nativeLanguage, learningLanguage }` | Complete profile and mark `isOnBoarded: true` |
| `GET` | `/api/auth/me` | JWT | — | Return the authenticated user |

### Users

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/users` | JWT | Recommended (onboarded, non-friend) users |
| `GET` | `/api/users/friends` | JWT | Current user's friends |
| `POST` | `/api/users/friend-request/:id` | JWT | Send a friend request to user `:id` |
| `PUT` | `/api/users/friend-request/:id/accept` | JWT | Accept friend request `:id` (recipient only) |
| `GET` | `/api/users/friend-requests` | JWT | Incoming pending requests + accepted ones sent |
| `GET` | `/api/users/outgoing-friend-requests` | JWT | Pending requests sent by the current user |

### Chat

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/chat/token` | JWT | Generate a Stream Chat / Video token for the current user |

> **Auth transport:** every protected route reads the JWT from the `jwt` cookie (`httpOnly`, `sameSite=strict`, 7 days). Axios sends it automatically with `withCredentials: true`.

### Common status codes

| Code | Meaning |
| --- | --- |
| `200` | Success |
| `201` | Created (user signed up · friend request sent) |
| `400` | Validation error / invalid credentials / bad friend request |
| `401` | Missing or invalid token / user not found |
| `403` | Accepting a request that was not addressed to you |
| `404` | Recipient or friend request not found |
| `500` | Server error |

### Example requests

```bash
# Signup
curl -X POST http://localhost:5001/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Rakib","email":"rakib@example.com","password":"secret123"}'

# Login (store the cookie)
curl -X POST http://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"email":"rakib@example.com","password":"secret123"}'

# Get current user
curl http://localhost:5001/api/auth/me -b cookies.txt

# Recommended users
curl http://localhost:5001/api/users -b cookies.txt

# Send a friend request
curl -X POST http://localhost:5001/api/users/friend-request/<userId> -b cookies.txt

# Stream token (used by chat and video)
curl http://localhost:5001/api/chat/token -b cookies.txt
```

---

## 🧰 Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19 · Vite 6 · React Router 7 |
| **State / Data** | TanStack Query 5 · Zustand |
| **Styling** | Tailwind CSS 3 · DaisyUI 4 (30+ themes) |
| **Realtime** | Stream Chat (`stream-chat-react`) · Stream Video (`@stream-io/video-react-sdk`) |
| **Backend** | Node.js · Express 4 |
| **Database** | MongoDB · Mongoose 8 |
| **Auth** | `jsonwebtoken` (7-day JWT) · `bcryptjs` · `cookie-parser` |
| **HTTP client** | `axios` |
| **Dev tooling** | `nodemon` · ESLint |

---

## 📁 Project Structure

```text
ZDooM/
├─ package.json                  # root scripts: build, start, install:frontend/backend
├─ backend/
│  ├─ package.json               # "type": "module" · dev/start scripts
│  └─ src/
│     ├─ server.js               # Express app · CORS · routes · static frontend in production
│     ├─ lib/
│     │  ├─ db.js                # MongoDB connection
│     │  └─ stream.js            # Stream client · upsertStreamUser · generateStreamToken
│     ├─ middlewares/
│     │  └─ auth.middleware.js   # protectRoute (JWT cookie → req.user)
│     ├─ models/
│     │  ├─ User.js              # User schema + bcrypt pre-save + comparePassword
│     │  └─ FriendReq.js         # Friend request schema (pending/accepted)
│     ├─ routes/
│     │  ├─ auth.route.js        # /signup /login /logout /onboard /me
│     │  ├─ users.route.js       # recommendations, friends, friend requests
│     │  └─ chat.route.js        # /token
│     └─ controllers/
│        ├─ auth.controller.js
│        ├─ users.controller.js
│        └─ chat.controller.js
└─ frontend/
   ├─ vite.config.js
   └─ src/
      ├─ App.jsx                 # Routes + auth/onboarding guards
      ├─ lib/                    # axios instance · api.js (all API calls)
      ├─ hooks/useAuthUser.js    # Current-user query hook
      ├─ store/useThemeStore.js  # Zustand theme persistence
      ├─ constants/Const.js      # 30+ themes · language list · flags
      ├─ pages/                  # Home · Login · SignUp · Onboarding · Chat · Call · Friends · Notifications
      └─ components/             # Navbar · SideBar · Layout · FriendCard · Callbtn · ThemeToggle
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- MongoDB instance (local or Atlas)
- A free [Stream](https://getstream.io/) app (Chat + Video) with its API key and secret

### 1. Clone & install

```bash
git clone https://github.com/r-akib-77/ZDooM.git
cd ZDooM
npm run install:backend
npm run install:frontend
```

Or from the root: `npm install && npm run build`

### 2. Environment variables

**`backend/.env`**

| Variable | Description |
| --- | --- |
| `PORT` | API port (the frontend dev proxy expects `5001`) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET_KEY` | Secret for signing and verifying JWTs |
| `NODE_ENV` | `development` or `production` |
| `CLIENT_URL` | Frontend origin allowed by CORS (e.g. `http://localhost:5173`) |
| `STREAM_API_KEY` | Stream API key |
| `STREAM_SECRET_KEY` | Stream API secret |

```env
PORT=5001
MONGO_URI=mongodb://127.0.0.1:27017/zdoom
JWT_SECRET_KEY=your_super_secret_key
NODE_ENV=development
CLIENT_URL=http://localhost:5173
STREAM_API_KEY=your_stream_api_key
STREAM_SECRET_KEY=your_stream_api_secret
```

**`frontend/.env`**

| Variable | Description |
| --- | --- |
| `VITE_STREAM_API_KEY` | Stream API key exposed to the browser for Chat + Video |

```env
VITE_STREAM_API_KEY=your_stream_api_key
```

### 3. Run

```bash
# Terminal 1 — backend (nodemon)
cd backend
npm run dev

# Terminal 2 — frontend (Vite)
cd frontend
npm run dev
```

Open **http://localhost:5173**.

### 4. Production

```bash
npm run build    # installs both sides and builds frontend/dist
npm start        # runs backend/src/server.js
```

When `NODE_ENV=production`, Express serves `frontend/dist` and falls back to `index.html` for client-side routes.

---

## 🔐 Security Highlights

- Passwords are bcrypt-hashed (10 salt rounds) in a Mongoose `pre('save')` hook and never returned by protected queries (`-password -__v`).
- JWTs are delivered in an `httpOnly`, `sameSite=strict` cookie and only marked `secure` in production — not readable from JavaScript.
- Every `/api/users/*` and `/api/chat/*` route is guarded by `protectRoute`, which verifies the cookie and loads the fresh user from MongoDB.
- Only the recipient of a friend request can accept it (`403` otherwise); self-requests and duplicate or bidirectional requests are rejected.
- CORS is locked to `CLIENT_URL` with credentials enabled.
- Stream Chat/Video tokens are minted server-side per user; secrets never reach the client.

---

## 🗺️ Roadmap

- [ ] Group chats and group video calls
- [ ] Typing indicators and online status
- [ ] Call history and missed-call notifications
- [ ] Push notifications for friend requests and messages
- [ ] Language proficiency levels and matching filters
- [ ] Automated tests (Vitest + Supertest)
- [ ] Docker Compose for local dev

---

## 🤝 Contact & Credits

**Md. Rakibul Hasan** — Full-Stack Developer & Automation Builder · Vertexora Solutions

[![Email](https://img.shields.io/badge/Email-rakibulhasanrakib2004%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rakibulhasanrakib2004@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-noobrakib.dpdns.org-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white)](https://noobrakib.dpdns.org/)
[![GitHub](https://img.shields.io/badge/GitHub-r--akib--77-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/r-akib-77)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-noobrakib-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noobrakib/)

<sub>Dhaka, Bangladesh</sub>
