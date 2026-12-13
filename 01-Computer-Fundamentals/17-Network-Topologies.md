

# Lesson 18 — Network Topologies

## 1. What is Network Topology?

Network Topology is the physical or logical arrangement of devices and connections in a network.

It describes how computers, switches, routers and other network devices are connected and how data travels between them.

**Example:** In an office, 20 computers connected to one central switch form a Star Topology.

### Why is Network Topology Important?

- Helps design a network structure.
- Makes network management easier.
- Helps identify connection problems.
- Improves network performance and reliability.
- Helps plan network expansion.

## 2. Types of Network Topologies

There are several common network topologies. Each has a different structure, advantages and disadvantages.

### 1. Bus Topology

In Bus Topology, all devices are connected to one main cable called the Backbone.

Data travels along this shared cable, and devices receive the signals.

**Characteristics:**

- Uses a single backbone cable.
- Devices share the same communication medium.
- Requires terminators at both ends in traditional implementations.
- Simple for small networks.

**Advantages:**

- Requires less cable.
- Low installation cost in small setups.
- Simple structure.

**Disadvantages:**

- Backbone cable failure can affect the entire network.
- Performance can decrease as network traffic increases.
- Troubleshooting can be difficult.
- Limited scalability.

**Example:** Traditional coaxial Ethernet networks used Bus Topology.

### 2. Star Topology

In Star Topology, all devices are connected to a central networking device, usually a switch.

All communication between connected devices passes through the central device.

**Characteristics:**

- Uses a central switch or hub.
- Each device has its own connection to the central device.
- Common in modern Ethernet LANs.
- Easy to manage and expand.

**Advantages:**

- Easy to install and maintain.
- Failure of one endpoint cable usually affects only that device.
- Easy troubleshooting.
- Simple network expansion.

**Disadvantages:**

- Failure of the central switch can affect all connected devices.
- Requires more cable than Bus Topology.
- Installation cost depends on the central device and cabling.

**Example:** An office where 20 computers connect to one switch uses Star Topology.

### 3. Ring Topology

In Ring Topology, each device is connected to two neighboring devices, forming a closed loop.

Data travels around the ring according to the network technology being used.

**Characteristics:**

- Devices form a circular structure.
- Each device connects to two neighboring devices.
- Some ring technologies use token passing.
- Data follows a defined path around the ring.

**Advantages:**

- Predictable access in token-based ring networks.
- Can provide orderly data transmission.
- Some designs support redundant paths.

**Disadvantages:**

- A link or device failure can disrupt a basic single ring.
- Adding or removing devices may interrupt some ring designs.
- Troubleshooting can be complex.

**Example:** Traditional Token Ring networks used Ring Topology.

### 4. Mesh Topology

In Mesh Topology, devices are connected through multiple paths.

There are two common forms:

**Full Mesh:**

Every device has a direct connection to every other device.

**Partial Mesh:**

Only selected devices have multiple direct connections.

**Characteristics:**

- Provides multiple communication paths.
- Can improve network redundancy.
- Common in WAN and backbone network designs.

**Advantages:**

- High redundancy.
- Multiple paths for communication.
- Better fault tolerance when alternative paths are available.

**Disadvantages:**

- Requires more cables and interfaces.
- Expensive to install and maintain.
- Configuration can become complex.

**Example:** Routers at important company locations connected through multiple WAN links can form a Partial Mesh.

### 5. Tree Topology

Tree Topology uses a hierarchical structure in which devices and network segments are arranged in levels.

It combines features of Star Topology with a hierarchical backbone.

**Characteristics:**

- Uses a hierarchical design.
- Contains multiple levels of switches.
- Supports network expansion.
- Common in enterprise networks.

**Advantages:**

- Easy to expand.
- Supports structured network management.
- Suitable for large organizations.
- Helps divide networks into manageable sections.

**Disadvantages:**

- Failure of an important upper-level device can affect connected sections.
- Requires careful planning.
- More complex than a small Star network.

**Example:** A company uses a core switch connected to distribution switches, which connect to access switches and end devices.

### 6. Hybrid Topology

Hybrid Topology combines two or more different network topologies.

For example, an organization may use Star Topology inside each office and Mesh Topology between important routers.

**Characteristics:**

- Combines different topology designs.
- Flexible network structure.
- Suitable for complex networks.
- Can be designed according to business requirements.

**Advantages:**

- Flexible design.
- Supports large networks.
- Can provide redundancy.
- Easy to adapt to different requirements.

**Disadvantages:**

- Can be expensive.
- Requires skilled network planning.
- Troubleshooting and management may become complex.

**Example:** A company uses Star Topology in its departments and Partial Mesh connections between its branch routers.

## 3. Topologies Comparison

| Topology | Structure | Main Advantage | Main Disadvantage |
|---|---|---|---|
| Bus | Single backbone cable | Less cabling | Backbone failure affects network |
| Star | Central switch or hub | Easy management | Central device is a failure point |
| Ring | Closed loop | Predictable transmission in some designs | Basic ring can be disrupted by a failure |
| Mesh | Multiple paths | High redundancy | Expensive and complex |
| Tree | Hierarchical structure | Easy expansion | Upper-level failure can affect sections |
| Hybrid | Combination of topologies | Flexible design | Complex management |

### Which Topology is Commonly Used Today?

- **Star:** Common in Ethernet LANs.
- **Tree / Hierarchical:** Common in enterprise campus networks.
- **Mesh:** Common for WAN redundancy and important network connections.
- **Hybrid:** Common in large organizations.

**Important:** Modern networks are often hybrid. They do not always follow one pure topology.

## 4. Physical vs Logical Topology — Important Difference

Physical Topology and Logical Topology describe two different views of a network.

### Physical Topology

Physical Topology describes how network devices and cables are physically connected.

It shows:

- Physical location of devices.
- Cable connections.
- Switch and router placement.
- Network equipment layout.

**Example:** Three computers connected through Ethernet cables to one central switch.

### Logical Topology

Logical Topology describes how data flows through a network and how devices communicate.

It focuses on:

- Data transmission paths.
- Logical connections.
- VLANs and network segmentation.
- Communication behavior.

**Example:** Two computers physically connected to the same switch may belong to different VLANs and communicate through a router or Layer 3 switch.

### Physical vs Logical Comparison

| Feature | Physical Topology | Logical Topology |
|---|---|---|
| Meaning | Physical arrangement | Data communication arrangement |
| Focus | Cables and devices | Data flow and connectivity |
| Shows | Physical connections | Logical communication paths |
| Example | Star cable layout | VLAN-based network separation |
| Used For | Installation and cabling | Network design and troubleshooting |

**Important Example:**

A network may have a physical Star Topology but use multiple VLANs to create separate logical networks.

This means physical connections and logical communication do not always have the same structure.

## 5. Network Engineer Practical Understanding

A Network Engineer must understand topology because it helps in network design, installation, troubleshooting and expansion.

### 1. Network Design

Before installing devices, an engineer decides how devices should connect.

**Example:** A small office can use Star Topology with one central switch.

### 2. Device Placement

Topology helps decide where to install:

- Switches
- Routers
- Wireless Access Points
- Firewalls
- Servers

### 3. Network Redundancy

Important networks should have backup paths to reduce downtime.

**Example:** Two routers connected through separate links can provide an alternative path if one link fails, provided routing and failover are configured correctly.

### 4. Troubleshooting

Topology helps identify where a connection problem may exist.

**Example:**

If one computer loses connectivity in a Star network:

1. Check its Ethernet cable.
2. Check its NIC.
3. Check the switch port.
4. Check VLAN configuration.
5. Test connectivity again.

If all computers connected to one switch lose connectivity, investigate the switch, its power and its uplink.

### 5. Network Documentation

A Network Engineer should maintain network diagrams showing:

- Device names.
- IP addresses.
- Switch and router connections.
- VLAN information.
- Cable connections.
- Network layout.

## Practical Understanding — Real-World Office Network

Imagine an office with:

- 10 Computers
- 1 Network Printer
- 1 Server
- 1 Switch
- 1 Router

A simple network design:

```text
                 Router
                   |
                   |
             Central Switch
             /   /  |  \   \
            /   /   |   \   \
          PC1 PC2  PC3  PC4  PC5
          PC6 PC7  PC8  PC9  PC10
                   |
                 Server
                   |
                 Printer
```

**Observation:** All end devices connect to a central switch. This is a typical example of Star Topology.

### Practical Assignment

Complete these tasks:

1. Draw Bus Topology in draw.io.
2. Draw Star Topology in draw.io.
3. Draw Ring Topology in draw.io.
4. Draw Mesh Topology in draw.io.
5. Draw Tree Topology in draw.io.
6. Draw a simple office network using Star Topology.
7. Identify the central device in your office design.
8. Explain one advantage and one disadvantage of each topology.
9. Explain the difference between Physical and Logical Topology.

### Documentation Task

Create a folder named:

`Lesson-18-Network-Topologies`

Save your diagrams and explanations in your Word document.

---

## Lesson 18 — Quick Revision

1. Network Topology describes the arrangement of devices and connections.
2. Bus Topology uses one main backbone cable.
3. Star Topology connects devices to a central device.
4. Ring Topology connects devices in a closed loop.
5. Mesh Topology provides multiple communication paths.
6. Tree Topology uses a hierarchical structure.
7. Hybrid Topology combines multiple topology types.
8. Physical Topology describes actual device and cable connections.
9. Logical Topology describes how data flows through a network.
10. Star and hierarchical designs are common in modern enterprise LANs.
