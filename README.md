# 🏢 Employee Productivity & Workload Monitoring Platform

> A full-stack web platform that gives managers real-time visibility into team performance, workload distribution, and productivity trends — with role-based dashboards for Admin, Manager, and Employee.

---

## 📌 The Problem It Solves

In most teams, managers have no clear picture of who is overloaded, who is underperforming, and why. Decisions get made on gut feel instead of data.

This platform changes that. It centralizes task tracking, workload analytics, and performance reporting into one system — so managers can make faster, fairer, and more informed decisions.

---

## ✨ Key Features

### 🔐 Role-Based Access Control
Three distinct user roles, each with tailored dashboards and permissions:

| Role | What They Can Do |
|------|-----------------|
| **Admin** | Manage users, assign roles, configure the system |
| **Manager** | View team workload, track task progress, generate reports |
| **Employee** | View personal tasks, track own progress, see performance metrics |

### 📊 Workload Distribution Analysis
- Visual breakdown of task load per employee
- Identify overloaded and underutilized team members at a glance
- Compare workload across departments or teams

### ✅ Task Progress Tracking
- Real-time status updates (To-Do → In Progress → Completed)
- Task assignment with deadlines and priority levels
- Manager-level view of all active tasks across the team

### 📈 Performance Analytics
- Individual and team productivity scores
- Trend analysis over time (weekly / monthly)
- Completion rate, on-time delivery rate, and workload balance metrics

### 📋 Reporting & Insights
- Exportable performance reports
- Actionable insights surfaced directly on the dashboard
- Filter by employee, time period, or task category

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Java |
| **Database** | MySQL via phpMyAdmin (WAMP Server) |
| **Frontend** | HTML, CSS, JavaScript |
| **Server** | WAMP Server (local) |
| **Build Tool** | Maven |

---

## 🚀 Getting Started

### Prerequisites
- [WAMP Server](https://www.wampserver.com/) installed and running
- Java JDK 8 or above
- Maven installed
- A modern web browser

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/your-username/employee-productivity-platform.git
cd employee-productivity-platform
```

**2. Set up the database**
- Start WAMP Server
- Open phpMyAdmin at `http://localhost/phpmyadmin`
- Create a new database: `employee_productivity_db`
- Import the SQL file:
```
/database/employee_productivity_db.sql
```

**3. Configure database connection**

Open the database config file and update your credentials:
```java
// src/main/java/config/DBConfig.java
DB_URL = "jdbc:mysql://localhost:3306/employee_productivity_db";
DB_USER = "root";
DB_PASSWORD = "your_password";
```

**4. Build and run the backend**
```bash
mvn clean install
mvn exec:java
```

**5. Launch the frontend**

Open `index.html` in your browser, or serve via WAMP's `www` directory:
```
C:/wamp64/www/employee-productivity-platform/index.html
```

---

## 🔑 Default Login Credentials (Demo)

| Role | Username | Password |
|------|----------|----------|
| Admin | `admin@demo.com` | `admin123` |
| Manager | `manager@demo.com` | `manager123` |
| Employee | `employee@demo.com` | `emp123` |

> ⚠️ Change these credentials before any production or public deployment.

---

## 📁 Project Structure

```
employee-productivity-platform/
│
├── src/
│   └── main/
│       └── java/
│           ├── config/          # Database configuration
│           ├── models/          # User, Task, Report models
│           ├── controllers/     # Business logic & API handlers
│           └── utils/           # Helper functions
│
├── frontend/
│   ├── index.html               # Landing / login page
│   ├── dashboard/
│   │   ├── admin.html           # Admin dashboard
│   │   ├── manager.html         # Manager dashboard
│   │   └── employee.html        # Employee dashboard
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── app.js
│
├── database/
│   └── employee_productivity_db.sql   # Full DB schema + seed data
│
├── pom.xml                      # Maven dependencies
└── README.md
```

---

## 📸 Screenshots

> *(Add screenshots of your dashboard, workload chart, and role views here)*

| Admin Panel | Manager Dashboard | Employee View |
|------------|-------------------|---------------|
| ![Admin](screenshots/admin.png) | ![Manager](screenshots/manager.png) | ![Employee](screenshots/employee.png) |

---

## 💡 Product Thinking Behind This

This wasn't just a technical exercise. The platform was designed around a real management problem:

- **Managers lack visibility** → solved with a centralized dashboard
- **Workload is unevenly distributed** → solved with distribution analytics
- **Performance reviews are subjective** → solved with data-backed reporting
- **Access control is often missing** → solved with three-tier role system

Every feature maps to a real pain point in team management.

---

## 🔭 Future Improvements

- [ ] Email/SMS notifications for task deadlines
- [ ] AI-based workload prediction and auto-assignment suggestions
- [ ] Mobile-responsive design
- [ ] Integration with Slack or Microsoft Teams
- [ ] Export reports as PDF

---


---

*Built as part of a product + data exploration into workforce analytics and team performance management.*
