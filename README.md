# Task 21 – Python File Handling and CSV Processing

## 📌 Project Overview
This project demonstrates Python file handling concepts using text files and CSV files.

The main program reads student marks from a CSV file, calculates the total marks, assigns grades, and writes the processed results into a new CSV file. It also maintains a log file to record every program execution.

## 🎯 Objectives
- Understand Python file handling.
- Learn file modes: `r`, `w`, and `a`.
- Use the `with open()` statement.
- Work with CSV files using Python's `csv` module.
- Read and write student marks.
- Calculate total marks and assign grades.
- Append execution details to a log file.
- Handle unusual inputs with clear error messages.

## 🛠️ Technologies Used
- Python 3
- VS Code / Google Colab
- CSV Module
- File Handling

## 📖 Tasks Completed

### 1. File Handling Examples
Created four simple examples covering:
- Read mode (`r`): Reading data from a file.
- Write mode (`w`): Writing data into a file.
- Append mode (`a`): Adding new content to an existing file.
- CSV module: Reading and writing CSV files.

Each example includes a one-line comment explaining its purpose.

### 2. Main Program – Student Marks Processing
Developed a Python program that:
- Reads student details and marks from `students.csv`.
- Calculates the total marks.
- Assigns grades based on total marks.
- Writes the processed data into `output.csv`.
- Appends a log entry to `log.txt` every time the program runs.

### 3. Testing
Executed the program three times and verified:
- Output CSV contains correct totals.
- Grade column is generated correctly.
- Log file contains three execution records.

### 4. Error Handling
Tested an unusual or invalid input to check whether the program handles errors properly.

The program displays a clear error message instead of failing unexpectedly.

## 📊 Sample Input

**students.csv**

| Name | Python | Java | DBMS |
|---|---:|---:|---:|
| Arun | 85 | 90 | 80 |
| Kumar | 70 | 75 | 65 |
| Ravi | 95 | 92 | 98 |

## 📈 Sample Output

**output.csv**

| Name | Python | Java | DBMS | Total | Grade |
|---|---:|---:|---:|---:|---|
| Arun | 85 | 90 | 80 | 255 | A |
| Kumar | 70 | 75 | 65 | 210 | B |
| Ravi | 95 | 92 | 98 | 285 | A |

*Sample output for demonstration.*

## 📁 Project Structure

```text
Task-21-Python-File-Handling/
│
├── file_handling_examples.py
├── student_marks.py
├── students.csv
├── output.csv
├── log.txt
├── README.md
└── Screenshots/
    ├── Input_CSV.png
    ├── Program_Output.png
    ├── Output_CSV.png
    └── Log_File.png
```

## 🚀 How to Run

1. Install Python 3.
2. Clone or download this repository.
3. Open the project in VS Code.
4. Make sure `students.csv` is in the project folder.
5. Run the following command:

```bash
python student_marks.py
```

6. Check `output.csv` for processed student marks.
7. Check `log.txt` for execution records.

## 🧪 Testing Instructions
- Run the program three times.
- Verify that the output CSV contains correct totals and grades.
- Confirm that `log.txt` contains three log entries.
- Test an unusual input and verify the error message.

## 👨‍💻 Author
**Abinesh T S**

B.Tech – Artificial Intelligence and Data Science

## 📌 Conclusion
This project helped me understand Python file handling, CSV operations, data processing, and basic error handling. It also improved my practical programming skills by working with real-world student marks data.
