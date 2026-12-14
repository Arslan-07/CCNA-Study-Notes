
# Lesson 17 — Network Types (PAN, LAN, MAN & WAN)

## 1. What is a Network?

A Network is a group of two or more devices connected together to communicate and share resources.

These devices can exchange data, share files, access the Internet, and use shared resources such as printers and servers.

**Examples:**

- Two computers connected through a switch.
- A mobile phone connected to a Wi-Fi router.
- Computers connected in an office.
- Different branch offices connected through a WAN.

### Main Components of a Network

1. **End Devices:** Computers, laptops, printers, smartphones and servers.
2. **Networking Devices:** Switches, routers, access points and firewalls.
3. **Transmission Media:** Ethernet cables, fiber-optic cables and wireless signals.
4. **Protocols:** Rules that allow devices to communicate, such as TCP/IP.

### Why Do We Use Networks?

- Resource Sharing
- File Sharing
- Internet Access
- Communication
- Centralized Management
- Data Sharing

## 2. Types of Networks

Networks are commonly classified by their geographical coverage and purpose.

The four common types are PAN, LAN, MAN and WAN.

### 1. PAN — Personal Area Network

PAN stands for Personal Area Network.

It is a small network used to connect personal devices around one person.

**Examples:**

- Smartphone connected to wireless earbuds.
- Smartwatch connected to a mobile phone.
- Laptop connected to a Bluetooth mouse.
- Mobile phone sharing Internet through Bluetooth.

**Characteristics:**

- Very small coverage area.
- Usually connects personal devices.
- Can use Bluetooth, USB or Wi-Fi technologies.
- Commonly used for personal communication.

**Real-Life Example:** When you connect your wireless earbuds to your smartphone through Bluetooth, you are using a PAN.

### 2. LAN — Local Area Network

LAN stands for Local Area Network.

It connects devices within a limited geographical area, such as a home, office, school, laboratory or building.

**Examples:**

- Computer lab in a university.
- Office computers connected through switches.
- Home devices connected to a Wi-Fi router.
- Computers sharing a network printer.

**Characteristics:**

- Covers a limited geographical area.
- Usually managed by one organization or individual.
- Can use Ethernet and Wi-Fi.
- Provides high-speed local communication.
- Can share files, printers and servers.

**Real-Life Example:** In an office, 20 computers connected through switches form a LAN.

**Important LAN Devices:**

- Switch
- Router
- Wireless Access Point
- Network Interface Card (NIC)
- Ethernet Cable

### 3. MAN — Metropolitan Area Network

MAN stands for Metropolitan Area Network.

It connects multiple LANs across a city or a large metropolitan area.

**Examples:**

- University campuses connected across a city.
- Government offices connected in different parts of a city.
- A company connecting multiple city offices.
- City-wide fiber-optic networks.

**Characteristics:**

- Covers a city or metropolitan area.
- Connects multiple LANs.
- Often uses fiber-optic infrastructure.
- May be operated by an organization or service provider.

**Real-Life Example:** A university has three campuses in different areas of the same city. All campuses are connected through a MAN.

### 4. WAN — Wide Area Network

WAN stands for Wide Area Network.

It connects networks over large geographical distances, such as different cities, countries or continents.

**Examples:**

- A bank connecting branches across Pakistan.
- A multinational company connecting international offices.
- A company connecting its headquarters with remote branches.
- The Internet.

**Characteristics:**

- Covers large geographical areas.
- Connects multiple LANs and sometimes MANs.
- Can use leased lines, fiber, MPLS, VPNs and other WAN technologies.
- Often depends on telecommunications service providers.
- Requires routing between different networks.

**Real-Life Example:** A bank has branches in Islamabad, Lahore, Karachi and Dubai. Connecting these branches creates a WAN.

**Important WAN Technologies:**

- Leased Lines
- MPLS
- Site-to-Site VPN
- SD-WAN
- Fiber-Optic WAN Links

## 3. Quick Comparison

| Feature | PAN | LAN | MAN | WAN |
|---|---|---|---|---|
| Full Form | Personal Area Network | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Personal space | Building or campus | City | Countries or continents |
| Main Purpose | Personal devices | Local communication | Connect city networks | Connect distant networks |
| Example | Phone and smartwatch | Office network | City-wide university network | Bank branches across countries |
| Common Technology | Bluetooth, USB | Ethernet, Wi-Fi | Fiber, Metro Ethernet | MPLS, VPN, Leased Lines |

### Network Coverage — Simple Diagram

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

**Note:** This diagram represents increasing geographical coverage. In real networks, these categories are not always arranged in a strict hierarchy.

## 4. Why Are Network Types Important for a Network Engineer?

A Network Engineer must understand network types because different networks require different designs, devices, technologies and management approaches.

### 1. Network Design

An engineer must select suitable network equipment and technologies according to the network size and requirements.

**Example:**

- Small office: LAN
- Multiple city offices: MAN connectivity
- International branches: WAN

### 2. Device Selection

Different networks require different networking devices and infrastructure.

| Network | Common Equipment |
|---|---|
| PAN | Bluetooth Adapter, Smartphone |
| LAN | Switch, Router, Access Point |
| MAN | Routers, Fiber Equipment |
| WAN | Routers, Firewalls, WAN Links |

### 3. IP Addressing and Routing

Network Engineers must plan IP addressing and routing between networks.

For example, a company may use different IP subnets for its Islamabad, Lahore and Karachi offices.

Routers help forward traffic between these networks.

### 4. Network Security

Different network types require appropriate security controls.

Examples:

- PAN: Bluetooth security.
- LAN: VLANs, Access Control Lists and Port Security.
- MAN: Secure connectivity between sites.
- WAN: VPNs, Firewalls and secure routing.

### 5. Troubleshooting

Network Engineers must identify where a connectivity problem exists.

**Example:**

If computers in an office can communicate locally but cannot access a remote branch, the problem may be related to the router, WAN link or routing configuration.

## 5. Practical Understanding

Let's understand PAN, LAN, MAN and WAN through real-world scenarios.

### Scenario 1 — Personal Devices

You connect:

- Smartphone
- Smartwatch
- Bluetooth Earbuds

**Question:** Which network type is this?

**Answer:** PAN.

### Scenario 2 — Office Network

An office has:

- 20 Computers
- 2 Network Printers
- 1 Server
- 2 Switches
- 1 Router

All devices communicate within the office.

**Answer:** LAN.

### Scenario 3 — University Campuses

A university has three campuses in different parts of the same city. Each campus has its own LAN, and all campuses are connected through a city-wide fiber network.

**Answer:** MAN.

### Scenario 4 — International Company

A company has offices in:

- Pakistan
- Saudi Arabia
- United Kingdom
- United States

All offices are connected through a company network.

**Answer:** WAN.

### Practical Task — Identify Network Types Around You

Observe your daily environment and identify these networks:

| Situation | Network Type |
|---|---|
| Mobile connected to Bluetooth earbuds | PAN |
| Home Wi-Fi network | LAN |
| University buildings connected across a city | MAN |
| Bank branches connected across countries | WAN |

### Practical Assignment

Complete these tasks:

1. Identify three devices connected to your home network.
2. Identify whether your home network uses Ethernet, Wi-Fi or both.
3. Draw a simple home LAN diagram using draw.io.
4. Identify the router, switch and end devices in your diagram.
5. Write one real-world example each of PAN, LAN, MAN and WAN.
6. Explain how a company can connect its offices in different cities.

### Documentation Task

Create a folder named:

`Lesson-17-Network-Types`

Save your practical work in Word and include:

- A PAN, LAN, MAN and WAN comparison table.
- Your home network diagram.
- Real-world examples.
- A short explanation of how routers connect different networks.

---

## Lesson 17 — Quick Revision

1. A Network connects devices for communication and resource sharing.
2. PAN connects personal devices over a small area.
3. LAN connects devices within a limited area, such as an office.
4. MAN connects multiple networks across a metropolitan area.
5. WAN connects networks over large geographical distances.
6. Routers forward traffic between different IP networks.
7. The Internet is the largest commonly used example of a WAN.
8. Network Engineers use these concepts for network design, routing, security and troubleshooting.
