# 🗓️ Daily Schedule Queue Program

A simple **C++ console application** that represents your **daily schedule** using a **queue data structure**.  
You can add tasks to the end of the queue, remove them from the front, and complete your day’s tasks in order.

---

## ⚙️ Features
- ➕ Add new tasks to your daily routine  
- ✅ Perform and remove tasks in the correct order (FIFO)  
- 👀 View all remaining tasks  
- 🏁 Displays a message when all tasks are completed  
- 🧠 Demonstrates queue operations using the C++ STL

---

## 💻 How to Run

### 1️⃣ Compile the Program
```bash
g++ daily_schedule.cpp -o daily_schedule
```
2️⃣ Run the Program
./daily_schedule

=== DAILY SCHEDULE PROGRAM ===

1. Add a new task
2. Perform (remove) next task
3. View all remaining tasks
4. Exit
Enter your choice: 1
Enter your task: Wake up at 7:00 a.m
Task added successfully!

Enter your choice: 1
Enter your task: Take a bath and brush teeth
Task added successfully!

Enter your choice: 3
Today's Schedule:
- Wake up at 7:00 a.m
- Take a bath and brush teeth

Enter your choice: 2
Performing: Wake up at 7:00 a.m

Enter your choice: 2
Performing: Take a bath and brush teeth

You've finished all your tasks!

🧮 Concepts Used

std::queue from <queue>

FIFO (First In, First Out) data structure principle

String input handling using getline()

Menu-driven user interface


🧑‍💻 Author
MD Farhan Rusafi Alam
C++ Developer | Learner
