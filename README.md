Chat System 💬

A simple real-time PHP chat application with user authentication, private messaging, online/offline status tracking, and an admin management dashboard.

Features
User Features
User Registration
User Login & Logout
Private One-to-One Messaging
Online/Offline Status Tracking
User List Display
Real-Time Message Loading (AJAX)
Unread Message Counter
Last Message Preview
Admin Features
Secure Admin Login
Admin Dashboard
View All Users
View All Messages
Create New Admin Accounts
Delete Users
System Statistics
Total Users
Total Messages
Online Users
Technologies Used
PHP
MySQL
PDO Database Connection
AJAX
JavaScript
Bootstrap 5
Font Awesome
CSS3
Project Structure
chat_system/
│
├── ajax/
│   ├── get_messages.php
│   └── send_message.php
│
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── chat.js
│   └── uploads/
│
├── includes/
│   ├── db_connect.php
│   └── functions.php
│
├── index.php
├── chat.php
├── logout.php
├── admin_login.php
├── admin_dashboard.php
├── view_users.php
├── create_test_admin.php
├── fix_admin_simple.php
└── force_login.php
Database Setup

Create a database named:

CREATE DATABASE chat_system;
Users Table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    role ENUM('user','admin') DEFAULT 'user',
    avatar VARCHAR(255) DEFAULT NULL,
    online_status ENUM('online','offline') DEFAULT 'offline',
    last_seen TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Messages Table
CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sender_id INT NOT NULL,
    receiver_id INT NOT NULL,
    message TEXT NOT NULL,
    is_read TINYINT(1) DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (sender_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE CASCADE
);
Installation
1. Clone Repository
git clone https://github.com/yourusername/chat-system.git
2. Move Project

Copy the project folder into:

xampp/htdocs/

or

wamp/www/
3. Create Database

Create a MySQL database named:

chat_system

Import or create the tables shown above.

4. Configure Database Connection

Open:

includes/db_connect.php

Update credentials:

$host = 'localhost';
$dbname = 'chat_system';
$username = 'root';
$password = '';
5. Run Application

Start:

Apache
MySQL

Open:

http://localhost/chat_system
Default Workflow
User Workflow
Register an account.
Login to the system.
View available users.
Select a user.
Send and receive messages.
Logout when finished.
Admin Workflow
Login as admin.
Access Admin Dashboard.
Monitor users.
View conversations.
Manage accounts.
Review system statistics.
Screenshots

Add screenshots here:

screenshots/
├── login.png
├── register.png
├── chat.png
└── admin-dashboard.png

Example:

![Login Page](screenshots/login.png)
![Chat Page](screenshots/chat.png)
![Admin Dashboard](screenshots/admin-dashboard.png)
Security Features
Password Hashing using password_hash()
Password Verification using password_verify()
PDO Prepared Statements
Session-Based Authentication
Input Sanitization
Future Improvements
Group Chat
File Sharing
Image Messages
Voice Messages
User Profile Pictures
Typing Indicators
Message Search
Notifications
Dark Mode
WebSocket Real-Time Chat
