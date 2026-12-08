<p align="center">
  <img src="banner.png" alt="Student Management System" width="100%">
</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++ logo" width="100">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Interface-CLI-333333?style=for-the-badge" alt="CLI">
  <img src="https://img.shields.io/badge/Stage_1-Complete-2ea44f?style=for-the-badge" alt="Stage 1 complete">
  <img src="https://img.shields.io/badge/Stages_2_%26_3-In_progress-f59e0b?style=for-the-badge" alt="Stages 2 and 3 in progress">
</p>

<p align="center">
  <a href="#-about">About</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-team">Team</a>
</p>

---

## 📌 About
**Student Management System** is a menu-driven C++ application that runs in the terminal. It keeps student records in memory and lets the user add, find, change and remove them through simple numbered menus.

The project is also a practical study of **data structures**. Instead of relying on ready-made containers, the structures are built from nodes and pointers, with memory managed by the program.

Each student record holds:

| Field | Description |
|---|---|
| 🆔 Student ID | Unique, duplicates are rejected |
| 👤 Full name | Name of the student |
| 🏫 Department | Field of study |
| 📅 Year of study | From 1 to 5 |
| 📊 GPA | From 1.0 to 4.0 |

### 🎯 Highlights
- **Flexible insertion:** at the beginning, the end or any valid position
- **Two-way browsing:** from head to tail or tail to head
- **Input checking:** invalid year and GPA values are asked again
- **Colored interface:** clear success and error messages
- **Cross-platform design:** written with Windows, Linux, Mac and Android in mind

### 🧠 Why These Data Structures?

| Structure | Why it fits |
|---|---|
| Doubly linked list | Grows as needed and can be walked in both directions |
| Stack | The newest operation is the first one seen |
| Queue | Requests are served in the order they arrive |
| Binary search tree | Can find an ID without checking every record, if reasonably balanced |

## 🗺️ Menu Guide

| Option | Purpose | Status |
|:---:|---|:---:|
| 1 | Add, update and delete student records | ✅ |
| 2 | Operation history | 🚧 |
| 3 | Service requests | 🚧 |
| 4 | Search and indexing with the tree | 🚧 |
| 5 | Display, count and search students | ✅ |
| 6 | System statistics (student count for now) | 🚧 |
| 0 | Exit | ✅ |

## 📸 Screenshots

<p align="center">
  <img src="main-menu.jpg" alt="Main menu" width="600"><br>
  <em>Main menu</em>
</p>

| Add menu | Student added |
|:---:|:---:|
| <img src="add-menu.jpg" alt="Add menu" width="400"> | <img src="add-success.jpg" alt="Student added" width="400"> |
| **Display menu** | **Student records** |
| <img src="display-menu.jpg" alt="Display menu" width="400"> | <img src="student-table.jpg" alt="Records table" width="400"> |

## ✨ Features

| Module | What it does | Status |
|---|---|:---:|
| 👨‍🎓 **Records** | Add, insert, update, delete, search, count, display both ways | ✅ |
| 🕘 **History** | Stack of add, update and delete operations | 🚧 |
| 📨 **Requests** | Queue for letters and reports | 🚧 |
| 🌳 **Indexing** | Binary search tree on student ID | 🚧 |

## 🧩 Architecture

<p align="center">
  <img src="architecture.png" alt="Target design" width="700"><br>
  <em>Target design for the completed system</em>
</p>

## 🚀 Getting Started

```bash
git clone https://github.com/habtuna24/student-management-system.git
cd student-management-system
g++ -std=c++17 -Wall main.cpp -o sms
./sms
```

## 👥 Team

<table align="center">
  <tr>
    <td align="center"><b>Habtamu Teklehaymanot</b><br>BDU1604340</td>
    <td align="center"><b>Tomas Abrarew</b><br>BDU1702719</td>
  </tr>
</table>

---

<p align="center"><sub>Data Structures Laboratory Project · 2019 E.C.</sub></p>
