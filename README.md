# Shortest Path Algorithm Comparison (AKA Final Project)

Web application comparing shortest path algorithms (**Dijkstra** with `heapq` and **Bellman-Ford** recursive/iterative) on randomly generated weighted directed graphs, built for Analisis Kompleksitas Algoritma (AKA).

## Tech Stack

- **Frontend**: Next.js, TypeScript, Tailwind CSS, Radix UI
- **Backend**: Python, Flask, Flask-CORS, python-dotenv

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check / API info |
| `POST` | `/api/compare` | Compare Dijkstra and Bellman-Ford results and execution time on a graph |
| `POST` | `/api/benchmark` | Run benchmark comparisons across multiple graph sizes |

## Project Structure

```text
backend/     # Flask API and shortest path algorithm implementations (app.py, main.py, wsgi.py)
frontend/    # Next.js web interface for visualization and benchmarks
```

## Setup and Run

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

`backend/main.py` also exposes the Flask app with an additional iterative Bellman-Ford implementation.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser. Ensure `FRONTEND_URL` in `backend/.env` matches the frontend origin.
