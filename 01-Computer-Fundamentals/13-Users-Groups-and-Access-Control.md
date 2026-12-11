# Lesson 14 — Users, Groups & Access Control

## 1. What is a User Account?

A **User Account** is an identity that allows a person or application to access a computer or network system.

Every user account has its own identity and permissions.

A user account helps the operating system identify:

- Who is accessing the system.
- Which files the user can access.
- Which applications the user can use.
- What changes the user can make.
- Which system resources the user can access.

### Main Components of a User Account

| Component | Purpose |
|---|---|
| Username | Identifies the user |
| Password | Helps verify the user's identity |
| User ID (UID) | Identifies a user in Linux |
| Security Identifier (SID) | Identifies a Windows security account |
| Permissions | Define what the user can do |
| Home Directory / Profile | Stores user files and settings |

### Example

Imagine an office with three employees:

- Arsalan — Network Administrator
- Ali — HR Employee
- Ahmed — IT Support

Each employee has a separate user account.

The Network Administrator may manage network settings, while the HR employee may only access HR-related files.

This separation improves security and accountability.

---

## 2. Windows User Account Types

Windows provides different account types to control system access.

### 1. Administrator Account

An Administrator account has elevated permissions to manage the computer.

It can:

- Install and remove software.
- Create and manage user accounts.
- Change system settings.
- Install device drivers.
- Manage security settings.
- Access many protected system resources.

**Example:** An IT Administrator managing office computers.

### 2. Standard User Account

A Standard User account has limited permissions.

It can:

- Run installed applications.
- Create and edit personal files.
- Browse the internet.
- Change some personal settings.

It normally cannot make system-wide changes without administrator approval.

**Example:** An employee using an office computer for daily work.

### 3. Guest Access

Older Windows versions included a built-in Guest account. Modern Windows versions generally do not provide the same built-in Guest account by default.

Temporary access can instead be provided through other account or sharing arrangements.

### Administrator vs Standard User

| Administrator | Standard User |
|---|---|
| Has elevated permissions | Has limited permissions |
| Can manage system settings | Cannot normally change protected system settings |
| Can manage user accounts | Usually cannot manage other accounts |
| Can install system-wide software | Requires approval for many installations |
| Used for system administration | Used for daily activities |

### Important: User Account Control (UAC)

**User Account Control (UAC)** is a Windows security feature.

It asks for approval or administrator credentials when an application tries to perform certain actions that require elevated permissions.

UAC helps prevent unauthorized system changes.

---

## 3. Linux Users

Linux is a multi-user operating system. Multiple users can have separate accounts and access the same system with different permissions.

Every Linux user has a unique **User ID (UID)**.

### Main Types of Linux Users

#### 1. Root User

The root user is the superuser in Linux.

It has UID `0` and has extensive administrative privileges.

It can:

- Install software.
- Manage users and groups.
- Change system configuration.
- Manage file permissions.
- Control system services.

#### 2. Regular User

A regular user has limited permissions.

It can:

- Access permitted files.
- Run applications.
- Create personal files.
- Execute commands allowed by its permissions.

#### 3. System User

System users are generally created for operating system services and applications.

They help services run with separate identities instead of using the root account.

### Linux User Information

Linux stores account information in different system files.

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information |
| `/etc/shadow` | Stores protected password information |
| `/etc/group` | Stores group information |

**Important:** `/etc/passwd` does not normally store actual user passwords. Password hashes are stored in `/etc/shadow`, which has restricted access.

### Example Commands

**Check Current User**

```bash
whoami
```

Displays the current username.

**Display User ID and Groups**

```bash
id
```

Displays the current user's UID, primary group and supplementary groups.

---

## 4. What are Groups?

A **Group** is a collection of user accounts that share common permissions.

Instead of assigning permissions to every user separately, an administrator can assign permissions to a group.

This makes user management easier.

### Example: Office Network

Imagine a company with these departments:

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

| Group | Members | Access |
|---|---|---|
| ADMIN | User 1, User 2 | Administrative files |
| HR | User 3, User 4 | HR files |
| IT | User 5, User 6 | IT resources |

If a new employee joins HR, the administrator can add the account to the HR group instead of assigning every permission separately.

### Benefits of Groups

- Easier user management.
- Centralized permission assignment.
- Better security.
- Less administrative work.
- Easier access control.

### Windows Groups

Common built-in Windows groups include:

| Group | Purpose |
|---|---|
| Administrators | Members have administrative privileges |
| Users | Standard users with normal permissions |
| Guests | Limited guest-related access where supported |
| Remote Desktop Users | Members may be allowed to sign in through Remote Desktop, subject to other security settings |

### Linux Groups

Linux uses groups to manage access to files and system resources.

Useful commands:

```bash
groups
```

Displays the groups of the current user.

```bash
getent group
```

Displays group information.

```bash
id username
```

Displays the UID and group memberships of a specific user.

---

## 5. What is Access Control?

**Access Control** is a security method that determines who can access a system, file, application or network resource and what actions they are allowed to perform.

It prevents unauthorized users from accessing protected resources.

### Main Access Permissions

| Permission | Meaning |
|---|---|
| Read | View or read data |
| Write | Modify or create data |
| Execute | Run a file or program |
| Delete | Remove a file or resource |
| Modify | Change an object and its contents, depending on the permission system |

The exact permissions available depend on the operating system and resource type.

### Example

An office has a folder named `HR Department`.

- HR employees can read and modify HR files.
- IT administrators can manage access when authorized.
- Other employees cannot access the folder.

This is an example of access control.

### Authentication vs Authorization

These are two important security concepts.

**Authentication:** Verifies who you are.

Example: Entering your username and password.

**Authorization:** Determines what you are allowed to do.

Example: Whether your account can open, edit or delete a particular file.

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

The **Principle of Least Privilege** means giving users only the permissions they need to perform their work.

Example:

A normal office employee does not need administrator access to use Microsoft Word or browse the internet.

This reduces security risks.

---

## 6. Windows vs Linux Access Control

Both Windows and Linux use accounts, groups and permissions to protect system resources.

However, their permission systems work differently.

| Feature | Windows | Linux |
|---|---|---|
| User Identification | SID | UID |
| Group Identification | Group SID | GID |
| Main Permission System | NTFS Permissions / ACLs | Owner, Group, Others and ACLs |
| Administrator | Administrator account | Root user |
| Permission Management | Security Properties and tools | `chmod`, `chown`, ACL tools |
| User Information | Windows account management | `/etc/passwd` and related files |
| Group Information | Local or domain groups | `/etc/group` and related services |

### Windows Access Control

Windows commonly uses **NTFS Permissions** to control access to files and folders.

Common permissions include:

- Full Control
- Modify
- Read & Execute
- List Folder Contents
- Read
- Write

Administrators can manage permissions through:

Folder Properties → Security.

Windows also supports Access Control Lists (ACLs), which specify permissions for individual users and groups.

### Linux Access Control

Linux traditionally uses three permission categories:

1. Owner
2. Group
3. Others

Each category can have:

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

Linux also supports Access Control Lists (ACLs) for more detailed permissions.

### Important Difference

Windows NTFS permissions and Linux permissions both control access, but their permission models are not identical.

Linux's traditional permission model uses owner, group and others, while Windows commonly uses more detailed ACL entries.

---

## 7. Important Linux Commands

Network Engineers should understand basic Linux user and permission commands because Linux servers and networking tools often use them.

### 1. Check Current User

```bash
whoami
```

Displays the current logged-in username.

### 2. Display User ID and Groups

```bash
id
```

Displays the current user's UID, GID and group memberships.

### 3. Display All Users

```bash
cat /etc/passwd
```

Displays account records from the user account database.

### 4. Display Groups

```bash
cat /etc/group
```

Displays group information.

### 5. Create a New User

```bash
sudo useradd username
```

Creates a user account.

On some Linux distributions, additional options or commands such as `adduser` may be used to create a home directory and set account details.

### 6. Set or Change User Password

```bash
sudo passwd username
```

Sets or changes the password for the specified account.

### 7. Create a Group

```bash
sudo groupadd groupname
```

Creates a new group.

### 8. Add User to a Group

```bash
sudo usermod -aG groupname username
```

Adds a user to an additional group.

**Important:** The `-a` option keeps the user's existing supplementary group memberships. Without it, `usermod -G` can replace those memberships.

### 9. Check File Permissions

```bash
ls -l
```

Displays files and their permissions.

### 10. Change File Permissions

```bash
chmod 755 filename
```

Changes file permissions.

Meaning of `755`:

| Number | Permission |
|---|---|
| 7 | Read + Write + Execute |
| 5 | Read + Execute |
| 5 | Read + Execute |

### 11. Change File Owner

```bash
sudo chown username filename
```

Changes the owner of a file.

### 12. Switch User

```bash
su username
```

Switches to another user account, subject to authentication and system configuration.

### Important Note

Use `sudo` only for commands that require administrative privileges. Avoid changing permissions or ownership of system files unless you understand the effect.

---

## 8. Practical Lab — Windows User Accounts

In this practical, we will explore Windows user accounts, groups and access permissions.

### Practical 01 — Check Your Windows Account

1. Open Settings.
2. Go to Accounts.
3. Select Your info.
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

**Note:** Local Users and Groups is available in supported Windows editions, such as Pro and Enterprise. It is not available in the standard Home edition by default.

### Practical 03 — Check User Accounts Using CMD

Open Command Prompt.

Display user accounts:

```cmd
net user
```

Display details about a specific account:

```cmd
net user username
```

Replace `username` with an actual account name.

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

```cmd
whoami
```

Displays the current account.

```cmd
whoami /groups
```

Displays the security groups associated with the current logon session.

### Practical 06 — Explore Folder Permissions

1. Create a test folder on your Desktop.
2. Right-click the folder.
3. Select Properties.
4. Open the Security tab.
5. Observe the users and groups.
6. Select a user or group.
7. Review the allowed permissions.

Do not change important system folder permissions during this practical.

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

**Safety:** Use a test account only. Do not delete your main account or change administrator membership without understanding the consequences.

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
- Administrator accounts have elevated privileges.
- Standard users have limited permissions.
- Linux root user has UID `0`.
- A group is a collection of user accounts.
- Groups make permission management easier.
- Access Control determines who can access a resource.
- Authentication verifies identity.
- Authorization determines allowed actions.
- Least Privilege means giving users only the access they need.
- Windows commonly uses NTFS permissions and ACLs.
- Linux uses owner, group and others permissions, and also supports ACLs.
- `whoami`, `id`, `chmod`, `chown` and `usermod` are important Linux commands.

---

