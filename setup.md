# 🛠️ Setup Guide – AI Interview Assessment System

This guide explains how to properly set up and run the system after reorganizing the project.

---

## 📦 1. Project Structure (Important)

Make sure your final structure looks like this:

```
ai-interview-system/
│
├── backend/
├── auth/
├── frontend/
├── devops/
├── integration/
├── tests/
├── docs/
└── README.md
```

---

## ⚙️ 2. Prerequisites

Install the following:

* Python 3.10+
* Node.js 18+
* PostgreSQL 14+
* Git (optional)

---

## 🗄️ 3. Database Setup

1. Start PostgreSQL
2. Create database:

```sql
CREATE DATABASE interview_db;
```

3. Update credentials in:

* `backend/database/database_integration.py`
* `auth/.env`

Example:

```
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=interview_db
```

---

## 🐍 4. Python Backend Setup

### Step 1: Create virtual environment

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
```

### Step 2: Install dependencies

⚠️ You have multiple `requirements.txt` files → use ONLY ONE.

Create a new file:

`backend/requirements.txt`

Paste this (cleaned version):

```
fastapi
uvicorn
pydantic
websockets
python-multipart

sqlalchemy
psycopg2-binary

openai>=1.0.0
python-dotenv
PyJWT

opencv-python
numpy==1.24.3

SpeechRecognition==3.10.1
sounddevice==0.4.6
```

Then install:

```bash
pip install -r requirements.txt
```

---

## 🤖 5. AI Models Setup (IMPORTANT)

### ❌ Current Problem:

You DO NOT have:

```
backend/proctoring/yolov8n.pt
```

### ✅ Solution:

Download YOLO model:

👉 https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt

Place it here:

```
backend/proctoring/yolov8n.pt
```

---

### (Optional but Recommended)

If using MediaPipe:

Install:

```bash
pip install mediapipe ultralytics
```

Uncomment in requirements if needed:

```
mediapipe
ultralytics
```

---

## 🔐 6. Auth Server Setup (Node.js)

```bash
cd auth
npm install
```

Create `.env`:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=interview_db
JWT_SECRET=super_secret_key
PORT=5000
```

Run:

```bash
npm start
```

---

## 🎨 7. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

App runs at:

```
http://localhost:5173
```

---

## 🔗 8. Run Full System (Recommended)

From root folder:

```powershell
python integration/run_full_stack.py
```

---

## 🧪 9. Testing

Run:

```bash
python tests/test_full_pipeline.py
python tests/test_camera.py
```

---

## ⚠️ Common Issues & Fixes

### 1. `ModuleNotFoundError`

→ Activate virtual environment

---

### 2. DB Connection Error

→ Check:

* PostgreSQL running
* Credentials correct

---

### 3. YOLO Not Working

→ Ensure file exists:

```
backend/proctoring/yolov8n.pt
```

---

### 4. Port Already in Use

Kill process:

```powershell
netstat -ano | findstr :8000
taskkill /PID <PID> /F
```

---

## 🔑 Final Notes

* Update OpenAI API key in `.env`
* Use Google Chrome for best compatibility
* Enable microphone + camera permissions

---

## ✅ You're Ready!

Run:

```powershell
python integration/run_full_stack.py
```

Open:

```
http://localhost:5173
```

🎉 Your AI Interview System should now be fully working.
