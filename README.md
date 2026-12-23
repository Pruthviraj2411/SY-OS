# 💻 SY Operating System Practicals

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Operating System](https://img.shields.io/badge/Subject-Operating%20System-green)
![Status](https://img.shields.io/badge/Status-Active-success)

Welcome to my **Second Year Operating System Practicals Repository!**

This repository contains practical implementations of fundamental Operating System concepts using Python and Jupyter Notebook.

The main objective of this repository is to understand how operating systems manage processes, memory, disk operations, files, and system resources through practical implementation of different algorithms.

---

## 📚 Table of Contents

1. [Introduction](#-introduction)
2. [Technologies Used](#-technologies-used)
3. [List of Practicals](#-list-of-practicals)
4. [Practical Details](#-practical-details)
5. [Installation and Setup](#-installation-and-setup)
6. [How to Run](#-how-to-run)
7. [Learning Outcomes](#-learning-outcomes)
8. [Repository Structure](#-repository-structure)
9. [Author](#-author)

---

## 📖 Introduction

An Operating System (OS) is system software that acts as an interface between computer hardware and users. It manages resources such as CPU, memory, files, and input/output devices.

This repository demonstrates important Operating System algorithms through Python programming, including:

- CPU Process Scheduling Algorithms.
- Memory Management and Page Replacement.
- Disk Scheduling Algorithms.
- File System Operations.
- Deadlock Avoidance using Banker's Algorithm.

Each practical includes implementation and sample outputs to help understand the working of the algorithms.

---

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Implementation of OS algorithms |
| Jupyter Notebook | Writing and executing practicals |
| NumPy | Numerical operations and matrices |
| Python Collections | Queue and ordered dictionary operations |
| OS Module | File system operations |

---

## 📋 List of Practicals

| Practical No. | Notebook | Experiment |
|---|---|---|
| 03 | [OS3_final.ipynb](OS3_final.ipynb) | CPU Scheduling Algorithms |
| 04 | [OS4.ipynb](OS4.ipynb) | Page Replacement Algorithms |
| 05 | [OS5.ipynb](OS5.ipynb) | Disk Scheduling Algorithms |
| 06 | [OS6.ipynb](OS6.ipynb) | File System Operations |
| 07 | [OS7.ipynb](OS7.ipynb) | Banker's Algorithm |

---

## 🔬 Practical Details

### Practical 03: CPU Scheduling Algorithms

**Notebook:** [OS3_final.ipynb](OS3_final.ipynb)

**Objective:** To implement different CPU scheduling algorithms and calculate the waiting time and turnaround time of processes.

**Algorithms Implemented:**

1. FCFS (First Come First Served)
2. SJF (Shortest Job First – Non-Preemptive)
3. Priority Scheduling (Non-Preemptive)
4. Round Robin Scheduling (Preemptive)

**Concepts Covered:**
- Process scheduling.
- Arrival time and burst time.
- Completion time.
- Waiting time.
- Turnaround time.
- Time quantum.
- Comparison of scheduling algorithms.

**Formulae:**

- Turnaround Time = Completion Time − Arrival Time
- Waiting Time = Turnaround Time − Burst Time

**Output:** Displays process execution details, individual waiting times, turnaround times, and their averages.

### Practical 04: Page Replacement Algorithms

**Notebook:** [OS4.ipynb](OS4.ipynb)

**Objective:** To implement different page replacement algorithms and calculate the number of page faults.

**Algorithms Implemented:**

1. FIFO (First In First Out)
2. LRU (Least Recently Used)
3. Optimal Page Replacement

**Concepts Covered:**
- Virtual memory.
- Page faults and page hits.
- Page frames.
- Page replacement techniques.
- Memory management.
- Comparison of page replacement algorithms.

**Output:** Displays the number of page faults, page hits, and fault percentage for each algorithm.

### Practical 05: Disk Scheduling Algorithms

**Notebook:** [OS5.ipynb](OS5.ipynb)

**Objective:** To implement disk scheduling algorithms and calculate the average seek time for disk requests.

**Algorithms Implemented:**

1. FCFS (First Come First Served)
2. SSTF (Shortest Seek Time First)
3. SCAN
4. C-SCAN (Circular SCAN)

**Concepts Covered:**
- Disk scheduling.
- Disk head movement.
- Disk cylinders.
- Seek time.
- Request servicing.
- Comparison of disk scheduling techniques.

**Output:** Displays the average seek time for each disk scheduling algorithm.

### Practical 06: File System Operations

**Notebook:** [OS6.ipynb](OS6.ipynb)

**Objective:** To perform basic file operations using Python.

**Operations Implemented:**

1. Create a File
2. Write to a File
3. Read a File
4. Delete a File

**Concepts Covered:**
- File handling in Python.
- File creation.
- Reading and writing data.
- File deletion.
- Menu-driven programming.
- Python OS module.

**Output:** Provides an interactive menu to perform file operations and displays the corresponding results.

### Practical 07: Banker's Algorithm

**Notebook:** [OS7.ipynb](OS7.ipynb)

**Objective:** To implement Banker's Algorithm for deadlock avoidance and determine whether the system is in a safe state.

**Concepts Covered:**
- Deadlock.
- Deadlock avoidance.
- Resource allocation.
- Allocation Matrix.
- Maximum Matrix.
- Available Resources.
- Need Matrix.
- Safe State.
- Safe Sequence.

**Formula:**

Need = Maximum − Allocation

**Working:**

1. Initialize the Allocation, Maximum, and Available matrices.
2. Calculate the Need matrix.
3. Check whether the resource requirements of a process can be satisfied.
4. Allocate resources temporarily.
5. Release resources after process completion.
6. Determine whether a safe sequence exists.

**Output:** Displays whether the system is in a safe state and prints the safe sequence.

---

## 💻 Installation and Setup

Follow these steps to run the practicals on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Pruthviraj2411/SY-OS.git
```

### Step 2: Navigate to the Repository

```bash
cd SY-OS
```

### Step 3: Install Required Libraries

```bash
pip install numpy jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required practical notebook and execute the cells.

---

## ▶️ How to Run

1. Clone or download the repository.
2. Install Python 3 on your computer.
3. Install the required Python libraries.
4. Open the repository using Jupyter Notebook.
5. Select the practical you want to execute.
6. Run the notebook cells sequentially.
7. Observe the results and understand the algorithm.

---

## 🎯 Learning Outcomes

After completing these practicals, students will be able to:

- Understand the fundamental concepts of Operating Systems.
- Implement different CPU scheduling algorithms.
- Calculate waiting time and turnaround time.
- Understand memory management and page replacement techniques.
- Implement disk scheduling algorithms.
- Perform file handling operations using Python.
- Understand deadlocks and deadlock avoidance.
- Apply Banker's Algorithm to identify safe states.
- Analyze and compare different Operating System algorithms.

---

## 📁 Repository Structure

```text
SY-OS/
│
├── OS3_final.ipynb
├── OS4.ipynb
├── OS5.ipynb
├── OS6.ipynb
├── OS7.ipynb
│
└── README.md
```

---

## 👨‍💻 Author

**Pruthviraj Deshmukh**

Second Year – Data Science

GitHub: [@Pruthviraj2411](https://github.com/Pruthviraj2411)

Repository: [SY-OS](https://github.com/Pruthviraj2411/SY-OS)

---

## ⭐ Support

If you find this repository helpful for learning Operating System concepts and preparing for practical examinations, consider giving it a ⭐ on GitHub.

**Happy Learning and Happy Coding! 🚀**
