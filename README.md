# AWS 3-Tier Application Deployment

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

## 📋 Project Overview

This project demonstrates a **manually deployed 3-tier architecture** on AWS for a web application where users can submit data, which is then stored in a backend database. The setup uses AWS native services without DevOps tools (Jenkins, Docker, Kubernetes).

### 🏗️ Architecture

![Architecture Diagram](architecture-diagram/architecture.png)

**Three Tiers:**
- **Presentation Tier (Frontend)** – AWS S3 (Static Website)
- **Application Tier (Backend)** – AWS EC2 (Node.js Application)
- **Database Tier** – AWS RDS (MySQL)

## ✨ Features

- ✅ User data submission via web form
- ✅ Secure data storage in RDS MySQL database
- ✅ VPC with public/private subnet isolation
- ✅ Security groups for traffic control
- ✅ Custom domain ready (Route 53)
- ✅ Complete manual AWS setup

## 🛠️ AWS Services Used

| Service | Purpose |
|---------|---------|
| **VPC** | Isolated network environment |
| **EC2** | Backend application server (Node.js) |
| **RDS** | MySQL database in private subnet |
| **S3** | Static website hosting |
| **Route 53** | DNS management (custom domain) |
| **IAM** | Access control and permissions |
| **Security Groups** | Firewall rules |

## 📁 Project Structure
├── frontend/
│ └── index.html # Frontend form with JavaScript
├── backend/
│ ├── app.js # Node.js Express application
│ └── package.json # Node.js dependencies
├── database/
│ └── schema.sql # Database schema
└── screenshots/ # Deployment screenshots

## 🚀 Deployment Steps

### 1. VPC & Networking Setup
- Created VPC with CIDR 10.0.0.0/16
- Configured public subnet for EC2
- Configured private subnet for RDS
- Set up Internet Gateway and route tables

### 2. Frontend - S3 Static Website
- Created S3 bucket with static hosting enabled
- Uploaded HTML/CSS/JavaScript files
- Configured bucket policy for public read access

### 3. Backend - EC2 Instance
- Launched Amazon Linux 2023 EC2 instance
- Installed Node.js runtime
- Deployed Express.js application
- Configured security groups

### 4. Database - RDS MySQL
- Created MySQL RDS instance in private subnet
- Configured security group to allow EC2 access only
- Created 'userdata' database and 'users' table

### 5. Connect Frontend to Backend
- Updated JavaScript fetch URL with EC2 public IP
- Tested API endpoints

### 6. Custom Domain (Optional)
- Registered domain through Route 53
- Created A records pointing to S3 bucket
- Configured www redirect

## 🔧 Backend API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/submit` | POST | Submit user data |

## 💻 Code Snippets

### Frontend Fetch Request
```javascript
const response = await fetch('http://<EC2-PUBLIC-IP>:3000/submit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, email })
});
Backend Node.js (Express)
app.post('/submit', (req, res) => {
    const { name, email } = req.body;
    const query = 'INSERT INTO users (name, email) VALUES (?, ?)';
    db.query(query, [name, email], (err, result) => {
        if (err) return res.status(500).json({ error: 'Database error' });
        res.json({ message: 'Data saved successfully' });
    });
});



## **Step 4: Create Database Schema File**

Create `database/schema.sql`:

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS userdata;
USE userdata;

-- Create users table
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sample query to verify data
-- SELECT * FROM users;

Create Deployment Guide
Create deployment-guide/step-by-step-instructions.md with your actual steps.

