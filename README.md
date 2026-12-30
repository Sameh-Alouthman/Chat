# 💬 Sparx Chat

**Sparx Chat** is a real-time chat application built using the **MERN Stack** (MongoDB, Express, React, Node.js) with **Socket.IO** for instant messaging.

Actively improving this project.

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

1. Clone the repository:

   ```bash
   git clone https://github.com/Sameh-Alouthman/Chat.git
   cd Chat
   ```

2. Install dependencies:

   **Backend:**

   ```bash
   cd backend
   npm install
   ```

   **Frontend:**

   ```bash
   cd ../frontend
   npm install
   ```

3. Set up environment variables:

   Create a `.env` file in the `backend` folder:

   ```env
   PORT=5000
   MONGO_URI=your_mongo_uri
   JWT_SECRET=your_jwt_secret
   ```

4. Run the app:

   **Backend:**

   ```bash
   cd backend
   npm run dev
   ```

   **Frontend:**

   ```bash
   cd frontend
   npm run dev
   ```

   Open http://localhost:5173 in your browser.
