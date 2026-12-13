
# Lesson 21 — OSI Model (All 7 Layers in Detail)

## 1. What is the OSI Model?

OSI stands for **Open Systems Interconnection**.

The OSI Model is a reference model that explains how two devices communicate over a network.

It divides network communication into seven separate layers. Each layer performs a specific function and works with the layers above and below it.

### Why was the OSI Model created?

Different companies developed different networking technologies. Communication between these technologies needed a common reference.

The OSI Model helps:

- Standardize network communication concepts.
- Understand how data travels between devices.
- Identify the responsibilities of each layer.
- Troubleshoot network problems systematically.
- Understand where protocols and network devices operate.

**Important:** The OSI Model is a conceptual reference model. Real-world networks commonly use the TCP/IP model, but the OSI Model remains extremely useful for learning and troubleshooting.

---

## 2. The Seven Layers of the OSI Model

The seven layers are arranged from top to bottom:

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data format, encryption and compression |
| 5 | Session | Manages communication sessions |
| 4 | Transport | End-to-end delivery and ports |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Frames and MAC addressing |
| 1 | Physical | Signals, cables and bits |

### Layer Order

- Top to Bottom: Application → Physical (7 to 1).
- Bottom to Top: Physical → Application (1 to 7).

---

## 3. Layer 7 — Application Layer

**Purpose:** Provides network services to applications that users interact with.

The Application Layer is the closest OSI layer to the end user. It allows applications to access network services.

### Main Functions

- Provides network services to applications.
- Supports web browsing and email communication.
- Supports file transfers.
- Helps applications communicate with remote servers.

### Common Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web pages |
| HTTPS | Secure web communication |
| FTP | File transfer |
| SMTP | Sends emails |
| DNS | Resolves domain names |
| DHCP | Provides IP configuration |
| SSH | Secure remote access |

### Example

When you open `https://google.com`, your browser uses application-layer protocols to communicate with Google's web server.

**Important:** Applications such as Chrome and Outlook are not themselves OSI protocols. They use protocols that operate at or are commonly associated with the Application Layer.

---

## 4. Layer 6 — Presentation Layer

**Purpose:** Handles data representation so that the receiving system can understand the information.

It focuses on how data is formatted and represented.

### Main Functions

1. **Data Translation:** Converts data into a suitable format.
2. **Encryption:** Protects information by converting it into an encrypted form.
3. **Decryption:** Converts encrypted information back into readable data.
4. **Compression:** Reduces data size for efficient transmission.
5. **Data Formatting:** Handles different data representations.

### Examples

- UTF-8 — Text encoding.
- JPEG — Image format.
- PNG — Image format.
- ASCII — Character encoding.
- TLS — Commonly associated with presentation-layer encryption in traditional OSI teaching.

### Real-Life Example

You send a file containing text and images. The data must be represented in formats that the receiving application can interpret.

**Important:** Modern encryption and data formatting are often handled by application libraries and protocols rather than a separate Presentation Layer.

---

## 5. Layer 5 — Session Layer

**Purpose:** Establishes, manages and terminates communication sessions between applications.

A session represents an ongoing communication interaction between two systems.

### Main Functions

- **Session Establishment:** Starts communication.
- **Session Management:** Maintains communication.
- **Session Synchronization:** Helps coordinate communication.
- **Session Recovery:** Supports recovery or continuation in suitable systems.
- **Session Termination:** Ends communication properly.

### Important Terms

| Term | Meaning |
|---|---|
| Session | Communication interaction |
| Establishment | Starting a session |
| Maintenance | Managing an active session |
| Termination | Ending a session |

### Real-Life Example

You log in to a remote system and maintain an active communication session while working.

**Important:** Modern protocols such as HTTP, TLS and SSH manage session-related functions in their own ways. The Session Layer is a conceptual separation in the OSI Model.

---

## 6. Layer 4 — Transport Layer

**Purpose:** Provides communication between applications running on different devices.

The Transport Layer handles end-to-end data delivery.

### Main Functions

- **Segmentation:** Divides application data into smaller pieces.
- **Reassembly:** Reconstructs data at the destination.
- **Port Addressing:** Identifies the destination application.
- **Flow Control:** Helps control the rate of data transmission.
- **Error Recovery:** Supports reliable delivery when the protocol provides it.

### Main Protocols

| Protocol | Description |
|---|---|
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless, low-overhead transport |

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery mechanisms | No built-in delivery guarantee |
| Uses acknowledgements | No transport acknowledgements |
| More control overhead | Lower overhead |
| Example: HTTP/1.1, HTTPS over TCP | Example: DNS queries, VoIP |

### Common Port Numbers

| Service | Port | Transport Protocol |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP (traditional HTTPS) |
| SSH | 22 | TCP |
| DNS | 53 | UDP and TCP |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| FTP Control | 21 | TCP |

**Note:** HTTP/3 uses QUIC over UDP, so not all HTTPS communication uses TCP.

### PDU

- TCP: Segment
- UDP: Datagram

### Real-Life Example

When you download a file, TCP helps deliver the data reliably and in the correct order.

---

## 7. Layer 3 — Network Layer

**Purpose:** Provides logical addressing and determines how packets travel between different networks.

This layer is responsible for routing.

### Main Functions

- **Logical Addressing:** Uses IP addresses.
- **Routing:** Selects a path toward the destination network.
- **Packet Forwarding:** Moves packets between networks.
- **Path Selection:** Uses routing information to select a suitable route.

### Common Protocols

| Protocol | Purpose |
|---|---|
| IPv4 | Logical addressing |
| IPv6 | Next-generation IP addressing |
| ICMP | Network error reporting and diagnostics |
| IPsec | Network-layer security |

### Network Devices

- Router
- Layer 3 Switch

### Addressing

- Source IP Address
- Destination IP Address

### PDU

**Packet**

### Real-Life Example

Your PC sends data to a server on another network. The router examines the destination IP address and forwards the packet toward the appropriate network.

**Important:** Routers use routing tables to make forwarding decisions. They do not normally use the destination MAC address to choose the remote destination network.

---

## 8. Layer 2 — Data Link Layer

**Purpose:** Provides communication between devices over the same local network link.

It handles frames and MAC addressing.

### Main Functions

- **Framing:** Encapsulates network-layer packets into frames.
- **MAC Addressing:** Identifies devices on a local Ethernet link.
- **Error Detection:** Detects certain transmission errors using mechanisms such as FCS.
- **Media Access Control:** Controls access to the transmission medium according to the technology.
- **Frame Forwarding:** Switches forward Ethernet frames using MAC address tables.

### Common Technologies and Protocols

- Ethernet (IEEE 802.3)
- Wi-Fi MAC (IEEE 802.11)
- VLAN tagging (IEEE 802.1Q)
- PPP

### Network Devices

- Layer 2 Switch
- Bridge
- Network Interface Card (NIC)

### Addressing

- Source MAC Address
- Destination MAC Address

### PDU

**Frame**

### Real-Life Example

When PC1 sends an Ethernet frame to PC2 on the same LAN, the switch examines the destination MAC address and forwards the frame through the appropriate port.

**Important:** MAC addresses are used for local-link delivery. When a packet crosses a router, the Layer 2 frame is replaced for the next link.

---

## 9. Layer 1 — Physical Layer

**Purpose:** Transmits raw bits over a physical or wireless medium.

It defines how binary data is represented as electrical, optical or radio signals.

### Main Functions

- Transmits bits (0s and 1s).
- Defines physical connections.
- Specifies signal characteristics.
- Defines cable and connector standards.
- Handles transmission speed and physical media characteristics.

### Common Components

- Ethernet cables
- Fiber-optic cables
- Connectors
- Hubs
- Repeaters
- Wireless radio signals

### Examples of Standards

- Ethernet physical standards
- 1000BASE-T
- 10GBASE-SR
- Fiber-optic physical interfaces

### PDU

**Bits**

### Real-Life Example

When a computer sends data through an Ethernet cable, the Physical Layer represents the bits as electrical signals that travel through the cable.

---

## 10. OSI Layers — Complete Comparison

| Layer | Name | PDU | Main Address / Identifier |
|---:|---|---|---|
| 7 | Application | Data | Application/service |
| 6 | Presentation | Data | Data format |
| 5 | Session | Data | Session |
| 4 | Transport | Segment/Datagram | Port number |
| 3 | Network | Packet | IP address |
| 2 | Data Link | Frame | MAC address |
| 1 | Physical | Bits | No logical address |

**Remember:** Upper three layers commonly use the PDU name Data. The Transport Layer uses segments or datagrams, Network Layer uses packets, Data Link Layer uses frames, and Physical Layer transmits bits.

---

## 11. Encapsulation and Decapsulation Across OSI Layers

When data travels from one device to another, it passes through the OSI layers.

### Encapsulation

The sender adds the necessary protocol information as data moves down the layers.

### Decapsulation

The receiver processes and removes the corresponding protocol information as data moves up the layers.

### Sender — Encapsulation

| Layer | PDU | What Happens |
|---|---|---|
| 7–5 | Data | Application, Presentation and Session functions |
| 4 | Segment / Datagram | Transport header added |
| 3 | Packet | IP header added |
| 2 | Frame | Ethernet header and trailer added |
| 1 | Bits | Signals transmitted |

### Receiver — Decapsulation

| Layer | PDU | What Happens |
|---|---|---|
| 1 | Bits | Signals received |
| 2 | Frame | Frame information processed |
| 3 | Packet | IP information processed |
| 4 | Segment / Datagram | Transport information processed |
| 7–5 | Data | Data delivered to application |

---

## 12. How to Remember All Seven Layers

### Top to Bottom

Application → Presentation → Session → Transport → Network → Data Link → Physical

### Mnemonic

**All People Seem To Need Data Processing.**

| Word | Layer |
|---|---|
| All | Application |
| People | Presentation |
| Seem | Session |
| To | Transport |
| Need | Network |
| Data | Data Link |
| Processing | Physical |

---

## 13. Why is the OSI Model Important for Network Engineers?

Network Engineers use the OSI Model to understand and troubleshoot network problems.

### Common Troubleshooting Examples

| Problem | Possible OSI Layer |
|---|---|
| Cable disconnected | Layer 1 |
| Incorrect VLAN or MAC issue | Layer 2 |
| Incorrect IP or routing | Layer 3 |
| TCP/UDP port blocked | Layer 4 |
| Session establishment issue | Layer 5 |
| Encryption or data format issue | Layer 6 |
| Application service unavailable | Layer 7 |

### Example Troubleshooting

A user cannot open a website.

A Network Engineer can check:

1. **Layer 1:** Is the cable connected? Is the link up?
2. **Layer 2:** Is the switch port active? Is the VLAN correct?
3. **Layer 3:** Does the PC have a valid IP and gateway?
4. **Layer 4:** Is the required TCP port reachable?
5. **Layer 7:** Is DNS working? Is the web service responding?

This layered approach helps narrow down the problem instead of guessing.

**Important:** A symptom can have multiple possible causes. These checks are a troubleshooting guide, not proof that every issue belongs to only one layer.

---

## 14. Practical Understanding

Before moving to Packet Tracer, understand these scenarios:

| Scenario | OSI Layer |
|---|---|
| Ethernet cable | Layer 1 |
| Switch forwards using MAC | Layer 2 |
| Router forwards using IP | Layer 3 |
| TCP connection | Layer 4 |
| Session management | Layer 5 |
| Data encryption/formatting concept | Layer 6 |
| HTTP/HTTPS application communication | Layer 7 |

### Practical Task — Basic LAN Communication

Open Cisco Packet Tracer and create:

- Two PCs.
- One Layer 2 switch.
- Copper straight-through cables.

Configure the following IP addresses:

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.1 | 255.255.255.0 |
| PC2 | 192.168.1.2 | 255.255.255.0 |

Test connectivity using:

```bash
ping 192.168.1.2
```

Observe:

- **Layer 1:** Physical link becomes active.
- **Layer 2:** Ethernet frames and MAC addresses are used.
- **Layer 3:** IP addresses identify the source and destination.

This simple lab demonstrates how multiple OSI layers work together.

---

## 15. Quick Revision

- OSI stands for Open Systems Interconnection.
- The OSI Model has seven layers.
- Application Layer provides network services to applications.
- Presentation Layer handles data representation.
- Session Layer manages communication sessions.
- Transport Layer provides application-to-application transport.
- Network Layer handles IP addressing and routing.
- Data Link Layer handles frames and MAC addressing.
- Physical Layer transmits bits through a medium.
- Encapsulation adds protocol information.
- Decapsulation processes that information at the receiver.

---

## 16. Knowledge Check

Answer these questions to test your understanding.

1. How many layers are in the OSI Model?
2. Which layer uses MAC addresses?
3. Which layer is responsible for routing?
4. Which layer uses port numbers?
5. What is the PDU of the Data Link Layer?
6. Which layer transmits bits?
7. What is the difference between TCP and UDP?
8. What is encapsulation?
9. Which layer is commonly associated with HTTP?
10. Why is the OSI Model useful for troubleshooting?

---
