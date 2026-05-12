# 🚀 DevCollab: Real-Time Developer Collaboration Platform

**DevCollab** is a premium, real-time platform designed for developers to find teammates, collaborate on projects, and build amazing things together. It streamlines the entire process from project discovery to team management with integrated communication tools.

---

## ✨ Features

- **🔍 Project Discovery** — Advanced filtering to find the perfect projects and collaborators.
- **📹 Video & Audio Calls** — Seamless WebRTC-powered communication for team meetings.
- **💬 Real-time Chat** — Instant messaging with group and personal chat support.
- **👥 Team Management** — Simplified workflows for project owners to manage their teams.
- **🐙 GitHub Integration** — Display your portfolio and contributions directly.
- **🔔 Smart Notifications** — Stay updated on requests, mentions, and project activities.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React](https://reactjs.org/) + [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) & Vanilla CSS
- **State Management**: React Hooks & Context API
- **Real-time**: [Socket.IO Client](https://socket.io/) & [Simple-Peer](https://github.com/feross/simple-peer) (WebRTC)

### Backend
- **Environment**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Database**: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- **Authentication**: [Clerk](https://clerk.com/)
- **File Uploads**: [Multer](https://github.com/expressjs/multer)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB Atlas Account
- Clerk Account

### 📦 Installation

#### 1. Clone the repository
```bash
git clone git@github.com:sachinpandey-18/Dev-Collab.git
cd Dev-Collab
```

#### 2. Backend Setup
```bash
cd backend
npm install
# Create a .env file (see Configuration section below)
node server.js
```

#### 3. Frontend Setup
```bash
cd frontend
npm install
# Create a .env file (see Configuration section below)
npm run dev
```

---

## 🔑 Configuration (.env)

You need to set up the following environment variables for the application to function correctly.

### Backend (`backend/.env`)
| Key | Required | Description |
|-----|----------|-------------|
| `PORT` | Yes | The port the server will run on (e.g., `5000`) |
| `MONGODB_URI` | Yes | Your MongoDB connection string |
| `CLERK_SECRET_KEY` | Yes | Your Clerk Secret Key for authentication |
| `FRONTEND_URL` | Yes | The URL of your frontend (e.g., `http://localhost:5173`) |

### Frontend (`frontend/.env`)
| Key | Required | Description |
|-----|----------|-------------|
| `VITE_API_URL` | Yes | The backend server URL (e.g., `http://localhost:5000`) |
| `VITE_CLERK_PUBLISHABLE_KEY` | Yes | Your Clerk Publishable Key |

---

## 📂 Project Structure

```text
├── backend/
│   ├── controllers/    # Business logic
│   ├── models/         # Database schemas
│   ├── routes/         # API endpoints
│   └── server.js       # Entry point
├── frontend/
│   ├── src/
│   │   ├── components/ # Reusable UI components
│   │   ├── pages/      # Page views
│   │   └── context/    # State management
│   └── package.json
└── README.md
```

---

## 📄 License
MIT © 2025 [Sachin Pandey](https://github.com/sachinpandey-18)
