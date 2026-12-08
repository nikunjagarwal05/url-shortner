# Multi-Service URL Shortener

A high-performance, containerized URL shortener system built to demonstrate real-world system design principles.

## 🚀 Key Features
- **Multi-Service Architecture**: Separate layers for web routing, database storage, and quick caching.
- **Persistent Database**: Uses PostgreSQL to save original URLs and auto-increment unique IDs.
- **Fast Caching**: Implements the Cache-Aside pattern with Redis for instant redirects.
- **IP Rate Limiting**: Uses Redis pipelines and atomic counters to prevent endpoint abuse.

## 🛠️ Tech Stack
- **Backend**: Python (Flask)
- **Database**: PostgreSQL 16
- **Cache & Rate Limiter**: Redis 7
- **Orchestration**: Docker & Docker Compose

## 🏃 How to Run the Project
1. Make sure you have Docker Desktop running.
2. Start the services using Docker Compose:
   ```bash
   docker compose up --build -d
   ```
3. Check that all services are active:
   ```bash
   docker compose ps
   ```

## 🧪 Testing the System
- **Check health status**:
  ```bash
  curl http://localhost:5000/health
  ```
- **Shorten a URL**:
  ```bash
  curl -X POST http://localhost:5000/shorten -H "Content-Type: application/json" -d '{"url": "https://www.google.com"}'
  ```
- **Test Rate Limiting (Run 12 rapid requests)**:
  ```bash
  for i in {1..12}; do curl -s -X POST http://localhost:5000/shorten -H "Content-Type: application/json" -d '{"url": "https://www.example.com"}'; echo ""; done
  ```
