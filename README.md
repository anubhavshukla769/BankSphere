# 🏦 EazyBank Microservice Application

A comprehensive banking application built using microservices architecture with Spring Boot and Spring Cloud. This project demonstrates modern enterprise patterns including service discovery, API gateway, centralized configuration, and containerization.

## 📋 Overview

EazyBank is a full-featured banking platform that leverages microservices architecture to provide scalable, resilient, and maintainable banking services. The application is divided into multiple independent services that communicate with each other through well-defined APIs.

## 🏗️ Architecture

This project implements a complete microservices ecosystem with the following components:

### Core Banking Services
- **Accounts Service** - Manages customer accounts and account operations
- **Cards Service** - Handles credit/debit card management
- **Loans Service** - Manages loan applications and loan accounts

### Infrastructure Services
- **Config Server** - Centralized configuration management for all microservices
- **Eureka Server** - Service discovery and registration
- **Gateway Server** - API Gateway for routing and load balancing
- **Message Service** - Handles asynchronous messaging and notifications

## ✨ Features

### Microservices Capabilities
- **Service Discovery** - Automatic service registration and discovery using Netflix Eureka
- **API Gateway** - Centralized entry point with Spring Cloud Gateway
- **Centralized Configuration** - External configuration management with Spring Cloud Config
- **Load Balancing** - Client-side load balancing
- **Circuit Breaker** - Fault tolerance and resilience patterns
- **Distributed Tracing** - Monitor and trace requests across services

### Banking Features
- Customer account management (create, read, update, delete)
- Card issuance and management
- Loan application and processing
- Transaction history and reporting
- Real-time notifications

## 🛠️ Tech Stack

**Backend Framework:**
- Java 17+
- Spring Boot 3.x
- Spring Cloud
- Spring Data JPA
- Spring Cloud Gateway
- Spring Cloud Config
- Netflix Eureka

**Database:**
- MySQL / PostgreSQL
- H2 (for development)

**Messaging:**
- RabbitMQ / Apache Kafka

**Containerization:**
- Docker
- Docker Compose

**Build Tool:**
- Maven

## 📦 Prerequisites

Before running this application, ensure you have:

- Java Development Kit (JDK) 17 or higher
- Maven 3.6+
- Docker and Docker Compose
- MySQL/PostgreSQL (if not using Docker)
- Git

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Raunakkumarsingh2005/Eazybank-microservice-app.git
cd Eazybank-microservice-app
```

### 2. Environment Setup

Each microservice can be configured through the Config Server. Update the configuration files in the `configserver/src/main/resources/config` directory.

### 3. Running with Docker Compose (Recommended)

The easiest way to run all services together:

```bash
cd docker-compose
docker-compose up -d
```

This will start all microservices along with required infrastructure components.

### 4. Running Individual Services

#### Start Infrastructure Services First:

**Config Server:**
```bash
cd configserver
./mvnw spring-boot:run
```

**Eureka Server:**
```bash
cd eurekaserver
./mvnw spring-boot:run
```

**Gateway Server:**
```bash
cd gatewayserver
./mvnw spring-boot:run
```

#### Then Start Business Services:

**Accounts Service:**
```bash
cd accounts
./mvnw spring-boot:run
```

**Cards Service:**
```bash
cd cards
./mvnw spring-boot:run
```

**Loans Service:**
```bash
cd loans
./mvnw spring-boot:run
```

### 5. Verify Services

- **Eureka Dashboard:** http://localhost:8761
- **API Gateway:** http://localhost:8072
- **Config Server:** http://localhost:8071

## 📚 API Documentation

### Gateway Endpoints

All requests should go through the API Gateway at `http://localhost:8072`

### Accounts Service

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/accounts` | Create new account |
| GET | `/api/accounts/{accountNumber}` | Get account details |
| PUT | `/api/accounts` | Update account |
| DELETE | `/api/accounts/{accountNumber}` | Delete account |

### Cards Service

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/cards` | Issue new card |
| GET | `/api/cards/{cardNumber}` | Get card details |
| PUT | `/api/cards` | Update card |
| DELETE | `/api/cards/{cardNumber}` | Delete card |

### Loans Service

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/loans` | Apply for loan |
| GET | `/api/loans/{loanNumber}` | Get loan details |
| PUT | `/api/loans` | Update loan |
| DELETE | `/api/loans/{loanNumber}` | Delete loan |


## 🔧 Configuration

### Config Server

The Config Server manages configurations for all microservices. Configuration files are typically stored in:
- Local file system
- Git repository (recommended for production)
- Vault (for sensitive data)

### Service Discovery

All microservices register themselves with Eureka Server. The Gateway Server uses Eureka to route requests to appropriate service instances.

### API Gateway

The Gateway Server provides:
- Request routing
- Load balancing
- Authentication/Authorization
- Rate limiting
- Request/Response transformation

## 🐳 Docker Support

### Building Docker Images

Build all services:
```bash
mvn clean package -DskipTests
docker-compose build
```

### Running with Docker

```bash
docker-compose up -d
```

### Stopping Services

```bash
docker-compose down
```

## 🧪 Testing

Run tests for all services:

```bash
mvn clean test
```

Run tests for a specific service:

```bash
cd accounts
mvn test
```

## 📊 Monitoring and Observability

The application supports:
- **Service Health Checks** - Spring Boot Actuator endpoints
- **Distributed Tracing** - Track requests across microservices
- **Metrics Collection** - Prometheus integration
- **Centralized Logging** - ELK stack integration

## 🔒 Security

- API Gateway authentication and authorization
- Service-to-service authentication
- Secure configuration management
- Database encryption
- API rate limiting

## 🚦 Service Ports

| Service | Port |
|---------|------|
| Config Server | 8071 |
| Eureka Server | 8761 |
| Gateway Server | 8072 |
| Accounts Service | 8080 |
| Cards Service | 9000 |
| Loans Service | 8090 |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Troubleshooting

### Common Issues

**Services not registering with Eureka:**
- Ensure Eureka Server is running
- Check network connectivity
- Verify eureka client configuration

**Config Server not accessible:**
- Verify Config Server is running on port 8071
- Check configuration repository path
- Ensure network connectivity

**Gateway routing issues:**
- Verify all services are registered with Eureka
- Check Gateway routes configuration
- Ensure service instances are healthy

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Raunak Kumar Singh**

- GitHub: [@Raunakkumarsingh2005](https://github.com/Raunakkumarsingh2005)

## 🙏 Acknowledgments

- Spring Boot and Spring Cloud teams
- Netflix OSS for Eureka
- The microservices community

## 📞 Support

For questions or support:
- Open an issue in the GitHub repository
- Contact the maintainer through GitHub

---

⭐ If you find this project useful, please consider giving it a star on GitHub!

## 📖 Additional Resources

- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Microservices Patterns](https://microservices.io/patterns/)
- [Docker Documentation](https://docs.docker.com/)
- [Netflix Eureka](https://github.com/Netflix/eureka)
