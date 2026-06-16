# 🌍 Global Multimodal Crisis Response Agent Network

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![React 18](https://img.shields.io/badge/react-18-61DAFB.svg)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-009688.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791.svg)](https://www.postgresql.org/)

## 🚨 About

An AI-powered crisis management system integrating multiple intelligent agents for real-time disaster response and emergency management.

## 🎯 Key Features

### 🤖 Intelligent Agents
- **Satellite Analysis Agent** - Real-time satellite imagery processing
- **Social Media Monitoring Agent** - Crisis detection via social feeds
- **Risk Prediction Agent** - AI-driven risk assessment
- **Resource Allocation Agent** - Optimal resource distribution
- **Communication Agent** - Multi-channel alert system

### ✅ Approval Workflow
- Government agency approval chain
- NGO coordination system
- Defense sector authorization
- Multi-level verification

## 🏛️ Industries Served
- 🏢 Government Agencies
- 🌍 NGOs & Humanitarian Organizations
- 🛡️ Defense & Emergency Services

## 🛠️ Tech Stack

### Backend
- FastAPI - Modern web framework
- SQLAlchemy - ORM
- PostgreSQL - Database
- Google Gemini AI - AI integration
- Celery - Task queue
- WebSockets - Real-time updates

### Frontend
- React 18 - UI Framework
- Redux Toolkit - State management
- Material-UI - Component library
- Tailwind CSS - Styling
- Chart.js - Data visualization
- Leaflet - Mapping

### DevOps
- Docker - Containerization
- Docker Compose - Multi-container
- Nginx - Web server
- GitHub Actions - CI/CD

## 📦 Installation

### Prerequisites
- Python 3.9+
- Node.js 16+
- PostgreSQL 15+
- Docker (optional)
- Gemini API Key

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your configurations
alembic upgrade head
uvicorn app.main:app --reload