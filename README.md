# Password-Analyzer
# 🔐 PassGuardSec — Password Strength Analyzer

> A cybersecurity-grade password analysis web application built with **Flask**.


## 📸 Preview

> A dark-themed cybersecurity tool that evaluates password strength in real time, calculates entropy, estimates crack time, and generates secure passwords.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔢 **Strength Scoring** | 0–100 score based on 9 security criteria |
| 📊 **Entropy Calculation** | Shannon entropy in bits based on character set |
| ⏱ **Crack Time Estimation** | Simulates 1 billion guesses/second (GPU brute-force) |
| 🔑 **SHA-256 Hashing** | Password hashed locally for breach-list comparison |
| 🚫 **Compromised Password Check** | Checks against known-bad password hashes |
| ⚠️ **Common Password Detection** | Blocks top commonly used passwords |
| 🔍 **Pattern Detection** | Catches repeated chars (`aaa`), sequences (`123`), keyboard walks (`qwerty`) |
| 🎲 **Strong Password Generator** | Cryptographically secure via `random.SystemRandom()` |
| ⚡ **Real-Time Analysis** | Debounced 250ms — instant feedback as you type |

---

## 🛡️ Cybersecurity Concepts Covered

- **Shannon Entropy** — measures unpredictability based on character set size × password length
- **Brute-force Crack Time** — calculated as `2^entropy / guesses_per_second`
- **SHA-256 Hashing** — one-way cryptographic hash used for breach detection (similar to HaveIBeenPwned's k-anonymity model)
- **Pattern Detection** — sequential, repeated, and keyboard-walk patterns significantly reduce effective entropy
- **Password Complexity** — character set size × length = key space size
- **Zero Plain-Text Transmission** — passwords are never sent or stored; only hashes are compared

---

## 🗂️ Project Structure

```
password-analyzer/
├── app.py                  # Flask backend — all analysis & API logic
├── requirements.txt        # Python dependencies
├── README.md
├── templates/
│   └── index.html          # Single-page UI
└── static/
    ├── css/
    │   └── style.css       # Dark cybersecurity theme
    └── js/
        └── main.js         # Real-time fetch + UI rendering
```

---

## ⚙️ Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/password-analyzer.git
cd password-analyzer

# 2. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

---

## 🌐 Deploy on PythonAnywhere

1. Upload the project ZIP via **Files** tab
2. Open a **Bash console** and run:
```bash
unzip password-analyzer.zip
cd password-analyzer
pip install flask --user
```
3. Go to **Web** tab → **Add a new web app** → Flask → Python 3.13
4. Set source file path:
```
/home/YOUR_USERNAME/password-analyzer/app.py
```
5. Update the WSGI file:
```python
import sys
sys.path.insert(0, '/home/YOUR_USERNAME/password-analyzer')
from app import app as application
```
6. Click **Reload** → visit `https://YOUR_USERNAME.pythonanywhere.com`

---

## 🔌 API Endpoints

### `POST /api/analyze`
Analyze a password and return a full security report.

**Request:**
```json
{ "password": "MyP@ssw0rd!" }
```

**Response:**
```json
{
  "score": 72,
  "strength": "Moderate",
  "color": "moderate",
  "entropy": 65.5,
  "crack_time": "3 years",
  "sha256": "abc123...",
  "length": 11,
  "criteria": [
    { "label": "At least 12 characters", "passed": false },
    { "label": "Uppercase letter (A–Z)", "passed": true }
  ],
  "suggestions": ["Use at least 12 characters — longer is stronger."]
}
```

### `GET /api/generate?length=16`
Generate a cryptographically strong password.

**Response:**
```json
{ "password": "Xk#9mP2@nQr$vL8!" }
```

---

## 📋 Security Checklist (9 Criteria)

- ✅ At least 12 characters
- ✅ Uppercase letter (A–Z)
- ✅ Lowercase letter (a–z)
- ✅ Number (0–9)
- ✅ Special character (`!@#$%^&*...`)
- ✅ No repeated characters (e.g. `aaa`)
- ✅ No sequential patterns (e.g. `123`, `abc`)
- ✅ Not a common password
- ✅ Not previously compromised

---

## 🧰 Tech Stack

- **Backend:** Python 3.13, Flask 3.0
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (no frameworks)
- **Cryptography:** `hashlib` (SHA-256), `random.SystemRandom()`
- **Hosting:** PythonAnywhere (free tier)

---

## 📚 Learning Outcomes

This project was built as part of the **Thiranex Skill Development** program to learn:
- Password security and cryptographic hashing
- Shannon entropy and brute-force attack modeling
- Flask REST API development
- Real-time UI with debounced fetch calls
- Secure web app deployment

---
website link- https://Gtt.pythonanywhere.com
