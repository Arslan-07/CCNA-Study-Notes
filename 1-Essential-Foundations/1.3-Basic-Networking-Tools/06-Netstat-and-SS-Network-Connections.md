
# 06 - Netstat and SS – Network Connections and Socket Inspection

## 1. Introduction

`netstat` and `ss` are command-line networking utilities used to inspect network connections, listening ports, socket information, and network statistics.

They help network administrators understand which services are accepting incoming connections, which remote systems are communicating with a host, and whether unexpected network activity exists.

- **Netstat:** A network statistics utility available on Windows and many Unix-like systems.
- **SS:** Socket Statistics, a modern socket inspection utility commonly used on Linux.

### Main Purposes

- Display active TCP connections.
- Inspect TCP and UDP sockets.
- Identify local and remote IP addresses and port numbers.
- Examine TCP connection states.
- Identify processes associated with network sockets.
- Display network protocol statistics.
- Troubleshoot application and network connectivity issues.

## 2. Understanding Network Connections and Sockets

Before using these utilities, understand three important concepts.

### 2.1 What Is a Network Connection?

A network connection allows two endpoints to exchange data using a network protocol.

For example, when a user opens an HTTPS website, the computer communicates with a web server using TCP port 443 in a typical HTTPS-over-TCP connection.

A TCP connection is identified by a five-tuple:

1. Source IP address.
2. Source port.
3. Destination IP address.
4. Destination port.
5. Transport protocol.

Example:

```text
Source:      192.168.1.10:51524
Destination: 203.0.113.10:443
Protocol:    TCP
```

### 2.2 What Is a Socket?

A socket is a software endpoint that allows an application to send or receive data through a network protocol.

A socket is associated with transport information such as an IP address, port number, and protocol.

Example:

```text
192.168.1.10:51524
```

This represents an IP address and port combination.

A server application may listen on:

```text
192.168.1.10:80
```

The operating system uses socket information to deliver network data to the appropriate application.

### 2.3 What Is a Port Number?

A port number helps the operating system identify the application or service associated with network traffic.

Common service ports include:

| Port | Common Service | Typical Transport |
|---|---|---|
| 20/21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP/TCP |
| 67/68 | DHCP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 443 | HTTPS | TCP |
| 3389 | RDP | TCP |

These are commonly assigned service ports. Applications can be configured to use different ports.

## 3. Understanding Listening Ports and Connection States

### 3.1 Listening Ports

A listening TCP socket waits for incoming connection requests on a particular local address and port.

For example:

```text
TCP    0.0.0.0:80    0.0.0.0:0    LISTENING
```

This indicates that a TCP service is listening on port 80 across IPv4 interfaces.

The address `0.0.0.0` in this context represents all available IPv4 interfaces.

A listening socket does not necessarily mean that the application is functioning correctly or that remote clients can reach it. Firewall rules, routing, and application configuration may still prevent access.

UDP is connectionless and does not establish TCP-style connections. A UDP socket may appear as an unconnected or listening endpoint, depending on the operating system and utility.

### 3.2 Important Terms

| Term | Meaning |
|---|---|
| Local Address | Local IP address and port |
| Foreign Address | Remote IP address and port |
| LISTEN / LISTENING | Waiting for incoming TCP connections |
| ESTABLISHED | TCP connection is established |
| TIME_WAIT | TCP endpoint is waiting before the connection is fully released |
| CLOSE_WAIT | Remote endpoint has closed its side; the local application has not completed closing |
| TCP | Connection-oriented transport protocol |
| UDP | Connectionless transport protocol |

**Important:** TCP states do not apply to UDP in the same way. UDP utilities may display socket endpoints without TCP connection states.

## 4. Netstat in Windows

Windows includes the `netstat` utility, which can be executed through Command Prompt or PowerShell.

### 4.1 Display Active Connections

```cmd
netstat
```

Displays active network connections.

### 4.2 Display All Connections and Listening Ports

```cmd
netstat -a
```

Displays active connections and listening ports.

### 4.3 Display Numeric Addresses

```cmd
netstat -n
```

Displays IP addresses and port numbers numerically instead of resolving names.

### 4.4 Display Process IDs

```cmd
netstat -o
```

Displays the process ID (PID) associated with each connection or endpoint.

This helps identify which process owns a network connection.

### 4.5 Display Executable Names

```cmd
netstat -b
```

Displays the executable involved in creating each connection, where permissions allow.

This command may require administrator privileges.

### 4.6 Display TCP or UDP Information

```cmd
netstat -an -p tcp
```

Displays TCP connections and listening endpoints using numeric addresses.

To inspect UDP endpoints:

```cmd
netstat -an -p udp
```

### 4.7 Display Network Statistics

```cmd
netstat -s
```

Displays statistics for network protocols such as TCP, UDP, IPv4, and IPv6.

### 4.8 Display Routing Information

```cmd
netstat -r
```

Displays the system's IP routing table.

The Windows `route print` command can also display routing information.

Detailed routing-table concepts and route management are covered in Lesson 07.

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
| `netstat -an` | Display connections and listening entries numerically |
| `netstat -s` | Display protocol statistics |
| `netstat -r` | Display routing table |
| `netstat -ano` | Display connections and listening entries with numeric addresses and PIDs |
| `netstat -an 5` | Refresh output every five seconds |

## 5. Understanding Windows Netstat Output

Example:

```text
Proto  Local Address          Foreign Address        State          PID
TCP    192.168.1.10:51524      203.0.113.10:443       ESTABLISHED    4200
TCP    0.0.0.0:80              0.0.0.0:0              LISTENING      1200
TCP    192.168.1.10:51525      203.0.113.20:443       TIME_WAIT      0
UDP    0.0.0.0:5353            *:*                                   1500
```

The addresses and process IDs are illustrative.

### Output Explanation

| Field | Meaning |
|---|---|
| Proto | Transport protocol |
| Local Address | Local IP address and port |
| Foreign Address | Remote IP address and port |
| State | TCP connection state |
| PID | Process ID associated with the endpoint |

### Understanding the Example

- `TCP`: The endpoint uses TCP.
- `UDP`: The endpoint uses UDP.
- `192.168.1.10:51524`: A local IP address and port.
- `203.0.113.10:443`: A remote IP address and port.
- `0.0.0.0:80`: A service listening on TCP port 80 across IPv4 interfaces.
- `ESTABLISHED`: The TCP connection is established.
- `TIME_WAIT`: The TCP endpoint is waiting before the connection is fully released.
- `0.0.0.0:0`: A wildcard remote endpoint in this listening entry.
- `*:*`: No specific remote address or port is displayed for this UDP entry.

## 6. Identify a Process Using Its PID

An administrator may find an unexpected listening port and need to identify the application using it.

First, run:

```cmd
netstat -ano
```

Example output:

```text
TCP    0.0.0.0:8080    0.0.0.0:0    LISTENING    4200
```

The process ID is `4200`.

Now identify the process:

```cmd
tasklist /FI "PID eq 4200"
```

This displays the process associated with PID 4200.

**Administrative precaution:** Verify a process's identity and operational impact before stopping it. Never terminate an unknown process simply because it owns a listening port.

## 7. SS in Linux

`ss` stands for **Socket Statistics**.

It is a modern Linux utility used to inspect network sockets, connection information, and socket statistics.

It is generally faster and more feature-rich than the older Linux `netstat` utility.

### 7.1 Display All Sockets

```bash
ss -a
```

Displays all socket entries.

### 7.2 Display TCP Sockets

```bash
ss -t
```

Displays TCP sockets.

By default, `ss` normally displays established TCP sockets unless additional options change the selection.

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

This is a particularly useful Linux command for network administration.

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process information |

`sudo` is used because process information may require elevated privileges.

### 7.8 Display TCP Sockets Numerically

```bash
ss -tan
```

Displays TCP sockets using numeric addresses and ports.

### 7.9 Display Socket Statistics

```bash
ss -s
```

Displays a summary of socket statistics.

### 7.10 Display Detailed TCP Information

```bash
ss -ti
```

Displays detailed TCP information for relevant sockets, including additional transport-level information.

### 7.11 Display Sockets for a Specific Port

To inspect listening TCP and UDP sockets using local port 443:

```bash
ss -tuln 'sport = :443'
```

To inspect TCP sockets involving remote destination port 443:

```bash
ss -tn 'dport = :443'
```

**Note:** `sport` refers to the local/source port in the socket filter, while `dport` refers to the destination port.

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
| `ss -tan` | Display TCP sockets numerically |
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

**Important:** On Linux, `netstat` is commonly provided by the `net-tools` package. The `ss` command is commonly provided by `iproute2`.

## 9. TCP Connection States

Netstat and SS can display TCP connection states.

Understanding these states helps administrators diagnose connection establishment and termination problems.

| State | Explanation |
|---|---|
| LISTEN | Waiting for incoming TCP connections |
| SYN-SENT | Connection request has been sent |
| SYN-RECEIVED | Connection request has been received |
| ESTABLISHED | TCP connection is established |
| FIN-WAIT-1 | Waiting for acknowledgement of the local close request |
| FIN-WAIT-2 | Local endpoint has received acknowledgement and is waiting for the remote endpoint to close |
| CLOSE-WAIT | Remote endpoint has requested closure; local application has not completed closing |
| CLOSING | Both endpoints are closing simultaneously |
| LAST-ACK | Waiting for acknowledgement of the final close request |
| TIME-WAIT | Waiting before the connection is fully released |
| CLOSED | No active TCP connection |

**Note:** The exact state presentation depends on the operating system and utility. Windows commonly displays `LISTENING`, while Linux tools commonly display `LISTEN`.

## 10. Practical Network Troubleshooting

### Scenario 1: A Website Is Not Opening on a Local Server

A user reports that an internal website is unavailable.

First, check whether the server is listening on the expected port.

**Windows:**

```cmd
netstat -ano | findstr :80
```

**Linux:**

```bash
sudo ss -tulnp 'sport = :80'
```

If no service is listening, investigate the web server application and its configuration.

If the service is listening, continue checking firewall rules, IP connectivity, routing, and application behaviour.

### Scenario 2: Identify Which Process Is Using a Port

On Windows:

```cmd
netstat -ano | findstr :8080
```

Identify the PID from the output:

```cmd
tasklist /FI "PID eq 4200"
```

On Linux:

```bash
sudo ss -tulnp 'sport = :8080'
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

Check active TCP connections.

**Windows:**

```cmd
netstat -ano -p tcp
```

**Linux:**

```bash
ss -tan
```

Investigate unusual connection counts, repeated connection attempts, application behaviour, and resource usage.

### Scenario 5: Application Cannot Bind to a Port

An application may fail to start because another process is already using the required port.

Check the port:

**Windows:**

```cmd
netstat -ano | findstr :8080
```

**Linux:**

```bash
sudo ss -tulnp 'sport = :8080'
```

Identify the existing process and review the application configuration before making changes.

## 11. Practical Lab – Inspect Network Connections

### Objective

Use Netstat and SS to inspect active connections, listening ports, and process information.

### Requirements

- Windows or Linux computer.
- Command Prompt or terminal.
- A running network application or local service.
- Administrator or root privileges for process information where required.

### Part A: Windows Lab

**Step 1: Open Command Prompt.**

**Step 2: Display network connections and listening ports.**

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

Detailed routing-table inspection will be covered in Lesson 07.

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

**Step 5: Display listening TCP and UDP sockets numerically.**

```bash
ss -tuln
```

**Step 6: Display listening sockets and process information.**

```bash
sudo ss -tulnp
```

**Step 7: Check a specific port.**

```bash
sudo ss -tulnp 'sport = :443'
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
| TCP entries observed | |
| UDP entries observed | |
| Listening ports found | |
| Port 80 status | |
| Port 443 status | |
| Process ID identified | |
| Application name | |
| Routing table inspected | |

**Note:** Your results will depend on the applications and services running on your computer.

## 12. Security Considerations

Netstat and SS are useful during basic network security investigations.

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

**Important:** Netstat and SS are inspection utilities. They do not replace a firewall, intrusion detection system, or dedicated network monitoring solution.

## 13. Important Limitations

- Netstat and SS show information available to the operating system.
- A listening port does not guarantee that an application is functioning correctly.
- An ESTABLISHED TCP connection does not guarantee successful application-level communication.
- UDP does not use TCP connection states.
- Process information may require administrator or root privileges.
- Port numbers alone cannot reliably identify an application's purpose.
- Output can change rapidly as applications establish and close connections.
- These utilities do not provide a complete packet-level view of network traffic.

## 14. Quick Revision

- Netstat and SS inspect network connections and sockets.
- A socket is a software endpoint for network communication.
- A port number helps identify an application or service endpoint.
- Listening TCP sockets wait for incoming connection requests.
- ESTABLISHED indicates that a TCP connection has been established.
- `netstat -ano` displays Windows connections with numeric addresses and PIDs.
- `tasklist` can identify a Windows process using its PID.
- `ss -tuln` displays listening TCP and UDP sockets numerically.
- `sudo ss -tulnp` includes process information on Linux.
- `ss` is the preferred modern socket inspection utility on Linux.
- `ip route` is preferred for Linux routing-table inspection.
- A listening port does not automatically mean that a service is reachable.

## 15. Knowledge Check

1. What is the primary purpose of Netstat?
2. What is the primary purpose of SS?
3. What is a network socket?
4. What is the difference between a listening port and an established TCP connection?
5. Which Windows command displays network connections with process IDs?
6. Which command identifies a Windows process using its PID?
7. Which Linux command displays listening TCP and UDP sockets numerically?
8. What does the `-p` option do in Linux SS?
9. What does the ESTABLISHED TCP state indicate?
10. Why does UDP not use TCP connection states?
11. Which Linux command is preferred for inspecting the routing table?
12. Why should an administrator investigate unexpected listening ports?

## 16. Previous and Next Lessons

**Previous Lesson:** [05 – ARP (Address Resolution Protocol)](05-ARP-Address-Resolution-Protocol.md)

**Next Lesson:** [07 – Route and Routing Table Management](07-Route-Routing-Table-Management.md)

