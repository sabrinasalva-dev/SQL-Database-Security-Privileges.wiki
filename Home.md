# SQL Database Security & Privileges Demo

This repository demonstrates a basic implementation of user management, permission control, and security best practices in a MySQL database. 

## 📂 Files

- **SQLdatabase_security.sql**  
  Contains SQL commands to:
  - Create and remove users
  - Create a new database and tables
  - Assign privileges to different users
  - Create views and stored procedures with specific access levels

## 📌 Main Features

- Granular `GRANT` privileges (SELECT, INSERT, UPDATE on specific columns)
- Views to control data exposure
- Stored procedures with controlled execution rights
- Temporary table permissions
- Example of `WITH GRANT OPTION` usage

## ⚙️ How to Use

1. Clone this repository.
2. Open your MySQL client.
3. Execute the `SQLdatabase_security.sql` file:
   ```bash
   mysql -u root -p < SQLdatabase_security.sql

