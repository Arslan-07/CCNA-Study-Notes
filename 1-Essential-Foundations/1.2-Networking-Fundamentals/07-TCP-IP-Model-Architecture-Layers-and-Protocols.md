
# Lesson 22 — TCP/IP Model (Architecture, Layers & Protocols)

## 1. Introduction to TCP/IP Model

TCP/IP stands for **Transmission Control Protocol / Internet Protocol**.

TCP/IP is a communication model and protocol suite used to connect devices and exchange data across networks, including the Internet.

Unlike the OSI Model, which is primarily a conceptual reference model, TCP/IP describes the protocols and architecture used in real-world networking.

### Why is TCP/IP Important?

- It enables communication between different networks.
- It provides end-to-end communication between devices.
- It supports Internet communication.
- It allows different operating systems and devices to communicate.
- It provides addressing, routing and transport mechanisms.

**Important:** TCP/IP is not just TCP and IP. It is a complete suite of protocols, including DNS, DHCP, HTTP, HTTPS, TCP, UDP, IPv4, IPv6 and many others.

---

## 2. TCP/IP Architecture — Four Layers

The commonly taught TCP/IP model contains four layers.

| Layer | Name | Main Function |
|---|---|---|
| 4 | Application | Application services and data exchange |
| 3 | Transport | End-to-end communication between applications |
| 2 | Internet | IP addressing and routing between networks |
| 1 | Network Access | Local-link communication and physical transmission |

### Layer Order

- Top to Bottom: Application → Transport → Internet → Network Access.
- Bottom to Top: Network Access → Internet → Transport → Application.

Each layer provides services to the layer above it and uses services from the layer below it.

---

## 3. Layer 4 — Application Layer

**Purpose:** Provides network communication services to applications.

The TCP/IP Application Layer combines the responsibilities represented by three OSI layers:

- Application
- Presentation
- Session

### Main Responsibilities

- Provides application-level network services.
- Defines communication rules for applications.
- Supports web browsing, email and file transfer.
- Supports name resolution and automatic network configuration.
- Handles application-specific data formats and communication behavior.

### Important Protocols

| Protocol | Purpose | Common Port |
|---|---|---:|
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| DNS | Domain name resolution | UDP/TCP 53 |
| DHCP | Automatic IP configuration | UDP 67/68 |
| FTP | File transfer | TCP 20/21 |
| SSH | Secure remote access | TCP 22 |
| SMTP | Sending email | TCP 25 |
| POP3 | Receiving email | TCP 110 |
| IMAP | Email access and synchronization | TCP 143 |
| SNMP | Network monitoring and management | UDP 161/162 |
| NTP | Time synchronization | UDP 123 |

*Note: These are common ports. Some protocols support other ports or transport options.*

### How Application Protocols Work Together

Consider opening a website:

1. Your browser needs the website's IP address.
2. DNS resolves the domain name.
3. The browser establishes communication with the web server.
4. HTTP or HTTPS handles the web request and response.

**Important:** DNS is an Application Layer protocol even though it helps other applications find network destinations.

---

## 4. Layer 3 — Transport Layer

**Purpose:** Provides communication between applications running on different devices.

The Transport Layer identifies applications through port numbers and supports different delivery methods.

### Main Protocols

#### TCP — Transmission Control Protocol

TCP provides reliable, connection-oriented communication.

Its important mechanisms include:

- Connection establishment using a three-way handshake.
- Sequence numbers.
- Acknowledgements.
- Retransmission of lost data.
- Flow control.
- Ordered data delivery.

#### UDP — User Datagram Protocol

UDP provides connectionless communication with lower protocol overhead.

It does not provide built-in retransmission, ordering or delivery guarantees.

### TCP Three-Way Handshake

TCP establishes a connection through three main steps:

1. **SYN:** Client requests a TCP connection.
2. **SYN-ACK:** Server acknowledges the request and responds.
3. **ACK:** Client acknowledges the server's response.

After these steps, the TCP connection is established.

### Port Numbers and Applications

Port numbers help identify which application or service should receive incoming transport data.

For example:

- TCP destination port 443 commonly identifies HTTPS over TCP.
- UDP destination port 53 commonly identifies DNS queries.

**Professional Note:** A port number alone does not guarantee that a service is available. The service must also be running, listening and reachable through the network and security policies.

---

## 5. Layer 2 — Internet Layer

**Purpose:** Provides logical addressing and routing between different networks.

This layer is responsible for moving IP packets from their source network toward their destination network.

### Main Responsibilities

- Logical IP addressing.
- Packet forwarding between networks.
- Routing.
- Identifying the destination IP address.
- Supporting network error reporting and diagnostics.

### Important Protocols

| Protocol | Function |
|---|---|
| IPv4 | Provides 32-bit logical addressing |
| IPv6 | Provides 128-bit logical addressing |
| ICMP | Reports network errors and supports diagnostics |
| ICMPv6 | IPv6 control and diagnostic functions |
| IPsec | Provides IP-layer security mechanisms |

### Important Technical Concepts

**IP is Connectionless**

IP does not establish a connection before sending packets.

**Best-Effort Delivery**

IP does not guarantee packet delivery, ordering or retransmission.

**Routing**

Routers examine the destination IP address and use their routing tables to select the next hop.

### Real-World Example

Suppose a PC in the office needs to communicate with a server on a remote network.

1. The PC creates an IP packet.
2. The packet contains source and destination IP addresses.
3. The router examines the destination IP.
4. The router forwards the packet toward the next hop.

**Important:** IP handles logical addressing and routing. Reliable delivery, when required, is provided by protocols such as TCP at the Transport Layer.

---

## 6. Layer 1 — Network Access Layer

**Purpose:** Handles communication over the local network link and transmission through the physical medium.

This layer combines responsibilities associated with the OSI Data Link and Physical layers.

### Main Responsibilities

- Local network communication.
- Ethernet framing.
- MAC addressing.
- Media access.
- Physical signal transmission.
- Communication over wired and wireless technologies.

### Common Technologies

| Technology | Purpose |
|---|---|
| Ethernet | Wired LAN communication |
| Wi-Fi | Wireless LAN communication |
| PPP | Point-to-point communication |
| Fiber Ethernet | High-speed wired communication |

### Important Components

- Network Interface Card (NIC).
- Ethernet switch.
- Wireless Access Point.
- Ethernet cable.
- Fiber-optic cable.

### Real-World Example

When a PC sends a packet to its default gateway:

1. It prepares an Ethernet frame.
2. The frame contains the destination MAC address of the gateway.
3. The switch forwards the frame using MAC address information.
4. The physical medium carries the transmitted signals.

**Important:** The Network Access Layer is concerned with local-link delivery. IP routing determines where the packet must travel beyond the local network.

---

## 7. OSI Model vs TCP/IP Model

Both models help explain network communication, but their structures are different.

### Layer Mapping

| OSI Model | TCP/IP Model |
|---|---|
| Layer 7 — Application | Application |
| Layer 6 — Presentation | Application |
| Layer 5 — Session | Application |
| Layer 4 — Transport | Transport |
| Layer 3 — Network | Internet |
| Layer 2 — Data Link | Network Access |
| Layer 1 — Physical | Network Access |

### Main Differences

| OSI Model | TCP/IP Model |
|---|---|
| Seven layers | Four layers in the commonly taught model |
| Reference model | Practical protocol architecture and suite |
| Separates Session and Presentation | Includes their functions in Application |
| Separates Data Link and Physical | Combines them into Network Access |
| Useful for learning and troubleshooting | Used as the foundation of Internet networking |

**Important:** Some textbooks describe TCP/IP using five layers by separating Data Link and Physical. In this lesson, we are using the commonly taught four-layer model.

---

## 8. How TCP/IP Protocols Work Together

Consider a user opening a secure website.

### Communication Process

1. The user enters a domain name in the browser.
2. DNS resolves the domain name into an IP address.
3. The browser initiates communication with the server.
4. TCP establishes a connection when the application uses HTTPS over TCP.
5. HTTP handles the web request and response, protected by TLS.
6. IP provides logical addressing and routing.
7. Ethernet or Wi-Fi carries the data across the local link.

### Example Protocol Stack

| TCP/IP Layer | Protocol / Technology |
|---|---|
| Application | DNS, HTTP, TLS |
| Transport | TCP |
| Internet | IPv4 or IPv6 |
| Network Access | Ethernet or Wi-Fi |

**Important:** This example describes traditional HTTPS over TCP. HTTP/3 uses QUIC over UDP instead.

---

## 9. TCP/IP Troubleshooting for Network Engineers

A Network Engineer should understand which TCP/IP layer may be involved when communication fails.

| Problem | TCP/IP Layer | Example Check |
|---|---|---|
| Cable disconnected | Network Access | Check link status |
| Incorrect VLAN | Network Access | Check switch VLAN |
| Incorrect IP or routing | Internet | Check IP and route |
| TCP port unreachable | Transport | Test TCP connectivity |
| DNS resolution failure | Application | Check DNS configuration |
| Web service unavailable | Application | Check application/server |

### Example: Website Not Opening

A user reports that a website is not opening.

A structured investigation could include:

#### Step 1 — Check Local Connectivity

```cmd
ipconfig /all
```

Review:

- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS server.

#### Step 2 — Check Local Gateway

```cmd
ping <default-gateway-ip>
```

#### Step 3 — Check Internet IP Connectivity

```cmd
ping 8.8.8.8
```

A failed ping does not necessarily mean the Internet is unavailable; ICMP may be blocked.

#### Step 4 — Check DNS Resolution

```cmd
nslookup google.com
```

#### Step 5 — Check TCP Connectivity

Open PowerShell:

```powershell
Test-NetConnection google.com -Port 443
```

Review the `TcpTestSucceeded` result.

#### Step 6 — Check the Application

Try opening the website in a browser and investigate browser, TLS or server-related errors if network connectivity is working.

---

## 10. Practical — Investigating TCP/IP on Windows

This practical introduces new protocol investigation skills rather than repeating the basic PC-to-PC Packet Tracer ping lab from Lesson 21.

### Task 1 — Identify Network Configuration

Open Command Prompt:

```cmd
ipconfig /all
```

Record:

- Network adapter name.
- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS servers.
- Physical address (MAC).

### Task 2 — Check the Routing Table

```cmd
route print
```

Observe:

- Network destinations.
- Netmasks.
- Gateways.
- Interface addresses.
- Routes and metrics.

### Task 3 — Investigate DNS

```cmd
nslookup google.com
```

Observe:

- DNS server used.
- Resolved IP address.
- DNS response.

### Task 4 — Inspect Active Connections

```cmd
netstat -ano
```

Observe:

- Protocol.
- Local address.
- Foreign address.
- Connection state.
- Process ID (PID).

### Task 5 — Check a TCP Port

Open PowerShell:

```powershell
Test-NetConnection google.com -Port 443
```

Observe:

- RemoteAddress.
- RemotePort.
- TcpTestSucceeded.

### Documentation

Record your results in an Excel or Word table.

| Test | Command | Result |
|---|---|---|
| IP configuration | `ipconfig /all` | |
| Routing table | `route print` | |
| DNS resolution | `nslookup google.com` | |
| Active connections | `netstat -ano` | |
| TCP port test | `Test-NetConnection` | |

**Professional Practice:** Do not publish your private IP configuration, public IP address, MAC address or internal network details publicly without a valid reason.

---

## 11. Quick Revision

- TCP/IP stands for Transmission Control Protocol / Internet Protocol.
- TCP/IP is a protocol suite and practical networking architecture.
- The commonly taught TCP/IP model has four layers.
- Application Layer supports application-level communication.
- Transport Layer provides end-to-end application communication.
- Internet Layer handles IP addressing and routing.
- Network Access Layer handles local-link communication and physical transmission.
- TCP provides reliable transport mechanisms.
- UDP provides connectionless transport.
- IP provides best-effort packet delivery.
- DNS resolves domain names.
- Routers forward IP packets between networks.

---

## 12. Knowledge Check

Answer these questions to test your understanding.

1. What does TCP/IP stand for?
2. How many layers are in the commonly taught TCP/IP model?
3. Which TCP/IP layer contains DNS and HTTP?
4. Which layer is responsible for end-to-end transport?
5. What is the main responsibility of the Internet Layer?
6. Which TCP/IP layer handles Ethernet and Wi-Fi?
7. What is the purpose of the TCP three-way handshake?
8. Why does IP use best-effort delivery?
9. Which command can display the Windows routing table?
10. Which command can test whether TCP port 443 is reachable?

---
