# Employee Data Formatter 📋

This project demonstrates advanced string manipulation techniques in Python, specifically focusing on how to process and display professional record data.

## 🚀 Features
* **String Concatenation**: Building full names and addresses dynamically.
* **Type Casting**: Converting integers to strings for clear reporting.
* **f-Strings**: Utilizing modern Python formatting for clean, readable output.
* **String Slicing**: Extracting specific metadata (Department, Year, Initials) from a standardized ID string.

## 💻 Code Highlight: The Slicing Logic
The script takes a complex ID like `DEV-2026-JD-001` and breaks it down automatically:
- `[0:3]` -> Extracts the Department.
- `[4:8]` -> Extracts the Year.
- `[9:11]` -> Extracts the Employee Initials.

## 🛠️ How to Run
1. Clone this repository.
2. Ensure you have Python 3.x installed.
3. Run the script:
   ```bash
   python employee_info.py
