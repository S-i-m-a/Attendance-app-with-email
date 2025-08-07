# AttendanceAppWithEmail

A PHP-based attendance management system with email notification capability. This app allows faculty to log in, mark student attendance, manage records, and send email updates.

---

## 🧾 Features

- Faculty login/logout
- Attendance marking
- MySQL database storage
- Email notifications
- AJAX support
- CSV attendance report export

---

## 🧰 Requirements (Download & Install First)

Make sure you have the following tools installed on your system:

### ✅ 1. [XAMPP](https://www.apachefriends.org/index.html)
- Used for running Apache server and MySQL locally

### ✅ 2. [Git](https://git-scm.com/downloads)
- Used to clone the project from GitHub

### ✅ 3. A Code Editor (Recommended: [VS Code](https://code.visualstudio.com/Download))
- To edit and run the project files

### ✅ 4. Web Browser (e.g., Chrome or Firefox)

### ✅ 5. (Optional) [Composer](https://getcomposer.org/)
- If you want to manage PHP packages like PHPMailer via Composer

---

## 📦 How to Set Up

### 🔁 Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AttendanceAppWithEmail.git
```

Or download the ZIP and extract manually to:

```
C:\xampp\htdocs\AttendanceAppWithEmail
```

### 🔁 Step 2: Start XAMPP

- Open **XAMPP Control Panel**
- Start **Apache** and **MySQL**

### 🔁 Step 3: Set Up Database

1. Open [http://localhost/phpmyadmin](http://localhost/phpmyadmin)  
2. Create a new database (e.g., `attendance_db`)
3. Import tables:
   - Run the `createtables.php` script OR manually create tables based on `database/createtables.php`

---

## ⚙️ Configuration

### 📁 Edit `database/database.php` to match your database credentials:

```php
private $host = "localhost";
private $user = "root";
private $pass = "";
private $dbname = "attendance_db";
```

---

## 📧 Email Setup

Using PHP's built-in `mail()` function (as in `email.php`).

Make sure your SMTP is configured correctly in `php.ini` for sending emails.

```php
$to = "rcbatfb@gmail.com";
$subject = "PHP mail() check";
$msg = "Hello world!\nMy first email through PHP mail function";
$msg = wordwrap($msg, 70);
$headers = "From: your_email@example.com";
mail($to, $subject, $msg, $headers);
```

---

## ▶️ Running the Project

Once everything is set:

1. Go to your browser
2. Open:  
```
http://localhost/AttendanceAppWithEmail/attendanceapp/login.php
```

---

## 📤 Export Report

- After marking attendance, a `report.csv` file is generated
- Can be used for records or printing

---

## 📄 Project Structure

```
AttendanceAppWithEmail/
├── attendanceapp/
│   ├── ajaxhandler/
│   ├── css/
│   ├── database/
│   ├── js/
│   ├── attendance.php
│   ├── email.php
│   └── login.php
├── report.csv
├── venv/           # optional virtual environment
└── README.md
```

---

## 💡 To-Do / Enhancements

- ✅ Add admin dashboard
- ✅ Add student registration panel
- ✅ Improve email formatting
- ✅ Deploy online (using services like InfinityFree or 000WebHost)

---

## 🧑‍💻 Author

**Sima Pandit**

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

---
