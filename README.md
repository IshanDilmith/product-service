# 🛒 Product Management Service – DevOps Lab 03

## 📌 Project Description

This project is a Spring Boot microservice developed for DevOps Lab 03 at SLIIT.  
It provides a RESTful API for managing product information, allowing users to create, view, and delete products.

The application uses an H2 in-memory database for temporary data storage and includes Swagger UI for easy API testing and documentation.

---

## 🛠️ Technologies Used

- Java 17  
- Spring Boot  
- Spring Web  
- Spring Data JPA  
- H2 In-Memory Database  
- Springdoc OpenAPI (Swagger UI)  
- Maven  
- Git & GitHub  

---

## 🚀 Features

The following functionalities are implemented:

- Create a new product  
- View all products  
- View a product by its ID  
- Delete a product by its ID  
- Test APIs using Swagger UI  
- View database records using H2 Console  

---

## 📂 Project Structure

```
product-service
│
├── src
│   ├── main
│   │   ├── java/com/sliit/product_service
│   │   │   ├── controller
│   │   │   │   └── ProductController.java
│   │   │   ├── entity
│   │   │   │   └── Product.java
│   │   │   ├── repository
│   │   │   │   └── ProductRepository.java
│   │   │   └── ProductServiceApplication.java
│   │   └── resources
│   │       └── application.properties
│   │
│   └── test
│       └── ProductServiceApplicationTests.java
│
├── pom.xml
├── README.md
```

---

## ⚙️ How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/product-service.git
```

### Step 2: Navigate into the project folder

```bash
cd product-service
```

### Step 3: Run the application

```bash
mvn spring-boot:run
```

The application will start on:

```
http://localhost:8080
```

---

## 📖 Swagger API Documentation

Swagger UI allows you to test the REST API endpoints.

Open in browser:

```
http://localhost:8080/swagger-ui/index.html
```

---

## 🗄️ H2 Database Console

Access the H2 database console using:

```
http://localhost:8080/h2-console
```

Database configuration:

- JDBC URL: `jdbc:h2:mem:productdb`
- Username: `sa`
- Password: (empty or configured password)

Example SQL query:

```sql
SELECT * FROM PRODUCTS;
```

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/products | Create a new product |
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get product by ID |
| DELETE | /api/products/{id} | Delete product |

---

## 📝 Example Request Body

```json
{
  "name": "Laptop",
  "price": 120000
}
```

---

## 🎯 Lab Objectives Completed

- Created a Spring Boot application using Spring Initializr  
- Implemented REST API endpoints  
- Integrated H2 in-memory database  
- Added Swagger for API documentation  
- Tested CRUD operations successfully  

---

## 👨‍💻 Author
IT22137364
Y. I. D Thilakarathna
SLIIT – DevOps Lab 03

