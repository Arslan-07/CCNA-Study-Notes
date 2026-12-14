# Lesson 05 — Network Interface Card (NIC)

**Section:** Computer Hardware Fundamentals

---

## 1. What Is a NIC?

NIC stands for **Network Interface Card**. It is a hardware component that allows a computer or another device to connect to a network.

A NIC enables devices to send and receive data over wired or wireless networks.

It may be integrated into the motherboard or installed as a separate adapter.

### Main Functions

- Connects a device to a network.
- Sends and receives network data.
- Provides a network interface to the operating system.
- Uses MAC addressing for communication at the Data Link Layer.
- Handles the transmission and reception of network frames.
- Converts data into signals suitable for the network medium.

**Example:**

When you connect your computer to a switch using an Ethernet cable, the NIC handles the computer's wired network connection.

---

## 2. Types of NIC

NICs are available in different types depending on their connection method and installation.

### 2.1 Wired NIC

- Uses an Ethernet cable.
- Connects computers to switches and routers.
- Commonly uses an RJ45 connector for copper Ethernet.
- Provides reliable wired network connectivity.

### 2.2 Wireless NIC

- Connects devices through Wi-Fi.
- Uses radio signals instead of Ethernet cables.
- Common in laptops, smartphones and wireless desktop computers.

### 2.3 Integrated NIC

- Built directly into the motherboard or system hardware.
- Does not normally require a separate network card.
- Common in modern computers.

### 2.4 Dedicated NIC

- Installed separately in a computer.
- Can connect through PCIe or USB, depending on the adapter.
- Used when additional ports or network capabilities are required.

### Comparison

| NIC Type | Connection or Installation |
|---|---|
| Wired NIC | Ethernet cable |
| Wireless NIC | Wi-Fi |
| Integrated NIC | Built into motherboard or system |
| Dedicated NIC | Separate adapter or expansion card |

**Note:** These categories can overlap. For example, an integrated NIC can be wired, while a dedicated NIC can be wired or wireless.

---

## 3. How Does a NIC Work?

A NIC manages a computer's connection to a network. It works with the operating system, network driver and network communication protocols to send and receive data.

### Basic Working Process

1. **Application Data:** An application creates data to send.
2. **Operating System:** The operating system prepares network communication.
3. **Network Driver:** The driver communicates with the NIC.
4. **Frame Transmission:** The NIC handles the transmission of network frames.
5. **Network Medium:** The cable or wireless medium carries the signals to another device.
6. **Frame Reception:** The receiving NIC processes incoming frames and passes the received data to its operating system.

### Example — PC1 Communicating with PC2

```text
+------------------+                 +------------------+
|       PC1        |                 |       PC2        |
|                  |                 |                  |
|      NIC 1       |                 |      NIC 2       |
+------------------+                 +------------------+
         |                                     |
         |                                     |
         +----------------+--------------------+
                          |
                    +-------------+
                    |   SWITCH    |
                    +-------------+
```

### Explanation

- PC1 sends an Ethernet frame through its NIC.
- The switch receives the frame.
- The switch examines the destination MAC address.
- It forwards the frame through the appropriate port when its forwarding information is available.
- PC2 receives the frame through its NIC.

**Important:**

- A NIC sends and receives network data.
- A Layer 2 switch forwards Ethernet frames.
- A router forwards IP packets between different networks.

---

## 4. MAC Address

MAC stands for **Media Access Control**.

A MAC address is a link-layer address used to identify a network interface on a local network.

A standard Ethernet MAC address is 48 bits (6 bytes) long and is usually written as six pairs of hexadecimal characters.

### Example

```text
00:1A:2B:3C:4D:5E
```

### MAC Address Structure

A traditional globally assigned MAC address contains:

- **First 24 bits:** Organizationally Unique Identifier (OUI), associated with the organization assigned the address block.
- **Last 24 bits:** Interface-specific portion within that assigned block.

### Important MAC Address Details

- A MAC address is commonly used for local Ethernet frame delivery.
- Ethernet switches use source MAC addresses to learn which devices are reachable through their ports.
- Switches use destination MAC addresses when forwarding Ethernet frames.
- Devices can use locally administered or randomized MAC addresses.
- A MAC address is not always a permanent or globally unique hardware identity.

### MAC Address vs IP Address

| MAC Address | IP Address |
|---|---|
| Used at Layer 2 | Used at Layer 3 |
| Identifies a network interface on a local link | Provides logical network addressing |
| Standard Ethernet MAC is 48 bits | IPv4 is 32 bits; IPv6 is 128 bits |
| Used by switches for Ethernet forwarding | Used by routers for packet forwarding |

### Real-Life Example

Think of an IP address as a delivery location and a MAC address as the local interface identifier used to deliver an Ethernet frame on the local network.

**Important:** MAC addressing and IP addressing work together, but they serve different purposes.

---

## 5. NIC Speed

NIC speed refers to the data transfer rate supported by a network interface.

### Common Ethernet Speeds

| Speed | Description |
|---|---|
| 10 Mbps | Basic Ethernet |
| 100 Mbps | Fast Ethernet |
| 1 Gbps | Gigabit Ethernet |
| 2.5 Gbps | 2.5 Gigabit Ethernet |
| 10 Gbps | 10 Gigabit Ethernet |

### Factors Affecting NIC Link Speed

1. NIC hardware capability.
2. Switch port speed.
3. Ethernet cable category and quality.
4. Network configuration.
5. Link conditions and supported duplex mode.

### Half-Duplex vs Full-Duplex

**Half-Duplex**

Data can travel in both directions, but not at the same time.

**Full-Duplex**

Data can travel in both directions simultaneously.

### Auto-Negotiation

Auto-negotiation allows connected Ethernet devices to agree on compatible link settings, such as speed and duplex mode.

**Important:** NIC link speed is not the same as Internet speed. Your Internet connection may be slower than the Ethernet link between your computer and switch or router.

---

## 6. Practical 01 — Identify Your NIC in Windows

**Objective:** Identify the network adapters installed on your computer.

### Method 01 — Using Device Manager

1. Press `Windows + R`.
2. Type `devmgmt.msc`.
3. Press Enter.
4. Expand **Network adapters**.
5. Check the available network adapters.

### Method 02 — Using PowerShell

Open PowerShell and run:

```powershell
Get-NetAdapter
```

For detailed information:

```powershell
Get-NetAdapter |
Format-List Name, InterfaceDescription, Status, LinkSpeed, MacAddress
```

### Practical Record

| Information | Your Result |
|---|---|
| Adapter Name | |
| Adapter Model | |
| Status | |
| Link Speed | |
| MAC Address | |

**Note:** A computer can have multiple network adapters, including Ethernet, Wi-Fi and virtual adapters.

---

## 7. Practical 02 — Find MAC Address Using CMD

**Objective:** Find the MAC address of your network adapter using Command Prompt.

### Method 01 — Using ipconfig

1. Open Command Prompt.
2. Execute:

```cmd
ipconfig /all
```

3. Find your active network adapter.
4. Look for **Physical Address**.

### Example Output

```text
Ethernet adapter Ethernet:

Physical Address. . . . . . . . . : 00-1A-2B-3C-4D-5E
```

### Method 02 — Using getmac

Run:

```cmd
getmac /v
```

For detailed list format:

```cmd
getmac /v /fo list
```

**Important:** A computer can have multiple network adapters, and each adapter can have its own MAC address. Virtual adapters may also appear in the output.

---

## 8. Troubleshooting — Common NIC Problems

NIC problems can prevent a computer from connecting to a network.

### Common Problems and Solutions

| Problem | Possible Solution |
|---|---|
| NIC Disabled | Enable the adapter in Network Connections or Device Manager. |
| Missing Driver | Install the correct driver from the computer or adapter manufacturer's official website. |
| Cable Disconnected | Check the Ethernet cable and reconnect it properly. |
| No Network Connection | Check NIC status, IP configuration and switch/router connection. |
| Incorrect Link Speed | Check cable quality, port capability and auto-negotiation settings. |
| IP Address Problem | Check DHCP settings and IP configuration. |

### Useful Troubleshooting Commands

**1. Check IP Configuration**

```cmd
ipconfig /all
```

Displays IP addresses, subnet masks, default gateways, DNS servers and adapter information.

**2. Release DHCP IPv4 Address**

```cmd
ipconfig /release
```

Releases the current DHCP-assigned IPv4 configuration.

**3. Renew DHCP IPv4 Address**

```cmd
ipconfig /renew
```

Requests a new IPv4 configuration from the DHCP server.

*Note: Use release and renew for DHCP-configured IPv4 adapters.*

**4. Test the Local TCP/IP Stack**

```cmd
ping 127.0.0.1
```

This tests the local TCP/IP stack. It does not verify the physical NIC, Ethernet cable or connection to another device.

**5. Test the Default Gateway**

```cmd
ping 192.168.1.1
```

Replace `192.168.1.1` with your actual default gateway address.

This checks whether your computer can communicate with its configured gateway.

### Recommended Troubleshooting Sequence

1. **Physical Connection:** Check the Ethernet cable, connector and switch port.
2. **NIC Status:** Check whether the network adapter is enabled.
3. **Driver:** Check driver installation and status.
4. **Link Status:** Verify whether the NIC has established a network link.
5. **IP Configuration:** Check IP address, subnet mask and default gateway.
6. **Connectivity Testing:** Use ping to test communication with the gateway and other destinations.

**Troubleshooting Tip:** A successful ping to `127.0.0.1` does not prove that the NIC is working correctly. Continue checking the physical connection, adapter status and IP configuration.

---

## 9. Quick Revision

| Topic | Key Point |
|---|---|
| NIC | Hardware interface that connects a device to a network. |
| Wired NIC | Uses Ethernet cable. |
| Wireless NIC | Uses Wi-Fi radio signals. |
| Integrated NIC | Built into system hardware. |
| Dedicated NIC | Installed as a separate adapter. |
| MAC Address | Link-layer address used for local network communication. |
| Ethernet MAC | Standard address is 48 bits. |
| NIC Speed | Describes supported network link data rate. |
| Full-Duplex | Sends and receives data simultaneously. |
| Auto-Negotiation | Agrees on compatible Ethernet link settings. |
| Device Manager | Helps identify and inspect network adapters. |
| PowerShell | Provides commands to inspect NIC properties. |
| Troubleshooting | Checks physical connection, driver, link and IP configuration. |

---

## 10. Knowledge Check

1. What is a Network Interface Card?
2. What is the difference between a wired NIC and a wireless NIC?
3. What is the difference between an integrated NIC and a dedicated NIC?
4. What is the role of a NIC in network communication?
5. What is a MAC address?
6. How many bits are in a standard Ethernet MAC address?
7. What is the difference between a MAC address and an IP address?
8. What is the difference between half-duplex and full-duplex?
9. What does auto-negotiation do?
10. Which Windows tool can be used to identify network adapters?
11. Which CMD command displays detailed adapter and IP information?
12. Why does a successful ping to `127.0.0.1` not prove that the physical NIC is working?

---

## 11. Learning Method

**Learn → Understand → Verify → Document → Publish**

Understand NIC operation, identify your computer's network adapters, record their MAC addresses and link speeds, and practise the troubleshooting sequence.

---

**Previous Lesson:** Lesson 04 — Motherboard

**Next Lesson:** Lesson 06 — HDD and SSD
