# PhishGuard AI

PhishGuard AI is a Flask web application for analyzing URLs for potential phishing indicators. It provides URL feature analysis, a risk assessment, and an ensemble-style result, with user accounts and scan history.

> **Note:** This is a demonstration project, not a substitute for security software or professional threat analysis. A URL marked legitimate may still be unsafe.

## Features

- Scan a URL and view a phishing or legitimate assessment
- See URL indicators and reasons that may suggest risk
- View scan history for your account
- Register, sign in, and submit a URL report
- Admin dashboard with scan, user, and report statistics
- Store users, scans, and reports in SQLite

## Technology

- Python and Flask
- SQLite
- NumPy, scikit-learn, and XGBoost dependencies
- HTML templates with Bootstrap-based styling

## Run locally

1. Open a terminal in the app directory:

   ```bash
   cd phish_project
   ```

2. Create and activate a virtual environment:

   **Windows PowerShell**
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies and start the app:

   ```bash
   pip install -r requirements.txt
   python app.py
   ```

4. Open [http://localhost:5000](http://localhost:5000) in your browser and register an account.

The SQLite database is created as `phishing.db` in the app directory.

## Model files

Model files are stored in `phish_project/models/`. The current app also looks for `vectorizer.pkl` and `model_1.pkl` to load its optional TF-IDF Naive Bayes component. Those files are not currently listed in the repository, so that component may not load unless the matching artifacts are added.

## Repository layout

```text
.
├── AWS_Flask_ML_Deployment_Manual.html
└── phish_project/
    ├── app.py
    ├── requirements.txt
    ├── models/
    ├── templates/
    └── README.md
```

## Security before deployment

This project includes demo authentication and a default admin setup in the application code. Replace demo credentials and the Flask secret key, disable debug mode, and review the authentication and password-handling implementation before exposing the app publicly. Do not use it to make real security decisions without independent validation.
