# 1. Project definition
1.1 Description and problem scope
Modern distributed applications often need to exchange information across different systems, devices, and networks in a way that is reliable, scalable, and asynchronous. Implementing this communication layer manually would involve significant complexity related to network protocols, serialization, fault tolerance, and message routing.

This project addresses the need for a Message-Oriented Middleware (MOM) system that facilitates communication between distributed client applications. The middleware abstracts the underlying complexity of messaging and provides a clean interface for sending and receiving messages using queues and topics, which are fundamental patterns in distributed messaging.

The scope of the problem includes:

* Creating a distributed MOM system where nodes communicate and coordinate.

* Supporting both persistent (with state) and non-persistent (stateless) client sessions.

* Handling asynchronous message delivery, fault tolerance, and scalability.

* Designing user-based access to topics and queues.

1.2 Solution summary
The solution is a Python-based distributed middleware system inspired by architectures such as Apache Kafka and RabbitMQ. The MOM will provide:

* RESTful APIs for client-to-MOM communication (e.g., sending/receiving messages, managing queues and topics).

* gRPC APIs for MOM-to-MOM communication (to support replication, partitioning, and fault tolerance).

* A clustered architecture, where multiple MOM nodes can handle load distribution, replication of messages, and recovery in case of node failures.

* Functionality to manage the lifecycle of topics and queues, along with mechanisms for user authentication and access control.

* Support for partitioning (splitting message data across nodes) and replication (duplicating messages across nodes) to enhance scalability and reliability.

* A simple test client application that interacts with the middleware to demonstrate its capabilities.

By encapsulating these features in a transparent and secure middleware, the system will allow distributed applications to communicate asynchronously without handling the low-level networking or reliability concerns.


## 1.3 Project people and roles
**Name** | **Institutional Email** | **Role**
--- | --- | ---
Jose Alejandro Tordecilla | jatordeciz@eafit.edu.co | Scrum master / Developer
Katherin Nathalia Allin Murillo | knallinm@eafit.edu.co | Developer
Juan Andrés Montoya Galeano | jamontoya2@eafit.edu.co | Developer
## 1.4 Glossary

# 2. Requirements
## 2.1 Background Exploration

We found several articles related to our expected implementation using Python. Below is an overview of each topic along with relevant resources:

### MOM
Message-Oriented Middleware (MOM) enables communication between distributed systems by sending and receiving messages asynchronously.
- [What is Message-Oriented Middleware (MOM)?](https://www.geeksforgeeks.org/what-is-message-oriented-middleware-mom/)

### MOM & RPC
MOM combined with Remote Procedure Call (RPC) allows for synchronous and asynchronous communication between services.
- [Oracle Docs: MOM & RPC](https://docs.oracle.com/cd/E19340-01/820-6424/aeraq/index.html)

### Python Queues
Queues in Python help manage message processing in concurrent applications, enabling efficient producer-consumer workflows.
- [Working with Queues in Python - A Complete Guide](https://basillica.medium.com/working-with-queues-in-python-a-complete-guide-aa112d310542)

### Topics (Publisher-Subscriber)
The Publisher-Subscriber (Pub-Sub) pattern allows decoupled communication between components, where publishers send messages to topics and subscribers receive them.
- [Design Pattern: Publisher-Subscriber](https://www.nilebits.com/blog/2024/07/design-pattern-publisher-subscriber/)
- [Publish-Subscribe Pattern in Python](https://arjancodes.com/blog/publish-subscribe-pattern-in-python/)

### gRPC
gRPC is a high-performance RPC framework that enables communication between services using Protocol Buffers and HTTP/2.
- [Core Concepts of gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [gRPC Python Quickstart](https://grpc.io/docs/languages/python/quickstart/)

### Partitioning & Replication
Partitioning splits data across multiple nodes for scalability, while replication ensures data availability and fault tolerance.
- [Partitioning and Replication](https://dimosr.github.io/partitioning-and-replication/)
- [Sharding, Partitioning, and Replication Explained](https://medium.com/@shivajiofficial5088/sharding-partitioning-and-replication-often-confused-concepts-of-system-design-%EF%B8%8F-e99c523791e8)
## 2.2 Methodology

For the development of the MOM Middleware system, we applied **Agile methodology using Scrum**, which emphasizes iterative progress, collaboration, and adaptability. The project was divided into **four sprints**, each lasting one week, to ensure a progressive and structured delivery of features.

Each sprint included planning, development, integration, and review sessions. Key tasks were tracked and managed through GitHub Issues, aligning each feature with a specific User Story (HU). Team collaboration was facilitated through regular meetings, code reviews, and continuous integration practices.

Key Scrum elements applied:

- **Product Backlog**: List of prioritized features as User Stories.
- **Sprints**: Weekly development iterations with clear goals.
- **Weekly Meetings**: Weeklys sync-ups for progress and blockers.
- **Sprint Reviews**: Demonstration and feedback of deliverables.
- **Retrospectives**: Reflection to improve in the next sprint.

---

## 2.3 Backlog

Below is the product backlog with all identified User Stories (HU), each mapped to a GitHub Issue for tracking and collaboration.

| ID    | Title                                       | Description                                                                 | GitHub Issue |
|-------|---------------------------------------------|-----------------------------------------------------------------------------|--------------|
| HU01  | State of the art                            | Research and document the current state of message-oriented middleware.     | [#1](https://github.com/JoseTor101/mom_middleware/issues/1) |
| HU02  | Client implementation                       | Develop a client to send/receive messages via REST.                         | [#2](https://github.com/JoseTor101/mom_middleware/issues/2) |
| HU03  | Topic implementation                        | Add topic creation and management functionality.                            | [#3](https://github.com/JoseTor101/mom_middleware/issues/3) |
| HU04  | Queue implementation                        | Implement queue structures to store and retrieve messages per topic.        | [#4](https://github.com/JoseTor101/mom_middleware/issues/4) |
| HU05  | gRPC MOM-MOM communication                  | Enable communication between MOM nodes using gRPC protocol.                | [#5](https://github.com/JoseTor101/mom_middleware/issues/5) |
| HU06  | Partitioning mechanism                      | Implement partitioning for horizontal scalability of message processing.    | [#6](https://github.com/JoseTor101/mom_middleware/issues/6) |
| HU07  | Replication mechanism                       | Provide fault tolerance by replicating messages across MOM instances.       | [#7](https://github.com/JoseTor101/mom_middleware/issues/7) |
| HU08  | Failure management and Rebalancing          | Handle node failures and redistribute workloads accordingly.                 | [#8](https://github.com/JoseTor101/mom_middleware/issues/8) |
| HU09  | MOM Implementation                          | Build the main MOM node functionalities (send, receive, manage messages).   | [#9](https://github.com/JoseTor101/mom_middleware/issues/9) |

---
## 2.4 🗺️ Story mapping

**🎯 Goal:** Build a distributed Message-Oriented Middleware (MOM) with robust communication, fault tolerance, and topic-based messaging.

---

### 📌 Backbone (Activities) and User Stories

| Backbone / Activity             | User Story ID | Title | GitHub Issue |
|--------------------------------|---------------|-------|--------------|
| **Research & Setup**           | HU01          | State of the art | [#1](https://github.com/JoseTor101/mom_middleware/issues/1) |
| **Client Setup**               | HU02          | Client implementation | [#2](https://github.com/JoseTor101/mom_middleware/issues/2) |
| **Basic MOM Core**             | HU03          | Topic implementation | [#3](https://github.com/JoseTor101/mom_middleware/issues/3) |
|                                | HU09          | MOM implementation | [#9](https://github.com/JoseTor101/mom_middleware/issues/9) |
|                                | HU04          | Queue implementation | [#4](https://github.com/JoseTor101/mom_middleware/issues/4) |
| **Advanced MOM Features**      | HU05          | gRPC MOM-MOM communication | [#5](https://github.com/JoseTor101/mom_middleware/issues/5) |
|                                | HU06          | Partitioning mechanism | [#6](https://github.com/JoseTor101/mom_middleware/issues/6) |
|                                | HU07          | Replication mechanism | [#7](https://github.com/JoseTor101/mom_middleware/issues/7) |
| **Resilience and Scaling**     | HU08          | Failure management and Rebalancing | [#8](https://github.com/JoseTor101/mom_middleware/issues/8) |
| **Testing and Validation**     | -             | Testing | *(Included in HU08)* |

---

### 🕓 Sprint Planning

| Sprint                  | User Stories |
|-------------------------|--------------|
| **Sprint 1** (18–24 marzo) | HU01 - State of the art  <br> HU02 - Client implementation |
| **Sprint 2** (25–31 marzo) | HU03 - Topic implementation <br> HU04 - Queue implementation <br> HU09 - MOM implementation |
| **Sprint 3** (1–7 abril)   | HU05 - gRPC MOM-MOM communication <br> HU06 - Partitioning <br> HU07 - Replication |
| **Sprint 4** (8–13 abril)  | HU08 - Failure management and Rebalancing <br> Testing |

---

![image](https://github.com/user-attachments/assets/a0c7c789-2855-44eb-9bbe-5de4d61768d1)

# 3. MVP
## 3.1 Scope
The project aims to design and implement a **cluster-based Message-Oriented Middleware (MOM)** that enables reliable communication between client applications through message queues and topics, ensuring scalability, fault tolerance, and ease of use.

### 3.1.1 Objectives
**General Objective**:
- Design and implement a MOM middleware in a clustered architecture that enables applications to communicate using queues and topics.

**Specific Objectives**:
- Design and implement a REST and gRPC API for client-MOM and MOM-MOM communication.
- Implement partitioning and replication mechanisms to ensure high availability and scalability.
- Enable connection and disconnection of authenticated clients with persistent or stateless sessions.
- Create sample applications to test and demonstrate the middleware functionalities.

## 3.2 Functionalities
- Topic lifecycle management: creation, deletion, and listing.
- Queue lifecycle management: creation, deletion, and listing.
- Sending and receiving messages via topics and queues.
- Authentication and authorization of users.
- Persistent and stateless communication modes.
- Client-MOM interaction via REST API.
- MOM-MOM interaction via gRPC.
- Encrypted transport for messages (optional).
- Message consumption using pull or push mechanisms.
- Fault tolerance and node failure management.

### 3.2.1 Excluded functionalities
- Complex GUI interfaces (focus is on backend and logic).
- Integration with enterprise-scale monitoring tools (e.g., Prometheus, ELK stack).
- Message encryption and authentication as mandatory features (optional only).

### 3.2.2 Optional/Planned but Not Completed
- Full implementation of message encryption.
- Persistent storage with advanced configuration options.
- Advanced session management or multi-tenant isolation.

## 3.3 Architecture
### 3.3.1 Architectural style
- Microservices-inspired clustered design.
- Publisher/Subscriber and Producer/Consumer patterns.
- Asynchronous and decoupled communication model.

### 3.3.2 Technologies and tools
- **Language**: Python
- **APIs**: FastAPI (REST), gRPC
- **Messaging**: Custom implementation inspired by Kafka and RabbitMQ
- **Version Control**: GitHub
- **Infrastructure**: Amazon AWS Academy (VMs for deployment)
- **Collaboration**: GitHub Projects, Issues, and Code Reviews

### 3.3.3 Acceptance Criteria
- All functional requirements are implemented and documented.
- End-to-end communication between clients and MOM via both REST and gRPC.
- Working replication and partitioning.
- Fault tolerance mechanisms demonstrated in test cases.
- Middleware deployed and tested in AWS environment.
- Code hosted in GitHub with traceable contributions.

### 3.3.4 Abstraction
<img src="https://github.com/user-attachments/assets/fa134d86-4a42-4ab0-b1ec-aebc3146c137" width=400/>


## 3.4 System Dimensions & Non-Functional Requirements
### 3.4.1 System Dimensions
- **Scalability**: Cluster-based deployment with horizontal scaling.
- **Availability**: Redundancy via replication.
- **Latency**: Optimized message routing and in-memory queues.
- **Security**: Authenticated endpoints and optional encrypted messages.

### 3.4.2 Non-Functional Requirements
- **Multi-user support**: Access control for queue/topic management.
- **Transparency**: Abstracted complexity from the client applications.
- **Session and State Handling**: Stateless and stateful options supported.
- **Failover**: Nodes can recover and redistribute load upon failure.

### 3.4.3 Domain Modeling
A high-level model includes:
- **Clients** (Applications)
- **MOM Nodes** (Cluster members)
- **Topics/Queues** (Named Channels)
- **Messages** (Payloads)
- **Brokers** (Middleware logic managing topics, queues, and replication)


# 4. References

- [Middleware - Wikipedia](https://es.wikipedia.org/wiki/Middleware)
- [Qué es middleware (Azure)](https://azure.microsoft.com/es-es/overview/what-is-middleware/)
- [¿Qué es middleware? - RedHat](https://www.redhat.com/es/topics/middleware/what-is-middleware)
- [Video: ¿Qué es el middleware? - Coursera](https://es.coursera.org/lecture/aplicaciones-web/video-1-que-es-el-middleware-gf7iN)
- [¿QUÉ ES MIDDLEWARE? - Tecnoinformatic](https://tecnoinformatic.com/c-informatica-basica/que-es-middleware/)
- [What is Message-Oriented Middleware (MOM)?](https://www.geeksforgeeks.org/what-is-message-oriented-middleware-mom/)
- [Publisher-Subscriber Pattern](https://arjancodes.com/blog/publish-subscribe-pattern-in-python/)
- [Partitioning and Replication Overview](https://dimosr.github.io/partitioning-and-replication/)
- [gRPC Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Python Queues](https://basillica.medium.com/working-with-queues-in-python-a-complete-guide-aa112d310542)