# 🎓 Student Record Management System using Binary Search Tree (BST)

A C++ console-based application built. This project uses a **Binary Search Tree (BST)** to efficiently store, search, update, delete, and display student records sorted by Student ID, with persistent file storage.

---

## ✨ Features
- **Add Student Record:** Insert new student details (Student ID, Name, Department, CGPA, etc.) into the BST while maintaining sorted order.
- **Search Student:** Quickly look up any student record by their unique Student ID in `O(log n)` average time.
- **Update Record:** Modify existing student information without duplicating entries.
- **Delete Student Record:** Remove a student node cleanly from the BST (handling leaf nodes, single-child nodes, and two-child nodes via in-order successor).
- **Display All Records:** Print all student records in ascending order of Student ID using **In-Order Traversal**.
- **File Persistence (`data/`):** Automatically load existing records on startup and save changes back to storage so data is preserved between runs.

---

## 📂 Project Structure

```text
Project_Student_Record_Management_System_using_BST/
├── data/           # Text/CSV files storing persistent student records
├── include/        # Header files (.h / .hpp) defining Student & BST classes/structs
├── src/            # Source files (.cpp) containing BST operations and main menu logic
├── .gitignore      # Excludes compiled binaries and temporary build files
└── README.md       # Project documentation
```

---

## 🛠️ Tech Stack & Concepts Used
- **Language:** C++ (C++11 or later)
- **Data Structure:** Binary Search Tree (BST)
- **Core Algorithms:** Recursive & Iterative Tree Insertion, Deletion, Search, and In-Order Traversal
- **File Handling:** Standard C++ File Streams (`<fstream>`)

---

## ⚙️ How to Compile and Run

1. **Clone the repository and navigate to the project folder:**
   ```bash
   git clone https://github.com
   cd Data_Structure_CSE207/Project_Student_Record_Management_System_using_BST
   ```

2. **Compile the source files:**
   ```bash
   g++ -std=c++17 -Iinclude src/*.cpp -o student_bst
   ```

3. **Run the executable:**
   * **Linux / macOS:**
     ```bash
     ./student_bst
     ```
   * **Windows:**
     ```bash
     student_bst.exe
     ```

---

## 📊 Time Complexity Overview

| Operation | Average Case | Worst Case (Skewed Tree) |
| :--- | :---: | :---: |
| **Insert Student** | `O(log n)` | `O(n)` |
| **Search by ID** | `O(log n)` | `O(n)` |
| **Delete Student** | `O(log n)` | `O(n)` |
| **Display Sorted (In-Order)** | `O(n)` | `O(n)` |

---

