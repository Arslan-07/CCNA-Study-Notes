# Lesson 04 — Network Devices

**Section:** Networking-Fundamentals

## 1. What Are Network Devices?

Network devices are physical hardware devices used to connect computers and other equipment, transfer data, and manage communication within a network.

They help devices communicate with each other, access network resources, and connect to external networks such as the Internet.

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

### Why Are Network Devices Important?

Network devices help organizations and individuals to:

- Connect computers, servers, printers, and other equipment.
- Forward data toward the correct destination.
- Connect different IP networks.
- Provide wired and wireless connectivity.
- Manage network traffic.
- Improve network performance and security.
- Control access to network resources.

Different devices perform different functions. Understanding their roles is essential for designing, configuring, and troubleshooting networks.

---

## 2. Hub

A **Hub** is a basic networking device used to connect multiple Ethernet devices within a LAN.

When a hub receives a signal on one port, it repeats that signal to all its other ports. It does not examine MAC addresses or determine which device should receive the data.

### How Does a Hub Work?

1. PC1 sends an Ethernet signal to the hub.
2. The hub receives the signal.
3. It repeats the signal through all other connected ports.
4. The connected devices receive the signal, but only the intended destination processes the frame.

### Main Characteristics

- Operates at OSI Layer 1 (Physical Layer).
- Does not examine MAC or IP addresses.
- Repeats incoming signals to other ports.
- All connected devices share one collision domain.
- Traditional Ethernet hubs operate in half-duplex mode.
- Does not make intelligent forwarding decisions.

**Important:** Hubs are largely obsolete in modern Ethernet networks because switches provide more efficient communication.

---

## 3. Switch

A **Switch** is a networking device used to connect multiple devices within a LAN.

A traditional Layer 2 switch uses MAC addresses to forward Ethernet frames toward the correct destination port.

### How Does a Switch Work?

Consider two computers connected to the same switch.

1. PC1 sends an Ethernet frame.
2. The switch examines the frame's source MAC address.
3. It learns the source MAC address and associates it with the incoming port.
4. It examines the destination MAC address.
5. If the destination MAC is known, the switch forwards the frame through the associated port.
6. If the destination MAC is unknown, the switch floods the frame out eligible ports in the same VLAN, excluding the incoming port.

### Main Characteristics

- Primarily operates at OSI Layer 2 (Data Link Layer).
- Uses MAC addresses for frame forwarding.
- Maintains a MAC address table, also called a MAC address or forwarding table.
- Each switch port creates a separate collision domain.
- Modern Ethernet switch links commonly operate in full-duplex mode.
- Managed switches can support VLANs and advanced monitoring.
- Layer 3 switches can also perform IP routing.

### Important Terms

**MAC Address Table:** A table that records learned MAC addresses and their associated switch ports and VLAN information.

**Frame:** The data unit used at the Data Link Layer.

**Flooding:** Forwarding a frame through multiple eligible ports when its destination is unknown, or when the frame is a broadcast.

### Types of Switches

| Type | Description |
|---|---|
| Unmanaged Switch | Provides basic connectivity with little or no configuration. |
| Managed Switch | Supports configuration, VLANs, monitoring, and other advanced features. |
| Layer 2 Switch | Primarily forwards Ethernet frames using MAC addresses. |
| Layer 3 Switch | Supports Layer 2 switching and IP routing. |

### Example

In an office, a switch can connect:

- Desktop computers
- Network printers
- Servers
- Wireless access points
- Other network devices

The switch learns device MAC addresses and forwards frames according to its MAC address table.

---

## 4. Router

A **Router** is a networking device that connects different IP networks and forwards packets between them.

It examines the destination IP address and uses its routing table to select the best available route.

### How Does a Router Work?

1. A device sends an IP packet toward another network.
2. The router receives the packet.
3. It examines the destination IP address.
4. It checks its routing table.
5. It selects the best matching route.
6. It forwards the packet through the appropriate outgoing interface or toward the next-hop router.

### Main Characteristics

- Primarily operates at OSI Layer 3 (Network Layer).
- Uses IP addresses for routing decisions.
- Connects different IP networks.
- Maintains a routing table.
- Supports static and dynamic routing.
- Can provide NAT and DHCP services, depending on its configuration and capabilities.

### Important Terms

**Routing Table:** A collection of network routes used by a router to determine where to forward packets.

**Static Routing:** Routes manually configured by a network administrator.

**Dynamic Routing:** Routers learn and exchange routing information through routing protocols.

**Default Gateway:** The next-hop device a host uses to reach destinations outside its local IP subnet.

### Example

A company may have two separate networks:

- Administration: `192.168.10.0/24`
- IT Department: `192.168.20.0/24`

A router or Layer 3 device can route traffic between these networks when the appropriate interfaces, routes, and policies are configured.

---

## 5. Hub vs Switch vs Router

These three devices perform different networking functions.

| Feature | Hub | Switch | Router |
|---|---|---|---|
| OSI Layer | Layer 1 | Primarily Layer 2 | Primarily Layer 3 |
| Address Used | None | MAC Address | IP Address |
| Data Unit | Bits/signals | Frames | Packets |
| Main Purpose | Repeat signals | Forward LAN frames | Connect IP networks |
| Forwarding | Repeats to other ports | Uses MAC table | Uses routing table |
| Collision Domain | One shared domain | Separate per port | Separate per interface/segment |
| Modern Usage | Mostly obsolete | Very common | Very common |

### Easy Way to Remember

- **Hub:** Repeats signals to everyone.
- **Switch:** Forwards frames using MAC addresses.
- **Router:** Forwards packets between IP networks using routing information.

### Important Collision Domain Note

A traditional hub creates one shared collision domain. Each switch port separates collision domains.

Modern full-duplex Ethernet links do not experience normal Ethernet collisions. A router interface also separates network segments and their collision domains.

---

## 6. Bridge

A **Bridge** is a networking device that connects LAN segments and filters Ethernet traffic using MAC addresses.

It learns which MAC addresses are reachable through its ports and makes forwarding decisions based on the destination address.

### How Does a Bridge Work?

1. It receives an Ethernet frame.
2. It learns the source MAC address and the segment or port where it was received.
3. It examines the destination MAC address.
4. If the destination is on the same segment, it filters the frame rather than forwarding it to another segment.
5. If the destination is on another segment, it forwards the frame toward that segment.
6. If the destination is unknown, it may flood the frame to other eligible segments.

### Main Characteristics

- Operates at OSI Layer 2.
- Uses MAC addresses.
- Separates collision domains.
- Can reduce unnecessary traffic between segments.
- Does not normally separate broadcast domains.
- Traditional bridges have largely been replaced by switches.

**Example:** A bridge can connect two Ethernet LAN segments and filter traffic that does not need to cross between them.

### Bridge vs Switch

A switch performs the same general Layer 2 bridging function but typically provides many ports and more advanced features. In this sense, a modern Layer 2 switch is essentially a multiport bridge.

---

## 7. Repeater

A **Repeater** is a networking device that regenerates or retimes signals to extend the physical communication distance.

Signals can become weaker or distorted as they travel through a transmission medium. A repeater helps restore the signal for the next part of the connection.

### How Does a Repeater Work?

1. It receives a signal.
2. It regenerates or retimes the signal.
3. It sends the restored signal toward the next network segment.

### Main Characteristics

- Operates at OSI Layer 1.
- Does not make MAC-address or IP-routing decisions.
- Does not filter traffic based on destination addresses.
- Extends the physical communication distance.
- Does not create a separate IP network.

**Example:** A suitable repeater or Ethernet extender can extend a physical connection where the supported cable technology and distance limitations require it.

**Important:** Traditional Ethernet repeaters are uncommon in modern switched networks. Wireless repeaters also exist and are used to extend Wi-Fi coverage, although their operation differs from a basic Layer 1 Ethernet repeater.

---

## 8. Wireless Access Point (AP)

A **Wireless Access Point (AP)** is a networking device that allows wireless devices to connect to a wired LAN through Wi-Fi.

It provides wireless network access to devices such as laptops, smartphones, and tablets.

### How Does an Access Point Work?

1. The AP connects to a wired network, commonly through a switch.
2. It provides a wireless network identified by an SSID.
3. A wireless device discovers and connects to the network.
4. The AP bridges wireless traffic into the wired LAN.
5. Traffic can then reach other devices or external networks according to the network configuration.

### Main Characteristics

- Commonly performs Layer 2 bridging between wireless and wired networks.
- Uses IEEE 802.11 Wi-Fi standards.
- Provides wireless connectivity.
- Uses an SSID to identify a wireless network.
- Supports wireless security mechanisms such as WPA2 and WPA3.
- May support multiple SSIDs and VLAN mapping, depending on the model and configuration.

### Important Difference: Access Point vs Wireless Router

| Access Point | Wireless Router |
|---|---|
| Provides Wi-Fi access to an existing network. | Commonly combines routing and Wi-Fi functions. |
| Usually bridges wireless clients into a LAN. | Can connect the LAN to external IP networks. |
| May depend on a separate router or firewall for Internet access. | Often includes a built-in router, switch, and AP. |

**Example:** An office can use a dedicated access point connected to a switch to provide Wi-Fi coverage to employees.

---

## 9. Modem

A **Modem** is a communication device that adapts data signals for transmission over a service provider's access network.

The word *Modem* comes from **Modulator and Demodulator**.

Traditional modems modulate and demodulate signals to communicate over specific transmission technologies.

### How Does a Modem Work?

The exact process depends on the access technology. In a traditional modem connection:

1. It receives data from customer equipment.
2. It converts or modulates the data into signals suitable for the transmission medium.
3. It communicates with the service provider's network.
4. It performs the reverse process for incoming data.

### Common Access Technologies

- **DSL:** Uses telephone-line infrastructure.
- **Cable:** Uses cable television network infrastructure.
- **Cellular:** Uses a mobile operator's wireless network.
- **Fiber:** Commonly uses an Optical Network Terminal (ONT) at the customer premises.

### Modem vs ONT vs Router

| Device | Main Function |
|---|---|
| Modem | Provides an interface to a modem-based ISP access technology. |
| ONT | Terminates the optical fiber connection and provides customer-side network interfaces. |
| Router | Connects IP networks and forwards packets between them. |

Some ISP-provided devices combine several functions, such as an ONT or modem, router, Ethernet switch, and wireless access point.

**Important:** A fiber ONT is not simply a traditional DSL or cable modem. It terminates an optical access connection and converts it into customer-side interfaces.

---

## 10. Firewall

A **Firewall** is a network security device or software system that monitors and controls network traffic according to configured security policies.

It helps protect systems and networks from unauthorized access and unwanted traffic.

### How Does a Firewall Work?

1. Network traffic reaches the firewall.
2. The firewall examines the traffic according to its capabilities.
3. It checks relevant information such as source and destination IP addresses, ports, protocols, and connection state.
4. It compares the traffic against configured security rules.
5. It allows, blocks, or otherwise handles the traffic according to the security policy.

### Main Characteristics

- Controls incoming and outgoing traffic.
- Applies security policies and rules.
- Can restrict unauthorized connections.
- Helps protect internal networks.
- Can inspect traffic at different layers, depending on the firewall type.
- May provide logging, NAT, VPN, intrusion prevention, and other features.

### Types of Firewalls

| Type | Main Function |
|---|---|
| Packet Filtering Firewall | Filters traffic using packet-header information such as IP addresses and ports. |
| Stateful Firewall | Tracks connection state and makes decisions based on connection information. |
| Proxy Firewall | Acts as an intermediary between clients and destination services. |
| Next-Generation Firewall (NGFW) | Adds advanced inspection and security capabilities, which may include application awareness and intrusion prevention. |

### Example

A company firewall may:

- Allow employees to access approved Internet services.
- Block unauthorized incoming connections.
- Restrict access to specific applications.
- Record security events for monitoring.

**Important:** A firewall does not have one fixed OSI layer. Its operating layer depends on its technology and inspection features.

---

## 11. Gateway

A **Gateway** is a device or system that acts as an entry or exit point between networks or systems.

Depending on its purpose, a gateway may route traffic, translate protocols, or connect systems that use different communication technologies.

### How Does a Gateway Work?

1. Data reaches the gateway.
2. The gateway examines where the data needs to go.
3. It performs the required forwarding or translation function.
4. It sends the data toward the destination.

### Main Characteristics

- Connects networks or systems.
- May translate between different protocols or architectures.
- Can operate across multiple OSI layers.
- Its exact function depends on the type of gateway.

### What Is a Default Gateway?

A **Default Gateway** is the next-hop device a host uses when it needs to send traffic outside its local IP subnet and has no more specific route for that destination.

### Example

A PC has the following IPv4 configuration:

| Setting | Value |
|---|---|
| IP Address | `192.168.1.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.1.1` |

Suppose the PC needs to communicate with `8.8.8.8`.

1. The PC determines that `8.8.8.8` is outside its local subnet.
2. It sends the packet toward its configured default gateway.
3. The gateway forwards the packet according to its routing table.

### Important Difference

- Not every gateway is a router.
- Not every router performs protocol translation.
- In everyday IP networking, a host's default gateway is usually a router or Layer 3 switch.
- A default gateway is a host's next hop, not necessarily the final destination of its traffic.

---

## 12. Complete Network Architecture Example

Let's understand how different network devices can work together in a small office.

### Office Requirements

- 10 Desktop Computers
- 2 Laptops
- 1 Network Printer
- 1 Server
- 1 Switch
- 1 Router or Firewall/Router
- 1 Wireless Access Point
- 1 Firewall (if separate)
- 1 ISP Modem or ONT

### Simplified Network Architecture

```text
                 INTERNET
                     |
                 ISP NETWORK
                     |
                 MODEM / ONT
                     |
              FIREWALL / ROUTER
                     |
                   SWITCH
              _______|_______
             |       |       |
            PCs    Server  Printer
                     |
                    AP
                     |
               Wi-Fi Laptops
```

This is a simplified logical example. A real network may use separate firewall and router devices, or one appliance may perform both functions.

### How Does This Network Work?

1. The ISP provides external network connectivity.
2. The modem or ONT terminates the ISP access connection.
3. The firewall applies security policies to permitted and blocked traffic.
4. The router or Layer 3 gateway forwards packets between the office LAN and external IP networks.
5. The switch connects computers, the server, printer, and access point.
6. The access point provides wireless connectivity to laptops.
7. Devices communicate using their IP configuration and the network's switching, routing, and security rules.

### Example IP Addressing Plan

For this simplified example, assume the LAN uses the `192.168.1.0/24` subnet and the router/firewall provides the default gateway.

| Device | IP Address |
|---|---|
| Router / LAN Gateway | `192.168.1.1` |
| Server | `192.168.1.10` |
| Printer | `192.168.1.20` |
| PC-01 | `192.168.1.101` |
| PC-02 | `192.168.1.102` |
| Laptop-01 | `192.168.1.111` |
| Laptop-02 | `192.168.1.112` |

**Subnet Mask:** `255.255.255.0`

**Default Gateway:** `192.168.1.1`

**Important:** If a separate firewall is configured as the LAN's Layer 3 gateway, its LAN interface address may be the default gateway instead. The correct address depends on the actual network design.

### Network Engineer's Responsibilities

A network engineer may be responsible for:

- Selecting suitable network devices.
- Installing and connecting switches, routers, and access points.
- Configuring IP addressing.
- Configuring VLANs and routing.
- Setting up wireless access.
- Configuring firewall policies.
- Testing network connectivity.
- Troubleshooting network problems.
- Maintaining network diagrams and documentation.

---

## 13. Quick Revision Table

| Device | Main Function | Typical OSI Layer |
|---|---|---|
| Hub | Repeats signals to other ports | Layer 1 |
| Switch | Forwards Ethernet frames using MAC addresses | Layer 2 |
| Router | Routes packets using IP addresses | Layer 3 |
| Bridge | Connects and filters LAN segments | Layer 2 |
| Repeater | Regenerates or retimes signals | Layer 1 |
| Access Point | Provides wireless access and bridges Wi-Fi to LAN | Commonly Layer 2 |
| Modem | Adapts signals for an ISP access technology | Depends on technology |
| ONT | Terminates an optical access connection | Depends on service/interface |
| Firewall | Controls traffic according to security policies | Depends on type |
| Gateway | Connects or translates between networks or systems | Depends on function |

### Important Technical Terms

- **MAC Address:** A link-layer address used for local network delivery.
- **IP Address:** A logical address used to identify an interface within an IP network.
- **Frame:** The data unit at the Data Link Layer.
- **Packet:** The data unit at the Network Layer.
- **Routing:** Selecting a path or next hop for IP packets.
- **SSID:** The name used to identify a wireless network.
- **Firewall Rule:** A condition used to allow, block, or handle network traffic.
- **ISP:** Internet Service Provider.
- **ONT:** Optical Network Terminal.
- **Collision Domain:** A network segment in which Ethernet collisions could occur on shared half-duplex media.

---

## Previous Lesson

[Lesson 03 — Network Topologies](03-Network-Topologies.md)

## Next Lesson

[Lesson 05 — Network Communication Fundamentals](05-Network-Communication-Fundamentals.md)
