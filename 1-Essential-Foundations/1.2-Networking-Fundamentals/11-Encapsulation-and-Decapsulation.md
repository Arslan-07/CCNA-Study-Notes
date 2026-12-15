
# LESSON 11 — Encapsulation and Decapsulation

**Section:** Networking-Fundamentals

---

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define encapsulation and decapsulation.
- Understand how data moves through the network stack.
- Explain how headers and trailers are added and processed.
- Identify Protocol Data Units (PDUs) at different layers.
- Understand the roles of MAC addresses, IP addresses and port numbers during encapsulation.
- Explain how Ethernet frames and IP packets differ.
- Understand why Layer 2 addressing changes when traffic passes through a router.
- Follow a packet's journey from a source device to a destination device.
- Use Wireshark to observe encapsulation in real network traffic.

---

## 2. What Is Encapsulation?

**Encapsulation** is the process of adding protocol-related information to data as it moves down the network stack on the sending device.

Each layer adds information required by its protocol. This information is commonly added in the form of a header. The Data Link layer can also add a trailer.

This information helps network devices process, identify and deliver data correctly.

### Simple Example

Imagine sending a parcel:

1. Put an item inside a package.
2. Add the sender's information.
3. Add the receiver's address.
4. Attach a shipping label.
5. Send the parcel through the delivery network.

Similarly, networking layers add protocol information to data before transmission.

### Why Is Encapsulation Needed?

Different networking layers have different responsibilities.

For example:

- Transport layer information identifies application endpoints.
- Network layer information identifies source and destination IP addresses.
- Data Link layer information supports delivery across a local network link.
- Physical transmission carries the resulting frame as signals over a transmission medium.

Each layer adds information needed by the corresponding networking process.

---

## 3. What Is Decapsulation?

**Decapsulation** is the reverse process of encapsulation.

When data reaches a receiving device, the network stack processes the information added by the corresponding layers.

Each layer examines the relevant protocol information and passes the remaining payload to the next layer.

Eventually, the application receives the data intended for it.

### Simple Example

When someone receives a parcel:

1. Check the delivery information.
2. Open the package.
3. Remove the protective material.
4. Take out the original item.

This is similar to decapsulation.

### Important

Decapsulation does not simply mean removing every header without checking it.

The receiving device uses protocol information to determine how to process the received data and whether it should be passed to the next layer.

---

## 4. How Encapsulation Works

Consider a computer sending application data to a web server.

The data moves down the network stack:

1. **Application Layer:** Creates application data.
2. **Transport Layer:** Adds a TCP or UDP header.
3. **Internet Layer:** Adds an IP header.
4. **Network Access Layer:** Adds a Data Link header and, where required, a trailer.
5. **Physical Transmission:** Transmits the frame as signals representing bits.

### Encapsulation Flow

```text
        APPLICATION LAYER
                |
                v
         Application Data
                |
                v
         TRANSPORT LAYER
                |
                v
       TCP Segment / UDP Datagram
                |
                v
          INTERNET LAYER
                |
                v
             IP Packet
                |
                v
       NETWORK ACCESS LAYER
                |
                v
           Ethernet Frame
                |
                v
        PHYSICAL TRANSMISSION
                |
                v
          Signals / Bits
```

Each layer adds its own protocol information before passing the resulting data to the next lower layer.

---

## 5. Protocol Data Units (PDUs)

A **Protocol Data Unit (PDU)** is the name given to data at a particular networking layer.

The PDU name changes as data moves through the network stack.

### PDU Names

| OSI Layer | PDU Name |
|---|---|
| Application, Presentation, Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Important Transport Layer Difference

- TCP uses the term **Segment**.
- UDP uses the term **Datagram**.

Both are Transport layer PDUs, but their protocol behavior and header structures differ.

### Encapsulation PDU Sequence

```text
Application Data
       |
       v
TCP Segment / UDP Datagram
       |
       v
IP Packet
       |
       v
Ethernet Frame
       |
       v
Bits / Signals
```

**Note:** These are common Ethernet and IP examples. Other technologies and protocols may use different framing and transmission formats.

---

## 6. Headers and Trailers

A **header** contains protocol control information added before the payload.

A **trailer** contains additional information added after the payload.

Different protocols use different header and trailer fields.

### Common Encapsulation Information

| Layer | Information | Purpose |
|---|---|---|
| Transport | Source and destination ports | Identify application endpoints |
| Network | Source and destination IP addresses | Identify source and destination hosts |
| Data Link | Source and destination MAC addresses | Support delivery across a local link |
| Data Link | Frame Check Sequence (FCS) | Detect frame transmission errors |

### Header Example

A simplified representation of encapsulated data:

```text
+-----------------------+
| Transport Header     |
+-----------------------+
| Network Header       |
+-----------------------+
| Data Link Header     |
+-----------------------+
| Application Data     |
+-----------------------+
| Data Link Trailer    |
+-----------------------+
```

This diagram is conceptual. Actual protocol structures have specific field positions and formats.

### Ethernet Frame Structure

A simplified Ethernet frame:

```text
+------------------------+
| Destination MAC        |
+------------------------+
| Source MAC             |
+------------------------+
| Type / Length          |
+------------------------+
| Payload                |
+------------------------+
| Frame Check Sequence   |
+------------------------+
```

The Frame Check Sequence (FCS) is used for error detection. It helps a receiving device identify a frame that may have been corrupted during transmission.

**Important:** FCS detects transmission errors; it does not correct corrupted data.

---

## 7. Understanding Encapsulation with an Example

Suppose PC-A sends data to a web server located on another network.

Example addressing:

### Source PC-A

- IPv4 address: `192.168.1.10`
- MAC address: `AA:AA:AA:AA:AA:AA`

### Destination Web Server

- IPv4 address: `203.0.113.20`
- MAC address: `BB:BB:BB:BB:BB:BB`

Assume the communication uses TCP port `443` on the web server.

The following example assumes:

- PC-A is using IPv4.
- The destination server is on a different network.
- PC-A has a configured default gateway.
- The first-hop gateway has MAC address `CC:CC:CC:CC:CC:CC`.
- The example uses Ethernet on the local link.

### 7.1 Application Layer

The application creates data, such as an HTTPS request.

At this point, the application data is prepared for transport.

### 7.2 Transport Layer

The Transport layer adds TCP information.

Example:

| Field | Value |
|---|---|
| Source Port | 51500 |
| Destination Port | 443 |
| Protocol | TCP |

The source port is an example client-side port. The destination port identifies the web service endpoint.

### 7.3 Internet Layer

The Internet layer adds an IPv4 header.

| Field | Value |
|---|---|
| Source IP | 192.168.1.10 |
| Destination IP | 203.0.113.20 |
| Protocol | TCP |

The destination IP identifies the remote web server.

### 7.4 Data Link Layer

The Data Link layer prepares an Ethernet frame for transmission over the local link.

Because the web server is on another network, PC-A sends the frame to its default gateway.

| Field | Value |
|---|---|
| Source MAC | AA:AA:AA:AA:AA:AA |
| Destination MAC | CC:CC:CC:CC:CC:CC |
| Payload | IP Packet |
| Trailer | FCS |

### Complete Encapsulation Example

```text
+--------------------------------------+
| Ethernet Header                      |
| Source MAC:      AA:AA:AA:AA:AA:AA   |
| Destination MAC: CC:CC:CC:CC:CC:CC   |
+--------------------------------------+
| IPv4 Header                          |
| Source IP:      192.168.1.10         |
| Destination IP: 203.0.113.20         |
+--------------------------------------+
| TCP Header                           |
| Source Port:      51500              |
| Destination Port: 443                |
+--------------------------------------+
| Application Data                     |
+--------------------------------------+
| Ethernet FCS                         |
+--------------------------------------+
```

**Important:** The Ethernet destination MAC address is the default gateway's MAC address, not the remote web server's MAC address.

The IP destination remains the remote web server's IP address.

---

## 8. What Happens When a Router Forwards a Packet?

This is one of the most important concepts in understanding encapsulation.

A router connects different IP networks. When it receives an Ethernet frame, it processes the incoming Data Link information and examines the IP packet.

The router does not normally forward the original Ethernet frame unchanged to the next network.

### Router Forwarding Process

1. The router receives an Ethernet frame.
2. It processes the Ethernet header and trailer.
3. It extracts and examines the IP packet.
4. It checks the destination IP address.
5. It consults its routing table to select the outgoing interface and next hop.
6. It prepares a new Data Link frame for the outgoing link.
7. It forwards the packet using the new frame.

### Example: Two Networks Connected Through a Router

```text
PC-A                  ROUTER                 WEB SERVER
 |                       |                       |
 |                       |                       |
 |---- Ethernet Frame -->|                       |
 |                       |                       |
 |                       |---- New Frame ------->|
 |                       |                       |
```

### Before the Router

| Field | Value |
|---|---|
| Source MAC | PC-A MAC |
| Destination MAC | Router's incoming-interface MAC |
| Source IP | 192.168.1.10 |
| Destination IP | 203.0.113.20 |

### After the Router

Assume the router forwards the packet directly to the destination server on an Ethernet network.

| Field | Value |
|---|---|
| Source MAC | Router's outgoing-interface MAC |
| Destination MAC | Web server MAC |
| Source IP | 192.168.1.10 |
| Destination IP | 203.0.113.20 |

### Key Observation

- Source and destination IP addresses normally remain the same across a routed path.
- Source and destination MAC addresses change when a new Layer 2 frame is created for the next link.
- The router selects the next hop using the destination IP address and its routing table.

**Note:** IP addresses can also be modified by technologies such as Network Address Translation (NAT). The example above assumes no NAT is being performed.

---

## 9. How Decapsulation Works

When the receiving device gets the frame, it processes the information in reverse order.

### Receiving Process

1. **Data Link Layer**
   - Receives the frame.
   - Examines the Ethernet information.
   - Performs frame error detection using FCS where applicable.
   - Processes the frame and passes its payload to the Network layer.

2. **Internet Layer**
   - Examines the IP header.
   - Processes the destination IP information.
   - Passes the payload to the appropriate Transport layer protocol.

3. **Transport Layer**
   - Processes the TCP or UDP header.
   - Uses destination port information to identify the appropriate application endpoint.
   - Performs the protocol's required processing.

4. **Application Layer**
   - Receives the application data.
   - Processes the data according to the application protocol.

### Decapsulation Flow

```text
          RECEIVED FRAME
                 |
                 v
          DATA LINK LAYER
                 |
                 v
             IP Packet
                 |
                 v
           INTERNET LAYER
                 |
                 v
        TCP Segment / UDP Datagram
                 |
                 v
          TRANSPORT LAYER
                 |
                 v
          Application Data
                 |
                 v
          APPLICATION LAYER
                 |
                 v
         Receiving Application
```

**Important:** If the destination MAC address belongs to the receiving router, the router processes the frame and forwards the IP packet. It does not deliver that packet directly to an application running on the remote server.

The final destination host performs the remaining decapsulation needed to deliver the data to its application.

---

## 10. Encapsulation vs Decapsulation

| Feature | Encapsulation | Decapsulation |
|---|---|---|
| Direction | Down the sending stack | Up the receiving stack |
| Process | Adds protocol information | Examines and processes protocol information |
| Headers | Added by sending layers | Processed by receiving layers |
| Trailer | Added where required | Checked and processed where applicable |
| Purpose | Prepare data for transmission | Process received data and deliver it appropriately |
| Location | Sending device | Receiving device |

Routers also perform Layer 2 decapsulation and re-encapsulation when forwarding packets between network links.

---

## 11. Important Networking Concepts

### 11.1 Payload

A **payload** is the data carried by a protocol data unit.

For example, an Ethernet frame carries an IP packet as its payload.

An IP packet carries a TCP segment or UDP datagram as its payload.

### 11.2 Protocol Header

A protocol header contains information required by that protocol to process and deliver data.

Different protocols have different header fields.

### 11.3 Frame Trailer

Ethernet commonly uses a Frame Check Sequence (FCS) field in its frame trailer for error detection.

### 11.4 Layer Independence

Each network layer performs its own responsibilities while relying on services from adjacent layers.

For example:

- The Transport layer handles application endpoint information.
- The Network layer handles logical addressing and routing.
- The Data Link layer handles delivery across a local link.

This modular design allows different networking technologies to work together.

### 11.5 MAC Address vs IP Address During Forwarding

| Address | Main Purpose | Typical Behavior |
|---|---|---|
| MAC Address | Local-link frame delivery | Changes when a router creates a new Layer 2 frame |
| IP Address | Logical source and destination identification | Normally remains end-to-end unless modified, for example, by NAT |
| Port Number | Identifies an application endpoint | Used by the Transport layer |

This distinction is essential when troubleshooting communication between different networks.

---

## 12. Practical Verification

You can inspect some networking information using Windows commands and Wireshark.

### 12.1 Check IP Configuration

Open Command Prompt:

```cmd
ipconfig /all
```

This displays information such as:

- IPv4 and IPv6 addresses.
- Subnet mask or prefix information.
- Default gateway.
- Physical address (MAC address).
- DNS configuration.

**Purpose:** Understand the addressing information used by your device.

### 12.2 Check Active Connections

Run:

```cmd
netstat -ano
```

This displays:

- Local addresses and ports.
- Remote addresses and ports.
- Connection states.
- Process IDs.

**Purpose:** Observe endpoint and connection information.

**Important:** `netstat` does not display complete packet headers or show the full encapsulation process.

### 12.3 Inspect Encapsulation Using Wireshark

Wireshark is a network protocol analyzer that captures and displays network packets.

You can inspect protocol information such as:

- Ethernet headers.
- IPv4 or IPv6 headers.
- TCP or UDP headers.
- Application protocol information.
- Frame length and other packet details.

### Basic Wireshark Observation

1. Open Wireshark.
2. Select the active network interface.
3. Start a packet capture.
4. Generate traffic by visiting a website or using another permitted network service.
5. Stop the capture.
6. Select a packet.
7. Expand the protocol sections in the packet details pane.

Example display filters:

```text
arp
```

Displays ARP packets.

```text
icmp
```

Displays ICMP packets.

```text
tcp
```

Displays TCP packets.

```text
udp
```

Displays UDP packets.

```text
dns
```

Displays DNS packets.

### What to Observe

For an Ethernet and IPv4 TCP packet, examine:

| Protocol Section | Information to Observe |
|---|---|
| Ethernet II | Source and destination MAC addresses |
| Internet Protocol Version 4 | Source and destination IP addresses |
| Transmission Control Protocol | Source and destination ports |
| Application Protocol | Application-level information, when available |

**Note:** Captured traffic can be affected by network interface offloading and capture location. Some packet fields or checksums may appear unusual in a local capture because processing can occur in hardware or later in the network stack.

---

## 13. Knowledge Check

1. What is encapsulation?
2. What is decapsulation?
3. Which layer adds TCP or UDP headers?
4. What is the PDU name at the Network layer?
5. What is the PDU name at the Data Link layer?
6. Which layer uses MAC addresses?
7. What is the purpose of port numbers?
8. What is the purpose of an Ethernet FCS?
9. Does the destination MAC address always belong to the final destination device?
10. What happens to an Ethernet frame when a router forwards a packet to another network?
11. Which address does a router primarily examine when making an IPv4 forwarding decision?
12. Do MAC addresses normally remain unchanged across routed links?
13. Do IP addresses normally remain unchanged across routed links?
14. Which tool can be used to inspect Ethernet, IP and Transport layer headers?

---

## 14. Summary

- Encapsulation adds protocol information as data moves down the sending network stack.
- Decapsulation processes received protocol information as data moves up the receiving stack.
- Headers provide addressing and control information.
- Trailers may provide additional information, such as Ethernet error detection.
- PDUs have different names at different networking layers.
- MAC addresses support local-link frame delivery.
- IP addresses identify logical source and destination hosts.
- Port numbers identify Transport layer application endpoints.
- Routers process incoming frames and create new frames for outgoing links.
- Source and destination MAC addresses normally change across routed links.
- IP addresses normally remain unchanged across routed links unless a mechanism such as NAT modifies them.
- Wireshark can be used to inspect encapsulation and protocol headers.

**Key Concept:**

Encapsulation prepares data for transmission, while decapsulation processes received data and delivers it to the appropriate next layer.

A router does not simply forward the original Ethernet frame unchanged. It processes the incoming frame, makes a forwarding decision using the destination IP address and prepares a new Layer 2 frame for the next link.

---

**Previous Lesson:** [Lesson 10 — Client-Server and Peer-to-Peer Network Models](10-Client-Server-and-Peer-to-Peer-Network-Models.md)

**Next Lesson:** [Lesson 12 — Network Performance Metrics: Bandwidth, Throughput, Latency, Jitter and Packet Loss](12-Network-Performance-Metrics-Bandwidth-Throughput-Latency-Jitter-and-Packet-Loss.md)
