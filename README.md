# Customer Segmentation — Production Dashboard

Production K-Means customer segmentation ML pipeline and Executive Obsidian Dark Web Dashboard (`Mall_Customers.csv`, 200 customers).

## Quick Launch
Double-click `start_dashboard.bat` or run:
```powershell
.\.venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8000
```
Then open `http://127.0.0.1:8000` in your browser.

## Project Structure
- `app.py` — Production FastAPI server (`/api/segmentation`, `/api/predict`, `/api/health`)
- `segmentation_pipeline.py` — K-Means clustering, Elbow & Silhouette evaluation, segment profiling & prediction
- `static/index.html` — Obsidian & Dark Graphite interactive dashboard UI
- `data/Mall_Customers.csv` — Dataset (`200` customers)
- `artifacts/segmentation_bundle.joblib` — Persisted default `K=5` model & `StandardScaler`
- `Customer_Segmentation_Complete.ipynb` — Complete notebook
- `requirements.txt` — Python dependencies
