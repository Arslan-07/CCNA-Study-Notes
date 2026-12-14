# Lesson 01 — Operating System Fundamentals
**Section:** Operating-Systems

## 1. What Is an Operating System (OS)?

An **Operating System (OS)** is system software that manages computer hardware and software resources. It provides an environment in which users and applications can operate.

The operating system acts as an interface between applications, users, and computer hardware.

### Examples of Operating Systems

- Microsoft Windows
- Linux
- macOS
- Android
- iOS

### Why Do We Need an Operating System?

Without an operating system, managing computer hardware and running applications would be much more difficult.

An operating system helps us:

- Run applications.
- Manage files and folders.
- Control hardware devices.
- Connect to networks.
- Manage CPU and memory resources.
- Protect data and user accounts.
- Provide an interface for users.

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

### Real-World Example

When you open a web browser:

1. You request the application through the user interface.
2. The operating system loads the application into memory.
3. The CPU executes its instructions.
4. The operating system manages access to hardware and system resources.
5. The application displays its interface and becomes ready to use.

---

## 2. Main Functions of an Operating System

An operating system performs several important functions to keep a computer working efficiently.

### 1. Process Management

A **process** is a program that is currently executing.

The operating system:

- Creates and terminates processes.
- Schedules CPU time.
- Manages running processes.
- Coordinates process execution.
- Handles process-related resource allocation.

**Example:** Running Chrome, Packet Tracer, and VS Code at the same time.

Detailed process management will be covered in Lesson 04.

### 2. Memory Management

The operating system manages RAM and allocates memory to running programs.

Its responsibilities include:

- Allocating memory to processes.
- Releasing memory when it is no longer needed.
- Tracking memory usage.
- Managing virtual memory.
- Protecting the memory space of processes.

**Example:** Windows manages RAM when multiple applications are open simultaneously.

### 3. File Management

The operating system manages files, folders, and storage access.

It allows users to:

- Create and delete files.
- Rename and move files.
- Organize folders.
- Access stored data.
- Apply file permissions.

**Example:** Saving a document in a folder on the computer.

Detailed file systems, directories, and permissions will be covered in Lesson 03.

### 4. Device Management

The operating system manages hardware devices and coordinates communication with them through device drivers.

Examples:

- Keyboard
- Mouse
- Printer
- Network adapter
- Storage devices

**Example:** Windows uses an appropriate device driver to communicate with a connected printer.

Device drivers and hardware management are covered separately in Computer Fundamentals, Lesson 09.

### 5. Security Management

The operating system protects system resources and user data.

Its responsibilities include:

- User authentication.
- Access control.
- Account management.
- File and resource permissions.
- Security updates.
- Protection against unauthorized access.

**Example:** Windows requires users to sign in with an authorized account before accessing their personal files.

Users, groups, and access control will be covered in Lesson 05.

### 6. Network Management

The operating system provides networking features that allow computers to communicate with other devices and networks.

Examples:

- IP configuration.
- Network adapter management.
- DNS configuration.
- Network connections.
- Routing information.

**Example:** A computer uses its network adapter and operating system networking services to communicate with other devices through a LAN or the Internet.

Detailed networking concepts will be covered in the Networking Fundamentals section.

### 7. User Interface

The operating system provides an interface through which users interact with the computer.

Two common interface types are:

**Graphical User Interface (GUI)**

Allows users to interact through graphical elements such as:

- Windows
- Icons
- Menus
- Buttons
- Mouse and touch controls

**Command-Line Interface (CLI)**

Allows users to interact with the operating system by entering text commands.

Examples:

- Windows Command Prompt (CMD)
- Windows PowerShell
- Linux Bash

### Summary Table

| Function | Purpose |
|---|---|
| Process Management | Manages running programs |
| Memory Management | Manages RAM and memory allocation |
| File Management | Manages files and folders |
| Device Management | Coordinates hardware communication |
| Security Management | Protects system resources |
| Network Management | Supports network communication |
| User Interface | Allows users to interact with the system |

---

## 3. Basic Operating System Architecture

**Operating System Architecture** describes how different components of an operating system work together.

A simplified operating system can be represented using these layers:

1. User Applications
2. User Interface and System Libraries
3. System Call Interface
4. Kernel
5. Hardware

### OS Architecture Diagram

```text
+--------------------------------+
|        User Applications       |
|  Browser, VS Code, Packet      |
|  Tracer                        |
+--------------------------------+
                |
                v
+--------------------------------+
|     User Interface / APIs      |
|       Shell / Libraries        |
+--------------------------------+
                |
                v
+--------------------------------+
|       System Call Interface    |
+--------------------------------+
                |
                v
+--------------------------------+
|             Kernel             |
|                                |
| Process Management             |
| Memory Management              |
| Device Management              |
| Filesystem Management          |
| Networking                     |
+--------------------------------+
                |
                v
+--------------------------------+
|            Hardware            |
| CPU, RAM, Storage, NIC          |
+--------------------------------+
```

### How It Works

1. A user opens an application.
2. The application requests services from the operating system.
3. When privileged operations are needed, the application uses operating system APIs and system calls.
4. The kernel handles the requested operation and manages system resources.
5. The result is returned to the application.

**Important Terms:**

- **User Space:** The environment where ordinary applications and many system utilities execute.
- **Kernel Space:** The privileged environment where the operating system kernel executes.
- **System Call:** A controlled interface through which a program requests a service from the operating system kernel.
- **API:** An Application Programming Interface that allows software components to request services from other components.

**Important:** This is a simplified learning model. Real operating systems may have additional layers, services, libraries, and components.

---

## 4. What Is a Kernel?

The **Kernel** is the central component of an operating system. It manages hardware resources and provides essential services to applications and other system components.

The kernel operates with high system privileges and controls access to important resources.

### Main Functions of the Kernel

- Process scheduling and management.
- Memory management.
- Hardware and device communication.
- Handling system calls.
- Supporting filesystem operations.
- Supporting network communication.
- Managing access to system resources.

### Example: Reading a File

When an application needs to read a file:

1. The application requests the file through an operating system interface.
2. The operating system processes the request.
3. The kernel manages the required storage access.
4. The storage device provides the requested data.
5. The data is made available to the application.

### Kernel Diagram

```text
         Applications
               |
               v
        System Call Interface
               |
               v
        +----------------+
        |     Kernel     |
        |                |
        | Process Mgmt   |
        | Memory Mgmt    |
        | Filesystems    |
        | Networking     |
        | Device Access  |
        +----------------+
               |
               v
            Hardware
```

### Common Kernel Architectures

| Kernel Type | Description |
|---|---|
| Monolithic Kernel | Many operating system services run in kernel space. |
| Microkernel | Keeps the kernel relatively small and moves more services into user space. |
| Hybrid Kernel | Combines design ideas from monolithic and microkernel architectures. |

### Examples

- **Linux:** Uses a monolithic kernel design with modular capabilities.
- **Windows:** Uses a hybrid kernel architecture.
- **macOS:** Uses the XNU hybrid kernel.

**Important:** Kernel architecture describes the internal design of an operating system. It does not describe the operating system's graphical appearance.

---

## 5. What Is a Shell?

A **Shell** is a program that provides an interface for users to interact with an operating system.

A shell accepts commands or user instructions and helps execute the requested operations.

### Types of Shell Interfaces

#### 1. Command-Line Shell

Users enter text commands to interact with the operating system.

Examples:

- Windows PowerShell
- Windows Command Prompt (CMD)
- Linux Bash

#### 2. Graphical Shell

A graphical shell provides an environment for interacting with the operating system through graphical elements.

Examples:

- Windows desktop environment.
- Linux desktop environments such as GNOME and KDE Plasma.

### Shell vs Kernel

| Shell | Kernel |
|---|---|
| Provides an interface for users | Manages system resources |
| Accepts commands and user instructions | Controls core operating system functions |
| Helps execute commands and applications | Provides essential operating system services |
| Usually operates in user space | Operates in kernel space |

### Shell vs Terminal

These terms are related but not identical.

- **Shell:** A program that interprets commands and provides an interface to operating system services.
- **Terminal:** An application that provides a text-based interface through which users can access a command-line shell.

**Example:** Windows Terminal can host PowerShell and Command Prompt sessions.

### Simple Example

When you type `hostname` in Windows CMD:

1. The command interpreter receives the command.
2. Windows executes the corresponding command-line utility.
3. The utility retrieves the computer name.
4. The result is displayed in the terminal window.

---

## 6. Introduction to Windows Command-Line Environments

A **Command-Line Interface (CLI)** allows users to interact with an operating system by entering text commands.

Windows provides two common command-line environments:

### 1. Command Prompt (CMD)

Command Prompt is a Windows command interpreter used to execute commands and batch scripts.

Common uses include:

- Checking network configuration.
- Managing directories.
- Testing network connectivity.
- Viewing system information.

### 2. Windows PowerShell

PowerShell is a command-line shell and scripting environment designed for system administration and automation.

It provides commands called **cmdlets** and supports structured objects.

Common uses include:

- Managing network adapters.
- Inspecting running processes.
- Managing system services.
- Retrieving system information.
- Automating administrative tasks.

### CMD vs PowerShell

| Feature | CMD | PowerShell |
|---|---|---|
| Type | Command interpreter | Shell and scripting environment |
| Main Purpose | Basic Windows command execution | System administration and automation |
| Scripting | Batch files | PowerShell scripts |
| Output | Primarily text | Structured .NET objects |
| Networking | Basic network commands | Advanced network administration capabilities |

**Important:** PowerShell can also execute many traditional Windows commands. However, its cmdlets and scripting capabilities provide additional administration features.

Detailed Windows and Linux command-line operations will be covered in Lesson 06.

---

## 7. Practical — Explore Your Operating System

In this practical, we will identify basic information about the Windows operating system.

### Practical 01 — Open System Information

1. Press `Windows + R`.
2. Type:

```text
msinfo32
```

3. Press Enter.
4. Explore the displayed system information.

Observe:

- OS Name.
- OS Version.
- System Manufacturer.
- System Model.
- System Type.
- Processor.
- Installed Physical Memory (RAM).

### Practical 02 — Check Windows Version

Press `Windows + R` and type:

```text
winver
```

Press Enter.

Observe the Windows version and operating system build information.

### Practical 03 — Check Computer Name

Open CMD and run:

```cmd
hostname
```

This command displays the computer's hostname.

### Practical 04 — Check Current User

Run:

```cmd
whoami
```

This command displays the currently logged-in user account.

### Practical 05 — Open PowerShell

1. Open the Start Menu.
2. Search for `PowerShell`.
3. Open Windows PowerShell or PowerShell.
4. Run:

```powershell
Get-ComputerInfo -Property WindowsProductName, WindowsVersion, OsArchitecture
```

This command displays selected operating system information.

### Practical Record

Record the information from your computer.

| Information | Your Result |
|---|---|
| Operating System | |
| Windows Version | |
| OS Architecture | 64-bit / 32-bit |
| Computer Name | |
| Current User | |
| Processor | |
| Installed RAM | |

**Learning Outcome:** You should be able to identify your operating system, check basic system information, and recognize the purpose of CMD and PowerShell.

---

## 8. Quick Revision

- An operating system manages computer hardware and software resources.
- Windows, Linux, macOS, Android, and iOS are examples of operating systems.
- The OS manages processes, memory, files, devices, security, and networking.
- The kernel is the central component of an operating system.
- A system call allows a program to request services from the kernel.
- User space is where ordinary applications execute.
- Kernel space is where the privileged kernel operates.
- A shell provides an interface for interacting with the operating system.
- A terminal provides access to a command-line interface.
- CMD and PowerShell are common Windows command-line environments.
- PowerShell supports system administration and automation.
- `msinfo32` opens System Information.
- `winver` displays Windows version information.
- `hostname` displays the computer name.
- `whoami` displays the current user identity.

---

**Next Lesson:** [Lesson 02 — Windows vs Linux](02-Windows-vs-Linux.md)
