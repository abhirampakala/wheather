A simple Python project demonstrating package imports from a utilities module, including math and string helpers.

📁 Project Structure
project/
│
├── mainb.py
└── utilities/
    ├── __init__.py
    ├── math_utils.py
    └── strint_utils.py

📜 Description

This project shows how to organize Python code using packages and modules.
mainb.py imports functions from two modules located inside the utilities package:

math_utils.py — contains math-related helper functions (e.g., add).

strint_utils.py — contains string-handling utilities (e.g., uppercase).

▶️ Running the Project

Make sure you are in the root project directory, then run:

python mainb.py


Expected output:

8
HELLO

🔧 Requirements

Python 3.7+

A proper package structure (ensure utilities/__init__.py exists)

📦 Example Utility Modules

math_utils.py

def add(a, b):
    return a + b


strint_utils.py

def uppercase(text):
    return text.upper()

✨ Notes

Ensure the utilities folder is in the same directory as mainb.py.

The presence of __init__.py makes utilities a valid Python package so that imports work correctly.
