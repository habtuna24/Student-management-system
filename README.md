<p align="center">
  <img src="image/banner.png" alt="Student Management System" width="100%">
</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++" width="80">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Interface-CLI-1f1f1f?style=for-the-badge" alt="CLI">
  <img src="https://img.shields.io/badge/Stage_1-Complete-2ea44f?style=for-the-badge" alt="Stage 1">
  <img src="https://img.shields.io/badge/Stages_2_%26_3-In_Progress-f59e0b?style=for-the-badge" alt="In Progress">
</p>

<p align="center">
  <a href="#-about">About</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-getting-started">Getting Started</a> ·
  <a href="#-team">Team</a>
</p>

<br>

---

## 📌 About

**Student Management System** is a menu-driven C++ application that runs entirely in the terminal.  
It manages student records in memory and allows the user to **add**, **search**, **update**, and **delete** records through a simple numbered menu interface.

The project is also a practical exploration of **data structures**. Instead of using built-in containers, the structures are implemented from scratch using nodes and pointers, with full manual memory management.

### Student Record Fields

| Field | Description |
|:------|:------------|
| 🆔 **Student ID** | Unique identifier (duplicates are rejected) |
| 👤 **Full Name** | Student's full name |
| 🏫 **Department** | Field of study |
| 📅 **Year of Study** | Academic year (1 – 5) |
| 📊 **GPA** | Grade point average (1.0 – 4.0) |

### ✨ Highlights

- Flexible insertion (beginning, end, or any valid position)
- Bidirectional traversal (head → tail and tail → head)
- Input validation for year and GPA
- Colored terminal feedback for success and error messages
- Cross-platform design (Windows, Linux, macOS, Android)

### 🧠 Why These Data Structures?

| Structure | Reason |
|:----------|:-------|
| **Doubly Linked List** | Dynamic growth + bidirectional traversal |
| **Stack** | LIFO order for operation history |
| **Queue** | FIFO order for service requests |
| **Binary Search Tree** | Fast ID-based lookup without scanning every record |

---

## 🗺️ Menu Guide

| Option | Description | Status |
|:------:|:------------|:------:|
| **1** | Add, update & delete student records | ✅ |
| **2** | Operation history (Stack) | 🚧 |
| **3** | Service requests (Queue) | 🚧 |
| **4** | Search & indexing (BST) | 🚧 |
| **5** | Display, count & search students | ✅ |
| **6** | System statistics | 🚧 |
| **0** | Exit | ✅ |

---

## 📸 Screenshots

<p align="center">
  <img src="image/main-menu.jpg" alt="Main Menu" width="620"><br>
  <em>Main Menu</em>
</p>

<br>

| Add Menu | Student Added Successfully |
|:--------:|:--------------------------:|
| <img src="image/add-menu.jpg" alt="Add Menu" width="380"> | <img src="image/add-success.jpg" alt="Student Added" width="380"> |

| Display Menu | Student Records |
|:------------:|:---------------:|
| <img src="image/display-menu.jpg" alt="Display Menu" width="380"> | <img src="image/student-table.jpg" alt="Student Table" width="380"> |

---

## ✨ Features

| Module | Description | Status |
|:-------|:------------|:------:|
| 👨‍🎓 **Records** | Add, insert, update, delete, search, count & bidirectional display | ✅ |
| 🕘 **History** | Stack-based log of add / update / delete operations | 🚧 |
| 📨 **Requests** | Queue for handling letters and report requests | 🚧 |
| 🌳 **Indexing** | Binary Search Tree for fast student ID lookup | 🚧 |

---

## 🧩 Architecture

<p align="center">
  <img src="image/architecture.png" alt="System Architecture" width="720"><br>
  <em>Target architecture of the completed system</em>
</p>

---

## 🚀 Getting Started

```bash
git clone https://github.com/habtuna24/student-management-system.git
cd student-management-system
g++ -std=c++17 -Wall main.cpp -o sms
./sms
```

---

## 👥 Team

<table align="center">
  <tr>
    <td align="center">
      <b>Habtamu Teklehaymanot</b><br>
      <sub>BDU1604340</sub>
    </td>
    <td align="center">
      <b>Tomas Abrarew</b><br>
      <sub>BDU1702719</sub>
    </td>
  </tr>
</table>

<br>

<p align="center">
  <sub>Data Structures Laboratory Project · 2019 E.C.</sub>
</p>
