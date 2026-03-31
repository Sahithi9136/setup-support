🚀 AI Interview Assessment System

An end-to-end AI-powered interview platform designed to automate technical interviews while ensuring integrity through real-time proctoring, AI evaluation, and monitoring.

📌 Overview

This system enables:

🤖 AI-based answer evaluation
🎥 Real-time proctoring using Computer Vision
🎙️ Speech-to-text processing
🔐 Secure authentication with JWT
📊 Risk detection & interview monitoring
🏗️ Project Structure
ai-interview-system/
│
├── backend/        # FastAPI AI backend (Orchestrator + Proctoring)
├── auth/           # Node.js authentication server
├── frontend/       # React-based UI
├── devops/         # Docker & deployment configs
├── integration/    # Full system runner
├── tests/          # Testing scripts
├── docs/           # Documentation
└── README.md
⚙️ Prerequisites

Ensure the following are installed:

Python 3.10+
Node.js 18+
PostgreSQL 14+
Git (optional)
🛠️ Setup Instructions

👉 Detailed setup guide is available in:

docs/setup.md
🐍 Backend Setup (FastAPI)
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

Run backend:

uvicorn orchestrator:app --reload

Access API:

http://localhost:8000/docs
🔐 Auth Server Setup (Node.js)
cd auth
npm install

Create .env file:

DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=interview_db
JWT_SECRET=super_secret_key
PORT=5000

Run server:

npm start
🎨 Frontend Setup
cd frontend
npm install
npm run dev

Open:

http://localhost:5173
🗄️ Database Setup

Start PostgreSQL and create database:

CREATE DATABASE interview_db;

Update credentials in:

backend/database/database_integration.py
auth/.env
🤖 AI Models Setup

Download YOLO model:

👉 https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt

Place it in:

backend/proctoring/yolov8n.pt

(Optional):

pip install mediapipe ultralytics
🚀 Run Full System

From root directory:

python integration/run_full_stack.py

This will start:

Backend → 8000
Auth Server → 5000
Frontend → 5173
🧪 Testing
python tests/test_full_pipeline.py
python tests/test_camera.py
⚠️ Common Issues & Fixes
1. ModuleNotFoundError
Activate virtual environment
Check import paths
2. Database Connection Error
Ensure PostgreSQL is running
Verify credentials
3. YOLO Not Working

Ensure file exists:

backend/proctoring/yolov8n.pt
4. Port Already in Use
netstat -ano | findstr :8000
taskkill /PID <PID> /F
🔑 Notes
Update your OpenAI API key in .env
Use Google Chrome for best compatibility
Enable camera & microphone permissions