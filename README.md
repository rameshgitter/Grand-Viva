# 🎓 BTech Grand Viva — Interview Q&A

> **Subjects Covered:** Data Structures & Algorithms · DBMS · Operating Systems · OOP · AI/ML Basics

---

## 📋 Table of Contents

| # | Question |
|---|----------|
| 1 | [What topics are you confident in?](#q1-what-topics-are-you-confident-in) |
| 2 | [What different algorithms are there to solve problems?](#q2-what-different-algorithms-are-there-to-solve-problems) |
| 3 | [What is Divide and Conquer?](#q3-what-is-divide-and-conquer) |
| 4 | [What is Durability in a transaction?](#q4-what-is-durability-in-a-transaction) |
| 5 | [What are ACID properties?](#q5-what-are-acid-properties) |
| 6 | [What is Deadlock in DBMS?](#q6-what-is-deadlock-in-dbms) |
| 7 | [What is a Process?](#q7-what-is-a-process) |
| 8 | [Draw the Process Life Cycle](#q8-draw-the-process-life-cycle) |

---

## Q1. What topics are you confident in?

> **Expected Answer:**

I am confident in the following core Computer Science subjects:

| Subject | Key Areas |
|---------|-----------|
| **Data Structures & Algorithms (DSA)** | Arrays, Trees, Graphs, Sorting, Searching |
| **Database Management Systems (DBMS)** | SQL, Normalization, Transactions, Indexing |
| **Operating Systems (OS)** | Processes, Threads, Scheduling, Memory Management |
| **Object Oriented Programming (OOP)** | Encapsulation, Inheritance, Polymorphism, Abstraction |
| **Basics of AI & ML** | Supervised/Unsupervised Learning, Neural Networks |

---

## Q2. What different algorithms are there to solve problems?

> **Expected Answer:**

There are several algorithmic paradigms used to solve computational problems:

| Algorithm Type | Description | Classic Example |
|----------------|-------------|-----------------|
| **Brute Force** | Try all possible solutions | Linear Search |
| **Divide and Conquer** | Split → Solve → Merge | Merge Sort |
| **Greedy** | Make locally optimal choices | Kruskal's Algorithm |
| **Dynamic Programming** | Store subproblem results (memoization) | 0/1 Knapsack |
| **Backtracking** | Explore and backtrack on failure | N-Queens Problem |
| **Branch and Bound** | Systematic enumeration with pruning | Travelling Salesman |
| **Randomized** | Uses randomness in logic | QuickSort (random pivot) |
| **Recursive** | Function calls itself | Fibonacci, Tower of Hanoi |

---

## Q3. What is Divide and Conquer?

> **Expected Answer:**

**Divide and Conquer** is an algorithmic strategy with three steps:

```
1. DIVIDE   → Break the problem into smaller subproblems
2. CONQUER  → Solve each subproblem recursively
3. COMBINE  → Merge the solutions to get the final answer
```

### ⏱️ General Recurrence Relation

$$T(n) = aT\left(\frac{n}{b}\right) + f(n)$$

| Symbol | Meaning |
|--------|---------|
| `a` | Number of subproblems |
| `n/b` | Size of each subproblem |
| `f(n)` | Cost of dividing + combining |

### 📌 Example — Merge Sort

$$T(n) = 2T\left(\frac{n}{2}\right) + O(n) \Rightarrow O(n \log n)$$

### ✅ Common Examples

- **Merge Sort** — Divide array, sort halves, merge
- **Quick Sort** — Pivot-based partitioning
- **Binary Search** — Halve the search space each step

---

## Q4. What is Durability in a transaction?

> **Expected Answer:**

**Durability** is one of the four ACID properties of database transactions.

> Once a transaction is **committed**, its changes are **permanently saved** in the database — even in the event of a system crash, power failure, or error.

### 🔐 How it's achieved:
- **Write-Ahead Logging (WAL)** — Changes are logged before they are applied
- **Database checkpoints** — Periodic saves to persistent storage
- **Recovery mechanisms** — Redo logs to restore committed state after crash

### 💡 Real-World Example:

```
User transfers ₹5000 from Account A → Account B
Transaction commits successfully
→ Power cut happens
→ System restarts
→ ₹5000 transfer is STILL saved ✅
```

---

## Q5. What are ACID Properties?

> **Expected Answer:**

**ACID** stands for the four key properties that guarantee reliable database transactions:

```
A — Atomicity
C — Consistency
I — Isolation
D — Durability
```

---

### ⚛️ Atomicity
> **"All or Nothing"**

A transaction either completes **entirely** or is **rolled back** completely.

```sql
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 500 WHERE id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT; -- Both succeed, or neither does
```

---

### ✅ Consistency
> **"Valid State to Valid State"**

The database must remain in a **valid state** before and after every transaction. All constraints, rules, and triggers must hold.

```
Before: Total money in bank = ₹10,000
After transfer: Total money in bank = ₹10,000 ✅ (Conservation)
```

---

### 🔒 Isolation
> **"Transactions Don't Interfere"**

Concurrent transactions execute **independently**, as if they were serial. Intermediate states are not visible to other transactions.

```
T1 and T2 run simultaneously
→ T2 cannot read T1's uncommitted changes (prevents dirty reads)
```

**Isolation Levels:** Read Uncommitted < Read Committed < Repeatable Read < Serializable

---

### 💾 Durability
> **"Committed = Permanent"**

Once a transaction is committed, the data **persists** even after a system failure. Ensured by Write-Ahead Logging and checkpoints.

---

## Q6. What is Deadlock in DBMS?

> **Expected Answer:**

**Deadlock** is a situation where two or more transactions are **waiting for each other indefinitely**, and none can proceed.

### 🔁 Classic Example

```
Transaction T1:  Holds Lock on Resource A
                 Waiting for Lock on Resource B ──┐
                                                   │ Circular Wait
Transaction T2:  Holds Lock on Resource B          │
                 Waiting for Lock on Resource A ◄──┘

→ Both wait forever → DEADLOCK 💀
```

---

### 4 Necessary Conditions (Coffman Conditions)

All four must hold simultaneously for deadlock to occur:

| # | Condition | Description |
|---|-----------|-------------|
| 1 | **Mutual Exclusion** | Resources can't be shared; only one process at a time |
| 2 | **Hold and Wait** | Process holds a resource while waiting for another |
| 3 | **No Preemption** | Resources can't be forcibly taken away |
| 4 | **Circular Wait** | A cycle exists in the resource-wait graph |

---

### 🛠️ Deadlock Handling Strategies

| Strategy | Approach |
|----------|----------|
| **Prevention** | Eliminate one of the 4 conditions |
| **Avoidance** | Banker's Algorithm — only grant safe states |
| **Detection** | Resource Allocation Graph / Wait-For Graph |
| **Recovery** | Kill a transaction, rollback, restart |

---

## Q7. What is a Process?

> **Expected Answer:**

A **Process** is a **program in execution** — an active instance of a program loaded into memory.

> A **program** is a passive set of instructions on disk.
> A **process** is that program actively running in memory.

### 🧩 Components of a Process

```
┌─────────────────────────┐
│         Stack           │  ← Function calls, local variables
├─────────────────────────┤
│          Heap           │  ← Dynamic memory allocation
├─────────────────────────┤
│     Data Segment        │  ← Global & static variables
├─────────────────────────┤
│     Code / Text         │  ← Program instructions
├─────────────────────────┤
│  PCB (Process Control   │  ← PID, PC, Registers, State, Priority
│        Block)           │
└─────────────────────────┘
```

### 📌 Process Control Block (PCB) contains:
- **Process ID (PID)**
- **Program Counter** — address of next instruction
- **CPU Registers**
- **Process State**
- **Memory Management info**
- **I/O Status**

### 💡 Examples
- Chrome browser running → a process (or many!)
- Music player playing a song → a process
- `python script.py` executing → a process

---

## Q8. Draw the Process Life Cycle

> **Expected Answer:**

### 🔄 Process State Diagram

```
                    ┌──────────────┐
                    │     NEW      │
                    │  (Created)   │
                    └──────┬───────┘
                           │ admitted
                           ▼
                    ┌──────────────┐
               ┌───►│    READY     │◄──────────────────┐
               │    │  (Waiting    │                    │
               │    │   for CPU)   │                    │
               │    └──────┬───────┘                    │
               │           │ scheduler dispatch         │
               │           ▼                            │
               │    ┌──────────────┐   I/O or event    │
               │    │   RUNNING    │───wait ──────►┌────┴─────┐
               │    │  (Executing) │               │ WAITING  │
               │    └──────┬───────┘               │(Blocked) │
               │           │                       └────┬─────┘
    interrupt  └───────────┘                            │
                           │                    I/O or event
                           │ exit               completion
                           ▼                            │
                    ┌──────────────┐                    │
                    │  TERMINATED  │         (goes back to READY)
                    │   (Zombie)   │
                    └──────────────┘
```

---

### 📊 Process States Explained

| State | Description | Trigger |
|-------|-------------|---------|
| **New** | Process is being created | `fork()` / program launch |
| **Ready** | Waiting to be assigned the CPU | Admitted by OS |
| **Running** | Instructions are being executed | Scheduler dispatches |
| **Waiting / Blocked** | Waiting for I/O or an event | I/O request made |
| **Terminated** | Process has finished execution | `exit()` called or error |

### 🔀 State Transitions

```
New        → Ready      : Process admitted by OS scheduler
Ready      → Running    : CPU assigned by dispatcher
Running    → Ready      : Interrupted (preempted)
Running    → Waiting    : I/O request or event wait
Waiting    → Ready      : I/O completed or event occurred
Running    → Terminated : Process exits normally or is killed
```

---

## 📝 Quick Revision Cheatsheet

```
DSA      → Divide & Conquer: T(n) = aT(n/b) + f(n)
DBMS     → ACID: Atomicity, Consistency, Isolation, Durability
DBMS     → Deadlock: Mutual Exclusion + Hold & Wait + No Preemption + Circular Wait
OS       → Process = Program in Execution (has PCB, Stack, Heap, Code, Data)
OS       → Process States: New → Ready → Running → Waiting → Terminated
```

---

<div align="center">

**Good luck with your Grand Viva! 🚀**

*Prepared with ❤️ for BTech Final Year*

</div>
