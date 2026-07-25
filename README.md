<div align="center">
<img width="1192" height="248" alt="image" src="https://github.com/user-attachments/assets/10cdc9dc-5cf5-4560-8e49-276a037ba31a" />
</div>

<div align="center">

[![Stars](https://img.shields.io/github/stars/Beenish-Tasaffar/Attendance-Portal-DataBase-Project?style=for-the-badge&color=FFD700&label=Star%20this%20repo)](https://github.com/Beenish-Tasaffar/Attendance-Portal-DataBase-Project/stargazers)
[![Forks](https://img.shields.io/github/forks/Beenish-Tasaffar/Attendance-Portal-DataBase-Project?style=for-the-badge&color=blue)](https://github.com/Beenish-Tasaffar/Attendance-Portal-DataBase-Project/network/members)
[![Issues](https://img.shields.io/github/issues/Beenish-Tasaffar/Attendance-Portal-DataBase-Project?style=for-the-badge&color=orange)](https://github.com/Beenish-Tasaffar/Attendance-Portal-DataBase-Project/issues)
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](#license)

**If this project helped you, consider giving it a ⭐ — it really helps!**

</div>

---

## 📋 Overview

**Attendance Portal** is a full-stack database project that digitizes classroom attendance for a university/college setting. Teachers log in, pick a registered course and date, mark students **Present/Absent** in a spreadsheet-style grid, and the system automatically updates each student's running attendance percentage. Students can also submit leave requests that teachers can approve or reject, which is reflected live in the attendance grid.

The project was built as a **database systems project**, so the relational schema (`students`, `teachers`, `courses`, `attendance`, `leave_application`, `studentregisteredcourses`, `teacherregisteredcourses`, `department`, `login`) is the heart of the app — the React/Express layers exist to make that schema usable through a real UI.

---

## ✨ Features

- 🔐 **Teacher login** with session-based auth (`sessionStorage`)
- 🧑‍🏫 **Course & date picker** — only shows courses that haven't had attendance taken yet for the selected date
- ✅ **Bulk attendance marking** via an [AG Grid](https://www.ag-grid.com/) data table (checkbox select, inline status, color-coded attendance %)
- 📊 **Live attendance percentage** calculated from `studentregisteredcourses` vs. `teacherregisteredcourses` on every fetch
- 📝 **Leave requests** — student leave applications surface directly in the teacher's grid as a request-status indicator (Live / Approved / Rejected)
- 🗄️ **Transactional writes** — submitting attendance is wrapped in a MySQL transaction so present/absent counts and per-course class counts stay in sync
- 🧩 **Normalized relational schema** with dedicated join tables for many-to-many student↔course and teacher↔course relationships

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["🖥️ Client — React + Vite (port 5173)"]
        Login["Login Page"]
        Register["Register Page"]
        Portal["Attendance Portal / Dashboard\n(AG Grid table)"]
        Login --> Portal
        Register --> Login
    end

    subgraph Server["⚙️ Server — Node.js + Express (port 3000)"]
        AuthRoutes["/login  /register"]
        DashRoutes["/dashboard\n/dashboard/getStudents\n/dashboard/getTeacherRegisteredCourses"]
    end

    subgraph DB["🗄️ MySQL — air_attendance_portal_byted"]
        T1[(login)]
        T2[(teachers)]
        T3[(students)]
        T4[(courses)]
        T5[(department)]
        T6[(teacherregisteredcourses)]
        T7[(studentregisteredcourses)]
        T8[(attendance)]
        T9[(leave_application)]
    end

    Client -- "Axios HTTP requests (JSON)" --> Server
    AuthRoutes -- "SELECT / INSERT" --> T1
    DashRoutes -- "SELECT joins" --> T3
    DashRoutes -- "SELECT joins" --> T6
    DashRoutes -- "SELECT joins" --> T7
    DashRoutes -- "SELECT joins" --> T9
    DashRoutes -- "INSERT (transaction)" --> T8
    DashRoutes -- "UPDATE counters" --> T6
    DashRoutes -- "UPDATE counters" --> T7
    T2 -.belongs to.-> T5
    T4 -.belongs to.-> T5

    style Client fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style Server fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style DB fill:#fef9c3,stroke:#ca8a04,stroke-width:2px
```

**Request flow example — marking attendance:**

1. Teacher selects a course + date → client calls `GET /dashboard/getStudents` and `GET /dashboard/getTeacherRegisteredCourses`.
2. Server runs a joined query across `students`, `studentregisteredcourses`, `teacherregisteredcourses`, and `leave_application` to compute each student's live attendance % and leave status.
3. Teacher marks statuses in the AG Grid and submits → client calls `POST /dashboard` with an array of `{course_id, th_regId, isSelected, date, time, ...}` rows.
4. Server opens a MySQL **transaction**: bulk-inserts into `attendance`, increments `trc_totalClassesTaken` on `teacherregisteredcourses`, and increments `src_totalPresent` for students marked present — then commits (or rolls back on error).

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, React Router, Tailwind CSS, AG Grid (Community + Charts Enterprise), react-icons |
| Backend | Node.js, Express, body-parser, cors |
| Database | MySQL (via `mysql` driver) — schema also included as an Access `.accdb` model |
| HTTP client | Axios |

---

## 📁 Project Structure

```
Attendance-Portal-DataBase-Project/
├── client/                          # React + Vite front end
│   ├── src/
│   │   ├── Components/
│   │   │   ├── Login/                # Teacher login screen
│   │   │   ├── Register/             # Registration screen
│   │   │   └── Portal/               # Main dashboard (AG Grid attendance table)
│   │   └── App.jsx                   # Routes: "/", "/register", "/dashboard"
│   └── package.json
├── server/                          # Express API + MySQL access layer
│   ├── index.js                      # All routes + queries live here
│   └── package.json
├── 221775_221847_222679_DBProject_Attendance_Portal.sql   # Full DB schema + seed data
├── Attendance_Database_Model.accdb  # MS Access ER/data model
└── README.md
```

---

## 🗃️ Database Schema (high level)

| Table | Purpose |
|---|---|
| `students` / `teachers` | Core user records |
| `department` | Departments and deans |
| `courses` | Course catalog |
| `studentregisteredcourses` | Student ↔ Course enrollment + running present count |
| `teacherregisteredcourses` | Teacher ↔ Course assignment + classes taken |
| `attendance` | Per-session attendance records |
| `leave_application` | Student leave requests and their approval status |
| `login` | Teacher login credentials |

The full schema with sample data is in [`221775_221847_222679_DBProject_Attendance_Portal.sql`](./221775_221847_222679_DBProject_Attendance_Portal.sql).

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- MySQL Server (e.g. via XAMPP)

### 1. Clone the repo

```bash
git clone https://github.com/Beenish-Tasaffar/Attendance-Portal-DataBase-Project.git
cd Attendance-Portal-DataBase-Project
```

### 2. Set up the database

- Create a MySQL database named `air_attendance_portal_byted`
- Import the schema:

```bash
mysql -u root -p air_attendance_portal_byted < 221775_221847_222679_DBProject_Attendance_Portal.sql
```

> Update the connection credentials in `server/index.js` if your local MySQL user/password differ from the defaults (`root` / no password).

### 3. Install & run the server

```bash
cd server
npm install
node index.js
# Server listens on http://localhost:3000
```

### 4. Install & run the client

```bash
cd client
npm install
npm run dev
# Client runs on http://localhost:5173
```

### 5. Open the app

Navigate to `http://localhost:5173`, register/login as a teacher, and start marking attendance.

---

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/register` | Create a new teacher/login record |
| `POST` | `/login` | Authenticate a teacher, returns `th_regId` |
| `GET` | `/dashboard/getTeacherRegisteredCourses` | Courses a teacher can still take attendance for on a given date |
| `GET` | `/dashboard/getStudents` | Roster + live attendance % + leave status for a course/date |
| `POST` | `/dashboard` | Submit attendance for a batch of students (transactional) |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project currently has no explicit license file. Consider adding one (e.g. [MIT](https://choosealicense.com/licenses/mit/)) if you plan to open it up for external contributions.

---

<div align="center">

Made with 💙 for a Database Systems course project — don't forget to ⭐ **star this repo** if you found it useful!

</div>
