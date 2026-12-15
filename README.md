# Student Record Management System

A menu-driven **Student Record Management System** developed in **C** using **Singly Linked List** and **File Handling**. This project demonstrates CRUD (Create, Read, Update, Delete) operations, sorting, searching, and persistent storage of student records.

---

## 📌 Features

* ➕ Add a new student record
* ❌ Delete a student record
* 📋 Display all student records
* ✏️ Modify an existing record
* 💾 Save records to a database file
* 🔍 Search by Roll Number, Name, or Percentage
* 📊 Sort records by Name or Percentage
* 🔄 Reverse the linked list
* 🗑️ Delete all records
* 📂 Load and Save records using file handling

---

## 🛠️ Technologies Used

* **Language:** C
* **Data Structure:** Singly Linked List
* **Concepts:**

  * Dynamic Memory Allocation
  * File Handling
  * Modular Programming
  * Searching
  * Sorting
  * Linked List Operations

---

## 📁 Project Structure

```
Student_Record/
│
├── main.c                 # Main menu
├── stud_add.c             # Add new student
├── stud_del.c             # Delete student
├── stud_show.c            # Display records
├── stud_mod.c             # Modify records
├── stud_save.c            # Save/Load records
├── student.h              # Structure declarations
├── student.dat            # Database file
├── Makefile               # Build file (Optional)
└── README.md
```

---

## 📋 Menu

```
******** STUDENT RECORD MENU ********

a/A : Add New Record
d/D : Delete a Record
s/S : Show Student List
m/M : Modify a Record
v/V : Save Records
e/E : Exit
t/T : Sort Records
l/L : Delete All Records
r/R : Reverse List

Enter Your Choice:
```

---

## 📌 Student Structure

```c
struct student
{
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
};
```

---

## 🚀 Functional Modules

### ➕ Add Record

* Creates a new student node dynamically.
* Automatically assigns the smallest available roll number.
* Accepts student's name and percentage.

---

### ❌ Delete Record

* Delete using:

  * Roll Number
  * Name
* Displays matching records if duplicate names exist.

---

### 📋 Show Records

Displays all student records in a neat tabular format.

Example:

| Roll No | Name  | Percentage |
| ------: | ----- | ---------: |
|       1 | Rahul |       92.5 |
|       2 | Priya |       88.3 |
|       3 | Kiran |       79.6 |

---

### ✏️ Modify Record

Search student using:

* Roll Number
* Name
* Percentage

Then update the selected student's details.

---

### 💾 Save Records

Stores all records into

```
student.dat
```

using Binary File Handling.

---

### 📊 Sort Records

Supports sorting by:

* Name
* Percentage

---

### 🔄 Reverse List

Reverses the complete linked list.

---

### 🗑️ Delete All Records

Deletes every node from memory.

---

## 💻 Compilation

Using GCC

```bash
gcc *.c -o student
```

Run

```bash
./student
```

Windows

```bash
student.exe
```

---

## 📂 Database

The project stores student records in

```
student.dat
```

This file acts as the permanent database and is updated whenever records are saved.

---

## 🎯 Learning Outcomes

This project demonstrates:

* Modular Programming in C
* Linked List Implementation
* Dynamic Memory Allocation
* File Handling
* Searching Algorithms
* Sorting Techniques
* Memory Management
* Menu-Driven Programming

---

## 🔮 Future Improvements

* Login Authentication
* Attendance Management
* Marks Management
* CGPA Calculation
* Export Records to CSV/Excel
* Graphical User Interface (GUI)
* Database Integration (MySQL/SQLite)

---

## 👨‍💻 Author

**Edula Sai Kumar Reddy**

* 📧 Email: **[edulasaikumarreddy@gmail.com](mailto:edulasaikumarreddy@gmail.com)**
* 💼 LinkedIn: **[https://www.linkedin.com/in/edula-sai-kumar-reddy-76a386270](https://www.linkedin.com/in/edula-sai-kumar-reddy-76a386270)**

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.


