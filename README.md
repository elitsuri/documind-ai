# DocuMind AI

> An AI document analysis tool for contracts, invoices, and legal documents

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
FastAPI, OpenAI, LangChain, ChromaDB

## 🏗️ Architecture
Backend service with FastAPI, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/documind-ai
cd documind-ai

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
