

# 05 - ARP (Address Resolution Protocol)

## 1. Introduction

ARP stands for Address Resolution Protocol.

ARP is a communication protocol used in IPv4 networks to discover the MAC address associated with a known IPv4 address on the local network.

Computers use IP addresses for logical communication and MAC addresses for delivery over a local Ethernet network.

When a device needs to send an IPv4 packet to another device on the same local network, it must know the destination MAC address to build the Ethernet frame.

ARP helps the device discover that MAC address.

### Main Purpose of ARP

- Resolve an IPv4 address into a MAC address.
- Support communication between devices on a local IPv4 network.
- Maintain IP-to-MAC mappings in an ARP cache.
- Help devices deliver Ethernet frames to the correct local destination.

**Important:** ARP is used with IPv4. IPv6 uses Neighbor Discovery Protocol (NDP) instead of ARP.

## 2. Understanding IP Address and MAC Address

Before understanding ARP, it is important to distinguish between an IP address and a MAC address.

### IP Address

An IP address is a logical address assigned to a network interface.

Example:

```text
192.168.1.10
```

It identifies a device's network-layer address within an IP network.

### MAC Address

A MAC address is a link-layer address used for communication on a local network.

Example:

```text
00:1A:2B:3C:4D:5E
```

A typical Ethernet MAC address contains 48 bits, represented as six hexadecimal octets.

### IP Address vs MAC Address

| Feature | IP Address | MAC Address |
|---|---|---|
| Purpose | Logical addressing | Link-layer addressing |
| OSI Layer | Layer 3 | Layer 2 |
| Common IPv4 format | `192.168.1.10` | `00:1A:2B:3C:4D:5E` |
| Used by | Routers and hosts | Ethernet interfaces and switches |
| Assignment | Static or dynamic | Usually assigned by manufacturer or software configuration |
| Scope | IP network and routing | Local link |

**Important:** A MAC address is not necessarily permanently fixed. Some network interfaces allow MAC address changes or randomization.

## 3. Why Is ARP Required?

Imagine two computers connected to the same switch.

- PC1 has IP address `192.168.1.10`.
- PC2 has IP address `192.168.1.20`.
- Both devices belong to the same subnet.

PC1 wants to send data to PC2.

PC1 knows PC2's IPv4 address, but it does not yet know PC2's MAC address.

ARP is used to discover the destination MAC address.

### Example Network

```text
PC1                         PC2
IP: 192.168.1.10             IP: 192.168.1.20
MAC: AA:AA:AA:AA:AA:AA       MAC: BB:BB:BB:BB:BB:BB
       |                              |
       |                              |
       +---------- Switch -----------+
```

PC1 needs the MAC address associated with `192.168.1.20`.

It sends an ARP Request to discover it.

## 4. How ARP Works

ARP uses two important message types:

1. ARP Request
2. ARP Reply

### 4.1 ARP Request

When PC1 does not have the destination MAC address in its ARP cache, it broadcasts an ARP Request.

The request essentially asks:

"Who has IP address 192.168.1.20? Tell 192.168.1.10."

The ARP Request is sent to the Ethernet broadcast MAC address:

```text
FF:FF:FF:FF:FF:FF
```

All devices in the same broadcast domain receive the broadcast frame.

However, only the device with the matching IPv4 address normally responds.

### 4.2 ARP Reply

PC2 recognizes that the requested IPv4 address belongs to its interface.

It sends an ARP Reply containing its MAC address.

The reply is normally sent as a unicast frame to PC1.

Example:

```text
192.168.1.20 is at BB:BB:BB:BB:BB:BB
```

PC1 stores the mapping in its ARP cache.

### 4.3 Complete ARP Process

```text
PC1                                      PC2
192.168.1.10                             192.168.1.20
MAC: AA:AA:AA:AA:AA:AA                   MAC: BB:BB:BB:BB:BB:BB
   |                                          |
   |                                          |
   |  ARP Request (Broadcast)                 |
   |  Who has 192.168.1.20?                   |
   |----------------------------------------->|
   |                                          |
   |  ARP Reply (Unicast)                     |
   |  192.168.1.20 is at BB:BB:BB:BB:BB:BB    |
   |<-----------------------------------------|
   |                                          |
   |  Update ARP Cache                        |
   |                                          |
   |  Send Ethernet Frame to PC2              |
   |----------------------------------------->|
```

## 5. ARP Cache

An ARP cache is a temporary table that stores IPv4-to-MAC address mappings.

After successfully learning a MAC address, a device can reuse the mapping instead of broadcasting another ARP Request for every packet.

### Example ARP Cache

| IPv4 Address | MAC Address | Type |
|---|---|---|
| `192.168.1.1` | `00:11:22:33:44:55` | Dynamic |
| `192.168.1.20` | `BB:BB:BB:BB:BB:BB` | Dynamic |
| `192.168.1.50` | `AA:BB:CC:DD:EE:FF` | Static |

**Dynamic Entry:** Learned automatically through ARP and maintained temporarily.

**Static Entry:** Manually configured and maintained according to the operating system's configuration.

Dynamic ARP entries expire or are refreshed according to the operating system's implementation.

## 6. ARP Commands in Windows

Windows provides the `arp` command for viewing and managing the ARP cache.

### 6.1 Display ARP Cache

```cmd
arp -a
```

Displays the current ARP entries.

Example:

```text
Interface: 192.168.1.10

Internet Address      Physical Address      Type
192.168.1.1           00-11-22-33-44-55     dynamic
192.168.1.20          BB-BB-BB-BB-BB-BB     dynamic
```

### 6.2 Display ARP Cache for a Specific Interface

```cmd
arp -a -N 192.168.1.10
```

Displays ARP entries associated with the specified local interface address.

### 6.3 Add a Static ARP Entry

```cmd
arp -s 192.168.1.50 AA-BB-CC-DD-EE-FF
```

Adds a static mapping between an IPv4 address and a MAC address.

### 6.4 Delete an ARP Entry

```cmd
arp -d 192.168.1.50
```

Deletes the specified ARP entry.

### 6.5 Delete All ARP Entries

```cmd
arp -d *
```

Deletes ARP cache entries where permitted by the operating system.

**Note:** Some commands may require administrator privileges. Static ARP entries and cache management behaviour can vary by Windows version.

## 7. ARP Commands in Linux

Linux provides several commands for inspecting and managing neighbour entries.

The modern `ip` command is preferred over the older `arp` utility.

### 7.1 Display Neighbour Table

```bash
ip neigh
```

Displays IPv4 and IPv6 neighbour entries maintained by the Linux kernel.

### 7.2 Display Neighbour Table for an Interface

```bash
ip neigh show dev eth0
```

Displays neighbour entries associated with `eth0`.

Replace `eth0` with the actual interface name on your system.

### 7.3 Add a Neighbour Entry

```bash
sudo ip neigh add 192.168.1.50 lladdr aa:bb:cc:dd:ee:ff dev eth0 nud permanent
```

Creates a permanent neighbour entry for the specified interface.

### 7.4 Delete a Neighbour Entry

```bash
sudo ip neigh del 192.168.1.50 dev eth0
```

Deletes the specified neighbour entry.

### 7.5 Display ARP Using the Older Command

```bash
arp -a
```

On some Linux systems, the `arp` utility may require installation.

**Important:** Linux neighbour tables include IPv6 neighbour information as well as IPv4 ARP-related information. The `ip neigh` command is therefore more general than the older `arp` command.

## 8. ARP in Same-Network Communication

Consider the following network:

| Device | IP Address | MAC Address |
|---|---|---|
| PC1 | `192.168.1.10/24` | `AA:AA:AA:AA:AA:AA` |
| PC2 | `192.168.1.20/24` | `BB:BB:BB:BB:BB:BB` |
| Gateway | `192.168.1.1/24` | `CC:CC:CC:CC:CC:CC` |

PC1 wants to communicate with PC2.

Both devices belong to the same subnet:

```text
192.168.1.0/24
```

PC1 determines that PC2 is directly reachable on the local network.

It checks its ARP cache.

If no mapping exists, PC1 broadcasts an ARP Request.

PC2 replies with its MAC address.

PC1 then sends an Ethernet frame directly to PC2.

## 9. ARP When Communicating with a Remote Network

ARP also plays an important role when a device communicates with a destination outside its local subnet.

Consider:

| Device | IP Address |
|---|---|
| PC1 | `192.168.1.10/24` |
| Default Gateway | `192.168.1.1/24` |
| Remote Server | `8.8.8.8` |

PC1 wants to communicate with `8.8.8.8`.

The remote server is not part of PC1's local subnet.

PC1 does not ARP for the remote server's MAC address.

Instead, it performs these steps:

1. Checks its subnet and routing information.
2. Identifies the default gateway as the next hop.
3. Checks the ARP cache for the gateway's MAC address.
4. Sends an ARP Request if the gateway mapping is missing.
5. Receives the gateway's MAC address.
6. Sends the Ethernet frame to the gateway.

### Remote Communication Diagram

```text
PC1                    Router                    Remote Server
192.168.1.10            192.168.1.1                8.8.8.8
   |                        |                          |
   | ARP for Gateway        |                          |
   |----------------------->|                          |
   | MAC Reply              |                          |
   |<-----------------------|                          |
   |                        |                          |
   | Ethernet Frame         |                          |
   |----------------------->|                          |
   |                        | Routes IP Packet         |
   |                        |------------------------->|
```

**Key Concept:** ARP resolves the MAC address of the next-hop device on the local network. It does not resolve the MAC address of a remote Internet server.

The router performs its own next-hop resolution on the outgoing network when required.

## 10. Gratuitous ARP

Gratuitous ARP is an ARP message sent by a device to announce or check its own IPv4 address.

It can be used for:

- Detecting duplicate IP addresses.
- Announcing a new or changed MAC address.
- Updating other devices' ARP information.
- Supporting certain high-availability and failover implementations.

### Example

A device starts using:

```text
IP Address: 192.168.1.10
MAC Address: AA:AA:AA:AA:AA:AA
```

It sends a Gratuitous ARP message announcing the IP-to-MAC mapping.

Other devices may update their neighbour information based on the announcement.

## 11. Proxy ARP

Proxy ARP is a technique in which a router responds to an ARP Request on behalf of another device.

The router provides its own MAC address for an IP address that is reachable through the router.

This can allow devices to communicate without having the expected subnet configuration in some network designs.

However, Proxy ARP should be used carefully because it can make network behaviour harder to understand and troubleshoot.

## 12. ARP Security Risks

ARP does not provide built-in authentication.

This creates opportunities for attacks on local networks.

### 12.1 ARP Spoofing

ARP spoofing occurs when an attacker sends false ARP information to associate their MAC address with another device's IP address.

For example, an attacker may attempt to associate their MAC address with the default gateway's IP address.

### 12.2 ARP Poisoning

ARP poisoning refers to corrupting the ARP cache of one or more devices with incorrect mappings.

It can redirect traffic through an attacker-controlled device.

### 12.3 Man-in-the-Middle Attack

An attacker may use ARP spoofing to position themselves between communicating devices.

This can potentially allow traffic interception or manipulation.

### Security Protection

Organizations can reduce ARP-related risks using:

- Dynamic ARP Inspection (DAI) on supported switches.
- DHCP snooping as a source of trusted IP-to-MAC bindings.
- Port security where appropriate.
- Network segmentation.
- Monitoring unusual ARP activity.
- Static ARP entries in limited cases where appropriate.

**Important:** Static ARP entries are not a practical replacement for proper network-wide security controls.

## 13. Practical Troubleshooting

### Scenario 1: Device Cannot Communicate on the Local Network

Check the IP configuration:

```cmd
ipconfig /all
```

Display the ARP cache:

```cmd
arp -a
```

Test the destination:

```cmd
ping 192.168.1.20
```

If the destination is on the same subnet but no valid ARP mapping appears, investigate:

- Physical connectivity.
- VLAN assignment.
- IP address configuration.
- Duplicate IP addresses.
- Switch port status.
- Firewall settings.

### Scenario 2: Incorrect Gateway MAC Address

Display the ARP cache:

```cmd
arp -a
```

Check the entry associated with the default gateway.

If the mapping is unexpected, investigate possible duplicate IP addresses, gateway failover events or ARP spoofing.

Do not delete entries blindly on a production network.

### Scenario 3: Duplicate IP Address

If two devices use the same IPv4 address, they may cause inconsistent ARP mappings and intermittent communication problems.

Investigate using:

- DHCP lease information.
- IP address management records.
- ARP tables.
- Switch MAC address tables.
- Packet captures.

### Scenario 4: Stale ARP Entry

An ARP entry may contain outdated information after a device's MAC address changes.

Inspect the cache:

```cmd
arp -a
```

If appropriate, remove the specific entry:

```cmd
arp -d 192.168.1.20
```

Then generate traffic to the destination so that ARP resolution can occur again.

## 14. Practical Lab – Observe ARP in a Local Network

### Objective

Understand how ARP Request and ARP Reply messages work between two devices.

### Requirements

- Cisco Packet Tracer.
- Two PCs.
- One Cisco 2960 switch.
- Copper straight-through cables.

### Network Topology

```text
PC1 ---------------- Switch ---------------- PC2
```

### IP Addressing Table

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | `192.168.1.10` | `255.255.255.0` |
| PC2 | `192.168.1.20` | `255.255.255.0` |

### Step 1: Create the Topology

1. Add two PCs.
2. Add one 2960 switch.
3. Connect PC1 to the switch.
4. Connect PC2 to the switch.
5. Wait until the switch ports become active.

### Step 2: Configure PC1

Open PC1:

Desktop → IP Configuration

Configure:

```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
```

### Step 3: Configure PC2

Open PC2:

Desktop → IP Configuration

Configure:

```text
IP Address: 192.168.1.20
Subnet Mask: 255.255.255.0
```

### Step 4: Inspect the ARP Cache

On PC1, open:

Desktop → Command Prompt

Run:

```cmd
arp -a
```

Observe the current ARP entries.

### Step 5: Generate ARP Traffic

Run:

```cmd
ping 192.168.1.20
```

The first ping may time out while ARP resolution takes place, depending on Packet Tracer's simulation and timing behaviour.

### Step 6: Inspect the ARP Cache Again

```cmd
arp -a
```

Look for the entry associated with:

```text
192.168.1.20
```

It should show PC2's MAC address after successful ARP resolution.

### Step 7: Use Simulation Mode

1. Switch Packet Tracer from Realtime to Simulation.
2. Open Edit Filters.
3. Select ARP and ICMP.
4. Clear previous simulation events.
5. Send a ping from PC1 to PC2.
6. Use Capture/Forward to inspect packet events.
7. Observe the ARP Request broadcast.
8. Observe the ARP Reply from PC2.
9. Observe the subsequent ICMP communication.

### Lab Verification

| Test | Expected Result |
|---|---|
| PC1 IP configuration | Correct |
| PC2 IP configuration | Correct |
| ARP Request | Broadcast |
| ARP Reply | Unicast |
| PC1 ARP cache | PC2 mapping learned |
| PC1 to PC2 ping | Successful after resolution |

### Lab Documentation

Save screenshots of:

1. Network topology.
2. PC1 IP configuration.
3. PC2 IP configuration.
4. ARP cache before communication.
5. ARP cache after communication.
6. Simulation Mode showing ARP Request and Reply.
7. Successful ping verification.

## 15. Important ARP Limitations

- ARP is designed for IPv4 address resolution on a local network.
- ARP broadcasts are limited to the local Layer 2 broadcast domain.
- Routers do not normally forward ARP broadcasts between different networks.
- ARP does not provide authentication.
- ARP entries can be dynamic or static.
- IPv6 uses Neighbor Discovery Protocol instead of ARP.
- A successful ARP resolution does not guarantee that higher-layer communication will succeed.

## 16. Quick Revision

- ARP stands for Address Resolution Protocol.
- ARP maps IPv4 addresses to MAC addresses.
- ARP operates between the network and data-link addressing functions.
- ARP Request is broadcast.
- ARP Reply is normally unicast.
- ARP cache stores IP-to-MAC mappings.
- `arp -a` displays the Windows ARP cache.
- `ip neigh` displays Linux neighbour entries.
- Devices use ARP to resolve the local next-hop MAC address.
- IPv6 uses NDP instead of ARP.
- ARP spoofing can redirect or intercept local network traffic.

## 17. Knowledge Check

1. What does ARP stand for?
2. What is the primary purpose of ARP?
3. What is the difference between an IP address and a MAC address?
4. What is an ARP Request?
5. What is an ARP Reply?
6. Which Ethernet destination MAC address is used for an ARP broadcast?
7. What is an ARP cache?
8. Which Windows command displays the ARP cache?
9. Which modern Linux command displays neighbour entries?
10. Does a PC ARP for a remote Internet server's MAC address?
11. What is Gratuitous ARP?
12. What is Proxy ARP?
13. What is ARP spoofing?
14. Which protocol performs address resolution in IPv6?

## 18. Previous and Next Lessons

**Previous Lesson:** [04 – NSLookup and Dig DNS Tools](04-NSLookup-and-Dig-DNS-Tools.md)

**Next Lesson:** [06 – Netstat and SS Network Connections](06-Netstat-and-SS-Network-Connections.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Configure → Observe → Verify → Troubleshoot → Document

