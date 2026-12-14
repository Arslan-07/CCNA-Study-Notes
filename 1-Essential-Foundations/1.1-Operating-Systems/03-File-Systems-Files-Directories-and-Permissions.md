# Lesson 03 — File Systems, Files, Directories & Permissions

**Section:** Operating-Systems

## 1. What Is a File System?

A **File System** is a method used by an operating system to organize, store, manage, and retrieve data on a storage device.

It helps the operating system understand:

- Where files are stored.
- How files are named.
- How directories are organized.
- How much storage space is available.
- Which users can access or modify files.
- How file information is maintained.

**Example:** When you save a document on your computer, the file system manages how the document is stored and how the operating system locates it later.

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
2. **Directory Management:** Organizes files into directories and subdirectories.
3. **Storage Management:** Tracks allocated and available storage space.
4. **File Access:** Helps the OS locate, read, and write files.
5. **Permissions:** Controls who can read, write, or execute files.
6. **Metadata Management:** Maintains information about files, such as names, sizes, timestamps, and permissions.

---

## 2. Common File Systems

Different operating systems support different file systems. Each file system has its own features, capabilities, and limitations.

### 1. NTFS (New Technology File System)

NTFS is the primary file system used by modern Windows installations.

**Features:**

- Supports large files and storage volumes.
- Supports file and folder permissions.
- Supports file compression and encryption features.
- Supports journaling to help recover from certain system failures.
- Supports advanced storage management features.

**Common Use:** Windows system drives and internal storage.

### 2. FAT32 (File Allocation Table 32)

FAT32 is an older file system that is still supported by many devices and operating systems.

**Features:**

- Compatible with many operating systems and devices.
- Has a relatively simple file system structure.
- Maximum individual file size is 4 GiB minus 1 byte.
- Does not provide NTFS-style file permissions.

**Common Use:** USB drives, memory cards, and older devices.

### 3. exFAT (Extended File Allocation Table)

exFAT is designed mainly for flash storage and sharing files between different operating systems.

**Features:**

- Supports individual files larger than 4 GiB.
- Works with many modern Windows and macOS systems.
- Suitable for removable storage.
- Has broad compatibility with supported devices.

**Common Use:** USB flash drives, SD cards, and external storage.

### 4. ext4 (Fourth Extended File System)

ext4 is a widely used Linux file system.

**Features:**

- Supports large files and storage volumes.
- Supports journaling.
- Provides good performance and reliability.
- Supports Linux ownership and permission features.
- Uses extents to manage file storage efficiently.

**Common Use:** Linux operating systems and servers.

### 5. APFS (Apple File System)

APFS is the modern file system developed by Apple.

**Features:**

- Designed for modern Apple devices.
- Supports encryption.
- Supports snapshots.
- Uses copy-on-write metadata techniques.
- Optimized for flash and SSD storage.

**Common Use:** Modern macOS systems and Apple devices.

### File System Comparison

| File System | Commonly Used In | Important Feature |
|---|---|---|
| NTFS | Windows | Permissions and journaling |
| FAT32 | USB and older devices | Wide compatibility |
| exFAT | USB and external storage | Supports files larger than 4 GiB |
| ext4 | Linux | Linux permissions and journaling |
| APFS | Apple devices | Encryption and snapshots |

**Important:** Before formatting a drive, check which file system is suitable for your operating system and device. Formatting a partition or volume can erase its existing data.

---

## 3. What Are Files and Directories?

### What Is a File?

A **File** is a named collection of data stored on a computer.

A file can contain text, images, videos, programs, configuration settings, or other information.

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

**Note:** A file extension is a useful identifier, but changing the extension does not automatically convert a file into another format.

### What Is a Directory?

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
| Has a name and may have an extension | Has a directory name |
| Example: `notes.txt` | Example: `Documents` |
| Contains information | Contains files and subdirectories |

---

## 4. What Are File Paths?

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

### Windows vs Linux Path Differences

- Windows commonly uses backslashes (`\`) in paths.
- Linux uses forward slashes (`/`) in paths.
- Windows paths commonly begin with a drive letter, such as `C:\`.
- Linux paths begin from the root directory `/`.
- Linux file and directory names are generally case-sensitive.
- Windows file and directory names are generally case-insensitive by default.

**Example:**

On Linux, `Notes.txt` and `notes.txt` can represent two different files.

On standard Windows file systems and configurations, they normally refer to the same file name.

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
  /home          /etc          /var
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
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs and service data |
| `/tmp` | Temporary files |
| `/bin` | Essential user command programs |
| `/sbin` | System administration programs |
| `/usr` | Applications, libraries, and shared resources |
| `/boot` | Files required for the boot process |
| `/dev` | Device files |
| `/proc` | Virtual information about processes and the kernel |
| `/mnt` | Common temporary mount point |
| `/media` | Common mount point for removable media |

**Note:** Modern Linux distributions may use merged directories, where paths such as `/bin` and `/sbin` link to locations under `/usr`. The exact directory structure can vary between distributions.

### Why Should Network Engineers Understand Linux Directories?

Network engineers may work with Linux servers and network services.

For example:

- `/etc` may contain network service configuration files.
- `/var/log` commonly contains system and service logs.
- `/home` contains regular users' personal files.
- `/dev` provides device interfaces.
- `/tmp` stores temporary data.

Understanding this structure makes Linux administration and troubleshooting easier.

---

## 6. What Are File Permissions?

**Permissions** are rules that control what users can do with files and directories.

They help protect important information and prevent unauthorized access.

For example:

- One user can read a file.
- Another user can modify a file.
- An administrator can manage system files.

### Linux File Ownership and Permission Categories

Linux commonly uses three permission categories:

1. **Owner:** The user who owns the file.
2. **Group:** Users who belong to the file's assigned group.
3. **Others:** All other users.

### Three Basic Linux Permissions

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | View file contents |
| Write | `w` | Modify file contents |
| Execute | `x` | Run a file as a program or script |

For directories, these permissions have slightly different meanings:

- **Read (`r`):** List directory entries.
- **Write (`w`):** Create, delete, or rename directory entries, subject to other restrictions.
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

---

## 7. Windows File Permissions

Windows commonly uses **NTFS Permissions** to control access to files and folders.

These permissions are based on access control lists (ACLs), which define which users or groups can perform specific actions.

### Common NTFS Permissions

| Permission | Purpose |
|---|---|
| Full Control | Complete access, including changing permissions |
| Modify | Read, write, and delete |
| Read & Execute | View and execute permitted files |
| Read | View file contents and properties |
| Write | Create or modify files |

### How to View Windows File Permissions

1. Right-click a file or folder.
2. Select **Properties**.
3. Open the **Security** tab.
4. Select a user or group.
5. Observe the allowed and denied permissions.

### NTFS Permission Concepts

**1. Allow Permissions**

Allow permissions grant a user or group specific access.

**2. Deny Permissions**

Deny permissions explicitly block specified access.

**3. Inheritance**

Files and subfolders can inherit permissions from their parent folder.

**4. Access Control List (ACL)**

An ACL contains permission entries that define which users or groups can access an object and what actions they can perform.

**Important:** Windows NTFS permissions and Linux permissions use different permission systems. Do not assume that the same permission rules apply to both.

---

## 8. Practical Lab — Windows File System

In this practical, we will inspect drives, file systems, directories, paths, and permissions in Windows.

### Practical 01 — Check Available Drives

1. Open File Explorer.
2. Select **This PC**.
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
3. Select **Properties**.
4. Find the File System field.

Example:

```text
Drive: C:
File System: NTFS
```

Record the file system type of your available drives.

### Practical 03 — Open Disk Management

Press `Windows + R` and type:

```text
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

**Remove an Empty Subdirectory**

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
3. Select **Properties**.
4. Open the **Security** tab.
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

## 9. Quick Revision

- A file system organizes and manages data on storage devices.
- NTFS is commonly used by Windows.
- FAT32 supports individual files up to 4 GiB minus 1 byte.
- exFAT is useful for removable storage and large files.
- ext4 is widely used in Linux.
- APFS is used by modern Apple systems.
- A file stores data, while a directory organizes files.
- An absolute path gives the complete location.
- A relative path depends on the current directory.
- Linux uses `/` as its root directory.
- Linux permissions include Read, Write, and Execute.
- Linux permission categories include Owner, Group, and Others.
- Windows commonly uses NTFS access control permissions.
- ACLs define which users and groups can access files and folders.

---

## 10. Learning Outcome

After completing this lesson, you should be able to:

- Explain the purpose of a file system.
- Identify common Windows, Linux, and Apple file systems.
- Understand files, directories, and file extensions.
- Differentiate between absolute and relative paths.
- Understand the basic Linux directory structure.
- Explain Linux file ownership and permissions.
- Understand Windows NTFS permissions and ACLs.
- Inspect drives, volumes, files, and permissions using Windows tools.
- Perform basic file and directory management using CMD and PowerShell.

---

**Previous Lesson:** [Lesson 02 — Windows vs Linux](02-Windows-vs-Linux.md)

**Next Lesson:** [Lesson 04 — Processes and Services](04-Processes-and-Services.md)
