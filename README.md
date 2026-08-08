# Computer Science
## 180-Day Computer Science Course Outline

## Course Philosophy

Theory and practice intertwined — every concept is reinforced by building something tangible. Projects escalate in complexity, culminating in a capstone system.

---

## Unit 1: Foundations & Computational Thinking (Days 1–20)

Week 1 (Days 1–5): What is Computer Science?

| Day | Topic | Build |
| --- | --- | --- |
| 1 | Course overview, what CS is (and isn't), abstraction | Set up dev environment (terminal, editor, git) |
| 2 | Number systems: binary, hex, octal | Binary converter tool (CLI) |
| 3 | Boolean logic & logic gates | Logic gate simulator (truth table generator) |
| 4 | Combinational circuits: adders, mux, demux | Half-adder / full-adder simulation |
| 5 | Introduction to algorithms & pseudocode | Solve 3 problems in pseudocode, translate to Python |

Week 2 (Days 6–10): Programming Fundamentals I

| Day | Topic | Build |
| --- | --- | --- |
| 6 | Variables, types, expressions, I/O | Temperature converter, unit converter |
| 7 | Control flow: conditionals, loops | Number guessing game |
| 8 | Functions, scope, modularity | Refactor guessing game into functions; build a calculator |
| 9 | Strings and basic text processing | Caesar cipher encoder/decoder |
| 10 | Debugging techniques & testing basics | Write unit tests for cipher; use a debugger |

Week 3 (Days 11–15): Programming Fundamentals II

| Day | Topic | Build |
| --- | --- | --- |
| 11 | Arrays/Lists — operations, iteration | Statistical calculator (mean, median, mode) |
| 12 | 2D arrays / matrices | Matrix operations library; tic-tac-toe board |
| 13 | Dictionaries / hash maps (intro) | Word frequency counter |
| 14 | File I/O and persistence | Contact book (save/load from file) |
| 15 | **Mini-Project Day** | Build a CLI quiz app with scoring and file persistence |

Week 4 (Days 16–20): Complexity & Recursion

| Day | Topic | Build |
| --- | --- | --- |
| 16 | Intro to Big-O: $O(1)$, $O(n)$, $O(n^2)$ | Time different loops empirically, plot results |
| 17 | Big-O: $O(\log n)$, $O(n \log n)$; space complexity | Benchmark search algorithms |
| 18 | Recursion: base case, recursive case, call stack | Factorial, Fibonacci, recursive sum |
| 19 | Recursion: divide & conquer | Recursive power, binary search (recursive), Tower of Hanoi |
| 20 | **Mini-Project Day** | Fractal generator (Sierpinski triangle / Koch snowflake using recursion) |

---

## Unit 2: Data Structures (Days 21–55)

<details>
<summary><strong>Week 5 (Days 21–25): Linear Structures — Arrays & Linked Lists</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 21 | Abstract Data Types vs. Data Structures | Design ADT interfaces on paper |
| 22 | Dynamic arrays: resizing, amortized $O(1)$ append | Implement a dynamic array class from scratch |
| 23 | Singly linked lists: insert, delete, traverse | Implement singly linked list with full API |
| 24 | Doubly linked lists, sentinel nodes | Implement doubly linked list; compare performance |
| 25 | Linked list problems | Reverse a list, detect cycle (Floyd's), merge two sorted lists |

</details>

<details>
<summary><strong>Week 6 (Days 26–30): Stacks & Queues</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 26 | Stacks: LIFO, operations, array-based implementation | Implement a stack class |
| 27 | Stack applications | Balanced parentheses checker; infix-to-postfix converter |
| 28 | Queues: FIFO, circular buffer implementation | Implement a queue (array-based circular buffer) |
| 29 | Deques and priority queues (intro) | Implement a deque; simulate a print queue |
| 30 | **Mini-Project Day** | Postfix expression evaluator / RPN calculator |

</details>

<details>
<summary><strong>Week 7 (Days 31–35): Trees I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 31 | Tree terminology: root, leaf, height, depth | Tree node class; build trees manually |
| 32 | Binary trees: properties, traversals (in/pre/post-order) | Implement traversals recursively and iteratively |
| 33 | Binary Search Trees: insert, search | Implement BST with insert and lookup |
| 34 | BST: delete, min/max, successor/predecessor | Complete BST implementation |
| 35 | BST analysis: balanced vs. degenerate, $O(\log n)$ vs $O(n)$ | Visualize BST with different insertion orders (text-based or graphical) |

</details>

<details>
<summary><strong>Week 8 (Days 36–40): Trees II — Balanced Trees & Heaps</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 36 | AVL trees: rotations (LL, RR, LR, RL) | Implement AVL insert with rotations |
| 37 | Red-Black trees (conceptual); self-balancing tradeoffs | Visualize rotation animations (or use existing tool) |
| 38 | Heaps: binary heap property, array representation | Implement a min-heap from scratch |
| 39 | Heap operations: insert ($O(\log n)$), extract-min, heapify ($O(n)$) | Build a priority queue backed by your heap |
| 40 | **Mini-Project Day** | Task scheduler using priority queue (with deadlines & priorities) |

</details>

<details>
<summary><strong>Week 9 (Days 41–45): Hash Tables</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 41 | Hashing: hash functions, collisions, load factor | Implement a basic hash function for strings |
| 42 | Collision resolution: chaining | Implement hash table with chaining |
| 43 | Collision resolution: open addressing (linear, quadratic, double hashing) | Implement hash table with open addressing |
| 44 | Resizing, performance analysis, real-world hash maps | Benchmark your hash table vs. built-in dict |
| 45 | **Mini-Project Day** | Build a spell checker (dictionary lookup + suggestions via edit distance) |

</details>

<details>
<summary><strong>Week 10 (Days 46–50): Graphs I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 46 | Graph terminology: directed/undirected, weighted, degree | Graph class: adjacency list and adjacency matrix representations |
| 47 | BFS: algorithm, $O(V + E)$ complexity | Implement BFS; find shortest path in unweighted graph |
| 48 | DFS: algorithm, applications (cycle detection, topological sort) | Implement DFS (recursive + iterative) |
| 49 | Topological sort | Build a dependency resolver (like a package manager) |
| 50 | Connected components, bipartite check | Implement connected-components finder |

</details>

<details>
<summary><strong>Week 11 (Days 51–55): Graphs II</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 51 | Dijkstra's algorithm: weighted shortest path | Implement Dijkstra's with your priority queue |
| 52 | Bellman-Ford: negative weights, cycle detection | Implement Bellman-Ford; detect negative cycles |
| 53 | Minimum Spanning Trees: Kruskal's (with Union-Find) | Implement Union-Find + Kruskal's |
| 54 | Prim's algorithm; MST applications | Implement Prim's; compare with Kruskal's |
| 55 | **🔨 Project 1 (Start)** | **GPS/Map Router**: Load a graph of a city, find shortest paths, visualize routes |

</details>

---

## Unit 3: Algorithms (Days 56–95)

<details>
<summary><strong>Week 12 (Days 56–60): Sorting I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 56 | Sorting problem definition; stability; comparison model | Implement bubble sort; visualize swaps |
| 57 | Selection sort, insertion sort | Implement both; benchmark on various inputs |
| 58 | Merge sort: divide & conquer, $O(n \log n)$ | Implement merge sort (recursive + iterative) |
| 59 | Quick sort: partitioning, pivot selection, average vs. worst case | Implement quicksort with multiple pivot strategies |
| 60 | Sorting comparison & lower bound $\Omega(n \log n)$ | **Sorting visualizer** (animate all 4 algorithms side by side) |

</details>

<details>
<summary><strong>Week 13 (Days 61–65): Sorting II & Searching</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 61 | Heap sort | Implement heap sort using your heap |
| 62 | Non-comparison sorts: counting sort, radix sort | Implement counting sort and radix sort |
| 63 | Binary search: invariants, edge cases | Implement binary search + variants (lower/upper bound) |
| 64 | Search in rotated arrays, interpolation search | Solve 5 binary search problems |
| 65 | **Mini-Project Day** | Build a search engine index: sort documents, binary search for terms |

</details>

<details>
<summary><strong>Week 14 (Days 66–70): Dynamic Programming I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 66 | Overlapping subproblems, optimal substructure | Fibonacci: naive → memoized → tabulated |
| 67 | 1D DP: climbing stairs, coin change | Solve 4 problems with memoization and tabulation |
| 68 | 2D DP: grid paths, longest common subsequence (LCS) | Implement LCS with backtracking to recover the subsequence |
| 69 | 0/1 Knapsack problem | Implement knapsack; print selected items |
| 70 | Edit distance (Levenshtein) | Build a fuzzy string matcher using edit distance |

</details>

<details>
<summary><strong>Week 15 (Days 71–75): Dynamic Programming II</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 71 | Longest Increasing Subsequence ($O(n \log n)$ solution) | Implement both $O(n^2)$ and $O(n \log n)$ versions |
| 72 | DP on trees, interval DP (matrix chain multiplication) | Implement matrix chain multiplication |
| 73 | DP optimization: space optimization, state reduction | Refactor previous solutions to use $O(n)$ space |
| 74 | DP review and problem-solving session | Solve 5 mixed DP problems |
| 75 | **Mini-Project Day** | **DNA Sequence Aligner** using edit distance / LCS |

</details>

<details>
<summary><strong>Week 16 (Days 76–80): Greedy Algorithms & Backtracking</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 76 | Greedy strategy: when it works, exchange argument | Activity selection, fractional knapsack |
| 77 | Huffman coding: optimal prefix codes | Build a Huffman encoder/decoder (file compressor) |
| 78 | Backtracking: framework, pruning | N-Queens solver |
| 79 | Backtracking: Sudoku solver | Build a Sudoku solver with constraint propagation |
| 80 | Backtracking: subsets, permutations, combinations | Generate all subsets; solve word search |

</details>

<details>
<summary><strong>Week 17 (Days 81–85): String Algorithms</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 81 | Naive string matching, Rabin-Karp (rolling hash) | Implement Rabin-Karp |
| 82 | KMP algorithm: failure function, $O(n + m)$ matching | Implement KMP |
| 83 | Tries: insert, search, prefix matching | Implement a trie |
| 84 | Trie applications: autocomplete, longest prefix | Build an autocomplete engine |
| 85 | **🔨 Project 2 (Start)** | **File Compression Tool**: Huffman coding on real files with trie-based decode |

</details>

<details>
<summary><strong>Week 18 (Days 86–90): Advanced Graph Algorithms</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 86 | Floyd-Warshall: all-pairs shortest paths | Implement Floyd-Warshall |
| 87 | Strongly connected components (Tarjan's / Kosaraju's) | Implement Kosaraju's algorithm |
| 88 | Network flow: Ford-Fulkerson, max-flow min-cut theorem | Implement Ford-Fulkerson with BFS (Edmonds-Karp) |
| 89 | Bipartite matching as a flow problem | Solve a matching problem (job assignment) |
| 90 | A* search algorithm, heuristics | Implement A* for pathfinding on a grid |

</details>

<details>
<summary><strong>Week 19 (Days 91–95): Computational Complexity Theory</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 91 | Decision problems, $P$ class, verification | Formalize problems as decision problems |
| 92 | $NP$, $NP$-complete, reductions | Reduce 3-SAT to Independent Set (on paper) |
| 93 | Classic $NP$-complete problems: SAT, TSP, vertex cover | Implement brute-force TSP; observe exponential blowup |
| 94 | Approximation algorithms, heuristics for NP-hard problems | Implement 2-approximation for TSP (MST-based) |
| 95 | Review & problem-solving marathon | Solve a mixed set of algorithm problems (timed) |

</details>

---

## Unit 4: Systems & Architecture (Days 96–130)

<details>
<summary><strong>Week 20 (Days 96–100): Computer Architecture</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 96 | Von Neumann architecture, CPU components, instruction cycle | Diagram a CPU; trace an instruction |
| 97 | Assembly language basics: registers, MOV, ADD, JMP | Write simple x86 or RISC-V assembly programs |
| 98 | Memory hierarchy: cache, RAM, disk; locality | Write programs that demonstrate cache effects; benchmark |
| 99 | Instruction pipelining, hazards | Simulate a 5-stage pipeline on paper |
| 100 | **Mini-Project Day** | **Build a simple CPU emulator** (fetch-decode-execute for a toy ISA) |

</details>

<details>
<summary><strong>Week 21 (Days 101–105): Operating Systems I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 101 | OS roles: process management, memory, file systems | Explore `/proc` on Linux; list processes programmatically |
| 102 | Processes: creation, states, PCB, context switching | Fork processes in C; build a process monitor |
| 103 | Threads: concurrency vs. parallelism, race conditions | Multi-threaded counter (observe race conditions) |
| 104 | Synchronization: mutexes, semaphores, deadlock | Fix race conditions; implement producer-consumer |
| 105 | Scheduling: FCFS, SJF, Round Robin, priority | Build a CPU scheduler simulator |

</details>

<details>
<summary><strong>Week 22 (Days 106–110): Operating Systems II</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 106 | Memory management: paging, page tables, TLB | Simulate page table lookups |
| 107 | Virtual memory: page faults, replacement (LRU, FIFO, Clock) | Implement page replacement simulator |
| 108 | File systems: inodes, directories, FAT vs. ext | Build a simple in-memory file system |
| 109 | I/O: device drivers, interrupts, DMA | Extend your file system with buffered I/O |
| 110 | **🔨 Project 3 (Start)** | **Build a shell**: parsing commands, forking processes, pipes, redirection |

</details>

<details>
<summary><strong>Week 23 (Days 111–115): Networking I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 111 | OSI model, TCP/IP stack overview | Use Wireshark to inspect packets |
| 112 | Application layer: HTTP, DNS, request/response | Build a simple HTTP client (raw sockets) |
| 113 | Transport layer: TCP (3-way handshake, reliability), UDP | Implement a chat app over UDP |
| 114 | TCP: flow control, congestion control | Add reliability to your UDP chat (manual ACKs) |
| 115 | Network layer: IP addressing, subnetting, routing basics | Subnet calculator tool |

</details>

<details>
<summary><strong>Week 24 (Days 116–120): Networking II</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 116 | Socket programming: TCP server & client | Build an echo server; handle multiple clients |
| 117 | Concurrency in servers: threads, select/poll, event loops | Build a multi-client chat server |
| 118 | HTTP protocol deep dive: methods, headers, status codes | Build a basic HTTP server from scratch |
| 119 | REST APIs, JSON, statelessness | Add REST endpoints to your HTTP server |
| 120 | **Mini-Project Day** | **Build a web scraper** or a **URL shortener API** |

</details>

<details>
<summary><strong>Week 25 (Days 121–125): Databases I</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 121 | Relational model: tables, keys, relationships | Design a schema for a library system |
| 122 | SQL: SELECT, INSERT, UPDATE, DELETE, JOINs | Solve 15 SQL exercises |
| 123 | Indexing: B-trees, hash indexes, query plans | Add indexes; use EXPLAIN to analyze queries |
| 124 | Transactions: ACID, isolation levels, concurrency control | Demonstrate anomalies; test isolation levels |
| 125 | Normalization: 1NF, 2NF, 3NF, BCNF | Normalize a denormalized dataset |

</details>

<details>
<summary><strong>Week 26 (Days 126–130): Databases II</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 126 | Storage engines: how a DB stores data on disk, pages, buffer pool | Implement a simple page-based storage engine |
| 127 | Write-ahead logging, crash recovery | Add WAL to your storage engine |
| 128 | NoSQL overview: key-value, document, graph stores | Build a simple key-value store |
| 129 | Database design patterns, ORMs, connection pooling | Integrate a DB into a small app |
| 130 | **🔨 Project 4 (Start)** | **Build a mini relational database**: parser → planner → executor → storage (simplified) |

</details>

---

## Unit 5: Software Engineering & Design (Days 131–150)

<details>
<summary><strong>Week 27 (Days 131–135): Object-Oriented Programming & Design</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 131 | OOP principles: encapsulation, inheritance, polymorphism | Model a zoo/library/game with classes |
| 132 | SOLID principles | Refactor bad code to follow SOLID |
| 133 | Design patterns I: Singleton, Factory, Observer | Implement each pattern in a mini-app |
| 134 | Design patterns II: Strategy, Decorator, Command | Build a text editor with undo (Command pattern) |
| 135 | Composition vs. inheritance; dependency injection | Refactor inheritance-heavy code to use composition |

</details>

<details>
<summary><strong>Week 28 (Days 136–140): Software Engineering Practices</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 136 | Version control deep dive: branching, merging, rebasing | Practice Git workflows (feature branches, PRs) |
| 137 | Testing: unit, integration, end-to-end; TDD | Write a module using strict TDD |
| 138 | Clean code: naming, functions, comments, refactoring | Refactor a messy codebase |
| 139 | CI/CD: automated testing, deployment pipelines | Set up a GitHub Actions pipeline for a project |
| 140 | Code review, documentation, technical debt | Review a peer's code; write documentation |

</details>

<details>
<summary><strong>Week 29 (Days 141–145): System Design</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 141 | System design fundamentals: scalability, load balancing | Design a URL shortener on paper |
| 142 | Caching: strategies (LRU, LFU, write-through), CDN | Implement an LRU cache from scratch (hash map + doubly linked list) |
| 143 | Message queues, async processing, pub/sub | Build a simple in-memory message queue |
| 144 | Distributed systems intro: CAP theorem, consistency models | Discuss tradeoffs; design a distributed KV store |
| 145 | Microservices vs. monolith; API design best practices | Break a monolith into services (design exercise) |

</details>

<details>
<summary><strong>Week 30 (Days 146–150): Security & Practical Tooling</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 146 | Security fundamentals: CIA triad, threat modeling | Threat model your previous projects |
| 147 | Cryptography: symmetric (AES), asymmetric (RSA), hashing (SHA) | Implement a simple RSA demo; hash passwords with bcrypt |
| 148 | Common vulnerabilities: SQL injection, XSS, CSRF | Exploit and patch vulnerabilities in a demo app |
| 149 | Authentication & authorization: sessions, tokens, OAuth | Add JWT auth to a REST API |
| 150 | **🔨 Project 5 (Start)** | **Full-stack web application** with auth, DB, REST API, and a frontend |

</details>

---

## Unit 6: Specialized Topics &Tic (Days 151–170)

<details>
<summary><strong>Week 31 (Days 151–155): Functional Programming & Language Theory</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 151 | Functional programming: immutability, pure functions, higher-order functions | Rewrite problems in functional style |
| 152 | Map, filter, reduce; closures; currying | Build a data pipeline with functional composition |
| 153 | Language theory: grammars, BNF, parsing | Write a BNF grammar for arithmetic expressions |
| 154 | Lexing and parsing: tokenizer, recursive descent parser | Build a lexer + parser for a calculator language |
| 155 | **Mini-Project Day** | **Build an interpreter** for a toy language (variables, arithmetic, conditionals) |

</details>

<details>
<summary><strong>Week 32 (Days 156–160): Machine Learning & AI Foundations</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 156 | AI overview; supervised vs. unsupervised learning | Classify data by hand; understand the task |
| 157 | Linear regression: gradient descent, cost function $J(\theta) = \frac{1}{2m}\sum(h_\theta(x) - y)^2$ | Implement linear regression from scratch |
| 158 | Classification: logistic regression, decision boundaries | Implement logistic regression |
| 159 | Decision trees, overfitting, train/test split | Build a decision tree classifier |
| 160 | Neural networks: perceptron, backpropagation intuition | Implement a single-layer perceptron; XOR problem with a 2-layer net |

</details>

<details>
<summary><strong>Week 33 (Days 161–165): Parallel & Distributed Computing</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 161 | Parallelism: Amdahl's law, data vs. task parallelism | Parallelize matrix multiplication; measure speedup |
| 162 | Concurrency models: shared memory, message passing | Implement dining philosophers |
| 163 | MapReduce paradigm | Implement a MapReduce word count (simulated) |
| 164 | Distributed consensus: Raft (simplified) | Simulate leader election in Raft |
| 165 | **Mini-Project Day** | **Parallel web crawler** (multi-threaded, respects robots.txt) |

</details>

<details>
<summary><strong>Week 34 (Days 166–170): Electives & Modern CS</strong></summary>

| Day | Topic | Build |
| --- | --- | --- |
| 166 | Computer graphics: rasterization, ray tracing basics | Build a simple ray tracer (render spheres) |
| 167 | Intro to compilers: front-end (lexing/parsing), IR, code gen | Extend your interpreter to compile to bytecode |
| 168 | Bytecode and virtual machines | Build a stack-based VM that runs your bytecode |
| 169 | Ethics in CS: bias, privacy, environmental impact | Analyze a case study; write a reflection |
| 170 | **Review & prep for capstone** | Brainstorm capstone; write a design document |

</details>

---

## Unit 7: Capstone Project (Days 171–180)

<details>
<summary><strong>Days 171–180: Capstone — Build a Significant System</strong></summary>

Students choose **one** major project (or propose their own of equivalent scope):

**Option A:** Build a **programming language** (lexer → parser → type checker → interpreter/compiler → VM)

**Option B:** Build a **distributed key-value store** (client/server, replication, consensus, persistence)

**Option C:** Build a **search engine** (web crawler → indexer → ranking algorithm → query interface)

**Option D:** Build a **game engine** (rendering, physics, ECS architecture, scripting)

| Day | Milestone |
| --- | --- |
| 171 | Finalize design doc, architecture diagram, tech stack |
| 172 | Core data structures and interfaces |
| 173 | Core algorithm / engine implementation |
| 174 | Integration of components |
| 175 | Feature completion (MVP) |
| 176 | Testing, edge cases, error handling |
| 177 | Performance profiling and optimization |
| 178 | Documentation, README, code cleanup |
| 179 | Presentation prep; demo rehearsal |
| 180 | **Demo Day**: Present capstone, code walkthrough, Q&A |

</details>

---

## Summary of Major Builds

| # | Project | Days | Key Concepts Applied |
| --- | --- | --- | --- |
| 1 | GPS / Map Router | 55–58 | Graphs, Dijkstra's, A*, priority queues |
| 2 | File Compression Tool | 85–88 | Huffman coding, tries, bit manipulation |
| 3 | Unix Shell | 110–113 | Processes, fork/exec, pipes, OS concepts |
| 4 | Mini Relational Database | 130–135 | B-trees, parsing, storage, query execution |
| 5 | Full-Stack Web App | 150–155 | Networking, REST, auth, databases, frontend |
| 6 | Capstone | 171–180 | Everything — design, algorithms, systems |

---

## Key Metrics

- **Theory days:** ~90
- **Build / project days:** ~90
- **Mini-projects:** 10+
- **Major projects:** 6
- **Algorithms implemented from scratch:** 40+
- **Data structures implemented:** 15+
- **Languages touched:** Python (primary), C (systems), SQL, Assembly (brief), JavaScript (web)

Week 1