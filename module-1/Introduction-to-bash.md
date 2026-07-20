# 🐚 Linux Shell and Bash Training Report

## 📘 Introduction
This report provides a detailed explanation of essential Linux concepts:  
- Shell and Bash basics  
- Filesystem hierarchy  
- File and directory permissions  
- Basic file operations  
- Redirection and pipes  
- Wildcards, quoting, and escaping characters  


---

# 🔹 1. Shell and Bash

- **Shell**: A command-line interface to interact with the operating system.  
- **Bash (Bourne Again Shell)**: The most widely used Linux shell, offering scripting capabilities and advanced features.  

👉 Example:
```bash
echo "Hello, Linux!"


# 🔹 Filesystem Structure
# 📂 Linux Filesystem Structure

## 📘 Introduction
Linux uses a **hierarchical directory structure** starting from the root `/`.  
Every file and directory is organized under this tree.  
Understanding these directories is essential for system administration.

---

## 🔹 Key Directories

| Directory | Purpose |
|-----------|---------|
| `/`       | Root directory, base of the filesystem |
| `/home`   | User home directories (e.g., `/home/divyam`) |
| `/etc`    | System configuration files |
| `/var`    | Variable data (logs, spool files, cache) |
| `/boot`   | Kernel and bootloader files |

---

## 🔹 Examples

### Navigate to `/home`
```bash
cd /home
ls

# 🔐 File and Directory Permissions in Linux

## 📘 Introduction
Linux uses a permission system to control **who can read, write, or execute files and directories**.  
This ensures security and proper access management in multi‑user environments.

---

## 🔹 Permission Types

- **Read (r)** → View contents of a file or list a directory.  
- **Write (w)** → Modify contents of a file or add/remove files in a directory.  
- **Execute (x)** → Run a file as a program or enter a directory.  

---

## 🔹 Permission Representation

Permissions are shown in **symbolic** or **numeric (octal)** form.

### Symbolic Example:
```bash
-rwxr-xr--


# 📂 Basic File Operations in Linux

## 📘 Introduction
Linux provides powerful commands to manage files and directories.  
The most commonly used operations are **listing, copying, moving, renaming, and deleting files**.  

---

## 🔹 Common Commands

| Command | Purpose |
|---------|---------|
| `ls`    | List files and directories |
| `cp`    | Copy files or directories |
| `mv`    | Move or rename files/directories |
| `rm`    | Remove (delete) files or directories |
| `pwd`   | Show current working directory |

---

## 🔹 Examples

### 1. List Files
```bash
ls
ls -l        # Detailed list
ls -a        # Show hidden files


# 🔄 Redirection and Pipes | ✨ Wildcards, Quoting, Escaping

## 📘 Introduction
Linux provides powerful features for handling input/output and text processing.  
This section covers **redirection**, **pipes**, and **special character handling**.

---

# 🔹 1. Redirection

- `>` → Redirect output (overwrite existing file)  
- `>>` → Redirect output (append to file)  
- `<` → Redirect input from a file  

👉 Examples:
```bash
ls > files.txt        # Save output to files.txt (overwrite)
echo "New line" >> notes.txt   # Append text to notes.txt
sort < unsorted.txt   # Take input from unsorted.txt

# 📦 Pipes in Linux

## 📘 Introduction
A **pipe (`|`)** in Linux connects the output of one command to the input of another.  
This allows chaining commands together to process data efficiently without creating temporary files.

---

## 🔹 How Pipes Work
- **Command1 | Command2** → Output of Command1 becomes input for Command2.  
- Pipes can be chained multiple times to build powerful workflows.

---

## 🔹 Examples

### 1. Filter Files
```bash
ls | grep ".txt"


# ✨ Wildcards in Linux

## 📘 Introduction
Linux provides **wildcards** for flexible file matching and **quoting** methods to control how text and variables are interpreted.  
These are essential for working with files and writing shell scripts.

---

# 🔹 1. Wildcards

Wildcards allow pattern matching in filenames:

- `*` → Matches any number of characters  
- `?` → Matches a single character  
- `[ ]` → Matches any one character inside the brackets  

👉 Examples:
```bash
ls *.txt        # List all files ending with .txt
ls file?.txt    # Match file1.txt, file2.txt
ls [abc]*.log   # Match files starting with a, b, or c and ending with .log

## 📘 Introduction
This training report provides a comprehensive guide to installing Linux using different approaches.  
We will cover **Virtual Machine installation**, **Bare-metal installation**, and **Partitioning schemes**.  
The goal is to help learners understand both practical steps and underlying concepts.

---

## 🔹 1. Installing Linux in a Virtual Machine (VirtualBox / VMware)

### ✅ Why Use a VM?
- Safe environment for experimentation  
- No risk to host OS  
- Easy to reset or clone  

### ⚙️ Steps:
1. **Download ISO**: Obtain a Linux distribution (Ubuntu, Fedora, Debian, etc.).
2. **Install VirtualBox/VMware**: Set up virtualization software.
3. **Create New VM**:
   - Allocate CPU cores and RAM (e.g., 2 cores, 4 GB RAM).
   - Create a virtual hard disk (20–40 GB recommended).
4. **Mount ISO**: Attach the Linux ISO to the VM’s optical drive.
5. **Boot & Install**: Follow the Linux installer prompts.
6. **Post‑Install Setup**:
   - Install Guest Additions/VMware Tools for better performance.
   - Configure shared folders and networking.

---

## 🔹 2. Bare-Metal Installation (Dual Boot / Full Disk)

### ✅ Options:
- **Dual Boot**: Linux alongside Windows, choose OS at startup.
- **Full Disk**: Linux takes over the entire drive.

### ⚙️ Steps:
1. **Backup Data**: Always secure important files.
2. **Create Bootable USB**: Use tools like Rufus or BalenaEtcher.
3. **BIOS/UEFI Settings**:
   - Enable USB boot.
   - Disable Secure Boot if required.
4. **Partitioning**:
   - Choose **Install alongside Windows** (dual boot) or **Erase disk** (full install).
   - Manual partitioning for advanced users.
5. **Installation**:
   - Select language, keyboard, and time zone.
   - Create user account and password.
6. **Bootloader (GRUB)**:
   - Installed automatically.
   - Allows OS selection at startup.

---

## 🔹 3. Partitioning Schemes: MBR vs GPT

### 🧩 MBR (Master Boot Record)
- Legacy partitioning system.
- Supports up to **4 primary partitions**.
- Maximum disk size: **2 TB**.

### 🧩 GPT (GUID Partition Table)
- Modern replacement for MBR.
- Supports **128 partitions**.
- Handles disks larger than **2 TB**.
- Required for UEFI systems.

---

## 🔹 4. Common Linux Partitions

- `/` → Root directory (system files).  
- `/home` → User files and settings.  
- `/swap` → Virtual memory (usually 1–2× RAM size).  
- `/boot` → Kernel and bootloader files.  

---

## 🎯 Conclusion
Linux installation can be done safely in a **Virtual Machine** for practice, or on **bare metal** for full performance.  
Understanding **partitioning schemes** (MBR vs GPT) and **essential partitions** ensures a smooth setup.  

> *Prepared by: **Divyam Garg** (URN: 2513993, TRCS‑201)*  
> *With dedication to clarity and practical learning ✨*