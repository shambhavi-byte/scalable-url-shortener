# 🚀 Scalable URL Shortener

A high-performance URL shortening service designed for low latency and high scalability using Redis caching and efficient backend architecture.

---

## 📌 Features

- 🔗 Shorten long URLs into compact links
- ⚡ Fast redirection with Redis caching
- 📊 Click analytics tracking
- 🧠 Hashing & collision handling
- 🔄 RESTful API design
- 🛡️ Error handling & validation

---

## 🏗️ Tech Stack

- Node.js
- Express.js
- MongoDB
- Redis
- JavaScript

---

## ⚙️ System Design Highlights

- Designed for **read-heavy traffic**
- Implemented **Redis caching** to reduce DB load
- Used **hashing techniques** for unique URL generation
- Optimized for **low latency redirection**

---

## 📡 API Endpoints

### Create Short URL
POST /api/shorten

### Redirect
GET /:shortId

### Get Analytics
GET /api/analytics/:shortId

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-username/scalable-url-shortener.git
cd scalable-url-shortener
npm install
npm start
