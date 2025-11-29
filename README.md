# TRUS.AI MVP

Transparent Responsible Unified System for Ethical AI in Banking.

This MVP demonstrates:

- Secure user authentication and authorization
- Loan approval/denial via an ML model (German Credit dataset)
- SHAP-based, plain-English explanations
- Dynamic consent over input fields
- Simple RAG-style chatbot advisor (local embeddings + FAISS)
- Banker/regulator dashboard with approvals/denials and model pause control
- Immutable audit trail stored in SQLite with hash chaining
- Model version tracking

## 1. Project Structure

```text
trus-ai-mvp/
  backend/
    main.py
    auth.py
    model/
      train_model.py
      model.pkl
      explainer.pkl
      modelVersion.json
    services/
      explain.py
      remediation.py
      consent.py
      chatbot.py
      audit.py
      fairness.py
    data/
      credit_data.csv
    db.sqlite
    requirements.txt
    run_backend.bat

  frontend/
    streamlit_app.py
    auth.py
    users.json
    run_frontend.bat
    pages/
      Consent.py
      Dashboard.py
      Chatbot.py
      Login.py
      Signup.py
    components/
      charts.py
```

## 2. Setup

From the `backend/` folder:

```bash
pip install -r requirements.txt
```

This installs FastAPI, Streamlit, scikit-learn, SHAP, Fairlearn, FAISS, sentence-transformers, etc.

> Note: the sentence-transformers model (`all-MiniLM-L6-v2`) will be downloaded on first use.

## 3. Train the Model

From `backend/`:

```bash
python -m model.train_model
```

This will:

- Download the German Credit dataset from OpenML (if not already cached)
- Save it as `data/credit_data.csv`
- Train a logistic regression pipeline
- Save `model/model.pkl` and `model/explainer.pkl`

## 4. Run the FastAPI Backend

You can run the backend in one of two ways:

### Option 1: Using Python (cross-platform)
From `backend/`:

```bash
uvicorn main:app --reload --port 8000
```

### Option 2: Using the provided batch file (Windows)
Simply double-click `run_backend.bat` or run from command line:

```bash
cd backend
run_backend.bat
```

The backend exposes:

- `GET /health`
- `POST /predict`
- `POST /chat`
- `GET /dashboard/summary`
- `POST /model/pause`
- `POST /model/resume`

The first prediction will also initialize `db.sqlite` and store an audit record.

## 5. Run the Streamlit Frontend

You can run the frontend in one of two ways:

### Option 1: Using Python (cross-platform)
In a separate terminal, from the `frontend/` folder:

```bash
streamlit run streamlit_app.py
```

### Option 2: Using the provided batch file (Windows)
Simply double-click `run_frontend.bat` or run from command line:

```bash
cd frontend
run_frontend.bat
```

By default Streamlit runs on `http://localhost:8501` and connects to the backend at `http://localhost:8000`.

### Pages

- **Login/Signup** (`pages/Login.py` and `pages/Signup.py`):
  - Secure user authentication
  - New user registration
  - Session management

- **Home** (`streamlit_app.py`):
  - Simple loan application simulator
  - Shows decision, probability, SHAP-based explanation, and remediation suggestions
  - Accessible only after authentication

- **Consent** (`pages/Consent.py`):
  - Toggle which input fields the model is allowed to use
  - Shows baseline vs consent-modified decisions and probability delta
  - Accessible only after authentication

- **Dashboard** (`pages/Dashboard.py`):
  - Approval vs denial pie chart
  - Total counts
  - Buttons to pause/resume the model (calls backend endpoints)
  - Accessible only to admin users

- **Chatbot** (`pages/Chatbot.py`):
  - Simple advisor chatbot using local RAG over remediation guidance
  - Accessible only after authentication

## 6. Security Notes

- All components run locally; no paid cloud services are used.
- User credentials are hashed before storage (using bcrypt).
- The audit log is hash-chained via SHA-256 in `audit.py`.
- JWT tokens are used for session management with short expiration.

## 7. Maintenance

- For reproducibility, you can clear `db.sqlite` and rerun predictions.
- Model versions are tracked in `model/modelVersion.json`.
- The system maintains an immutable audit trail of all model decisions and user actions.

## 8. Default Credentials

- **Admin User**:
  - Username: `admin@trus.ai`
  - Password: `admin123` (change after first login)

- **Regular User**:
  - You can register a new account via the Signup page.
