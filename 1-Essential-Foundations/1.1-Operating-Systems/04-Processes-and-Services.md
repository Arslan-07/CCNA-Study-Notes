# Lesson 04 — Processes and Services

**Section:** Operating-Systems

## 1. What Is a Process?

A **process** is an instance of a program that is currently executing on a computer.

When a user opens an application, the operating system creates and manages a process to execute its instructions.

A process may use system resources such as:

- CPU processing time
- RAM
- Network resources
- Input/output operations
- Access to files and other system resources

### Examples of Processes

- Google Chrome
- Microsoft Word
- Cisco Packet Tracer
- Windows Explorer
- PowerShell
- Antivirus applications

### What Is a Process ID (PID)?

Every process running in Windows is assigned a **Process ID (PID)**. The PID helps the operating system and administrators identify and manage individual processes.

Example:

| Process Name | PID |
|---|---:|
| chrome.exe | 2450 |
| explorer.exe | 1820 |
| notepad.exe | 3100 |
| powershell.exe | 4200 |

*These PIDs are illustrative examples. Actual values change between systems and sessions.*

---

## 2. How Does a Process Work?

When a user launches an application, the operating system creates a process and manages its execution.

### Process Execution Steps

1. **Program Launch:** The user opens an application.
2. **Process Creation:** The operating system creates a process.
3. **Resource Allocation:** The OS provides the required memory and other resources.
4. **CPU Scheduling:** The OS schedules the process to receive CPU time.
5. **Execution:** The CPU executes the program's instructions.
6. **Process Termination:** The process ends when its execution finishes or it is terminated.

### Process Working Diagram

```text
       User Opens Application
                 |
                 v
          Process Created
                 |
                 v
        Resources Allocated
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

During its lifetime, a process can move through different execution states.

| State | Meaning |
|---|---|
| New | The process is being created. |
| Ready | The process is ready to execute but waiting for CPU time. |
| Running | The process is currently executing on a CPU. |
| Waiting / Blocked | The process is waiting for an event or resource, such as I/O completion. |
| Terminated | The process has finished or has been stopped. |

**Important:** These are the basic process states. Modern operating systems may use additional states, such as suspended, to manage processes more precisely.

### Practical Example: Opening Google Chrome

When you open Google Chrome:

- Windows starts one or more Chrome processes.
- The processes receive memory and other resources.
- The CPU executes Chrome's instructions.
- Chrome communicates over the network when loading websites.
- When Chrome closes, its processes normally terminate, although some background processes may remain.

**Remember:** One application does not always mean one process. Modern applications can use multiple processes for separate tasks, tabs, extensions or other components.

---

## 3. What Is a Service?

A **service** is a software component designed to provide a specific function to the operating system or other applications, usually in the background.

Services generally operate without requiring direct user interaction.

### Examples of Windows Services

| Service | Purpose |
|---|---|
| DHCP Client | Helps obtain and maintain IP configuration from DHCP servers. |
| DNS Client | Maintains DNS-related information and caching. |
| Windows Update | Manages Windows update operations. |
| Print Spooler | Manages printing tasks and print queues. |
| Microsoft Defender Antivirus Service | Provides antivirus and security functions. |
| Remote Procedure Call (RPC) | Supports communication between software components. |

### How Does a Windows Service Work?

1. Windows starts or receives a request to start a service.
2. The Service Control Manager manages the service.
3. The service runs in the background.
4. Applications or operating system components use its functionality.
5. The service stops when an authorized action or system operation stops it.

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
          +------+------+
          |             |
          v             v
     Applications   OS Functions
```

### What Is Service Control Manager (SCM)?

The **Service Control Manager (SCM)** is a Windows component responsible for managing system services.

Its responsibilities include:

- Starting services.
- Stopping services.
- Pausing and continuing supported services.
- Managing service startup configurations.
- Tracking service status.
- Handling service dependencies.

Windows administrators can manage services through the Services management console or PowerShell.

**Remember:** A service is a background software function, while a process is an executing instance of a program. A service runs through a process, and multiple services can sometimes share one process.

---

## 4. Process vs Service

Processes and services are related, but they are not the same thing.

A process describes a running instance of a program. A service describes a background function managed by the operating system.

### Comparison Table

| Process | Service |
|---|---|
| An executing instance of a program. | A background software function managed by the OS. |
| Can be started by a user or the system. | Usually managed by the operating system. |
| May have a visible user interface. | Usually operates without a visible interface. |
| Can be temporary or long-running. | Often designed for background operation. |
| Identified using a PID. | Identified by a service name and managed status. |
| Example: Notepad process. | Example: DHCP Client service. |

### Practical Example

**Notepad Process**

- The user opens Notepad.
- Windows creates a Notepad process.
- The process uses CPU and RAM.
- When Notepad closes, its process normally terminates.

**DHCP Client Service**

- Windows runs the DHCP Client service in the background.
- It helps the computer obtain and maintain network configuration through DHCP.
- It works without requiring the user to open a visible application.

### Can Multiple Services Share One Process?

Yes. Windows can host multiple services inside a shared process, such as a `svchost.exe` process.

Some services also run in their own processes.

This means:

- One process can host multiple services.
- A service can be associated with a process.
- Stopping a shared process may affect multiple services.

**Important:** Never terminate an unfamiliar system process simply because its name is not recognized.

---

## 5. Importance of Network Services and Protocols

Network services and protocols allow computers, servers and network devices to communicate and exchange information.

A Network Engineer should understand their purpose, operation and troubleshooting requirements.

### 5.1 DHCP — Dynamic Host Configuration Protocol

DHCP automatically provides IP configuration to network devices.

It can provide:

- IP address
- Subnet mask
- Default gateway
- DNS server information

**Example:** When a laptop connects to a Wi-Fi network, a DHCP server may automatically assign its IP configuration.

The basic DHCP address allocation process is commonly known as DORA:

1. Discover
2. Offer
3. Request
4. Acknowledge

### 5.2 DNS — Domain Name System

DNS translates domain names into IP addresses so that users and applications can access network resources using names.

Example:

```text
       User Enters
       google.com
            |
            v
       DNS Query
            |
            v
      DNS Resolution
            |
            v
      IP Address Returned
            |
            v
     Website Connection
```

DNS commonly uses port 53 over UDP and TCP.

### 5.3 HTTP and HTTPS

HTTP and HTTPS are application-layer protocols used for communication between web clients and web servers.

- **HTTP:** Transfers web content between clients and servers.
- **HTTPS:** Protects HTTP communication using TLS encryption.

Common ports:

- HTTP: TCP 80
- HTTPS: TCP 443

### 5.4 SSH — Secure Shell

SSH provides secure remote command-line access to servers and network devices.

Network Engineers commonly use SSH to manage:

- Cisco routers and switches
- Linux servers
- Remote network devices

Example:

```bash
ssh admin@192.168.1.10
```

This command attempts to connect to the remote device using SSH, provided that SSH is enabled and the user has valid credentials.

Default port: TCP 22.

### 5.5 FTP — File Transfer Protocol

FTP is a protocol used to transfer files between computers over a network.

Traditional FTP does not encrypt its credentials or transferred data.

Secure alternatives include:

- **SFTP:** File transfer over SSH.
- **FTPS:** FTP protected using TLS.

Common FTP ports:

- TCP 21: Control connection.
- TCP 20: Data connection in traditional active mode.

Passive FTP uses separately negotiated data ports.

### 5.6 NTP — Network Time Protocol

NTP synchronizes time between computers, servers and network devices.

Accurate time is important for:

- Log analysis.
- Network troubleshooting.
- Security monitoring.
- Event correlation.
- Accurate timestamps across devices.

Default port: UDP 123.

### Common Network Services and Protocols Summary

| Service / Protocol | Main Purpose | Common Port |
|---|---|---|
| DHCP | Automatic IP configuration | UDP 67/68 |
| DNS | Domain name resolution | TCP/UDP 53 |
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| SSH | Secure remote access | TCP 22 |
| FTP | File transfer | TCP 20/21 |
| NTP | Time synchronization | UDP 123 |

**Important Technical Notes:**

- DHCP uses UDP 67 for servers and UDP 68 for clients.
- DNS can use both UDP and TCP port 53.
- FTP's data connection depends on the transfer mode.
- These are common default ports. Network administrators can configure different ports.
- A network protocol is not automatically a Windows background service. For example, HTTP and HTTPS are protocols, while a web server application may run as a Windows service.

---

## 6. Practical Lab — Windows Processes and Services

In this practical, you will inspect running processes, Windows services and network connections.

### Practical 01 — Open Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Task Manager will open.
3. Select the **Processes** tab.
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

*These values are illustrative only and will vary between computers.*

### Practical 02 — Check Processes Using CMD

Open Command Prompt.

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

**Find Chrome Processes**

```powershell
Get-Process chrome
```

**Display Process Name, PID and Memory Usage**

```powershell
Get-Process | Select-Object ProcessName, Id, CPU, WorkingSet
```

**Stop a Test Process**

```powershell
Stop-Process -Name notepad
```

Only use this command with a test application after saving your work. Do not stop unknown system processes.

### Practical 04 — Open Windows Services

1. Press `Windows + R`.
2. Type:

```text
services.msc
```

3. Press Enter.
4. The Services management window will open.

Observe the following fields:

- Service Name
- Description
- Status
- Startup Type
- Log On As

### Common Service Status

| Status | Meaning |
|---|---|
| Running | The service is currently active. |
| Stopped | The service is not currently running. |
| Paused | The service is temporarily paused, if supported. |

### Service Startup Types

| Startup Type | Meaning |
|---|---|
| Automatic | Starts automatically during system startup. |
| Automatic (Delayed Start) | Starts automatically after other startup activities. |
| Manual | Can be started when required by a user or system component. |
| Disabled | Cannot normally be started until it is re-enabled. |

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

**Check Print Spooler Service**

```powershell
Get-Service -Name Spooler
```

**Display Only Running Services**

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### Practical 06 — Check Network Connections

Open Command Prompt and run:

```cmd
netstat -ano
```

This command displays:

- Active network connections.
- Listening ports.
- Local and remote addresses.
- Connection states.
- Process IDs associated with connections.

**Identify a Process Using Its PID**

```cmd
tasklist /fi "PID eq 1234"
```

Replace `1234` with the actual PID from your `netstat` output.

This helps identify which process is associated with a particular network connection.

### Practical Safety Notes

- Do not stop unknown Windows services.
- Do not disable DHCP Client or DNS Client without understanding the consequences.
- Some services are essential for Windows and other applications.
- Use administrator privileges only when necessary.
- Record the original service status before making any changes.
- Avoid terminating processes that may be handling important system or network operations.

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

- A process is an executing instance of a program.
- A PID identifies an individual process.
- Processes use CPU, RAM and other system resources.
- A process can move through New, Ready, Running, Waiting and Terminated states.
- A service provides background functionality.
- Windows uses Service Control Manager to manage services.
- Multiple services can sometimes share one process.
- Not every process is a service.
- DHCP provides automatic IP configuration.
- DNS translates domain names into IP addresses.
- HTTP and HTTPS support web communication.
- SSH provides secure remote access.
- FTP supports file transfer.
- NTP synchronizes time across network devices.
- Task Manager displays running processes.
- `Get-Process` displays process information.
- `Get-Service` displays Windows services.
- `netstat -ano` displays network connections and associated PIDs.

---

## 8. Lesson Navigation

**Previous Lesson:** [Lesson 03 — File Systems, Files, Directories and Permissions](03-File-Systems-Files-Directories-and-Permissions.md)

**Next Lesson:** [Lesson 05 — Users, Groups and Access Control](05-Users-Groups-and-Access-Control.md)
