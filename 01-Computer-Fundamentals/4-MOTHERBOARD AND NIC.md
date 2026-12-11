
# LESSON 04 — MOTHERBOARD

**Section:** Computer Hardware Fundamentals  
**Learning Level:** Beginner

---

## 1. What is a Motherboard?

A **Motherboard** is the main printed circuit board (PCB) of a computer. It connects and allows communication between important hardware components such as the CPU, RAM, storage devices, graphics card and other peripherals.

It also distributes electrical power to different components and provides connections for internal and external devices.

The motherboard acts as the central communication platform of a computer system.

### Main Functions of a Motherboard

1. **Component Connection:** Connects the CPU, RAM, storage and other hardware components.
2. **Communication:** Allows different hardware components to exchange data.
3. **Power Distribution:** Distributes electrical power through motherboard power circuits.
4. **Expansion:** Provides slots and ports for additional hardware.
5. **Device Support:** Supports different hardware components according to its design and specifications.
6. **Firmware Support:** Contains firmware stored in non-volatile memory to help initialize the computer.

### Example

When you open a web browser:

- The SSD provides the application files.
- RAM holds the required active data.
- The CPU executes instructions.
- The motherboard provides the physical connections and communication pathways between these components.

**Important:** The motherboard does not perform all processing itself. The CPU processes instructions, RAM holds active data, and the motherboard connects the hardware components.

---

## 2. Main Components of a Motherboard

A motherboard contains several important components. Each component has a specific function in the computer system.

### 2.1 CPU Socket

The CPU socket is the physical connection point where the processor is installed.

**Functions:**
- Holds the CPU in place.
- Provides electrical connections between the CPU and motherboard.
- Allows the processor to communicate with other hardware.

**Examples:** Intel LGA1700 and AMD AM5 are examples of CPU socket types.

**Important:** A motherboard must support the CPU's socket, chipset and compatibility requirements.

### 2.2 RAM Slots (DIMM Slots)

RAM slots are connectors used to install memory modules.

**Functions:**
- Hold RAM modules.
- Provide communication between RAM and the memory controller.
- Allow the computer to use temporary working memory.

**Examples:**
- DDR3
- DDR4
- DDR5

**Important:** Different DDR generations are physically and electrically different. They are not interchangeable.

### 2.3 Chipset

A chipset is a group of motherboard controllers that manages communication and provides connectivity features for different hardware devices.

**Functions:**
- Provides support for additional connectivity.
- Manages communication with supported devices.
- Helps provide USB, SATA and other motherboard features.

Modern processors also contain important controllers, so not every communication task is handled by the chipset.

### 2.4 BIOS/UEFI Chip

The BIOS/UEFI chip stores motherboard firmware in non-volatile memory, commonly flash memory.

**Functions:**
- Initializes hardware during startup.
- Performs startup checks.
- Helps locate and start the operating system.
- Provides firmware configuration settings.

### 2.5 CMOS Battery

The CMOS battery is a small battery installed on the motherboard.

**Functions:**
- Maintains the real-time clock when the computer is powered off.
- Helps retain firmware settings on systems that use battery-backed configuration storage.

**Example:** If the CMOS battery becomes weak, the system may lose its correct date and time or reset certain firmware settings.

**Important:** Modern systems may store firmware settings in non-volatile memory, so removing the battery does not necessarily erase every setting.

### 2.6 Expansion Slots (PCIe)

PCIe stands for **Peripheral Component Interconnect Express**.

PCIe slots allow additional hardware cards to be installed.

**Examples:**
- Graphics cards.
- Network Interface Cards (NICs).
- Wi-Fi adapter cards.
- Storage controller cards.

PCIe slots are available in different sizes, including x1, x4, x8 and x16.

### 2.7 SATA Connectors

SATA stands for **Serial Advanced Technology Attachment**.

SATA connectors are used to connect storage devices to the motherboard.

**Examples:**
- SATA SSD.
- Hard Disk Drive (HDD).
- Optical drives.

### 2.8 M.2 Slot

M.2 is a connector format used for compact internal expansion devices.

It commonly supports:

- NVMe SSDs using PCIe.
- SATA-based M.2 SSDs, where supported.
- Some wireless network modules.

**Important:** Not every M.2 slot supports every type of M.2 device. Compatibility depends on the motherboard.

### 2.9 Power Connectors

Power connectors deliver electrical power from the Power Supply Unit (PSU) to the motherboard and CPU.

Common connectors include:

- 24-pin ATX main power connector.
- 4-pin or 8-pin CPU power connector.

### 2.10 I/O Ports (Input/Output Ports)

I/O ports are used to connect external devices to the computer.

**Examples:**
- USB ports.
- Ethernet (RJ-45) port.
- HDMI port.
- DisplayPort.
- Audio ports.
- PS/2 ports on some older systems.

### 2.11 CPU Power Delivery (VRM)

VRM stands for **Voltage Regulator Module**.

It regulates electrical voltage supplied to the CPU and other components.

**Functions:**
- Converts power into suitable voltage levels.
- Provides stable power to the processor.
- Helps support reliable system operation.

---

## 3. How Motherboard Connects Everything

The motherboard provides physical connections and communication pathways that allow hardware components to work together.

Different components communicate through interfaces such as PCIe, memory channels, SATA and USB.

### Basic Computer Hardware Connection Diagram

```text
+-------------------------+
|          CPU            |
+-------------------------+
            |
       Memory Bus
            |
            v
+-------------------------+
|          RAM            |
+-------------------------+

            |
            v
+-------------------------+
|       Motherboard       |
|                         |
|  PCIe | SATA | USB      |
|                         |
+-------------------------+
      |       |       |
      v       v       v
    GPU     SSD     USB
                  Devices
```

### Basic Working Process

1. **Power Supply:** The PSU supplies electrical power to the motherboard and connected components.
2. **CPU Connection:** The CPU is installed in its compatible socket.
3. **RAM Connection:** RAM modules are installed in DIMM slots.
4. **Storage Connection:** SSDs and HDDs connect through SATA or supported M.2 interfaces.
5. **Expansion Connection:** Graphics cards and network cards connect through PCIe slots.
6. **External Devices:** USB, Ethernet and other ports connect external devices.
7. **Communication:** The motherboard and its connected interfaces allow components to exchange data.

### Example — Opening an Application

When you open an application:

1. The storage device provides the required application data.
2. The data is loaded into RAM.
3. The CPU executes the application instructions.
4. The motherboard provides the connections and communication pathways.
5. The display adapter sends visual output to the monitor.

**Remember:** The motherboard connects components, but the CPU performs the processing.

---

## 4. Motherboard Form Factors

A motherboard form factor defines its physical size, shape, mounting points and some layout requirements.

Different form factors are designed for different types of computer cases and system requirements.

### 4.1 ATX (Advanced Technology Extended)

ATX is a common motherboard form factor used in desktop computers.

**Characteristics:**
- Standard size: 305 × 244 mm.
- Usually provides multiple expansion slots.
- Offers several RAM and storage connections.
- Commonly used in desktop workstations and gaming PCs.

### 4.2 Micro-ATX (mATX)

Micro-ATX is a smaller motherboard form factor.

**Characteristics:**
- Maximum standard size: 244 × 244 mm.
- Usually has fewer expansion slots than ATX.
- Supports many common desktop hardware components.
- Suitable for compact desktop systems.

### 4.3 Mini-ITX

Mini-ITX is a compact motherboard form factor.

**Characteristics:**
- Standard size: 170 × 170 mm.
- Usually has one PCIe expansion slot.
- Designed for small computer cases.
- Suitable for compact PCs and small workstations.

### Form Factor Comparison

| Feature | ATX | Micro-ATX | Mini-ITX |
|---|---|---|---|
| Size | 305 × 244 mm | Up to 244 × 244 mm | 170 × 170 mm |
| Expansion | Usually more | Usually fewer | Usually one PCIe slot |
| Space | Larger | Medium | Compact |
| Usage | Desktop workstations | Standard desktop PCs | Small form factor PCs |

**Important:** Always check case compatibility before purchasing a motherboard. The case must support the motherboard's form factor.

---

## 5. Motherboard and Networking

The motherboard plays an important role in computer networking because it provides connections for network communication hardware.

A computer needs a Network Interface Card (NIC) to connect to a wired or wireless network.

### 5.1 Network Interface Card (NIC)

NIC stands for **Network Interface Card**.

It is a hardware component that allows a computer to connect to a network.

**Functions:**
- Provides network connectivity.
- Sends and receives network data.
- Provides a physical or wireless network interface.
- Supports communication with other network devices.

### 5.2 Integrated Network Interface

Many modern motherboards include a built-in Ethernet network interface.

**Features:**
- Provides an RJ-45 Ethernet port.
- Connects the computer to a switch or router.
- Supports wired network communication.
- Uses an onboard network controller.

### 5.3 Dedicated Network Interface Card

A dedicated NIC is an additional network card installed in a compatible expansion slot, commonly PCIe.

**Examples:**
- Gigabit Ethernet NIC.
- 10 Gigabit Ethernet NIC.
- Multi-port Ethernet NIC.

### 5.4 Wireless Network Adapter

A wireless network adapter allows a computer to connect to Wi-Fi networks.

It may be:

- Built into the motherboard.
- Installed in an M.2 slot, where supported.
- Connected through a PCIe expansion card.
- Connected through USB.

### 5.5 Motherboard Networking Example

Imagine a desktop computer connected to a network:

1. The motherboard provides the connection for the Ethernet controller.
2. The NIC prepares network data for transmission.
3. An Ethernet cable connects the computer to a network switch.
4. The switch forwards network traffic to the appropriate destination.

### Simple Network Connection Diagram

```text
+----------------------+
|      Computer        |
|                      |
|   Motherboard        |
|        |             |
|        v             |
|       NIC            |
+--------|-------------+
         |
         | Ethernet Cable
         |
         v
+----------------------+
|    Network Switch    |
+----------------------+
         |
         v
+----------------------+
|       Router         |
+----------------------+
```

**Important:** A motherboard provides the physical platform for network hardware. The NIC handles the network interface functions.

---

## 6. Practical — Identify Your Motherboard

In this practical exercise, we will identify motherboard information using Windows built-in tools.

### 6.1 Method 1: Using System Information

**Step 1:** Press `Windows + R`.

**Step 2:** Type:

```powershell
msinfo32
```

**Step 3:** Press Enter.

**Step 4:** Find these fields under System Summary:

| Field | Information |
|---|---|
| BaseBoard Manufacturer | Motherboard manufacturer |
| BaseBoard Product | Motherboard model |
| BaseBoard Version | Motherboard version |
| BIOS Version/Date | Firmware information |

**Step 5:** Record the motherboard information.

### 6.2 Method 2: Using PowerShell

Open PowerShell and run:

```powershell
Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product, Version, SerialNumber
```

This command displays:

- **Manufacturer:** Motherboard manufacturer.
- **Product:** Motherboard model.
- **Version:** Motherboard version.
- **SerialNumber:** Reported motherboard serial number.

### 6.3 Method 3: Check CPU and RAM Information

To check processor information:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

To check installed physical memory:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer, Capacity, Speed
```

These commands help identify the processor and installed RAM modules.

### 6.4 Practical Verification Table

After completing the practical, record your system information:

| Field | Your System Information |
|---|---|
| Motherboard Manufacturer | __________ |
| Motherboard Model | __________ |
| Motherboard Version | __________ |
| CPU Model | __________ |
| Physical RAM Capacity | __________ |
| RAM Speed | __________ |
| BIOS Version | __________ |

### Practical Learning Outcome

After completing this exercise, you should be able to:

1. Open Windows System Information.
2. Identify motherboard manufacturer and model.
3. Retrieve motherboard information using PowerShell.
4. Check CPU and RAM details.
5. Understand how motherboard hardware supports computer operation.

**Note:** Some laptop manufacturers use custom motherboard names or may not report all motherboard fields correctly. Missing information does not always mean there is a hardware problem.

---

## 7. Important Technical Terms

| Term | Full Form | Meaning |
|---|---|---|
| PCB | Printed Circuit Board | Board that connects electronic components. |
| CPU | Central Processing Unit | Executes instructions and processes data. |
| RAM | Random Access Memory | Temporary working memory. |
| DIMM | Dual Inline Memory Module | Physical RAM module used in desktop systems. |
| PCIe | Peripheral Component Interconnect Express | High-speed interface for expansion devices. |
| SATA | Serial Advanced Technology Attachment | Interface commonly used for storage devices. |
| M.2 | M.2 Form Factor | Compact connector format for storage and other devices. |
| BIOS | Basic Input/Output System | Traditional system firmware. |
| UEFI | Unified Extensible Firmware Interface | Modern system firmware interface. |
| VRM | Voltage Regulator Module | Regulates voltage supplied to components. |
| NIC | Network Interface Card | Hardware that connects a computer to a network. |
| PSU | Power Supply Unit | Supplies electrical power to computer components. |
| I/O | Input/Output | Connections used for input and output devices. |
| Chipset | — | Motherboard controller hardware that provides system connectivity features. |

---

## 8. Knowledge Check

Answer the following questions to test your understanding.

1. What is a motherboard, and why is it important?
2. What is the function of a CPU socket?
3. What are DIMM slots used for?
4. What is the purpose of a motherboard chipset?
5. What is the difference between SATA and M.2?
6. What is PCIe, and why is it important?
7. What is the difference between ATX, Micro-ATX and Mini-ITX?
8. What is the function of a Network Interface Card (NIC)?
9. What is the difference between an integrated NIC and a dedicated NIC?
10. Which PowerShell command can identify motherboard manufacturer and model?

---

## Quick Revision

| Topic | Key Point |
|---|---|
| Motherboard | Main circuit board connecting computer components. |
| CPU Socket | Holds and connects the processor. |
| RAM Slots | Hold memory modules. |
| Chipset | Provides motherboard connectivity and controller features. |
| BIOS/UEFI Chip | Stores system firmware. |
| CMOS Battery | Helps maintain the real-time clock and battery-backed settings. |
| PCIe | Connects expansion cards. |
| SATA | Connects compatible storage devices. |
| M.2 | Supports compact storage and other modules. |
| NIC | Provides network connectivity. |
| Form Factor | Defines motherboard size and layout. |
| VRM | Regulates voltage supplied to components. |

---

**Learning Method:** Learn → Understand → Verify → Document → Publish

**Previous Lesson:** [Lesson 03 — ROM](3-ROM.md)

**Next Lesson:** Lesson 05 — Computer Power Supply Unit (PSU) and Cooling System
