# recipes-app
# 🍽️ Meal Buddy - Food Ordering Web Application

Meal Buddy is a Django-based web application that allows users to browse restaurants, view menus, add items to cart, and place orders with integrated payment support using Razorpay.

---

## 🚀 Features

- 👤 User Authentication (Signup / Signin)
- 🏪 Restaurant Management (Admin)
- 📋 Menu Viewing
- 🛒 Add to Cart System
- 💳 Checkout with Razorpay Payment Integration
- 📦 Order Management
- 🧑‍💼 Admin Dashboard

---

## 🛠️ Tech Stack

- **Backend:** Django (Python)
- **Frontend:** HTML, CSS, Bootstrap
- **Database:** SQLite (default)
- **Payment Gateway:** Razorpay

---

## 📁 Project Structure
recipes-main/
│
├── delivery/ # Main app
│ ├── migrations/
│ ├── templates/
│ ├── models.py
│ ├── views.py
│ ├── urls.py
│
├── meal_buddy/ # Project settings
│ ├── settings.py
│ ├── urls.py
│
├── manage.py

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/codebyAnil92/recipes-app.git
cd recipes
conda create -n recipe-app python=3.10 -y
conda activate recipe-app
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install django razorpay
meal_buddy/settings.py
RAZORPAY_KEY_ID = "your_key_id"
RAZORPAY_KEY_SECRET = "your_secret_key"
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
http://127.0.0.1:8000/