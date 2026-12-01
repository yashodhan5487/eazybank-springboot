
# 🏦 EazyBank – Spring Boot Microservices Banking Application

EazyBank is a backend banking application developed using Java and Spring Boot, following a microservices-based architecture. The application demonstrates REST API development, service discovery, API gateway routing, centralized configuration, and secure authentication.

The project is developed as part of my learning journey in Spring Boot and Microservices, with guidance from Udemy lectures.

## 🚀 Project Overview

The application is designed to demonstrate how independent banking services communicate with each other through a microservices architecture.

### Architecture

```text
                  Client / Postman
                         |
                         v
                   API Gateway
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
        Accounts      Loans        Cards
        Service       Service      Service
             |           |           |
             v           v           v
          Database    Database    Database
```

*Note: Update this diagram if your actual implementation includes Eureka, Config Server, or additional components.*

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application development |
| Spring Web | REST API development |
| Spring Data JPA | Database interaction |
| Spring Security | Application security |
| JWT | Token-based authentication |
| H2 Database | In-memory database |
| Maven | Dependency management and build |
| Docker | Containerization |
| Spring Cloud Gateway | API Gateway and routing |
| Git & GitHub | Version control |

## 🧩 Microservices

### 1. Accounts Service
- Manages customer account information.
- Provides account-related REST APIs.
- Performs database operations using Spring Data JPA.

### 2. Loans Service
- Manages loan-related information.
- Provides loan details through REST APIs.
- Handles loan-related business operations.

### 3. Cards Service
- Manages customer card information.
- Provides card-related REST APIs.
- Handles card-related operations.

### 4. API Gateway
- Acts as the single entry point for client requests.
- Routes requests to the appropriate microservices.
- Simplifies communication between clients and backend services.

## 🔐 Security

The project incorporates Spring Security and JWT-based authentication (where configured).

- Authentication and authorization.
- Securing REST API endpoints.
- Token-based access control.
- Configurable security rules.

## ⚙️ Key Features

- Microservices-based backend architecture.
- RESTful API development.
- Independent service modules.
- Database integration using Spring Data JPA.
- Centralized API entry point through API Gateway.
- Secure API access using Spring Security.
- JWT authentication.
- Maven-based project management.
- Docker support.

## 📁 Project Structure

```text
eazybank-springboot/
│
├── accounts/
│   ├── src/
│   └── pom.xml
│
├── loans/
│   ├── src/
│   └── pom.xml
│
├── cards/
│   ├── src/
│   └── pom.xml
│
├── gatewayserver/
│   ├── src/
│   └── pom.xml
│
├── .gitignore
└── README.md
```

*Adjust the folder names according to your actual repository.*

## ▶️ Getting Started

### Prerequisites

Make sure you have installed:

- Java 17 or compatible project JDK.
- Maven.
- Git.
- Docker (if using containerized deployment).

### Clone the Repository

```bash
git clone https://github.com/yashodhan5487/eazybank-springboot.git
```

### Navigate to the Project

```bash
cd eazybank-springboot
```

### Build the Services

Navigate into each service directory and execute:

```bash
mvn clean install
```

### Run the Services

Run each microservice using:

```bash
mvn spring-boot:run
```

Start the required backend services before starting the API Gateway.

**Note:** Configure the required ports, database settings, service URLs, and environment variables according to your application configuration.

## 🧪 API Testing

APIs can be tested using Postman.

Example API operations may include:

- Create Customer
- Fetch Account Details
- Fetch Loan Details
- Fetch Card Details
- Authentication and Authorization

Update this section with your actual API endpoints and HTTP methods.

## 🐳 Docker

The application includes Docker-related configuration for containerization.

Docker commands:

```bash
docker build -t eazybank .
```

```bash
docker run -p 8080:8080 eazybank
```

For microservices, build and run each service using its respective Docker configuration.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Building REST APIs using Spring Boot.
- Understanding microservices architecture.
- Implementing database operations using Spring Data JPA.
- Working with Spring Security and JWT.
- Configuring API Gateway routing.
- Managing dependencies using Maven.
- Understanding Docker-based application deployment.
- Structuring scalable backend applications.

## 🙏 Acknowledgement

This project was developed as part of my learning journey through Udemy lectures on Spring Boot and Microservices.

Special thanks to the course instructor for providing the guidance and practical demonstrations.

## 👨‍💻 Author

**Yashodhan Patil**

Java Backend Developer | Spring Boot | Microservices | AWS

- GitHub: https://github.com/yashodhan5487
- Project Repository: https://github.com/yashodhan5487/eazybank-springboot

---

⭐ If you find this project useful for learning, feel free to explore the repository!
