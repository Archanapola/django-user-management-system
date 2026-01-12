📌 Project Title

User Management System using Django

📄 Description

This project is a simple User Management System developed using Django as part of my internship task.
It allows users to add, view, and manage user records with name and email details through a web interface.
The application follows Django’s MVT architecture, uses SQLite as the database, and includes admin panel integration.

🚀 Features:

Add new users using a form
Display user data in a tabular format
Django Admin integration for managing users
Secure form handling with CSRF protection
Uses POST-Redirect-GET pattern to prevent duplicate submissions
Clean separation of templates, static files, and models

🛠️ Technologies Used:

Python
Django
HTML5
CSS3
SQLite
Django Admin

📂 Project Structure
user_management/
│
├── accounts/
│   ├── models.py
│   ├── views.py
│   ├── admin.py
│   ├── urls.py
│   ├── templates/
│   │   └── accounts/
│   │       └── index.html
│   └── static/
│       └── accounts/
│           └── styles.css
│
├── user_management/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
└── db.sqlite3

⚙️ How to Run the Project:

git clone https://github.com/your-username/django-user-management-system.git
cd django-user-management-system
python manage.py runserver


Open browser:
<img width="1180" height="628" alt="Screenshot from 2026-01-12 16-26-41" src="https://github.com/user-attachments/assets/4d8647d8-2611-44ab-ba14-bed1f2c5138a" />

http://127.0.0.1:8000/
