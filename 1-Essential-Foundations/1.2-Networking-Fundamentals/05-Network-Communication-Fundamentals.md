# Lesson 05 — Network Communication Fundamentals

**Section:** Networking-Fundamentals

## 1. What Is Network Communication?

Network Communication is the process of exchanging data between two or more devices through a communication medium.

Devices can communicate using wired or wireless connections by following agreed rules called protocols.

### Examples

- Sending a message from one computer to another.
- Opening a website.
- Sending an email.
- Sharing files over a network.
- Making a video call.
- Accessing a server from another computer.

### Basic Requirements of Network Communication

| Component | Description |
|---|---|
| Sender | The device that sends data. |
| Receiver | The device that receives data. |
| Message | The information being transmitted. |
| Transmission Medium | The path through which data travels. |
| Protocol | The rules that control communication. |

### Simple Example

When PC1 sends a message to PC2:

- **PC1:** Sender
- **PC2:** Receiver
- **Message:** Data being sent
- **Ethernet Cable:** Transmission medium
- **TCP/IP:** Protocol suite used for communication

### Why Are Protocols Important?

Protocols define how devices format, transmit, receive, and interpret data.

They establish rules for:

- Addressing devices.
- Identifying communication services.
- Formatting data.
- Detecting transmission errors.
- Managing communication sessions.
- Delivering information to the correct destination.

### Examples of Network Protocols

| Protocol | Main Purpose |
|---|---|
| Ethernet | Communication over wired LANs. |
| IP | Logical addressing and packet delivery between networks. |
| TCP | Reliable, connection-oriented transport. |
| UDP | Connectionless transport with low protocol overhead. |
| HTTP | Communication between web clients and servers. |
| DNS | Resolves domain names into IP addresses. |
| DHCP | Automatically provides IP configuration to clients. |

These protocols perform different functions and operate at different layers of network communication.

---

## 2. What Is Data?

Data is information that is stored, processed, or transmitted by computers and network devices.

Digital computer systems represent and process information using binary values: `0` and `1`.

### Types of Data

| Data Type | Example |
|---|---|
| Text | Hello World |
| Images | JPG, PNG |
| Audio | MP3, WAV |
| Video | MP4 |
| Documents | PDF, DOCX |
| Network Data | Application data, packets, and frames |

### How Do Computers Represent Data?

Computers use combinations of binary digits to represent different types of information.

For example, the letter `A` is represented by `01000001` in 8-bit ASCII.

A combination of binary values can represent:

- Letters and numbers.
- Images and graphics.
- Audio and video.
- Instructions and application data.
- Network information.

**Important:** Binary is the foundation of digital data representation. The exact interpretation of a binary sequence depends on its encoding and format.

---

## 3. Bits and Bytes

A **Bit** is the smallest unit of digital data. It can have one of two values:

- `0`
- `1`

A **Byte** is a group of 8 bits.

### Bit vs Byte

| Feature | Bit | Byte |
|---|---|---|
| Symbol | `b` | `B` |
| Size | One binary digit | Eight bits |
| Example | `0` or `1` | `01000001` |
| Common Usage | Network speed | File size and storage |

### Common Decimal Units

| Unit | Value |
|---|---:|
| 1 Kilobit (Kb) | 1,000 bits |
| 1 Megabit (Mb) | 1,000 Kb |
| 1 Gigabit (Gb) | 1,000 Mb |
| 1 Kilobyte (KB) | 1,000 bytes |
| 1 Megabyte (MB) | 1,000 KB |
| 1 Gigabyte (GB) | 1,000 MB |

### Binary Storage Units

Computing also uses binary-based units:

- 1 KiB = 1,024 bytes
- 1 MiB = 1,024 KiB
- 1 GiB = 1,024 MiB

### Network Speed: Bits per Second

Network speed is commonly measured in bits per second (bps).

Examples:

- Kbps = Kilobits per second
- Mbps = Megabits per second
- Gbps = Gigabits per second

### Example: Convert Mbps to MB/s

Suppose an Internet connection provides a theoretical data rate of 100 Mbps.

To convert megabits per second into megabytes per second:

\[
100 \div 8 = 12.5\ MB/s
\]

**Answer:** 12.5 MB/s theoretical maximum before protocol overhead and other limitations.

**Remember:**

- `b` = Bit
- `B` = Byte
- Network speeds are commonly advertised in bits per second.
- File sizes are commonly displayed in bytes.

For detailed binary conversions and number systems, refer to the Number Systems and Address Basics section.

---

## 4. How Is Data Transmitted?

Data Transmission is the process of sending digital information from one device to another through a communication medium.

Data can travel through wired or wireless connections.

### 4.1 Wired Transmission

Data travels through physical cables.

Common examples:

| Medium | Description |
|---|---|
| Twisted Pair Cable | Commonly used in Ethernet LAN connections. |
| Coaxial Cable | Used in cable Internet and other communication systems. |
| Fiber Optic Cable | Transmits information using light signals. |

### 4.2 Wireless Transmission

Data travels through electromagnetic waves without requiring a physical cable between communicating devices.

Examples:

- Wi-Fi
- Bluetooth
- Cellular networks
- Satellite communication

### 4.3 Transmission Modes

Transmission modes describe the direction in which information can travel between communicating devices.

**Simplex**

Data travels in only one direction.

Example: Traditional television broadcasting.

**Half-Duplex**

Data can travel in both directions, but not simultaneously.

Example: Walkie-talkie communication.

**Full-Duplex**

Data can travel in both directions simultaneously.

Example: A modern full-duplex Ethernet connection.

### Comparison

| Mode | Direction | Simultaneous Communication |
|---|---|---|
| Simplex | One direction | No |
| Half-Duplex | Both directions | No |
| Full-Duplex | Both directions | Yes |

**Important:** These modes describe communication direction. They are not the same as transmission media such as Ethernet cable or Wi-Fi.

---

## 5. Important Network Communication Performance Terms

Network communication quality can be evaluated using several performance measurements.

| Term | Meaning |
|---|---|
| Bandwidth | The maximum capacity of a communication link. |
| Throughput | The actual amount of data successfully transferred per unit of time. |
| Latency | The time taken for data to travel between endpoints. |
| Jitter | Variation in packet delay. |
| Packet Loss | Packets that fail to reach their destination. |

These measurements are important when diagnosing slow networks, video-call problems, gaming delays, and unstable connections.

Detailed explanations and practical measurements are covered in:

[Lesson 12 — Network Performance Metrics](12-Network-Performance-Metrics-Bandwidth-Throughput-Latency-Jitter-and-Packet-Loss.md)

---

## 6. PDU — Protocol Data Unit

PDU stands for **Protocol Data Unit**.

A PDU is the name given to a unit of data processed at a particular layer of a network model.

Different layers use different names for the data they handle.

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

### Important PDU Terms

- **Data:** General information handled by upper network layers.
- **Segment:** Common name for a TCP transport-layer PDU.
- **Datagram:** Common name for a UDP transport-layer PDU.
- **Packet:** Network-layer data unit, commonly an IP packet.
- **Frame:** Data-link-layer data unit, such as an Ethernet frame.
- **Bits:** Binary values transmitted through the physical medium.

### Easy Way to Remember

`Data → Segment/Datagram → Packet → Frame → Bits`

**Note:** PDU terminology is used to explain how different layers process data. Actual protocol implementations and network models may use slightly different terminology.

For a complete explanation of the seven OSI layers, refer to:

[Lesson 06 — OSI Model: All 7 Layers](06-OSI-Model-All-7-Layers.md)

---

## 7. Introduction to Encapsulation and Decapsulation

Network communication requires information to be added to data so that different devices and protocols can process and deliver it correctly.

Two important processes are:

- **Encapsulation:** Adding protocol information as data moves down the network layers at the sender.
- **Decapsulation:** Processing and removing relevant protocol information as data moves up the network layers at the receiver.

### Simplified Encapsulation Flow

```text
Application Data
       |
       v
Transport Information Added
       |
       v
IP Information Added
       |
       v
Ethernet Information Added
       |
       v
Bits Transmitted
```

### Simplified Decapsulation Flow

```text
Bits Received
       |
       v
Ethernet Information Processed
       |
       v
IP Information Processed
       |
       v
Transport Information Processed
       |
       v
Application Data Delivered
```

### Why Are These Processes Important?

- Add information required for communication.
- Help identify source and destination devices.
- Support delivery between different networks.
- Allow network devices to process and forward data.
- Help the receiving system deliver data to the appropriate application.

**Real-Life Example:** Sending a parcel involves placing an item inside a package and adding delivery information. The receiving side processes the delivery information and opens the package to retrieve the item.

Network encapsulation follows a similar general idea.

**Further Study:** Detailed headers, trailers, layer-by-layer encapsulation, and decapsulation are covered in:

[Lesson 11 — Encapsulation and Decapsulation](11-Encapsulation-and-Decapsulation.md)

---

## 8. Complete Network Communication Example

Let's understand how data travels when PC1 sends a message to PC2.

### Network Setup

- PC1: `192.168.1.10`
- PC2: `192.168.1.20`
- Both devices are connected to the same switch.
- Subnet Mask: `255.255.255.0`

Assume both devices have valid network configurations and are communicating within the same local subnet.

### Communication Process

**Step 1 — Application**

PC1 creates the message:

```text
Hello PC2
```

The application provides data to the network stack.

**Step 2 — Transport**

The transport layer uses the protocol selected by the application.

If the application uses TCP, TCP adds transport information such as source and destination port numbers.

If it uses UDP, UDP adds its own transport header.

**Step 3 — Network**

The IP layer adds logical addressing information.

- Source IP: `192.168.1.10`
- Destination IP: `192.168.1.20`

**Step 4 — Data Link**

Ethernet prepares a frame for local delivery.

- Source MAC: PC1's MAC address
- Destination MAC: PC2's MAC address

If PC1 does not already know PC2's MAC address, it uses ARP to discover the MAC address associated with PC2's IPv4 address.

**Step 5 — Physical Transmission**

The Ethernet frame is transmitted as signals through the cable.

**Step 6 — Switch Processing**

The switch examines the source MAC address to learn which port the device is connected to.

It checks the destination MAC address and forwards the frame through the appropriate port if the destination is known.

**Step 7 — PC2 Receives the Frame**

PC2 receives the Ethernet frame and processes the information through its network stack.

**Step 8 — Data Delivery**

The receiving system processes the relevant protocol information and delivers the application data to the appropriate application.

### Complete Communication Flow

```text
PC1 (Sender)
     |
     v
Application Data
     |
     v
Transport Processing
     |
     v
IP Addressing
     |
     v
Ethernet Frame
     |
     v
Physical Transmission
     |
     v
Ethernet Switch
     |
     v
PC2 (Receiver)
     |
     v
Network Stack Processing
     |
     v
Application Data Delivered
```

### Important Technical Understanding

Because both PCs belong to the same IP subnet, PC1 can send an Ethernet frame directly to PC2's MAC address.

If PC1 does not know PC2's MAC address, it uses ARP to discover it.

If PC2 belongs to a different IP network, PC1 normally sends the frame to its configured default gateway's MAC address instead.

The IP packet's destination remains PC2's IP address, while the Ethernet frame is addressed to the next-hop device.

This distinction is important for understanding how switching and routing work together.

---

## 9. Practical Understanding

### Practical 1 — Convert Network Speed

Suppose a network connection has a speed of 80 Mbps.

Calculate its theoretical maximum data transfer rate in MB/s.

\[
80 \div 8 = 10\ MB/s
\]

**Answer:** 10 MB/s before protocol overhead and other limitations.

### Practical 2 — Identify Transmission Modes

| Example | Transmission Mode |
|---|---|
| Traditional TV broadcasting | Simplex |
| Walkie-talkie | Half-Duplex |
| Full-duplex Ethernet | Full-Duplex |

### Practical 3 — Identify PDU Names

Use the following table to revise the common PDU names:

| Layer | PDU |
|---|---|
| Application | Data |
| Transport | Segment / Datagram |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Practical 4 — Understand Network Communication

Explain the following scenario in your own words:

PC1 sends data to PC2 through a switch.

Consider:

1. What are the sender and receiver?
2. What is the transmission medium?
3. Which protocol suite supports communication?
4. What does the switch examine to forward an Ethernet frame?
5. Why might PC1 need ARP before sending the frame?

### Practical 5 — Packet Tracer Observation

Create a simple network:

**Required Devices:**

- 2 PCs
- 1 Switch
- Copper Straight-Through cables

### IP Addressing Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | `192.168.1.10` | `255.255.255.0` |
| PC2 | `192.168.1.20` | `255.255.255.0` |

### Steps

1. Open Cisco Packet Tracer.
2. Add two PCs and one switch.
3. Connect both PCs to the switch.
4. Configure their IPv4 addresses.
5. Open Command Prompt on PC1.
6. Run:

```bash
ping 192.168.1.20
```

7. Switch Packet Tracer to Simulation Mode.
8. Generate traffic between the PCs.
9. Observe the PDU as it moves through the network.
10. Open the event details to inspect the protocol information available at each stage.

### Expected Result

PC1 should successfully communicate with PC2.

### Evidence to Save

Capture screenshots showing:

- Completed network topology.
- IP configuration of both PCs.
- Successful ping results.
- Packet Tracer Simulation Mode and event details.

Save these screenshots with the lab documentation for your CCNA portfolio.

---

## Quick Revision

| Topic | Key Point |
|---|---|
| Network Communication | Exchange of data between devices |
| Sender | Device that sends information |
| Receiver | Device that receives information |
| Protocol | Rules governing communication |
| Data | Information processed or transmitted |
| Bit | Smallest unit of digital data |
| Byte | 8 bits |
| Bandwidth | Link capacity |
| Throughput | Actual successful data transfer rate |
| Latency | Time taken for data to travel |
| Jitter | Variation in packet delay |
| Packet Loss | Packets that fail to reach their destination |
| Simplex | One-way communication |
| Half-Duplex | Both directions, one at a time |
| Full-Duplex | Both directions simultaneously |
| PDU | Data unit at a network layer |
| Encapsulation | Adding protocol information |
| Decapsulation | Processing and removing protocol information |

### Important Technical Terms

- **Protocol:** Rules that control network communication.
- **Header:** Control information added before data.
- **Trailer:** Control information added after data.
- **Segment:** Common TCP transport-layer data unit.
- **Datagram:** Common UDP transport-layer data unit.
- **Packet:** Data unit at the Network Layer.
- **Frame:** Data unit at the Data Link Layer.
- **Bits:** Binary values transmitted at the Physical Layer.
- **ARP:** Address Resolution Protocol, used to discover the MAC address associated with an IPv4 address on a local network.
- **TCP/IP:** A suite of protocols used for communication across interconnected networks.

---

## Previous Lesson

[Lesson 04 — Network Devices](04-Network-Devices.md)

## Next Lesson

[Lesson 06 — OSI Model: All 7 Layers](06-OSI-Model-All-7-Layers.md)
