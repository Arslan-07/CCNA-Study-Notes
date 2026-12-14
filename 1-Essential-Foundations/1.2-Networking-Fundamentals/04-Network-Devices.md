
# Lesson 04 — Network Devices

## 1. What are Network Devices?

Network devices are hardware devices used to connect computers and other devices, transfer data, and manage communication within a network.

They help devices communicate with each other and access local or external networks.

### Common Network Devices

- Hub
- Switch
- Router
- Bridge
- Repeater
- Wireless Access Point (AP)
- Modem
- Firewall
- Gateway

### Why are Network Devices Important?

- Connect computers and other devices.
- Forward data to the correct destination.
- Connect different networks.
- Provide wireless connectivity.
- Improve network performance and security.
- Control and manage network traffic.

---

## 2. Hub

A Hub is a basic networking device used to connect multiple computers in a LAN.

It receives data from one port and sends it to all other ports, except the port from which it received the data.

### How Does a Hub Work?

1. PC1 sends data to the Hub.
2. The Hub receives the data.
3. It forwards the data to all connected devices.
4. Only the intended device processes the data.

### Main Characteristics

- Works at OSI Layer 1 (Physical Layer).
- Does not check MAC addresses.
- Sends data to all connected ports.
- Creates one shared collision domain.
- Usually operates in half-duplex mode.
- Does not manage network traffic intelligently.

**Important:** Hubs are mostly outdated and have been replaced by switches in modern networks.

---

## 3. Switch

A Switch is a networking device used to connect multiple devices within a LAN.

It uses MAC addresses to forward Ethernet frames to the correct destination port.

### How Does a Switch Work?

1. PC1 sends an Ethernet frame to the switch.
2. The switch reads the source MAC address.
3. It learns which port is connected to that MAC address.
4. It checks the destination MAC address.
5. It forwards the frame through the correct port if the destination is known.

### Main Characteristics

- Primarily works at OSI Layer 2 (Data Link Layer).
- Uses a MAC address table.
- Forwards frames based on MAC addresses.
- Each switch port is a separate collision domain.
- Supports full-duplex communication on modern Ethernet links.
- Can support VLANs on managed models.

### Important Terms

**MAC Address Table:** A table that stores learned MAC addresses and their associated switch ports.

**Frame:** The data unit used at the Data Link Layer.

**Flooding:** Sending a frame out multiple ports when the destination MAC address is unknown, or when it is a broadcast.

### Types of Switches

- **Unmanaged Switch:** Works with basic automatic configuration.
- **Managed Switch:** Supports VLANs, monitoring, and advanced configuration.
- **Layer 3 Switch:** Can also perform IP routing.

---

## 4. Router

A Router is a networking device that connects different IP networks and forwards packets between them.

It uses destination IP addresses and its routing table to select the next hop or outgoing interface.

### How Does a Router Work?

1. A device sends an IP packet toward another network.
2. The router receives the packet.
3. It checks the destination IP address.
4. It searches its routing table.
5. It selects the best available route.
6. It forwards the packet toward the destination.

### Main Characteristics

- Primarily works at OSI Layer 3 (Network Layer).
- Uses IP addresses.
- Connects different IP networks.
- Maintains a routing table.
- Can use static or dynamic routing.
- Can provide NAT and DHCP services, depending on configuration.

### Important Terms

- **Routing Table:** Contains network routes used to forward packets.
- **Static Routing:** Routes configured manually by an administrator.
- **Dynamic Routing:** Routers learn and update routes through routing protocols.
- **Default Gateway:** The router or Layer 3 device a host uses to reach destinations outside its local subnet.

---

## 5. Hub vs Switch vs Router

These three devices perform different networking functions.

| Feature | Hub | Switch | Router |
|---|---|---|---|
| OSI Layer | Layer 1 | Layer 2 | Layer 3 |
| Address Used | None | MAC Address | IP Address |
| Data Unit | Bits | Frames | Packets |
| Main Purpose | Connect devices | Forward LAN frames | Connect IP networks |
| Forwarding | All other ports | Based on MAC table | Based on routing table |
| Collision Domain | One shared | Separate per port | Separate per interface/network segment |
| Modern Usage | Outdated | Very common | Very common |

### Easy Way to Remember

- **Hub:** Sends data to everyone.
- **Switch:** Sends frames using MAC addresses.
- **Router:** Routes packets using IP addresses.

---

## 6. Bridge

A Bridge is a networking device that connects two LAN segments and filters traffic using MAC addresses.

It helps control unnecessary traffic between network segments.

### How Does a Bridge Work?

1. It receives an Ethernet frame.
2. It checks the source MAC address and learns its location.
3. It checks the destination MAC address.
4. It forwards or filters the frame based on the destination.

### Main Characteristics

- Works at OSI Layer 2.
- Uses MAC addresses.
- Separates collision domains.
- Can reduce unnecessary traffic between segments.
- Traditional bridges are mostly replaced by switches.

**Example:** A bridge connects two separate LAN segments so that traffic does not need to cross between them unnecessarily.

---

## 7. Repeater

A Repeater is a networking device that regenerates or retimes signals to extend the communication distance.

Signals can become weaker over long distances. A repeater helps restore the signal so it can travel farther.

### How Does a Repeater Work?

1. It receives a weakened signal.
2. It regenerates or retimes the signal.
3. It sends the restored signal toward the next section of the network.

### Main Characteristics

- Works at OSI Layer 1.
- Does not understand MAC or IP addresses.
- Does not make routing decisions.
- Extends the physical communication distance.

**Example:** A repeater can help extend a network connection beyond the normal reach of a cable segment, when supported by the Ethernet technology.

---

## 8. Wireless Access Point (AP)

A Wireless Access Point is a networking device that allows wireless devices to connect to a wired LAN through Wi-Fi.

It provides wireless network access to devices such as laptops, smartphones, and tablets.

### How Does an AP Work?

1. The AP connects to a wired network, usually through a switch.
2. It broadcasts a wireless network name (SSID).
3. A wireless device connects to the AP.
4. The AP bridges wireless traffic into the wired LAN.

### Main Characteristics

- Commonly works at OSI Layer 2.
- Uses Wi-Fi standards such as IEEE 802.11.
- Provides wireless connectivity.
- Uses SSID to identify a wireless network.
- Supports wireless security such as WPA2 and WPA3.

### Important Difference

- **Access Point:** Provides Wi-Fi access to an existing network.
- **Wireless Router:** Commonly combines a router, switch, and wireless access point in one device.

---

## 9. Modem

A Modem is a device that converts signals or adapts data transmission for communication over an Internet Service Provider's access network.

The word Modem comes from **Modulator and Demodulator**.

### How Does a Modem Work?

1. It receives data from the home or office network.
2. It adapts or modulates the signal for transmission over the access medium.
3. It sends data through the ISP connection.
4. It performs the reverse process for incoming data.

### Main Characteristics

- Connects customer equipment to an ISP access service.
- Technology depends on the connection type.
- May use DSL, cable, or cellular technology.
- Fiber connections often use an ONT (Optical Network Terminal) instead of a traditional modem.

### Modem vs Router

- **Modem or ONT:** Provides the ISP access connection.
- **Router:** Connects and routes traffic between IP networks.

Some ISP devices combine modem/ONT, router, switch, and Wi-Fi functions.

---

## 10. Firewall

A Firewall is a network security device or software that monitors and controls network traffic according to security rules.

It helps protect networks from unauthorized access and unwanted traffic.

### How Does a Firewall Work?

1. Network traffic reaches the firewall.
2. The firewall checks the configured security rules.
3. It examines information such as IP addresses, ports, protocols, and connection state.
4. It allows or blocks traffic according to its policy.

### Main Characteristics

- Controls incoming and outgoing traffic.
- Uses security policies and rules.
- Can block unauthorized connections.
- Helps protect internal networks.
- Can inspect traffic at different layers, depending on firewall type.

### Types of Firewalls

- Packet Filtering Firewall
- Stateful Firewall
- Proxy Firewall
- Next-Generation Firewall (NGFW)

**Example:** A company firewall may allow employees to access approved websites while blocking unauthorized incoming connections.

---

## 11. Gateway

A Gateway is a device or system that connects different networks or systems and can translate between different communication protocols or architectures.

It acts as an entry or exit point between networks.

### How Does a Gateway Work?

1. Data reaches the gateway.
2. The gateway checks where the data needs to go.
3. It may route or translate the data.
4. It forwards the data toward the destination.

### Main Characteristics

- Connects different networks or systems.
- May translate between protocols.
- Can operate across multiple OSI layers.
- Its exact function depends on the type of gateway.

### Default Gateway

A Default Gateway is the next-hop device a host uses when sending traffic outside its local IP subnet.

**Example:**

A PC has:

- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

When the PC communicates with `8.8.8.8`, it sends the traffic to its default gateway.

### Important Difference

Not every gateway is a router, and not every router performs protocol translation. In everyday IP networking, the default gateway is usually a router or Layer 3 switch.

---

## 12. Complete Network Architecture Example

Let's understand how different network devices work together in a small office.

### Office Requirements

- 10 Desktop Computers
- 2 Laptops
- 1 Network Printer
- 1 Server
- 1 Switch
- 1 Router
- 1 Wireless Access Point
- 1 Firewall
- 1 ISP Modem or ONT

### How Does This Network Work?

1. ISP provides Internet connectivity.
2. Modem or ONT provides the ISP access connection.
3. Firewall checks and controls network traffic.
4. Router connects the office LAN to external IP networks.
5. Switch connects desktop computers, printer, and server.
6. Wireless Access Point provides Wi-Fi for laptops.
7. All connected devices communicate through the network according to their IP addressing and security configuration.

### Example IP Addressing Plan

| Device | IP Address |
|---|---|
| Router LAN | 192.168.1.1 |
| Server | 192.168.1.10 |
| Printer | 192.168.1.20 |
| PC-01 | 192.168.1.101 |
| PC-02 | 192.168.1.102 |
| Laptop-01 | 192.168.1.111 |
| Laptop-02 | 192.168.1.112 |

**Subnet Mask:** `255.255.255.0`

**Default Gateway:** `192.168.1.1`

**Note:** This is a simplified example. In a real enterprise network, the firewall and router may be separate devices or combined into one security appliance.

### Network Engineer's Responsibilities

- Select suitable network devices.
- Configure switches and routers.
- Configure IP addressing.
- Set up wireless access points.
- Configure firewall policies.
- Test network connectivity.
- Troubleshoot network problems.
- Maintain network documentation.

---

## 13. Quick Revision Table

| Device | Main Function | OSI Layer |
|---|---|---|
| Hub | Sends signals to all ports | Layer 1 |
| Switch | Forwards frames using MAC | Layer 2 |
| Router | Routes packets using IP | Layer 3 |
| Bridge | Connects LAN segments | Layer 2 |
| Repeater | Regenerates signals | Layer 1 |
| Access Point | Provides Wi-Fi access | Layer 2 |
| Modem | Adapts signals for ISP access | Depends on technology |
| Firewall | Controls network traffic | Depends on type |
| Gateway | Connects different systems/networks | Depends on function |

### Important Technical Terms

- **MAC Address:** Hardware-level network address used for local Ethernet delivery.
- **IP Address:** Logical address used for communication across IP networks.
- **Frame:** Data unit at the Data Link Layer.
- **Packet:** Data unit at the Network Layer.
- **Routing:** Selecting a path for IP packets.
- **SSID:** Name of a wireless network.
- **Firewall Rule:** A security condition that allows or blocks traffic.
- **ISP:** Internet Service Provider.

---

## Lesson 19 — Practical Understanding

Before moving to the next lesson, make sure you can explain these points:

1. Why is a switch better than a hub?
2. What is the difference between a switch and a router?
3. Why does a router use IP addresses?
4. What is the purpose of a repeater?
5. How does an Access Point provide Wi-Fi?
6. What is the difference between a modem and a router?
7. What does a firewall do?
8. What is a default gateway?
