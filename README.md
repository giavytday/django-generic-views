# Online Course Enrollment System

A modern Django web application that demonstrates the transition from Function-Based Views (FBVs) to **Class-Based Views (CBVs)** and **Generic Views**. This project was built as part of a cloud-based development lab to master efficient back-end architecture.

## 🚀 Features
- **Generic ListView**: Efficiently displays the top 10 most popular courses.
- **Generic DetailView**: Dynamically renders detailed information for specific courses using URL parameters.
- **Transactional Logic**: A custom `EnrollView` that handles POST requests to increment student enrollment safely.
- **Secure Configuration**: Implementation of `python-dotenv` to keep sensitive `SECRET_KEY` data out of the source code.

## 🛠️ Tech Stack
- **Framework:** Django 3.x / 4.x
- **Language:** Python 3.x
- **Security:** Dotenv for environment variables
- **Database:** SQLite (Local development)

## 🔧 Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/giavytday/django-generic-views.git