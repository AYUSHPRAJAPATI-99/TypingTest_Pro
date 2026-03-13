# TypingTest_Pro

TypingTest_Pro is a simple and interactive web application that helps users test and improve their typing speed and accuracy.
It also provides a **custom paragraph feature**, allowing users to add their own text and practice typing on it.

---

## 🚀 Features

*  Real-time typing test
*  Calculates typing speed (WPM)
*  Accuracy tracking
*  **Custom paragraph feature** – users can add their own text to practice
*  Instant feedback after completing the test
*  Clean and simple user interface

---

## 🛠️ Tech Stack

* **Backend:** Python / Django
* **Frontend:** HTML, CSS, JavaScript
* **Database:** SQLite

---

## 📂 Project Structure
```
TypingTest_Pro/
│
├── myvenv/                 # Virtual environment
│
├── testapp/                # Django app
│   ├── migrations/         # Database migration files
│   ├── templates/          # HTML templates
│   ├── __init__.py
│   ├── admin.py            # Admin configuration
│   ├── apps.py             # App configuration
│   ├── models.py           # Database models
│   ├── sitemaps.py         # Sitemap configuration
│   ├── story_data.py       # Story / typing data
│   ├── tests.py            # Unit tests
│   ├── urls.py             # App URL routes
│   └── views.py            # View logic
│
├── typing_project/         # Main Django project
│   ├── __pycache__/
│   ├── static/             # Static files (CSS, JS, images)
│   ├── __init__.py
│   ├── asgi.py             # ASGI configuration
│   ├── settings.py         # Project settings
│   ├── urls.py             # Main URL configuration
│   └── wsgi.py             # WSGI configuration
│
├── .env                    # Environment variables
├── .gitignore              # Git ignored files
├── db.sqlite3              # SQLite database
├── manage.py               # Django management script
├── README.md               # Project documentation
└── requirements.txt        # Python dependencies

```

## ⚙️ Installation

1. Clone the repository

```
git clone https://github.com/AYUSHPRAJAPATI-99/TypingTest_Pro.git
```

2. Go to the project directory

```
cd TypingTest_Pro
```

3. Create a virtual environment

```
python3 -m venv venv
source venv/bin/activate
```

4. Install dependencies

```
pip install -r requirements.txt
```

5. Run the development server

```
python manage.py runserver
```

---

## 🎯 Usage

* Start a typing test using the provided paragraph.
* Measure your **typing speed and accuracy**.
* Use the **custom paragraph option** to practice typing with your own text.

---

## 📌 Future Improvements

* User login and progress tracking
* Typing history statistics
* Leaderboard
* Multiple difficulty levels
  
---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is open source and available under the MIT License.
