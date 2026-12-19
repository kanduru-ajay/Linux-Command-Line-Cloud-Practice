# 🐧 Linux Command Line for the Cloud

## 📌 Project Overview

This project focuses on learning and practising essential Linux command-line operations commonly used by cloud engineers and system administrators.

It covers file management, directory operations, permissions, package installation, process monitoring, disk and memory management, and running a simple Python web server.

## 🎯 Objectives

- Understand basic Linux terminal commands.
- Practise creating, copying, moving and deleting files.
- Learn Linux file permissions and ownership.
- Install and manage software packages.
- Monitor running processes and system resources.
- Start and test a basic web server using Python.

## 🛠️ Environment and Tools

- Linux / Ubuntu
- Windows Subsystem for Linux (WSL) or Google Cloud Shell
- Python 3
- Linux Terminal

## 📚 Commands Practised

### 1. File and Directory Management

| Command | Description |
|---|---|
| `pwd` | Displays the current directory |
| `ls -la` | Lists files and directories |
| `cd` | Changes the directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `rm` | Removes files |

### 2. Permissions and Ownership

| Command | Description |
|---|---|
| `chmod` | Changes file permissions |
| `chown` | Changes file ownership |
| `whoami` | Displays the current username |

### 3. Package Management

| Command | Description |
|---|---|
| `sudo apt update` | Updates package information |
| `sudo apt install tree` | Installs the tree utility |

### 4. Process Monitoring

| Command | Description |
|---|---|
| `ps` | Displays running processes |
| `ps aux` | Displays detailed process information |
| `top` | Monitors running processes |

### 5. Disk and Memory Management

| Command | Description |
|---|---|
| `df -h` | Displays disk usage |
| `free -h` | Displays memory usage |

## 🌐 Running a Simple Python Web Server

A basic web server can be started using:

```bash
python3 -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000
```

To stop the server, press `Ctrl + C` in the terminal.

## 📂 Project Structure

```text
Linux-Command-Line-Cloud-Practice/
│
├── README.md
├── command-log.md
├── practice.sh
├── screenshots/
│   ├── file-management.png
│   ├── permissions.png
│   ├── package-installation.png
│   ├── process-monitoring.png
│   └── web-server.png
│
└── Linux_Command_Line_Practice_Log.pdf
```

## 💡 Learning Outcomes

- Gained practical knowledge of Linux commands.
- Understood file permissions and ownership.
- Learned basic Linux package management.
- Practised monitoring system resources.
- Successfully practised starting a local Python web server.

## 👨‍💻 Author

**K Ajay**

## Star

If you like this repository please hit it with a star!!

## ⭐ Conclusion

This project provides a practical introduction to Linux command-line operations and builds a foundation for working with cloud platforms, virtual machines and Linux-based servers.
