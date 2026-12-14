# Lesson 05 — Users, Groups and Access Control

**Section:** Operating-Systems

## 1. What Is a User Account?

A **User Account** is an identity that allows a person, application or service to access a computer or network system.

Every user account has an identity and associated permissions that determine what it can access and which actions it can perform.

A user account helps the operating system identify:

- Who is accessing the system.
- Which files and folders the user can access.
- Which applications the user can use.
- What changes the user can make.
- Which system resources the user can access.

### Main Components of a User Account

| Component | Purpose |
|---|---|
| Username | Identifies the account by name. |
| Password | Helps verify the user's identity. |
| User ID (UID) | Identifies a user in Linux. |
| Security Identifier (SID) | Uniquely identifies a Windows security account. |
| Permissions | Define what actions the account can perform. |
| Home Directory / User Profile | Stores personal files and user-specific settings. |

### Example: Office User Accounts

Imagine an office with three employees:

- Arsalan — Network Administrator
- Ali — HR Employee
- Ahmed — IT Support

Each employee has a separate user account.

The Network Administrator may manage network settings, while the HR employee may access only authorized HR resources.

This separation improves security, accountability and resource management.

---

## 2. Windows User Account Types

Windows supports different account types and permission levels to control access to a computer.

### 2.1 Administrator Account

An Administrator account has administrative privileges to manage the computer.

It can perform tasks such as:

- Installing and removing software.
- Creating and managing user accounts.
- Changing system-wide settings.
- Installing device drivers.
- Managing security configurations.
- Accessing protected system resources when authorized.

**Example:** An IT Administrator managing office computers.

**Important:** Being a member of the Windows Administrators group gives an account administrative privileges. The built-in Administrator account is a separate account and may be disabled by default.

### 2.2 Standard User Account

A Standard User account has limited permissions for everyday computer activities.

It can:

- Run installed applications.
- Create and edit personal files.
- Browse the internet.
- Change certain personal settings.
- Access resources for which it has permission.

It normally cannot make protected system-wide changes without administrator approval.

**Example:** An employee using an office computer for daily work.

### 2.3 Guest Access

Older Windows versions included a built-in Guest account.

Modern Windows versions generally do not provide the same built-in Guest account by default.

Temporary access can instead be provided through other account or resource-sharing arrangements with appropriate restrictions.

### Administrator vs Standard User

| Administrator | Standard User |
|---|---|
| Has administrative privileges. | Has limited permissions. |
| Can manage system-wide settings. | Cannot normally change protected system settings. |
| Can manage other user accounts. | Usually cannot manage other accounts. |
| Can perform many system-level installations. | Requires administrator approval for many installations. |
| Used for system administration. | Used for everyday activities. |

### What Is User Account Control (UAC)?

**User Account Control (UAC)** is a Windows security feature that helps prevent unauthorized changes to the operating system.

When an application attempts to perform an action requiring elevated privileges, UAC may:

- Ask an administrator to approve the action.
- Request administrator credentials.
- Display a confirmation prompt.

UAC helps reduce the risk of unwanted system changes.

---

## 3. Linux Users

Linux is a multi-user operating system. Multiple users can have separate accounts and access the same computer or server with different permissions.

Every Linux user has a unique **User ID (UID)**.

### Main Types of Linux Users

#### 3.1 Root User

The root user is the superuser in Linux.

It has UID `0` and extensive administrative privileges.

It can:

- Install and remove software.
- Manage users and groups.
- Change system configurations.
- Manage file permissions.
- Control system services.
- Access protected system resources.

**Important:** Root privileges should be used carefully because incorrect administrative commands can damage the operating system or affect other users.

#### 3.2 Regular User

A regular user has limited permissions.

It can:

- Access permitted files.
- Run applications.
- Create personal files.
- Execute commands allowed by its permissions.
- Access authorized network resources.

#### 3.3 System User

System users are generally created for operating system components, services and applications.

They allow services to operate under separate identities instead of always using the root account.

This helps isolate services and reduce security risks.

### Linux User and Group Identification

Linux uses numerical identifiers to manage users and groups.

| Identifier | Full Form | Purpose |
|---|---|---|
| UID | User ID | Identifies a user account. |
| GID | Group ID | Identifies a group. |

### Important Linux Account Files

Linux stores local user and group information in different system files.

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores local user account information. |
| `/etc/shadow` | Stores protected password hashes and password-related information. |
| `/etc/group` | Stores local group information. |

**Important Technical Notes:**

- `/etc/passwd` does not normally store actual user passwords.
- Password hashes and related information are maintained in `/etc/shadow`.
- Access to `/etc/shadow` is restricted.
- These files contain local account information; some Linux systems also obtain account information from external identity services.

### Useful Linux Commands

**Check Current User**

```bash
whoami
```

Displays the current username.

**Display User ID and Group Memberships**

```bash
id
```

Displays the current user's UID, primary GID and supplementary groups.

**Display Local User Account Records**

```bash
getent passwd
```

Displays user account information through the system's configured account database.

**Display Group Information**

```bash
getent group
```

Displays group information through the configured group database.

---

## 4. What Are Groups?

A **Group** is a collection of user accounts that share common permissions or access to resources.

Instead of assigning permissions to every user separately, an administrator can assign permissions to a group.

This makes user and permission management easier.

### Example: Office Departments

Imagine a company with three departments:

```text
                 Company Network
                       |
          +------------+------------+
          |            |            |
        ADMIN          HR           IT
          |            |            |
       User 1        User 3       User 5
       User 2        User 4       User 6
```

Each department has its own group.

| Group | Members | Authorized Access |
|---|---|---|
| ADMIN | User 1, User 2 | Administrative resources. |
| HR | User 3, User 4 | HR files and applications. |
| IT | User 5, User 6 | IT resources and support tools. |

If a new employee joins HR, the administrator can add the account to the HR group instead of assigning every permission separately.

### Benefits of Groups

- Easier user management.
- Centralized permission assignment.
- Better access control.
- Less administrative work.
- Consistent resource permissions.
- Easier employee onboarding and offboarding.

### Windows Groups

Windows includes built-in local groups that help manage permissions.

| Group | Purpose |
|---|---|
| Administrators | Members have administrative privileges. |
| Users | Members have standard user permissions. |
| Guests | Provides limited guest-related access where supported. |
| Remote Desktop Users | Members may be allowed to sign in through Remote Desktop, subject to other security settings. |

**Important:** Membership in a group does not automatically guarantee access to every resource. Resource permissions and other security policies also matter.

### Linux Groups

Linux uses groups to manage access to files, directories and other system resources.

A Linux user normally has:

- A primary group.
- Zero or more supplementary groups.

**Primary Group:** The default group associated with the user.

**Supplementary Groups:** Additional groups that provide access to other resources.

Useful commands:

**Display Current User's Groups**

```bash
groups
```

**Display User ID and Group Memberships**

```bash
id
```

**Display a Specific User's Information**

```bash
id username
```

Replace `username` with the actual account name.

---

## 5. What Is Access Control?

**Access Control** is a security mechanism that determines who can access a system, file, folder, application or network resource and which actions they are allowed to perform.

It helps prevent unauthorized access and protects important resources.

### Common Access Permissions

| Permission | Meaning |
|---|---|
| Read | View or read data. |
| Write | Create or modify data. |
| Execute | Run a program or execute a file, subject to the operating system's rules. |
| Delete | Remove a file or resource. |
| Modify | Change an object and its contents, depending on the permission system. |
| Full Control | Provides extensive control, including permission management, depending on the operating system. |

The exact permissions available depend on the operating system and resource type.

For a deeper explanation of Linux and NTFS file permissions, refer to [Lesson 03 — File Systems, Files, Directories and Permissions](03-File-Systems-Files-Directories-and-Permissions.md).

### Example: HR Department Folder

Imagine an office has a folder named `HR Department`.

- HR employees can read and modify authorized HR files.
- IT administrators can manage access when authorized.
- Other employees cannot access the folder unless permission is granted.

This is an example of access control.

### Authentication vs Authorization

Authentication and authorization are two important security concepts.

**Authentication:** Verifies who you are.

Example: Entering your username and password.

**Authorization:** Determines what you are allowed to do.

Example: Whether your account can open, edit or delete a particular file.

### Authentication and Authorization Diagram

```text
          User Login
              |
              v
        Authentication
          Who are you?
              |
              v
         Authorization
         What can you do?
              |
              v
        Resource Access
```

### Principle of Least Privilege

The **Principle of Least Privilege** means giving users only the permissions they need to perform their assigned tasks.

Example:

A normal office employee does not need administrator privileges to use Microsoft Word or browse the internet.

This principle helps:

- Reduce unauthorized system changes.
- Limit the impact of compromised accounts.
- Protect important files and services.
- Improve overall system security.

---

## 6. Windows vs Linux Access Control

Both Windows and Linux use user accounts, groups and permissions to protect system resources.

However, their account identification and permission management systems differ.

### Comparison Table

| Feature | Windows | Linux |
|---|---|---|
| User Identification | SID | UID |
| Group Identification | Group SID | GID |
| Main Permission System | NTFS Permissions and ACLs | Owner, Group, Others and ACLs |
| Main Administrative Identity | Administrator account / Administrators group | Root user |
| Permission Management | Security Properties and administrative tools | `chmod`, `chown` and ACL tools |
| Local User Information | Windows account management | `/etc/passwd` and related files |
| Local Group Information | Windows local or domain groups | `/etc/group` and related services |

### 6.1 Windows Access Control

Windows commonly uses **Access Control Lists (ACLs)** to manage access to files and folders.

An ACL contains entries that specify which users or groups are allowed or denied particular actions.

Windows NTFS permissions include:

- Full Control
- Modify
- Read & Execute
- List Folder Contents
- Read
- Write

Administrators can inspect and manage permissions through:

```text
Folder Properties → Security
```

Windows also supports inherited permissions, allowing folders and files to receive permissions from their parent directories.

### 6.2 Linux Access Control

Linux traditionally uses three permission categories:

1. Owner
2. Group
3. Others

Each category can have the following permissions:

- `r` = Read
- `w` = Write
- `x` = Execute

Example:

```text
-rwxr-xr--
```

Meaning:

| Category | Permissions |
|---|---|
| Owner | Read, Write, Execute |
| Group | Read, Execute |
| Others | Read |

Linux also supports Access Control Lists (ACLs), which allow more detailed permissions for additional users and groups.

### Important Difference

Windows and Linux both provide access control, but their permission models are not identical.

- Windows commonly uses detailed ACL entries for users and groups.
- Linux traditionally uses owner, group and others permissions, with optional ACL support for more detailed access rules.

---

## 7. Important Linux User and Group Commands

Network Engineers should understand basic Linux account-management commands because Linux servers and networking tools commonly use user and group permissions.

### 7.1 Check Current User

```bash
whoami
```

Displays the current logged-in username.

### 7.2 Display User ID and Groups

```bash
id
```

Displays the current user's UID, GID and group memberships.

### 7.3 Display User Account Information

```bash
getent passwd
```

Displays account records through the configured user database.

To inspect a specific user:

```bash
getent passwd username
```

### 7.4 Display Group Information

```bash
getent group
```

Displays group information.

### 7.5 Create a New User

```bash
sudo useradd username
```

Creates a new user account.

The exact default behavior, including home-directory creation, depends on the Linux distribution and configuration.

On many distributions, the following command is also available:

```bash
sudo adduser username
```

It may provide an interactive process for creating the account and setting account details.

### 7.6 Set or Change User Password

```bash
sudo passwd username
```

Sets or changes the password for the specified account.

### 7.7 Create a Group

```bash
sudo groupadd groupname
```

Creates a new group.

### 7.8 Add User to a Supplementary Group

```bash
sudo usermod -aG groupname username
```

Adds the specified user to an additional group.

**Important:** The `-a` option appends the group while preserving existing supplementary group memberships. Without `-a`, using `-G` can replace the user's existing supplementary groups.

### 7.9 Display File Permissions

```bash
ls -l
```

Displays files, directories and their permission information.

### 7.10 Change File Permissions

```bash
chmod 755 filename
```

Changes the permissions of a file.

Meaning of `755`:

| Number | Permission |
|---|---|
| 7 | Read + Write + Execute |
| 5 | Read + Execute |
| 5 | Read + Execute |

Detailed permission calculations and directory permissions are covered in Lesson 03.

### 7.11 Change File Owner

```bash
sudo chown username filename
```

Changes the owner of a file.

### 7.12 Switch User

```bash
su username
```

Attempts to switch to another user account, subject to authentication and system configuration.

### Important Safety Notes

- Use `sudo` only when administrative privileges are required.
- Avoid changing permissions or ownership of system files without understanding the consequences.
- Do not remove important system groups or users.
- Always verify group membership after making changes.

---

## 8. Practical Lab — Windows User Accounts and Groups

In this practical, you will explore Windows user accounts, local groups and folder access permissions.

### Practical 01 — Check Your Windows Account

1. Open Windows Settings.
2. Go to **Accounts**.
3. Select **Your info**.
4. Observe your account information.

### Practical 02 — Open Local Users and Groups

Press:

```text
Windows + R
```

Type:

```text
lusrmgr.msc
```

Press Enter.

Observe:

- Users
- Groups
- Account names
- Group membership

**Note:** Local Users and Groups is available in supported Windows editions, such as Pro and Enterprise. It is not available in standard Windows Home installations by default.

### Practical 03 — Check User Accounts Using CMD

Open Command Prompt.

**Display Local User Accounts**

```cmd
net user
```

**Display Details of a Specific Account**

```cmd
net user username
```

Replace `username` with an actual local account name.

### Practical 04 — Check Local Groups

```cmd
net localgroup
```

Displays local groups.

To inspect a specific group:

```cmd
net localgroup Administrators
```

Displays the members of the local Administrators group.

### Practical 05 — Check Current User and Group Membership

**Display Current User**

```cmd
whoami
```

**Display Current User's Group Memberships**

```cmd
whoami /groups
```

This displays the security groups associated with the current logon session.

### Practical 06 — Explore Folder Permissions

1. Create a test folder on your Desktop.
2. Right-click the folder.
3. Select **Properties**.
4. Open the **Security** tab.
5. Observe the listed users and groups.
6. Select a user or group.
7. Review the allowed permissions.

Do not change important system-folder permissions during this practical.

### Practical 07 — Create a Test User

On a supported Windows edition, open Command Prompt as Administrator.

Create a local test account:

```cmd
net user LabUser * /add
```

Windows will prompt you to enter a password.

Check the account:

```cmd
net user LabUser
```

If you no longer need the test account, remove it:

```cmd
net user LabUser /delete
```

**Safety:** Use a test account only. Do not delete your main account or change administrator-group membership without understanding the consequences.

### Practical Record

| Task | Result |
|---|---|
| Current Username | |
| Account Type | |
| Number of Local Users | |
| Administrators Group Members | |
| Test Folder Created | |
| Folder Permissions Checked | |
| Test User Created | |

---

## 9. Quick Revision

- A user account represents an identity on a computer or network.
- Windows uses Security Identifiers (SIDs) to identify security accounts.
- Linux uses User IDs (UIDs) to identify users.
- Linux uses Group IDs (GIDs) to identify groups.
- Administrator accounts have elevated privileges.
- Standard users have limited permissions.
- The Linux root user has UID `0`.
- A group is a collection of user accounts.
- Groups make permission management easier.
- Access Control determines who can access a resource and what actions they can perform.
- Authentication verifies identity.
- Authorization determines permitted actions.
- Least Privilege means giving users only the access they need.
- Windows commonly uses NTFS permissions and ACLs.
- Linux uses owner, group and others permissions, with optional ACL support.
- `whoami`, `id`, `useradd`, `groupadd`, `usermod`, `chmod` and `chown` are important Linux commands.
- Windows provides tools such as `net user`, `net localgroup` and `whoami` for account inspection.

---

## 10. Lesson Navigation

**Previous Lesson:** [Lesson 04 — Processes and Services](04-Processes-and-Services.md)

**Next Lesson:** [Lesson 06 — Windows and Linux Command-Line Fundamentals](06-Windows-and-Linux-Command-Line-Fundamentals.md)
