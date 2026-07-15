# 🍔 Foodies - Online Food Ordering System

A modern **Flask-based Food Ordering Web Application** that allows users to browse food items, add them to a cart, place orders, and manage their profiles. The application provides a simple and responsive interface for an enjoyable online food ordering experience.

---

## 📌 Features

### 👤 User Authentication

* User Registration
* Secure Login & Logout
* Session-based Authentication
* Profile Management

### 🍕 Food Menu

* Browse food items
* Category-wise filtering
* Featured items on the homepage

### 🛒 Shopping Cart

* Add items to cart
* Update item quantities
* Remove items automatically when quantity reaches zero
* Cart item count badge

### 💳 Checkout

* Delivery details form
* Multiple payment method support
* Order summary
* Order confirmation page

### 📦 Order Management

* View previous orders
* Order history in profile
* Detailed ordered items

### 📞 Contact

* Contact page with feedback form

---

# 🛠️ Tech Stack

| Technology | Purpose                   |
| ---------- | ------------------------- |
| Python     | Programming Language      |
| Flask      | Web Framework             |
| SQLite     | Database                  |
| HTML5      | Frontend                  |
| CSS3       | Styling                   |
| Jinja2     | Template Engine           |
| JavaScript | Client-side Interactivity |

---

# 📂 Project Structure

```
foodies/
│
├── app.py
├── models.py
├── database.db
├── requirements.txt
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── menu.html
│   ├── cart.html
│   ├── checkout.html
│   ├── profile.html
│   ├── edit_profile.html
│   ├── login.html
│   ├── register.html
│   ├── contact.html
│   └── order_confirmation.html
│
└── README.md
```

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/foodies.git
cd foodies
```

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# 📸 Screens

* Home Page
* Menu
* Login
* Register
* Cart
* Checkout
* Order Confirmation
* User Profile

> Add screenshots inside a `screenshots/` folder and embed them here if desired.

---

# 📋 Database

The project uses **SQLite**.

Tables typically include:

* Users
* Food Items
* Cart
* Orders
* Order Items

The database is automatically initialized when the application starts.

---

# 🔒 Security

* Session-based authentication
* Password verification
* Login-required routes
* Flash messages for user feedback

> **Note:** For production deployments, use hashed passwords, enable CSRF protection, and store the Flask `SECRET_KEY` in environment variables.

---

# 🌟 Future Improvements

* Admin Dashboard
* Online Payment Gateway (Stripe/Razorpay)
* Email Notifications
* Food Search
* Favorites/Wishlist
* Coupons & Discounts
* Order Tracking
* Reviews & Ratings
* Responsive Mobile UI
* REST API

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

---

⭐ If you found this project useful, consider giving it a star on GitHub!
