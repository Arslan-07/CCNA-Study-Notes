
# Lesson 04 & 05 — Motherboard and NIC

This document covers two important computer hardware components: the Motherboard and Network Interface Card (NIC). It explains their functions, components, working principles, networking roles, practical activities, and troubleshooting.

---

# Lesson 04 — Motherboard

## 1. What is a Motherboard?

A motherboard is the main circuit board of a computer. It connects all major hardware components and allows them to communicate with each other.

It is also called the **Mainboard** or **System Board**.

### Main Functions

- Connects the CPU, RAM, storage devices, and other components.
- Provides communication pathways between hardware components.
- Distributes power from the Power Supply Unit (PSU).
- Provides ports and connectors for external devices.
- Supports expansion cards such as Network Interface Cards (NICs).

**Example:**

When you open a web browser, the CPU processes instructions, RAM stores active data, and the motherboard provides the connections that allow these components to work together.

---

## 2. Main Components of a Motherboard

| Component | Function |
|---|---|
| CPU Socket | Holds and connects the processor. |
| RAM Slots (DIMM) | Hold RAM modules for temporary data storage. |
| Chipset | Provides additional communication and connectivity features. |
| BIOS/UEFI Chip | Stores firmware used during system startup. |
| CMOS Battery | Helps maintain the real-time clock and certain firmware settings. |
| PCIe Slots | Connect expansion cards such as graphics and network cards. |
| SATA Connectors | Connect SATA HDDs and SSDs. |
| M.2 Slot | Supports compatible M.2 storage devices and, on some boards, other devices. |
| Power Connectors | Deliver power to the motherboard and CPU. |
| I/O Ports | Connect external devices such as USB, keyboard, mouse, and monitors. |
| VRM | Regulates voltage supplied to the CPU and other components. |

**Important:** Not every motherboard has the same components or features. Always check its specifications.

---

## 3. How Motherboard Connects Everything

The motherboard provides electrical connections and communication pathways between computer components.

### Basic Working Process

1. The PSU supplies electrical power to the motherboard.
2. The CPU processes instructions.
3. RAM provides temporary storage for active programs and data.
4. Storage devices provide permanent data storage.
5. The chipset and other motherboard connections support communication between components.
6. Expansion slots connect additional hardware.

### Basic Diagram

```text
              +----------------+
              |      CPU       |
              | Processes Data |
              +----------------+
                      |
                      |
              +----------------+
              |  MOTHERBOARD   |
              | Communication  |
              +----------------+
                /     |      \
               /      |       \
          +------+ +------+ +------+
          | RAM  | | NIC  | | SSD  |
          +------+ +------+ +------+
```

**Real-Life Example:**

When you transfer a file over a network, the CPU processes the required instructions, RAM holds active data, and the NIC sends or receives network traffic. The motherboard connects these components.

---

## 4. Motherboard Form Factors

A form factor describes the physical size, shape, and layout of a motherboard.

### Common Motherboard Form Factors

| Form Factor | Standard Dimensions | Description |
|---|---|---|
| ATX | 305 × 244 mm | Full-size motherboard with more expansion options. |
| Micro-ATX | Up to 244 × 244 mm | Smaller than ATX and commonly used in desktop computers. |
| Mini-ITX | 170 × 170 mm | Compact motherboard for small computer systems. |

### Why Form Factor Matters

- Determines motherboard size.
- Affects the number of expansion slots.
- Determines compatibility with the computer case.
- Influences available upgrade options.

---

## 5. Motherboard and Networking

Motherboards play an important role in computer networking because they support network connectivity.

### Networking Features

1. **Integrated NIC:** Many motherboards have a built-in Ethernet network adapter.
2. **Wireless Connectivity:** Some motherboards include built-in Wi-Fi and Bluetooth.
3. **PCIe Expansion:** A dedicated network card can be installed through a PCIe slot.
4. **Network Ports:** Ethernet ports provide a physical connection to a wired network.

**Example:**

A computer connects to a network switch using an Ethernet cable. The motherboard's integrated NIC handles network communication.

**Important:** A motherboard does not perform the same job as a router or switch. It provides hardware connectivity for the computer.

---

## 6. Practical — Identify Your Motherboard

**Objective:** Find your motherboard information using Windows.

### Method 01 — Using System Information

1. Press `Windows + R`.
2. Type `msinfo32`.
3. Press Enter.
4. Find these fields:
   - BaseBoard Manufacturer
   - BaseBoard Product
   - BaseBoard Version

### Method 02 — Using PowerShell

Open PowerShell and run:

```powershell
Get-CimInstance Win32_BaseBoard |
Select-Object Manufacturer, Product, Version
```

To check CPU information:

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

### Practical Record

| Information | Your Result |
|---|---|
| Manufacturer |             |
| Motherboard Model |             |
| Version |              |
| CPU Model |              |

---

## 7. Important Technical Terms

| Term | Meaning |
|---|---|
| PCB | Printed Circuit Board |
| CPU | Central Processing Unit |
| RAM | Random Access Memory |
| DIMM | Dual Inline Memory Module |
| PCIe | Peripheral Component Interconnect Express |
| SATA | Serial ATA |
| M.2 | A form factor and connector used by compatible devices |
| BIOS | Basic Input/Output System |
| UEFI | Unified Extensible Firmware Interface |
| VRM | Voltage Regulator Module |
| NIC | Network Interface Card |
| PSU | Power Supply Unit |
| I/O | Input/Output |

---

## 8. Knowledge Check

1. What is a motherboard?
2. What is the main function of a CPU socket?
3. What is the purpose of RAM slots?
4. What is the function of the chipset?
5. What is the difference between BIOS and UEFI?
6. What is the purpose of PCIe slots?
7. What is a motherboard form factor?
8. Which motherboard component provides wired network connectivity?

---

# Lesson 05 — NIC (Network Interface Card)

## 1. What is NIC?

NIC stands for **Network Interface Card**.

A NIC is a hardware component that allows a computer or other device to connect to a network.

It enables devices to send and receive data over wired or wireless networks.

### Main Functions

- Connects a device to a network.
- Sends and receives network data.
- Provides a network interface to the operating system.
- Uses a MAC address for communication at the Data Link Layer.
- Converts data into signals suitable for the network medium.

**Example:**

When you connect your computer to a switch using an Ethernet cable, the NIC handles the computer's network connection.

---

## 2. Types of NIC

NICs are available in different types depending on their connection method and installation.

### A. Wired NIC

- Uses an Ethernet cable.
- Connects computers to switches and routers.
- Commonly uses an RJ45 port.
- Provides stable and reliable network connectivity.

### B. Wireless NIC

- Connects devices through Wi-Fi.
- Uses radio signals instead of Ethernet cables.
- Common in laptops, smartphones, and wireless desktops.

### C. Integrated NIC

- Built directly into the motherboard.
- Does not normally require a separate network card.
- Common in modern computers.

### D. Dedicated NIC

- Installed separately in a computer.
- Can connect through PCIe or USB, depending on the adapter.
- Used when additional ports or network capabilities are required.

### Comparison

| NIC Type | Connection |
|---|---|
| Wired NIC | Ethernet cable |
| Wireless NIC | Wi-Fi |
| Integrated NIC | Built into motherboard |
| Dedicated NIC | Separate adapter/card |

**Note:** These categories can overlap. For example, an integrated NIC can be wired, while a dedicated NIC can be wired or wireless.

---

## 3. How NIC Works

A NIC manages the computer's connection to a network.

### Basic Working Process

1. An application creates data to send.
2. The operating system prepares the network communication.
3. The network driver communicates with the NIC.
4. The NIC sends or receives network frames.
5. The network medium carries the data to another device.
6. The receiving NIC passes received data to its operating system.

### Example: PC1 Communicating with PC2

```text
+------------------+                 +------------------+
|       PC1        |                 |       PC2        |
|                  |                 |                  |
|      NIC 1       |                 |      NIC 2       |
+------------------+                 +------------------+
          |                                    |
          |                                    |
          +-------------+  +-------------------+
                        |  |
                  +-------------+
                  |   SWITCH    |
                  +-------------+
```

### Explanation

- PC1 sends data through its NIC.
- The switch receives the Ethernet frame.
- The switch checks the destination MAC address.
- It forwards the frame through the appropriate port.
- PC2 receives the data through its NIC.

**Important:** A NIC sends and receives network data. A switch forwards Ethernet frames, while a router forwards IP packets between networks.

---

## 4. MAC Address

MAC stands for **Media Access Control**.

A MAC address is a hardware-level address used to identify a network interface on a local network.

A standard Ethernet MAC address is 48 bits (6 bytes) long and is usually written as six pairs of hexadecimal characters.

### Example

```text
00:1A:2B:3C:4D:5E
```

### MAC Address Structure

- First 24 bits: Traditionally identify the manufacturer through an Organizationally Unique Identifier (OUI).
- Last 24 bits: Identify the interface within that assigned address range.

**Important:** Modern devices may use randomized or locally administered MAC addresses, so a MAC address is not always a permanent or globally unique hardware identity.

### MAC Address vs IP Address

| MAC Address | IP Address |
|---|---|
| Used at Layer 2 | Used at Layer 3 |
| Identifies a network interface on a local link | Provides logical network addressing |
| Commonly 48 bits for Ethernet | IPv4 is 32 bits; IPv6 is 128 bits |
| Used by switches for Ethernet forwarding | Used by routers for packet forwarding |

**Real-Life Example:**

Think of an IP address as a delivery location and a MAC address as the local device identifier used to deliver a frame on the local network.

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

### Factors Affecting NIC Speed

1. NIC hardware capability.
2. Switch port speed.
3. Ethernet cable category and quality.
4. Network configuration.
5. Link conditions and supported duplex mode.

### Half-Duplex vs Full-Duplex

- **Half-Duplex:** Data can travel in both directions, but not at the same time.
- **Full-Duplex:** Data can travel in both directions simultaneously.

### Auto-Negotiation

Auto-negotiation allows connected Ethernet devices to agree on compatible link settings, such as speed and duplex mode.

**Important:** NIC link speed is not the same as Internet speed. Your Internet connection may be slower than the Ethernet link.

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
| Adapter Name |             |
| Adapter Model |              |
| Status |              |
| Link Speed |              |
| MAC Address |              |

---

## 7. Practical 02 — Find MAC Address Using CMD

**Objective:** Find the MAC address of your network adapter using Command Prompt.

### Method 01 — Using ipconfig

1. Open Command Prompt.
2. Type the following command:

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

**Important:** A computer can have multiple network adapters, including Ethernet, Wi-Fi, and virtual adapters. Each can have its own MAC address.

---

## 8. Troubleshooting — Common NIC Problems

NIC problems can prevent a computer from connecting to a network.

### Common Problems and Solutions

| Problem | Possible Solution |
|---|---|
| NIC Disabled | Enable the adapter in Network Connections or Device Manager. |
| Missing Driver | Install the correct driver from the computer or adapter manufacturer's official website. |
| Cable Disconnected | Check the Ethernet cable and reconnect it properly. |
| No Network Connection | Check the NIC status, IP configuration, and switch/router connection. |
| Incorrect Link Speed | Check cable quality, port capability, and auto-negotiation settings. |
| IP Address Problem | Check DHCP settings and IP configuration. |

### Useful Troubleshooting Commands

**1. Check IP Configuration**

```cmd
ipconfig /all
```

**2. Release DHCP IPv4 Address**

```cmd
ipconfig /release
```

**3. Renew DHCP IPv4 Address**

```cmd
ipconfig /renew
```

*Note: Use release and renew only for DHCP-configured IPv4 adapters.*

**4. Test Local TCP/IP Stack**

```cmd
ping 127.0.0.1
```

This tests the local TCP/IP stack, not the physical NIC or Ethernet cable.

**5. Test Default Gateway**

```cmd
ping 192.168.1.1
```

Replace `192.168.1.1` with your actual default gateway address.

### Recommended Troubleshooting Sequence

1. **Physical Connection:** Check the cable and port.
2. **NIC Status:** Check whether the adapter is enabled.
3. **Driver:** Check driver installation and status.
4. **IP Configuration:** Check IP address and gateway.
5. **Connectivity Testing:** Use ping to test communication.

---

**Previous Lesson:** [Lesson 03 — ROM](03-ROM.md)

**Next Lesson:** Lesson 06 — Power Supply and Basic Hardware Checks
