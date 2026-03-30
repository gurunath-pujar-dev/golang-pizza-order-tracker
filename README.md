# Pizza-Order-Tracker

A web application that helps users track their pizza order status and admin to update the order status in real time.


https://github.com/user-attachments/assets/613cd7ce-b724-4c41-83bc-38702a917d0a


---

## ✨ Features

Customer Features:

- Order form with dynamic pizza selection
- Real-time order tracking page with status visualization
- Automatic updates when order status changes

Admin Features:

- Login with bcrypt password hashing
- Dashboard showing all orders
- Update order status with real-time notifications
- Delete orders

---

## 🛠 Tech Stack

- Gin - Fast HTTP web framework
- GORM - Database ORM with SQLite
- Gin Sessions - GORM-backed session storage
- Server-Sent Events - Real-time push notifications
- Tailwind CSS - Styling (via CDN)

---


## ⚙️ Execution steps:

Clone & Install dependencies:

```bash
git clone https://github.com/gurunath-pujar-dev/golang-pizza-order-tracker.git
cd golang-pizza-order-tracker
go mod tidy
```
Add new 'data' folder

Now insert the admin user into the database (replace with your generated bcrypt hash):
```bash
sqlite3 data/orders.db 'INSERT INTO users (id, username, password) VALUES ("admin-user", "admin", "<bcrypt-pwd-generator>");
```

Run command:
```bash
go run ./cmd/*.go
```

---

##  Usage

Access the Order page at: http://localhost:8080 <br>
Access the Admin page at: http://localhost:8080/login

---


