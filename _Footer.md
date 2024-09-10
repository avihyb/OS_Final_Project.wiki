# Operating Systems Course: Final Project

## Overview
The final project involves developing a **C++ program** that incorporates both **client-server architecture**, **graph creation**, and the **implementation of algorithms**. The program will utilize several **design patterns**, including **Active Object**, **Thread Pool**, **Leader-Follower**, and **Strategy**, to manage tasks efficiently and concurrently.

## Project Components

### 1. Client-Server Architecture
- The program will follow a **client-server model** where:
  - **Clients** can request various graph-related operations.
  - The **server** is responsible for handling these requests, processing graph algorithms, and sending responses back to the clients.

### 2. Graph Creation and Manipulation
- A **graph data structure** will be created to store nodes and edges.
- The graph will support different algorithms for tasks like:
  - **Shortest path finding**
  - **Minimum spanning tree (MST)**
  - **Traversal algorithms** (e.g., BFS, DFS)

### 3. Algorithm Implementation
- Several algorithms will be implemented to operate on the graph:
  - **Dijkstra's Algorithm** for shortest path calculation.
  - **Prim's Algorithm** for finding the minimum spanning tree.
  - **Depth-First Search (DFS)** and **Breadth-First Search (BFS)** for graph traversal.

## Design Patterns

The project will use multiple design patterns to enhance the architecture, performance, and scalability of the application. The key patterns include:

### 1. Active Object Pattern
- The **Active Object** pattern will decouple method execution from method invocation, allowing asynchronous method calls. This is particularly useful for managing graph operations without blocking client requests.

### 2. Thread Pool Pattern
- The **Thread Pool** pattern will be implemented on the server to manage multiple concurrent client requests efficiently.
- Instead of creating new threads for every request, a pool of pre-initialized threads will handle tasks, reducing overhead.

### 3. Leader-Follower Pattern
- The **Leader-Follower** pattern will be employed to optimize thread usage for handling events on the server side.
- This pattern ensures that one thread acts as the leader, waiting for an event, while other threads follow, increasing scalability and concurrency.

### 4. Strategy Pattern
- The **Strategy** pattern will be used to select and switch between different graph algorithms (e.g., switching between Dijkstra’s and Prim’s algorithms based on the task).
- It promotes flexibility by allowing the selection of the appropriate algorithm dynamically.

## Program Flow

1. **Client Requests**:
   - A client sends a request to the server, asking for a specific graph operation (e.g., find the shortest path between two nodes).

2. **Server Processing**:
   - The server receives the request and assigns it to an available thread in the **Thread Pool**.
   - The **Active Object** pattern ensures the server can handle multiple requests asynchronously.

3. **Algorithm Execution**:
   - Based on the type of request, the server uses the **Strategy** pattern to select the appropriate algorithm (e.g., Dijkstra or Prim).

4. **Result Delivery**:
   - The server processes the request and sends the result back to the client.

5. **Event Handling**:
   - The **Leader-Follower** pattern ensures efficient event handling for multiple concurrent clients.

## Conclusion
This project will showcase a combination of **client-server communication**, **graph algorithm implementation**, and the use of advanced **design patterns** to create a scalable, efficient, and maintainable system. The use of **Active Object**, **Thread Pool**, **Leader-Follower**, and **Strategy** patterns ensures robust task management and concurrency throughout the system.
