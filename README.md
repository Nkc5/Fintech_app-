# Bharat Batuk Digital Gold Backend

A scalable Node.js backend powering the Bharat Batuk Digital Gold/Silver platform. The application integrates with digital gold providers, user KYC workflows, wallet management, gold/silver trading, redemption, payment processing, portfolio management, and customer onboarding.

---

## Overview

Bharat Batuk enables users to:

* Buy Digital Gold and Silver
* Sell Digital Gold and Silver
* View Portfolio Holdings
* Complete KYC Verification
* Manage Bank Accounts
* Redeem Gold Products
* Track Transactions & Passbooks
* Manage User Profiles and Preferences
* Receive Notifications and Communications

---

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* JWT Authentication
* Cookie Parser
* Session Management

### Integrations

* Augmont Digital Gold API
* Payment Gateway Integration
* SMS Services
* Email Services

### Storage & Uploads

* Multer
* File Upload APIs

### Background Jobs

* BullMQ
* Node Cron

### Utilities

* ExcelJS
* CSV Processing
* PDF Generation

---

## Key Features

### User Management

* User Registration
* Login & Authentication
* Logout
* User Profile Management
* User Preferences
* FCM Token Updates

### KYC & Verification

* PAN Verification
* Aadhaar Upload
* Aadhaar Back Upload
* KYC Verification
* User Document Management

### Digital Gold & Silver Trading

* Buy Gold
* Sell Gold
* Live Gold Rates
* Live Silver Rates
* Trade History
* Transaction Tracking

### Portfolio Management

* Holdings Overview
* Investment Summary
* Transaction Passbook
* Order History

### Banking

* Add Bank Account
* Update Bank Information
* Bank Verification

### Redemption

* Redeem Gold
* Product Redemption
* Redemption Order Tracking

### Communication

* Email Notifications
* SMS Notifications
* Activity Logs

### Administration

* Employee Management
* Audit Logs
* User Monitoring

---

## Project Structure

```text
├── controllers
│   ├── augmont_api
│   ├── customApi
│   └── p2p
│
├── routes
│   ├── augmontRoutes
│   ├── customRoutes
│   └── p2pRoutes
│
├── middlewares
├── models
├── services
├── utility
├── db
├── public
├── uploads
├── index.js
└── package.json
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Nkc5/Bharat_Batuk_digitalGold.git
cd Bharat_Batuk_digitalGold
```

### Install Dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000

MONGODB_URI=

JWT_SECRET=

AUGMONT_API_KEY=
AUGMONT_API_SECRET=

SMS_API_KEY=

EMAIL_USER=
EMAIL_PASSWORD=

PAYMENT_GATEWAY_KEY=
PAYMENT_GATEWAY_SECRET=
```

> Add all provider-specific credentials according to your deployment environment.

---

## Running the Application

### Development

```bash
npm run dev
```

### Start Server

```bash
npm start
```

Server:

```text
http://localhost:5000
```

---

## Main Modules

### Authentication

Handles:

* Registration
* Login
* Logout
* Token Validation

### KYC

Handles:

* Aadhaar Upload
* PAN Verification
* Identity Validation

### Augmont Integration

Supports:

* Product Listings
* Gold Rates
* Silver Rates
* Buy Orders
* Sell Orders
* Order History
* Portfolio
* Passbook
* Redemption

### Payments

Supports:

* Payment Processing
* Transaction Tracking
* Payment Verification

### Portfolio

Provides:

* Investment Summary
* Holdings
* Profit & Loss Insights

---

## Security Features

* JWT Based Authentication
* Protected Routes
* Middleware Authorization
* Input Validation
* Secure Session Handling

---

## API Architecture

```text
Client
   │
   ▼
Express Routes
   │
   ▼
Controllers
   │
   ▼
Services / External APIs
   │
   ├── MongoDB
   ├── Augmont
   ├── Payment Gateway
   ├── SMS Service
   └── Email Service
```

---

## Deployment

### Production Recommendations

* Nginx Reverse Proxy
* PM2 Process Manager
* MongoDB Atlas
* SSL Certificates
* Environment-Based Configuration

### PM2

```bash
pm2 start index.js --name bharat-batuk-backend
```

---

## Author

**Nitish Kumar**

Backend Engineer

### Technologies Used

Node.js | Express.js | MongoDB | JWT | Augmont API | BullMQ | Redis | AWS | Digital Gold Platform

---

## Disclaimer

This project integrates with third-party financial and digital gold/silver providers. All production deployments should use valid credentials, security reviews, and compliance checks before public release.
