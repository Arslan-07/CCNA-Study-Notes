# Lesson 06 — Windows and Linux Command-Line Fundamentals

**Section:** Operating-Systems

## 1. What Is a Command-Line Interface (CLI)?

A **Command-Line Interface (CLI)** is a way to interact with a computer by entering text commands instead of using graphical buttons, icons and menus.

Through CLI, users can perform different system and networking tasks, such as:

- Managing files and directories.
- Checking system information.
- Managing network settings.
- Testing network connectivity.
- Troubleshooting network problems.
- Managing users and services.
- Automating repetitive tasks.

### CLI vs GUI

**GUI (Graphical User Interface):** Users interact with a computer through windows, icons, buttons and menus.

**CLI (Command-Line Interface):** Users interact with a computer by typing commands.

| CLI | GUI |
|---|---|
| Uses text commands. | Uses graphical elements. |
| Requires knowledge of command syntax. | Usually easier for beginners. |
| Can be faster for repetitive tasks. | Often easier for visual tasks. |
| Supports scripting and automation. | Automation may require additional tools. |
| Commonly used on servers and network devices. | Commonly used on desktop computers. |

### Simple Example

Suppose you want to display the files inside a folder.

**Using GUI:**

1. Open File Explorer.
2. Navigate to the required folder.
3. View the files.

**Using Windows CMD:**

```cmd
dir
```

This displays files and folders in the current directory.

### Why Is CLI Important for Network Engineers?

Network Engineers use CLI to:

- Configure routers and switches.
- Check IP addresses and network interfaces.
- Test network connectivity.
- Troubleshoot DNS problems.
- Inspect routing tables.
- Manage Linux servers.
- Monitor network connections.
- Automate repetitive administrative tasks.

Cisco routers and switches also provide a CLI for configuration, verification and troubleshooting.

---

## 2. CMD, PowerShell and Linux Terminal

Different operating systems provide different command-line environments.

### 2.1 Windows Command Prompt (CMD)

**CMD (Command Prompt)** is a traditional command-line interpreter available in Windows.

It allows users to execute Windows commands and perform basic system operations.

Common uses:

- Displaying files and directories.
- Checking IP configuration.
- Testing network connectivity.
- Managing basic files and folders.
- Running batch scripts.

Example:

```cmd
ipconfig
```

Displays network adapter IP configuration.

### 2.2 Windows PowerShell

**PowerShell** is a command-line shell and scripting language developed by Microsoft.

It provides advanced system administration and automation capabilities.

Unlike traditional CMD commands that mainly work with text output, PowerShell uses structured objects that can be filtered, selected and passed between commands.

Examples:

**Display Network Adapters**

```powershell
Get-NetAdapter
```

**Display Running Processes**

```powershell
Get-Process
```

**Display Windows Services**

```powershell
Get-Service
```

### 2.3 Linux Terminal

A **Linux Terminal** is an application that provides access to a command-line shell.

Common Linux shells include:

- Bash
- Zsh
- Fish
- Sh

Bash is widely used for Linux administration and shell scripting.

Example:

```bash
ip addr
```

Displays network interface and IP address information.

### CMD vs PowerShell vs Linux Shell

| Feature | CMD | PowerShell | Linux Shell |
|---|---|---|---|
| Platform | Windows | Windows and other platforms | Linux and other Unix-like systems |
| Main Purpose | Traditional Windows commands | Administration and automation | Linux administration and automation |
| Command Style | Traditional commands | Cmdlets and other commands | Shell commands and utilities |
| Example | `ipconfig` | `Get-NetAdapter` | `ip addr` |
| Scripting | Batch files | PowerShell scripts | Shell scripts |

**Important Technical Notes:**

- A terminal is the application that provides an interface to a shell.
- CMD is a command interpreter.
- PowerShell is a shell and scripting language.
- Bash is a Linux shell.
- PowerShell is also available on Linux and macOS.
- A command entered into CMD may not work in PowerShell or Bash because command names and syntax differ.

---

## 3. Basic Command Syntax

A command is an instruction given to an operating system through its command-line environment.

A command may contain a command name, options, arguments and paths.

### Basic Command Structure

```text
command  option  argument
```

Example:

```cmd
ping -n 4 192.168.1.1
```

| Part | Meaning |
|---|---|
| `ping` | Command name. |
| `-n 4` | Windows option to send four requests. |
| `192.168.1.1` | Destination IP address. |

### Important Command-Line Terms

**Command:** The instruction executed by the system.

**Option / Switch:** Changes how a command behaves.

**Argument:** Information supplied to a command.

**Path:** The location of a file or directory.

**Current Working Directory:** The directory in which the command-line shell is currently operating.

### Example — Windows CMD

```cmd
dir /w
```

- `dir` displays files and folders.
- `/w` changes the display format to a wide view.

### Example — Linux

```bash
ls -l /home
```

- `ls` lists files and directories.
- `-l` displays detailed information.
- `/home` is the directory being listed.

### Getting Command Help

Different command-line environments provide different help methods.

**Windows CMD:**

```cmd
ipconfig /?
```

Displays help for the `ipconfig` command.

**PowerShell:**

```powershell
Get-Help Get-NetAdapter
```

Displays help for a PowerShell command when the relevant help content is available.

**Linux:**

```bash
man ls
```

Displays the manual page for the `ls` command when manual pages are installed.

You can also use:

```bash
ls --help
```

### Important Command-Line Tips

- Understand a command before executing it.
- Check command syntax and available options.
- Use quotes around paths containing spaces.
- Be careful with commands that delete files or modify system settings.
- Some commands require administrator or root privileges.
- Do not execute unfamiliar commands copied from untrusted sources.

---

## 4. Windows CMD Basic Commands

These commands are useful for everyday Windows system and file management.

### 4.1 Display Current Directory

```cmd
cd
```

Displays the current working directory.

### 4.2 List Files and Folders

```cmd
dir
```

Displays files and folders in the current directory.

### 4.3 Change Directory

```cmd
cd Documents
```

Moves into the Documents directory if it exists in the current location.

### 4.4 Move to Parent Directory

```cmd
cd ..
```

Moves one directory level up.

### 4.5 Change Drive and Directory

```cmd
cd /d D:\CCNA
```

Changes both the current drive and directory.

The `/d` option is useful when moving between different Windows drives.

### 4.6 Clear Command Screen

```cmd
cls
```

Clears the CMD screen.

### 4.7 Create a Directory

```cmd
mkdir CCNA
```

Creates a folder named `CCNA` in the current directory.

### 4.8 Create a Text File

```cmd
echo Hello CCNA > notes.txt
```

Creates a file named `notes.txt` and writes text into it.

**Important:** If the file already exists, `>` overwrites its previous contents.

To append text instead of overwriting:

```cmd
echo More CCNA Notes >> notes.txt
```

### 4.9 Display File Contents

```cmd
type notes.txt
```

Displays the contents of a text file.

### 4.10 Copy a File

```cmd
copy notes.txt backup.txt
```

Copies the file into a new file named `backup.txt`.

### 4.11 Rename a File

```cmd
ren notes.txt lesson.txt
```

Renames the file.

### 4.12 Delete a File

```cmd
del lesson.txt
```

Deletes the specified file.

**Warning:** CMD's `del` command does not normally move the file to the Recycle Bin. Use it carefully.

### 4.13 Remove an Empty Directory

```cmd
rmdir CCNA
```

Removes an empty directory.

### 4.14 Display Help

```cmd
help
```

Displays a list of available CMD commands.

---

## 5. Windows PowerShell Basic Commands

PowerShell is especially useful for system administration, network management and automation.

PowerShell commands are commonly known as **cmdlets**.

Many cmdlets follow a `Verb-Noun` naming convention.

Examples:

- `Get-Process`
- `Get-Service`
- `Get-ChildItem`
- `Get-NetAdapter`

### 5.1 Display Current Directory

```powershell
Get-Location
```

Displays the current working directory.

### 5.2 List Files and Folders

```powershell
Get-ChildItem
```

Displays files and directories in the current location.

The following alias can also be used:

```powershell
ls
```

### 5.3 Change Directory

```powershell
Set-Location Documents
```

Moves into the Documents directory.

### 5.4 Create a Directory

```powershell
New-Item -ItemType Directory -Name CCNA
```

Creates a new directory named `CCNA`.

### 5.5 Create a File

```powershell
New-Item -ItemType File -Name notes.txt
```

Creates an empty file named `notes.txt`.

### 5.6 Write Text to a File

```powershell
Set-Content -Path notes.txt -Value "My CCNA Notes"
```

Creates or replaces the file contents with the specified text.

### 5.7 Read File Contents

```powershell
Get-Content notes.txt
```

Displays the contents of a file.

### 5.8 Copy a File

```powershell
Copy-Item notes.txt backup.txt
```

Copies the file.

### 5.9 Rename a File

```powershell
Rename-Item notes.txt lesson.txt
```

Renames the file.

### 5.10 Remove a File

```powershell
Remove-Item lesson.txt
```

Removes the specified file.

**Warning:** Check the path carefully before using `Remove-Item`.

### 5.11 Display Network Adapters

```powershell
Get-NetAdapter
```

Displays network adapters and their status.

### 5.12 Display IP Configuration

```powershell
Get-NetIPConfiguration
```

Displays IP configuration information.

### 5.13 Display Running Processes

```powershell
Get-Process
```

Displays running processes.

### 5.14 Display Windows Services

```powershell
Get-Service
```

Displays Windows services.

---

## 6. Linux Basic Commands

Linux commands are widely used for server administration, network management and troubleshooting.

### 6.1 Display Current Directory

```bash
pwd
```

Displays the current working directory.

### 6.2 List Files and Directories

```bash
ls
```

Displays files and directories.

### 6.3 Display Detailed File Information

```bash
ls -l
```

Displays file permissions, ownership, size and modification information.

### 6.4 Change Directory

```bash
cd Documents
```

Moves into the Documents directory if it exists in the current location.

### 6.5 Move to Parent Directory

```bash
cd ..
```

Moves one directory level up.

### 6.6 Move to Home Directory

```bash
cd ~
```

Moves to the current user's home directory.

### 6.7 Clear Terminal

```bash
clear
```

Clears the terminal screen.

### 6.8 Create a Directory

```bash
mkdir CCNA
```

Creates a directory named `CCNA`.

### 6.9 Create a File

```bash
touch notes.txt
```

Creates an empty file if it does not already exist.

If the file already exists, `touch` updates its timestamps.

### 6.10 Display File Contents

```bash
cat notes.txt
```

Displays the contents of a file.

### 6.11 Copy a File

```bash
cp notes.txt backup.txt
```

Copies the file.

### 6.12 Rename or Move a File

```bash
mv notes.txt lesson.txt
```

Renames the file or moves it to another location.

### 6.13 Remove a File

```bash
rm lesson.txt
```

Removes the specified file.

**Warning:** Linux `rm` does not normally move files to a graphical Trash or Recycle Bin. Use it carefully.

### 6.14 Remove an Empty Directory

```bash
rmdir CCNA
```

Removes an empty directory.

### 6.15 Display Command Help

```bash
man ls
```

Displays the manual page for the `ls` command where manual pages are available.

---

## 7. Windows vs Linux Command Comparison

Windows and Linux use different command names and syntax for many common tasks.

However, some commands are similar.

### Basic Command Comparison

| Task | Windows CMD | PowerShell | Linux |
|---|---|---|---|
| Current Directory | `cd` | `Get-Location` | `pwd` |
| List Files | `dir` | `Get-ChildItem` | `ls` |
| Change Directory | `cd folder` | `Set-Location folder` | `cd folder` |
| Parent Directory | `cd ..` | `cd ..` | `cd ..` |
| Clear Screen | `cls` | `Clear-Host` | `clear` |
| Create Folder | `mkdir folder` | `New-Item -ItemType Directory` | `mkdir folder` |
| Create File | `echo text > file.txt` | `New-Item -ItemType File` | `touch file.txt` |
| Display File | `type file.txt` | `Get-Content file.txt` | `cat file.txt` |
| Copy File | `copy a.txt b.txt` | `Copy-Item a.txt b.txt` | `cp a.txt b.txt` |
| Rename File | `ren a.txt b.txt` | `Rename-Item a.txt b.txt` | `mv a.txt b.txt` |
| Delete File | `del file.txt` | `Remove-Item file.txt` | `rm file.txt` |

**Note:** PowerShell supports aliases such as `dir`, `ls` and `cd`. These aliases do not necessarily behave exactly like their CMD or Linux counterparts.

### Important Differences

#### 1. Command and Path Case Sensitivity

Windows commands and standard Windows file paths are generally case-insensitive by default.

Linux command names and file paths are generally case-sensitive.

Example:

```bash
Documents
documents
```

These can refer to two different directories in Linux.

#### 2. File Path Format

Windows commonly uses backslashes:

```text
C:\Users\Name\Documents
```

Linux uses forward slashes:

```text
/home/Name/Documents
```

#### 3. Administrator Privileges

Windows CMD or PowerShell may need to be opened as Administrator for certain operations.

Linux commonly uses `sudo` to execute commands with elevated privileges.

Example:

```bash
sudo apt update
```

This updates package information on Debian-based Linux distributions.

**Important:** Linux distributions can use different package managers.

| Distribution | Common Package Manager |
|---|---|
| Ubuntu | APT |
| Debian | APT |
| Fedora | DNF |
| Arch Linux | Pacman |

---

## 8. Networking Commands — Introduction

Networking commands are among the most important tools for a Network Engineer.

They help identify IP configuration, test connectivity, investigate DNS resolution, inspect routing information and troubleshoot network problems.

### 8.1 ipconfig — Windows

```cmd
ipconfig
```

Displays basic IP configuration.

For detailed information:

```cmd
ipconfig /all
```

It can display:

- Network adapter name.
- IPv4 and IPv6 addresses.
- Subnet mask.
- Default gateway.
- Physical address (MAC).
- DHCP information.
- DNS server addresses.

### 8.2 ping — Windows and Linux

**Windows:**

```cmd
ping 8.8.8.8
```

**Linux:**

```bash
ping -c 4 8.8.8.8
```

Tests whether a destination responds to ICMP Echo Requests.

The Linux `-c 4` option sends four requests. Windows normally sends four requests by default when using `ping` without additional options.

### 8.3 tracert — Windows

```cmd
tracert google.com
```

Displays the network hops towards a destination.

### 8.4 traceroute — Linux

```bash
traceroute google.com
```

Displays the network path towards a destination.

Some Linux systems may require installing the traceroute utility first.

### 8.5 nslookup — Windows and Linux

```cmd
nslookup google.com
```

Queries DNS to obtain information about a domain name.

The command is also available on many Linux distributions.

### 8.6 netstat — Windows

```cmd
netstat -ano
```

Displays network connections and listening ports, including associated process IDs.

Common options:

- `-a` displays active connections and listening ports.
- `-n` displays addresses and ports numerically.
- `-o` displays the associated process ID.

### 8.7 netstat and ss — Linux

Traditional Linux command:

```bash
netstat -tuln
```

Displays listening TCP and UDP ports numerically.

On many modern Linux distributions, `ss` is preferred:

```bash
ss -tuln
```

It displays listening TCP and UDP sockets.

### 8.8 ip — Linux

**Display Network Interfaces and IP Addresses**

```bash
ip addr
```

Displays network interfaces and their IP addresses.

**Display Routing Table**

```bash
ip route
```

Displays the Linux routing table.

### Networking Command Summary

| Command | Purpose |
|---|---|
| `ipconfig` | Displays Windows IP configuration. |
| `ping` | Tests basic IP connectivity. |
| `tracert` | Displays network path in Windows. |
| `traceroute` | Displays network path in Linux. |
| `nslookup` | Checks DNS name resolution. |
| `netstat -ano` | Displays Windows connections and associated PIDs. |
| `ss -tuln` | Displays Linux listening TCP/UDP sockets. |
| `ip addr` | Displays Linux IP addresses and interfaces. |
| `ip route` | Displays Linux routing information. |

### Important Troubleshooting Notes

- A successful ping does not guarantee that every application or service is working.
- A failed ping does not always mean the destination is offline.
- Firewalls and network policies may block ICMP traffic.
- A DNS lookup can succeed even when the website itself is unavailable.
- A routing problem may prevent communication even when local IP configuration is correct.

Network Engineers use multiple commands and tests to identify the actual problem.

---

## 9. Practical Lab — Windows CMD and PowerShell

In this practical, you will use Windows CMD and PowerShell to explore directories, create files and inspect basic network configuration.

### Practical 01 — Open CMD

1. Press `Windows + R`.
2. Type:

```text
cmd
```

3. Press Enter.

Command Prompt will open.

### Practical 02 — Check Current Directory

```cmd
cd
```

Observe the current working directory.

### Practical 03 — List Files and Folders

```cmd
dir
```

Observe the files and directories.

### Practical 04 — Create a CCNA Folder

```cmd
mkdir CCNA-Practice
```

Creates a new folder.

### Practical 05 — Open the Folder

```cmd
cd CCNA-Practice
```

Moves into the folder.

### Practical 06 — Create a Notes File

```cmd
echo My CCNA Learning Journey > notes.txt
```

Creates a text file.

### Practical 07 — Read the File

```cmd
type notes.txt
```

Displays the text.

### Practical 08 — Create a Backup Copy

```cmd
copy notes.txt backup.txt
```

Creates a copy of the notes file.

### Practical 09 — Verify the Files

```cmd
dir
```

You should see:

```text
notes.txt
backup.txt
```

### Practical 10 — Check IP Configuration

```cmd
ipconfig /all
```

Observe:

- Network adapter name.
- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS servers.
- Physical address (MAC).

### Practical 11 — Test Local TCP/IP Stack

```cmd
ping 127.0.0.1
```

This tests the local TCP/IP stack.

**Important:** It does not test your physical network adapter, Ethernet cable, Wi-Fi connection or Internet access.

### Practical 12 — Test Your Default Gateway

First, find your Default Gateway using:

```cmd
ipconfig
```

Then ping the actual gateway address.

Example:

```cmd
ping 192.168.1.1
```

Replace `192.168.1.1` with your own gateway address.

### Practical 13 — Check DNS Resolution

```cmd
nslookup google.com
```

Observe the DNS server and returned IP address information.

### Practical 14 — Trace the Network Route

```cmd
tracert google.com
```

Observe the network hops.

Some hops may not respond because of filtering or network policies.

### Practical 15 — Explore PowerShell

Open PowerShell and run:

**Check Current Directory**

```powershell
Get-Location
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

**Display Windows Services**

```powershell
Get-Service
```

### Practical Record

| Task | Result |
|---|---|
| Current Directory | |
| CCNA-Practice Folder Created | |
| notes.txt Created | |
| backup.txt Created | |
| IPv4 Address | |
| Subnet Mask | |
| Default Gateway | |
| DNS Server | |
| Local TCP/IP Test | |
| Gateway Ping Result | |
| DNS Lookup Result | |
| Tracert Result | |
| Network Adapters Checked in PowerShell | |

---

## 10. Quick Revision

- CLI stands for Command-Line Interface.
- CLI allows users to interact with a computer using text commands.
- GUI uses windows, icons, buttons and menus.
- CMD is the traditional Windows command interpreter.
- PowerShell is a shell and scripting language.
- Linux Terminal provides access to a shell such as Bash.
- Commands can contain options and arguments.
- `dir` lists files in Windows CMD.
- `Get-ChildItem` lists files in PowerShell.
- `ls` lists files in Linux.
- `ipconfig` displays Windows IP configuration.
- `ip addr` displays Linux IP information.
- `ping` tests basic IP connectivity.
- `nslookup` checks DNS resolution.
- `tracert` and `traceroute` help inspect network paths.
- `netstat` and `ss` help inspect network connections and sockets.
- CLI knowledge is essential for network troubleshooting, system administration and device management.

---

## 11. Lesson Navigation

**Previous Lesson:** [Lesson 05 — Users, Groups and Access Control](05-Users-Groups-and-Access-Control.md)

**Next Lesson:** [Networking Fundamentals — Lesson 01](../1.2-Networking-Fundamentals/01-Network-Adapter-and-IP-Configuration-in-Windows.md)
