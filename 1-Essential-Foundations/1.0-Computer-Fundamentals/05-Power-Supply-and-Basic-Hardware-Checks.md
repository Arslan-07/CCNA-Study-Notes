
# Lesson 06 — Power Supply and Basic Hardware Checks

This lesson covers the Power Supply Unit (PSU), AC and DC power, voltage rails, PSU connectors, wattage, UPS, and basic computer hardware checks. It also includes practical Windows commands and hardware troubleshooting concepts.

---

## 1. What is PSU?

PSU stands for **Power Supply Unit**.

A PSU is a hardware component that supplies electrical power to computer components. It converts electricity from an AC power source into DC power required by the computer.

### Main Functions

- Converts AC power into DC power.
- Supplies power to the motherboard, CPU, storage devices, and other components.
- Provides stable electrical power to computer hardware.
- Protects compatible systems against certain electrical problems.

**Example:**

When you turn on a desktop computer, the PSU supplies the required electrical power to the motherboard, CPU, RAM, storage devices, and other components.

**Important:** A PSU does not process data. Its main job is to provide electrical power.

---

## 2. AC vs DC Power

Electricity is commonly supplied in two forms: AC and DC.

### A. AC — Alternating Current

AC stands for **Alternating Current**.

- The direction of current changes periodically.
- It is commonly supplied through wall power outlets.
- It is used to provide electrical power to homes and offices.
- A computer PSU receives AC input.

### B. DC — Direct Current

DC stands for **Direct Current**.

- Current flows in one direction.
- It is commonly used by electronic components.
- Computer hardware requires DC power.
- Batteries provide DC power.

### AC vs DC Comparison

| AC Power | DC Power |
|---|---|
| Alternating Current | Direct Current |
| Direction changes periodically | Flows in one direction |
| Commonly supplied by wall outlets | Used by computer electronics |
| Used as PSU input | Used as PSU output |

### Simple Diagram

```text
Wall Power Outlet
       |
       | AC Power
       |
       v
+------------------+
|       PSU        |
| AC to DC Convert |
+------------------+
       |
       | DC Power
       |
       v
+------------------+
| Computer Hardware|
| CPU, RAM, Mother |
| Storage Devices  |
+------------------+
```

---

## 3. How PSU Works

The PSU converts incoming AC electricity into different DC voltage outputs required by computer components.

### Basic Working Process

1. The PSU receives AC electricity from the wall outlet.
2. Internal circuits convert and regulate the electrical power.
3. The PSU produces the required DC voltage outputs.
4. Different connectors deliver power to computer components.
5. The motherboard and connected devices use this electrical power to operate.

**Example:**

When you press the computer's power button, the motherboard and PSU work together to start the system. The PSU provides power to the connected hardware.

**Important:** Modern PSUs use switching power supply technology to convert and regulate electrical power efficiently.

---

## 4. Common PSU Voltage Rails

A voltage rail is a power output that supplies a specific voltage to computer components.

### Common ATX PSU Voltage Rails

| Voltage Rail | Common Use |
|---|---|
| +12V | CPU voltage regulators, graphics cards, fans, and motors |
| +5V | Some motherboard circuits, USB power, and storage devices |
| +3.3V | Motherboard circuits and compatible components |
| -12V | Limited legacy hardware functions |
| +5VSB | Standby power for certain motherboard functions |

### Important Terms

- **+12V Rail:** Supplies power for many high-power components.
- **+5V Rail:** Provides power for several electronic circuits and devices.
- **+3.3V Rail:** Used by compatible motherboard components.
- **+5VSB:** Provides standby power even when the computer is switched off but remains connected to AC power.

**Example:**

A CPU receives its required operating voltage through motherboard voltage regulation circuitry. The PSU commonly supplies the +12V input to this circuitry.

**Note:** Exact power requirements depend on the PSU design and hardware platform.

---

## 5. PSU Connectors

A PSU uses different connectors to deliver electrical power to computer components.

### Common PSU Connectors

| Connector | Function |
|---|---|
| 24-Pin ATX | Supplies main power to the motherboard. |
| 4/8-Pin EPS | Supplies power to the CPU voltage regulation circuitry. |
| 6/8-Pin PCIe | Supplies additional power to compatible graphics cards. |
| SATA Power | Supplies power to SATA HDDs, SSDs, and other devices. |
| Molex 4-Pin | Supplies power to some older devices and accessories. |

### Important Differences

- The 24-pin ATX connector powers the motherboard.
- The EPS connector provides CPU-related power.
- The PCIe connector provides additional power to compatible graphics cards.

**Important:** Never force a power connector into the wrong socket. Some connectors look similar but have different purposes.

---

## 6. PSU Wattage

Wattage measures the electrical power capacity of a PSU.

It tells us how much power the PSU can provide to connected computer components.

**Example:**

A 500W PSU can provide up to its rated output capacity under specified operating conditions.

### Common PSU Wattages

| PSU Wattage | Typical Use |
|---|---|
| 300W–400W | Basic desktop systems |
| 450W–550W | Standard desktop computers |
| 600W–750W | More powerful computers |
| 850W–1000W | High-performance systems |
| 1000W+ | High-end workstations and specialized systems |

These are general examples, not fixed requirements.

### Factors Affecting PSU Selection

1. CPU power requirements.
2. Graphics card power requirements.
3. Number of storage devices.
4. Additional hardware and expansion cards.
5. Future hardware upgrades.
6. PSU efficiency and quality.

### Important Terms

- **Watt (W):** Unit used to measure electrical power.
- **Efficiency:** How effectively a PSU converts input power into usable output power.
- **80 PLUS:** A certification program that identifies PSU efficiency levels under specified test conditions.

**Example:**

A computer with a powerful graphics card may require a higher-wattage PSU than a basic office computer.

**Important:** A higher-wattage PSU does not automatically force the computer to consume more electricity. Components draw the power they need.

---

## 7. PSU in Networking Devices

Power supplies are also important in networking equipment.

Network devices need a stable power source to operate continuously and maintain network connectivity.

### Common Networking Devices

| Device | Power Requirement |
|---|---|
| Router | Uses an internal PSU or external power adapter. |
| Network Switch | Uses an internal PSU or external power adapter. |
| Wireless Access Point | May use a power adapter or PoE. |
| Firewall | Uses an internal or external power supply, depending on the model. |
| Network Server | Commonly uses one or more internal PSUs. |

### Power over Ethernet (PoE)

PoE stands for **Power over Ethernet**.

It allows compatible network devices to receive both electrical power and network data through a single Ethernet cable.

**Example:**

A PoE-enabled switch can provide power to a compatible wireless access point without requiring a separate power adapter.

### Benefits of PoE

- Reduces the need for separate power cables.
- Makes access point installation easier.
- Helps simplify network cabling.
- Supports centralized power management.

**Important:** The switch and connected device must support compatible PoE standards and power requirements.

---

## 8. UPS — Uninterruptible Power Supply

UPS stands for **Uninterruptible Power Supply**.

A UPS is a device that provides temporary backup power when the main electricity supply fails.

It normally contains a rechargeable battery and power conversion circuitry.

### Main Functions

- Provides temporary backup power.
- Protects connected equipment against certain power problems.
- Gives users time to save work and shut down equipment safely.
- Helps maintain network connectivity during short power interruptions.

### Types of UPS

| Type | Description |
|---|---|
| Offline / Standby UPS | Normally supplies utility power and switches to battery during a power failure. |
| Line-Interactive UPS | Provides backup power and voltage regulation. |
| Online UPS | Supplies power through a continuous conversion process and provides strong isolation from input power disturbances. |

### UPS in Networking

A UPS is useful for:

- Routers
- Network switches
- Firewalls
- Servers
- Wireless controllers
- Internet equipment

**Real-Life Example:**

If electricity goes out in an office, a UPS can keep the router and network switch running temporarily. This helps maintain network connectivity if the internet connection and other required equipment are still available.

**Important:** UPS backup time depends on battery capacity, connected load, battery condition, and UPS efficiency.

---

## 9. Basic Hardware Checks

Hardware checks help identify common computer problems before they become serious.

### A. Power Connection Check

- Check whether the power cable is connected properly.
- Check the wall socket or power source.
- Check the PSU power switch, if available.
- Check whether the power indicator is working.

### B. PSU Check

- Check the PSU model and rated wattage from its label.
- Listen for unusual noises.
- Observe whether the computer starts normally.
- Check for unusual burning smells or overheating.

### C. RAM Check

- Check whether the RAM is detected by the operating system.
- Check available and installed memory.
- Look for unusual system crashes or memory-related errors.

### D. Storage Check

- Check whether the HDD or SSD is detected.
- Check available storage space.
- Observe unusual disk errors or performance problems.

### E. CPU and Temperature Check

- Check CPU model and specifications.
- Observe CPU usage.
- Monitor CPU temperature using suitable hardware monitoring software.

### F. Network Hardware Check

- Check whether the Ethernet cable is connected.
- Check whether the NIC is enabled.
- Check network adapter status.
- Check link speed and IP configuration.

### Safety Precautions

- Never open a PSU casing. Dangerous electrical voltage may remain inside even after unplugging it.
- Never touch exposed electrical components while equipment is powered.
- Do not use damaged power cables.
- Disconnect power before installing or removing internal hardware.
- If you notice burning smells, sparks, or unusual electrical sounds, switch off and disconnect power if it is safe to do so. Seek professional inspection.

---

## 10. Practical Lab — Check Your Computer's Power and Hardware

**Objective:** Identify basic hardware information and check the computer's power-related status using Windows.

### Practical 01 — Check System Information

1. Press `Windows + R`.
2. Type `msinfo32`.
3. Press Enter.
4. Review the following information:

- System Manufacturer
- System Model
- Processor
- Installed Physical Memory (RAM)
- BIOS Version

### Practical 02 — Check CPU Information

Open PowerShell and run:

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

This command displays the CPU model, physical core count, and logical processor count.

### Practical 03 — Check Installed RAM

Run:

```powershell
Get-CimInstance Win32_PhysicalMemory |
Select-Object Manufacturer, Capacity, Speed
```

This command displays RAM manufacturer, capacity, and speed.

### Practical 04 — Check Battery Information

For laptops, open Command Prompt and run:

```cmd
powercfg /batteryreport
```

Windows generates a battery report showing information such as:

- Installed battery details
- Design capacity
- Full charge capacity
- Battery usage history

**Note:** This command is intended for systems with a supported battery. Desktop computers normally do not have a battery report.

### Practical 05 — Check Storage Information

Open PowerShell and run:

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, HealthStatus, Size
```

This displays available physical disk information where supported by the system.

### Practical 06 — Check Network Adapter

Run:

```powershell
Get-NetAdapter
```

This displays network adapter names, status, link speed, and other basic information.

### Practical Record

| Hardware Information | Your Result |
|---|---|
| System Manufacturer |      |
| System Model |      |
| CPU Model |      |
| CPU Cores |      |
| Logical Processors |      |
| Installed RAM |      |
| Storage Type |      |
| Network Adapter |      |
| PSU Model / Wattage (if available) |      |
| Battery Health (Laptop only) |      |

**Important:** Windows cannot reliably identify the rated wattage or full electrical health of a desktop PSU. Check its physical label or official product specifications. Never open the PSU to inspect it.

---

# Quick Revision

| Topic | Key Point |
|---|---|
| PSU | Supplies electrical power to computer hardware. |
| AC | Alternating Current. |
| DC | Direct Current. |
| PSU Conversion | Converts AC input into DC outputs. |
| Voltage Rails | Provide different DC voltage outputs. |
| 24-Pin ATX | Main motherboard power connector. |
| EPS Connector | Provides CPU-related power. |
| PCIe Connector | Provides additional graphics card power. |
| Wattage | Measures PSU power capacity. |
| PoE | Delivers network data and electrical power over Ethernet. |
| UPS | Provides temporary backup power. |
| Hardware Checks | Help identify common hardware problems. |

---
