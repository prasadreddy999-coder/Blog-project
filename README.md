# BlogForge 🖊️ — Full-Stack Blog Platform

A complete blogging platform built with **Express.js**, **MongoDB**, and **Vanilla JS**.
Users can register, log in, publish posts with cover images, like posts, and comment.

---

## 📁 Project Structure

```
blogforge/
├── server/                  ← Express + MongoDB backend
│   ├── index.js             ← Entry point
│   ├── .env.example         ← Copy to .env and fill in values
│   ├── config/
│   │   └── db.js            ← Mongoose connection
│   ├── models/
│   │   ├── User.js          ← User schema (bcrypt passwords)
│   │   └── Post.js          ← Post schema (likes, comments)
│   ├── middleware/
│   │   ├── auth.js          ← JWT protect / optionalAuth
│   │   └── upload.js        ← Multer image upload
│   ├── routes/
│   │   ├── auth.js          ← /api/auth  (register, login, me)
│   │   ├── posts.js         ← /api/posts (CRUD, likes, comments)
│   │   └── users.js         ← /api/users (profile, posts by user)
│   └── uploads/             ← Uploaded images stored here
│
└── client/                  ← Frontend (drop-in replacement)
    ├── index.html
    ├── script.js            ← Fully backend-connected JS
    └── style.css            ← Original styles + auth/comment styles
```

---

## 🚀 Quick Start

### 1. Prerequisites

- **Node.js** v18+
- **MongoDB** running locally (`mongod`) OR a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster

### 2. Configure the server

```bash
cd server
cp .env.example .env
# Edit .env – set MONGO_URI and JWT_SECRET
```

### 3. Install & run the server

```bash
cd server
npm install
npm run dev        # development (nodemon auto-reload)
# or
npm start          # production
```

Server starts at **http://localhost:5000**

### 4. Open the frontend

Open `client/index.html` directly in your browser,
**or** serve it with any static server:

```bash
# Using Node's http-server (install once: npm i -g http-server)
cd client
http-server -p 3000

# Using Python
cd client
python -m http.server 3000
```

Then visit **http://localhost:3000**

---

## 🔌 API Reference

### Auth — `/api/auth`

| Method | Endpoint               | Auth | Description            |
|--------|------------------------|------|------------------------|
| POST   | `/register`            | —    | Create account         |
| POST   | `/login`               | —    | Sign in, get JWT       |
| GET    | `/me`                  | ✅   | Get current user       |
| PUT    | `/me`                  | ✅   | Update name / bio      |
| PUT    | `/change-password`     | ✅   | Change password        |

### Posts — `/api/posts`

| Method | Endpoint                    | Auth | Description                 |
|--------|-----------------------------|------|-----------------------------|
| GET    | `/`                         | —    | List posts (paginated)      |
| GET    | `/stats`                    | —    | Site-wide counts            |
| GET    | `/:id`                      | —    | Single post with comments   |
| POST   | `/`                         | ✅   | Create post (multipart)     |
| PUT    | `/:id`                      | ✅   | Update post (owner only)    |
| DELETE | `/:id`                      | ✅   | Delete post (owner/admin)   |
| POST   | `/:id/like`                 | ✅   | Toggle like                 |
| POST   | `/:id/comments`             | ✅   | Add comment                 |
| DELETE | `/:id/comments/:commentId`  | ✅   | Delete comment              |

### Users — `/api/users`

| Method | Endpoint       | Auth | Description              |
|--------|----------------|------|--------------------------|
| GET    | `/:id`         | —    | Public profile           |
| GET    | `/:id/posts`   | —    | Posts by a user          |
| GET    | `/me/posts`    | ✅   | My posts                 |

---

## ⚙️ Environment Variables

| Variable           | Default                              | Description                    |
|--------------------|--------------------------------------|--------------------------------|
| `PORT`             | `5000`                               | Server port                    |
| `MONGO_URI`        | `mongodb://127.0.0.1:27017/blogforge`| MongoDB connection string      |
| `JWT_SECRET`       | *(required)*                         | Secret key for JWT signing     |
| `JWT_EXPIRES_IN`   | `7d`                                 | Token expiry duration          |
| `MAX_FILE_SIZE_MB` | `5`                                  | Max image upload size          |
| `CLIENT_ORIGIN`    | `*`                                  | CORS allowed origin            |

---

## 🔐 Security Features

- Passwords hashed with **bcryptjs** (12 rounds)
- **JWT** authentication with configurable expiry
- File uploads validated by **MIME type + size**
- Input validation via **express-validator**
- Owner-only post editing and deletion
- Admin role for moderation

---

## 🛠 Tech Stack

| Layer    | Tech                              |
|----------|-----------------------------------|
| Backend  | Node.js, Express.js               |
| Database | MongoDB, Mongoose ODM             |
| Auth     | JWT (jsonwebtoken), bcryptjs      |
| Uploads  | Multer                            |
| Frontend | Vanilla JS, HTML5, CSS3           |
| Fonts    | Google Fonts (Playfair + DM Sans) |
