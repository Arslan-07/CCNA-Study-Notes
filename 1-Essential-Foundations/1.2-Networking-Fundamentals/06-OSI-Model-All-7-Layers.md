
# Lesson 06 — OSI Model (All 7 Layers in Detail)

**Section:** Networking-Fundamentals  

---

## 1. Introduction to the OSI Model

The **OSI (Open Systems Interconnection) Model** is a conceptual framework that explains how data travels from one device to another across a network.

It divides network communication into seven layers. Each layer has specific responsibilities and works with the layers above and below it.

The OSI Model helps Network Engineers:

- Understand network communication.
- Identify where network problems occur.
- Troubleshoot connectivity issues systematically.
- Understand the responsibilities of network protocols and devices.
- Learn how different networking technologies work together.

**Important:** The OSI Model is a reference model. Real-world network protocols do not always fit perfectly into one specific layer.

## 2. The Seven Layers of the OSI Model

The OSI Model contains seven layers.

| Layer | Name | Main Responsibility |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data representation, encryption and compression |
| 5 | Session | Session establishment and management |
| 4 | Transport | End-to-end communication and delivery |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Framing and local network delivery |
| 1 | Physical | Transmission of raw bits |

### OSI Layer Diagram

```text
+------------------------------+
| 7. Application               |
+------------------------------+
| 6. Presentation              |
+------------------------------+
| 5. Session                   |
+------------------------------+
| 4. Transport                 |
+------------------------------+
| 3. Network                   |
+------------------------------+
| 2. Data Link                 |
+------------------------------+
| 1. Physical                  |
+------------------------------+
```

**Memory Trick — Top to Bottom:**

All People Seem To Need Data Processing

- All = Application
- People = Presentation
- Seem = Session
- To = Transport
- Need = Network
- Data = Data Link
- Processing = Physical

## 3. Layer 7 — Application Layer

The Application Layer is the closest layer to the end user.

It provides network services that applications use to communicate over a network.

### Main Responsibilities

- Provides network services to applications.
- Supports communication between client and server applications.
- Allows applications to access network resources.
- Provides interfaces for network-based services.

### Common Protocols

| Protocol | Purpose | Port |
|---|---|---|
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| FTP | File transfer | TCP 20/21 |
| SSH | Secure remote access | TCP 22 |
| DNS | Domain name resolution | UDP/TCP 53 |
| SMTP | Sending email | TCP 25 |
| DHCP | Automatic IP configuration | UDP 67/68 |

**Note:** HTTP/3 uses QUIC over UDP rather than TCP. Protocol implementations can differ.

### Real-World Example

When you open a website:

1. You enter a website address in your browser.
2. The browser uses application-layer protocols to request the website.
3. The server processes the request.
4. The server sends the response back to your browser.

### Network Engineer Perspective

If a website does not open but basic network connectivity is working, investigate:

- DNS resolution.
- HTTP/HTTPS connectivity.
- Application server availability.
- Firewall policies.

## 4. Layer 6 — Presentation Layer

The Presentation Layer is responsible for how data is represented and understood by communicating systems.

It helps ensure that data is presented in a usable format.

### Main Responsibilities

- Data formatting and translation.
- Data encoding and decoding.
- Data compression and decompression.
- Encryption and decryption.

### Examples

| Function | Example |
|---|---|
| Data Encoding | UTF-8 |
| Image Format | JPEG, PNG |
| Data Compression | Compressed data formats |
| Encryption | TLS-related encryption functions |

### Real-World Example

When you access a secure website:

- Data needs to be protected during communication.
- Encryption helps prevent unauthorized parties from reading transmitted information.
- The receiving system processes and interprets the protected data.

**Important:** TLS is traditionally associated with the Presentation Layer in OSI teaching. In modern networks, TLS functionality is implemented across protocol stacks and does not fit exclusively into one OSI layer.

## 5. Layer 5 — Session Layer

The Session Layer is responsible for establishing, managing and terminating communication sessions between applications.

### Main Responsibilities

- Establishes communication sessions.
- Maintains sessions.
- Coordinates communication.
- Terminates sessions when communication is complete.
- Supports synchronization and recovery concepts.

### Real-World Example

Imagine you are using an online banking application.

1. You log in.
2. A communication session is established.
3. You perform banking operations.
4. You log out.
5. The session is terminated.

### Network Engineer Perspective

Session-related functionality may be implemented by application protocols and software rather than a separate Session Layer in modern networks.

## 6. Layer 4 — Transport Layer

The Transport Layer provides end-to-end communication between applications running on different devices.

It is responsible for transport services, segmentation and application identification through port numbers.

### Main Responsibilities

- End-to-end data delivery.
- Segmentation and reassembly.
- Port number identification.
- Flow control.
- Reliability when supported by the transport protocol.
- Error detection and recovery mechanisms depending on the protocol.

### Important Protocols

Two major transport protocols are TCP and UDP.

#### TCP — Transmission Control Protocol

TCP provides reliable, connection-oriented communication.

**Main Features:**

- Connection-oriented communication.
- Reliable delivery.
- Sequence numbers.
- Acknowledgments.
- Retransmission of lost data.
- Flow control.

**Common Uses:**

- HTTPS over TCP.
- SSH.
- FTP.
- Email protocols.

#### UDP — User Datagram Protocol

UDP provides connectionless communication with minimal transport overhead.

**Main Features:**

- Connectionless communication.
- No delivery guarantee.
- No built-in retransmission.
- Lower protocol overhead.
- Supports fast communication where applications handle their own reliability if required.

**Common Uses:**

- DNS queries.
- DHCP.
- Voice and video communication.
- Online gaming.
- QUIC transport.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery | No delivery guarantee |
| Acknowledgment | Yes | No |
| Retransmission | Yes | No |
| Overhead | Higher | Lower |
| Speed | Depends on conditions | Lower overhead |
| Common Use | Web, SSH, FTP | DNS, DHCP, streaming |

### Port Numbers

Port numbers identify application services at the transport layer.

| Port | Protocol | Service |
|---|---|---|
| 20/21 | TCP | FTP |
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |

**Important:** Port numbers identify application endpoints, not physical devices.

## 7. Layer 3 — Network Layer

The Network Layer is responsible for logical addressing and routing packets between different networks.

This layer allows devices on separate networks to communicate.

### Main Responsibilities

- Logical addressing.
- IP packet forwarding.
- Routing between networks.
- Path selection.
- Packet fragmentation in IPv4 where applicable.

### Important Protocols

| Protocol | Purpose |
|---|---|
| IPv4 | Logical addressing |
| IPv6 | Next-generation IP addressing |
| ICMP | Network diagnostics and error reporting |
| OSPF | Dynamic routing |
| EIGRP | Dynamic routing |
| BGP | Routing between autonomous systems |

### Important Device: Router

A router primarily operates at Layer 3.

It uses the destination IP address and its routing table to determine where to forward packets.

### Example

Consider two networks:

```text
Network A                         Network B

192.168.10.0/24                   192.168.20.0/24

PC1                               PC2
192.168.10.10                     192.168.20.10
      |                                  |
      |                                  |
      +---------- Router ----------------+
                 |
          Routing Decision
```

When PC1 sends data to PC2:

1. PC1 identifies that the destination belongs to another network.
2. PC1 forwards the packet to its default gateway.
3. The router examines the destination IP address.
4. The router checks its routing table.
5. The router selects the appropriate outgoing interface or next hop.
6. The packet is forwarded toward Network B.

**Important:** Routers use IP addresses for Layer 3 forwarding decisions. They also use Layer 2 addressing on each local link to deliver frames to the next hop.

## 8. Layer 2 — Data Link Layer

The Data Link Layer provides communication between devices on the same local network link.

It organizes data into frames and uses MAC addresses for local delivery.

### Main Responsibilities

- Framing.
- MAC addressing.
- Local network delivery.
- Error detection using mechanisms such as FCS.
- Media access control.

### Important Concepts

**MAC Address**

A MAC address is a hardware address associated with a network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

**Frame**

At Layer 2, the data unit is called a frame.

A typical Ethernet frame contains:

- Destination MAC address.
- Source MAC address.
- Type/Length field.
- Payload.
- Frame Check Sequence (FCS).

### Important Device: Switch

A Layer 2 switch forwards Ethernet frames using its MAC address table.

### How a Switch Works

1. Receives an Ethernet frame.
2. Learns the source MAC address and its incoming port.
3. Checks the destination MAC address.
4. Looks up the destination in its MAC address table.
5. Forwards the frame through the appropriate port.

If the destination MAC address is unknown, the switch generally floods the frame within the applicable VLAN, excluding the incoming port.

### Example

```text
             Switch
          +----------+
          |          |
          +----------+
           /        \
          /          \
        PC1          PC2
      MAC-A         MAC-B
```

PC1 sends a frame to PC2.

The switch uses its MAC address table to determine the correct outgoing port.

## 9. Layer 1 — Physical Layer

The Physical Layer is responsible for transmitting raw bits across the physical medium.

It defines the electrical, optical, mechanical and signaling characteristics required for communication.

### Main Responsibilities

- Transmission of bits.
- Electrical and optical signaling.
- Cable and connector specifications.
- Signal timing.
- Physical media characteristics.
- Data transmission rates.

### Common Physical Media

| Medium | Description |
|---|---|
| UTP Cable | Unshielded twisted-pair copper cable |
| STP Cable | Shielded twisted-pair cable |
| Fiber Optic | Transmits data using light |
| Coaxial Cable | Uses a central conductor and shielding |

### Common Ethernet Standards

| Standard | Speed | Medium |
|---|---|---|
| 100BASE-TX | 100 Mbps | Copper |
| 1000BASE-T | 1 Gbps | Copper |
| 10GBASE-SR | 10 Gbps | Multimode Fiber |

### Important Devices

- Hub.
- Repeater.
- Physical network interface.
- Cables and connectors.

### Real-World Example

When you connect a computer to a switch using an Ethernet cable:

1. The cable provides the physical connection.
2. The network interfaces establish the required link signaling.
3. Bits are transmitted through the physical medium.

### Network Engineer Perspective

If a device cannot establish a physical link, investigate:

- Cable condition.
- Connector condition.
- Switch port status.
- Network interface status.
- Speed and duplex configuration.
- Fiber transceiver and optical signal where applicable.

## 10. Complete OSI Layer Comparison

| Layer | Name | PDU | Addressing / Identifier | Example |
|---|---|---|---|---|
| 7 | Application | Data | Application-level identifiers | HTTP |
| 6 | Presentation | Data | Data format | Encryption/Encoding |
| 5 | Session | Data | Session identifiers | Session management |
| 4 | Transport | Segment / Datagram | Port Number | TCP / UDP |
| 3 | Network | Packet | IP Address | Router |
| 2 | Data Link | Frame | MAC Address | Switch |
| 1 | Physical | Bits | Physical signaling | Cable |

**Note:** PDU names and layer mappings are simplified teaching conventions. Actual protocol stacks may combine functions across layers.

## 11. Encapsulation and Decapsulation

Encapsulation and decapsulation describe how data is prepared for transmission and processed at the receiving device.

These concepts were introduced in the Network Communication Fundamentals lesson. Here, we connect them to the OSI layers.

### Encapsulation

When a device sends data, each relevant lower layer adds its own control information.

```text
Application Layer
       |
      Data
       |
Transport Layer
       |
   TCP Segment
       |
Network Layer
       |
    IP Packet
       |
Data Link Layer
       |
  Ethernet Frame
       |
Physical Layer
       |
      Bits
```

### Decapsulation

At the receiving device, the process happens in reverse.

```text
      Bits
       |
Physical Layer
       |
  Ethernet Frame
       |
Data Link Layer
       |
    IP Packet
       |
Network Layer
       |
   TCP Segment
       |
Transport Layer
       |
      Data
       |
Application Layer
```

## 12. How the OSI Model Helps in Troubleshooting

Network Engineers use the OSI Model to troubleshoot problems layer by layer.

| Layer | Possible Problem | What to Check |
|---|---|---|
| 7 | Website unavailable | Application service, HTTP/HTTPS |
| 6 | Data interpretation issue | Encoding, encryption compatibility |
| 5 | Session failure | Session handling and application logs |
| 4 | Port connectivity issue | TCP/UDP ports and firewall |
| 3 | Routing failure | IP address, gateway, routing table |
| 2 | Local delivery issue | VLAN, MAC table, trunk |
| 1 | Physical connectivity issue | Cable, link light, interface status |

### Practical Troubleshooting Sequence

```text
Start
  |
Check Physical Connectivity
  |
Check Data Link / VLAN
  |
Check IP Configuration
  |
Check Routing
  |
Check Transport Connectivity
  |
Check Application Service
  |
Identify and Resolve the Issue
```

**Important:** Troubleshooting does not always have to start at Layer 1. Begin with the available symptoms and use the OSI Model to isolate the problem logically.

## 13. Practical Understanding — Packet Tracer

### Lab Objective

Build a small LAN and observe how devices communicate through a switch.

### Required Devices

- 2 PCs.
- 1 Cisco 2960 Switch.
- Copper Straight-Through cables.

### Network Topology

```text
PC1                  Switch                  PC2
+------+           +----------+            +------+
|      |-----------|          |------------|      |
+------+           +----------+            +------+
```

### IP Addressing Table

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.10.10 | 255.255.255.0 |
| PC2 | 192.168.10.20 | 255.255.255.0 |

### Configuration Steps

**Step 1 — Build the Topology**

1. Open Cisco Packet Tracer.
2. Add two PCs.
3. Add one Cisco 2960 switch.
4. Connect both PCs to the switch using Copper Straight-Through cables.

**Step 2 — Configure PC1**

Open PC1:

Desktop → IP Configuration

Configure:

```text
IP Address:      192.168.10.10
Subnet Mask:     255.255.255.0
Default Gateway: Leave Blank
```

**Step 3 — Configure PC2**

Open PC2:

Desktop → IP Configuration

Configure:

```text
IP Address:      192.168.10.20
Subnet Mask:     255.255.255.0
Default Gateway: Leave Blank
```

**Step 4 — Verify Connectivity**

Open PC1:

Desktop → Command Prompt

Run:

```bash
ping 192.168.10.20
```

Expected result:

```text
Reply from 192.168.10.20
Reply from 192.168.10.20
Reply from 192.168.10.20
Reply from 192.168.10.20
```

**Step 5 — Observe Simulation Mode**

1. Switch Packet Tracer from Realtime to Simulation mode.
2. Generate a ping from PC1 to PC2.
3. Use Capture/Forward to observe packet movement.
4. Inspect the PDU information at each device.
5. Observe the Ethernet and IP information.

**Important:** A ping uses ICMP over IP. It does not use TCP or UDP. This simple lab demonstrates physical connectivity, Ethernet switching and IP/ICMP communication; it does not demonstrate every OSI layer.

## 14. Professional Network Engineer Notes

Remember these important distinctions:

1. A switch normally forwards Ethernet frames using MAC addresses.
2. A router forwards packets using destination IP addresses and its routing table.
3. IP addresses provide logical addressing.
4. MAC addresses provide Layer 2 addressing on a local link.
5. TCP provides reliable transport.
6. UDP provides connectionless transport without a delivery guarantee.
7. ICMP supports diagnostics and network error reporting.
8. The OSI Model is a conceptual troubleshooting and learning framework.
9. A single real-world protocol may involve functions associated with multiple OSI layers.
10. Troubleshooting should be based on symptoms and evidence, not assumptions.

## 15. Quick Revision

| Question | Answer |
|---|---|
| How many OSI layers exist? | 7 |
| Which is the top layer? | Application |
| Which is the bottom layer? | Physical |
| Which layer uses port numbers? | Transport |
| Which layer uses IP addressing? | Network |
| Which layer uses MAC addressing? | Data Link |
| Which device forwards using a MAC table? | Layer 2 Switch |
| Which device performs routing? | Router |
| What is the PDU of Layer 3? | Packet |
| What is the PDU of Layer 2? | Frame |
| What is the PDU of Layer 1? | Bits |
| Does ping use TCP or UDP? | Neither; it uses ICMP |

## 16. Practical Assignment

Complete these tasks independently:

1. Draw the complete seven-layer OSI Model.
2. Write the main responsibility of each layer in your own words.
3. Identify three protocols associated with the Application Layer.
4. Explain the difference between TCP and UDP.
5. Explain the difference between a MAC address and an IP address.
6. Explain how a switch forwards an Ethernet frame.
7. Explain how a router forwards a packet.
8. Build the Packet Tracer LAN described in this lesson.
9. Verify connectivity using the ping command.
10. Capture screenshots of your topology and successful ping verification.

---

**Next Lesson:** [Lesson 07 — TCP/IP Model](07-TCP-IP-Model.md)
