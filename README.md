# Attendance App with Email Notifications 📧

A simple Python-based desktop application for managing student attendance with automated email notifications.

## 💡 Features

- 📋 Mark attendance for students  
- 📊 Export attendance data  
- 📧 Automatically send emails for absentees  
- 🖥️ GUI built with Tkinter  
- 🔐 Admin authentication  

## 🛠️ Tech Stack

- Python  
- Tkinter (for GUI)  
- smtplib (for email notifications)  
- CSV (for data handling)  

## 🧪 Setup Instructions

1. Clone the repository:

   ```bash
   git clone https://github.com/S-i-m-a/Attendance-app-with-email.git
   cd Attendance-app-with-email
Create a virtual environment (optional but recommended):

bash
Copy
Edit
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install the required packages:

bash
Copy
Edit
pip install -r requirements.txt
Run the app:

bash
Copy
Edit
python attendanceapp/main.py
🔐 Email Configuration
To use the email feature:

Open attendanceapp/email_config.py (or wherever applicable)

Set your email and app password

⚠️ Use an app password instead of your real email password (especially with Gmail)

📂 Folder Structure
css
Copy
Edit
attendanceapp/
├── main.py
├── gui/
├── utils/
├── data/
├── email_config.py
.gitignore
requirements.txt
