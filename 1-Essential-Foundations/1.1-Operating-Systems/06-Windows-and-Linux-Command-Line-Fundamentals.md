
# Lesson 06 — Windows & Linux Command-Line Fundamentals

## 1. What is CLI?

**CLI (Command-Line Interface)** is a way to interact with a computer by typing commands instead of using graphical buttons and menus.

Through CLI, users can perform different tasks such as:

- Managing files and folders.
- Checking system information.
- Managing network settings.
- Testing network connectivity.
- Troubleshooting problems.
- Managing users and services.

### CLI vs GUI

**GUI (Graphical User Interface):** Users interact with a computer through windows, icons, buttons and menus.

**CLI (Command-Line Interface):** Users interact with a computer by typing text commands.

| CLI | GUI |
|---|---|
| Uses text commands | Uses graphical elements |
| Requires command knowledge | Usually easier for beginners |
| Often faster for repetitive tasks | Often easier for visual tasks |
| Supports automation and scripting | Automation may require additional tools |
| Common in servers and network devices | Common in desktop computers |

### Simple Example

Suppose you want to check the files inside a folder.

Using GUI:
1. Open File Explorer.
2. Open the required folder.
3. View the files.

Using CLI:

```cmd
dir
```

The command displays files and folders in the current Windows directory.

### Why is CLI Important for Network Engineers?

Network Engineers use CLI to:

- Configure network devices.
- Check IP addresses.
- Test connectivity.
- Troubleshoot DNS problems.
- Inspect network routes.
- Manage Linux servers.
- Automate repetitive tasks.

Cisco routers and switches also provide a command-line interface for configuration and troubleshooting.

---

## 2. CMD, PowerShell and Linux Terminal

Different operating systems provide different command-line environments.

### 1. Windows Command Prompt (CMD)

**CMD (Command Prompt)** is a command-line interpreter available in Windows.

It allows users to execute Windows commands and basic system operations.

Common uses:

- Display files and folders.
- Check IP configuration.
- Test network connectivity.
- Manage basic files and directories.

Example:

```cmd
ipconfig
```

Displays network adapter IP configuration.

### 2. Windows PowerShell

**PowerShell** is a command-line shell and scripting language developed by Microsoft.

It provides more advanced system administration and automation features than traditional CMD.

PowerShell works with structured objects, which makes it useful for managing Windows systems.

Example:

```powershell
Get-NetAdapter
```

Displays network adapters.

Another example:

```powershell
Get-Service
```

Displays Windows services.

### 3. Linux Terminal

A **Linux Terminal** is an application that provides access to a command-line shell.

Common Linux shells include:

- Bash
- Zsh
- Fish
- Sh

Linux users commonly use Bash to execute commands and manage systems.

Example:

```bash
ip addr
```

Displays network interface information.

### CMD vs PowerShell vs Linux Terminal

| Feature | CMD | PowerShell | Linux Terminal |
|---|---|---|---|
| Platform | Windows | Windows and other platforms | Linux |
| Main Purpose | Basic Windows commands | Administration and automation | Linux administration |
| Command Style | Traditional commands | Cmdlets and commands | Shell commands |
| Example | `ipconfig` | `Get-NetAdapter` | `ip addr` |
| Scripting | Batch files | PowerShell scripts | Shell scripts |

**Important:** A terminal is the application that hosts a shell. Bash and PowerShell are examples of shells. CMD is both a command interpreter and the traditional Windows command-line environment.

---

## 3. Basic Command Syntax

A command is an instruction given to the operating system.

Most commands contain a command name and may include options, parameters or arguments.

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
| `ping` | Command name |
| `-n 4` | Option to send 4 requests in Windows |
| `192.168.1.1` | Destination IP address |

### Important Terms

**Command:** The instruction executed by the system.

**Option / Switch:** Changes how a command behaves.

**Argument:** Information supplied to a command.

**Path:** The location of a file or directory.

### Example — Windows CMD

```cmd
dir /w
```

- `dir` displays files and folders.
- `/w` changes the display format to wide view.

### Example — Linux

```bash
ls -l /home
```

- `ls` lists files and directories.
- `-l` displays detailed information.
- `/home` is the directory being listed.

### Important Command-Line Tips

- Read command syntax before executing it.
- Use `command /?` in CMD to view help for many commands.
- Use `Get-Help CommandName` in PowerShell.
- Use `man command` in Linux where manual pages are installed.
- Be careful with commands that delete files or modify system settings.
- Some commands require administrator or root privileges.

---

## 4. Windows CMD Basic Commands

These commands are useful for everyday Windows system management.

### 1. Display Current Directory

```cmd
cd
```

Displays the current working directory.

### 2. List Files and Folders

```cmd
dir
```

Displays files and folders in the current directory.

### 3. Change Directory

```cmd
cd Documents
```

Moves into the Documents directory if it exists in the current location.

### 4. Move to Parent Directory

```cmd
cd ..
```

Moves one directory level up.

### 5. Clear Command Screen

```cmd
cls
```

Clears the CMD screen.

### 6. Create a Directory

```cmd
mkdir CCNA
```

Creates a folder named CCNA in the current directory.

### 7. Create a Text File

```cmd
echo Hello CCNA > notes.txt
```

Creates a file named `notes.txt` and writes text into it. If the file already exists, its previous contents are overwritten.

### 8. Display File Contents

```cmd
type notes.txt
```

Displays the contents of the text file.

### 9. Copy a File

```cmd
copy notes.txt backup.txt
```

Copies the file to a new file named `backup.txt`.

### 10. Rename a File

```cmd
ren notes.txt lesson.txt
```

Renames the file.

### 11. Delete a File

```cmd
del lesson.txt
```

Deletes the specified file. Use carefully because the file may not be recoverable through the normal Recycle Bin.

### 12. Display Help

```cmd
help
```

Displays a list of available CMD commands.

---

## 5. Linux Basic Commands

Linux commands are widely used for server administration, network management and troubleshooting.

### 1. Display Current Directory

```bash
pwd
```

Displays the current working directory.

### 2. List Files and Directories

```bash
ls
```

Displays files and directories.

### 3. Display Detailed File Information

```bash
ls -l
```

Displays file permissions, ownership, size and modification information.

### 4. Change Directory

```bash
cd Documents
```

Moves into the Documents directory.

### 5. Move to Parent Directory

```bash
cd ..
```

Moves one directory level up.

### 6. Clear Terminal

```bash
clear
```

Clears the terminal screen.

### 7. Create a Directory

```bash
mkdir CCNA
```

Creates a directory named CCNA.

### 8. Create a File

```bash
touch notes.txt
```

Creates an empty file if it does not already exist. If it exists, its timestamps are updated.

### 9. Display File Contents

```bash
cat notes.txt
```

Displays the contents of a file.

### 10. Copy a File

```bash
cp notes.txt backup.txt
```

Copies the file.

### 11. Rename or Move a File

```bash
mv notes.txt lesson.txt
```

Renames the file or moves it to another location.

### 12. Remove a File

```bash
rm lesson.txt
```

Removes the specified file. Use carefully because it does not normally move the file to a Recycle Bin.

### 13. Display Command Help

```bash
man ls
```

Displays the manual page for the `ls` command, where manual pages are available.

---

## 6. Windows vs Linux Commands

Windows and Linux use different command names and syntax for many common tasks.

However, some commands are similar.

### Command Comparison Table

| Task | Windows CMD | Linux |
|---|---|---|
| Current Directory | `cd` | `pwd` |
| List Files | `dir` | `ls` |
| Change Directory | `cd folder` | `cd folder` |
| Parent Directory | `cd ..` | `cd ..` |
| Clear Screen | `cls` | `clear` |
| Create Folder | `mkdir folder` | `mkdir folder` |
| Create File | `echo text > file.txt` | `touch file.txt` |
| Display File | `type file.txt` | `cat file.txt` |
| Copy File | `copy a.txt b.txt` | `cp a.txt b.txt` |
| Rename File | `ren a.txt b.txt` | `mv a.txt b.txt` |
| Delete File | `del file.txt` | `rm file.txt` |

### Important Differences

**1. Command Case Sensitivity**

Windows commands and file paths are generally case-insensitive by default.

Linux command names and file paths are generally case-sensitive.

Example:

```bash
Documents
documents
```

These may refer to two different directories in Linux.

**2. File Paths**

Windows commonly uses backslashes:

```text
C:\Users\Name\Documents
```

Linux uses forward slashes:

```text
/home/Name/Documents
```

**3. Administrator Privileges**

Windows CMD may require opening the terminal as Administrator.

Linux commonly uses `sudo` to execute commands with elevated privileges.

Example:

```bash
sudo apt update
```

This updates package information on Debian-based Linux distributions.

**Important:** Linux distributions may use different package managers. For example, Ubuntu uses APT, while Fedora commonly uses DNF.

---

## 7. Networking Commands — Introduction

Networking commands are among the most important tools for a Network Engineer.

They help identify IP configuration, test connectivity, investigate DNS and inspect network routes.

### 1. ipconfig — Windows

```cmd
ipconfig
```

Displays basic IP configuration.

To display detailed information:

```cmd
ipconfig /all
```

Shows details such as:

- IP address.
- Subnet mask.
- Default gateway.
- MAC address.
- DHCP status.
- DNS servers.

### 2. ping — Windows and Linux

Windows:

```cmd
ping 8.8.8.8
```

Linux:

```bash
ping -c 4 8.8.8.8
```

Tests whether a destination responds to ICMP Echo Requests.

The Linux `-c 4` option sends four requests. Windows normally sends four requests by default when using `ping` without additional options.

### 3. tracert — Windows

```cmd
tracert google.com
```

Shows the network hops taken towards a destination.

### 4. traceroute — Linux

```bash
traceroute google.com
```

Shows the route towards a destination.

Some Linux systems may require installing the traceroute utility.

### 5. nslookup — Windows and Linux

```cmd
nslookup google.com
```

Queries DNS to find information about a domain name.

### 6. netstat — Windows and Linux

Windows:

```cmd
netstat -ano
```

Linux:

```bash
netstat -tuln
```

Displays network connection or listening-port information. On many modern Linux systems, `ss` is preferred.

### 7. ip — Linux

```bash
ip addr
```

Displays IP addresses and network interface information.

```bash
ip route
```

Displays the routing table.

### Networking Command Summary

| Command | Purpose |
|---|---|
| `ipconfig` | Displays Windows IP configuration |
| `ping` | Tests basic IP connectivity |
| `tracert` | Displays network path in Windows |
| `traceroute` | Displays network path in Linux |
| `nslookup` | Checks DNS name resolution |
| `netstat` | Displays network connections and ports |
| `ip addr` | Displays Linux IP addresses |
| `ip route` | Displays Linux routing information |

### Important Troubleshooting Note

A successful ping does not always mean that every application or service is working.

Similarly, a failed ping does not always mean the destination is offline. Firewalls and network policies may block ICMP traffic.

Network Engineers use multiple commands and tests to identify the actual problem.

---

## 8. Practical Lab — Windows CMD

In this practical, we will use Windows Command Prompt to explore directories, create files and run basic networking commands.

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

### Practical 11 — Test Local TCP/IP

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

---

## 9. Quick Revision

- CLI stands for Command-Line Interface.
- CLI allows users to interact with a system using text commands.
- GUI uses windows, icons, buttons and menus.
- CMD is the traditional Windows command interpreter.
- PowerShell is a shell and scripting language.
- Linux Terminal provides access to a shell such as Bash.
- Commands can contain options and arguments.
- `dir` lists files in Windows CMD.
- `ls` lists files in Linux.
- `ipconfig` displays Windows IP configuration.
- `ip addr` displays Linux IP information.
- `ping` tests basic IP connectivity.
- `nslookup` checks DNS resolution.
- `tracert` and `traceroute` help inspect network paths.
- CLI knowledge is essential for network troubleshooting and device management.

---
