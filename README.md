
# System Monitor Tool

## Overview
The **System Monitor Tool** is a real-time system process monitoring utility built in **C++**.  
It displays running processes along with their **CPU usage, Memory (RSS) usage**, and **Command Name**, refreshing automatically every few seconds.

This project was developed as part of the **Wipro Embedded COE Capstone Project**, demonstrating:
- Linux/macOS system commands
- C++ programming for system-level tasks
- Process and memory monitoring concepts

---

## Features
- Displays running process list
- Shows **PID, %CPU, Memory usage, and Command**
- Refreshes every 2 seconds automatically
- Sorted by highest CPU usage

---

## Technologies Used
| Component | Details |
|---------|---------|
| Operating System | macOS |
| Language | C++ (C++17 Standard) |
| System Command | `ps -axo pid,pcpu,rss,command` |
| Compiler | clang++ / g++ |

---

## How to Compile
```bash
clang++ monitor.cpp -std=c++17 -O2 -o smon
```

## How to Run
```bash
./smon
```

To exit, press:
```
Ctrl + C
```

---

## Project Structure
```
System-Monitor-Tool/
│
├── monitor.cpp                  # Main Source Code
├── README.md                    # Documentation (this file)
└── Final_Project_Report_Final.pdf   # Complete Project Report with Screenshots
```

---

## Author
**Name:** Pratik Rath  
**Institute Name:** Institute of Technical Education and Research  
**Registration No.:** 2241018078
