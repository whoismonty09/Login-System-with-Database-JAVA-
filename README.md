# 🔐 Day 33 – Login System with Database (Java JDBC)

A Java-based Login System that authenticates users using a MySQL database.  
This project demonstrates secure authentication and basic JDBC operations such as connecting to a database, validating user credentials, and handling login success or failure.

---

## 📌 Features

- 👤 User Login with username and password  
- 🔐 Authentication using database records  
- 🗄️ MySQL database integration  
- ⚠️ Invalid login handling  
- 🧠 Demonstrates JDBC security basics  
- 📄 Console-based application  

---

## 🛠️ Concepts Used

- Java JDBC  
- Database Connectivity  
- Authentication Logic  
- PreparedStatement (for security)  
- Exception Handling  
- OOP Concepts  

---

## 🗃️ Database Setup

Create a database and table:

```sql
CREATE DATABASE login_db;

USE login_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(50)
);

INSERT INTO users (username, password) VALUES ('admin', '1234');
