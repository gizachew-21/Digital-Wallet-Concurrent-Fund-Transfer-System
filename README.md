
# 💳 Digital Wallet – Concurrent Fund Transfer System

<div align="center">

### Secure Digital Wallet and Transaction Processing Application

**Reliable Transfers | Transaction Integrity | Concurrency Management**

<p>
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/H2-Database-09476B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white" />
</p>

</div>

---

## 📌 Project Overview

The **Digital Wallet – Concurrent Fund Transfer System** is a Java-based application designed to demonstrate digital wallet operations and reliable financial transaction processing.

The project focuses on handling fund transfers while addressing important backend engineering challenges, particularly concurrent access to financial data, transaction consistency, database locking, and duplicate transaction prevention.

Financial operations must maintain accurate wallet balances even when multiple transactions are processed simultaneously or requests are retried.

This project explores these challenges through Java, Spring Boot, Spring Data JPA, and database transaction management.

## 🎯 Project Objectives

- Implement digital wallet fund-transfer operations.
- Maintain transaction consistency.
- Prevent conflicting concurrent wallet updates.
- Protect against duplicate transaction processing.
- Maintain transaction records.
- Apply backend engineering and database management concepts.
- Demonstrate unit and integration testing.

## 🚀 Key Features

### 💰 1. Digital Wallet Management

- Wallet-related operations.
- Wallet balance management.
- Financial transaction support.

### 🔄 2. Fund Transfer Processing

- Transfer funds between wallets.
- Process financial transactions.
- Maintain transaction records.
- Apply transaction consistency mechanisms.

### 🔒 3. Concurrency Management

The system addresses concurrent financial operations using database locking mechanisms.

This helps prevent conflicting operations when multiple requests attempt to access or update the same wallet information.

### 🔁 4. Idempotency Protection

Idempotency mechanisms help protect against duplicate transaction processing when equivalent requests are retried.

This is particularly important in financial applications where repeated requests should not unintentionally result in repeated transfers.

### 📜 5. Transaction History

The application maintains transaction history to support reviewing wallet operations and financial activity.

### 🧪 6. Automated Testing

The project includes JUnit 5 testing support for validating application behavior.

Testing is particularly important for financial operations, where incorrect transaction handling can result in inconsistent balances.

## 🛠️ Technology Stack

### Programming Language

<p>
  <img src="https://skillicons.dev/icons?i=java&theme=light" />
</p>

- Java 17+

### Backend Framework

<p>
  <img src="https://skillicons.dev/icons?i=spring&theme=light" />
</p>

- Spring Boot 3
- Spring Data JPA
- Java Persistence API (JPA)

### Database

<p>
  <img src="https://img.shields.io/badge/H2-Database-09476B?style=for-the-badge" />
</p>

- H2 Database

### Testing

<p>
  <img src="https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white" />
</p>

- JUnit 5
- Unit Testing
- Integration Testing

## 🏗️ Application Architecture

The application follows a backend-oriented structure in which transaction requests are processed through application logic and persisted using the database layer.

```text
             CLIENT REQUEST
                   |
                   v
          WALLET / TRANSFER API
                   |
                   v
          REQUEST VALIDATION
                   |
                   v
         TRANSACTION PROCESSING
                   |
          +--------+--------+
          |                 |
          v                 v
   CONCURRENCY          IDEMPOTENCY
   MANAGEMENT           PROTECTION
          |                 |
          +--------+--------+
                   |
                   v
           DATABASE LAYER
                   |
                   v
           TRANSACTION DATA
                   |
                   v
           RESPONSE TO CLIENT
```

*This is a conceptual representation. The actual source-code structure should be used for a detailed architecture diagram.*

## 🔍 Important Engineering Concepts

### Transaction Integrity

Financial transfers require correct handling of wallet balances and transaction records.

Database transaction management helps ensure that related financial operations are handled consistently.

### Database Locking

Concurrent transactions may attempt to modify the same wallet at the same time.

Database locking helps coordinate these operations and reduce conflicting updates.

### Idempotency

Idempotency protection helps prevent duplicate execution of equivalent requests.

This is especially important when clients retry requests after network failures or uncertain responses.

### Transaction History

Maintaining transaction history allows wallet operations to be reviewed and provides a record of financial activity.

## ⚙️ Installation and Setup

### Prerequisites

- Java 17 or later.
- Maven or Gradle, depending on the repository configuration.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/gizachew-21/Digital-Wallet-Concurrent-Fund-Transfer-System.git
```

```bash
cd Digital-Wallet-Concurrent-Fund-Transfer-System
```

### 2. Build the Application

If the repository contains a Maven wrapper:

```bash
./mvnw clean install
```

If Maven is installed locally:

```bash
mvn clean install
```

For Gradle projects, use the corresponding Gradle wrapper commands.

### 3. Run the Tests

Maven:

```bash
./mvnw test
```

Gradle:

```bash
./gradlew test
```

### 4. Run the Application

Maven:

```bash
./mvnw spring-boot:run
```

Gradle:

```bash
./gradlew bootRun
```

Review the application configuration files for database settings and the configured server port.

## 🧪 Testing and Verification

Important test cases for this application include:

- Successful wallet fund transfers.
- Transfers between valid wallets.
- Insufficient wallet balance.
- Invalid transaction requests.
- Concurrent fund transfers.
- Prevention of duplicate transaction requests.
- Transaction history persistence.
- Database transaction consistency.

The actual test count and results should be documented after executing the project's test suite.

## 📸 Project Demonstration

For a backend-oriented application, useful demonstrations include:

1. Successful fund transfer request.
2. Wallet balance before and after a transfer.
3. Transaction history.
4. Insufficient balance response.
5. Duplicate request handling.
6. Concurrent transaction testing.

Store actual screenshots and API examples in the repository.

Suggested directory:

```text
docs/
├── screenshots/
└── api-examples/
```

## 🔐 Security and Reliability Considerations

- Protect sensitive application configuration.
- Avoid committing credentials and tokens.
- Use synthetic financial data in demonstrations.
- Validate transaction requests.
- Apply appropriate access controls.
- Verify transaction consistency under concurrent execution.

> **Important:** This is a software engineering demonstration, not a production-ready payment service. Real financial deployments require additional security, operational, compliance, and reliability assessments.

## 🔮 Future Improvements

Potential development opportunities:

- Comprehensive transaction integration tests.
- API documentation using OpenAPI/Swagger.
- Improved monitoring and logging.
- Docker-based deployment.
- Additional transaction reporting.
- Performance testing under concurrent workloads.
- More comprehensive security testing.

## 👨‍💻 Author

**Gizachew Adamu**

Electrical and Computer Engineering Graduate | Software Developer

<a href="https://www.linkedin.com/in/gizachew-adamu-691115397">
  <img src="https://img.shields.io/badge/LinkedIn-Connect%20With%20Me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

---

<div align="center">

**Engineering reliable financial transaction systems.**

⭐ If you find this project interesting, consider giving it a star!

</div>
