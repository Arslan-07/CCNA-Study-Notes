
# Lesson 16 — Network Adapter & IP Configuration in Windows

## 1. What is a Network Adapter?

A Network Adapter is a hardware component that connects a computer to a network.

It allows a computer to send and receive data over a network. It can connect through a cable or wireless signals.

**Example:** When you connect your laptop to Wi-Fi or plug in an Ethernet cable, the network adapter provides the connection.

### Types of Network Adapters

**1. Ethernet Adapter**

- Connects a computer to a network using an Ethernet cable.
- Commonly uses an RJ-45 port.
- Provides a stable and reliable connection.
- Common in offices, labs, and data centers.

**2. Wireless Network Adapter (Wi-Fi)**

- Connects a computer to a network wirelessly.
- Uses radio signals instead of physical cables.
- Allows mobility and flexible connectivity.
- Common in laptops, smartphones, and tablets.

**3. USB Network Adapter**

- Connects to a computer through a USB port.
- Can provide Ethernet or Wi-Fi connectivity.
- Useful when a built-in network adapter is unavailable or damaged.

**4. Virtual Network Adapter**

- A software-based network interface created by an operating system or virtualization software.
- Commonly used in virtual machines, VPNs, and network labs.
- Allows virtual systems to communicate over networks.

## 2. Ethernet vs Wi-Fi

Ethernet and Wi-Fi are two common technologies used to connect devices to a network.

| Feature | Ethernet | Wi-Fi |
|---|---|---|
| Connection | Physical cable | Wireless signals |
| Stability | Generally more stable | Can be affected by interference |
| Mobility | Limited by cable | Allows mobility |
| Security | Physical access and network controls | Uses wireless security such as WPA2/WPA3 |
| Common Use | Offices, servers, labs | Homes, laptops, mobile devices |

**Example:**

- A desktop computer connected to a switch through an Ethernet cable uses Ethernet.
- A laptop connected to a wireless router uses Wi-Fi.

**Important:** Ethernet is not automatically faster in every situation. Actual performance depends on link speed, equipment, signal conditions, and network configuration.

## 3. What is an IP Address?

An IP Address (Internet Protocol Address) is a logical address assigned to a network interface.

It identifies a device's network interface and helps deliver data between networks.

**Example:**

`192.168.1.10`

This is an example of a private IPv4 address.

### Types of IP Addresses

**1. IPv4**

- Uses 32 bits.
- Written in four decimal numbers separated by dots.
- Each number ranges from 0 to 255.
- Example: `192.168.1.10`

**2. IPv6**

- Uses 128 bits.
- Written in hexadecimal format.
- Uses colons to separate groups.
- Example: `2001:db8::1`

### MAC Address vs IP Address

A MAC address is a Layer 2 address, while an IP address is a Layer 3 logical address.

| Feature | MAC Address | IP Address |
|---|---|---|
| Layer | Layer 2 | Layer 3 |
| Purpose | Local network delivery | Communication across networks |
| Format | Usually 48-bit hexadecimal | IPv4: 32-bit |
| Example | `A4-B1-C1-22-33-44` | `192.168.1.10` |
| Assignment | Usually assigned to the interface | Assigned manually or through DHCP |

**Important:**

- MAC addresses are used for communication on a local network.
- IP addresses help devices communicate across different networks.
- MAC addresses can be changed or randomized in some systems.

## 4. What is a Subnet Mask?

A Subnet Mask identifies which part of an IPv4 address represents the network and which part represents the host.

It helps a device determine whether a destination IP address belongs to its local network or another network.

**Example:**

- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- CIDR Prefix: `/24`

In this example:

- Network Address: `192.168.1.0`
- Host Address: `10`
- Network Prefix: `/24`

A computer uses the IP address and subnet mask together to determine whether it should send data directly to a local device or through its default gateway.

### Common Subnet Masks

| CIDR | Subnet Mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |

## 5. What is a Default Gateway?

A Default Gateway is the device that forwards traffic from a local network to other networks when no more specific route is available.

In most home and small office networks, the default gateway is the router's local IP address.

**Example:**

```text
Computer
IP: 192.168.1.10
       |
       | Local Network
       |
Router — Default Gateway
IP: 192.168.1.1
       |
       |
Other Networks / Internet
```

When the computer communicates with a device outside its local subnet, it sends the traffic to the default gateway.

**Important:** A default gateway is not necessarily the Internet itself. It is the next-hop router used to reach other networks.

## 6. What is a DNS Server?

DNS stands for Domain Name System.

A DNS Server translates domain names into IP addresses so computers can locate services on a network.

**Example:**

You enter:

`www.google.com`

Your computer uses DNS to find the IP address associated with that domain name.

### How DNS Works

1. You enter a website name in your browser.
2. Your computer checks available DNS information, including its cache.
3. If needed, it sends a query to a DNS resolver.
4. The resolver finds the required IP address.
5. Your computer uses that IP address to connect to the website.

### Common DNS Servers

| DNS Provider | IPv4 Address |
|---|---|
| Google DNS | 8.8.8.8 |
| Google DNS | 8.8.4.4 |
| Cloudflare DNS | 1.1.1.1 |
| Cloudflare DNS | 1.0.0.1 |

**Important:** DNS resolves names to IP addresses. It does not provide the actual Internet connection.

## 7. DHCP vs Static IP

An IP address can be assigned automatically through DHCP or manually through static configuration.

### DHCP (Dynamic Host Configuration Protocol)

DHCP automatically provides IP configuration to network devices.

It can provide:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

**Example:**

A laptop connects to Wi-Fi and automatically receives:

- IP: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Gateway: `192.168.1.1`
- DNS: `192.168.1.1`

### Static IP

A Static IP is configured manually by an administrator or user.

**Example:**

- IP: `192.168.1.50`
- Subnet Mask: `255.255.255.0`
- Gateway: `192.168.1.1`
- DNS: `8.8.8.8`

### DHCP vs Static IP

| Feature | DHCP | Static IP |
|---|---|---|
| Configuration | Automatic | Manual |
| Management | Easier for many devices | Requires manual planning |
| IP Changes | Can change | Usually remains fixed |
| Common Use | User computers, phones | Servers, network devices |
| Risk | DHCP server failure | Incorrect manual settings or IP conflicts |

**Important:** DHCP reservations can assign a predictable IP address to a device while keeping configuration centrally managed.

## 8. Practical Lab — Inspect Your Windows Network Adapter

**Objective:** Identify your network adapters and inspect their IP configuration using Windows tools.

### Practical 01 — Open Network Connections

1. Press `Windows + R`.
2. Type `ncpa.cpl`.
3. Press Enter.
4. Network Connections window will open.
5. Identify available adapters:
   - Ethernet
   - Wi-Fi
   - Virtual adapters (if available)

Observe which adapter is connected and which one is disconnected.

### Practical 02 — Open Command Prompt

1. Press `Windows + R`.
2. Type `cmd`.
3. Press Enter.

### Practical 03 — Check Basic IP Configuration

Run:

```cmd
ipconfig
```

This command displays basic IP configuration for active network adapters.

Observe:

- IPv4 Address
- Subnet Mask
- Default Gateway

### Practical 04 — Check Complete IP Configuration

Run:

```cmd
ipconfig /all
```

This command displays detailed network information.

Observe:

- Adapter Description
- Physical Address (MAC)
- DHCP Enabled
- IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Servers
- DHCP Server

### Practical 05 — Check Network Adapter Status

Open PowerShell and run:

```powershell
Get-NetAdapter
```

This command displays:

- Interface Name
- Interface Description
- Status
- Link Speed
- MAC Address

### Practical 06 — Check IP Configuration Using PowerShell

Run:

```powershell
Get-NetIPConfiguration
```

This command displays IP configuration for network interfaces.

### Practical 07 — Check DNS Configuration

Run:

```cmd
nslookup google.com
```

This command queries DNS to resolve a domain name.

### Practical 08 — Test Network Connectivity

Run:

```cmd
ping 127.0.0.1
```

This tests the local TCP/IP stack.

Then run:

```cmd
ping 8.8.8.8
```

This tests connectivity to Google's public DNS IP address, provided the network allows ICMP traffic.

Finally:

```cmd
ping google.com
```

This tests connectivity using a domain name and involves DNS resolution.

**Important:** A failed ping does not always mean the network is down. Firewalls or network policies may block ICMP traffic.

### Practical Record

Record your actual system information:

| Information | Your Result |
|---|---|
| Adapter Name |      |
| Adapter Type |      |
| Connection Status |      |
| MAC Address |      |
| IPv4 Address |      |
| Subnet Mask |       |
| Default Gateway |      |
| DNS Server |      |
| DHCP Enabled |      |
| Link Speed |      |

## 9. Practical Assignment

Complete these tasks on your own Windows computer:

1. Identify all available network adapters.
2. Find your active Ethernet or Wi-Fi adapter.
3. Find its MAC address.
4. Find its IPv4 address.
5. Identify its subnet mask.
6. Find its default gateway.
7. Identify the configured DNS server.
8. Check whether DHCP is enabled.
9. Find the adapter's link speed.
10. Test connectivity using `ping` and DNS using `nslookup`.

### Documentation Task

Create a folder named:

`Lesson-16-Network-Adapter-IP-Configuration`

Save your findings in a Word document and include screenshots of:

- Network Connections window.
- `ipconfig /all` output.
- `Get-NetAdapter` output.
- Successful or failed ping test.

**Safety Note:** Do not change your IP address, gateway, or DNS settings during this inspection lab. First understand and document your existing configuration.

---

## Lesson 16 — Quick Revision

1. Network Adapter connects a computer to a network.
2. Ethernet uses cables; Wi-Fi uses wireless signals.
3. IP Address is a logical network address.
4. MAC Address works at Layer 2; IP Address works at Layer 3.
5. Subnet Mask separates network and host portions of an IPv4 address.
6. Default Gateway forwards traffic toward other networks.
7. DNS translates domain names into IP addresses.
8. DHCP automatically provides IP configuration.
9. Static IP is configured manually.
10. `ipconfig /all` displays detailed Windows network configuration.
11. 
