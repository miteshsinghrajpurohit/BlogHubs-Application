# 📝 BlogHubs  (Full Stack Application)

A full-stack modern blogging platform built with a scalable architecture using **React (Frontend)**, **Node.js & Express (Backend)**, **MongoDB**, and fully containerized with **Docker** and orchestrated using **Kubernetes**.

---

## 👉 Project Overview

**BlogHubs Application** is a complete blogging system where users can:

* Create and manage blog posts
* Authenticate securely
* Upload blog images
* Explore latest blogs
* Manage content via dashboard

The project follows a **microservice-ready structure** and includes:

* Frontend (React + Vite)
* Backend (Node.js + Express + MongoDB)
* Docker setup (Dockerfile + docker-compose)
* Kubernetes manifests (Deployment + Services)

---

## ⚙️ Features

* 🔐 User Authentication (JWT Based)
* 📝 Blog CRUD Operations
* 🖼️ Image Upload Support (Multer)
* 📊 Dashboard for Blog Management
* 🌐 RESTful API Architecture
* 🐳 Dockerized Application
* ☸️ Kubernetes Deployment Ready

---

## 🧑‍💻 Tech Stack


| Category        | Technologies                          |
|----------------|--------------------------------------|
| ⚙️ Backend     | Node.js, Express.js, MongoDB (Mongoose) |
| 🎨 Frontend    | React , Axios, Nginx           |
| 🚀 DevOps      | Docker, Docker Compose, Kubernetes (K8s), Nginx Ingress |



---

## 🐳 Docker Setup

### 🔧 Build & Run using Docker Compose

```bash
docker-compose up --build -d
```

### Services:

* Frontend → Runs on `http://localhost:3000` (or configured port)
* Backend → Runs on `http://localhost:5000`

---

## ☸️ Kubernetes Deployment

### Apply Kubernetes Configs

```bash
kubectl apply -f k8s/
```

### Verify Resources

```bash
kubectl get pods
kubectl get services
```

---

## 🔑 Environment Variables

Create a `.env` file inside `backend/`:

```env
PORT=5000

# Using in localhost
 MONGO_URL=mongodb://localhost:27017/blogapp
 JWT_SECRET=your_secret

# Using in Docker and Kubernetes
 NODE_ENV=production
 MONGO_URL=mongodb://mongodb:27017/blogapp
 JWT_SECRET=your_secret
```

---

## 🧪 Local Development Setup

###  Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

