# AI Phishing Detection (PhishVision)

An AI-powered web application that detects phishing websites using machine learning, built with Python and Flask. The user submits a URL and the system analyses it and reports whether it is **safe** or **phishing**, with an explanation of the result.

> Semester Project, KFUEIT

## Project Documentation

The complete project documentation is available in PDF format.

📄 [Download PhishVision Project Documentation (PDF)](docs/PhishVision_Project_Documentation.pdf)

## Table of Contents
1. [Features](#features)
2. [Technologies Used](#technologies-used)
3. [Project Structure](#project-structure)
4. [Installation and Setup Guide](#installation-and-setup-guide)
5. [How to Use](#how-to-use)
6. [How It Works](#how-it-works)
7. [Testing Examples](#testing-examples)
8. [Troubleshooting](#troubleshooting)
9. [Developed By](#developed-by)



## Features
- **URL scanning:** detects phishing URLs using a trained Random Forest model
- **Email scanning:** analyses email text with a separate ML model (TF-IDF vectorizer) and extracts and scans every link inside the email
- **Trusted-domain verification:** allowlist of 1000+ known legitimate domains, with genuine-subdomain checks
- **Lookalike domain detection:** flags brand impersonation such as `paypa1` or `amaz0n`
- **Threat intelligence:** checks URLs against the URLhaus malicious-URL database
- **Explainable results:** every scan shows risk level (Low, Medium, High), phishing probability and the reasons behind the decision
- **User accounts:** registration, login, logout and editable profile with profile picture upload
- **Dashboard and analytics:** daily scan statistics, URL vs email comparison and detection distribution charts (Matplotlib)
- **Scan history:** every user can review their past scans
- Web interface built with Flask templates (HTML, CSS, JavaScript) and SQLite database

## Technologies Used
| Area | Tools |
|------|-------|
| Language | Python 3 |
| Web framework | Flask |
| Machine learning | scikit-learn, imbalanced-learn, SHAP, pandas, NumPy, SciPy |
| URL / web analysis | tldextract, python-whois, BeautifulSoup4, requests |
| Visualisation | Matplotlib |
| Images | Pillow, pillow-avif-plugin |
| Configuration | python-dotenv |
| Frontend | HTML, CSS, JavaScript (Jinja2 templates) |

## Project Structure
```
AI_Phishing_Detection/
├── app.py               # Main Flask application
├── requirements.txt     # Python dependencies
├── .env.example         # Example environment settings
├── .gitignore
├── src/                 # Source code and ML logic
├── models/              # Trained ML models
├── datasets/            # Datasets used for training
├── database/            # Database files
├── results/             # Generated results and charts
├── templates/           # HTML pages
└── static/              # CSS, JS and images
```

## Installation and Setup Guide

### Prerequisites
- Python 3.11 or newer (download from https://www.python.org/downloads/ and tick **"Add python.exe to PATH"** during installation)
- Git (optional) from https://git-scm.com/

### Steps (Windows)
1. **Get the project**
   ```
   git clone https://github.com/Amna-shafique-01/AI-Phishing-Detection.git
   cd AI-Phishing-Detection
   ```
   Or click **Code, Download ZIP** on GitHub, extract it and open the folder.

2. **Create a virtual environment**
   ```
   python -m venv venv
   venv\Scripts\activate
   ```
   `(venv)` should now appear at the start of the command line.

3. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```
   If you see `ModuleNotFoundError` for any of these, install them too:
   ```
   pip install pillow pillow-avif-plugin matplotlib python-dotenv
   ```

4. **Set up environment settings**
   Copy `.env.example` to `.env` and fill in your own values:
   ```
   URLHAUS_API_KEY=your_key_here
   ```
   A free URLhaus API key can be obtained from https://auth.abuse.ch/ (abuse.ch). Never share or commit your real `.env` file.

5. **Run the application**
   ```
   python app.py
   ```

6. **Open in browser**
   Go to http://127.0.0.1:5000

To stop the app, press `Ctrl + C` in the terminal.

### Steps (Linux / macOS)
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

## How to Use
1. Open http://127.0.0.1:5000 in your browser.
2. Enter the URL you want to check.
3. Submit it and wait for the analysis.
4. View the result (**Safe** or **Phishing**) along with the explanation of the factors behind the prediction.

## How It Works
1. The user submits a URL through the web interface.
2. The system first checks the domain against the trusted-domain list.
3. Features are extracted from the URL and domain (structure, length, special characters, domain age and registration details, page content, and similar signals).
4. The trained machine learning models predict whether the URL is legitimate or phishing.
5. SHAP is used to explain which features pushed the prediction one way or the other.
6. The result is shown to the user and saved in the database.

## Testing Examples
These are fake example patterns for testing only. **Do not open them in a browser; paste them into the app's input box.**

| URL | Expected |
|-----|----------|
| `http://paypal-secure-login.verify-account.xyz/signin` | Phishing |
| `http://secure-update.amaz0n-support.com/account/confirm` | Phishing |
| `https://www.google.com` | Safe |
| `https://github.com` | Safe |

## Troubleshooting
| Problem | Solution |
|---------|----------|
| `python` is not recognized | Reinstall Python and tick "Add python.exe to PATH", then open a new terminal |
| `ModuleNotFoundError: No module named 'xyz'` | Run `pip install xyz` |
| Port 5000 already in use | Close the other app using it, or change the port in `app.py` |
| scikit-learn version warning | Safe to ignore in most cases |

## Developed By

**Amna Shafique**
Roll No: INFT242101039
Khwaja Fareed University of Engineering and Information Technology (KFUEIT)
GitHub: https://github.com/Amna-shafique-01
LinkedIn: `https://www.linkedin.com/in/amna-shafique-812335456?utm_source=share_via&utm_content=profile&utm_medium=member_android`

*Signed: Amna Shafique, December 2026*

---
This project was developed for educational purposes as a semester project.
