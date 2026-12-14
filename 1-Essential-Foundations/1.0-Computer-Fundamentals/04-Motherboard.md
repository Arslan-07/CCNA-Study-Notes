# Lesson 04 — Motherboard

**Section:** Computer Hardware Fundamentals

---

## 1. What Is a Motherboard?

A motherboard is the main circuit board of a computer. It connects major hardware components and provides communication pathways that allow them to work together.

It is also called the **Mainboard** or **System Board**.

### Main Functions

- Connects the CPU, RAM, storage devices and other hardware components.
- Provides communication pathways between components.
- Distributes power supplied by the Power Supply Unit (PSU).
- Provides ports and connectors for external devices.
- Supports expansion cards such as dedicated Network Interface Cards (NICs).

**Example:**

When you open a web browser, the CPU processes instructions, RAM holds active data, and the motherboard provides the electrical connections that allow these components to communicate.

---

## 2. Main Components of a Motherboard

| Component | Function |
|---|---|
| CPU Socket | Holds and connects the processor. |
| RAM Slots (DIMM) | Hold memory modules used for temporary data storage. |
| Chipset | Provides and manages additional connectivity and communication features. |
| BIOS/UEFI Firmware Chip | Stores system firmware used during startup. |
| CMOS Battery | Helps maintain the real-time clock and certain firmware settings when system power is removed. |
| PCIe Slots | Connect expansion cards such as graphics cards and dedicated network cards. |
| SATA Connectors | Connect compatible SATA HDDs and SSDs. |
| M.2 Slot | Supports compatible M.2 devices, commonly NVMe or SATA SSDs. |
| Power Connectors | Deliver power to the motherboard and CPU. |
| I/O Ports | Connect external devices such as USB devices, keyboards, mice and monitors. |
| VRM | Regulates voltage supplied to the CPU and other components. |

**Important:** Not every motherboard has the same components or features. Their availability and capabilities depend on the motherboard model.

### Important Component Explanations

**CPU Socket**

The CPU socket provides the physical and electrical connection between the processor and motherboard. A processor must be compatible with the motherboard's socket and supported chipset/firmware.

**RAM Slots (DIMM)**

DIMM slots hold RAM modules. The motherboard determines which memory generations, capacities and speeds are supported.

**Chipset**

The chipset provides additional connectivity and manages communication for supported motherboard features. In modern platforms, many functions traditionally handled by the chipset are integrated into the CPU.

**BIOS/UEFI Firmware Chip**

This stores the motherboard's firmware, which initializes hardware and prepares the computer for its startup process.

**CMOS Battery**

The battery helps maintain the real-time clock and certain firmware settings when the computer is disconnected from its main power source. Exact settings retention depends on the motherboard design.

**PCIe Slots**

PCIe (Peripheral Component Interconnect Express) slots connect expansion cards, including graphics cards, dedicated NICs and storage controllers.

**M.2 Slot**

M.2 is a physical form factor and connector specification. An M.2 slot may support SATA, PCIe/NVMe or other compatible devices, depending on the motherboard.

---

## 3. How Does a Motherboard Connect Everything?

The motherboard provides electrical connections and communication pathways between computer components.

### Basic Working Process

1. The PSU supplies electrical power to the motherboard and connected components.
2. The CPU executes instructions and processes data.
3. RAM provides temporary working space for active programs and data.
4. Storage devices keep files and applications for long-term use.
5. The CPU's integrated memory controller and motherboard connectivity support communication between components.
6. Expansion slots and external ports allow additional hardware to connect.

### Basic Diagram

```text
                 +----------------+
                 |      CPU       |
                 | Processes Data |
                 +----------------+
                         |
                 +----------------+
                 |  MOTHERBOARD   |
                 | Connections &  |
                 | Communication  |
                 +----------------+
                   /      |      \
                  /       |       \
             +------+ +------+ +------+
             | RAM  | | NIC  | | SSD  |
             +------+ +------+ +------+
```

### Real-Life Example

When you transfer a file over a network:

- The CPU executes the required instructions.
- RAM holds active data and program information.
- The NIC sends or receives network traffic.
- Storage may read or write the file.
- The motherboard provides the connections that allow these components to work together.

---

## 4. Motherboard Form Factors

A form factor describes the physical size, shape and layout of a motherboard.

### Common Motherboard Form Factors

| Form Factor | Standard Dimensions | Description |
|---|---|---|
| ATX | 305 × 244 mm | Full-size motherboard with expansion options. |
| Micro-ATX | Up to 244 × 244 mm | Smaller than standard ATX and commonly used in desktop computers. |
| Mini-ITX | 170 × 170 mm | Compact motherboard designed for small computer systems. |

### Why Does Form Factor Matter?

- Determines motherboard size.
- Affects the number of expansion slots and available connectors.
- Determines compatibility with the computer case.
- Influences available upgrade options.

**Important:** Always check motherboard and case specifications before selecting compatible hardware.

---

## 5. Motherboard and Networking

Motherboards support network connectivity by providing interfaces and expansion options.

### Networking Features

1. **Integrated NIC:** Many motherboards include a built-in Ethernet network adapter.
2. **Wireless Connectivity:** Some motherboards include Wi-Fi and Bluetooth functionality.
3. **PCIe Expansion:** A dedicated network card can be installed through a compatible PCIe slot.
4. **Network Ports:** Ethernet ports provide a physical connection to a wired network.

**Example:**

A desktop computer connects to a network switch using an Ethernet cable. The motherboard's integrated NIC handles the computer's network interface.

**Important:** A motherboard does not perform the same job as a router or switch. It provides hardware connectivity for the computer.

---

## 6. Practical — Identify Your Motherboard

**Objective:** Find motherboard information using Windows.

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
| Manufacturer | |
| Motherboard Model | |
| Version | |
| CPU Model | |

**Note:** Some computer manufacturers use customized motherboard designs, so the reported model information may differ from retail motherboard product names.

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
| M.2 | Form factor and connector used by compatible devices |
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
5. What is the purpose of the BIOS/UEFI firmware chip?
6. What is the purpose of PCIe slots?
7. What is a motherboard form factor?
8. What is the difference between SATA and M.2?
9. Which motherboard feature can provide wired network connectivity?
10. Why must a motherboard and CPU be compatible?

---

## 9. Learning Method

**Learn → Understand → Verify → Document → Publish**

Understand the motherboard's components and connections, identify your own motherboard using Windows, and relate its networking features to the role of a NIC.

---

**Previous Lesson:** Lesson 03 — ROM (Read-Only Memory)

**Next Lesson:** Lesson 05 — Network Interface Card (NIC)
