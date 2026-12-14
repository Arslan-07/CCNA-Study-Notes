# Lesson 02 — Operating Systems: Windows vs Linux

**Section:** Operating-Systems

## 1. What Is Windows?

**Windows** is an operating system developed by Microsoft.

It provides a graphical environment for users to operate computers, run applications, manage files, and connect to networks.

### Main Features of Windows

- User-friendly graphical interface.
- Wide hardware and software compatibility.
- File and folder management.
- User account management.
- Networking support.
- Command-line tools.
- Security and system management features.

### Common Windows Versions

- Windows 10
- Windows 11
- Windows Server

### Windows in Networking

Windows is commonly used for:

- Office computers and workstations.
- Network administration workstations.
- Active Directory environments.
- Windows Server administration.
- Network troubleshooting.
- Enterprise IT infrastructure.

---

## 2. What Is Linux?

**Linux** is an open-source operating system kernel.

Linux-based operating systems combine the Linux kernel with other software, utilities, libraries, and tools to create complete operating systems, commonly called **Linux distributions (distros)**.

### Popular Linux Distributions

**1. Ubuntu**

A beginner-friendly Linux distribution commonly used on desktops and servers.

**2. Debian**

Known for stability and widely used as a base for other distributions.

**3. Fedora**

Provides modern Linux technologies and software.

**4. Kali Linux**

A distribution designed for penetration testing and security-related work.

### Main Features of Linux

- Open-source kernel.
- Multiple distributions.
- Powerful command-line tools.
- Multiuser support.
- Strong networking capabilities.
- Flexible system administration.
- Widely used in servers and cloud environments.
- Support for scripting and automation.

### Linux in Networking

Linux is commonly used for:

- Network servers.
- DNS and DHCP services.
- Web servers.
- Firewalls.
- Network monitoring.
- Network automation.
- Cloud infrastructure.
- Remote server administration.

---

## 3. Windows vs Linux

Windows and Linux are both operating system platforms, but they have different designs, tools, licensing models, and common use cases.

### Comparison Table

| Feature | Windows | Linux |
|---|---|---|
| Developer | Microsoft | Linux kernel developed collaboratively by the open-source community and organizations |
| Source Code | Proprietary | Linux kernel is open-source |
| User Interface | GUI-focused, with CLI tools | GUI and powerful CLI |
| Cost | Licensing depends on edition | Many distributions are free |
| Customization | More limited in general | Highly customizable |
| Command Line | CMD and PowerShell | Bash and other shells |
| Software Installation | EXE, MSI, Microsoft Store and package tools | Distribution package managers and other supported methods |
| Server Usage | Widely used | Widely used |
| Networking | Strong networking tools | Powerful networking tools |
| Common Uses | Desktop, business and servers | Servers, cloud, networking and desktops |

### Important Differences

- Windows is developed and commercially distributed by Microsoft.
- Linux distributions are built around the Linux kernel.
- Windows commonly uses NTFS as its default file system for internal system drives.
- Linux distributions commonly support file systems such as ext4, XFS and Btrfs.
- Windows commonly uses CMD and PowerShell for command-line administration.
- Linux commonly uses Bash and other shells.

**Important:** Windows and Linux both support networking, multitasking, user accounts, file permissions, and system administration.

Linux is not automatically more secure or faster in every situation. Security and performance depend on configuration, workload, maintenance, software, and hardware.

---

## 4. Why Do Network Engineers Use Linux?

Linux is important in networking because it provides powerful tools for managing, monitoring, and troubleshooting networks.

### 1. Network Troubleshooting

Linux provides commands to check connectivity, IP addresses, routes, and DNS.

**Check IP Addresses**

```bash
ip addr
```

Displays network interface addresses.

**Check Routing Table**

```bash
ip route
```

Displays the routing table.

**Test Connectivity**

```bash
ping -c 4 8.8.8.8
```

Sends four ICMP echo requests to the specified IP address.

The destination must be reachable and allow ICMP traffic for successful replies.

### 2. Network Services

Linux can run important network services.

Examples:

- DNS
- DHCP
- Web servers
- File servers
- SSH servers

### 3. Network Automation

Linux provides an environment for automation tools and scripting.

Examples:

- Python
- Ansible
- Netmiko
- NAPALM

These tools can help network engineers automate repetitive configuration, monitoring, and management tasks.

### 4. Server Administration

Many organizations use Linux servers for:

- Hosting applications.
- Running databases.
- Managing network services.
- Monitoring infrastructure.
- Cloud computing.

### 5. Remote Management

Linux commonly uses SSH (Secure Shell) for secure remote command-line access.

Example:

```bash
ssh username@192.168.1.10
```

This connects to a remote system if:

- The remote system is reachable.
- An SSH server is running.
- SSH access is permitted.
- The user has valid authentication credentials.

### Why Should a CCNA Learner Understand Linux?

A CCNA learner should understand Linux because network engineers often work with servers, command-line tools, monitoring systems, and automation environments.

Linux knowledge is useful even when managing Cisco networking equipment because many network-related services and automation tools operate in Linux environments.

---

## 5. Practical — Windows and Linux CLI Introduction

In this practical, we will compare common commands used in Windows and Linux.

### Part A — Windows CLI

Open CMD and run the following commands:

| Task | Windows Command |
|---|---|
| Show IP Address | `ipconfig` |
| Show Detailed IP Information | `ipconfig /all` |
| Test Connectivity | `ping 8.8.8.8` |
| Show Routing Table | `route print` |
| Show ARP Table | `arp -a` |
| Show DNS Information | `nslookup google.com` |
| Show Network Connections | `netstat -ano` |
| Show Computer Name | `hostname` |
| List Files | `dir` |
| Show Current Directory | `cd` |
| Clear Screen | `cls` |

### Part B — Linux CLI

Open a Linux terminal and run:

| Task | Linux Command |
|---|---|
| Show IP Address | `ip addr` |
| Show Routing Table | `ip route` |
| Test Connectivity | `ping -c 4 8.8.8.8` |
| Show ARP/Neighbor Table | `ip neigh` |
| Show DNS Information | `nslookup google.com` |
| Show Network Connections | `ss -tuln` |
| Show Computer Name | `hostname` |
| Show Current Directory | `pwd` |
| List Files | `ls` |
| Clear Terminal | `clear` |

**Note:**

- Some Linux commands may require additional packages.
- For example, `nslookup` may not be installed by default on every distribution.
- `ss -tuln` displays listening TCP and UDP sockets. It is not a complete equivalent of Windows `netstat -ano`.
- On many Linux distributions, `ping` continues sending requests until stopped with `Ctrl + C`. The `-c 4` option limits it to four requests.

### Part C — Compare Windows and Linux Commands

| Task | Windows | Linux |
|---|---|---|
| IP Information | `ipconfig` | `ip addr` |
| Routing Table | `route print` | `ip route` |
| ARP/Neighbor Table | `arp -a` | `ip neigh` |
| Connectivity Test | `ping` | `ping` |
| DNS Lookup | `nslookup` | `nslookup` |
| Computer Name | `hostname` | `hostname` |
| List Files | `dir` | `ls` |
| Current Directory | `cd` | `pwd` |
| Clear Screen | `cls` | `clear` |

**Important:** Commands with similar purposes may display different information and use different options. They are not always exact equivalents.

---

## 6. Practical Lab — Windows and Linux System Inspection

In this practical, we will perform basic operating system and networking checks on Windows and Linux.

### Task 01 — Windows System Information

Open CMD and run:

```cmd
hostname
```

Displays the computer name.

```cmd
winver
```

Displays Windows version information.

```cmd
systeminfo
```

Displays detailed operating system and hardware information.

Record:

- Computer name.
- Windows version.
- System manufacturer.
- Processor information.
- Installed RAM.

### Task 02 — Windows Network Information

Run:

```cmd
ipconfig /all
```

Displays detailed network adapter configuration.

```cmd
route print
```

Displays the IPv4 and IPv6 routing tables.

```cmd
arp -a
```

Displays the IPv4 ARP cache and available neighbor information.

```cmd
ping 127.0.0.1
```

Tests the local TCP/IP stack using the loopback address.

Record:

- Network adapter name.
- IPv4 address.
- Subnet mask.
- Default gateway.
- MAC address.
- Routing information.

**Important:** `127.0.0.1` tests the local TCP/IP stack. It does not test the physical NIC, Ethernet cable, switch, or router.

### Task 03 — Linux Introduction

If Linux is not installed, you can use Ubuntu in a virtual machine or Windows Subsystem for Linux (WSL).

In the Linux terminal, run:

**Check Computer Name**

```bash
hostname
```

**Check Kernel Information**

```bash
uname -a
```

**Check IP Addresses**

```bash
ip addr
```

**Check Routing Table**

```bash
ip route
```

**Test Local TCP/IP Stack**

```bash
ping -c 4 127.0.0.1
```

Record:

- Linux distribution.
- Kernel information.
- Computer name.
- Network interface name.
- IP address.
- Routing information.

To identify the Linux distribution, you can also run:

```bash
cat /etc/os-release
```

### Task 04 — Compare Your Results

| Information | Windows | Linux |
|---|---|---|
| Operating System | | |
| Computer Name | | |
| IP Address | | |
| Network Interface | | |
| Default Gateway | | |
| Routing Table | | |

### Practical Safety Notes

- Run commands on your own computer or in an authorized lab environment.
- Do not change network settings during this introductory practical.
- Some commands require administrator or root privileges.
- If you use WSL, remember that its network interfaces and IP configuration may differ from the Windows host.
- A virtual machine may have a different IP address and routing table from the physical computer.

---

## 7. Quick Revision

- Windows is an operating system developed by Microsoft.
- Linux is an open-source kernel used by many distributions.
- Ubuntu, Debian, Fedora, and Kali Linux are popular Linux distributions.
- Windows is widely used on desktops and in business environments.
- Linux is widely used in servers, cloud platforms, and networking.
- Network engineers use Linux for troubleshooting, servers, and automation.
- CMD and PowerShell are Windows command-line environments.
- Bash is a commonly used Linux shell.
- Windows and Linux both provide important networking commands.
- `ip addr` displays Linux network interface addresses.
- `ip route` displays the Linux routing table.
- `ipconfig` displays Windows IP configuration.
- SSH allows secure remote command-line access to another system.

---

## 8. Learning Outcome

After completing this lesson, you should be able to:

- Explain the basic differences between Windows and Linux.
- Identify common Linux distributions.
- Understand why Linux is important in networking.
- Use basic Windows and Linux command-line tools.
- Inspect IP addresses and routing information.
- Perform basic system and network checks.
- Understand the role of Linux in network administration and automation.
