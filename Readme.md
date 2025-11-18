# 💸 Payment System – Spring Boot Microservices

A fully-functional **PayPal-like payment system** built using **Spring Boot Microservices**.
The architecture includes:

* 🔐 **User Service**
* 💰 **Transaction Service**
* 🎁 **Reward Service**
* 📩 **Notification Service**
* 🚪 **API Gateway**
* ⚡ **Redis (Caching + Rate Limiting)**
* 📡 **Kafka (Event Streaming)**
* 🐳 **Docker Compose (Service orchestration)**

---

## 🚀 Prerequisites

Make sure the following are installed:

* **Java 17+**
* **IntelliJ IDEA**
* **Docker & Docker Compose**
* **Kafka & Zookeeper** (via Docker Compose)
* **Redis**
* **Maven (optional, mvnw included)**

---

## 🛠️ Running the Application

### **Step 1: Start Kafka & Zookeeper**

Kafka & Zookeeper are configured with Docker Compose.

Run:

```bash
docker-compose up -d
```

This starts:

* 🦓 Zookeeper
* 🎙️ Kafka Broker(s)

Verify containers:

```bash
docker ps
```

---

### **Step 2: Start Microservices**

Each service can be started from **IntelliJ** or **CLI**.

---

#### **Option 1: Run in IntelliJ**

1. Open any module (e.g., `user-service`).
2. Click **Run** or press **Shift + F10**.

---

#### **Option 2: Run via Command Line (macOS/Linux)**

Navigate to the service folder:

```bash
cd user-service
```

Build & run:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

Or run via JAR:

```bash
java -jar target/user-service-0.0.1-SNAPSHOT.jar
```

Repeat for:

* `transaction-service`
* `reward-service`
* `notification-service`

---

### **Step 3: Start Redis (Required for API Gateway)**

Run Redis container:

```bash
docker run -d --name redis -p 6379:6379 redis:alpine
```

Verify:

```bash
docker ps
```

Test Redis:

```bash
redis-cli ping
```

Expected:

```
PONG
```

---

### **Step 4: Start API Gateway (After Redis)**

In IntelliJ:
Open **api-gateway-service** → Run.

Or via CLI:

```bash
cd api-gateway-service
./mvnw clean install
./mvnw spring-boot:run
```

Or JAR:

```bash
java -jar target/api-gateway-service-0.0.1-SNAPSHOT.jar
```

---

## ⚡ Technologies Used

| Component     | Tech                    |
| ------------- | ----------------------- |
| Backend       | Spring Boot             |
| Auth          | Spring Security + JWT   |
| Messaging     | Kafka                   |
| Caching       | Redis                   |
| Rate Limiting | Redis                   |
| Orchestration | Docker & Docker Compose |
| Build Tool    | Maven                   |

---

## 🛑 Optional: Stop All Containers

Stop Kafka, Zookeeper, etc.:

```bash
docker-compose down
```

Stop Redis:

```bash
docker stop redis
docker rm redis
```

---
