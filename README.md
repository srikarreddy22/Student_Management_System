# 🎓 Student Management System




# 📖 Overview

The **Student Management System** is a web-based application developed to simplify the management of student information and academic records.  

The project provides a centralized system where administrators can:
- Add new students
- Update student details
- Delete records
- View student information
- Manage academic data efficiently

The application is built using:
- **Spring Boot** for backend APIs
- **React + Vite** for frontend development
- **MySQL** for database management

The project follows a clean layered architecture for better scalability and maintainability.

---

# 🚀 Features

## 👨‍🎓 Student Management
- Add student records
- Update student information
- Delete student data
- View all students

## 🔍 Search & Filtering
- Search students by details
- Easy data retrieval
- Organized student records

## 🗄️ Database Integration
- MySQL database connectivity
- Persistent data storage
- Efficient CRUD operations

## 🌐 REST API Architecture
- Spring Boot REST APIs
- Structured backend services
- Layered application architecture

## 🎨 Responsive User Interface
- Modern React frontend
- Responsive layouts
- User-friendly navigation

---

# 🛠️ Technology Stack

## Frontend
| Technology | Purpose |
|---|---|
| React | User Interface |
| Vite | Build Tool |
| HTML/CSS | UI Design |
| JavaScript | Frontend Logic |

---

## Backend
| Technology | Purpose |
|---|---|
| Spring Boot | Backend Framework |
| Spring Web | REST APIs |
| Spring Data JPA | Database Operations |
| Maven | Dependency Management |

---

## Database
| Technology | Purpose |
|---|---|
| MySQL | Data Storage |

---

# 🏗️ System Architecture

```text
            ┌────────────────────┐
            │   React Frontend   │
            │   (Vite + React)   │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │ Spring Boot Backend│
            │    REST APIs       │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │     MySQL DB       │
            │ Student Records    │
            └────────────────────┘
```

---

# 📂 Project Structure

```bash
Student_Management_System/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── entity/
│   └── config/
│
├── pom.xml
└── README.md
```

---

# ⚙️ Prerequisites

Make sure the following tools are installed:

- **Node.js** v18+
- **Java JDK** v21+
- **MySQL Server**
- **Maven**

---

# 🔑 Database Configuration

Update the `application.properties` file inside the Spring Boot backend:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# 🛠️ Running the Application

## 1️⃣ Clone Repository

```bash
git clone https://github.com/srikarreddy22/Student_Management_System.git
```

---

## 2️⃣ Start Backend

```bash
cd backend

./mvnw spring-boot:run
```

Backend runs on:

```bash
http://localhost:8080
```

---

## 3️⃣ Start Frontend

```bash
cd frontend

npm install

npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# 🔄 Application Workflow

```text
User → React Frontend
      → Spring Boot REST APIs
          → MySQL Database
```

---

# 📌 Core Modules

## 👨‍🎓 Student Module
Handles:
- Student registration
- Updating student details
- Record deletion
- Viewing student data

---

## 🗄️ Database Module
Responsible for:
- Data persistence
- CRUD operations
- MySQL integration

---

## 🌐 API Layer
Provides:
- REST endpoints
- Backend communication
- Frontend integration

---

# 🔒 Security & Best Practices

- Layered Spring Boot architecture
- RESTful API design
- Proper database management
- Scalable backend structure

---

# 📈 Future Enhancements

- Authentication & Authorization
- Admin Dashboard
- Attendance Management
- Result Management
- Course Registration
- Email Notifications

---

# 🤝 Contributing

Contributions are welcome.

## Steps
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push changes
5. Open a Pull Request

---

# 👨‍💻 Author

### Srikar Reddy Goli


---

# ⭐ Support

If you found this project useful:

⭐ Star the repository  
🍴 Fork the project  
💡 Contribute improvements  

---

<div align="center">

### 💙 Simplifying Student Record Management

</div>
