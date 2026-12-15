# Lesson 03 — Network Topologies

**Section:** Networking-Fundamentals

## 1. What Is Network Topology?

**Network Topology** describes the physical or logical arrangement of devices, connections and communication paths within a network.

It explains how computers, switches, routers and other network devices are connected and how data can travel between them.

**Example:** In an office, 20 computers connected to one central network switch represent a typical physical Star Topology.

### Why Is Network Topology Important?

Network topology helps Network Engineers:

- Design an appropriate network structure.
- Plan device placement and cabling.
- Understand communication paths.
- Identify connection failures.
- Improve network reliability and redundancy.
- Plan network expansion.
- Maintain accurate network documentation.

---

## 2. Types of Network Topologies

Several network topologies are used in networking. Each has a different structure, advantages, limitations and practical applications.

The six commonly studied topologies are:

1. Bus Topology
2. Star Topology
3. Ring Topology
4. Mesh Topology
5. Tree Topology
6. Hybrid Topology

### 2.1 Bus Topology

In **Bus Topology**, all devices connect to one main communication cable called the **Backbone**.

Data travels along this shared communication medium. Devices monitor the signals and process the data intended for them.

Traditional coaxial Ethernet implementations used terminators at both ends of the backbone to prevent signal reflections.

**Characteristics:**

- Uses a single main backbone cable.
- Devices share the same communication medium.
- Traditional implementations require terminators at both ends.
- Has a relatively simple physical structure.
- Commonly associated with older coaxial Ethernet networks.

**Advantages:**

- Requires less cabling in small installations.
- Simple physical structure.
- Low initial installation cost in small setups.

**Disadvantages:**

- Backbone cable failure can disrupt the entire network.
- Shared-medium traffic can create performance limitations.
- Troubleshooting can be difficult.
- Limited scalability.
- Adding devices can affect the shared communication medium.

**Example:** Traditional coaxial Ethernet networks used Bus Topology.

<text color="secondary" size="sm">Conceptual diagram</text>

```text
[PC1]       [PC2]       [PC3]       [PC4]
  |           |           |           |
==+===========+===========+===========+==
          Shared Backbone Cable
```

**Important:** Traditional Bus Topology should not be confused with modern switched Ethernet networks. Modern Ethernet LANs commonly use switches and Star or hierarchical physical designs.

### 2.2 Star Topology

In **Star Topology**, every connected device has an individual connection to a central networking device, usually a switch.

Communication between devices typically passes through the central switch.

**Characteristics:**

- Uses a central switch or, in older designs, a hub.
- Each endpoint has its own connection to the central device.
- Common in modern Ethernet LANs.
- Easy to manage and expand.
- Individual endpoint connections can be investigated separately.

**Advantages:**

- Easy to install and maintain.
- Failure of one endpoint cable usually affects only that endpoint.
- Easy to identify individual connection problems.
- Simple to expand by adding more switch ports or another switch.

**Disadvantages:**

- Failure of the central switch can affect all devices connected to it.
- Requires more cabling than a basic Bus Topology.
- Depends on the capacity and reliability of the central device.

**Example:** An office where 20 computers connect to one central switch uses a typical Star Topology.

<text color="secondary" size="sm">Conceptual diagram</text>

```text
                 [Central Switch]
                  /    |    \
                 /     |     \
              [PC1]  [PC2]  [PC3]
               /       |       \
            [PC4]    [PC5]    [PC6]
```

**Network Engineer Note:** In a switched Star Topology, one endpoint cable failure normally does not disconnect the other endpoints. However, failure of the central switch or its power supply can affect all devices connected through it.

### 2.3 Ring Topology

In **Ring Topology**, each device connects to neighboring devices, forming a closed communication loop.

Depending on the technology, data can travel around the ring in one direction or through alternative paths.

Some traditional ring technologies use **Token Passing**, in which a token controls which device can transmit data.

**Characteristics:**

- Devices form a closed-loop structure.
- Each device connects to neighboring devices.
- Communication follows paths defined by the ring technology.
- Some implementations use token passing.
- Certain modern ring designs support redundant paths.

**Advantages:**

- Token-based systems can provide predictable transmission access.
- Organized communication can reduce transmission collisions in traditional implementations.
- Redundant ring designs can provide recovery paths when supported by the technology.

**Disadvantages:**

- A failure in a basic single ring can interrupt communication.
- Adding or removing devices may disrupt some ring implementations.
- Troubleshooting can be more complicated than in a simple Star network.

**Example:** Traditional Token Ring networks used Ring Topology.

<text color="secondary" size="sm">Conceptual diagram</text>

```text
        [PC1] -------- [PC2]
          |               |
          |               |
        [PC4] -------- [PC3]
```

**Important:** Not every Ring Topology uses Token Passing. It is a characteristic of certain ring technologies, not a universal rule.

### 2.4 Mesh Topology

In **Mesh Topology**, devices are interconnected through multiple communication paths.

Mesh networks are commonly classified into two forms.

**A. Full Mesh**

In a Full Mesh, every device has a direct connection to every other device.

For example, if four routers form a Full Mesh, each router has a direct link to the other three routers.

**B. Partial Mesh**

In a Partial Mesh, only selected devices have multiple direct connections. Other devices may have fewer connections.

This design provides redundancy where it is most important without requiring every device to connect directly to every other device.

**Characteristics:**

- Provides multiple communication paths.
- Can improve network redundancy.
- Supports alternative paths when links fail.
- Common in important WAN and backbone designs.

**Advantages:**

- High redundancy when multiple independent paths are available.
- Can provide alternative communication paths.
- Improves fault tolerance.
- Useful for critical network connections.

**Disadvantages:**

- Requires additional links and interfaces.
- Can increase installation and maintenance costs.
- Requires careful routing and network planning.
- Full Mesh becomes increasingly complex as the number of devices grows.

**Example:** Important company routers at different locations are connected through multiple WAN links to provide alternative paths.

<text color="secondary" size="sm">Full Mesh — four devices</text>

```text
          [R1] -------- [R2]
            |\          /|
            | \        / |
            |  \      /  |
            |   \    /   |
            |    \  /    |
            |     \/     |
            |     /\     |
            |    /  \    |
            |   /    \   |
          [R3] -------- [R4]
```

<text color="secondary" size="sm">Partial Mesh — selected redundant connections</text>

```text
          [R1] -------- [R2]
            |             |
            |             |
          [R3] -------- [R4]
```

**Full Mesh Connection Formula**

For a Full Mesh containing \(n\) devices, the number of direct connections required is:

\[
\text{Links}=\frac{n(n-1)}{2}
\]

Example with four devices:

\[
\frac{4(4-1)}{2}=\frac{12}{2}=6
\]

Therefore, four devices in a Full Mesh require six direct connections.

This formula assumes one direct connection between every pair of devices.

### 2.5 Tree Topology

**Tree Topology** uses a hierarchical network structure in which devices and network segments are arranged in multiple levels.

It combines the characteristics of Star Topology with a hierarchical arrangement.

Enterprise networks commonly use hierarchical designs with layers such as:

- **Core Layer:** Provides high-speed connectivity between major network sections.
- **Distribution Layer:** Connects access networks and can apply routing and network policies.
- **Access Layer:** Connects end devices such as computers, printers and wireless access points.

**Characteristics:**

- Uses a hierarchical structure.
- Contains multiple levels of network devices.
- Supports network expansion.
- Divides a large network into manageable sections.
- Common in enterprise campus networks.

**Advantages:**

- Easy to expand through additional network segments.
- Supports structured network management.
- Suitable for large organizations.
- Helps organize network traffic and device connectivity.

**Disadvantages:**

- Failure of an important upper-level device can affect connected sections.
- Requires careful network planning.
- Can be more complex than a small Star network.
- Additional equipment and links increase cost.

**Example:** A company uses core switches connected to distribution switches, which connect to access switches and end devices.

<text color="secondary" size="sm">Conceptual hierarchical diagram</text>

```text
                  [Core Switch]
                   /         \
                  /           \
        [Distribution 1]   [Distribution 2]
             /    \             /    \
            /      \           /      \
         [SW1]    [SW2]      [SW3]    [SW4]
          / \      / \        / \      / \
        PCs PCs  PCs PCs    PCs PCs  PCs PCs
```

**Important:** Not every enterprise network implements three separate physical layers. Smaller networks may combine core and distribution functions into the same devices.

### 2.6 Hybrid Topology

**Hybrid Topology** combines two or more different network topology designs.

Organizations often use different topologies in different parts of their networks according to their requirements.

**Characteristics:**

- Combines multiple topology designs.
- Provides flexibility in network architecture.
- Supports different organizational requirements.
- Common in large and distributed networks.

**Advantages:**

- Flexible network design.
- Supports large and complex environments.
- Can provide redundancy in important network sections.
- Allows different network segments to use suitable designs.

**Disadvantages:**

- Can increase installation costs.
- Requires skilled network planning.
- Configuration and troubleshooting can become complex.
- Network documentation is especially important.

**Example:** A company uses Star Topology inside its offices and Partial Mesh connections between important branch routers.

<text color="secondary" size="sm">Conceptual diagram</text>

```text
       Office A                    Office B
      [Switch A]                  [Switch B]
       /   |   \                   /   |   \
     PC1  PC2  PC3               PC4  PC5  PC6
        |                           |
      [R1] ======================= [R2]
             Redundant WAN Design
```

This example combines Star Topology within each office with a WAN connection between the routers. Additional WAN paths can provide redundancy.

---

## 3. Topology Comparison

| Topology | Structure | Main Advantage | Main Disadvantage |
|---|---|---|---|
| Bus | Shared backbone cable | Less cabling | Backbone failure can disrupt the network |
| Star | Central switch or hub | Easy management | Central device is a potential failure point |
| Ring | Closed communication loop | Predictable access in some technologies | Basic ring can be disrupted by a failure |
| Mesh | Multiple direct paths | Redundancy | Cost and complexity |
| Tree | Hierarchical structure | Organized expansion | Upper-level failures can affect sections |
| Hybrid | Combination of topologies | Flexible design | Complex management |

### Which Topologies Are Commonly Used Today?

- **Star:** Common in modern Ethernet LANs.
- **Hierarchical / Tree:** Common in enterprise campus networks.
- **Mesh:** Used for WAN redundancy and important network connections.
- **Hybrid:** Common in large organizations with different network requirements.
- **Bus and traditional Ring:** Mainly important for understanding historical network designs and certain specialized implementations.

**Important:** Modern networks are often hybrid. A real network may use Star Topology at the access layer, a hierarchical design across the campus and Mesh connectivity between important locations.

---

## 4. Physical vs Logical Topology

Physical Topology and Logical Topology describe two different views of a network.

### 4.1 Physical Topology

**Physical Topology** describes how network devices, cables and physical connections are arranged.

It focuses on:

- Physical device locations.
- Cable connections.
- Switch and router placement.
- Network equipment layout.
- Physical connection paths.

**Example:**

Three computers connect through separate Ethernet cables to one central switch.

The physical arrangement is Star Topology.

### 4.2 Logical Topology

**Logical Topology** describes how devices communicate and how data moves through the network, independently of how the equipment is physically arranged.

It focuses on:

- Logical communication paths.
- Data forwarding behavior.
- Network segmentation.
- VLAN membership and Layer 2 communication.
- Layer 3 routing between IP networks.

**Example:**

Two computers are physically connected to the same switch but assigned to different VLANs.

They are logically separated into different Layer 2 broadcast domains. Communication between their IP networks normally requires routing through a Layer 3 device.

### 4.3 Physical vs Logical Comparison

| Feature | Physical Topology | Logical Topology |
|---|---|---|
| Meaning | Physical arrangement of devices and links | Logical communication and data-flow arrangement |
| Focus | Cables, ports and equipment | Communication paths and forwarding behavior |
| Shows | Physical connections | Logical connectivity |
| Example | Three computers connected to one switch | Separate VLANs on the same physical switch |
| Used For | Cabling and installation | Network design and troubleshooting |

### Important Practical Example

Imagine an office with:

- One central switch.
- Five computers.
- Two VLANs.

All computers are physically connected to the same switch, but the VLAN configuration separates them into different logical networks.

This means:

- The physical design can be Star Topology.
- The logical network is segmented into separate VLANs.
- Inter-VLAN communication requires an appropriate Layer 3 routing configuration.

**Remember:** Physical and logical topology are related, but they are not necessarily identical.

---

## 5. Network Engineer Practical Understanding

A Network Engineer must understand topology to design, install, maintain and troubleshoot networks.

### 5.1 Network Design

Before installing network equipment, an engineer decides how devices should connect.

**Example:** A small office can use a central switch with individual connections to computers, forming a Star Topology.

### 5.2 Device Placement

Topology helps determine the placement of:

- Switches.
- Routers.
- Wireless access points.
- Firewalls.
- Servers.
- Network cabling.

### 5.3 Network Redundancy

Important networks should have backup communication paths to reduce downtime.

**Example:** Two routers connected through separate links can provide an alternative path if one link fails, provided routing and failover are configured correctly.

A backup cable alone does not guarantee automatic failover. The network must have a suitable switching, routing or redundancy mechanism.

### 5.4 Troubleshooting

Topology helps an engineer understand which devices and connections may be affected by a failure.

**Scenario A — One Computer Loses Connectivity**

In a Star network, investigate:

1. Ethernet cable.
2. Computer NIC.
3. Switch port.
4. Adapter status.
5. VLAN configuration.
6. IP configuration.

**Scenario B — Multiple Computers Lose Connectivity**

If all computers connected to one switch lose connectivity, investigate:

1. Switch power.
2. Switch operational status.
3. Switch configuration.
4. Uplink connection.
5. Upstream networking devices.

The topology helps narrow down the possible failure area.

### 5.5 Network Documentation

A Network Engineer should maintain diagrams showing:

- Device names and types.
- IP addresses and network segments.
- Switch and router connections.
- VLAN information.
- Cable and port connections.
- Physical and logical network layouts.
- Redundant links and backup paths.

---

## 6. Practical Understanding — Office Star Network

Imagine an office with:

- 10 computers.
- 1 network printer.
- 1 server.
- 1 switch.
- 1 router.

A simplified design:

```text
                    [Router]
                        |
                        |
                 [Central Switch]
                 /   /   |   \   \
                /   /    |    \   \
              PC1 PC2   PC3   PC4  PC5
              PC6 PC7   PC8   PC9  PC10
                        |
                     [Server]
                        |
                     [Printer]
```

**Observation:**

- The switch is the central device.
- Each endpoint has an individual connection to the switch.
- The router provides connectivity to other IP networks.
- The server and printer are also connected to the switch.

This is a typical example of a physical Star Topology.

**Design note:** The diagram is simplified. In a real network, the server and printer would each have their own switch connection rather than being connected through one another.

---

## 7. Practical Assignment — Draw Network Topologies

Use draw.io to create the following diagrams.

### Task 1 — Bus Topology

- Draw one shared backbone cable.
- Connect at least four computers to it.
- Label the backbone and endpoints.
- Show terminators at both ends in the traditional coaxial implementation.

### Task 2 — Star Topology

- Draw one central switch.
- Connect at least five computers.
- Label each endpoint and the switch.
- Identify the central device.

### Task 3 — Ring Topology

- Draw four network devices in a closed loop.
- Connect each device to its two neighboring devices.
- Use directional arrows if you want to represent a particular data-flow direction.

### Task 4 — Mesh Topology

Create two separate diagrams:

- Full Mesh with four routers.
- Partial Mesh with four routers and selected redundant links.

Calculate the number of links required for the Full Mesh.

### Task 5 — Tree Topology

- Draw one core switch.
- Connect two distribution switches.
- Connect four access switches.
- Add end devices below the access switches.

### Task 6 — Hybrid Office Network

Design a small company network that combines:

- Star Topology inside each office.
- Router connections between office locations.
- An additional WAN path to demonstrate redundancy.

### Task 7 — Physical vs Logical Topology

Draw a physical Star network with one central switch.

Then show how two VLANs can logically separate the connected devices.

---

## 8. Documentation and Evidence

Create a folder named:

`Lesson-03-Network-Topologies`

Save your diagrams and explanations in a Microsoft Word document.

Include:

1. Bus Topology diagram.
2. Star Topology diagram.
3. Ring Topology diagram.
4. Full Mesh and Partial Mesh diagrams.
5. Tree Topology diagram.
6. Hybrid Topology diagram.
7. Physical vs Logical Topology comparison.
8. One advantage and one disadvantage of each topology.
9. A short explanation of why Star and hierarchical designs are common in modern enterprise networks.

**Documentation tip:** Use consistent device icons, clear labels, readable connections and meaningful diagram titles.

---

## 9. Quick Revision

1. Network Topology describes the physical or logical arrangement of network devices and connections.
2. Bus Topology uses one shared backbone cable.
3. Star Topology connects endpoints to a central networking device.
4. Ring Topology connects devices in a closed loop.
5. Mesh Topology provides multiple communication paths.
6. Full Mesh connects every device directly to every other device.
7. Partial Mesh provides selected redundant connections.
8. Tree Topology uses a hierarchical network structure.
9. Hybrid Topology combines two or more topology designs.
10. Physical Topology describes actual device and cable arrangements.
11. Logical Topology describes communication and data-flow behavior.
12. Modern enterprise networks commonly use Star, hierarchical and hybrid designs.

---

## Previous and Next Lessons

- **Previous Lesson:** [Lesson 02 — Network Types (PAN, LAN, MAN and WAN)](02-Network-Types-PAN-LAN-and-WAN.md)
- **Next Lesson:** [Lesson 04 — Network Devices](04-Network-Devices.md)
