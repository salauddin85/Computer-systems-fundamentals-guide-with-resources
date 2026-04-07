# 🖥️ Computer Systems Fundamentals
### A Complete Guide for Software Engineers & Developers

> **"You can't be a great software engineer without understanding what's happening beneath the abstractions."**

---

<div align="center">

![Maintained](https://img.shields.io/badge/Maintained-Yes-green)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Advanced-blue)
![Topics](https://img.shields.io/badge/Topics-9%20Core%20Areas-purple)
![License](https://img.shields.io/badge/License-MIT-orange)

**Author:** MD. Salauddin · Junior Software Developer · [PEPOLTEK LTD](https://pepoltek.com)

</div>

---

## 📌 Why This Guide Exists

Most developers learn frameworks, libraries, and tools — but skip the **fundamentals** that make everything work underneath. This guide was built to fix that.

Whether you are a junior developer trying to write better code, or a senior engineer debugging performance issues at 3 AM — understanding computer systems at a deep level is what separates **good** engineers from **great** ones.

This repository is a structured, progressive roadmap covering **9 core areas** of computer systems — from how a CPU executes a single instruction, all the way to how your database survives a power failure.

---

## 🗺️ Recommended Learning Order

Follow this order. Each topic builds on the previous one.

```
① CPU Execution
       ↓
② Memory System
       ↓
③ Operating System
       ↓
④ Concurrency & Multithreading
       ↓
⑤ I/O & File System
       ↓
⑥ Networking (Low-Level)
       ↓
⑦ Database Internals
       ↓
⑧ Compiler Design
       ↓
⑨ Security
```

---

## 📚 Table of Contents

- [① CPU Execution](#-1-cpu-execution)
- [② Memory System](#-2-memory-system)
- [③ Operating System](#-3-operating-system)
- [④ Concurrency & Multithreading](#-4-concurrency--multithreading)
- [⑤ I/O & File System](#-5-io--file-system)
- [⑥ Networking (Low-Level)](#-6-networking-low-level)
- [⑦ Database Internals](#-7-database-internals)
- [⑧ Compiler Design](#-8-compiler-design)
- [⑨ Security](#-9-security)
- [🛠️ How to Practice](#%EF%B8%8F-how-to-practice)
- [🌐 Global Resource Hub](#-global-resource-hub)

---

## ⚙️ 1. CPU Execution

> **"The CPU is the beating heart of every program you have ever written."**

### What Is It?

The CPU executes your code as machine instructions — one by one (or out of order, if it is smart enough). Understanding this gives you superpowers in performance debugging.

### Core Concepts

| Concept | What It Means |
|---|---|
| **Fetch → Decode → Execute** | The three-step cycle a CPU runs for every instruction |
| **Registers** | Tiny, ultra-fast storage inside the CPU (PC, SP, IR, GPR) |
| **ALU** | Arithmetic Logic Unit — does all math and logic |
| **Clock Speed (Hz)** | How many cycles per second the CPU can do |
| **Instruction Pipeline** | Overlapping multiple instruction stages for speed |
| **Branch Prediction** | CPU guessing which `if` path to execute before it knows |
| **Superscalar Execution** | Running multiple instructions simultaneously |
| **Cache (L1 / L2 / L3)** | Small, fast memory between CPU and RAM |
| **RISC vs CISC** | Two ISA philosophies — ARM (RISC) vs x86 (CISC) |
| **Out-of-Order Execution** | CPU reordering instructions for efficiency |

### Learning Path

```
1. Understand what a CPU physically does (watch: "How a CPU Works" – In One Lesson)
2. Learn register types — Program Counter, Stack Pointer, Instruction Register
3. Study the instruction lifecycle: fetch → decode → execute → writeback
4. Understand clock cycles and what "3GHz" actually means
5. Learn pipelining — how CPUs overlap stages (and what causes stalls)
6. Study cache hierarchy: why L1 miss is catastrophic for performance
7. Deep dive: branch prediction and speculative execution
8. Advanced: out-of-order execution, Tomasulo algorithm
9. Project: build a simple CPU simulator in Python or C
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **Computer Systems: A Programmer's Perspective (CS:APP)** — Bryant & O'Hallaron | Beginner → Advanced |
| 📖 Book | **Computer Organization and Design** — Patterson & Hennessy | Intermediate |
| 🎓 Course | **nand2tetris** — nand2tetris.org (Build a computer from scratch!) | Beginner |
| 🎓 Course | **MIT 6.004** — Computation Structures (OCW, free) | Intermediate |
| 📺 YouTube | **Branch Education** — CPU architecture animations | Beginner |
| 📺 YouTube | **Ben Eater** — 8-bit CPU build on breadboard | Intermediate |
| 🔧 Tool | **GDB** — Debug at the assembly level | All levels |

---

## 🧠 2. Memory System

> **"Every bug involving pointers, heap corruption, or performance is a memory bug."**

### What Is It?

Memory is the hierarchy of storage — from CPU registers (nanoseconds) to SSD (milliseconds). How your program uses memory determines its correctness and performance.

### Core Concepts

| Concept | What It Means |
|---|---|
| **Stack** | Automatic memory for local variables and function calls |
| **Heap** | Dynamic memory — you allocate, you free |
| **Virtual Memory** | The illusion that every process has its own RAM |
| **Paging** | Splitting memory into fixed-size pages (usually 4KB) |
| **Page Table** | Maps virtual addresses to physical addresses |
| **TLB** | Translation Lookaside Buffer — a cache for page table lookups |
| **Page Fault** | Accessing a page not in physical memory → OS loads it |
| **Cache Locality** | Programs that access nearby memory are much faster |
| **Memory-Mapped I/O** | Mapping files or devices into the address space |
| **Garbage Collection** | Automatic memory reclamation (GC, reference counting) |

### Learning Path

```
1. Understand RAM vs ROM vs disk — what "memory" actually means
2. Stack vs Heap: where do variables live?
3. Learn pointers and memory addresses (use C or C++)
4. Virtual memory concept: why every process thinks it owns all RAM
5. Paging: how the OS maps virtual → physical addresses
6. TLB and why pointer chasing kills performance
7. Cache levels and spatial/temporal locality — write cache-friendly code
8. Page fault handling and memory swapping
9. Advanced: NUMA architecture, huge pages, memory barriers
10. Project: implement a simple memory allocator (malloc/free)
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **CS:APP** — Chapters 6 & 9 (Cache + Virtual Memory) | Intermediate |
| 📖 Book | **Operating Systems: Three Easy Pieces (OSTEP)** — ostep.org (**FREE**) | Beginner |
| 📰 Blog | **"Hack the Virtual Memory"** — medium.com series | Intermediate |
| 🎓 Course | **MIT 6.004 OCW** | Intermediate |
| 📺 YouTube | **Computerphile** — Virtual Memory explained | Beginner |
| 🔧 Tool | **Valgrind** — Detect memory leaks and errors | Intermediate |
| 🔧 Tool | **AddressSanitizer (ASan)** — Memory error detection | Intermediate |

---

## 🖥️ 3. Operating System

> **"The OS is the government of your computer — you may not notice it until something goes wrong."**

### What Is It?

The OS manages hardware resources and provides an interface for programs to run safely and efficiently. Understanding the OS tells you exactly what happens when your code calls `open()`, `fork()`, or `malloc()`.

### Core Concepts

| Concept | What It Means |
|---|---|
| **Kernel** | The core OS code running in privileged mode |
| **System Calls** | How user programs ask the kernel for services |
| **Process** | A running program with its own memory space |
| **Thread** | A lightweight unit of execution inside a process |
| **Context Switch** | CPU switching from one process/thread to another |
| **Scheduler** | Decides which process runs next (CFS in Linux) |
| **Fork / Exec** | How new processes are created |
| **File Descriptor** | An integer handle representing an open file or socket |
| **Signals** | Asynchronous notifications sent to a process |
| **IPC** | Inter-Process Communication (pipes, sockets, shared memory) |

### Learning Path

```
1. What is an OS? Kernel vs userspace — the privilege boundary
2. System calls: what happens when you call read() or write()?
3. Process lifecycle: fork() → exec() → wait() → exit()
4. Use strace to watch system calls in real time
5. CPU scheduling algorithms: FIFO, Round Robin, CFS
6. Context switching: what actually gets saved and restored?
7. Memory management: how the OS gives processes virtual memory
8. IPC mechanisms: pipes, signals, message queues, shared memory
9. Advanced: write a kernel module for Linux
10. Project: build a mini shell (sh) that supports pipes and redirection
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **Operating Systems: Three Easy Pieces (OSTEP)** — ostep.org (**FREE**) | Beginner → Advanced |
| 📖 Book | **Linux Kernel Development** — Robert Love | Advanced |
| 📖 Book | **The Linux Programming Interface** — Michael Kerrisk | Intermediate |
| 🎓 Course | **MIT xv6** — A teaching OS you can read and modify | Intermediate |
| 🎓 Course | **Berkeley CS162 OCW** | Intermediate |
| 🔧 Tool | **strace** — Trace system calls live | Intermediate |
| 🔧 Tool | **htop / top / /proc** — Inspect running OS internals | Beginner |
| 🔧 Tool | **OSDev Wiki** — osdev.org | Advanced |

---

## 🔀 4. Concurrency & Multithreading

> **"Concurrency bugs are the hardest bugs to find. They are invisible — until production."**

### What Is It?

Concurrency is about doing multiple things at the same time — or appearing to. It introduces a class of bugs (race conditions, deadlocks) that are notoriously hard to reproduce and debug.

### Core Concepts

| Concept | What It Means |
|---|---|
| **Race Condition** | Two threads accessing shared data with unpredictable results |
| **Mutex** | Mutual exclusion lock — only one thread at a time |
| **Semaphore** | A signaling mechanism (counting or binary) |
| **Deadlock** | Thread A waits for B, B waits for A — forever |
| **Livelock** | Threads keep responding to each other but make no progress |
| **Atomic Operation** | An operation that completes without interruption |
| **Memory Ordering** | Rules for when writes become visible to other threads |
| **Thread Pool** | Reusable worker threads to avoid creation overhead |
| **Async / Await** | Cooperative concurrency without blocking threads |
| **Lock-Free** | Algorithms using atomic ops instead of locks |

### Learning Path

```
1. Thread vs Process — what is shared, what is not?
2. Create and join threads (pthreads in C, or Thread in Java/Python)
3. Trigger a race condition intentionally — see what breaks
4. Fix it with a mutex — understand the cost of locking
5. Classic problems: Producer-Consumer, Readers-Writers, Dining Philosophers
6. Deadlock: how it happens, how to avoid it (lock ordering)
7. Async I/O model: epoll (Linux), kqueue (BSD), IOCP (Windows)
8. Memory ordering and why volatile is not enough
9. Advanced: lock-free queue with Compare-And-Swap (CAS)
10. Project: build a thread-safe work queue or connection pool
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **OSTEP — Concurrency Chapters** — ostep.org (**FREE**) | Beginner |
| 📖 Book | **Java Concurrency in Practice** — Brian Goetz | Intermediate |
| 📖 Book | **The Art of Multiprocessor Programming** — Herlihy & Shavit | Advanced |
| 🎓 Course | **Go Concurrency Patterns** — tour.golang.org | Intermediate |
| 📺 YouTube | **Jake Archibald: In The Loop** — Event loop visual | Beginner |
| 🔧 Tool | **ThreadSanitizer (TSan)** — Detect race conditions | Intermediate |
| 🔧 Tool | **Helgrind (Valgrind)** — Deadlock and race detection | Intermediate |

---

## 📂 5. I/O & File System

> **"Every read() and write() is a journey through layers you never see."**

### What Is It?

I/O is how programs talk to the outside world — files, devices, networks. File systems are how data is organized and persisted on storage devices.

### Core Concepts

| Concept | What It Means |
|---|---|
| **VFS (Virtual File System)** | Abstraction layer — everything looks like a file |
| **Inode** | A data structure storing file metadata (not the name!) |
| **Dentry (Directory Entry)** | Maps a filename to an inode |
| **ext4 / NTFS / FAT32** | Common file system implementations |
| **Buffered I/O** | Kernel buffers reads/writes for efficiency |
| **Direct I/O (O_DIRECT)** | Bypass kernel buffer — for databases |
| **mmap()** | Map a file directly into process address space |
| **Journaling** | Writing a log before actual changes — for crash recovery |
| **Block Device** | Storage accessed in fixed-size blocks |
| **FUSE** | Write your own file system in user space |

### Learning Path

```
1. File descriptors: open(), read(), write(), close() in C
2. Buffered vs unbuffered I/O — what fflush() actually does
3. Understand inode structure: what is in a file?
4. VFS abstraction: why you can read a network file like a local file
5. Study ext4 on-disk layout: superblock, block groups, inodes
6. Journaling: how the FS recovers from a sudden power cut
7. mmap() for memory-mapped files — used in databases and runtimes
8. O_DIRECT and why databases bypass the page cache
9. Advanced: implement a tiny FUSE file system
10. Project: build a simple key-value store backed by a log file
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **OSTEP — Persistence Chapters** — ostep.org (**FREE**) | Beginner |
| 📖 Book | **The Linux Programming Interface** — Michael Kerrisk | Intermediate |
| 📰 Blog | **ext4 wiki** — ext4.wiki.kernel.org | Intermediate |
| 🎓 Tutorial | **Writing a FUSE File System** — various blog posts | Intermediate |
| 📰 Blog | **Beej's Guide to Unix IPC** — beej.us (**FREE**) | Beginner |
| 🔧 Tool | **strace** — Watch every file syscall | Intermediate |
| 🔧 Tool | **lsof** — List all open file descriptors | Beginner |
| 🔧 Tool | **debugfs** — Inspect ext4 file system internals | Advanced |

---

## 🌐 6. Networking (Low-Level)

> **"Every HTTP request you make is 7 layers of engineering working perfectly together."**

### What Is It?

Networking is how machines talk to each other. At the low level, this means packets, bytes, sockets, and protocols — not REST APIs.

### Core Concepts

| Concept | What It Means |
|---|---|
| **OSI Model** | 7 layers: Physical → Data Link → Network → Transport → Session → Presentation → Application |
| **TCP/IP Model** | Simplified 4-layer model used in practice |
| **IP Address & Subnet** | Logical addressing of machines on a network |
| **TCP Handshake** | SYN → SYN-ACK → ACK — connection establishment |
| **UDP** | Connectionless, no guarantees — used in gaming, video |
| **DNS** | Translating domain names to IP addresses |
| **Socket** | Endpoint for sending/receiving data |
| **TLS/SSL** | Encryption on top of TCP — powers HTTPS |
| **HTTP/1.1 vs HTTP/2** | Evolution of web protocol (multiplexing, HPACK) |
| **QUIC** | HTTP/3 transport — UDP-based, faster handshakes |

### Learning Path

```
1. OSI model: understand each layer and what it does
2. IP addresses, subnets, CIDR notation — read a routing table
3. Capture packets with Wireshark — see raw TCP in action
4. TCP three-way handshake deep dive — sequence numbers, ACKs
5. Write a TCP echo server using raw sockets (C or Python)
6. DNS resolution chain: browser → OS → resolver → root → TLD → authoritative
7. HTTP/1.1 wire format — write a raw HTTP client in C
8. TLS handshake: certificates, cipher suites, session keys
9. Advanced: implement QUIC basics or study eBPF networking
10. Project: build a small HTTP server from raw sockets
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **Beej's Guide to Network Programming** — beej.us (**FREE**) | Beginner |
| 📖 Book | **Computer Networks** — Andrew Tanenbaum | Intermediate |
| 📖 Book | **TCP/IP Illustrated Vol. 1** — W. Richard Stevens | Advanced |
| 🎓 Course | **Stanford CS144** — Introduction to Computer Networking (free) | Intermediate |
| 📰 Blog | **Julia Evans (jvns.ca)** — Networking zines and blog posts | Beginner |
| 🔧 Tool | **Wireshark** — Packet capture and analysis | Beginner |
| 🔧 Tool | **curl -v / netcat / telnet** — Manual HTTP testing | Beginner |
| 🔧 Tool | **tcpdump** — Command-line packet sniffer | Intermediate |

---

## 🗄️ 7. Database Internals

> **"Your database is a craft object built from 50 years of hard-won engineering."**

### What Is It?

Databases are not magic black boxes. They are engineered systems with sophisticated data structures, concurrency control, and crash recovery mechanisms underneath.

### Core Concepts

| Concept | What It Means |
|---|---|
| **B-tree / B+tree** | The primary index structure in most databases |
| **LSM Tree** | Log-Structured Merge Tree — used in LevelDB, RocksDB, Cassandra |
| **WAL (Write-Ahead Log)** | Write log before data — ensures durability on crash |
| **MVCC** | Multi-Version Concurrency Control — readers don't block writers |
| **Buffer Pool** | In-memory cache of disk pages managed by the DB engine |
| **Index** | Data structure to speed up queries (B-tree, hash, GiST) |
| **Query Planner** | Decides HOW to execute a SQL query |
| **ACID** | Atomicity, Consistency, Isolation, Durability — correctness guarantees |
| **Isolation Levels** | Read Uncommitted → Read Committed → Repeatable Read → Serializable |
| **Transaction Log** | Complete audit trail of every database change |

### Learning Path

```
1. Why not just use a file? The problems databases solve
2. B+tree: insertion, splitting, and search — draw it by hand
3. Page-based storage: everything on disk is fixed-size pages
4. WAL: how the DB survives a crash mid-transaction
5. MVCC: how PostgreSQL lets readers and writers coexist
6. Index internals: run EXPLAIN ANALYZE on your queries
7. Buffer pool management: LRU replacement policy
8. Query optimizer: cost-based planning, statistics, join order
9. Isolation levels and what anomalies each level prevents
10. Project: build a mini relational DB or key-value store from scratch
    → Reference: "Let's Build a Simple Database" (cstack.github.io)
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **Database Internals** — Alex Petrov | Intermediate → Advanced |
| 📖 Book | **Designing Data-Intensive Applications** — Martin Kleppmann | Intermediate |
| 🎓 Course | **CMU 15-445/645** — Database Systems (free YouTube lectures) | Intermediate |
| 🎓 Tutorial | **cstack.github.io/db_tutorial** — Build SQLite clone in C (**FREE**) | Intermediate |
| 📰 Paper | **Architecture of SQLite** — sqlite.org/arch.html | Intermediate |
| 📰 Paper | **"Dynamo: Amazon's Highly Available Key-Value Store"** (2007) | Advanced |
| 🔧 Tool | **EXPLAIN ANALYZE** (PostgreSQL) — Query plan inspection | Beginner |
| 🔧 Tool | **SQLite source code** — Best-commented DB codebase ever | Advanced |

---

## 📝 8. Compiler Design

> **"When you understand compilers, you understand every programming language at once."**

### What Is It?

A compiler translates human-readable source code into machine instructions. Understanding compilers makes you a better programmer in every language.

### Core Concepts

| Concept | What It Means |
|---|---|
| **Lexer (Tokenizer)** | Breaks source code into tokens (keywords, identifiers, symbols) |
| **Parser** | Builds a tree structure from tokens according to grammar rules |
| **AST** | Abstract Syntax Tree — the structured representation of code |
| **Semantic Analysis** | Type checking, scope resolution, symbol table |
| **IR** | Intermediate Representation — language-agnostic code form |
| **Optimization Passes** | Transformations that make code faster (dead code, inlining) |
| **Code Generation** | Translating IR to target machine code |
| **LLVM** | Compiler infrastructure used by Clang, Rust, Swift |
| **SSA Form** | Static Single Assignment — each variable assigned exactly once |
| **Linker** | Combines compiled object files into an executable |

### Learning Path

```
1. What does a compiler actually do? End-to-end overview
2. Write a lexer — take a string, produce a list of tokens
3. Write a recursive descent parser — produce an AST
4. Implement a symbol table for variable scoping
5. Add type checking — semantic analysis phase
6. Generate three-address code (IR) from the AST
7. Implement one optimization: constant folding or dead code elimination
8. Target a real backend: generate x86 assembly or use LLVM IR
9. Study how LLVM's optimization pipeline works
10. Project: build a complete interpreter for a small language
    → Reference: "Crafting Interpreters" by Robert Nystrom
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 📖 Book | **Crafting Interpreters** — Robert Nystrom — craftinginterpreters.com (**FREE**) | Beginner → Intermediate |
| 📖 Book | **Writing an Interpreter in Go** — Thorsten Ball | Beginner |
| 📖 Book | **Engineering a Compiler** — Cooper & Torczon | Advanced |
| 🎓 Course | **Stanford CS143** — Compilers (free OCW) | Intermediate |
| 🎓 Tutorial | **LLVM Tutorial** — llvm.org/docs/tutorial (**FREE**) | Advanced |
| 📰 Blog | **Eli Bendersky's blog** — eli.thegreenplace.net | Intermediate |
| 🔧 Tool | **godbolt.org** — Compiler Explorer: see your code as assembly | All levels |
| 🔧 Tool | **ANTLR4** — Parser generator tool | Intermediate |

---

## 🔐 9. Security

> **"Security is not a feature. It is the absence of a specific class of bugs."**

### What Is It?

Security is understanding how systems can be broken — and then building them so they cannot be. This covers both low-level exploits and higher-level application security.

### Core Concepts

| Concept | What It Means |
|---|---|
| **CIA Triad** | Confidentiality, Integrity, Availability — the three pillars |
| **Buffer Overflow** | Writing past the end of a buffer into adjacent memory |
| **Stack Smashing** | Overwriting the return address on the stack to redirect execution |
| **SQL Injection** | Injecting malicious SQL into an input field |
| **XSS** | Cross-Site Scripting — injecting scripts into web pages |
| **CSRF** | Cross-Site Request Forgery — tricking a user's browser |
| **Symmetric Encryption** | One key encrypts and decrypts (AES-256) |
| **Asymmetric Encryption** | Public key encrypts, private key decrypts (RSA, ECC) |
| **TLS Handshake** | How two parties agree on keys over an untrusted network |
| **Privilege Escalation** | Gaining higher access than intended |

### Learning Path

```
1. CIA triad: understand the three goals of security
2. OWASP Top 10 — the most common web vulnerabilities
3. Buffer overflow demo: trigger a crash, then control execution (gdb)
4. Symmetric cryptography: AES block cipher, modes (CBC, GCM)
5. Asymmetric cryptography: RSA math — why it works
6. TLS certificate chain: CA, intermediate cert, leaf cert
7. Start CTF challenges: OverTheWire Bandit (beginner friendly)
8. Web security: SQL injection, XSS, CSRF — hands-on with DVWA
9. Cryptopals challenges: implement crypto from scratch
10. Advanced: ROP chains, heap exploitation, kernel pwn
```

### Resources

| Type | Resource | Level |
|---|---|---|
| 🎮 Practice | **OverTheWire Wargames** — overthewire.org (**FREE**) | Beginner |
| 🎮 Practice | **picoCTF** — picoctf.org (**FREE**) | Beginner |
| 🎮 Practice | **pwn.college** — pwn.college (**FREE**) | Intermediate |
| 🎮 Practice | **Cryptopals Challenges** — cryptopals.com (**FREE**) | Intermediate |
| 📖 Book | **Hacking: The Art of Exploitation** — Jon Erickson | Intermediate |
| 📖 Book | **The Web Application Hacker's Handbook** | Intermediate |
| 🎓 Course | **CS50 Cybersecurity** — Harvard (free) | Beginner |
| 🔧 Tool | **DVWA** — Damn Vulnerable Web App (practice target) | Beginner |
| 🔧 Tool | **GDB with PEDA/pwndbg** — Exploit development | Intermediate |
| 🔧 Tool | **Burp Suite Community** — Web security testing | Intermediate |

---

## 🛠️ How to Practice

Reading is 20% of learning. Doing is 80%.

### The Three-Step Method

For every topic in this guide:

**Step 1 — Understand the concept**
Read the recommended resource. Draw diagrams. Explain it to yourself out loud (Feynman technique).

**Step 2 — Inspect the real system**
Use tools like `strace`, `gdb`, `Wireshark`, `EXPLAIN ANALYZE` to see the concept working live on your own machine.

**Step 3 — Build something**
Every topic has a project suggestion. Building forces you to confront all the things you thought you understood but did not.

### Suggested Mini-Projects

| Topic | Project Idea |
|---|---|
| CPU | Simple CPU simulator (fetch → decode → execute) in Python |
| Memory | Implement `malloc()` and `free()` from scratch |
| OS | Build a mini shell with pipes and redirection |
| Concurrency | Thread-safe bounded queue / connection pool |
| I/O & FS | Log-structured key-value store |
| Networking | HTTP/1.1 server from raw TCP sockets |
| Databases | SQLite-like mini database engine |
| Compiler | Interpreter for a small language (Lox from Crafting Interpreters) |
| Security | Solve 10 OverTheWire Bandit levels + 5 picoCTF challenges |

---

## 🌐 Global Resource Hub

### 📖 Essential Books

| Book | Topics | Free? |
|---|---|---|
| **Operating Systems: Three Easy Pieces (OSTEP)** | OS, Memory, Concurrency, I/O | ✅ ostep.org |
| **Computer Systems: A Programmer's Perspective (CS:APP)** | CPU, Memory, Networking, OS | ❌ |
| **Crafting Interpreters** — Robert Nystrom | Compiler Design | ✅ craftinginterpreters.com |
| **Beej's Guide to Network Programming** | Networking | ✅ beej.us |
| **Database Internals** — Alex Petrov | Database | ❌ |
| **Designing Data-Intensive Applications** — Kleppmann | Database, Distributed Systems | ❌ |
| **Hacking: The Art of Exploitation** | Security | ❌ |
| **The Linux Programming Interface** — Kerrisk | OS, I/O | ❌ |

### 🎓 Free Online Courses

| Course | Topic | Link |
|---|---|---|
| **nand2tetris** | CPU, Computer Architecture | nand2tetris.org |
| **MIT 6.004** | CPU, Memory | ocw.mit.edu |
| **CMU 15-445** | Database Internals | YouTube / cs.cmu.edu |
| **Stanford CS143** | Compiler Design | web.stanford.edu/class/cs143 |
| **Stanford CS144** | Networking | cs144.github.io |
| **Berkeley CS162** | Operating Systems | YouTube |
| **MIT xv6** | OS (hands-on) | pdos.csail.mit.edu/6.828 |
| **Harvard CS50 Cybersecurity** | Security | cs50.harvard.edu |

### 🔧 Must-Have Tools

| Tool | Purpose |
|---|---|
| **GDB** | Debug at assembly / C level |
| **Valgrind / ASan** | Memory leak and error detection |
| **strace / ltrace** | Trace system calls and library calls |
| **Wireshark** | Packet capture and network analysis |
| **godbolt.org** | See your code as assembly |
| **htop / /proc** | OS internals inspection |
| **EXPLAIN ANALYZE** | Database query plan inspection |
| **Burp Suite** | Web security testing |

### 📰 Blogs & Websites Worth Bookmarking

| Site | Best For |
|---|---|
| **jvns.ca** (Julia Evans) | Networking, OS, Linux internals |
| **eli.thegreenplace.net** | Compilers, low-level programming |
| **highscalability.com** | Database and systems architecture |
| **brendangregg.com** | Performance, OS profiling, eBPF |
| **lwn.net** | Linux kernel news and deep dives |
| **aphyr.com** (Kyle Kingsbury) | Distributed systems, databases |

---

## 📈 Progress Tracker

Use this checklist as you work through each section.

```
FOUNDATION
[ ] CPU Execution — core concepts understood
[ ] CPU Execution — project completed
[ ] Memory System — core concepts understood
[ ] Memory System — project completed
[ ] Operating System — core concepts understood
[ ] Operating System — project completed

INTERMEDIATE
[ ] Concurrency — core concepts understood
[ ] Concurrency — project completed
[ ] I/O & File System — core concepts understood
[ ] I/O & File System — project completed
[ ] Networking — core concepts understood
[ ] Networking — project completed

ADVANCED
[ ] Database Internals — core concepts understood
[ ] Database Internals — project completed
[ ] Compiler Design — core concepts understood
[ ] Compiler Design — project completed
[ ] Security — core concepts understood
[ ] Security — CTF challenges completed
```

---

## 🤝 Contributing

Contributions are welcome. If you find a broken link, a better resource, or a topic that needs improvement:

1. Fork this repository
2. Create a branch: `git checkout -b improve/topic-name`
3. Make your changes
4. Submit a pull request with a clear description

Please keep the tone beginner-friendly and practical.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

You are free to share, adapt, and build upon this work — just give attribution.

---

<div align="center">

**Built with 🧠 by [MD. Salauddin](https://github.com/salauddin)**

Junior Software Developer · **PEPOLTEK LTD**

*"First, solve the problem. Then, write the code." — John Johnson*

---

⭐ If this guide helped you, please star this repository so others can find it.

</div>
