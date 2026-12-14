
# Lesson 11: Encapsulation and Decapsulation

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define encapsulation and decapsulation.
- Understand how data moves through network layers.
- Explain how headers and trailers are added and removed.
- Identify the PDU names at different TCP/IP and OSI layers.
- Understand the role of MAC addresses, IP addresses, and port numbers.
- Follow a basic data transmission example.

---

## 2. What is Encapsulation?

Encapsulation is the process of adding protocol-related information to data as it moves down the network layers on the sending device.

Each layer adds its own control information, usually in the form of a header. The Data Link layer can also add a trailer.

This information helps network devices deliver data to the correct destination.

### Simple Example

Imagine sending a parcel:

1. Put an item inside a box.
2. Add the receiver's address.
3. Attach a shipping label.
4. Send the parcel through the delivery network.

Similarly, networking layers add information to data before transmission.

---

## 3. What is Decapsulation?

Decapsulation is the reverse process of encapsulation.

When data reaches the receiving device, each network layer examines and removes the information added by its corresponding layer.

Eventually, the original application data is delivered to the receiving application.

### Simple Example

When someone receives a parcel:

1. Check the shipping information.
2. Open the packaging.
3. Remove the protective material.
4. Take out the original item.

This is similar to decapsulation.

---

## 4. How Encapsulation Works

Consider a computer sending a message to a web server.

The data moves down the network stack:

1. Application Layer: Creates application data.
2. Transport Layer: Adds a TCP or UDP header.
3. Internet Layer: Adds an IP header.
4. Network Access Layer: Adds a frame header and trailer.
5. Physical transmission: Sends bits through the transmission medium.

### Encapsulation Flow

```text
Application Layer
       |
       v
     Data
       |
       v
Transport Layer
       |
       v
   TCP Segment
       |
       v
Internet Layer
       |
       v
     Packet
       |
       v
Network Access Layer
       |
       v
     Frame
       |
       v
Physical Transmission
       |
       v
      Bits
```

---

## 5. Protocol Data Units (PDUs)

A Protocol Data Unit (PDU) is the name given to data at a particular networking layer.

| OSI Layer | PDU Name |
|---|---|
| Application, Presentation, Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

**Important:** TCP uses the term segment, while UDP uses the term datagram at the Transport layer.

---

## 6. Headers and Trailers

A header contains control information added before the original data.

A trailer contains control information added after the data.

### Common Information

| Layer | Information | Purpose |
|---|---|---|
| Transport | Source and destination ports | Identify application endpoints |
| Network | Source and destination IP addresses | Identify source and destination hosts |
| Data Link | Source and destination MAC addresses | Deliver frames across a local link |
| Data Link | Frame Check Sequence (FCS) | Detect transmission errors |

Not every protocol uses the same header or trailer fields.

---

## 7. Understanding Encapsulation with an Example

Suppose PC-A sends data to a web server.

Example addresses:

**PC-A**
- IP address: 192.168.1.10
- MAC address: AA:AA:AA:AA:AA:AA

**Web Server**
- IP address: 203.0.113.20
- MAC address: BB:BB:BB:BB:BB:BB

Assume the communication uses TCP port 443 on the server.

### Layer-by-Layer Information

**Application Layer**
- Creates application data, such as an HTTPS request.

**Transport Layer**
- Adds TCP information.
- Source port: an example client port, 51500.
- Destination port: 443.

**Internet Layer**
- Adds IP information.
- Source IP: 192.168.1.10.
- Destination IP: 203.0.113.20.

**Data Link Layer**
- Adds Ethernet information.
- Source MAC: the sender's network interface MAC.
- Destination MAC: the next-hop device's MAC.

**Important:** If the web server is on another network, the Ethernet destination MAC is normally the default gateway's MAC, not the remote server's MAC.

The IP destination remains the web server's IP address.

---

## 8. How Decapsulation Works

When the receiving device gets the frame, it processes the information in reverse order.

1. Data Link Layer:
   - Receives and checks the frame.
   - Processes the Ethernet information.
   - Removes the frame header and trailer.

2. Internet Layer:
   - Examines the IP packet.
   - Checks the destination IP address.
   - Processes the IP information.

3. Transport Layer:
   - Processes the TCP or UDP header.
   - Uses the destination port to identify the appropriate application endpoint.

4. Application Layer:
   - Receives the application data.

### Decapsulation Flow

```text
      Bits
       |
       v
Data Link Layer
       |
       v
     Frame
       |
       v
Internet Layer
       |
       v
     Packet
       |
       v
Transport Layer
       |
       v
     Segment
       |
       v
Application Layer
       |
       v
 Application Data
```

---

## 9. Encapsulation vs Decapsulation

| Feature | Encapsulation | Decapsulation |
|---|---|---|
| Direction | Down the sending stack | Up the receiving stack |
| Process | Adds protocol information | Processes and removes protocol information |
| Headers | Added | Examined and removed |
| Trailer | Added where required | Examined and removed |
| Purpose | Prepare data for transmission | Recover and deliver application data |

---

## 10. Why Encapsulation Is Important

Encapsulation provides:

- Logical separation between network layers.
- Addressing information for delivery.
- Port information for application communication.
- Protocol identification and control information.
- Error detection at relevant layers.
- Compatibility between devices using standard protocols.

Without these mechanisms, devices would not have the structured information needed to communicate reliably.

---

## 11. Important Networking Concepts

### Payload

Payload is the actual content carried by a protocol data unit.

For example, an Ethernet frame carries an IP packet as its payload.

### Protocol Header

A header contains information required by a protocol to process and deliver data.

### Frame Trailer

Ethernet commonly uses an FCS field in its frame trailer for error detection.

### Layer Independence

Each layer performs its own responsibilities while relying on services from adjacent layers.

This modular design makes troubleshooting and network design easier.

---

## 12. Practical Verification

You can observe some network information using Windows commands.

### Command 1: Check IP Configuration

```cmd
ipconfig /all
```

This displays:
- IPv4 and IPv6 addresses.
- Subnet mask.
- Default gateway.
- MAC address (Physical Address).
- DNS configuration.

### Command 2: Check Active Connections

```cmd
netstat -ano
```

This displays:
- Local addresses and ports.
- Remote addresses and ports.
- Connection states.
- Process IDs.

### Command 3: Capture Network Traffic

Use Wireshark to inspect packets and protocol headers.

You can observe:
- Ethernet headers.
- IP headers.
- TCP or UDP headers.
- Application protocols.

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
10. Which process occurs when a receiver processes data from the lower layers toward the Application layer?

---

## 14. Summary

- Encapsulation adds protocol information as data moves down the sending network stack.
- Decapsulation processes and removes that information at the receiving device.
- Headers provide addressing and control information.
- Trailers may provide additional information, such as Ethernet error detection.
- PDUs have different names at different layers.
- MAC addresses support local-link delivery.
- IP addresses identify source and destination hosts.
- Port numbers identify application endpoints.

**Key Concept:**

Encapsulation prepares data for network transmission, while decapsulation processes received data and delivers it to the appropriate application.
