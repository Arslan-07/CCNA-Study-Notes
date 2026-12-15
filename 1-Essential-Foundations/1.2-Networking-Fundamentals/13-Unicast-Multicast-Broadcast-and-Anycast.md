
# LESSON 13 — Unicast, Multicast, Broadcast and Anycast

**Section:** Networking-Fundamentals

---

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define Unicast communication.
- Explain Multicast communication.
- Understand Broadcast communication.
- Define Anycast communication.
- Compare the four communication methods.
- Identify common IPv4 and IPv6 addressing examples.
- Understand the difference between Layer 2 and Layer 3 delivery.
- Explain how switches and routers handle different communication types.
- Identify real-world applications of these communication methods.

---

## 2. What Are Network Communication Types?

Network communication types describe how data is addressed and delivered from a source to one or more intended destinations.

The four important communication methods are:

1. Unicast
2. Multicast
3. Broadcast
4. Anycast

Each method determines which destination or group of destinations should receive the transmitted data.

These methods are important in Ethernet switching, IP routing, network services and application communication.

### Communication Overview

| Communication Type | Basic Delivery Model |
|---|---|
| Unicast | One sender to one destination |
| Multicast | One sender to a selected group |
| Broadcast | One sender to all applicable devices in a broadcast domain |
| Anycast | One sender to one selected destination among multiple systems sharing an address |

---

## 3. Unicast Communication

**Unicast** is a one-to-one communication method.

In Unicast communication, one sender transmits data to one specific destination.

### 3.1 Simple Diagram

```text
       Sender
          |
          |
          v
     Destination
```

### 3.2 Example

A computer sends a request to a web server.

- Source: Client computer
- Destination: Web server
- Communication: One-to-one

### 3.3 Common Uses

- Web browsing.
- SSH connections.
- Remote desktop connections.
- File transfers.
- Direct communication between two devices.
- Client-to-server application communication.

### 3.4 IPv4 Example

```text
Source IP:      192.168.1.10
Destination IP: 192.168.1.20
```

The source sends an IP packet to one specific destination IP address.

### 3.5 How Unicast Works in a LAN

Suppose PC-A sends an Ethernet frame to PC-B.

A switch examines the destination MAC address and uses its MAC address table to determine the appropriate outgoing port.

If the destination MAC address is known, the switch forwards the frame through the associated port rather than flooding it to every port in the VLAN.

### Important Points

- Most normal client-to-server communication uses Unicast.
- A Unicast IP packet has one specific destination IP address.
- Unicast delivery can operate within a LAN or across routed networks.
- The destination MAC address is used for Ethernet frame delivery on the local link.

---

## 4. Multicast Communication

**Multicast** is a one-to-many communication method in which data is sent to a specific group of interested receivers.

Instead of sending separate copies to every receiver individually, the sender transmits data to a multicast group address.

Only devices that have joined the relevant multicast group are intended to receive the multicast traffic.

### 4.1 Simple Diagram

```text
             Sender
                |
        +-------+-------+
        |       |       |
        v       v       v
     Receiver Receiver Receiver
        A       B       C
```

Receiver devices A, B and C are members of the multicast group.

Other devices that have not joined the group are not intended receivers.

### 4.2 Example

An organization streams a live training session to multiple employees using a multicast-capable network.

Interested receivers join the multicast group and receive the stream.

### 4.3 Common Uses

- IPTV.
- Live video distribution.
- Online training distribution within managed networks.
- Routing protocol communication.
- One-to-many data distribution.
- Real-time group communication.

### 4.4 IPv4 Multicast Address Range

IPv4 multicast addresses belong to:

```text
224.0.0.0 to 239.255.255.255
```

This range is represented by the prefix:

```text
224.0.0.0/4
```

It is historically known as Class D addressing.

### Example

```text
239.1.1.1
```

This is an example of an IPv4 multicast group address.

The 239.0.0.0/8 block is reserved for administratively scoped multicast use.

### 4.5 How Multicast Group Membership Works

Multicast receivers can join and leave multicast groups.

Important protocols include:

- **IGMP (Internet Group Management Protocol):** Used by IPv4 hosts and multicast routers to manage multicast group membership.
- **MLD (Multicast Listener Discovery):** Used by IPv6 devices to manage multicast listener membership.

Multicast-capable routers and switches can use group membership information to manage multicast traffic efficiently.

**Important:** Multicast traffic is not automatically delivered to every device in the network. Delivery depends on multicast addressing, group membership and network support.

### 4.6 Multicast vs Broadcast

Multicast traffic is intended for members of a specific group.

Broadcast traffic is intended for all applicable devices within a broadcast domain.

---

## 5. Broadcast Communication

**Broadcast** is a one-to-all communication method within a broadcast domain.

A sender transmits data that is intended for all applicable devices in that broadcast domain.

### 5.1 Simple Diagram

```text
             Sender
                |
       +--------+--------+
       |        |        |
       v        v        v
    Device A Device B Device C
```

All applicable devices in the broadcast domain receive the broadcast frame, although not every device necessarily processes the message.

### 5.2 Example: ARP Request

A computer needs to discover the MAC address associated with an IPv4 address on its local network.

It sends an ARP Request using an Ethernet broadcast frame.

The broadcast destination MAC address is:

```text
FF:FF:FF:FF:FF:FF
```

Devices in the same broadcast domain receive the frame.

The device with the matching IPv4 address can respond with an ARP Reply.

**Important:** If the destination IPv4 address is on a remote network, the sender normally resolves the MAC address of its default gateway rather than broadcasting an ARP request across the remote network.

### 5.3 IPv4 Limited Broadcast Address

```text
255.255.255.255
```

This address is used for a limited broadcast on the local network.

Routers do not forward limited broadcast packets to other networks.

### 5.4 IPv4 Directed Broadcast

An IPv4 directed broadcast targets all hosts in a particular IP subnet.

For example:

```text
Network:   192.168.1.0/24
Broadcast: 192.168.1.255
```

The directed broadcast address is:

```text
192.168.1.255
```

It represents the broadcast address for that particular subnet.

The broadcast address depends on the subnet prefix; it is not always an address ending in `.255`.

### 5.5 Common Uses

- ARP requests.
- Certain local network discovery processes.
- DHCPv4 client messages when a client does not yet have a usable IPv4 address.
- Other local network operations that require broadcast delivery.

### 5.6 Broadcast Domains

A **broadcast domain** is the part of a network in which a Layer 2 broadcast frame can be received.

Routers normally separate broadcast domains.

For example:

```text
        LAN A                       LAN B

   +-------------+              +-------------+
   | PC-A        |              | PC-C        |
   | PC-B        |              | PC-D        |
   +------+------+              +------+------+
          |                            |
          |                            |
       Switch A                     Switch B
          |                            |
          +---------- Router ----------+
```

A normal Layer 2 broadcast from LAN A does not cross the router into LAN B.

### Important Points

- Ethernet broadcast uses destination MAC `FF:FF:FF:FF:FF:FF`.
- IPv4 supports broadcast addressing.
- Routers normally do not forward ordinary Layer 2 broadcast frames.
- IPv4 directed broadcast forwarding is generally disabled by default on Cisco routers for security reasons.

---

## 6. Anycast Communication

**Anycast** is a communication method in which multiple devices or servers use the same destination IP address, and routing directs traffic toward one selected destination.

The selected destination is determined by routing decisions and network policies.

It is commonly described as one-to-nearest, but the selected server is not necessarily geographically closest.

### 6.1 Simple Diagram

```text
                 Client
                    |
                    v
              Network Routing
                    |
             +------+------+
             |             |
             v             v
          Server A      Server B
             |
       Selected Destination
```

Both servers advertise the same service address.

Routing selects one destination according to the available routes and routing policies.

### 6.2 Example: Global DNS Service

A global DNS service may use Anycast so users in different regions can reach different service locations through the same destination IP address.

A user in one region may reach Server A, while a user in another region may reach Server B.

Both servers provide the same service using the shared address.

### 6.3 Common Uses

- Public DNS services.
- Content delivery infrastructure.
- Distributed network services.
- Large-scale service availability.
- Globally distributed service endpoints.

### 6.4 How Anycast Works

1. Multiple service locations configure the same service IP address.
2. Each location advertises a route for that address.
3. Routing protocols distribute route information.
4. Network routing selects a preferred route according to routing metrics and policies.
5. Traffic is forwarded towards the selected destination.

If routing conditions change, the preferred destination may also change.

### Important Points

- Anycast does not mean that every server receives the same packet.
- Routing normally directs traffic toward one selected destination.
- The selected destination is based on routing, not necessarily geographic distance.
- Anycast can improve service availability and distribute traffic across multiple locations.
- Anycast requires careful service design because routing changes may move traffic between service locations.

---

## 7. Comparison of Communication Types

| Feature | Unicast | Multicast | Broadcast | Anycast |
|---|---|---|---|---|
| Communication | One-to-one | One-to-group | One-to-all in a broadcast domain | One-to-selected destination |
| Intended destination | One device or endpoint | Group members | Applicable devices in the domain | One selected member of multiple systems |
| IPv4 support | Yes | Yes | Yes | Used operationally |
| IPv6 support | Yes | Yes | No | Yes |
| Common example | Web browsing | IPTV | ARP request | Public DNS service |
| Main purpose | Direct communication | Efficient group delivery | Local domain-wide delivery | Reach a suitable service location |

### Quick Difference

- **Unicast:** Send to one specific destination.
- **Multicast:** Send to a selected group.
- **Broadcast:** Send to all applicable devices in a broadcast domain.
- **Anycast:** Reach one selected destination among multiple systems sharing an address.

---

## 8. Communication Types in a LAN

Consider a LAN with four computers connected to a switch.

```text
                  Switch
                     |
        +------------+------------+
        |            |            |
        v            v            v
       PC-A         PC-B         PC-C
                      |
                      v
                    PC-D
```

### 8.1 Unicast

PC-A sends data specifically to PC-B.

Only PC-B is the intended destination.

The switch uses its MAC address table to forward a known unicast frame to the appropriate port.

### 8.2 Multicast

PC-A sends data to a multicast group.

Only devices that have joined the relevant group are intended receivers.

A switch with multicast support may use IGMP snooping to control multicast forwarding within a VLAN.

### 8.3 Broadcast

PC-A sends an Ethernet broadcast frame.

All applicable devices in the same broadcast domain receive the frame.

### 8.4 Anycast

Anycast is commonly used across routed networks.

Multiple servers advertise the same IP address, and routing directs the client towards one selected destination.

---

## 9. IPv4 and IPv6 Considerations

IPv4 and IPv6 support different communication addressing methods.

### 9.1 IPv4

IPv4 supports:

- Unicast.
- Multicast.
- Broadcast.

IPv4 uses broadcast for certain local network operations.

IPv4 multicast addresses belong to:

```text
224.0.0.0/4
```

### 9.2 IPv6

IPv6 supports:

- Unicast.
- Multicast.
- Anycast.

IPv6 does not use broadcast addressing.

Instead, IPv6 uses multicast for functions that would otherwise require broadcast communication in IPv4.

### 9.3 Important IPv6 Multicast Addresses

| Address | Purpose |
|---|---|
| FF02::1 | All IPv6 nodes on the local link |
| FF02::2 | All IPv6 routers on the local link |
| FF02::1:FF00:0/104 | Solicited-node multicast address range |

The `FF02` prefix identifies link-local multicast scope.

### 9.4 Solicited-Node Multicast

IPv6 Neighbor Discovery uses solicited-node multicast addresses.

A device uses this multicast mechanism to discover information about another IPv6 neighbor on the local link.

It performs an important role similar to the local address-resolution function provided by ARP in IPv4.

**Important:** IPv6 uses Neighbor Discovery rather than ARP. Neighbor Discovery relies on ICMPv6 messages and multicast addressing.

---

## 10. Practical Network Examples

### Example 1: Accessing a Website

A user opens a website from a browser.

Communication between the client and the web server normally uses Unicast.

### Example 2: Watching an IPTV Stream

A multicast-capable network distributes one stream to multiple interested receivers.

Communication can use Multicast.

### Example 3: Finding a Device's MAC Address

A computer sends an ARP Request to discover the MAC address of another local IPv4 device.

The request uses Broadcast at the Ethernet layer.

### Example 4: Accessing a Global DNS Service

A DNS service may advertise the same IP address from multiple locations.

Routing directs users towards a suitable service location using Anycast.

### Example 5: IPv6 Neighbor Discovery

An IPv6 device uses Neighbor Solicitation messages sent to a solicited-node multicast address to discover a neighbor on the local link.

This is an example of IPv6 multicast communication.

---

## 11. Important Points to Remember

- Unicast means one-to-one communication.
- Multicast means one-to-many communication for a specific group.
- Broadcast means one-to-all communication within a broadcast domain.
- Anycast directs traffic to one selected destination among multiple systems sharing the same address.
- IPv4 supports Unicast, Multicast and Broadcast.
- IPv6 supports Unicast, Multicast and Anycast; it does not support Broadcast.
- IPv4 multicast addresses belong to `224.0.0.0/4`.
- Ethernet broadcast uses `FF:FF:FF:FF:FF:FF`.
- ARP Requests use Ethernet broadcast.
- Multicast receivers generally need to join the relevant multicast group.
- IGMP is used for IPv4 multicast group membership.
- MLD is used for IPv6 multicast listener discovery.
- Anycast is commonly used in distributed services such as DNS.
- Routers normally separate Layer 2 broadcast domains.
- IPv6 Neighbor Discovery uses multicast instead of broadcast.

---

## 12. Knowledge Check

1. What is Unicast communication?
2. What is Multicast communication?
3. What is Broadcast communication?
4. What is Anycast communication?
5. Which communication method is normally used when a client accesses a web server?
6. What is the IPv4 multicast address range?
7. Which destination MAC address is used for an Ethernet broadcast?
8. Which communication method is used by an ARP Request at the Ethernet layer?
9. Does IPv6 support broadcast?
10. What is the purpose of Anycast in global DNS services?
11. What is the difference between Multicast and Broadcast?
12. What is the purpose of IGMP?
13. Which protocol is used by IPv6 to manage multicast listener membership?
14. Why do routers normally separate broadcast domains?
15. What is the purpose of the IPv6 solicited-node multicast address?

---

## 13. Summary

Network communication types describe how data is delivered to destination devices.

- **Unicast:** One sender communicates with one destination.
- **Multicast:** One sender communicates with a specific group of receivers.
- **Broadcast:** One sender communicates with all applicable devices in a broadcast domain.
- **Anycast:** Routing directs traffic towards one selected destination among multiple systems sharing the same address.

IPv4 supports broadcast, while IPv6 uses multicast for the corresponding local communication functions.

Understanding these communication methods is important for learning Ethernet switching, routing, IP addressing, Neighbor Discovery and network services.

**Key Concept:**

The communication type determines the intended destination scope. Understanding that scope helps network engineers interpret packet delivery, switch forwarding and routing behavior.

---

**Previous Lesson:** [Lesson 12 — Network Performance Metrics](12-Network-Performance-Metrics-Bandwidth-Throughput-Latency-Jitter-and-Packet-Loss.md)
