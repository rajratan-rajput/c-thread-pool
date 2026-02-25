<h1 align="center">🧵 C Thread Pool</h1>
<h3 align="center">POSIX Multithreaded Thread Pool Implementation in C</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c" />
  <img src="https://img.shields.io/badge/Concurrency-Pthreads-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Linux-black?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/System-POSIX-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

## 🚀 Overview

A high-performance fixed-size thread pool implemented in **C using POSIX threads (pthreads)**.

This project demonstrates deep understanding of:

- Multithreading & concurrency
- Synchronization primitives
- Mutex and condition variables
- Task queue design
- Thread lifecycle management
- Graceful shutdown mechanisms

🔗 Repository: https://github.com/rajratan-rajput/c-thread-pool

---

## 🧠 Systems Concepts Demonstrated

- Thread creation using `pthread_create`
- Thread synchronization using `pthread_mutex_t`
- Thread coordination using `pthread_cond_t`
- Critical section protection
- Producer–Consumer problem implementation
- Bounded task queue design
- Graceful vs immediate shutdown
- Avoidance of race conditions
- Safe resource cleanup using `pthread_join`

---

## 🏗️ Architecture Overview

```
Main Thread (Producer)
        │
        ▼
   Task Queue (Bounded Circular Buffer)
        │
        ▼
Worker Threads (Consumers)
        │
        ▼
Task Execution
```

### Core Components

- `threadpool.c` → Core thread pool implementation
- `threadpool.h` → Public API
- `tests/` → Stress & validation tests
- `Makefile` → Build configuration

---

## ⚙️ Build & Run

### 📌 Requirements

- Linux / WSL
- GCC
- pthread library

### Clone Repository

```bash
git clone https://github.com/rajratan-rajput/c-thread-pool.git
cd c-thread-pool
```

### Build

```bash
make
```

This generates:

- `libthreadpool.a`
- `libthreadpool.so`
- Test executables in `tests/`

---

## 🧪 Running Tests

Navigate to tests directory:

```bash
cd tests
```

### Basic Thread Test

```bash
./thrdtest
```

### Heavy Load Test

```bash
./heavy
```

### Shutdown Behavior Test

```bash
./shutdown
```

---

## 🔎 How It Works Internally

### 1️⃣ Thread Pool Initialization

- Allocates worker threads
- Initializes mutex & condition variable
- Creates bounded task queue

### 2️⃣ Task Submission

- Locks mutex
- Inserts task into queue
- Signals sleeping worker thread
- Unlocks mutex

### 3️⃣ Worker Thread Loop

Each worker continuously:

- Waits on condition variable if queue is empty
- Retrieves task from queue
- Unlocks mutex
- Executes task
- Repeats until shutdown flag is set

### 4️⃣ Shutdown

- Sets shutdown flag
- Broadcasts condition variable
- Joins all threads
- Cleans up resources

---

## 📌 Concurrency Model

This implementation follows the **Producer–Consumer pattern**:

- Main thread acts as Producer
- Worker threads act as Consumers
- Queue acts as shared buffer
- Mutex protects shared state
- Condition variable coordinates execution

---

## 🧪 Example Use Case

Suitable for:

- Server request handling
- Parallel task processing
- CPU-bound workloads
- Batch job execution systems

---

## ⚠ Limitations

- Fixed-size thread pool
- No dynamic resizing
- No task prioritization
- No work stealing

---

## 👨‍💻 Author

**Raj Rajput**  
M.Tech Computer Science & Engineering  
Systems Programming & Operating Systems Enthusiast  

GitHub: https://github.com/rajratan-rajput