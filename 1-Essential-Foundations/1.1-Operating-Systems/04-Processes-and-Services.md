# Lesson 13 — Processes & Services

## 1. What is a Process?

A **Process** is a program that is currently running on a computer.

When you open an application, the operating system creates a process to execute that program.

A process uses system resources such as:

- CPU
- RAM
- Storage
- Network resources

### Examples of Processes

- Google Chrome
- Microsoft Word
- Cisco Packet Tracer
- Windows Explorer
- PowerShell
- Antivirus software

### How to Identify a Process?

Every running process has a unique **Process ID (PID)**.

PID helps the operating system identify and manage individual processes.

Example:

| Process Name | PID |
|---|---:|
| chrome.exe | 2450 |
| explorer.exe | 1820 |
| notepad.exe | 3100 |
| powershell.exe | 4200 |

*These PIDs are examples only; actual values change on each system.*

---

## 2. How Does a Process Work?

When a user opens an application, the operating system creates and manages a process.

### Process Working Steps

1. **Program Launch:** User opens an application.
2. **Process Creation:** OS creates a new process.
3. **Memory Allocation:** OS provides the required memory.
4. **CPU Scheduling:** OS schedules CPU time for the process.
5. **Execution:** CPU executes the program instructions.
6. **Process Termination:** Process ends when the application closes or is terminated.

### Process Working Diagram

```text
       User Opens Application
                 |
                 v
          Process Created
                 |
                 v
          Memory Allocated
                 |
                 v
           CPU Scheduling
                 |
                 v
          Program Executes
                 |
                 v
          Process Terminates
```

### Process States

A process can move through different states during its lifetime.

| State | Meaning |
|---|---|
| New | Process is being created |
| Ready | Waiting for CPU time |
| Running | Currently executing on the CPU |
| Waiting / Blocked | Waiting for an event or resource |
| Terminated | Process has finished or stopped |

**Important:** Modern operating systems may use more detailed process states, but these are the basic concepts.

### Example

When you open Google Chrome:

- Windows creates Chrome processes.
- Memory is allocated.
- CPU executes Chrome instructions.
- Chrome may use the network to load websites.
- When Chrome is closed, its processes normally terminate, although some background processes may remain.

---

## 3. What is a Service?

A **Service** is a program that runs in the background to provide specific functions to the operating system or other applications.

Services usually work without requiring direct user interaction.

### Examples of Windows Services

| Service | Purpose |
|---|---|
| DHCP Client | Helps obtain IP configuration from a DHCP server |
| DNS Client | Maintains DNS-related information and caching |
| Windows Update | Manages Windows updates |
| Print Spooler | Manages printing tasks |
| Windows Defender Antivirus Service | Provides antivirus protection |
| Remote Procedure Call (RPC) | Supports communication between software components |

### How Does a Service Work?

1. Windows starts or receives a request to start a service.
2. The Service Control Manager manages the service.
3. The service runs in the background.
4. Applications or the OS use its functionality.
5. The service stops when it is no longer needed or when an authorized action stops it.

### Service Working Diagram

```text
          Windows OS
               |
               v
     Service Control Manager
               |
               v
        Background Service
               |
       +-------+-------+
       |               |
       v               v
   Applications    OS Functions
```

### What is Service Control Manager?

The **Service Control Manager (SCM)** is a Windows component responsible for managing services.

It can:

- Start services.
- Stop services.
- Pause or continue supported services.
- Manage service startup settings.
- Monitor service status.

---

## 4. Process vs Service

A process and a service are related, but they are not exactly the same.

A service is software that provides a background function. When running, it executes through one or more processes.

### Comparison Table

| Process | Service |
|---|---|
| A running instance of a program | A background function managed by the OS |
| Can be started by a user or system | Usually managed by the operating system |
| May have a visible interface | Usually works without a visible interface |
| Can be temporary or long-running | Often designed to run in the background |
| Example: Notepad | Example: DHCP Client |

### Simple Example

When you open Notepad:

- Windows creates a Notepad process.
- The process uses CPU and RAM.
- When you close Notepad, its process normally ends.

When Windows runs the DHCP Client service:

- The service works in the background.
- It helps the computer obtain IP configuration from a DHCP server.
- It can operate without the user opening a visible application.

**Important:** Not every process is a service. A service also runs through a process, but multiple services can sometimes share one process.

---

## 5. Importance of Services in Networking

Network services are essential because they allow devices to communicate and access network resources.

A Network Engineer should understand how these services work and how to troubleshoot them.

### 1. DHCP (Dynamic Host Configuration Protocol)

DHCP automatically provides IP configuration to network devices.

It can provide:

- IP address
- Subnet mask
- Default gateway
- DNS server information

**Example:** When your laptop connects to Wi-Fi, a DHCP server may assign its IP configuration automatically.

### 2. DNS (Domain Name System)

DNS translates domain names into IP addresses.

**Example:**

```text
google.com
     |
     v
     DNS
     |
     v
142.250.x.x
```

DNS helps users access websites using domain names instead of remembering IP addresses.

### 3. HTTP and HTTPS

HTTP and HTTPS are protocols used for communication between web clients and web servers.

- HTTP provides web communication.
- HTTPS protects web communication using encryption through TLS.

### 4. SSH (Secure Shell)

SSH provides secure remote command-line access to network devices and servers.

Network Engineers commonly use SSH to manage routers, switches, and Linux servers.

Example:

```bash
ssh admin@192.168.1.10
```

This connects to a remote system if SSH is enabled and the user has valid access.

### 5. FTP (File Transfer Protocol)

FTP is used to transfer files between systems.

Traditional FTP does not encrypt credentials or data. Secure alternatives include SFTP and FTPS.

### 6. NTP (Network Time Protocol)

NTP synchronizes time between network devices and servers.

Accurate time is important for:

- Log analysis.
- Network troubleshooting.
- Security monitoring.
- Event correlation.

### Common Network Services Summary

| Service | Main Purpose | Common Port |
|---|---|---:|
| DHCP | Automatic IP configuration | UDP 67/68 |
| DNS | Name resolution | TCP/UDP 53 |
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| SSH | Secure remote access | TCP 22 |
| FTP | File transfer | TCP 20/21 |
| NTP | Time synchronization | UDP 123 |

**Important:** These are common default ports. Actual configurations can use different ports. DHCP ports 67 and 68 are used by servers and clients respectively.

---

## 6. Practical Lab — Windows Processes & Services

In this practical, we will inspect running processes and services in Windows.

### Practical 01 — Open Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Task Manager will open.
3. Select the Processes tab.
4. Observe running applications and background processes.

### What to Observe?

- Process name.
- CPU usage.
- Memory usage.
- Disk usage.
- Network usage.

Example:

| Process | CPU | Memory |
|---|---:|---:|
| Chrome | 5% | 500 MB |
| Windows Explorer | 1% | 100 MB |
| Notepad | 0% | 20 MB |

*These values are illustrative only.*

### Practical 02 — Check Process Details

Open CMD and run:

**Display Running Processes**

```cmd
tasklist
```

**Find a Specific Process**

```cmd
tasklist | findstr chrome
```

**Display Detailed Process Information**

```cmd
tasklist /v
```

### Practical 03 — Check Processes Using PowerShell

Open PowerShell.

**Display Running Processes**

```powershell
Get-Process
```

**Find Chrome Process**

```powershell
Get-Process chrome
```

**Display Process ID and Memory**

```powershell
Get-Process | Select-Object ProcessName, Id, CPU, WorkingSet
```

**Stop a Test Process**

```powershell
Stop-Process -Name notepad
```

Only use the stop command with a test application after saving your work. Do not stop unknown system processes.

### Practical 04 — Open Windows Services

1. Press `Windows + R`.
2. Type:

```text
services.msc
```

3. Press Enter.
4. The Services window will open.

Observe:

- Service Name.
- Description.
- Status.
- Startup Type.
- Log On As.

### Common Service Status

| Status | Meaning |
|---|---|
| Running | Service is currently active |
| Stopped | Service is not currently running |
| Paused | Service is temporarily paused, if supported |

### Startup Types

| Startup Type | Meaning |
|---|---|
| Automatic | Starts automatically during system startup |
| Automatic (Delayed Start) | Starts automatically after other startup activities |
| Manual | Can be started when required |
| Disabled | Cannot normally be started until re-enabled |

### Practical 05 — Check Services Using PowerShell

**Display All Services**

```powershell
Get-Service
```

**Check DHCP Client Service**

```powershell
Get-Service -Name Dhcp
```

**Check DNS Client Service**

```powershell
Get-Service -Name Dnscache
```

**Check a Service by Name**

```powershell
Get-Service -Name Spooler
```

**Display Running Services**

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### Practical 06 — Check Network Connections

Open CMD and run:

```cmd
netstat -ano
```

This displays network connections and listening ports, along with process IDs.

To identify a process by PID, use:

```cmd
tasklist /fi "PID eq 1234"
```

Replace `1234` with the PID shown in your `netstat` output.

### Practical Safety Notes

- Do not stop unknown Windows services.
- Do not disable DHCP or DNS services without understanding their impact.
- Some services are required by Windows and other applications.
- Use administrator privileges only when necessary.
- Record service status before making any changes.

### Practical Record

| Task | Result |
|---|---|
| Number of Running Processes | |
| Chrome Process PID | |
| DHCP Client Status | |
| DNS Client Status | |
| Print Spooler Status | |
| Network Connections Checked | |

---

## 7. Quick Revision

- A process is a running instance of a program.
- A PID identifies a process.
- Processes use CPU, RAM, and other system resources.
- A service provides background functionality.
- Windows uses Service Control Manager to manage services.
- Not every process is a service.
- DHCP provides automatic IP configuration.
- DNS translates domain names into IP addresses.
- SSH provides secure remote access.
- NTP synchronizes time across network devices.
- Task Manager displays running processes.
- `Get-Service` displays Windows services.
- `netstat -ano` displays network connections and associated PIDs.

---

