# Lesson 12 — File Systems, Files, Directories & Permissions

## 1. What is a File System?

A **File System** is a method used by an operating system to organize, store, manage, and retrieve data on a storage device.

It helps the operating system understand:

- Where files are stored.
- How files are named.
- How folders are organized.
- How much storage space is available.
- Who can access or modify files.

**Example:** When you save a document on your computer, the file system manages where and how that document is stored on the drive.

### How a File System Works

```text
        User
         |
         v
   Save a File
         |
         v
  Operating System
         |
         v
    File System
         |
         v
   Storage Device
    (HDD / SSD)
```

### Main Functions of a File System

1. **File Management:** Creates, deletes, renames, and organizes files.
2. **Directory Management:** Organizes files into folders.
3. **Storage Management:** Tracks available and used storage space.
4. **File Access:** Helps the OS locate and retrieve files.
5. **Permissions:** Controls who can read, write, or execute files.
6. **Data Organization:** Maintains information about files and their locations.

---

## 2. Common File Systems

Different operating systems use different file systems. Each file system has its own features and limitations.

### 1. NTFS (New Technology File System)

NTFS is the main file system used by modern Windows installations.

**Features:**

- Supports large files and storage volumes.
- Supports file and folder permissions.
- Supports encryption and compression.
- Supports journaling to help recover from certain failures.

**Common Use:** Windows system drives and internal storage.

### 2. FAT32 (File Allocation Table 32)

FAT32 is an older file system that is still supported by many devices.

**Features:**

- Compatible with many operating systems and devices.
- Simple file system structure.
- Maximum individual file size is 4 GB minus 1 byte.
- Does not provide NTFS-style file permissions.

**Common Use:** USB drives and older devices.

### 3. exFAT (Extended File Allocation Table)

exFAT is designed mainly for flash storage and file sharing between different operating systems.

**Features:**

- Supports files larger than 4 GB.
- Works with many modern Windows and macOS systems.
- Commonly used with USB flash drives and SD cards.

**Common Use:** External drives and memory cards.

### 4. ext4 (Fourth Extended File System)

ext4 is a widely used Linux file system.

**Features:**

- Supports large files and storage volumes.
- Supports journaling.
- Provides good performance and reliability.
- Supports Linux permissions.

**Common Use:** Linux operating systems.

### 5. APFS (Apple File System)

APFS is the modern file system developed by Apple.

**Features:**

- Designed for modern Apple devices.
- Supports encryption.
- Supports snapshots.
- Optimized for flash and SSD storage.

**Common Use:** Modern macOS systems and Apple devices.

### File System Comparison

| File System | Commonly Used In | Important Feature |
|---|---|---|
| NTFS | Windows | Permissions and journaling |
| FAT32 | USB and older devices | Wide compatibility |
| exFAT | USB and external storage | Supports files larger than 4 GB |
| ext4 | Linux | Linux permissions and journaling |
| APFS | Apple devices | Encryption and snapshots |

**Important:** Before formatting a drive, check which file system is suitable for your operating system and device. Formatting can erase existing data.

---

## 3. What are Files and Directories?

### What is a File?

A **File** is a named collection of data stored on a computer.

A file can contain text, images, videos, programs, or other information.

**Examples:**

- `notes.txt`
- `photo.jpg`
- `report.docx`
- `network-lab.pkt`
- `setup.exe`

### Common File Extensions

A file extension usually indicates the file type or format.

| Extension | File Type |
|---|---|
| `.txt` | Text file |
| `.docx` | Microsoft Word document |
| `.pdf` | PDF document |
| `.jpg` | Image |
| `.png` | Image |
| `.mp4` | Video |
| `.exe` | Windows executable |
| `.py` | Python source file |
| `.md` | Markdown document |

### What is a Directory?

A **Directory** is a container used to organize files and other directories.

In Windows, directories are commonly called folders.

### Example of File and Directory Structure

```text
CCNA-Study/
|
|---- Computer-Fundamentals/
|     |
|     |---- CPU.md
|     |---- RAM.md
|     |---- ROM.md
|     |
|     |---- Images/
|           |---- cpu-diagram.png
|
|---- Networking/
      |
      |---- OSI-Model.md
      |---- TCP-IP.md
```

In this example:

- `CCNA-Study` is the main directory.
- `Computer-Fundamentals` is a subdirectory.
- `CPU.md` is a file.
- `Images` is another subdirectory.
- `cpu-diagram.png` is a file inside Images.

### File vs Directory

| File | Directory |
|---|---|
| Stores data | Organizes files and directories |
| Has a file name and often an extension | Has a directory name |
| Example: `notes.txt` | Example: `Documents` |
| Contains information | Contains files and subdirectories |

---

## 4. What are File Paths?

A **File Path** is the location of a file or directory in a computer's file system.

It tells the operating system where to find a particular file.

There are two common types of paths.

### 1. Absolute Path

An absolute path gives the complete location of a file or directory, starting from the root of the file system.

**Windows Example:**

```text
C:\Users\Arsalan\Documents\CCNA\notes.txt
```

**Linux Example:**

```text
/home/arsalan/Documents/CCNA/notes.txt
```

### 2. Relative Path

A relative path describes the location of a file in relation to the current working directory.

**Example:**

Suppose your current directory is:

```text
C:\Users\Arsalan\Documents
```

The relative path to `notes.txt` is:

```text
CCNA\notes.txt
```

### Absolute vs Relative Path

| Absolute Path | Relative Path |
|---|---|
| Gives the complete location | Gives location relative to current directory |
| Starts from the root or drive | Starts from the current location |
| More specific | Usually shorter |
| Example: `C:\Users\Arsalan\notes.txt` | Example: `CCNA\notes.txt` |

### Important Path Symbols

| Symbol | Meaning |
|---|---|
| `C:\` | Windows drive root |
| `/` | Linux root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory in common Linux shells |

**Important:** Windows commonly uses backslashes `\` in paths, while Linux uses forward slashes `/`.

---

## 5. Linux Directory Structure

Linux organizes files and directories using a hierarchical structure.

The top-level directory is called the **Root Directory**, represented by `/`.

All other directories and files exist under this root directory.

### Linux Directory Structure Diagram

```text
                 /
                 |
   +-------------+-------------+
   |             |             |
  /home         /etc          /var
   |             |             |
Users       Config Files   Logs and Data
   |
 /arsalan
   |
Documents
```

### Important Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Root directory; top of the file system |
| `/home` | Home directories of regular users |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/var` | Variable data such as logs |
| `/tmp` | Temporary files |
| `/bin` | Essential user command programs |
| `/sbin` | System administration programs |
| `/usr` | Many user applications, libraries, and shared resources |
| `/boot` | Files required for the boot process |
| `/dev` | Device files |
| `/proc` | Virtual information about processes and the kernel |
| `/mnt` | Common temporary mount point |
| `/media` | Common mount point for removable media |

**Note:** Modern Linux distributions may use merged directories, such as `/bin` linking to `/usr/bin`. The exact structure can vary.

### Why Should Network Engineers Understand Linux Directories?

Network engineers may work with Linux servers and network services.

For example:

- `/etc` may contain network service configuration files.
- `/var/log` commonly contains system and service logs.
- `/home` contains users' personal files.
- `/dev` provides access to device interfaces.

Understanding this structure makes Linux administration and troubleshooting easier.

---

## 6. What are Permissions?

**Permissions** are rules that control what users can do with files and directories.

They help protect important information and prevent unauthorized access.

For example:

- One user can read a file.
- Another user can modify a file.
- An administrator can manage system files.

### Linux File Permissions

Linux commonly uses three permission categories:

1. **Owner:** The user who owns the file.
2. **Group:** Users who belong to the file's assigned group.
3. **Others:** All other users.

### Three Basic Permissions

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | View file contents |
| Write | `w` | Modify file contents |
| Execute | `x` | Run a file as a program or script |

For directories, these permissions have slightly different meanings:

- **Read (`r`):** List directory entries.
- **Write (`w`):** Create, delete, or rename entries, subject to other restrictions.
- **Execute (`x`):** Access or search inside the directory.

### Example of Linux Permissions

```text
-rwxr-xr--
```

Breakdown:

```text
-    rwx    r-x    r--
|     |      |      |
|   Owner   Group  Others
|
File Type
```

Meaning:

- `-` = Regular file.
- `rwx` = Owner can read, write, and execute.
- `r-x` = Group can read and execute.
- `r--` = Others can only read.

### Common Linux Permission Commands

**1. View File Permissions**

```bash
ls -l
```

Displays files with their permissions and other details.

**2. Change File Permissions**

```bash
chmod 755 script.sh
```

Changes the permissions of `script.sh`.

**3. Change File Owner**

```bash
sudo chown username file.txt
```

Changes the owner of a file, subject to authorization.

### Understanding Numeric Permissions

Linux uses numbers to represent permissions:

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Examples:

| Number | Permission |
|---|---|
| 7 | Read + Write + Execute |
| 6 | Read + Write |
| 5 | Read + Execute |
| 4 | Read only |
| 0 | No permission |

**Example:**

```bash
chmod 755 script.sh
```

This means:

- Owner = 7 = Read, Write, Execute.
- Group = 5 = Read, Execute.
- Others = 5 = Read, Execute.

### Windows File Permissions

Windows commonly uses **NTFS Permissions** to control access to files and folders.

Common permissions include:

| Permission | Purpose |
|---|---|
| Full Control | Complete access, including changing permissions |
| Modify | Read, write, and delete |
| Read & Execute | View and execute permitted files |
| Read | View file contents |
| Write | Create or modify files |

Windows permissions are commonly managed through file or folder Properties → Security.

**Important:** Linux permissions and Windows NTFS permissions use different permission systems. Do not assume that the same permission rules apply to both.

---

## 7. Practical Lab — Windows File System

In this practical, we will inspect drives, file systems, directories, paths, and permissions in Windows.

### Practical 01 — Check Available Drives

1. Open File Explorer.
2. Select This PC.
3. Observe available drives.

Example:

```text
This PC
|
|---- Local Disk (C:)
|---- Local Disk (D:)
|---- USB Drive (E:)
```

Record:

- Drive names.
- Total capacity.
- Free space.
- Used space.

### Practical 02 — Check File System Type

1. Open File Explorer.
2. Right-click a drive.
3. Select Properties.
4. Find the File System field.

Example:

```text
Drive: C:
File System: NTFS
```

Record the file system type of your available drives.

### Practical 03 — Open Disk Management

Press `Windows + R` and type:

```cmd
diskmgmt.msc
```

Disk Management allows you to inspect:

- Physical disks.
- Partitions.
- Volumes.
- Drive letters.
- File system types.
- Disk status.

**Warning:** Do not delete, format, or modify partitions during this introductory practical.

### Practical 04 — Create Files and Directories Using CMD

Open CMD.

**Create a Directory**

```cmd
mkdir CCNA-Lab
```

**Open the Directory**

```cmd
cd CCNA-Lab
```

**Create a Text File**

```cmd
echo Hello CCNA > notes.txt
```

**Display Files**

```cmd
dir
```

**Display File Contents**

```cmd
type notes.txt
```

**Create a Subdirectory**

```cmd
mkdir Networking
```

**Move to Parent Directory**

```cmd
cd ..
```

**Remove an Empty Directory**

```cmd
rmdir CCNA-Lab\Networking
```

### Practical 05 — Check File System Using PowerShell

Open PowerShell.

**Display Volumes**

```powershell
Get-Volume
```

**Display Physical Disks**

```powershell
Get-Disk
```

**Display Partitions**

```powershell
Get-Partition
```

**Check Current Directory**

```powershell
Get-Location
```

**List Files and Directories**

```powershell
Get-ChildItem
```

### Practical 06 — Check File Permissions in Windows

1. Create a test folder.
2. Right-click the folder.
3. Select Properties.
4. Open the Security tab.
5. Select a user or group.
6. Observe the allowed and denied permissions.

You can also use PowerShell:

```powershell
Get-Acl .\CCNA-Lab
```

This displays the access control information for the selected folder.

**Important:** Only inspect permissions during this practical. Do not change access rules on important system folders.

### Practical Record

| Task | Result |
|---|---|
| Main Windows Drive | |
| File System Type | |
| Available Free Space | |
| Created Directory | |
| Created Text File | |
| PowerShell Volume Check | |
| Permission Inspection | |

---

## 8. Quick Revision

- A file system organizes and manages data on storage devices.
- NTFS is commonly used by Windows.
- FAT32 supports individual files up to 4 GB minus 1 byte.
- exFAT is useful for removable storage and large files.
- ext4 is widely used in Linux.
- APFS is used by modern Apple systems.
- A file stores data, while a directory organizes files.
- An absolute path gives the complete location.
- A relative path depends on the current directory.
- Linux uses `/` as its root directory.
- Linux permissions include Read, Write, and Execute.
- Windows commonly uses NTFS access control permissions.

---

