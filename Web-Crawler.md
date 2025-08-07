# 🕸️ Microservices Web Crawler – Architecture Overview

## 📚 Table of Contents
- [Introduction](#introduction)
- [High-Level Architecture](#high-level-architecture)
- [Microservices Overview](#microservices-overview)
- [Technology Stack](#technology-stack)
- [Service Responsibilities](#service-responsibilities)
- [Data Flow](#data-flow)
- [Security](#security)
- [Deployment](#deployment)
- [API Gateway Endpoints](#api-gateway-endpoints)
- [Future Enhancements](#future-enhancements)

---

## 🧭 Introduction

This project is a scalable **Web Crawler Microservices Architecture** built in **Go**, designed to fetch web data concurrently with JWT-based authentication and microservice orchestration using **Docker Compose**.

---

## 🏗️ High-Level Architecture

     +-------------+       +-------------------+       +---------------------+
     |             |       |                   |       |                     |
     |  API Client +<----->+   API Gateway      +<----->+  Auth Service       |
     |             |       |  (JWT Validation)  |       |  (Token Provider)   |
     +-------------+       +---------+---------+       +----------+----------+
                                       |                           |
                                       v                           |
                     +------------------------+                   |
                     |   Crawl Service         |                   |
                     | (Concurrent Crawler)    |<------------------+
                     +-----------+------------+
                                 |
                                 v
                     +------------------------+
                     |   Data Storage Service  |
                     | (MongoDB / File Writer) |
                     +------------------------+


---

## 🧩 Microservices Overview

| Service             | Description                                      | Port |
|---------------------|--------------------------------------------------|------|
| `auth-service`      | Handles user login and generates JWT tokens.     | 8000 |
| `crawl-service`     | Crawls URLs concurrently and extracts content.   | 8081 |
| `data-storage`      | Stores crawled data in MongoDB or a CSV file.    | 8083 |
| `api-gateway`       | Routes requests and validates JWT tokens.        | 8082 |

---

## 🛠️ Technology Stack

- **Language:** Go (Golang)
- **API Gateway:** Custom Go service
- **Authentication:** JWT (JSON Web Tokens)
- **Database:** MongoDB (or file-based CSV fallback)
- **Containerization:** Docker + Docker Compose
- **Concurrency:** Goroutines & Channels

---

## 📌 Service Responsibilities

### ✅ Auth Service
- Accepts login requests (`/login`)
- Validates hardcoded or DB-backed user credentials
- Returns a JWT token for authenticated sessions

### 🕷️ Crawl Service
- Accepts crawl requests (`/start-crawl?url=...`)
- Concurrently crawls web pages and extracts links
- Applies depth limit, URL deduplication, and rate limiting
- Sends processed data to the storage service

### 🗃️ Data Storage Service
- Accepts data from the crawler
- Persists in MongoDB or writes to `output.csv`
- Supports future data querying endpoints (optional)

### 🌐 API Gateway
- Accepts all client requests
- Validates JWT token on each request
- Routes to respective internal microservices

---

## 🔄 Data Flow

1. **Client** sends login credentials → `auth-service`
2. **auth-service** returns JWT token
3. Client sends `start-crawl` request with JWT token
4. **api-gateway** validates token → forwards to `crawl-service`
5. **crawl-service** crawls and sends data to `data-storage-service`
6. **data-storage-service** saves the data

---

## 🔐 Security

- **JWT Authentication**:
  - Tokens are signed using HMAC (HS256)
  - Short expiration for tokens with refresh-token potential (future)

- **Access Control**:
  - Only authenticated users can access `/start-crawl`
  - Services are isolated via internal networks (Docker Compose)

- **Rate Limiting**:
  - Prevents overwhelming external sites during crawling

---

## 🚀 Deployment

1. Clone the repo:
   ```bash
   git clone https://github.com/your-user/microservices-crawler.git
   cd microservices-crawler

2. Build containers:
   docker-compose build

3. Start services:
   docker-compose up

4. Login & Get JWT:
   curl -X POST http://localhost:8000/login \
     -H "Content-Type: application/json" \
     -d '{"username":"admin", "password":"password"}'

5. Start crawling:
   curl -X GET "http://localhost:8082/start-crawl?url=https://example.com" \
     -H "Authorization: Bearer <JWT_TOKEN>"
