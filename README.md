# Cloud E-Commerce Application

A full-stack e-commerce platform built using React, TypeScript, Node.js, Express.js, and MySQL. The application supports user authentication, product browsing, shopping cart management, and order placement. The project is deployed on AWS EC2 using Nginx as a reverse proxy and PM2 for process management.

---

## Features

### Authentication

* User Registration
* User Login
* JWT Authentication
* Password Hashing using bcrypt

### Product Management

* Product Listing
* Product Details Page
* Product Search and Filtering

### Shopping Cart

* Add to Cart
* Remove from Cart
* Update Quantity

### Order Management

* Place Orders
* View Order History

### Cloud Deployment

* AWS EC2 Hosting
* Elastic IP Configuration
* Nginx Reverse Proxy
* PM2 Process Management

---

## Technology Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* React Router

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcrypt

### Database

* MySQL
* mysql2

### Cloud & Deployment

* AWS EC2
* Elastic IP
* Nginx
* PM2
* Ubuntu Linux

---

## Project Structure

```text
cloud_ecommerce/
│
├── be/                     # Express Backend
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── fe/                     # React Frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── deployment/
│   ├── nginx.conf
│   └── deployment-steps.md
│
└── README.md
```

---

## Architecture

```text
User Browser
      ↓
Elastic IP
      ↓
AWS EC2
      ↓
Nginx Reverse Proxy
      ↓
React Frontend
      ↓
/api
      ↓
Express.js Backend
      ↓
MySQL Database
```

---

## Request Flow

```text
Browser
   ↓
Nginx
   ↓
React Frontend
   ↓
API Request
   ↓
Express.js
   ↓
MySQL
   ↓
JSON Response
   ↓
React UI Update
```

---

## Local Setup

### Clone Repository

```bash
git clone https://github.com/Anusha-S-H/cloud_ecommerce.git
```

### Backend Setup

```bash
cd be

npm install

npm start
```

Backend runs on:

```text
http://localhost:5000
```

---

### Frontend Setup

```bash
cd fe

npm install

npm run dev
```

Frontend runs on:

```text
http://localhost:8080
```

---

## Environment Variables

### Backend (.env)

```env
PORT=5000

DB_HOST=localhost
DB_USER=ecommerce_user
DB_PASSWORD=your_password
DB_NAME=ecommerce

JWT_SECRET=your_secret_key
```

### Frontend (.env)

```env
VITE_API_URL=/api
```

---

## AWS Services Used

### Amazon EC2

Used to host:

* React Frontend
* Express Backend
* MySQL Database
* Nginx

### Elastic IP

Provides a permanent public IP address.

### Security Groups

Configured firewall rules for:

```text
22   SSH
80   HTTP
5000 Backend API
```

### EBS

Provides persistent storage for:

* Application files
* Database data
* Logs

---

## Deployment Highlights

* Deployed full-stack application on AWS EC2
* Configured Nginx as a reverse proxy
* Implemented PM2 process management
* Configured Elastic IP for a stable public endpoint
* Managed environment variables securely
* Migrated MySQL database to cloud environment
* Resolved CORS and reverse proxy routing issues

---

## Key Learning Outcomes

* Full-Stack Development
* REST API Design
* JWT Authentication
* MySQL Integration
* Linux Server Administration
* AWS EC2 Deployment
* Nginx Reverse Proxy Configuration
* Cloud Networking Concepts
* PM2 Process Management
* Production Debugging

---

## Future Improvements

* Amazon RDS for managed database hosting
* Amazon S3 for static asset storage
* HTTPS using SSL/TLS certificates
* CI/CD using GitHub Actions
* Docker Containerization
* Load Balancer and Auto Scaling
* Monitoring and Logging

```
```
