# 💬 Sparx Chat

**Sparx Chat** is a real-time chat application built using the **MERN Stack** (MongoDB, Express, React, Node.js) with **Socket.IO** for instant messaging.

🚧 This project is currently under development. Some features are still in progress.

---

## 📌 Features

- 🔐 User authentication (register & login)
- 💬 One-to-one real-time messaging
- 💾 Messages stored in MongoDB
- ⚡ Live updates via WebSocket (Socket.IO)
- 📱 Responsive UI for mobile and desktop

---

## 🧱 Tech Stack

- **Frontend:** React.js + Tailwind CSS  
- **Backend:** Node.js + Express  
- **Database:** MongoDB + Mongoose  
- **Real-time:** Socket.IO  

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sameh-Alouthman/sparx-chat.git
2. Install dependencies
🛠 Backend (server)
cd backend
npm install
🛠 Frontend (client)
cd ../frontend
npm install
3. Set up environment variables
.env for server/
PORT=5300
MONGO_URI=your_mongodb_url
JWT_SECRET=your_jwt_secret
4. Run the app
# Run backend
cd backend
npm run dev
# Run frontend
cd frontend
npm run dev
