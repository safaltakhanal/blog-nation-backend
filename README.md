# 🖥️ Blog Nation – Backend API  

This is the **backend API** for the [Blog Nation](../README.md) blogging platform.  
It is built with **Node.js**, **Express**, and **MongoDB (Mongoose)** using a **Model–View–Controller (MVC)** structure.  

The API handles blog post management, users, and interactions, and connects seamlessly with the Blog Nation frontend.  

---

## 🚀 Features
- 🌐 **RESTful API** for blogs and users  
- 📝 **CRUD Operations** (create, read, update, delete blog posts)  
- 👤 **User Management** (register, login, profile)  
- 💬 **Comments & Likes** (extensible for future)  
- 🗄️ **MongoDB Integration** with **Mongoose schemas & models**  
- 📐 **MVC Architecture** for clean and scalable structure  
- 🔑 Secure environment variables with `.env`  

---

## 🛠 Tech Stack
- **Runtime** → Node.js  
- **Framework** → Express.js  
- **Database** → MongoDB (Mongoose ODM)  
- **Architecture** → MVC (Model–View–Controller)  
- **Authentication** → JWT (optional, future-ready)  

---


---

## ⚙️ Setup & Installation  

1️⃣ **Clone the repository**  
```bash
git clone https://github.com/safaltakhanal/blog-nation-backend.git
cd blog-nation-backend
npm install
PORT=5000
MONGO_URI=mongodb://localhost:27017/blognation
JWT_SECRET=your_secret_key
npm run dev
npm start
API will be available at:
👉 http://localhost:5000/api


📡 Example API Endpoints
Blog Routes

GET /api/blogs → Get all blog posts

GET /api/blogs/:id → Get a single blog post

POST /api/blogs → Create a new blog post

PUT /api/blogs/:id → Update a blog post

DELETE /api/blogs/:id → Delete a blog post

User Routes

POST /api/users/register → Register a new user

POST /api/users/login → Login user

GET /api/users/:id → Get user profile

