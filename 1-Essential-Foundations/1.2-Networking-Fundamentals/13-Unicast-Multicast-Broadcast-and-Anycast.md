
# Lesson 13: Unicast, Multicast, Broadcast and Anycast

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define Unicast communication.
- Explain Multicast communication.
- Understand Broadcast communication.
- Define Anycast communication.
- Compare the four communication methods.
- Identify common IPv4 and IPv6 examples.
- Understand where these methods are used in real networks.

---

## 2. What Are Network Communication Types?

Network communication types describe how data is delivered from a source to one or more destinations.

The four important communication methods are:

1. Unicast
2. Multicast
3. Broadcast
4. Anycast

Each method determines which devices are intended to receive transmitted data.

---

## 3. Unicast Communication

Unicast is a one-to-one communication method.

In Unicast communication, one sender transmits data to one specific destination.

### Simple Diagram

```text
       Sender
          |
          |
          v
     Destination
```

### Example

A computer sends a request to a web server.

- Source: Client computer
- Destination: Web server
- Communication: One-to-one

### Common Uses

- Web browsing.
- SSH connections.
- Remote desktop connections.
- File transfers.
- Direct communication between two devices.

### IPv4 Example

```text
Source IP:      192.168.1.10
Destination IP: 192.168.1.20
```

The source sends a packet to one specific destination IP address.

### Important Point

Most normal communication between a client and a server uses Unicast.

---

## 4. Multicast Communication

Multicast is a one-to-many communication method in which data is sent to a specific group of interested receivers.

Instead of sending separate copies to every receiver individually, the sender transmits to a multicast group.

Only devices that have joined the relevant multicast group are intended to receive the traffic.

### Simple Diagram

```text
             Sender
                |
        +-------+-------+
        |       |       |
        v       v       v
     Receiver Receiver Receiver
        A       B       C
```

### Example

An organization streams a live training session to multiple employees using a multicast-capable network.

Interested receivers join the multicast group and receive the stream.

### Common Uses

- IPTV.
- Live video distribution.
- Online training distribution within managed networks.
- Routing protocol communication.
- One-to-many data distribution.

### IPv4 Multicast Address Range

IPv4 multicast addresses belong to:

```text
224.0.0.0 to 239.255.255.255
```

This range is also known as Class D.

### Example

```text
239.1.1.1
```

This is an example of an IPv4 multicast group address.

### Important Point

Multicast is not the same as Broadcast.

Multicast traffic is intended for members of a particular group, while Broadcast traffic is intended for all applicable devices in a broadcast domain.

---

## 5. Broadcast Communication

Broadcast is a one-to-all communication method within a broadcast domain.

A sender transmits data that is intended for all applicable devices in that broadcast domain.

### Simple Diagram

```text
             Sender
                |
       +--------+--------+
       |        |        |
       v        v        v
    Device A Device B Device C
```

All devices in the relevant broadcast domain receive the broadcast frame, although not every device necessarily processes the message.

### Example

A computer uses an ARP request to discover the MAC address associated with an IPv4 address on its local network.

The ARP request is sent as an Ethernet broadcast frame.

### IPv4 Limited Broadcast Address

```text
255.255.255.255
```

This address is used for a limited broadcast on the local network.

### Directed Broadcast

An IPv4 directed broadcast targets all hosts in a particular IP subnet.

For example, for:

```text
Network: 192.168.1.0/24
Broadcast: 192.168.1.255
```

The directed broadcast address is:

```text
192.168.1.255
```

### Common Uses

- ARP requests.
- Certain local network discovery processes.
- DHCPv4 client messages when a client does not yet have a usable IP address.

### Important Point

Routers normally do not forward ordinary Layer 2 broadcast frames between separate LAN segments.

IPv4 directed broadcast forwarding is generally disabled by default on Cisco routers for security reasons.

---

## 6. Anycast Communication

Anycast is a one-to-nearest or best-destination communication method.

Multiple devices or servers are configured to use the same destination IP address, and routing directs traffic toward the best available destination according to routing decisions.

The selected destination is not necessarily the geographically closest server. Routing metrics and network policies determine the preferred path.

### Simple Diagram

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

The diagram shows that the network selects one suitable destination from multiple systems advertising the same address.

### Example

A global DNS service may use Anycast so users in different regions can reach different service locations through the same destination IP address.

### Common Uses

- Public DNS services.
- Content delivery infrastructure.
- Distributed network services.
- Large-scale service availability.

### Important Point

Anycast does not mean that all servers receive the same packet.

Routing generally directs a packet toward one selected destination.

---

## 7. Comparison of Communication Types

| Feature | Unicast | Multicast | Broadcast | Anycast |
|---|---|---|---|---|
| Communication | One-to-one | One-to-many group | One-to-all in a broadcast domain | One-to-nearest or best destination |
| Destination | One device | Group of receivers | All applicable devices in a domain | One selected member of a group of destinations |
| Common example | Web browsing | IPTV | ARP request | Public DNS service |
| IPv4 addressing | Unicast address | Class D range | Broadcast address | Shared unicast address advertised from multiple locations |

---

## 8. Unicast, Multicast and Broadcast in a LAN

Consider a LAN with four computers connected to a switch.

```text
                 Switch
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
      PC-A        PC-B        PC-C
                    |
                    v
                  PC-D
```

### Unicast

PC-A sends data specifically to PC-B.

Only PC-B is the intended destination.

### Multicast

PC-A sends data to a multicast group.

Only devices that are members of that group are intended receivers.

### Broadcast

PC-A sends a broadcast frame.

All applicable devices in the same broadcast domain receive the frame.

### Anycast

Anycast is commonly used across routed networks. Multiple servers advertise the same IP address, and routing directs the client toward one selected server.

---

## 9. IPv4 and IPv6 Considerations

### IPv4

IPv4 supports:

- Unicast.
- Multicast.
- Broadcast.

IPv4 uses broadcast for certain local network operations.

### IPv6

IPv6 supports:

- Unicast.
- Multicast.
- Anycast.

IPv6 does not use broadcast addressing.

Instead, IPv6 uses multicast for functions that would otherwise require broadcast communication in IPv4.

### Important IPv6 Multicast Addresses

| Address | Purpose |
|---|---|
| FF02::1 | All IPv6 nodes on the local link |
| FF02::2 | All IPv6 routers on the local link |
| FF02::1:FF00:0/104 | Solicited-node multicast address range |

---

## 10. Practical Network Examples

### Example 1: Accessing a Website

A user opens a website from a browser.

Communication between the client and the web server normally uses Unicast.

### Example 2: Watching an IPTV Stream

A multicast-capable network distributes one stream to multiple interested receivers.

Communication can use Multicast.

### Example 3: Finding a Device's MAC Address

A computer sends an ARP request to discover the MAC address of another local IPv4 device.

The request uses Broadcast at the Ethernet layer.

### Example 4: Accessing a Global DNS Service

A DNS service may advertise the same IP address from multiple locations.

Routing directs users toward a suitable service location using Anycast.

---

## 11. Important Points to Remember

- Unicast means one-to-one communication.
- Multicast means one-to-many communication for a specific group.
- Broadcast means one-to-all communication within a broadcast domain.
- Anycast directs traffic to one selected destination among multiple systems using the same address.
- IPv4 supports broadcast; IPv6 does not.
- IPv4 multicast addresses belong to 224.0.0.0 through 239.255.255.255.
- ARP requests use Ethernet broadcast.
- Multicast receivers generally need to join the relevant multicast group.
- Anycast is commonly used in distributed services such as DNS.

---

## 12. Knowledge Check

1. What is Unicast communication?
2. What is Multicast communication?
3. What is Broadcast communication?
4. What is Anycast communication?
5. Which communication method is normally used when a client accesses a web server?
6. What is the IPv4 multicast address range?
7. Which communication method is used by an ARP request at the Ethernet layer?
8. Does IPv6 support broadcast?
9. What is the purpose of Anycast in global DNS services?
10. What is the difference between Multicast and Broadcast?

---

## 13. Summary

Network communication types describe how data is delivered to destination devices.

- **Unicast:** One sender communicates with one destination.
- **Multicast:** One sender communicates with a specific group of receivers.
- **Broadcast:** One sender communicates with all applicable devices in a broadcast domain.
- **Anycast:** Routing directs traffic toward one selected destination among multiple systems sharing the same address.

Understanding these communication methods is important for learning switching, routing, IP addressing, and network services.
