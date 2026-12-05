# HACK OR BE HACKED
**Interactive Cybersecurity Escape Room Platform**

*"Think Like a Hacker. Defend Like an Expert."*

## Architecture
- **Frontend**: React.js + Vite + Tailwind CSS + Lucide React (`frontend/`)
- **Backend**: Python Flask REST API + SQLAlchemy ORM + SQLite (`backend/`)
- **Database Tables**: `users`, `levels`, `challenges`, `challenge_options`, `game_sessions`, `attempts`, `scores`, `achievements`, `user_achievements`, `security_reports`

## Quick Start

### 1. Backend (Flask API)
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
python run.py
```
Backend runs on `http://localhost:5000`. Environment configuration lives in `backend/.env`.

### 2. Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on `http://localhost:5173` and proxies `/api` to `http://127.0.0.1:5000`.

### 3. Tests
```bash
cd backend
pytest tests/test_api.py -v
```
