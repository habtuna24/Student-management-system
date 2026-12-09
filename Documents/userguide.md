<p align="center">
  <img src="../image/banner.png" alt="Student Management System" width="100%">
</p>

<h1 align="center">📖 Student Management System</h1>
<h3 align="center">User Guide</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Interface-Terminal_(CLI)-333333?style=for-the-badge" alt="CLI">
  <img src="https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Platforms-Windows_·_Linux_·_macOS_·_Termux-2ea44f?style=for-the-badge" alt="Platforms">
</p>

<p align="center">
  <a href="#-1-introduction">Introduction</a> •
  <a href="#-2-getting-started">Getting Started</a> •
  <a href="#-3-navigation">Navigation</a> •
  <a href="#-4-managing-student-records">Manage Records</a> •
  <a href="#-5-viewing-and-searching-records">View &amp; Search</a> •
  <a href="#-6-system-statistics">Statistics</a> •
  <a href="#-8-troubleshooting--faq">FAQ</a>
</p>

---

## 📑 Table of Contents

1. [Introduction](#-1-introduction)
2. [Getting Started](#-2-getting-started)
3. [Navigation](#-3-navigation)
4. [Managing Student Records](#-4-managing-student-records)
5. [Viewing and Searching Records](#-5-viewing-and-searching-records)
6. [System Statistics](#-6-system-statistics)
7. [Exiting the Application](#-7-exiting-the-application)
8. [Troubleshooting & FAQ](#-8-troubleshooting--faq)
9. [Quick Reference](#-9-quick-reference)

---

## 🌟 1. Introduction

Welcome to the **Student Management System**, a menu-driven application that runs entirely in your terminal. It lets you add, update, find, display and remove student records using simple numbered menus. No mouse is needed.

### What you can do

| | Capability |
|:---:|---|
| ➕ | Add a student at the beginning, at the end, or at any position |
| ✏️ | Update an existing student's information |
| 🗑️ | Remove the first student, the last student, a student by ID, or everyone |
| 📋 | Display all records as a table, forward or backward |
| 🔎 | Look up a student by their unique ID |
| 🔢 | See the total number of students |

### What is stored for each student

| Field | Rules |
|---|---|
| 🆔 **Student ID** | Must be unique. Cannot contain spaces. |
| 👤 **Full Name** | Free text. Spaces are allowed. |
| 🏫 **Department** | Free text. Spaces are allowed. |
| 📅 **Year of Study** | Whole number from **1** to **5** |
| 📊 **GPA** | Decimal number from **1.0** to **4.0** |

### Feature availability

| Menu Option | Feature | Status |
|:---:|---|:---:|
| 1 | Student Record Management | ✅ Available |
| 2 | Student Operation History (Stack) | 🚧 Coming soon |
| 3 | Student Service Requests (Queue) | 🚧 Coming soon |
| 4 | Student Search and Indexing (BST) | 🚧 Coming soon |
| 5 | Display All Student Records | ✅ Available |
| 6 | System Statistics | ✅ Partly available |
| 0 | Exit | ✅ Available |

> [!IMPORTANT]
> **Records are kept in memory only.** Nothing is saved to disk. When you exit the application, all student records are lost.

---

## 🚀 2. Getting Started

### 2.1 Build the application

#### 📱 Android (Termux)

```bash
pkg update && pkg upgrade -y
pkg install git clang -y
git clone https://github.com/habtuna24/student-management-system.git
cd student-management-system
clang++ -std=c++17 main.cpp -o sms
```

#### 🪟 Windows · 🐧 Linux · 🍎 macOS

You need a C++ compiler that supports C++17 (such as `g++`). From the project folder, run:

```bash
g++ -std=c++17 -Wall main.cpp -o sms
```

### 2.2 Launch the application

| Platform | Command |
|---|---|
| 🪟 Windows | `.\sms.exe` |
| 🐧 Linux / 🍎 macOS / 📱 Termux | `./sms` |

The main menu appears:

<p align="center">
  <img src="../image/main-menu.jpg" alt="Main Menu" width="600">
  <br>
  <em>Figure 1: Main Menu</em>
</p>

> [!TIP]
> The interface adapts to the width of your terminal window. If the layout looks cramped, make the window wider and restart the application.

---

## 🧭 3. Navigation

Every screen works the same way:

1. Type the **number** of the operation you want.
2. Press **Enter**.
3. Follow the on-screen prompts.
4. When you see `Press Enter to continue...`, press **Enter** to return to the menu.

### Colour guide

| Colour | Meaning |
|---|---|
| 🟡 Yellow | A prompt waiting for your input |
| 🟢 Green | The action succeeded |
| 🔴 Red | An error or an informational warning |

### Menu structure

```text
Main Menu
├── 1  Student Record Management
│   ├── 1  Add Student  (Beginning / End / Position)
│   ├── 2  Update Student Information
│   ├── 3  Remove Student from Beginning
│   ├── 4  Remove Student from End
│   ├── 5  Delete Student by ID
│   ├── 6  Clear All Student Records
│   └── 0  Back
├── 2  Operation History      (coming soon)
├── 3  Service Requests       (coming soon)
├── 4  Search and Indexing    (coming soon)
├── 5  Display All Student Records
│   ├── 1  Display Forward
│   ├── 2  Display Backward
│   ├── 3  Display Total Student Count
│   ├── 4  Search Student by Unique ID
│   └── 0  Back
├── 6  System Statistics
└── 0  Exit
```

> [!NOTE]
> Type **numbers only** at menu prompts. A letter or symbol is read as `0`, which takes you back (or exits the application from the main menu).

---

## 🛠️ 4. Managing Student Records

**Main Menu → Option 1**

<p align="center">

| Option | Action |
|:---:|---|
| **1** | Add Student |
| **2** | Update Student Information |
| **3** | Remove Student from Beginning |
| **4** | Remove Student from End |
| **5** | Delete Student by ID |
| **6** | Clear All Student Records |
| **0** | Back to the main menu |

</p>

### 4.1 ➕ Add a student

**Main Menu → 1 → 1**

<p align="center">
  <img src="../image/add-menu.jpg" alt="Add Student menu" width="600">
  <br>
  <em>Figure 2: Add Student menu</em>
</p>

**Step 1. Choose where the new record goes**

| Option | Placement |
|:---:|---|
| **1** | At the **beginning** of the list |
| **2** | At the **end** of the list |
| **3** | At a **specific position** |
| **0** | Cancel and go back |

**Step 2. Enter the student details**

| Prompt | What to enter | Example |
|---|---|---|
| `Enter Student ID:` | A unique ID with **no spaces** | `BDU1604340` |
| `Enter Full Name:` | The student's name (spaces allowed) | `Abebe Kebede` |
| `Enter Department:` | The department (spaces allowed) | `Computer Science` |
| `Enter Year of Study (1-5):` | A whole number from 1 to 5 | `3` |
| `Enter GPA (1.0 - 4.0):` | A decimal from 1.0 to 4.0 | `3.5` |

If the year or GPA is invalid, the system explains why and asks again until you enter a valid value.

**Step 3. (Option 3 only) Choose the position**

The system shows the current list size and the valid range, for example:

```text
Current List Size: 4
Enter Position (1 to 5):
```

Position `1` is the beginning, and the last allowed number is the end of the list. Any other position places the student between two existing records.

**Step 4. Confirm**

A green message confirms the result:

<p align="center">
  <img src="../image/add-success.jpg" alt="Student added successfully" width="600">
  <br>
  <em>Figure 3: Student added successfully</em>
</p>

> [!WARNING]
> - If the Student ID **already exists**, the add is cancelled immediately.
> - If you enter an **invalid position** in option 3, the add is cancelled and the details you typed are discarded. Start again with a valid position.

### 4.2 ✏️ Update a student

**Main Menu → 1 → 2**

1. Enter the **Student ID** of the record to change.
2. Re-enter the **Full Name**, **Department**, **Year** and **GPA**.
3. A green `[SUCCESS]` message confirms the update.

> [!NOTE]
> You must re-enter **all** fields, even those that stay the same. The Student ID itself cannot be changed. To change an ID, delete the record and add it again.

### 4.3 🗑️ Remove a student

| Goal | Path | What happens |
|---|---|---|
| Remove the **first** record | Main Menu → 1 → **3** | The first student in the list is removed |
| Remove the **last** record | Main Menu → 1 → **4** | The last student in the list is removed |
| Remove **a specific** student | Main Menu → 1 → **5** | Enter the Student ID to delete that record |

After each removal, the name and ID of the removed student are shown, for example:

```text
[SUCCESS] Removed Abebe Kebede (ID: BDU1604340).
```

If the list is empty, or the ID is not found, a red message tells you so and nothing changes.

### 4.4 🧹 Clear all records

**Main Menu → 1 → 6**

Removes **every** student record at once and reports how many were cleared.

> [!CAUTION]
> This action happens **immediately, with no confirmation prompt**, and it cannot be undone. Select it only when you really want to start over.

---

## 📋 5. Viewing and Searching Records

**Main Menu → Option 5**

If no students have been added yet, the system displays `[INFO] The student list is currently empty.`

<p align="center">
  <img src="../image/display-menu.jpg" alt="Display Options" width="600">
  <br>
  <em>Figure 4: Display Options</em>
</p>

| Option | Action |
|:---:|---|
| **1** | Display records **forward** (first to last) |
| **2** | Display records **backward** (last to first) |
| **3** | Show the **total number** of students |
| **4** | **Search** for a student by Student ID |
| **0** | Back to the main menu |

### 5.1 📊 Display as a table (options 1 and 2)

Records appear in a formatted table with the columns **ID**, **Name**, **Dept**, **Yr** and **GPA**. A green message at the bottom shows how many students were displayed.

<p align="center">
  <img src="../image/student-table.jpg" alt="Student Records Table" width="600">
  <br>
  <em>Figure 5: Student Records Table</em>
</p>

> [!NOTE]
> The table fits itself to your terminal width. On a narrow screen, long names and departments are **shortened for display only**. The stored data is not changed. Widen the window to see more.

### 5.2 🔢 Total student count (option 3)

Displays a single line such as:

```text
TOTAL STUDENTS: 12
```

### 5.3 🔎 Search by Student ID (option 4)

1. Select option `4`.
2. Enter the Student ID to find.
3. If found, the full record is displayed:

```text
[SUCCESS] Student found!
----------------------------------------
Student ID:       BDU1604340
Full Name:        Abebe Kebede
Department:       Computer Science
Year of Study:    3
GPA:              3.5
----------------------------------------
```

If there is no match, a red message reads `Student ID ... was not found.`

> [!TIP]
> IDs are matched **exactly**, including upper and lower case. `bdu1604340` will not find `BDU1604340`.

---

## 📈 6. System Statistics

**Main Menu → Option 6**

This screen currently reports:

| Item | Status |
|---|---|
| **Total Students** | ✅ Live count of the records in the system |
| Pending Requests (Queue) | 🚧 Placeholder, always `0` for now |
| History Entries (Stack) | 🚧 Placeholder, always `0` for now |
| BST Height | 🚧 Placeholder, always `0` for now |

The placeholders will show real values when the remaining modules are added.

---

## 🚪 7. Exiting the Application

To close the application:

1. Return to the **Main Menu** (choose `0` in any submenu).
2. Enter `0`.
3. Press **Enter**.

You will see `Exiting system...` and be returned to your terminal.

> [!WARNING]
> Exiting erases all student records, because they are not saved to disk. Make a note of anything you need first.

---

## 🩺 8. Troubleshooting & FAQ

| Problem | Cause | Solution |
|---|---|---|
| `[ERROR] Invalid choice!` | The number is not on the menu | Enter one of the listed numbers |
| `Invalid choice! (Feature coming soon)` | Options 2, 3 and 4 are not built yet | Use options 1, 5 or 6 |
| `Student ID ... already exists!` | Every ID must be unique | Use a different ID, or update the existing record |
| `Student ID not found.` | The ID does not exist, or case differs | Check the spelling and capitalization |
| `Year must be between 1 and 5.` | Year is out of range | Enter a whole number from 1 to 5 |
| `GPA must be between 1.0 and 4.0.` | GPA is out of range | Enter a decimal from 1.0 to 4.0 |
| `Invalid input. Please enter a number.` | A letter or symbol was typed | Type digits only |
| `Invalid position!` | The position is outside the allowed range | Use a number between 1 and the size shown, plus one |
| Colours look like odd symbols (`←[32m`) | The terminal does not support colour codes | Use Windows Terminal, PowerShell, or a modern terminal |
| Table looks cut off or misaligned | The window is too narrow | Widen the window and restart |
| The program closed unexpectedly after I typed a letter | A non-number at the main menu counts as `0` | Enter numbers only |

### ❓ Frequently asked questions

**Can I save my records?**
Not in this version. Records live in memory only and disappear when you exit.

**Can two students share the same ID?**
No. Duplicate IDs are always rejected.

**Why can't I type a Student ID with spaces?**
The ID is read as a single word. Use a format like `BDU1604340` or `STU-001`.

**Can I edit just one field?**
Not yet. The update screen asks for all fields, so re-enter the existing values for those you want to keep.

**What does adding at a specific position mean?**
It places the new student at that place in the list. Position 1 is first, and the highest allowed position places the student last.

---

## ⚡ 9. Quick Reference

| I want to… | Go to |
|---|---|
| Add a student | `1` → `1` → choose placement |
| Update a student | `1` → `2` |
| Remove the first student | `1` → `3` |
| Remove the last student | `1` → `4` |
| Delete by ID | `1` → `5` |
| Clear everything | `1` → `6` ⚠️ |
| View all students (forward) | `5` → `1` |
| View all students (backward) | `5` → `2` |
| Count students | `5` → `3` |
| Find a student by ID | `5` → `4` |
| See statistics | `6` |
| Exit | `0` |

### Input limits at a glance

| Field | Allowed values |
|---|---|
| Student ID | Unique, no spaces |
| Full Name | Any text |
| Department | Any text |
| Year of Study | 1, 2, 3, 4, 5 |
| GPA | 1.0 – 4.0 |

---

<p align="center">
  <sub>Student Management System · User Documentation</sub><br>
  <sub>Data Structures Laboratory Project · Habtamu Teklehaymanot &amp; Tomas Abrarew</sub>
</p>
