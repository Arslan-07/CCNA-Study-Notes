# 06 - Netstat and SS – Network Connections and Socket Inspection

## 1. Introduction

`netstat` and `ss` are command-line networking utilities used to inspect network connections, listening ports, socket information and network statistics.

They help network administrators understand which services are listening for incoming connections, which devices are communicating with a system and whether unexpected network connections exist.

- **netstat:** Network statistics utility available on Windows and many Unix-like systems.
- **ss:** Modern socket inspection utility commonly used on Linux.

### Main Purposes

- Display active TCP connections.
- Display listening TCP and UDP ports.
- Identify local and remote IP addresses.
- Inspect connection states.
- Display process information associated with network sockets.
- Examine network protocol statistics.
- Troubleshoot application and network connectivity issues.

## 2. Understanding Network Connections and Sockets

Before using these commands, understand two important concepts.

### 2.1 What Is a Network Connection?

A network connection allows two endpoints to exchange data using a network protocol.

For example, when a user opens a website, the computer establishes a connection with a web server.

A TCP connection is identified by information including:

- Source IP address.
- Source port.
- Destination IP address.
- Destination port.
- Transport protocol.

### 2.2 What Is a Socket?

A socket is a software endpoint used by an application to communicate over a network.

A socket is commonly associated with an IP address, a port number and a transport protocol.

For example:

```text
192.168.1.10:51524
```

This represents an IP address and port combination.

A server application may listen on:

```text
192.168.1.10:80
```

The port identifies the service endpoint on the host.

### 2.3 What Is a Port Number?

A port number helps the operating system deliver network traffic to the appropriate application or service.

Examples:

| Port | Common Service |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 123 | NTP |
| 143 | IMAP |
| 443 | HTTPS |
| 3389 | RDP |

These are commonly assigned service ports. Actual application configurations may use different ports.

## 3. Understanding Listening Ports

A listening port is a port on which a service is waiting for incoming network connections or datagrams.

For example, a web server may listen on TCP port 80 or 443.

Example:

```text
TCP    0.0.0.0:80    LISTENING
```

This indicates that a TCP service is listening on port 80 on all IPv4 interfaces, subject to the system's network configuration.

### Important Terms

| Term | Meaning |
|---|---|
| Local Address | Local IP address and port |
| Foreign Address | Remote IP address and port |
| Listening | Waiting for incoming connections |
| Established | TCP connection is established |
| TIME_WAIT | TCP endpoint is waiting before closing the connection completely |
| CLOSE_WAIT | Local endpoint has received a close request from the remote endpoint and is waiting for the local application to close |
| UDP | Connectionless transport protocol |
| TCP | Connection-oriented transport protocol |

**Important:** UDP does not establish a TCP-style connection. A UDP socket may be shown as listening or unconnected, depending on the operating system and utility.

## 4. Netstat in Windows

Windows includes the `netstat` utility, which can be executed through Command Prompt or PowerShell.

### 4.1 Display Active Connections

```cmd
netstat
```

Displays active network connections and their associated endpoints.

### 4.2 Display All Connections and Listening Ports

```cmd
netstat -a
```

Displays active connections and listening ports.

### 4.3 Display Numeric Addresses

```cmd
netstat -n
```

Displays addresses and port numbers numerically instead of resolving names.

### 4.4 Display Process IDs

```cmd
netstat -o
```

Displays the process ID (PID) associated with each connection.

This helps identify which process owns a network connection.

### 4.5 Display Executable Names

```cmd
netstat -b
```

Displays the executable involved in creating each connection, where permissions allow.

This command may require administrator privileges.

### 4.6 Display Listening Ports Only

```cmd
netstat -an
```

Displays network connections and listening ports using numeric addresses.

To inspect TCP listening ports only:

```cmd
netstat -an -p tcp
```

To inspect UDP endpoints:

```cmd
netstat -an -p udp
```

### 4.7 Display Network Statistics

```cmd
netstat -s
```

Displays statistics for network protocols such as TCP, UDP, IPv4 and IPv6.

### 4.8 Display Routing Table

```cmd
netstat -r
```

Displays the system's IP routing table.

The `route print` command is another Windows method for viewing routing information.

### 4.9 Display Connections Continuously

```cmd
netstat -an 5
```

Refreshes the output every five seconds.

Press `Ctrl + C` to stop continuous monitoring.

### 4.10 Useful Windows Netstat Commands

| Command | Purpose |
|---|---|
| `netstat` | Display active connections |
| `netstat -a` | Display connections and listening ports |
| `netstat -n` | Display numeric addresses |
| `netstat -o` | Display process IDs |
| `netstat -b` | Display executable names |
| `netstat -an` | Display all connections numerically |
| `netstat -s` | Display protocol statistics |
| `netstat -r` | Display routing table |
| `netstat -ano` | Display all connections, numeric addresses and PIDs |
| `netstat -an 5` | Refresh output every five seconds |

## 5. Understanding Windows Netstat Output

Example:

```text
Proto  Local Address          Foreign Address        State          PID
TCP    192.168.1.10:51524      142.250.1.1:443         ESTABLISHED    4200
TCP    0.0.0.0:80              0.0.0.0:0              LISTENING      1200
TCP    192.168.1.10:51525      203.0.113.10:443        TIME_WAIT      0
UDP    0.0.0.0:5353            *:*                                   1500
```

The addresses and process IDs are illustrative.

### Output Explanation

| Field | Meaning |
|---|---|
| Proto | Network transport protocol |
| Local Address | Local IP address and port |
| Foreign Address | Remote IP address and port |
| State | TCP connection state |
| PID | Process ID associated with the endpoint |

### Understanding the Output

- `TCP`: The endpoint uses TCP.
- `UDP`: The endpoint uses UDP.
- `0.0.0.0:80`: Listening on port 80 across IPv4 interfaces.
- `ESTABLISHED`: TCP connection is established.
- `TIME_WAIT`: TCP connection is waiting for the required closing interval.
- `0.0.0.0:0`: No specific remote endpoint is displayed for this listening entry.

## 6. Identify a Process Using Its PID

Sometimes an administrator finds an unexpected listening port and needs to identify the associated application.

First, run:

```cmd
netstat -ano
```

Example:

```text
TCP    0.0.0.0:8080    0.0.0.0:0    LISTENING    4200
```

The PID is `4200`.

Now identify the process:

```cmd
tasklist /FI "PID eq 4200"
```

This displays the process associated with PID 4200.

To stop a process, administrators must first verify its identity and operational impact. Never terminate an unknown process simply because it owns a listening port.

## 7. SS in Linux

`ss` stands for Socket Statistics.

It is a modern Linux utility used to inspect network sockets and connection information.

It is generally faster and more feature-rich than the older `netstat` utility.

### 7.1 Display All Connections

```bash
ss -a
```

Displays all socket entries.

### 7.2 Display TCP Connections

```bash
ss -t
```

Displays TCP sockets.

### 7.3 Display UDP Sockets

```bash
ss -u
```

Displays UDP sockets.

### 7.4 Display Listening Sockets

```bash
ss -l
```

Displays listening sockets.

### 7.5 Display Listening TCP Sockets

```bash
ss -lt
```

Displays listening TCP sockets.

### 7.6 Display Listening UDP Sockets

```bash
ss -lu
```

Displays listening UDP sockets.

### 7.7 Display Process Information

```bash
sudo ss -tulnp
```

This is a particularly useful Linux command.

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process information |

### 7.8 Display All TCP Connections Numerically

```bash
ss -tan
```

Displays TCP sockets with numeric addresses and ports.

### 7.9 Display Socket Statistics

```bash
ss -s
```

Displays a summary of socket statistics.

### 7.10 Display Detailed TCP Information

```bash
ss -ti
```

Displays detailed TCP information for relevant sockets.

### 7.11 Display Connections for a Specific Port

```bash
ss -tuln sport = :443
```

Displays listening TCP and UDP sockets matching local source port 443.

To inspect TCP connections involving a remote port 443:

```bash
ss -tn dport = :443
```

### 7.12 Useful Linux SS Commands

| Command | Purpose |
|---|---|
| `ss -a` | Display all sockets |
| `ss -t` | Display TCP sockets |
| `ss -u` | Display UDP sockets |
| `ss -l` | Display listening sockets |
| `ss -lt` | Display listening TCP sockets |
| `ss -lu` | Display listening UDP sockets |
| `ss -tuln` | Display listening TCP and UDP sockets numerically |
| `sudo ss -tulnp` | Include process information |
| `ss -tan` | Display all TCP sockets numerically |
| `ss -s` | Display socket statistics |
| `ss -ti` | Display detailed TCP information |

## 8. Netstat vs SS

| Feature | Netstat | SS |
|---|---|---|
| Full name | Network Statistics | Socket Statistics |
| Main purpose | Inspect network connections and statistics | Inspect network sockets |
| Windows support | Yes | Not normally used on Windows |
| Linux support | Yes, where installed | Yes |
| TCP inspection | Yes | Yes |
| UDP inspection | Yes | Yes |
| Listening ports | Yes | Yes |
| Process information | Platform-dependent options | `-p` |
| Routing table | `-r` | Use `ip route` |
| Modern Linux preference | Older utility | Preferred modern utility |

**Important:** Linux `netstat` is often provided by the `net-tools` package. The `ss` command is commonly provided by `iproute2`.

## 9. TCP Connection States

Netstat and SS can display TCP connection states.

Understanding these states helps diagnose application and network issues.

| State | Explanation |
|---|---|
| LISTEN | Waiting for incoming TCP connections |
| SYN-SENT | Connection request has been sent |
| SYN-RECEIVED | Connection request has been received |
| ESTABLISHED | Connection is active |
| FIN-WAIT-1 | Waiting for connection termination acknowledgement |
| FIN-WAIT-2 | Waiting for the remote endpoint to finish closing |
| CLOSE-WAIT | Remote endpoint has requested closure; local application has not completed closing |
| CLOSING | Both endpoints are closing simultaneously |
| LAST-ACK | Waiting for acknowledgement of the final close request |
| TIME-WAIT | Waiting before the connection is fully released |
| CLOSED | No active connection |

**Note:** The exact state presentation depends on the operating system and utility.

## 10. Practical Network Troubleshooting

### Scenario 1: A Website Is Not Opening on a Local Server

A user reports that an internal website is unavailable.

Check whether the server is listening on the expected port:

**Windows:**

```cmd
netstat -ano | findstr :80
```

**Linux:**

```bash
sudo ss -tulnp | grep :80
```

If no service is listening, investigate the web server application and its configuration.

### Scenario 2: Identify Which Process Is Using a Port

On Windows:

```cmd
netstat -ano | findstr :8080
```

Identify the PID:

```cmd
tasklist /FI "PID eq 4200"
```

On Linux:

```bash
sudo ss -tulnp | grep :8080
```

Check which process owns the socket.

### Scenario 3: Unexpected Listening Port

Run:

**Windows:**

```cmd
netstat -ano
```

**Linux:**

```bash
sudo ss -tulnp
```

Investigate unfamiliar listening ports by identifying:

- Associated process.
- Application owner.
- Service purpose.
- Firewall configuration.
- Whether the service is expected.

An unfamiliar port is not automatically evidence of a security incident.

### Scenario 4: Too Many Connections

Check active TCP connections:

**Windows:**

```cmd
netstat -ano -p tcp
```

**Linux:**

```bash
ss -tan
```

Investigate unusual connection counts, repeated connection attempts, application behaviour and resource usage.

### Scenario 5: Application Cannot Bind to a Port

An application may fail to start because another process is already using the required port.

Check the port:

**Windows:**

```cmd
netstat -ano | findstr :8080
```

**Linux:**

```bash
sudo ss -tulnp | grep :8080
```

Identify the existing process and review the application configuration before making changes.

## 11. Practical Lab – Inspect Network Connections

### Objective

Use Netstat and SS to inspect active connections, listening ports and process information.

### Requirements

- Windows or Linux computer.
- Command Prompt or terminal.
- Internet connectivity.
- A running network application or local service.

### Part A: Windows Lab

**Step 1: Open Command Prompt.**

**Step 2: Display all network connections.**

```cmd
netstat -a
```

**Step 3: Display numeric addresses.**

```cmd
netstat -an
```

**Step 4: Display process IDs.**

```cmd
netstat -ano
```

**Step 5: Identify a process using a PID.**

Replace `4200` with a PID from your own output:

```cmd
tasklist /FI "PID eq 4200"
```

**Step 6: Check a specific port.**

```cmd
netstat -ano | findstr :443
```

**Step 7: View routing information.**

```cmd
netstat -r
```

### Part B: Linux Lab

**Step 1: Open the terminal.**

**Step 2: Display all sockets.**

```bash
ss -a
```

**Step 3: Display TCP sockets.**

```bash
ss -t
```

**Step 4: Display UDP sockets.**

```bash
ss -u
```

**Step 5: Display listening ports.**

```bash
ss -tuln
```

**Step 6: Display listening ports and process information.**

```bash
sudo ss -tulnp
```

**Step 7: Check a specific port.**

```bash
sudo ss -tulnp | grep :443
```

**Step 8: Display socket statistics.**

```bash
ss -s
```

### Lab Documentation

Record your findings:

| Test | Observation |
|---|---|
| Operating System | |
| Number of TCP entries | |
| Number of UDP entries | |
| Listening ports found | |
| Port 80 status | |
| Port 443 status | |
| Process ID identified | |
| Application name | |
| Routing table inspected | |

**Note:** Your results will depend on the applications and services running on your computer.

## 12. Security Considerations

Netstat and SS are also useful during basic security investigations.

Network administrators can use them to identify:

- Unexpected listening services.
- Unusual outbound connections.
- Unknown process-to-port relationships.
- Services listening on all interfaces.
- Unusual connection patterns.

### Basic Security Best Practices

1. Disable unnecessary network services.
2. Restrict access to administrative services.
3. Use host-based and network firewalls.
4. Keep operating systems and applications updated.
5. Investigate unexpected listening ports.
6. Monitor network activity.
7. Avoid terminating unknown processes without investigation.

**Important:** Netstat and SS are inspection utilities. They do not replace a firewall, intrusion detection system or dedicated network monitoring solution.

## 13. Important Limitations

- Netstat and SS show information available to the operating system.
- A listening port does not guarantee that an application is functioning correctly.
- A connection in ESTABLISHED state does not guarantee successful application-level communication.
- UDP does not use TCP connection states.
- Process information may require administrator or root privileges.
- Port numbers alone cannot reliably identify an application's purpose.
- Output can change rapidly as applications establish and close connections.

## 14. Quick Revision

- Netstat and SS inspect network connections and sockets.
- A socket is a software endpoint for network communication.
- A port number identifies an application or service endpoint.
- Listening ports wait for incoming communication.
- ESTABLISHED indicates an active TCP connection.
- `netstat -ano` displays Windows connections with PIDs.
- `tasklist` can identify a Windows process using its PID.
- `ss -tuln` displays listening TCP and UDP sockets numerically.
- `sudo ss -tulnp` includes process information on Linux.
- `ss` is the preferred modern socket inspection utility on Linux.
- `ip route` is preferred for Linux routing-table inspection.

## 15. Knowledge Check

1. What is the primary purpose of Netstat?
2. What is the primary purpose of SS?
3. What is a network socket?
4. What is the difference between a listening port and an established connection?
5. Which Windows command displays network connections with process IDs?
6. Which command identifies a Windows process using its PID?
7. Which Linux command displays listening TCP and UDP sockets?
8. What does the `-p` option do in Linux SS?
9. What does the ESTABLISHED TCP state indicate?
10. What is the difference between TCP and UDP socket inspection?
11. Which Linux command displays the routing table?
12. Why should an administrator investigate unexpected listening ports?

## 16. Previous and Next Lessons

**Previous Lesson:** [05 – ARP (Address Resolution Protocol)](05-ARP-Address-Resolution-Protocol.md)

**Next Lesson:** [07 – Route and Routing Table Management](07-Route-Routing-Table-Management.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Execute → Inspect → Verify → Troubleshoot → Document

