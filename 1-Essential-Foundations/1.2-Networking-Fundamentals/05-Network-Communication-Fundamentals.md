
# Lesson 05 — Network Communication Fundamentals

## 1. What is Network Communication?

Network Communication is the process of exchanging data between two or more devices through a communication medium.

Devices can communicate using wired or wireless connections.

### Examples

- Sending a message from one computer to another.
- Opening a website.
- Sending an email.
- Sharing files over a network.
- Making a video call.

### Basic Requirements of Network Communication

1. **Sender:** The device that sends data.
2. **Receiver:** The device that receives data.
3. **Message:** The information being transmitted.
4. **Transmission Medium:** The path through which data travels.
5. **Protocol:** The rules that control communication.

### Simple Example

When PC1 sends a message to PC2:

- PC1 = Sender
- PC2 = Receiver
- Message = Data
- Ethernet Cable = Transmission Medium
- TCP/IP = Communication Protocol Suite

### Why are Protocols Important?

Protocols define how devices format, send, receive, and interpret data.

Examples include:

- TCP
- IP
- Ethernet
- HTTP
- DNS

---

## 2. What is Data?

Data is information that is stored, processed, or transmitted by computers and network devices.

Computers represent data using binary values: `0` and `1`.

### Types of Data

| Data Type | Example |
|---|---|
| Text | Hello World |
| Images | JPG, PNG |
| Audio | MP3, WAV |
| Video | MP4 |
| Documents | PDF, DOCX |
| Network Data | Packets and Frames |

### How Do Computers Understand Data?

Computers use binary numbers to represent information.

For example:

- `0` = Off / Low
- `1` = On / High

A combination of binary digits can represent letters, numbers, images, audio, and other information.

**Example:**

The letter `A` is represented by `01000001` in ASCII encoding.

**Important:** Binary values are the basic language used by digital computer systems.

---

## 3. Bits and Bytes

A Bit is the smallest unit of digital data. It can have only two values:

- `0`
- `1`

A Byte is a group of 8 bits.

### Bit vs Byte

| Feature | Bit | Byte |
|---|---|---|
| Symbol | b | B |
| Size | One binary digit | Eight bits |
| Example | 0 or 1 | 01000001 |
| Common Usage | Network speed | File size and storage |

### Important Units

| Unit | Value |
|---|---|
| 1 Bit | 0 or 1 |
| 1 Byte | 8 Bits |
| 1 Kilobyte (KB) | 1,000 Bytes |
| 1 Megabyte (MB) | 1,000 KB |
| 1 Gigabyte (GB) | 1,000 MB |
| 1 Terabyte (TB) | 1,000 GB |

**Note:** Storage and networking tools may also use binary units:

- 1 KiB = 1,024 Bytes
- 1 MiB = 1,024 KiB

### Network Speed: bps

Network speed is commonly measured in bits per second (bps).

Examples:

- Kbps = Kilobits per second
- Mbps = Megabits per second
- Gbps = Gigabits per second

### Example

If your Internet speed is 100 Mbps:

\[
100 \div 8 = 12.5\ MB/s
\]

The theoretical maximum data rate is 12.5 MB/s before protocol overhead and other limitations.

**Remember:**

- `b` = Bit
- `B` = Byte

---

## 4. How is Data Transmitted?

Data Transmission is the process of sending digital information from one device to another through a communication medium.

Data can travel through wired or wireless connections.

### Types of Transmission Media

**1. Wired Transmission**

Data travels through physical cables.

Examples:

- Twisted Pair Cable
- Coaxial Cable
- Fiber Optic Cable

**2. Wireless Transmission**

Data travels through electromagnetic waves without a physical cable between communicating devices.

Examples:

- Wi-Fi
- Bluetooth
- Cellular Networks

### Data Transmission Methods

**1. Simplex**

Data travels in only one direction.

Example: Traditional television broadcasting.

**2. Half-Duplex**

Data can travel in both directions, but not at the same time.

Example: Walkie-talkie communication.

**3. Full-Duplex**

Data can travel in both directions simultaneously.

Example: A modern full-duplex Ethernet connection.

### Transmission Process

1. The sender creates data.
2. The data is converted into a suitable signal.
3. The signal travels through a wired or wireless medium.
4. The receiving device receives the signal.
5. The receiver interprets the data.

### Important Terms

- **Bandwidth:** The capacity of a communication link.
- **Throughput:** The actual amount of data successfully transferred over time.
- **Latency:** The time taken for data to travel from source to destination.
- **Jitter:** Variation in packet delay.
- **Packet Loss:** Packets that fail to reach their destination.

---

## 5. PDU — Protocol Data Unit

PDU stands for Protocol Data Unit.

A PDU is the name given to a unit of data at a particular layer of a network model.

Different layers use different names for the data they process.

### PDU Names in the OSI Model

| OSI Layer | PDU Name |
|---|---|
| Layer 7 — Application | Data |
| Layer 6 — Presentation | Data |
| Layer 5 — Session | Data |
| Layer 4 — Transport | Segment / Datagram |
| Layer 3 — Network | Packet |
| Layer 2 — Data Link | Frame |
| Layer 1 — Physical | Bits |

### Important

- TCP uses a Segment at Layer 4.
- UDP uses a Datagram at Layer 4.
- IP uses a Packet at Layer 3.
- Ethernet uses a Frame at Layer 2.
- The Physical Layer transmits Bits.

**Easy Way to Remember:**

`Data → Segment/Datagram → Packet → Frame → Bits`

---

## 6. Encapsulation — Data ko Wrap Karna

Encapsulation is the process of adding protocol information to data as it moves down the network layers before transmission.

Each layer adds its own header, and the Data Link Layer normally adds a trailer as well.

### How Encapsulation Works

1. Application Layer creates the data.
2. Transport Layer adds a TCP or UDP header.
3. Network Layer adds an IP header.
4. Data Link Layer adds an Ethernet header and trailer.
5. Physical Layer transmits the information as bits.

### Encapsulation Diagram

```text
Application Layer
       |
       v
      DATA
       |
       v
Transport Layer
       |
       v
[TCP/UDP Header] + DATA
       |
       v
Network Layer
       |
       v
[IP Header] + [TCP/UDP Header] + DATA
       |
       v
Data Link Layer
       |
       v
[Ethernet Header] + [IP Header] +
[TCP/UDP Header] + DATA + [Trailer]
       |
       v
Physical Layer
       |
       v
          BITS
```

### Why is Encapsulation Important?

- Adds source and destination information.
- Helps devices identify the correct application.
- Supports communication between different networks.
- Allows network devices to process and forward data.
- Helps deliver information to the correct destination.

### Real-Life Example

Think of sending a parcel:

1. Put the item inside a box.
2. Add the receiver's address.
3. Add shipping information.
4. Send it through the delivery system.

Network encapsulation follows a similar idea: each layer adds information needed for communication.

---

## 7. Decapsulation — Data ko Unwrap Karna

Decapsulation is the reverse process of encapsulation.

It happens when data reaches the receiving device and moves up through the network layers.

Each layer processes and removes its relevant protocol information before passing the remaining data to the next layer.

### How Decapsulation Works

1. Physical Layer receives bits.
2. Data Link Layer processes the frame and removes its header and trailer.
3. Network Layer processes the IP packet and removes the IP header.
4. Transport Layer processes the TCP segment or UDP datagram.
5. Application Layer receives the original application data.

### Decapsulation Diagram

```text
Physical Layer
       |
       v
          BITS
       |
       v
Data Link Layer
       |
       v
Remove Ethernet Header and Trailer
       |
       v
Network Layer
       |
       v
Remove IP Header
       |
       v
Transport Layer
       |
       v
Process TCP/UDP Header
       |
       v
Application Layer
       |
       v
    ORIGINAL DATA
```

### Why is Decapsulation Important?

- Extracts the original information.
- Allows each layer to process its own protocol information.
- Helps deliver data to the correct application.
- Supports reliable communication when protocols such as TCP are used.

### Encapsulation vs Decapsulation

| Encapsulation | Decapsulation |
|---|---|
| Happens at the sender | Happens at the receiver |
| Adds protocol information | Processes and removes protocol information |
| Moves down the layers | Moves up the layers |
| Prepares data for transmission | Recovers application data |

---

## 8. Complete Communication Example

Let's understand how data travels when PC1 sends a message to PC2.

### Network Setup

- PC1: `192.168.1.10`
- PC2: `192.168.1.20`
- Both devices are connected to the same switch.
- Subnet Mask: `255.255.255.0`

### Communication Process

**Step 1 — Application Layer**

PC1 creates the message:

`Hello PC2`

**Step 2 — Transport Layer**

TCP adds transport information, such as source and destination port numbers, if the application uses TCP.

**Step 3 — Network Layer**

IP adds logical addressing information:

- Source IP: `192.168.1.10`
- Destination IP: `192.168.1.20`

**Step 4 — Data Link Layer**

Ethernet adds local delivery information:

- Source MAC: PC1's MAC address
- Destination MAC: PC2's MAC address

**Step 5 — Physical Layer**

The frame is transmitted as bits through the Ethernet cable.

**Step 6 — Switch Processing**

The switch checks the destination MAC address and forwards the frame through the correct port if it has learned the destination.

**Step 7 — PC2 Receives Data**

PC2 processes the frame and passes the packet and transport data up through the network layers.

**Step 8 — Decapsulation**

PC2 processes the protocol headers and delivers the original message to the appropriate application.

### Complete Communication Flow

```text
PC1 (Sender)
     |
     v
Application Data
     |
     v
TCP/UDP Header Added
     |
     v
IP Header Added
     |
     v
Ethernet Header and Trailer Added
     |
     v
Bits Transmitted
     |
     v
Ethernet Switch
     |
     v
PC2 (Receiver)
     |
     v
Decapsulation
     |
     v
Original Application Data
```

### Important Technical Understanding

Because both PCs are in the same IP subnet, PC1 can send the Ethernet frame directly to PC2's MAC address.

If PC1 does not know PC2's MAC address, it uses ARP to discover it before sending the frame.

If PC2 is on a different IP network, PC1 normally sends the frame to its default gateway's MAC address instead.

---

## 9. Practical Understanding

### Practical 1 — Check Bits and Bytes

Suppose a network connection has a speed of 80 Mbps.

Calculate its theoretical maximum data transfer rate in MB/s.

\[
80 \div 8 = 10\ MB/s
\]

**Answer:** 10 MB/s before protocol overhead and other limitations.

### Practical 2 — Identify Transmission Types

| Example | Transmission Type |
|---|---|
| Traditional TV broadcasting | Simplex |
| Walkie-talkie | Half-Duplex |
| Full-duplex Ethernet | Full-Duplex |

### Practical 3 — Identify PDU Names

Complete the table:

| Layer | PDU |
|---|---|
| Application | Data |
| Transport | ? |
| Network | ? |
| Data Link | ? |
| Physical | ? |

### Practical 4 — Understand Encapsulation

Explain what happens when a PC sends data:

1. Which layer adds the TCP/UDP header?
2. Which layer adds the IP header?
3. Which layer adds the Ethernet header and trailer?
4. Which layer transmits bits?

### Practical 5 — Packet Tracer Observation

Create a simple network:

- 2 PCs
- 1 Switch
- Copper Straight-Through cables

Configure:

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 |
| PC2 | 192.168.1.20 | 255.255.255.0 |

**Steps:**

1. Connect both PCs to the switch.
2. Configure their IP addresses.
3. Open Command Prompt on PC1.
4. Run `ping 192.168.1.20`.
5. Switch Packet Tracer to Simulation Mode.
6. Observe how the PDU moves through the network.
7. Use the event details to inspect protocol information at different stages.

**Expected Result:** PC1 should successfully communicate with PC2.

---

## Quick Revision

| Topic | Key Point |
|---|---|
| Network Communication | Exchange of data between devices |
| Data | Information processed or transmitted by computers |
| Bit | Smallest unit of digital data |
| Byte | 8 bits |
| Bandwidth | Link capacity |
| Throughput | Actual successful data transfer rate |
| Latency | Time taken for data to travel |
| Simplex | One-way communication |
| Half-Duplex | Both directions, one at a time |
| Full-Duplex | Both directions simultaneously |
| PDU | Data unit at a network layer |
| Encapsulation | Adding protocol information |
| Decapsulation | Processing and removing protocol information |

## Important Technical Terms

- **Protocol:** Rules that control network communication.
- **Header:** Control information added before data.
- **Trailer:** Control information added after data.
- **Segment:** TCP data unit at the Transport Layer.
- **Datagram:** Commonly used for a UDP data unit.
- **Packet:** Data unit at the Network Layer.
- **Frame:** Data unit at the Data Link Layer.
- **Bits:** Binary values transmitted at the Physical Layer.
- **ARP:** Address Resolution Protocol, used to discover an IPv4 address's associated MAC address on a local network.

---
