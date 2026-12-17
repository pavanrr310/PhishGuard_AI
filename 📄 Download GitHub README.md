# PhishGuard AI

A Flask-based phishing URL screening web application with accounts, scan history, complaints, and an admin dashboard. This README documents the supplied `app.py` implementation.

> **Important:** PhishGuard AI is a demonstration/learning project, not a definitive security assessment tool. URL heuristics can produce false positives and false negatives. Do not rely on a “Legitimate” result as proof that a site is safe.

## Contents

- [Features](#features)
- [How prediction works](#how-prediction-works)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Setup](#setup-windows-powershell--vs-code)
- [Usage](#usage)
- [Database](#database)
- [Troubleshooting](#troubleshooting)
- [Security limitations](#security-limitations-and-improvements)
- [Publishing on GitHub](#publishing-on-github)

## Features

- **User accounts:** registration, sign-in, sign-out, and password reset through an on-screen token workflow.
- **URL scanning:** extracts indicators such as IP-address hosts, URL length, shortening domains, `@` characters, redirects, subdomains, HTTPS scheme, and suspicious domain patterns.
- **Results:** displays a phishing/legitimate prediction, calculated confidence, risk label, indicators, and individual component results.
- **Scan history:** keeps a record of scans in SQLite for users; admins can view recent scans across users.
- **Reporting:** allows logged-in users to submit URL complaints, which are stored in SQLite. The app displays a success page; it does **not** itself submit reports to an external cybercrime portal.
- **Admin dashboard:** shows counts of scans, phishing classifications, users, complaints, and recent records.

## How prediction works

The application combines a feature-count heuristic with several rule-based result groups called “Random Forest,” “SVM,” “Decision Tree,” and “Gradient Boosting” in the UI. **Those groups are heuristics in this code, not loaded trained models.**

A real optional **Naive Bayes / TF-IDF** component is attempted by loading these two files:

```text
models/vectorizer.pkl
models/model_1.pkl
```

If either file is missing or cannot be loaded, the app prints a `Model load error` and runs with heuristic-based results only. Other `.pkl` files, even if present in the `models` folder, are not loaded by the supplied `app.py`.

The overall prediction uses a vote of the available result groups. Its `confidence` and `risk_level` are application-calculated scores, **not independently calibrated probabilities of phishing**.

## Tech stack

- Python
- Flask (web server and HTML templates)
- SQLite (`phishing.db`)
- NumPy (imported in `app.py`)
- Python standard library (`sqlite3`, `pickle`, `re`, `hashlib`, `datetime`, `json`, `urllib.parse`, etc.)
- Pickle-based models (optional, if compatible model files are provided)

## Project structure

```text
phish_project/
├── app.py
├── templates/
│   ├── admin.html
│   ├── base.html
│   ├── forgot_password.html
│   ├── history.html
│   ├── home.html
│   ├── login.html
│   ├── register.html
│   ├── report_success.html
│   ├── report.html
│   ├── reset_password.html
│   └── result.html
├── models/
│   ├── vectorizer.pkl       # necessary for optional TF-IDF model
│   └── model_1.pkl          # necessary for optional NB model
├── phishing.db             # created automatically if missing
├── requirements.txt        # if supplied with the project
└── README.md
```

The template names above are referenced in the app or seen in the provided project screenshot. Your actual folder may also contain other model files.

## Setup (Windows PowerShell / VS Code)

Open a terminal in the **PhishGuard AI `phish_project`** folder, not in the separate `loan_approval_app` project.

1. **Create and activate a virtual environment:**

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks script activation, you can run the virtual environment's Python directly using `.\venv\Scripts\python.exe` instead.

2. **Install dependencies:**

   If `requirements.txt` is available:

   ```powershell
   python -m pip install -r requirements.txt
   ```

   Otherwise, the imports visible in this `app.py` require at least:

   ```powershell
   python -m pip install Flask numpy
   ```

   If you supply real serialized ML models, install their **matching training-time dependencies and versions**, which may include scikit-learn. These versions cannot be determined from `app.py` alone.

3. **Start the server:**

   ```powershell
   python app.py
   ```

4. **Open the site:** <http://127.0.0.1:5000>

5. **Stop the server:** press `Ctrl+C` in the terminal. To leave the environment, run `deactivate`.

## Usage

1. Visit the login page, or register a new account.
2. Sign in to reach the home page.
3. Enter a URL to analyze and review the result and highlighted risk indicators.
4. View your scan history or submit a complaint from the provided pages.
5. Admin users can access `/admin` for dashboard information.

## Database

`app.py` initializes a `phishing.db` SQLite file next to the code, with four tables:

- `users`: account details and admin status.
- `detections`: saved URLs, predictions, confidences, risk labels, and component information.
- `complaints`: URL reports and status.
- `password_resets`: one-time reset-token records.

**Privacy:** The database stores entered URLs and account-related information locally. Keep `phishing.db` private and do not upload it to a public repository.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `No module named 'flask'` | Activate this project's virtual environment, then run `python -m pip install Flask`. |
| `No module named 'numpy'` | Run `python -m pip install numpy` in the same environment. |
| `Model load error: ... vectorizer.pkl` | The optional model file is missing. Obtain the matching trained model and vectorizer from the project/training workflow; do not rename an unrelated `.pkl` file. |
| `Model load error: ... model_1.pkl` | The optional Naive Bayes model is missing. Both it and the vectorizer must match one another. |
| `TemplateNotFound` | Check that the required `.html` files exist under `templates/`. |
| Another server is using port 5000 | Stop that server or change the development port in `app.py`. |

## Security limitations and improvements

**The supplied code is for local development, not safe to deploy as-is.** Before any public deployment:

- Replace the **hard-coded Flask secret key** with a strong secret from an environment variable.
- Remove the **default admin account with a predictable password**, and set up secure administrator provisioning.
- Replace bare SHA-256 password hashes with a password hashing scheme designed for passwords, such as Argon2 or scrypt.
- Disable `debug=True` in deployed environments and use a production-ready serving setup.
- Add CSRF protection, robust input validation, rate limiting, and sensible access controls.
- Review the password-reset flow: the code creates a one-hour timestamp but does not enforce expiry when reading a token.
- Never load untrusted pickle files: deserialization can execute arbitrary code.
- Do not claim the HTTPS/SSL indicators are certificate checks: the implementation checks the URL scheme, not a site's certificate validity.

## Status

The provided `app.py` has a working Flask/SQLite application structure, but **model availability and trained-model accuracy were not verified**. The optional models must be supplied separately for the TF-IDF component to work.

## Publishing on GitHub

1. Save this file as **`README.md`** in the root of the `phish_project` repository, next to `app.py`.
2. Add a `.gitignore` file so secrets, local databases, and virtual environments are not uploaded. Suggested contents:

   ```gitignore
   venv/
   .venv/
   __pycache__/
   *.py[cod]
   .env
   .env.*
   phishing.db
   *.sqlite3
   .vscode/
   ```

3. Review any model `.pkl` files before committing. Only publish files you own and are allowed to share; avoid large binaries when unnecessary. Never load untrusted pickle files.
4. Upload your source code, the required `templates/` folder, a valid `requirements.txt`, and this README. **Do not upload** your local user database or credentials.
5. If using Git in the project directory:

   ```powershell
   git add README.md .gitignore app.py templates requirements.txt
   git commit -m "Add project README and setup documentation"
   git push
   ```

   These Git commands assume the folder is already an initialized Git repository and is connected to your GitHub remote. Review `git status` before committing.
