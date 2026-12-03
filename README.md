# CPU Scheduling Algorithms in Python

## 📌 Project Overview
This project implements two CPU Scheduling Algorithms using Python:

1. **First Come First Served (FCFS)**
2. **Shortest Job First (SJF)**

The project demonstrates how an operating system schedules processes and calculates their Waiting Time and Turnaround Time.

## 🎯 Objectives
- Understand CPU scheduling algorithms.
- Calculate Waiting Time for each process.
- Calculate Turnaround Time for each process.
- Calculate Average Waiting Time.
- Calculate Average Turnaround Time.
- Display the execution order using a Gantt Chart.

## ⚙️ Technologies Used
- Python 3
- Google Colab / Python IDLE / VS Code

## 📚 Algorithms Implemented

### 1. First Come First Served (FCFS)
FCFS is a CPU scheduling algorithm in which the process that arrives first gets executed first.

**Features:**
- Executes processes in their given order.
- Calculates Waiting Time.
- Calculates Turnaround Time.
- Displays average times.
- Generates a Gantt Chart.

### 2. Shortest Job First (SJF)
SJF is a CPU scheduling algorithm in which the process with the shortest Burst Time is executed first.

**Features:**
- Sorts processes according to Burst Time.
- Executes the shortest process first.
- Calculates Waiting Time.
- Calculates Turnaround Time.
- Displays average times.
- Generates a Gantt Chart.

**Note:** This implementation assumes all processes arrive at time 0 and uses non-preemptive SJF scheduling.

## 📐 Formulas

**Waiting Time:**

WT = Previous Process Completion Time

**Turnaround Time:**

TAT = Waiting Time + Burst Time

**Average Waiting Time:**

Average WT = Total Waiting Time / Number of Processes

**Average Turnaround Time:**

Average TAT = Total Turnaround Time / Number of Processes

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Open Google Colab or any Python IDE.
3. Copy the FCFS or SJF Python code.
4. Run the program.
5. Enter the number of processes.
6. Enter the Burst Time for each process.
7. View the scheduling table and Gantt Chart.

## 💻 Sample Input

```text
Enter number of processes: 4

Enter Burst Time for P1: 6
Enter Burst Time for P2: 2
Enter Burst Time for P3: 8
Enter Burst Time for P4: 3
```

## 📊 Sample Output (SJF)

| Process | Burst Time | Waiting Time | Turnaround Time |
|---|---:|---:|---:|
| P2 | 2 | 0 | 2 |
| P4 | 3 | 2 | 5 |
| P1 | 6 | 5 | 11 |
| P3 | 8 | 11 | 19 |

**Average Waiting Time:** 4.5

**Average Turnaround Time:** 9.25

### Gantt Chart

```text
| P2 | P4 | P1 | P3 |
0    2    5    11   19
```

## 📁 Project Structure

```text
CPU-Scheduling/
│
├── FCFS.py
├── SJF.py
└── README.md
```

## 👩‍💻 Author

**Name:** Khansa Javeed

**Program:** BSCS

**Roll Number:** 2442201048

## 🌟 Conclusion

This project helps in understanding the basic concepts of CPU Scheduling in Operating Systems. By implementing FCFS and SJF in Python, we can compare process execution order and understand how waiting time and turnaround time are calculated.

---

**Thank you for visiting my project!** ❤️
