# 1. MOM Implementation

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

# 4. Client Implementation