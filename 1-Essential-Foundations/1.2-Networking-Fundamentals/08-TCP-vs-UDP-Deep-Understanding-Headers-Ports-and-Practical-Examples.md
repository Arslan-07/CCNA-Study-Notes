
# Lesson 07 — TCP/IP Model (Architecture, Layers & Protocols)

**Section:** Networking-Fundamentals

## 1. Introduction to the TCP/IP Model

TCP/IP stands for **Transmission Control Protocol / Internet Protocol**.

The TCP/IP model describes the architecture and communication protocols used to connect devices across interconnected networks, including the Internet.

It provides a practical framework for understanding how applications exchange data, how transport protocols deliver application data, how IP addresses identify network destinations, and how data travels across local network technologies.

Unlike the OSI Model, which is primarily a conceptual reference model, TCP/IP is closely associated with the protocols and architecture used in real-world networking.

### Why Is TCP/IP Important?

- Enables communication between different networks.
- Supports end-to-end communication between applications.
- Provides logical addressing and routing.
- Supports communication across different operating systems and devices.
- Defines how application protocols use transport and network services.
- Forms the foundation of Internet communication.

**Important:** TCP/IP is not just TCP and IP. It is a complete protocol suite that includes DNS, DHCP, HTTP, HTTPS, TCP, UDP, IPv4, IPv6, ICMP and many other protocols.

### TCP/IP Model and Protocol Suite

The terms *TCP/IP model* and *TCP/IP protocol suite* are related but not identical:

- **TCP/IP Model:** Organizes network communication into functional layers.
- **TCP/IP Protocol Suite:** Contains the actual protocols that operate within those layers.

Understanding this distinction helps Network Engineers connect theoretical architecture with real network operations.

---

## 2. TCP/IP Architecture — Four Layers

The commonly taught TCP/IP model contains four layers.

| Layer | Name | Main Function |
|---|---|---|
| 4 | Application | Provides application-level network services |
| 3 | Transport | Supports communication between applications |
| 2 | Internet | Provides IP addressing and routing |
| 1 | Network Access | Handles local-link communication and physical transmission |

### Layer Order

**Top to Bottom:**

Application → Transport → Internet → Network Access

**Bottom to Top:**

Network Access → Internet → Transport → Application

Each layer performs specific responsibilities and provides services to the layer above it.

### TCP/IP Layer Diagram

```text
+--------------------------------------+
|          APPLICATION LAYER           |
|       HTTP, DNS, DHCP, SSH            |
+--------------------------------------+
|           TRANSPORT LAYER             |
|              TCP, UDP                 |
+--------------------------------------+
|            INTERNET LAYER             |
|          IPv4, IPv6, ICMP             |
+--------------------------------------+
|         NETWORK ACCESS LAYER          |
|       Ethernet, Wi-Fi, PPP            |
+--------------------------------------+
```

**Network Engineer Perspective:** A layered model makes troubleshooting easier because it helps identify which networking function may be responsible for a communication failure.

---

## 3. Layer 4 — Application Layer

**Purpose:** Provides network communication services and protocols used by applications.

The TCP/IP Application Layer combines responsibilities traditionally represented by three OSI layers:

- Application Layer
- Presentation Layer
- Session Layer

These OSI functions are not necessarily implemented as three separate layers in modern network software. Their responsibilities may be distributed across application protocols, libraries and operating-system services.

### Main Responsibilities

- Provides application-level network services.
- Defines communication rules for applications.
- Supports web browsing, email and file transfer.
- Supports domain name resolution.
- Supports automatic network configuration.
- Defines application data formats and communication behavior.

### Important Application Protocols

| Protocol | Purpose | Common Port |
|---|---|---|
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

*Note: These are common port assignments. Some protocols support additional ports or transport options.*

### How Application Protocols Work Together

Consider a user opening a website:

1. The user enters a domain name in the browser.
2. DNS helps resolve the domain name into an IP address.
3. The browser initiates communication with the destination server.
4. The application uses an appropriate web protocol to exchange requests and responses.

**Important:** DNS is an Application Layer protocol even though it helps other applications locate network destinations.

### Application Layer Example

Suppose a user opens:

```text
https://www.example.com
```

The browser uses application-level protocols and services to:

- Identify the requested website.
- Resolve its domain name.
- Establish the required communication.
- Exchange web requests and responses.

The lower TCP/IP layers provide the transport, addressing and local-link services required to move that data.

---

## 4. Layer 3 — Transport Layer

**Purpose:** Provides communication between applications running on different devices.

The Transport Layer supports end-to-end application communication and uses port numbers to identify the appropriate application or service.

### Main Responsibilities

- Identifies applications through port numbers.
- Supports communication between application processes.
- Provides different transport services.
- Supports segmentation of application data when required.
- Supports reliable or connectionless communication depending on the protocol.

### Main Transport Protocols

| Protocol | Communication Type | General Characteristics |
|---|---|---|
| TCP | Connection-oriented | Reliable, ordered data delivery mechanisms |
| UDP | Connectionless | Lower overhead without built-in delivery guarantees |

### TCP — Transmission Control Protocol

TCP provides reliable, connection-oriented transport.

Its mechanisms include:

- Connection establishment.
- Sequence and acknowledgement numbers.
- Retransmission of lost data.
- Flow control.
- Ordered data delivery.
- Connection termination.

### UDP — User Datagram Protocol

UDP provides connectionless transport with lower protocol overhead.

It does not provide built-in retransmission, ordering or delivery guarantees.

Applications may implement additional reliability or recovery mechanisms when required.

### Port Numbers and Applications

Port numbers help identify which application or service should receive incoming transport data.

For example:

- TCP destination port 443 commonly identifies HTTPS over TCP.
- UDP destination port 53 commonly identifies DNS queries.
- TCP destination port 22 commonly identifies SSH services.

**Professional Note:** A port number alone does not guarantee that a service is available. The application must be running and listening, and the destination must be reachable through the network and applicable security policies.

**Further Study:** TCP and UDP mechanisms, header structures, flags, connection establishment, port ranges and practical inspection are covered in:

[Lesson 08 — TCP vs UDP (Deep Understanding, Headers, Ports & Practical Examples)](08-TCP-vs-UDP-Deep-Understanding-Headers-Ports-and-Practical-Examples.md)

---

## 5. Layer 2 — Internet Layer

**Purpose:** Provides logical addressing and routing between different networks.

The Internet Layer is responsible for moving IP packets from their source network toward their destination network.

### Main Responsibilities

- Logical IP addressing.
- Identifying source and destination IP addresses.
- Packet forwarding between networks.
- Routing packets toward destination networks.
- Supporting network-level error reporting and diagnostics.

### Important Protocols

| Protocol | Function |
|---|---|
| IPv4 | Provides 32-bit logical addressing |
| IPv6 | Provides 128-bit logical addressing |
| ICMP | Reports network errors and supports diagnostics |
| ICMPv6 | Provides IPv6 control and diagnostic functions |
| IPsec | Provides IP-layer security mechanisms |

### Important Technical Concepts

#### IP Is Connectionless

IP does not establish a connection before sending packets.

A source can send an IP packet without first negotiating an IP connection with the destination.

#### Best-Effort Delivery

IP provides best-effort packet delivery.

It does not guarantee:

- Successful packet delivery.
- Packet ordering.
- Packet retransmission.
- Error recovery at the transport level.

When reliable delivery is required, a higher-layer protocol such as TCP can provide the necessary mechanisms.

#### Logical Addressing

IP addresses identify network interfaces logically and help devices determine where packets should be delivered.

IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.

#### Routing

Routers examine the destination IP address and consult their routing tables to select an appropriate next hop or outgoing interface.

### Real-World Routing Example

Suppose a PC in an office needs to communicate with a server on a remote network.

```text
Office PC
   |
   | IP Packet
   |
Default Gateway
   |
   | Routing Decision
   |
Next-Hop Router
   |
   |
Remote Server Network
```

The process can be summarized as follows:

1. The source PC creates an IP packet.
2. The packet contains source and destination IP addresses.
3. The router examines the destination IP address.
4. The router checks its routing table.
5. The router selects the appropriate next hop or outgoing interface.
6. The packet continues toward the destination.

**Important:** IP routing uses logical destination IP addresses. Ethernet MAC addresses are used for delivery across an individual local link, not as the basis for Layer 3 routing decisions.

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

### Local-Link Communication Example

When a PC sends traffic to its default gateway:

1. The PC determines that the destination is outside its local IP network.
2. It prepares a local-link frame addressed to the gateway's MAC address.
3. The Ethernet switch forwards the frame using its MAC address table.
4. The physical medium carries the transmitted signals to the next device.

**Important:** The Network Access Layer handles delivery across the local link. The Internet Layer determines the logical destination and supports routing between networks.

### Network Access and Internet Layer Relationship

These two layers perform different but connected responsibilities:

| Internet Layer | Network Access Layer |
|---|---|
| Uses logical IP addresses | Uses local-link addressing such as MAC addresses |
| Supports routing between networks | Supports delivery over the local link |
| Operates with IP packets | Operates with frames and physical signals |
| Routers make Layer 3 forwarding decisions | Switches make Layer 2 forwarding decisions |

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
| Primarily a reference model | Practical protocol architecture and suite |
| Separates Session and Presentation | Includes their functions in Application |
| Separates Data Link and Physical | Combines them into Network Access |
| Useful for learning and structured troubleshooting | Forms the foundation of Internet networking |

### Four-Layer and Five-Layer Terminology

Some textbooks and networking courses describe TCP/IP using five layers by separating Network Access into:

- Data Link
- Physical

This five-layer teaching model helps explain the functions of Ethernet framing and physical transmission separately.

In this lesson, we use the commonly taught four-layer TCP/IP model.

**Important:** The four-layer and five-layer descriptions are different teaching representations of the same general networking architecture.

---

## 8. How TCP/IP Protocols Work Together

Understanding individual layers is important, but Network Engineers must also understand how these layers work together during real communication.

Consider a user opening a secure website.

### Communication Process

1. The user enters a domain name in the browser.
2. DNS resolves the domain name into an IP address.
3. The browser initiates communication with the server.
4. The application uses an appropriate transport protocol.
5. IP provides logical addressing and routing.
6. Ethernet or Wi-Fi carries data across the local network link.
7. The destination device processes the received data and responds.

### Example Protocol Stack — HTTPS over TCP

| TCP/IP Layer | Protocol / Technology |
|---|---|
| Application | DNS, HTTP, TLS |
| Transport | TCP |
| Internet | IPv4 or IPv6 |
| Network Access | Ethernet or Wi-Fi |

This is a common example of traditional HTTPS communication over TCP.

### Important: HTTP/3 and QUIC

Modern web communication does not always use TCP.

HTTP/3 uses **QUIC**, which operates over UDP.

Therefore:

- HTTP/1.1 commonly uses TCP.
- HTTP/2 commonly uses TCP.
- HTTP/3 uses QUIC over UDP.

TLS is used to provide encryption and authentication in modern secure web communication. Its functions do not always fit neatly into one TCP/IP layer.

**Network Engineer Perspective:** When troubleshooting web connectivity, do not automatically assume that every HTTPS connection uses TCP port 443. HTTP/3 can use QUIC over UDP port 443.

### Protocol Stack Concept

```text
Application Data
       |
       v
Transport Protocol
   TCP or UDP
       |
       v
Internet Protocol
   IPv4 or IPv6
       |
       v
Network Access
 Ethernet or Wi-Fi
       |
       v
     Network
```

The actual protocols used depend on the application and network environment.

---

## 9. TCP/IP-Based Network Troubleshooting

A Network Engineer should understand how TCP/IP layers help identify possible communication failures.

A structured troubleshooting approach begins by identifying the affected service and determining which networking function may be failing.

### Common Problems by Layer

| Problem | TCP/IP Layer | Area to Investigate |
|---|---|---|
| Cable disconnected | Network Access | Physical link and interface status |
| Incorrect VLAN | Network Access | Switch port and VLAN configuration |
| Incorrect IP address | Internet | Host IP configuration |
| Incorrect routing | Internet | Routing table and next-hop selection |
| TCP port unreachable | Transport | Service availability and transport connectivity |
| DNS resolution failure | Application | DNS client and DNS server |
| Web service unavailable | Application | Web server and application configuration |

### Example: Website Not Opening

A user reports that a website is not opening.

A Network Engineer should investigate the communication path in a logical order.

#### Step 1 — Identify the Scope

Determine:

- Is the problem affecting one user or multiple users?
- Is only one website affected?
- Can the user access other network services?
- Did the problem begin after a network or system change?

#### Step 2 — Investigate Network Access

Check:

- Cable or wireless connectivity.
- Network adapter status.
- Switch port status.
- Correct VLAN assignment.

#### Step 3 — Investigate IP Configuration and Routing

Check:

- IPv4 or IPv6 configuration.
- Subnet mask or prefix.
- Default gateway.
- Routing path toward the destination.

#### Step 4 — Investigate Transport Connectivity

Check whether the required transport protocol and destination port are reachable.

Also investigate:

- Whether the destination service is listening.
- Whether a firewall is blocking traffic.
- Whether the server is accepting connections.

#### Step 5 — Investigate Application Services

Check:

- DNS resolution.
- Browser or application errors.
- TLS-related errors.
- Web server availability.

### Troubleshooting Principle

Do not assume that a single failed test proves the entire network is unavailable.

For example, a failed ping does not necessarily indicate that a website or server is offline. ICMP traffic may be blocked even when the required application service is reachable.

**Professional Practice:** Use evidence from multiple checks before identifying the root cause.

**Related Study:** Detailed command usage is covered in the Basic Networking Tools section, including IP configuration, DNS lookup, connection inspection and routing-table management.

---

## 10. Practical — Understanding the TCP/IP Protocol Stack

This practical focuses on identifying the responsibilities of each TCP/IP layer during a real communication scenario.

It does not repeat the basic PC-to-PC connectivity lab or the detailed Windows command exercises covered in dedicated lessons.

### Practical Objective

Understand how application data uses the TCP/IP layers to communicate with a remote destination.

### Scenario

A user opens a website from an office computer.

Assume the example uses HTTPS over TCP with IPv4 and Ethernet.

### Task 1 — Identify the Protocols

Complete the following table.

| TCP/IP Layer | Protocol / Technology | Responsibility |
|---|---|---|
| Application | DNS | Resolve the domain name |
| Application | HTTP / TLS | Web communication and security |
| Transport | TCP | Transport communication |
| Internet | IPv4 | Logical addressing and routing |
| Network Access | Ethernet | Local-link delivery |

### Task 2 — Trace the Communication Responsibilities

Explain the responsibility of each layer:

1. Application: Which service or application protocol is involved?
2. Transport: Which transport protocol carries the application data?
3. Internet: Which source and destination IP addresses identify the communication?
4. Network Access: Which technology carries the data over the local link?

### Task 3 — Identify the Local and Remote Addresses

For a hypothetical office network, use the following example:

| Item | Example |
|---|---|
| Client IPv4 Address | 192.168.10.10 |
| Default Gateway | 192.168.10.1 |
| Remote Server IPv4 | 203.0.113.20 |
| Local Network | 192.168.10.0/24 |
| Network Technology | Ethernet |
| Transport Protocol | TCP |

Answer:

- Is the remote server in the client's local subnet?
- Which device acts as the client's default gateway?
- Which address does the router examine when making a routing decision?
- Which local-link address is used to deliver the frame to the gateway?

### Task 4 — Document Your Understanding

Prepare a short communication-flow diagram.

```text
Client PC
   |
   | Application Request
   |
Transport Layer
   |
   | TCP
   |
Internet Layer
   |
   | IPv4 Packet
   |
Network Access Layer
   |
   | Ethernet Frame
   |
Default Gateway
   |
   | Routing Decision
   |
Remote Network
   |
Remote Server
```

### Practical Documentation

Record your observations in Word or Excel.

| Checkpoint | Your Observation |
|---|---|
| Application protocol | |
| Transport protocol | |
| Source IP address | |
| Destination IP address | |
| Default gateway | |
| Network access technology | |
| Router's forwarding decision | |

**Professional Practice:** Use documentation examples or a controlled lab environment. Do not publish private IP configurations, public IP addresses, MAC addresses or internal network details without a valid reason.

---

## 11. Important Network Engineer Notes

1. TCP/IP is both a practical networking architecture and the name commonly used for its protocol suite.
2. The commonly taught TCP/IP model contains four layers.
3. Each TCP/IP layer has distinct responsibilities.
4. Application protocols define how network applications communicate.
5. TCP and UDP provide different transport services.
6. IP provides logical addressing and best-effort packet delivery.
7. Routers use destination IP addresses and routing tables to forward packets.
8. Ethernet and Wi-Fi provide local-link communication technologies.
9. MAC addressing is used for local-link delivery, while IP addressing supports communication across networks.
10. DNS is an Application Layer protocol.
11. TCP/IP layer mapping helps organize network troubleshooting.
12. HTTP/3 uses QUIC over UDP rather than TCP.
13. A failed ICMP ping does not always mean that an application service is unavailable.
14. Network troubleshooting should be based on evidence rather than assumptions.

---

## 12. Quick Revision

- TCP/IP stands for Transmission Control Protocol / Internet Protocol.
- TCP/IP is a practical networking architecture and protocol suite.
- The commonly taught TCP/IP model has four layers.
- Application Layer supports application-level network services.
- Transport Layer supports communication between applications.
- Internet Layer handles logical IP addressing and routing.
- Network Access Layer handles local-link communication and physical transmission.
- TCP provides reliable transport mechanisms.
- UDP provides connectionless transport.
- IP provides best-effort packet delivery.
- DNS resolves domain names.
- Routers forward IP packets using destination IP addresses and routing tables.
- Ethernet and Wi-Fi provide local-link communication.
- HTTP/3 uses QUIC over UDP.

---

## 13. Knowledge Check

Answer these questions to test your understanding.

1. What does TCP/IP stand for?
2. How many layers are in the commonly taught TCP/IP model?
3. Which TCP/IP layer contains DNS and HTTP?
4. Which layer is responsible for communication between applications?
5. What is the main responsibility of the Internet Layer?
6. Which TCP/IP layer handles Ethernet and Wi-Fi?
7. What is the difference between the TCP/IP model and TCP/IP protocol suite?
8. Why does IP use best-effort delivery?
9. Which address does a router examine when making a Layer 3 forwarding decision?
10. Why is a MAC address important for local-link delivery?
11. Which protocol does HTTP/3 use for transport?
12. Why does a failed ping not always prove that a website is unavailable?

---

## 14. Previous and Next Lessons

**Previous Lesson:** [Lesson 06 — OSI Model (All 7 Layers in Detail)](06-OSI-Model-All-7-Layers.md)

**Next Lesson:** [Lesson 08 — TCP vs UDP (Deep Understanding, Headers, Ports & Practical Examples)](08-TCP-vs-UDP-Deep-Understanding-Headers-Ports-and-Practical-Examples.md)
