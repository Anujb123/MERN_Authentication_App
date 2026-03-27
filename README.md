# 🔐 MERN Authentication App

A full-stack authentication system built using the MERN stack (MongoDB, Express.js, React.js, Node.js).
This application provides secure authentication with JWT, password hashing, and protected routes.

## 🌐 Live Demo

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Click_Here-blue?style=for-the-badge)](https://mern-authentication-app-zes0.onrender.com)
---

## 🚀 Features

* User Registration & Login
* Secure Password Hashing (bcrypt)
* JWT Authentication
* Protected Routes (Frontend + Backend)
* Persistent Login using Tokens
* Logout Functionality
* Clean & Responsive UI

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Axios
* React Router DOM

### Backend

* Node.js
* Express.js
* MongoDB (Mongoose)

### Security

* JSON Web Token (JWT)
* bcryptjs
* cookie-parser
* dotenv

---

## 📦 Dependencies Installation

### Clone the Repository

```bash
git clone https://github.com/Anujb123/MERN_Authentication_App.git
cd MERN_Authentication_App
```

---

### Install Backend Dependencies

```bash
cd server
npm install express mongoose dotenv cors bcryptjs jsonwebtoken cookie-parser nodemon
```

---

### Install Frontend Dependencies

```bash
cd client
npm install axios react-router-dom
```

---

## ⚙️ Environment Variables Setup

Create a `.env` file inside the **server** folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_key
NODE_ENV=development
```

---

## ▶️ Run the Application

### Start Backend Server

```bash
cd server
npm run dev
```

or (if no script configured):

```bash
npx nodemon index.js
```

---

### Start Frontend

```bash
cd client
npm start
```

---

## 📡 API Endpoints

### 🔑 Authentication Routes

#### Register User

```http
POST /api/auth/register
```

**Body:**

```json
{
  "name": "Anuj",
  "email": "anuj@example.com",
  "password": "123456"
}
```

---

#### Login User

```http
POST /api/auth/login
```

**Body:**

```json
{
  "email": "anuj@example.com",
  "password": "123456"
}
```

---

#### Get User Profile (Protected)

```http
GET /api/auth/profile
```

**Headers:**

```json
Authorization: Bearer <token>
```

---

#### Logout User

```http
POST /api/auth/logout
```

---

## 📂 Project Structure

```
MERN_Authentication_App/
│
├── client/                # React Frontend
│   ├── src/
│   └── public/
│
├── server/                # Node/Express Backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── index.js
│
├── .env
├── package.json
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome!

### Steps to Contribute:

1. Fork the repository
2. Clone your fork

   ```bash
   git clone https://github.com/your-username/MERN_Authentication_App.git
   ```
3. Create a new branch

   ```bash
   git checkout -b feature/your-feature-name
   ```
4. Make your changes
5. Commit your changes

   ```bash
   git commit -m "Add your message"
   ```
6. Push to GitHub

   ```bash
   git push origin feature/your-feature-name
   ```
7. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

```txt
MIT License

Copyright (c) 2026 Anuj Bansal

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## 👨‍💻 Author

**Anuj Bansal**

* GitHub: https://github.com/Anujb123

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!

---
