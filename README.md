# Gym Management System

A web-based gym management system built with Node.js and Express. Handles member management, trainer assignments, equipment tracking, payments, and supplements.

## Features
- Member registration and login with session-based auth
- Manage trainers, equipment, and supplements
- Payment tracking
- Simple HTML frontend with dashboard

## Tech Stack
- **Backend:** Node.js, Express
- **Database:** MySQL
- **Frontend:** HTML, CSS

## Getting Started

```bash
npm install
node app.js
```

Open `http://localhost:3000` in your browser.

## Project Structure
```
gym-management-system/
├── app.js
├── db/database.js
├── routes/
│   ├── auth.js
│   ├── user.js
│   ├── trainer.js
│   ├── equipment.js
│   ├── payment.js
│   └── supplement.js
└── public/
    ├── index.html
    ├── login.html
    └── dashboard.html
```

## Requirements
- Node.js v18+
- MySQL running locally