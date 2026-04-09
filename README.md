## 🏗️ Project Architecture

![Architecture Diagram](./architecture.png)

The system follows a **microservices-based architecture** to ensure scalability, flexibility, and maintainability.

---

### 🖥️ Client Side
- Frontend is developed using **Angular 10**
- Managed by a dedicated frontend team
- Communicates with backend services via API Gateway

---

### 🚪 API Gateway
- Acts as a **single entry point** for all client requests
- Handles:
  - Routing requests to appropriate microservices
  - Authentication & authorization
  - Logging and monitoring
- Implemented using **Spring Cloud Gateway**
- Ensures secure and efficient communication between services

---

### ⚙️ Microservices

The application is divided into independent services:

#### 🔹 Data Collection Service
- Ingests and preprocesses financial data from multiple sources

#### 🔹 Credit Scoring Service
- Calculates credit scores using predefined algorithms
- Consumes processed data from Data Collection Service

#### 🔹 User Management Service
- Handles authentication and user account management

#### 🔹 Report Service
- Generates detailed credit reports and analytics

---

### 🗄️ Database
- Uses **MySQL**
- Currently, all microservices share the same database
- Can be extended to **database-per-service architecture**

---

### ⚡ Cache Mechanism
- Uses **Redis**
- Stores frequently accessed data:
  - Credit scores
  - External API data
  - Reference data
- Improves performance and reduces latency

---

### 📜 Logging & Monitoring
- **Log4j2** for application logging
- Integrated with **Splunk** for:
  - Log analysis
  - Real-time monitoring
  - Visualization

---

### 📩 Messaging System
- Uses **Apache Kafka**
- Enables:
  - Real-time processing
  - Asynchronous communication between services
  - Event-driven architecture

---

### 🔐 Security
- Implements **OAuth 2.0**
- Provides secure access control
- Allows users to authenticate via external providers

---

### 🚀 Deployment & Operations

#### 🐳 Containerization
- **Docker** used to containerize microservices

#### ☸️ Orchestration
- **Kubernetes** manages deployment, scaling, and operations

#### 🔄 CI/CD Pipeline
- **Jenkins** automates:
  - Build
  - Testing
  - Deployment

#### 🧑‍💻 Version Control
- **GitLab** used for code collaboration and version control

---
