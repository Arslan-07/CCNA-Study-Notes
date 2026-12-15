
# 05 - ARP (Address Resolution Protocol)

## 1. Introduction

ARP stands for **Address Resolution Protocol**.

ARP is a protocol used in IPv4 networks to discover the MAC address associated with a known IPv4 address on the local network.

Devices use IPv4 addresses for logical communication, while Ethernet uses MAC addresses to deliver frames across a local network.

When a device needs to send an IPv4 packet to another device on the same local network, it must know the destination MAC address before transmitting the Ethernet frame.

ARP performs this address resolution.

### Main Purposes of ARP

- Resolve an IPv4 address into a MAC address.
- Support communication between devices on the same local network.
- Maintain IPv4-to-MAC mappings in an ARP cache.
- Help devices deliver Ethernet frames to the correct local destination.

**Important:** ARP is used for IPv4 address resolution. IPv6 uses Neighbor Discovery Protocol (NDP), which operates through ICMPv6, instead of ARP.

## 2. IP Address and MAC Address

ARP connects two different types of addressing used during network communication.

### 2.1 IP Address

An IP address is a logical address assigned to a network interface.

Example:

```text
192.168.1.10
```

An IPv4 address contains 32 bits and identifies a network-layer interface address.

Routers use IP addresses to make forwarding decisions between networks.

### 2.2 MAC Address

A MAC address is a link-layer address used for communication on a local network.

Example:

```text
00:1A:2B:3C:4D:5E
```

A typical Ethernet MAC address contains 48 bits, represented as six hexadecimal octets.

Switches use destination MAC addresses to forward Ethernet frames within a Layer 2 network.

### 2.3 IP Address vs MAC Address

| Feature | IP Address | MAC Address |
|---|---|---|
| Purpose | Logical addressing | Link-layer addressing |
| OSI Layer | Layer 3 | Layer 2 |
| IPv4/Ethernet example | `192.168.1.10` | `00:1A:2B:3C:4D:5E` |
| Used by | Routers and hosts | Ethernet interfaces and switches |
| Assignment | Static or dynamic | Usually assigned by manufacturer or configured through software |
| Scope | IP network and routing | Local Layer 2 link |

**Important:** A MAC address is not necessarily permanently fixed. Some network interfaces allow MAC address changes or randomization.

## 3. Why Is ARP Required?

Consider two computers connected to the same switch.

- PC1 has IPv4 address `192.168.1.10`.
- PC2 has IPv4 address `192.168.1.20`.
- Both devices belong to the same subnet.
- PC1 knows PC2's IPv4 address but does not know its MAC address.

PC1 needs the destination MAC address to create the Ethernet frame.

ARP discovers the MAC address associated with PC2's IPv4 address.

### Example Network

```text
PC1                                      PC2
IP: 192.168.1.10                         IP: 192.168.1.20
MAC: AA:AA:AA:AA:AA:AA                   MAC: BB:BB:BB:BB:BB:BB
       |                                        |
       |                                        |
       +--------------- Switch ----------------+
```

PC1 needs to discover which MAC address belongs to `192.168.1.20`.

It checks its ARP cache first. If no valid mapping exists, it sends an ARP Request.

## 4. How ARP Works

ARP primarily uses two message types:

1. ARP Request
2. ARP Reply

### 4.1 ARP Request

When a device does not have a valid destination MAC address in its ARP cache, it sends an ARP Request.

The request essentially asks:

```text
Who has 192.168.1.20?
Tell 192.168.1.10.
```

The ARP Request is normally transmitted in an Ethernet broadcast frame.

Destination MAC address:

```text
FF:FF:FF:FF:FF:FF
```

Every device in the same Layer 2 broadcast domain receives the broadcast frame.

However, the device configured with the requested IPv4 address normally sends the ARP Reply.

### 4.2 ARP Reply

PC2 recognizes that the requested IPv4 address belongs to its network interface.

It sends an ARP Reply containing its MAC address.

The reply is normally transmitted as a unicast Ethernet frame to PC1.

Example:

```text
192.168.1.20 is at BB:BB:BB:BB:BB:BB
```

PC1 learns the mapping and stores it in its ARP cache.

### 4.3 Complete ARP Process

```text
PC1                                      PC2
192.168.1.10                             192.168.1.20
MAC: AA:AA:AA:AA:AA:AA                   MAC: BB:BB:BB:BB:BB:BB
   |                                          |
   |  ARP Request (Broadcast)                 |
   |  Who has 192.168.1.20?                   |
   |----------------------------------------->|
   |                                          |
   |  ARP Reply (Normally Unicast)            |
   |  192.168.1.20 is at BB:BB:BB:BB:BB:BB    |
   |<-----------------------------------------|
   |                                          |
   |  Update ARP Cache                        |
   |                                          |
   |  Send Ethernet Frame to PC2              |
   |----------------------------------------->|
```

### 4.4 Important ARP Message Fields

An ARP message contains information used to identify the sender and the requested destination.

Important fields include:

| Field | Purpose |
|---|---|
| Hardware Type | Identifies the link-layer technology |
| Protocol Type | Identifies the network-layer protocol |
| Hardware Address Length | Specifies the hardware address size |
| Protocol Address Length | Specifies the protocol address size |
| Operation | Identifies an ARP Request or ARP Reply |
| Sender MAC Address | MAC address of the sender |
| Sender IP Address | IPv4 address of the sender |
| Target MAC Address | MAC address being requested or identified |
| Target IP Address | IPv4 address being resolved |

For Ethernet with IPv4:

- Hardware Type: Ethernet (`1`)
- Protocol Type: IPv4 (`0x0800`)
- Hardware Address Length: `6` bytes
- Protocol Address Length: `4` bytes
- Request Operation: `1`
- Reply Operation: `2`

**Technical Note:** ARP is not carried inside an IPv4 packet. For Ethernet, an ARP message is encapsulated directly in an Ethernet frame using EtherType `0x0806`.

## 5. ARP Cache

An ARP cache is a temporary table that stores IPv4-to-MAC address mappings.

After learning a MAC address, a device can reuse the mapping instead of broadcasting another ARP Request for every packet.

### Example ARP Cache

| IPv4 Address | MAC Address | Type |
|---|---|---|
| `192.168.1.1` | `00:11:22:33:44:55` | Dynamic |
| `192.168.1.20` | `BB:BB:BB:BB:BB:BB` | Dynamic |
| `192.168.1.50` | `AA:BB:CC:DD:EE:FF` | Static |

### 5.1 Dynamic ARP Entry

A dynamic entry is learned automatically through address resolution.

- Created during network communication.
- Maintained temporarily.
- Can expire after a period of inactivity.
- May be refreshed when communication occurs again.

### 5.2 Static ARP Entry

A static entry is manually configured by an administrator or system configuration.

- Manually associates an IPv4 address with a MAC address.
- Does not depend on normal dynamic learning.
- Is maintained according to the operating system's configuration.
- Can require manual removal or configuration changes.

**Important:** ARP cache expiration and refresh behaviour depend on the operating system and network implementation.

## 6. ARP Commands in Windows

Windows provides the `arp` command to inspect and manage its ARP cache.

### 6.1 Display ARP Cache

```cmd
arp -a
```

Displays the current ARP entries for available interfaces.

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

### 6.4 Delete a Specific ARP Entry

```cmd
arp -d 192.168.1.50
```

Deletes the specified ARP entry.

### 6.5 Delete ARP Entries

```cmd
arp -d *
```

Attempts to delete ARP cache entries where permitted by the operating system.

**Note:** Some commands may require administrator privileges. Static ARP entries and cache-management behaviour can vary by Windows version.

## 7. ARP and Neighbour Commands in Linux

Linux provides the `ip` command to inspect and manage its neighbour table.

The modern `ip neigh` command is preferred over the older `arp` utility.

### 7.1 Display Neighbour Table

```bash
ip neigh
```

Displays neighbour entries maintained by the Linux kernel.

The table can include both IPv4 ARP-related entries and IPv6 NDP-related entries.

### 7.2 Display Entries for a Specific Interface

```bash
ip neigh show dev eth0
```

Displays neighbour entries associated with `eth0`.

Replace `eth0` with the actual interface name on your system.

### 7.3 Add a Permanent Neighbour Entry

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

On some Linux systems, the older `arp` utility may require installation.

### 7.6 Understanding Neighbour States

Linux neighbour entries can have different states.

| State | Meaning |
|---|---|
| REACHABLE | The neighbour is known to be reachable |
| STALE | The entry exists, but reachability has not recently been confirmed |
| DELAY | The kernel is waiting before actively checking reachability |
| PROBE | The kernel is actively probing the neighbour |
| INCOMPLETE | Address resolution is in progress |
| FAILED | Address resolution or reachability confirmation failed |
| PERMANENT | A manually configured permanent entry |

**Important:** Linux neighbour tables are more general than ARP caches because they also maintain IPv6 neighbour information.

## 8. ARP in Same-Network Communication

Consider the following network:

| Device | IPv4 Address | MAC Address |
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

The communication process is:

1. PC1 checks its local routing information.
2. PC1 determines that PC2 belongs to the same subnet.
3. PC1 checks its ARP cache for PC2's MAC address.
4. If no valid entry exists, PC1 sends an ARP Request.
5. PC2 responds with an ARP Reply.
6. PC1 creates an Ethernet frame using PC2's MAC address.
7. The switch forwards the frame toward PC2.

The Ethernet destination MAC address is PC2's MAC address.

**Key Concept:** For same-subnet communication, the sender resolves the destination device's local MAC address.

## 9. ARP When Communicating with a Remote Network

ARP is also important when a device communicates with a destination outside its local subnet.

Consider:

| Device | IPv4 Address |
|---|---|
| PC1 | `192.168.1.10/24` |
| Default Gateway | `192.168.1.1/24` |
| Remote Server | `8.8.8.8` |

PC1 wants to communicate with `8.8.8.8`.

The remote server is not part of PC1's local subnet.

PC1 does not normally ARP for the remote server's MAC address.

Instead, it performs these steps:

1. Checks its local routing information.
2. Determines that the remote destination requires a next-hop router.
3. Identifies the default gateway as the next hop.
4. Checks its ARP cache for the gateway's MAC address.
5. Sends an ARP Request if the gateway mapping is missing.
6. Receives the gateway's MAC address.
7. Encapsulates the IP packet in an Ethernet frame addressed to the gateway.
8. Sends the frame to the router.

### Remote Communication Diagram

```text
PC1                    Router                    Remote Server
192.168.1.10            192.168.1.1               8.8.8.8
   |                        |                          |
   | ARP for Gateway        |                          |
   |----------------------->|                          |
   | MAC Reply              |                          |
   |<-----------------------|                          |
   |                        |                          |
   | Ethernet Frame         |                          |
   |----------------------->|                          |
   |                        |                          |
   |                        | Routes IP Packet         |
   |                        |------------------------->|
```

**Key Concept:** ARP resolves the MAC address of the local next-hop device. It does not resolve the MAC address of a remote Internet server.

The router performs its own next-hop resolution on the outgoing network when required.

**Important:** Every routed Ethernet link has its own local Layer 2 addressing. The Ethernet frame is rewritten at each routed hop, while the IP packet is forwarded toward its destination.

## 10. Gratuitous ARP

Gratuitous ARP is an ARP announcement in which a device communicates information about its own IPv4 address and MAC address without first receiving an ARP Request for that address.

It is commonly used for:

- Detecting possible duplicate IPv4 addresses.
- Announcing a new or changed MAC address.
- Updating other devices' ARP information.
- Supporting certain high-availability and failover implementations.

### Example

A device starts using:

```text
IP Address: 192.168.1.10
MAC Address: AA:AA:AA:AA:AA:AA
```

It sends a Gratuitous ARP announcement containing its own IP-to-MAC mapping.

Other devices may update their neighbour information based on the announcement.

**Important:** Gratuitous ARP can help detect address conflicts, but it is not a complete security mechanism.

## 11. Proxy ARP

Proxy ARP is a technique in which a router responds to an ARP Request on behalf of another device.

Instead of returning the destination device's actual MAC address, the router provides its own MAC address for an IPv4 address that it can reach through routing.

### Example

```text
PC1                 Router                  PC2
192.168.1.10         Router Interface        192.168.2.10
                          |
                          |
PC1 sends ARP Request for 192.168.2.10
                          |
Router responds with its own MAC address
                          |
PC1 sends the Ethernet frame to the router
                          |
Router forwards the IP packet toward PC2
```

Proxy ARP can allow devices to communicate in certain network designs without having the expected subnet configuration.

However, it should be used carefully because it can make network behaviour harder to understand and troubleshoot.

## 12. ARP Security Risks

ARP does not provide built-in authentication or verification of the sender's identity.

As a result, a device on a local network may send false ARP information.

This creates opportunities for attacks against local network communication.

### 12.1 ARP Spoofing

ARP spoofing occurs when an attacker sends false ARP messages to associate their MAC address with another device's IPv4 address.

For example, an attacker may attempt to associate their MAC address with the default gateway's IP address.

Other devices may then send traffic intended for the gateway to the attacker's MAC address.

### 12.2 ARP Poisoning

ARP poisoning refers to corrupting the ARP cache of one or more devices with incorrect IP-to-MAC mappings.

This can redirect local network traffic through an attacker-controlled device.

ARP spoofing is a technique that can be used to perform ARP cache poisoning.

### 12.3 Man-in-the-Middle Attack

An attacker may use ARP spoofing to position themselves between two communicating devices.

This can potentially allow traffic interception or manipulation, depending on the network and application security controls.

### 12.4 Security Protection

Organizations can reduce ARP-related risks using:

- **Dynamic ARP Inspection (DAI):** Validates ARP messages on supported switches.
- **DHCP Snooping:** Builds trusted IP-to-MAC binding information that DAI can use.
- **Port Security:** Restricts the MAC addresses learned on switch ports where appropriate.
- **Network Segmentation:** Limits the size and exposure of broadcast domains.
- **Monitoring:** Detects unusual ARP activity and unexpected IP-to-MAC changes.
- **Static ARP Entries:** Can be useful in limited, controlled environments.

### Dynamic ARP Inspection and DHCP Snooping

DAI is a Layer 2 security feature available on supported Cisco switches.

It checks ARP packets against trusted IP-to-MAC binding information.

DHCP snooping can provide this information by recording DHCP-assigned addresses and associated MAC addresses.

A simplified relationship is:

```text
DHCP Snooping
      |
      | Builds IP-to-MAC bindings
      |
      v
Binding Database
      |
      v
Dynamic ARP Inspection
      |
      | Validates ARP messages
      |
      v
Helps prevent invalid ARP traffic
```

**Important:** DAI configuration and trusted-port design must be planned carefully. Devices using static IP addresses may require additional ARP ACL configuration.

Static ARP entries are not a practical replacement for proper network-wide security controls.

## 13. Practical ARP Troubleshooting

ARP problems can prevent devices from communicating on a local IPv4 network.

A network engineer should inspect addressing, neighbour information, Layer 2 connectivity, and routing before concluding that ARP is the cause.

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
- IP address and subnet mask configuration.
- Duplicate IP addresses.
- Switch port status.
- Destination device availability.
- Firewall settings.

### Scenario 2: Incorrect Gateway MAC Address

Display the ARP cache:

```cmd
arp -a
```

Check the entry associated with the default gateway.

If the mapping is unexpected, investigate:

- Duplicate IP addresses.
- Gateway failover events.
- Incorrect network configuration.
- Possible ARP spoofing.
- Unexpected MAC address changes.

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

Then generate traffic to the destination so that address resolution can occur again.

### Scenario 5: Linux Neighbour Resolution Failure

Inspect the neighbour table:

```bash
ip neigh
```

Check a specific destination:

```bash
ip neigh show 192.168.1.20
```

An entry in `INCOMPLETE` or `FAILED` state may indicate that neighbour resolution has not succeeded.

Investigate:

- Interface status.
- VLAN configuration.
- Physical connectivity.
- IP addressing.
- Duplicate IP addresses.
- Whether the destination is reachable on the local link.

**Troubleshooting Principle:** An ARP problem usually affects local next-hop delivery. A successful ARP resolution does not guarantee that the destination application or higher-layer communication is working.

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
2. Add one Cisco 2960 switch.
3. Connect PC1 to the switch using a copper straight-through cable.
4. Connect PC2 to the switch using a copper straight-through cable.
5. Wait until the switch ports become active.

### Step 2: Configure PC1

Open PC1:

```text
Desktop → IP Configuration
```

Configure:

```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
```

### Step 3: Configure PC2

Open PC2:

```text
Desktop → IP Configuration
```

Configure:

```text
IP Address: 192.168.1.20
Subnet Mask: 255.255.255.0
```

### Step 4: Inspect the ARP Cache Before Communication

On PC1, open:

```text
Desktop → Command Prompt
```

Run:

```cmd
arp -a
```

Observe the current ARP entries.

The mapping for PC2 may not exist yet because the devices have not communicated.

### Step 5: Generate ARP Traffic

Run:

```cmd
ping 192.168.1.20
```

PC1 needs to discover PC2's MAC address before sending the first Ethernet frame.

The first ping may time out while ARP resolution takes place, depending on Packet Tracer's timing and simulation behaviour.

### Step 6: Inspect the ARP Cache Again

Run:

```cmd
arp -a
```

Look for the entry associated with:

```text
192.168.1.20
```

After successful ARP resolution, the entry should contain PC2's MAC address.

### Step 7: Verify Connectivity Again

Run:

```cmd
ping 192.168.1.20
```

The ping should succeed if the IP configuration and network connectivity are correct.

### Step 8: Use Simulation Mode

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
| ARP Reply | Normally unicast |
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
- ARP does not provide built-in authentication.
- ARP entries can be dynamic or static.
- IPv6 uses Neighbor Discovery Protocol instead of ARP.
- ARP resolves the MAC address of a local destination or next-hop device.
- A successful ARP resolution does not guarantee that higher-layer communication will succeed.
- ARP itself does not use TCP or UDP ports.

## 16. Quick Revision

- ARP stands for Address Resolution Protocol.
- ARP maps IPv4 addresses to MAC addresses.
- ARP is used for local IPv4 address resolution.
- An ARP Request is normally sent as an Ethernet broadcast.
- An ARP Reply is normally sent as a unicast frame.
- The Ethernet broadcast MAC address is `FF:FF:FF:FF:FF:FF`.
- ARP messages for Ethernet use EtherType `0x0806`.
- ARP cache stores IPv4-to-MAC mappings.
- Dynamic ARP entries are learned automatically.
- Static ARP entries are manually configured.
- `arp -a` displays the Windows ARP cache.
- `ip neigh` displays Linux neighbour entries.
- A device communicating with a remote network resolves the local next-hop MAC address, usually the default gateway.
- Gratuitous ARP announces or checks a device's own IPv4 address.
- Proxy ARP allows a router to answer ARP requests on behalf of another device.
- ARP spoofing can redirect or intercept local network traffic.
- Dynamic ARP Inspection helps protect supported switched networks against invalid ARP messages.
- IPv6 uses NDP instead of ARP.

## 17. Knowledge Check

1. What does ARP stand for?
2. What is the primary purpose of ARP?
3. What is the difference between an IP address and a MAC address?
4. Why does a device need a destination MAC address before sending an Ethernet frame?
5. What is an ARP Request?
6. Which Ethernet destination MAC address is used for an ARP broadcast?
7. What is an ARP Reply?
8. What is an ARP cache?
9. What is the difference between dynamic and static ARP entries?
10. Which Windows command displays the ARP cache?
11. Which modern Linux command displays neighbour entries?
12. Does a PC ARP for a remote Internet server's MAC address?
13. What happens when a device communicates with a destination outside its local subnet?
14. What is Gratuitous ARP?
15. What is Proxy ARP?
16. What is ARP spoofing?
17. What is the purpose of Dynamic ARP Inspection?
18. Which protocol performs address resolution in IPv6?

## 18. Previous and Next Lessons

**Previous Lesson:** [04 – NSLookup and Dig DNS Tools](04-NSLookup-and-Dig-DNS-Tools.md)

**Next Lesson:** [06 – Netstat and SS Network Connections](06-Netstat-and-SS-Network-Connections.md)

