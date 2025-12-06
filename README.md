# 💰 Expense Management Tracker

A secure and scalable Spring Boot application that helps users track and manage their daily expenses efficiently.  
It supports categorized spending, JWT-based authentication, pagination for large datasets, and detailed summaries.

---

## 🚀 Features

- 👤 **User Authentication & Authorization** using JWT
- 📊 **Track Expenses** by categories (Food, Travel, Utilities, etc.)
- 📑 **Advanced Filtering** by date range, category, and amount
- 🔁 **Pagination & Sorting** for optimized data retrieval
- 🔐 **Role-based access**
- 🛠️ **CRUD support** for both user and expense modules
- 🔍 **Insightful Summary APIs** (Monthly/Category-wise)
- 🧱 Built on **Layered Architecture**  
  `Controller → Service → Repository → Entity`

---

## 🧰 Tech Stack

| Layer | Technology |
|------|------------|
| Backend | Java, Spring Boot, Spring MVC |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL |
| Authentication | JWT (JSON Web Tokens) |
| Build Tool | Maven |
| Documentation | Swagger/OpenAPI |
| Testing | JUnit, Mockito |
| Tools | Postman, IntelliJ IDEA |

---

## 🏗️ Project Architecture
com.expensetracker
│── controller
│── service
│── service.impl
│── repository
│── entity
│── dto
│── exception
│── security
│── config
└── util

## 🔐 JWT Authentication Flow

1️⃣ User registers or logs in  
2️⃣ Server validates credentials  
3️⃣ JWT Token issued → Client stores it  
4️⃣ Token attached to every secured API request  
5️⃣ Server validates token → Grants access  

> 🔒 Refresh + Access tokens recommended for production

---

## 📡 API Endpoints (Example)

### User APIs
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Authenticate and get token |

### Expense APIs
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/expenses` | Add new expense |
| GET | `/api/expenses?page=0&size=5` | Get all expenses with pagination |
| GET | `/api/expenses/summary?month=09` | Monthly expense summary |
| GET | `/api/expenses/category/{name}` | Filter by category |
| PUT | `/api/expenses/{id}` | Update expense |
| DELETE | `/api/expenses/{id}` | Delete expense |

> 🟦 Full API documentation available via Swagger at:  
`http://localhost:8080/swagger-ui/index.html`

---

## 🖥️ Frontend (Optional UI)

Built using **Spring MVC + Thymeleaf / React (future enhancement)**

### 🔹 UI Pages

| Page | Purpose |
|--------|--------|
| Login Page | Token-based login |
| Expense Dashboard | View + filter expenses |
| Add Expense Form | Add transaction quickly |
| Analytics Page | Bar/Donut chart for category-wise stats |

2️⃣ Configure MySQL
CREATE DATABASE expense_db;


Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/expense_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

3️⃣ Run the App
mvn spring-boot:run

🧪 Testing
mvn test
Achieved 70%+ test coverage using JUnit + Mockito
