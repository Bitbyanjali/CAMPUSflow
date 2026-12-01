# CampusFlow — Student Life Management System

A full-stack web application designed to help students manage their academic activities, tasks, attendance, subjects, and placement journey in one place.

**Live Demo:** https://campusflow-ashy.vercel.app

**GitHub Repository:** https://github.com/Bitbyanjali/CAMPUSflow

---

## Overview

CampusFlow is a student-focused productivity platform that brings essential academic management tools together in a single dashboard. It helps students organise their daily tasks, monitor attendance, manage subjects, and track placement opportunities.

The application features a React-based frontend, a Node.js and Express backend, and MongoDB for data persistence.

## Screenshots

### Dashboard
![CampusFlow Dashboard](screenshots/dashboard.png)

### Task Management
![Task Management](screenshots/tasks.png)

### Subject Management
![Subject Management](screenshots/subjects.png)

### Attendance Tracking
![Attendance Tracking](screenshots/attendance.png)

### Placement Tracking
![Placement Tracking](screenshots/placement.png)

## Features

- **Dashboard:** Centralised overview of tasks, academic progress, and placement activities.
- **Task Management:** Track total, completed, pending, and upcoming tasks.
- **Subject Management:** Manage academic subjects and related information.
- **Attendance Tracking:** Monitor subject-wise attendance percentages.
- **Placement Tracking:** Keep track of company drives, applications, interviews, and selection status.
- **User Authentication:** JWT-based authentication with cookie handling.
- **Responsive Interface:** Access the application across different screen sizes.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| Styling | CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT), Cookies |
| Deployment | Vercel, Render |

## Project Structure

```text
CAMPUSFlow/
│
├── server/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── src/
│   ├── api/
│   ├── assets/
│   ├── components/
│   ├── context/
│   ├── data/
│   ├── pages/
│   ├── App.jsx
│   └── main.jsx
│
├── public/
├── package.json
└── README.md
```

*Note: The structure above is a simplified overview of the main project directories.*

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB Atlas account or a MongoDB database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Bitbyanjali/CAMPUSflow.git
```

### 2. Install frontend dependencies

```bash
cd CAMPUSflow
npm install
```

### 3. Install backend dependencies

```bash
cd server
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the `server` directory.

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_secure_jwt_secret
```

Configure the frontend API URL using a `.env` file in the project root:

```env
VITE_API_URL=http://localhost:5000
```

Never commit environment files or expose database credentials and JWT secrets publicly.

### 5. Run the application

Start the backend and frontend in separate terminals using the development scripts defined in their respective `package.json` files.

The frontend and backend should both be running for the full application to work locally.

## Deployment

CampusFlow is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB Atlas

The deployed frontend communicates with the backend through the configured production API URL.

## Future Enhancements

- Interactive Kanban task board.
- Advanced academic performance analytics.
- Timetable and calendar integration.
- Personalised notifications and reminders.
- Dark mode and improved customisation.
- Enhanced search, filtering, and productivity insights.

## Author

**Anjali Sinha**

B.Tech Computer Science Engineering — AI & ML

[GitHub](https://github.com/Bitbyanjali)

[LinkedIn](https://www.linkedin.com/)

---

*CampusFlow — Organise your academics. Track your progress. Stay ahead.*