# Phase 0 - Setup Notes 🐍

## 1. Introduction

This document contains the setup information and environment configuration for my Python learning journey.

The purpose of this phase is to prepare my computer for Python programming and understand the basic tools required to write and execute Python programs.

## 2. System Information

- **Operating System:** Windows
- **Programming Language:** Python
- **Python Version:** 3.15
- **Installation Method:** Python Install Manager (.msix)
- **Terminal:** Windows Command Prompt (CMD)
- **Code Editor:** Notepad

## 3. Python Installation

Python was installed using the official Python Install Manager.

To check the installed Python version, use:

```cmd
python --version
```

To list installed Python versions, use:

```cmd
py --list
```

To check the Python executable location, use:

```cmd
where python
```

## 4. Basic CMD Commands

| Command | Purpose |
|---|---|
| `cd` | Change directory |
| `dir` | List files and folders |
| `mkdir` | Create a new folder |
| `cls` | Clear the terminal |
| `cd ..` | Move to parent directory |
| `python --version` | Check Python version |
| `python filename.py` | Run a Python script |

## 5. Project Directory Structure

```text
python-mastery-journey/
│
├── README.md
│
├── Phase-0/
│   ├── hello.py
│   ├── standard_library.py
│   └── setup-notes.md
│
└── Phase-1/
```

## 6. Creating a Python File

To create a Python file using CMD:

```cmd
notepad hello.py
```

Write the following code:

```python
print("Hello, Python!")
print("My Python journey starts here.")
print(100 + 200)
```

Save the file using `Ctrl + S`.

## 7. Running a Python Script

To execute the Python file:

```cmd
python hello.py
```

Alternatively:

```cmd
py hello.py
```

Expected output:

```text
Hello, Python!
My Python journey starts here.
300
```

## 8. Python Execution Modes

Python provides two basic ways to execute code:

### Interactive Mode

- Write code directly in the Python interpreter.
- Get immediate results.
- Useful for testing small expressions.

Example:

```python
>>> 10 + 20
30
```

### Script Execution

- Write code in a `.py` file.
- Save the file.
- Execute it through CMD.

Example:

```cmd
python hello.py
```

## 9. Learning Objectives

By completing Phase 0, I aim to:

- Install and configure Python.
- Understand Python PATH.
- Learn basic CMD commands.
- Create folders and files using CMD.
- Understand Interactive Mode and Script Execution.
- Write and execute my first Python program.
- Organize my Python learning projects.
- Use GitHub to document my progress.

## 10. Current Progress

**Phase:** 0 - Environment Setup and Python Basics

**Status:** In Progress

I am building my Python programming foundation step by step and documenting my learning process through GitHub.

---

*Every expert was once a beginner. This is the beginning of my Python journey!* 🚀
