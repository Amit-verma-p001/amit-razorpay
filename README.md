# Razorpay Payment Backend API

A production-ready RESTful backend application built with Spring Boot that demonstrates secure payment processing using the Razorpay Payment Gateway. The project follows a layered architecture with clean code practices and supports authentication, order management, API key management, and payment initiation.

---

## Features

- Razorpay Payment Gateway Integration
- Payment Initiation APIs
- Order Management
- API Key Management
- JWT Authentication & Authorization
- Strategy Design Pattern
- Global Exception Handling
- Request Validation
- DTO Mapping with MapStruct
- Spring Data JPA
- PostgreSQL Integration

---

## Tech Stack

- Java 25
- Spring Boot
- Spring Data JPA
- Spring Validation
- PostgreSQL
- Maven
- MapStruct
- Lombok
- Razorpay API

---

## Project Structure

```
src/main/java
├── advice
├── config
├── controller
├── dto
├── entity
├── exception
├── repository
├── security
├── service
├── strategy
└── util
```

---

## Getting Started

### Clone Repository

```bash
git clone https://github.com/Amit-verma-p001/amit-razorpay.git
```

### Configure Environment Variables

```
JWT_SECRET_KEY=your_jwt_secret_key
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
```

### Configure Database

Update your PostgreSQL configuration in:

```
src/main/resources/application.yaml
```

### Run the Project

```bash
./mvnw spring-boot:run
```

---

## API Modules

- Authentication APIs
- Order APIs
- Payment APIs
- API Key Management APIs

---

## Architecture

- Controller Layer
- Service Layer
- Repository Layer
- DTO Layer
- Entity Layer
- Security Layer
- Strategy Pattern

---

## Future Improvements

- Swagger / OpenAPI Documentation
- Docker Support
- Redis Caching
- Unit & Integration Testing
- Payment Refund APIs
- Payment Status Webhooks

---

## Author

**Amit Verma**

Java Backend Developer

GitHub: https://github.com/Amit-verma-p001
