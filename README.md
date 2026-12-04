# Attendance Management System

## 📌 Project Overview

The **Attendance Management System** is a web-based application designed to simplify and automate the process of recording, managing, and monitoring student attendance.

The system provides an easy-to-use interface for administrators and faculty members to manage student records, mark attendance, and generate attendance reports. It reduces manual paperwork, minimizes errors, and improves attendance tracking efficiency.

## 🎯 Project Objectives

- Automate the student attendance management process.
- Maintain student and faculty information.
- Enable faculty to mark daily attendance.
- Track student attendance records.
- Generate attendance reports.
- Reduce manual work and human errors.
- Provide secure access through authentication.

## 🛠️ Technologies Used

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Bootstrap / Tailwind CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Authentication
- JSON Web Token (JWT)
- Bcrypt.js

### Development Tools
- Visual Studio Code
- Postman
- Git and GitHub
- MongoDB Compass

## ✨ Key Features

### 1. User Authentication
- Secure login and registration.
- Password encryption using Bcrypt.
- JWT-based authentication.
- Role-based access control.

### 2. Student Management
- Add new student details.
- View student information.
- Update student records.
- Delete student records.

### 3. Attendance Management
- Mark students as Present or Absent.
- Record attendance by date.
- View daily attendance.
- Update attendance records.
- Prevent duplicate attendance entries for the same student and date.

### 4. Attendance Reports
- View individual student attendance.
- Calculate attendance percentage.
- Generate daily attendance reports.
- Generate monthly attendance reports.
- Identify students with low attendance.

### 5. Dashboard
- Total number of students.
- Present students.
- Absent students.
- Overall attendance percentage.
- Attendance summary.

## 📂 Project Structure

```text
Attendance-Management-System/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── .env
│
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd Attendance-Management-System
```

### Step 2: Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend:

```bash
npm run dev
```

### Step 3: Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

### Step 4: Access the Application

Open the frontend URL displayed in your terminal, usually:

```text
http://localhost:5173
```

Backend API:

```text
http://localhost:5000
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | User login |
| GET | /api/students | Get all students |
| POST | /api/students | Add student |
| PUT | /api/students/:id | Update student |
| DELETE | /api/students/:id | Delete student |
| POST | /api/attendance | Mark attendance |
| GET | /api/attendance | Get attendance records |
| GET | /api/attendance/:id | Get attendance details |

*Note: These are proposed endpoint conventions. Adjust them to match your actual backend implementation.*

## 🗄️ Database Collections

### Users
- Name
- Email
- Password
- Role

### Students
- Student ID
- Name
- Department
- Year
- Email

### Attendance
- Student ID
- Date
- Status (Present / Absent)
- Recorded By

## 📊 Attendance Calculation

Attendance percentage is calculated using:

```text
Attendance Percentage =
(Present Days / Total Working Days) × 100
```

Example:

```text
Total Working Days = 100
Present Days = 85

Attendance Percentage = 85%
```

## 🔮 Future Enhancements

- QR code-based attendance marking.
- Face recognition attendance.
- Email notifications for low attendance.
- Export attendance reports to Excel and PDF.
- Mobile-friendly application.
- Advanced attendance analytics dashboard.


---

**Attendance Management System – Making Attendance Tracking Simple, Secure and Efficient.**
