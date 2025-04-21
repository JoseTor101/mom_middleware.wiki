# 1. MOM Implementation

The MOM (Message-Oriented Middleware) implementation provides a distributed messaging system built in Python using gRPC for communication and Redis for data storage. It follows a master-node architecture with failover capabilities.

## Key Components:

- **MasterNode**: Central coordinator for managing message distribution and node registration
- **MOMInstance**: Individual service node that can process messages and potentially become master
- **GlobalTopicRegistry**: Redis-based registry for managing topics and partitions
- **StateManager**: Handles persistent state storage across restarts

## Core Technologies:

- **gRPC**: Used for efficient inter-node communication with protocol buffers
- **Redis**: Provides shared state and message storage across the cluster
- **Threading**: Python's threading library for concurrent processing
- **Socket**: For network communication and connectivity verification

## Core Functions:

- **register_master()**: Registers a node as the master in Redis and ensures uniqueness
- **register_with_master_node()**: Individual nodes connect to the master via gRPC
- **create_topic()**: Creates a new topic with specified partitions across the cluster
- **send_message_to_topic()**: Routes messages to appropriate partitions using round-robin load balancing
- **health_check_instances()**: Monitors node availability and removes dead nodes
- **participate_in_leader_election()**: Implements master node failover via distributed election

## Failover Mechanism:

The system includes an automatic failover process where nodes monitor the master's health. If the master becomes unresponsive, nodes participate in a leader election using Redis locks and priority values to ensure only one node becomes the new master.

This implementation efficiently handles message distribution in a distributed environment with automatic recovery from node failures.

# 2. Queue Implementation
This code implements a **message queue service** in Python using **threading** to ensure synchronization between threads through a lock (`threading.Lock`).  

### **General Description**  
The `MessageQueueService` class manages message queues with the following functionalities:  
- **Create a queue** (`create_queue`): Adds a new queue to the `self.queues` dictionary if it does not exist.  
- **Delete a queue** (`delete_queue`): Removes an existing queue.  
- **Send a message** (`send_message`): Adds a message to the specified queue.  
- **Receive a message** (`receive_message`): Extracts and returns the first message from the queue in **FIFO** (First In, First Out) order.  

The main code (`if __name__ == "__main__":`) provides a **command-line interface** for user interaction with the service, allowing operations such as creating and deleting queues, sending, and receiving messages in a continuous loop until the user chooses to exit.

# 3. Topic Implementation

The Topic Implementation handles message distribution across partitions and provides topic management functionality.

### Key Components:
- **GlobalTopicRegistry**: Central registry for managing topics stored in Redis
- **Partitioning**: Messages are distributed across partitions using hash-based routing
- **State Management**: Persistent state storage using JSON files

### Core Functions:
- `create_topic(topic_name, num_partitions)`: Creates a new topic with specified partitions
- `enqueue_message(topic_name, message)`: Routes messages to partitions based on hash value
- `dequeue_message(topic_name, partition)`: Retrieves messages from specific partitions
- `get_all_messages_from_topic(topic_name)`: Retrieves all messages across all partitions
- `get_partition_stats(topic_name)`: Returns message distribution statistics

### Technologies:
- **Redis**: Used for distributed topic and message storage
- **Partitioning**: Implements hash-based sharding for message distribution
- **JSON**: State persistence for system recovery

# 4. Client Implementation

The Client Implementation provides RESTful access to the message queuing system and includes authentication.

### Key Components:
- **REST API**: FastAPI interface for interacting with the message queue
- **Authentication**: JWT-based authentication system
- **CLI Interface**: Command-line client for interactive usage

### Core Functions:
- `register_node()`: Adds a new node to the cluster
- `create_topic()`: Creates a new message topic
- `send_message()`: Publishes a message to a topic
- `subscribe_to_topic()`: Retrieves messages from a topic
- `get_connection_info()`: Provides instructions for remote nodes

### Technologies:
- **FastAPI**: High-performance REST API framework
- **JWT**: Secure authentication token system
- **gRPC**: For inter-node communication
- **Redis**: Distributed state management
