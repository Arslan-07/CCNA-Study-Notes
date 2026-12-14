# Lesson 02 — Network Types (PAN, LAN, MAN and WAN)

**Section:** Networking-Fundamentals

## 1. What Is a Network?

A **computer network** is a group of two or more devices connected through wired or wireless communication links so they can exchange data and share resources.

Network devices can communicate, share files, access applications, use shared printers and connect to other networks.

### Examples

- Two computers connected through a network switch.
- A smartphone connected to a Wi-Fi router.
- Computers and printers connected in an office.
- Different company branches connected through a WAN.

### Main Components of a Network

A typical network includes:

| Component | Description | Examples |
|---|---|---|
| End Devices | Devices that send or receive data | Computers, laptops, printers, servers |
| Networking Devices | Devices that connect networks or forward traffic | Switches, routers, access points |
| Transmission Media | The medium through which data travels | Ethernet, fiber-optic cable, wireless signals |
| Protocols | Rules that allow devices to communicate | Ethernet, IP, TCP, UDP |

Detailed networking-device functions will be covered in Lesson 04.

### Why Do We Use Networks?

- Resource sharing
- File and data sharing
- Internet access
- Communication between users and devices
- Centralized management
- Access to shared applications and services

---

## 2. Types of Networks

Networks are commonly classified according to their geographical coverage, purpose and communication requirements.

Four commonly discussed network types are:

1. PAN — Personal Area Network
2. LAN — Local Area Network
3. MAN — Metropolitan Area Network
4. WAN — Wide Area Network

### 2.1 PAN — Personal Area Network

**PAN** stands for Personal Area Network.

A PAN connects personal devices around an individual, usually over a short distance.

**Examples:**

- Smartphone connected to wireless earbuds.
- Smartwatch connected to a mobile phone.
- Laptop connected to a Bluetooth mouse.
- Devices communicating through a personal hotspot.

**Characteristics:**

- Covers a very small geographical area.
- Usually connects devices belonging to one person.
- Commonly uses Bluetooth, USB and Wi-Fi technologies.
- Designed for personal-device communication.

**Real-world example:**

When you connect wireless earbuds to your smartphone through Bluetooth, the devices form a personal area network.

### 2.2 LAN — Local Area Network

**LAN** stands for Local Area Network.

A LAN connects devices within a limited geographical area, such as a home, office, school, computer laboratory or building.

**Examples:**

- A university computer laboratory.
- Office computers connected through switches.
- Home devices connected to a Wi-Fi router.
- Computers sharing a network printer.

**Characteristics:**

- Covers a limited geographical area.
- Usually managed by an individual or organization.
- Commonly uses Ethernet and Wi-Fi.
- Supports communication between local devices.
- Can provide access to shared files, printers and servers.

**Real-world example:**

An office has 20 computers, two printers and a server connected through network switches. These devices form part of the office LAN.

**Common LAN technologies and equipment:**

- Ethernet
- Wi-Fi
- Network switches
- Routers
- Wireless access points
- Network Interface Cards (NICs)

### 2.3 MAN — Metropolitan Area Network

**MAN** stands for Metropolitan Area Network.

A MAN connects multiple LANs across a city or metropolitan area.

It is generally larger than a typical LAN but smaller in geographical scope than a WAN.

**Examples:**

- A university connecting campuses across a city.
- A company connecting several offices within one metropolitan area.
- A city-wide fiber-optic network.
- Government departments connected through metropolitan infrastructure.

**Characteristics:**

- Covers a city or metropolitan region.
- Connects multiple LANs or locations.
- May use fiber-optic infrastructure and Metro Ethernet.
- Can be operated by an organization or a telecommunications service provider.

**Real-world example:**

A university has three campuses in different parts of the same city. Each campus operates its own LAN, and the campuses are interconnected through a metropolitan fiber network.

### 2.4 WAN — Wide Area Network

**WAN** stands for Wide Area Network.

A WAN connects networks across large geographical distances, such as different cities, countries or continents.

WANs allow organizations to communicate between geographically separated locations.

**Examples:**

- A bank connecting branches across Pakistan.
- A multinational company connecting international offices.
- A company connecting its headquarters with remote branches.
- The Internet.

**Characteristics:**

- Covers large geographical areas.
- Connects geographically separated networks.
- Often relies on telecommunications service providers.
- Uses routers and WAN connectivity technologies.
- Requires appropriate routing and security configurations.

**Real-world example:**

A bank has branches in Islamabad, Lahore, Karachi and Dubai. Its branches communicate through interconnected networks using WAN connectivity.

**Common WAN technologies and solutions:**

- Leased lines
- MPLS
- Site-to-site VPN
- SD-WAN
- Fiber-optic WAN links
- Other service-provider connectivity solutions

---

## 3. Comparison of PAN, LAN, MAN and WAN

| Feature | PAN | LAN | MAN | WAN |
|---|---|---|---|---|
| Full Form | Personal Area Network | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Personal space | Home, office or building | City or metropolitan area | Countries or continents |
| Main Purpose | Connect personal devices | Connect local devices | Interconnect networks across a city | Connect geographically distant networks |
| Example | Phone and smartwatch | Office network | University campuses across a city | Bank branches across countries |
| Common Technologies | Bluetooth, USB, Wi-Fi | Ethernet, Wi-Fi | Metro Ethernet, fiber | MPLS, VPN, leased lines |
| Typical Management | Individual | Individual or organization | Organization or service provider | Organization and service providers |

### Geographical Coverage — Conceptual Diagram

```text
PAN
Personal Devices
      |
      v
LAN
Home / Office / Building
      |
      v
MAN
City / Metropolitan Area
      |
      v
WAN
Countries / Continents
```

**Important:** This diagram represents increasing geographical coverage. Real networks do not always follow this strict hierarchy. For example, a WAN can connect LANs directly without requiring a separately classified MAN.

---

## 4. Why Network Types Matter to a Network Engineer

A Network Engineer must understand network types because network size, geographical coverage and business requirements influence network design, connectivity, equipment selection, security and troubleshooting.

### 4.1 Network Design

Network Engineers select suitable technologies according to the network's size and requirements.

**Examples:**

- Small office: LAN design.
- Multiple city offices: Metropolitan connectivity may be required.
- International branches: WAN connectivity.

### 4.2 Device and Technology Selection

Different network environments may require different equipment and connectivity solutions.

| Network Type | Common Equipment or Technologies |
|---|---|
| PAN | Bluetooth adapters, smartphones, personal devices |
| LAN | Switches, routers, access points, Ethernet |
| MAN | Routers, fiber-optic infrastructure, Metro Ethernet |
| WAN | Routers, firewalls, leased lines, MPLS, VPN |

The exact equipment depends on the network design rather than the network category alone.

### 4.3 IP Addressing and Routing

Organizations commonly use different IP networks or subnets at different locations.

For example:

- Islamabad office: `192.168.10.0/24`
- Lahore office: `192.168.20.0/24`
- Karachi office: `192.168.30.0/24`

Routers forward traffic between these separate IP networks according to their routing tables.

Detailed IPv4 addressing and subnetting will be covered in the dedicated lessons.

### 4.4 Network Security

Each network environment requires suitable security controls.

| Network Type | Example Security Considerations |
|---|---|
| PAN | Bluetooth pairing and device security |
| LAN | VLANs, access control and port security |
| MAN | Secure connections between locations |
| WAN | VPNs, firewalls and secure routing |

### 4.5 Network Troubleshooting

Understanding network scope helps engineers identify where a connectivity problem may exist.

**Example:**

Computers in an office can communicate with each other, but users cannot access a remote company branch.

The local LAN may be working correctly. The engineer should investigate the router, WAN connection, routing configuration and relevant security policies.

---

## 5. Practical Understanding — Real-World Scenarios

### Scenario 1 — Personal Devices

You connect:

- Smartphone
- Smartwatch
- Bluetooth earbuds

**Network type:** PAN

**Reason:** These are personal devices communicating over a short distance.

### Scenario 2 — Office Network

An office has:

- 20 computers
- 2 network printers
- 1 server
- 2 switches
- 1 router

All devices communicate within the office.

**Network type:** LAN

**Reason:** The devices are connected within a limited geographical area.

### Scenario 3 — University Campuses

A university has three campuses in different parts of the same city. Each campus has its own LAN, and the campuses are interconnected through a city-wide fiber network.

**Network type:** MAN

**Reason:** Multiple LANs are connected across a metropolitan area.

### Scenario 4 — International Company

A company has offices in:

- Pakistan
- Saudi Arabia
- United Kingdom
- United States

The company connects its offices so employees can access shared resources and communicate across locations.

**Network type:** WAN

**Reason:** The network connects geographically distant locations across countries.

---

## 6. Practical Assignment — Identify Network Types Around You

Complete the following activities to connect the concepts with real-world environments.

### Task 1 — Identify Personal Area Network Devices

Identify at least three personal devices that can communicate through Bluetooth, USB or Wi-Fi.

Record their connection methods.

### Task 2 — Identify Your Home LAN

Observe your home network and identify:

- Router or wireless access point.
- Connected smartphones and computers.
- Any Ethernet-connected devices.
- Any wireless-connected devices.

### Task 3 — Draw a Home Network Diagram

Use draw.io to create a simple home LAN diagram.

Include:

- Internet connection.
- Router.
- Switch, if available.
- Computers.
- Smartphones.
- Other connected devices.

### Task 4 — Identify MAN and WAN Examples

Write one realistic example of each:

- MAN connecting locations within a city.
- WAN connecting locations across different cities or countries.

### Task 5 — Explain Network Interconnection

Write a short explanation of how routers help connect different IP networks.

---

## 7. Documentation and Evidence

Create a folder named:

`Lesson-02-Network-Types`

Save your practical work in Microsoft Word and include:

1. PAN, LAN, MAN and WAN comparison table.
2. Your home LAN diagram.
3. Real-world examples of all four network types.
4. A short explanation of how routers connect different networks.
5. Screenshots of your completed diagram.

**Documentation tip:** Use clear labels, meaningful device names and readable connections in your network diagram. Avoid adding devices that are not part of your actual design.

---

## 8. Quick Revision

1. A network connects devices so they can communicate and share resources.
2. PAN connects personal devices over a short distance.
3. LAN connects devices within a limited area, such as a home or office.
4. MAN connects multiple networks across a metropolitan area.
5. WAN connects networks over large geographical distances.
6. Ethernet and Wi-Fi are commonly used in LANs.
7. Routers forward traffic between different IP networks.
8. WAN connectivity may use leased lines, MPLS, VPNs and other technologies.
9. The Internet is a large global network and a common example of WAN connectivity.
10. Network Engineers use network-type concepts when planning network design, connectivity, security and troubleshooting.

---

## Previous and Next Lessons

- **Previous Lesson:** [Lesson 01 — Network Adapter and IP Configuration in Windows](01-Network-Adapter-and-IP-Configuration-in-Windows.md)
- **Next Lesson:** [Lesson 03 — Network Topologies](03-Network-Topologies.md)
