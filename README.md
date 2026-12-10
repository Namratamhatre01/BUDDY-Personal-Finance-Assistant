# BUDDY-Personal-Finance-Assistant
# BUDDY – Personal Finance Assistant

BUDDY is a beginner-friendly personal finance web application built with Python and Flask. It helps users record income and expenses, view their available balance, and check whether a planned purchase fits their current balance.

## Features
- Add income and expense transactions.
- Categorise transactions.
- View total income, total expenses and available balance.
- Check the affordability of a planned purchase.
- Responsive dashboard layout.

## Technologies
- Python
- Flask
- HTML
- CSS
- JavaScript

## Project structure
```text
BUDDY-Personal-Finance-Assistant/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   └── index.html
└── static/
    ├── style.css
    └── script.js
```

## Run locally
1. Install Python 3.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment (recommended).
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Start the app:
   ```bash
   python app.py
   ```
6. Open `http://127.0.0.1:5000` in your browser.

## Important note
This is an educational starter project. Transactions are stored temporarily in application memory and will reset when the server restarts. It does not use a database, user accounts, encryption, or production-grade security. Do not enter real or sensitive financial information.

## Author
Namrata Ganesh Mhatre

