
# Lesson 10 — Operating System Fundamentals

## 1. What is an Operating System (OS)?

An **Operating System (OS)** is system software that manages computer hardware and software resources. It provides an environment where users and applications can work.

The operating system acts as a bridge between users, applications, and computer hardware.

### Examples of Operating Systems

- Microsoft Windows
- Linux
- macOS
- Android
- iOS

### Why Do We Need an Operating System?

Without an operating system, using computer hardware and running applications would be very difficult.

An OS helps us:

- Run applications.
- Manage files and folders.
- Control hardware devices.
- Connect to networks.
- Manage system resources.
- Protect data and user accounts.

### Simple Diagram

```text
          User
           |
           v
       Applications
           |
           v
     Operating System
           |
           v
        Hardware
```

---

## 2. Main Functions of an Operating System

An operating system performs several important functions.

### 1. Process Management

A process is a program that is currently running.

The OS:

- Creates processes.
- Schedules CPU time.
- Manages running processes.
- Terminates processes when required.

**Example:** Running Chrome, Packet Tracer, and VS Code at the same time.

### 2. Memory Management

The OS manages RAM and allocates memory to running programs.

Its responsibilities include:

- Allocating memory.
- Releasing memory.
- Managing memory usage.
- Supporting virtual memory.

**Example:** Windows manages RAM when multiple applications are open.

### 3. File Management

The OS manages files and folders.

It allows users to:

- Create files.
- Delete files.
- Rename files.
- Copy and move files.
- Organize folders.
- Control file permissions.

### 4. Device Management

The OS manages hardware devices through device drivers.

Examples:

- Keyboard
- Mouse
- Printer
- Network adapter
- Storage devices

### 5. Security Management

The OS protects system resources and user data.

Examples:

- User accounts.
- Password authentication.
- File permissions.
- Access control.
- Security updates.

### 6. Network Management

The OS provides networking features that allow computers to communicate.

Examples:

- IP configuration.
- Network adapter management.
- DNS configuration.
- Routing information.
- Network connections.

### 7. User Interface

The OS provides an interface through which users interact with the computer.

Two common interfaces are:

- **GUI:** Graphical User Interface.
- **CLI:** Command-Line Interface.

### Summary Table

| Function | Purpose |
|---|---|
| Process Management | Manages running programs |
| Memory Management | Manages RAM |
| File Management | Manages files and folders |
| Device Management | Controls hardware devices |
| Security Management | Protects system resources |
| Network Management | Manages network communication |
| User Interface | Allows users to interact with the system |

---

## 3. Basic Operating System Architecture

Operating System Architecture describes how different parts of an OS work together.

A simplified operating system contains these layers:

1. User Applications
2. User Interface / System Libraries
3. Kernel
4. Hardware

### OS Architecture Diagram

```text
+-----------------------------+
|       User Applications     |
|  Browser, VS Code, Packet   |
|  Tracer                     |
+-----------------------------+
              |
              v
+-----------------------------+
|       User Interface        |
|       GUI / Shell           |
+-----------------------------+
              |
              v
+-----------------------------+
|           Kernel            |
| Process, Memory, Devices,   |
| Filesystem, Networking      |
+-----------------------------+
              |
              v
+-----------------------------+
|          Hardware           |
| CPU, RAM, Disk, NIC         |
+-----------------------------+
```

### How It Works

1. The user opens an application.
2. The application requests services from the operating system.
3. The OS uses system calls to request services from the kernel.
4. The kernel manages hardware resources.
5. The result is returned to the application.

**Important:** This is a simplified learning model. Real operating systems may have additional layers and components.

---

## 4. What is a Kernel?

The **Kernel** is the central part of an operating system. It manages hardware resources and provides essential services to applications.

It operates with high system privileges.

### Main Functions of the Kernel

- Process management.
- Memory management.
- Hardware communication.
- Device management.
- File system operations.
- Network communication.

### Example

When an application needs to read a file:

1. The application requests the file.
2. The OS passes the request through the appropriate system interface.
3. The kernel manages the storage access.
4. The requested data is returned to the application.

### Kernel Diagram

```text
       Applications
             |
             v
       System Calls
             |
             v
        +---------+
        |  Kernel |
        |         |
        | Process |
        | Memory  |
        | Network |
        | Devices |
        +---------+
             |
             v
          Hardware
```

### Common Kernel Types

| Kernel Type | Description |
|---|---|
| Monolithic Kernel | Many OS services run in kernel space |
| Microkernel | Keeps the kernel smaller and moves more services outside it |
| Hybrid Kernel | Combines design ideas from different kernel architectures |

**Examples:**

- Linux uses a monolithic kernel design with modular capabilities.
- Windows uses a hybrid kernel architecture.
- macOS uses the XNU hybrid kernel.

---

## 5. What is a Shell?

A **Shell** is a program that provides an interface for users to interact with the operating system.

A shell accepts user commands and helps execute them.

### Types of Shell Interfaces

**1. Command-Line Shell**

Users enter commands using text.

Examples:

- Windows PowerShell
- Windows Command Prompt (CMD)
- Linux Bash

**2. Graphical Shell**

Users interact with the operating system through graphical elements.

Examples:

- Windows desktop environment.
- Linux desktop environments such as GNOME and KDE Plasma.

### Shell vs Kernel

| Shell | Kernel |
|---|---|
| Provides a user interface | Manages system resources |
| Accepts user commands | Controls hardware and core OS functions |
| Runs commands and applications | Provides essential OS services |
| Works mainly in user space | Runs in kernel space |

### Simple Example

When you type `ipconfig` in Windows CMD:

1. The shell receives the command.
2. Windows runs the appropriate command-line program.
3. The program requests network configuration information.
4. The OS provides the information.
5. The result appears on the screen.

**Important:** A shell and a terminal are not the same thing. A terminal is an application that provides access to a command-line shell.

---

## 6. Practical — Windows CLI

CLI stands for **Command-Line Interface**.

It allows users to interact with the operating system by entering commands.

Windows provides two common command-line environments:

- Command Prompt (CMD)
- PowerShell

### Practical 01 — Open CMD

1. Press `Windows + R`.
2. Type:

```cmd
cmd
```

3. Press Enter.

### Practical 02 — Basic Windows Commands

**1. Check Current Directory**

```cmd
cd
```

Displays the current working directory.

**2. List Files and Folders**

```cmd
dir
```

Displays files and folders in the current directory.

**3. Check Windows Version**

```cmd
winver
```

Displays Windows version information.

**4. Check Computer Name**

```cmd
hostname
```

Displays the computer name.

**5. Display IP Configuration**

```cmd
ipconfig
```

Displays basic network configuration.

**6. Display Detailed IP Configuration**

```cmd
ipconfig /all
```

Displays detailed network adapter information.

**7. Test Network Connectivity**

```cmd
ping 8.8.8.8
```

Tests connectivity to the specified IP address, provided the destination allows ICMP traffic.

**8. Display Running Processes**

```cmd
tasklist
```

Displays running processes.

**9. Clear the Screen**

```cmd
cls
```

Clears the CMD screen.

**10. Display Command Help**

```cmd
help
```

Displays a list of available CMD commands.

### Practical 03 — Basic PowerShell Commands

Open PowerShell and run:

**Check Computer Name**

```powershell
$env:COMPUTERNAME
```

**List Files and Folders**

```powershell
Get-ChildItem
```

**Display Network Adapters**

```powershell
Get-NetAdapter
```

**Display IP Configuration**

```powershell
Get-NetIPConfiguration
```

**Display Running Processes**

```powershell
Get-Process
```

**Display System Information**

```powershell
Get-ComputerInfo
```

### CMD vs PowerShell

| Feature | CMD | PowerShell |
|---|---|---|
| Interface | Command line | Command line |
| Main Purpose | Basic Windows commands | System administration and automation |
| Scripting | Batch files | PowerShell scripts |
| Output | Mainly text | Structured objects |
| Networking | Basic commands | Advanced network management commands |

---

## 7. Quick Revision

- An operating system manages computer hardware and software.
- The OS manages processes, memory, files, devices, security, and networking.
- The kernel is the central part of an operating system.
- A shell provides an interface for executing commands.
- CMD and PowerShell are Windows command-line environments.
- `ipconfig` displays basic network configuration.
- `Get-NetAdapter` displays network adapter information.
- `Get-Process` displays running processes.

---
