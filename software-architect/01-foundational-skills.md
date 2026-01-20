# Foundational Skills

## Overview
Core computer science fundamentals that every software architect must master. These form the building blocks for understanding complex systems.

---

## 1. Data Structures

### Essential Structures

#### Arrays & Lists
```
Arrays: Fixed size, contiguous memory
[1][2][3][4][5]  → O(1) access, O(n) insert/delete

Linked Lists: Dynamic size, scattered memory
[1]→[2]→[3]→[4]→NULL  → O(n) access, O(1) insert/delete at head
```

**When to Use:**
- **Arrays:** Fast access by index, known size, cache-friendly
- **Linked Lists:** Frequent insertions/deletions, unknown size

#### Stacks & Queues
```
Stack (LIFO):          Queue (FIFO):
  push/pop               enqueue/dequeue
    ↓                      ↓
  [4]                    [1][2][3][4]
  [3]                     ↑       ↓
  [2]                   front    rear
  [1]
```

**Real-World Uses:**
- **Stacks:** Function call stack, undo operations, expression evaluation
- **Queues:** Task scheduling, message queues, BFS

#### Hash Tables
```
Key → Hash Function → Index
"John" → hash("John") → 5 → [Address Object]

Collision Handling:
- Chaining: [5] → [Entry1] → [Entry2] → [Entry3]
- Open Addressing: Linear probing, quadratic probing
```

**Performance:** O(1) average for insert/lookup/delete

**Use Cases:** Caching, deduplication, counting frequencies, database indexing

#### Trees
```
Binary Tree:              Binary Search Tree:
     1                         8
   /   \                     /   \
  2     3                   3     10
 / \                       / \      \
4   5                     1   6     14

Properties:
- Height: O(log n) balanced, O(n) worst
- BST: Left < Root < Right
```

**Common Types:**
- **Binary Search Tree:** Ordered data, O(log n) operations
- **AVL/Red-Black Tree:** Self-balancing, guaranteed O(log n)
- **B-Tree:** Databases, file systems
- **Trie:** Prefix searches, autocomplete

#### Graphs
```
Adjacency List:           Adjacency Matrix:
A → [B, C]                  A B C D
B → [A, D]                A[0 1 1 0]
C → [A, D]                B[1 0 0 1]
D → [B, C]                C[1 0 0 1]
                          D[0 1 1 0]

Types:
- Directed vs Undirected
- Weighted vs Unweighted
- Cyclic vs Acyclic (DAG)
```

**Use Cases:** Social networks, maps, dependencies, routing

---

## 2. Algorithms

### Time Complexity Quick Reference
```
O(1)      - Constant    : Hash table lookup
O(log n)  - Logarithmic : Binary search
O(n)      - Linear      : Array traversal
O(n log n)- Linearithmic: Merge sort, quicksort
O(n²)     - Quadratic   : Nested loops
O(2ⁿ)     - Exponential : Recursive fibonacci
```

### Essential Algorithms

#### Sorting
```
Algorithm    | Time (Avg) | Space | Stable | Use Case
-------------|------------|-------|--------|------------------
Quick Sort   | O(n log n) | O(log)| No     | General purpose
Merge Sort   | O(n log n) | O(n)  | Yes    | Stable needed
Heap Sort    | O(n log n) | O(1)  | No     | Memory constrained
Insertion    | O(n²)      | O(1)  | Yes    | Small/nearly sorted
```

#### Searching
```
Binary Search (Sorted Array):
[1, 3, 5, 7, 9, 11, 13, 15]
Target = 7
Step 1: mid = 9 → too high
Step 2: mid = 3 → too low
Step 3: mid = 7 → found!

Time: O(log n)
```

#### Graph Algorithms

**BFS (Breadth-First Search):**
```
Use: Shortest path (unweighted), level-order traversal
Queue: [Start] → [Level1 nodes] → [Level2 nodes]
Applications: Social network distance, web crawling
```

**DFS (Depth-First Search):**
```
Use: Path finding, cycle detection, topological sort
Stack: [Start] → [Deep path] → backtrack
Applications: Maze solving, dependency resolution
```

**Dijkstra's Algorithm:**
```
Use: Shortest path (weighted graph, non-negative)
Priority Queue + Distance tracking
Applications: GPS navigation, network routing
```

#### Dynamic Programming
```
Concept: Break problem into overlapping subproblems
Store results to avoid recomputation

Classic Examples:
1. Fibonacci: F(n) = F(n-1) + F(n-2)
2. Knapsack: Maximize value with weight constraint
3. Longest Common Subsequence
4. Matrix Chain Multiplication
```

---

## 3. Operating Systems

### Process Management
```
Process Lifecycle:
New → Ready → Running → Waiting → Terminated
      ↑         ↓
      └─ Scheduler ─┘

Threads: Lightweight processes sharing memory
- Faster context switching
- Shared address space
- Lower memory overhead
```

**Key Concepts:**
- **Context Switching:** CPU switches between processes
- **Scheduling:** Round-robin, priority-based, multi-level
- **Concurrency vs Parallelism:** Multiple tasks vs simultaneous execution

### Memory Management
```
Virtual Memory Layout:
┌──────────────────┐ High Address
│  Stack (grows ↓) │ Local variables, function calls
├──────────────────┤
│  Heap (grows ↑)  │ Dynamic allocation (new/malloc)
├──────────────────┤
│  BSS Segment     │ Uninitialized globals
├──────────────────┤
│  Data Segment    │ Initialized globals
├──────────────────┤
│  Code/Text       │ Program instructions
└──────────────────┘ Low Address
```

**Memory Allocation:**
- **Stack:** Fast, automatic, limited size, LIFO
- **Heap:** Flexible, manual management, fragmentation risk

**Paging & Segmentation:**
- Virtual memory divided into pages
- Swap space for overflow
- Page faults when data not in RAM

### Concurrency
```
Race Condition:
Thread A: Read X (100) → X = X + 1 → Write X (101)
Thread B: Read X (100) → X = X + 1 → Write X (101)
Result: X = 101 (Expected: 102)

Solutions:
- Mutex/Lock: Only one thread at a time
- Semaphore: Count-based access control
- Atomic operations: Uninterruptible operations
```

**Deadlock Conditions:**
1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

---

## 4. Networking

### OSI Model (7 Layers)
```
7. Application  → HTTP, FTP, SMTP (User apps)
6. Presentation → Encryption, compression
5. Session      → Authentication, session management
4. Transport    → TCP, UDP (End-to-end delivery)
3. Network      → IP, routing (Path determination)
2. Data Link    → MAC, switching (Node-to-node)
1. Physical     → Cables, signals (Bits)
```

### TCP vs UDP
```
TCP (Transmission Control Protocol):
- Connection-oriented (handshake)
- Reliable, ordered delivery
- Flow control, congestion control
- Use: HTTP, SSH, email
- Overhead: Higher

UDP (User Datagram Protocol):
- Connectionless
- Fast, no guarantees
- No ordering, no retransmission
- Use: Video streaming, DNS, gaming
- Overhead: Lower
```

### HTTP/HTTPS
```
HTTP Request:
GET /api/users HTTP/1.1
Host: example.com
Authorization: Bearer token
Content-Type: application/json

HTTP Response:
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1234

{"users": [...]}

Status Codes:
2xx: Success (200 OK, 201 Created)
3xx: Redirect (301 Moved, 304 Not Modified)
4xx: Client Error (400 Bad Request, 401 Unauthorized, 404 Not Found)
5xx: Server Error (500 Internal Error, 503 Service Unavailable)
```

**HTTPS = HTTP + TLS/SSL:**
- Encrypted communication
- Certificate-based authentication
- Prevents man-in-the-middle attacks

### Load Balancing
```
Client Requests
     ↓
[Load Balancer]
   ↙  ↓  ↘
Server1 Server2 Server3

Algorithms:
- Round Robin: Rotate sequentially
- Least Connections: Server with fewest active connections
- IP Hash: Same client → same server
- Weighted: Distribute based on capacity
```

### DNS (Domain Name System)
```
www.example.com → 93.184.216.34

Hierarchy:
Root (.) → TLD (.com) → Domain (example) → Subdomain (www)

Query Process:
Browser Cache → OS Cache → Router Cache
→ ISP DNS → Root → TLD → Authoritative DNS
```

---

## 5. Key Takeaways

### For Architects
1. **Choose Right Data Structure:** Affects performance drastically
2. **Understand Complexity:** Know when O(n²) becomes a problem
3. **Memory Management:** Stack vs heap trade-offs in production
4. **Concurrency Issues:** Design thread-safe systems
5. **Network Protocols:** TCP for reliability, UDP for speed
6. **CAP Theorem Preview:** Consistency, Availability, Partition tolerance

### Practice Resources
- **LeetCode/HackerRank:** Algorithm practice
- **System Design Primer:** GitHub repository
- **Operating Systems: Three Easy Pieces:** Free textbook
- **Computer Networking: A Top-Down Approach:** Kurose & Ross

### Next Steps
Master these fundamentals before moving to architecture patterns. They're referenced constantly in system design discussions.

---

## Visual Learning Resources

```mermaid
graph TD
    A[Data Structures] --> B[Arrays/Lists]
    A --> C[Trees/Graphs]
    A --> D[Hash Tables]
    
    E[Algorithms] --> F[Sorting/Searching]
    E --> G[Graph Algorithms]
    E --> H[Dynamic Programming]
    
    I[OS Concepts] --> J[Process Management]
    I --> K[Memory Management]
    I --> L[Concurrency]
    
    M[Networking] --> N[Protocols]
    M --> O[Load Balancing]
    M --> P[DNS]
    
    style A fill:#e1f5ff
    style E fill:#ffe1e1
    style I fill:#e1ffe1
    style M fill:#ffe1ff
```

**Remember:** These aren't just interview topics—they're the foundation for every architectural decision you'll make!
