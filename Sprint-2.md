# 1. gRPC Communication

The system uses gRPC for communication between nodes in a distributed message queue system:

- **Implementation**: Uses Python's `grpc` library with Protocol Buffers (`mom_pb2` and `mom_pb2_grpc` generated files)
- **Key Components**:
  - `MasterNode` service handling node registration and orchestration
  - `MessageService` handling message passing between nodes
- **Main Functions**:
  - `RegisterMOMInstance`: Registers nodes with the master
  - `SendMessage`/`ReceiveMessage`: Core message passing functions
  - `CreateTopic`: Creates topics across the distributed system

The code establishes bidirectional streaming between master and worker nodes with error handling and reconnection logic.

# 2. Partitioning Implementation

The system implements topic partitioning for distributed message handling:

- **Implementation**: Uses `GlobalTopicRegistry` to manage partitions in Redis
- **Key Aspects**:
  - Topics are divided into multiple partitions (default: 3)
  - Each partition is a separate Redis list (`{topic_name}:partition{id}`)
  - Messages are distributed across partitions using consistent hashing or round-robin
- **Key Functions**:
  - `create_topic(topic_name, num_partitions)`: Creates partitioned topics
  - `enqueue_message(topic, message)`: Routes messages to specific partitions
  - `get_partition_count` and `get_partition_stats`: Track partition state

This enables horizontal scaling and parallel message processing.

# 3. Replication Implementation

The system uses replication for fault tolerance:

- **Implementation**: Combines Redis persistence with node-level replication
- **Key Components**:
  - Master-slave architecture with automatic failover
  - State synchronization via `StateManager`
  - Leader election process when master fails
- **Key Functions**:
  - `replicate_partition`: Copies messages to backup nodes
  - `participate_in_leader_election`: Handles failover
  - `check_master_status`: Monitors master node health
  - `transfer_state_to_master`: Synchronizes state during promotion

The system uses heartbeats and connection checks to detect node failures and trigger recovery.