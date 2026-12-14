# Lesson 08 — Power Supply and Basic Hardware Checks
---
**Section:** Computer Hardware Fundamentals

This lesson explains the Power Supply Unit (PSU), AC and DC electricity, PSU working principles, voltage rails, power connectors, wattage, efficiency, Power over Ethernet (PoE), Uninterruptible Power Supply (UPS), and basic hardware inspection.

It also includes practical Windows commands, hardware verification activities, and essential electrical safety precautions.

---

## 1. What Is a Power Supply Unit (PSU)?

PSU stands for **Power Supply Unit**.

A PSU is a hardware component that converts electrical power from an AC source into regulated DC outputs required by computer components.

### Main Functions

- Converts AC input into DC output.
- Supplies electrical power to the motherboard, CPU voltage regulation circuitry, storage devices, and other components.
- Provides regulated voltage outputs for connected hardware.
- Includes protection features against certain electrical faults, depending on its design.

**Example:**

When you turn on a desktop computer, the PSU supplies electrical power to the motherboard and connected components so the system can operate.

**Important:** A PSU supplies electrical power. It does not process computer data.

---

## 2. AC vs DC Power

Electricity is commonly supplied in two forms: Alternating Current (AC) and Direct Current (DC).

### A. AC — Alternating Current

AC stands for **Alternating Current**.

- Its direction changes periodically.
- It is commonly supplied through electrical wall outlets.
- It is used to distribute electrical power to homes and offices.
- A desktop computer PSU receives AC input.

### B. DC — Direct Current

DC stands for **Direct Current**.

- Its polarity remains fixed, and current flows in one direction.
- It is commonly used by electronic circuits.
- Computer components operate using DC power.
- Batteries provide DC power.

### AC vs DC Comparison

| AC Power | DC Power |
|---|---|
| Alternating Current | Direct Current |
| Direction changes periodically | Flows in one direction |
| Commonly supplied by wall outlets | Used by electronic circuits |
| Used as PSU input | Used as PSU output |

### Simple Diagram

```text
Wall Power Outlet
       |
       | AC Input
       |
       v
+----------------------+
|          PSU         |
| AC to DC Conversion  |
| Voltage Regulation   |
+----------------------+
       |
       | Regulated DC Outputs
       |
       v
+----------------------+
|   Computer Hardware  |
| Motherboard, CPU,    |
| Storage, Fans, etc.  |
+----------------------+
```

---

## 3. How a PSU Works

A modern computer PSU generally uses switching power supply technology to convert incoming AC electricity into regulated DC outputs.

### Basic Working Process

1. The PSU receives AC electricity from the wall outlet.
2. Internal electronic circuits convert the incoming electrical power.
3. Switching circuits regulate the power and produce required DC outputs.
4. The PSU delivers these outputs through different power connectors.
5. Connected computer components use the supplied electrical power to operate.

### Power-On Process

When you press the computer's power button:

- The motherboard and PSU participate in the power-on process.
- The motherboard sends a power-on control signal to the PSU.
- The PSU starts supplying its main output voltages.
- The PSU provides a Power Good signal when its outputs are within acceptable operating conditions.
- The motherboard continues its startup process.

**Important:** The PSU does not independently start the operating system. It supplies the electrical power required for the system to start.

---

## 4. Common PSU Voltage Rails

A voltage rail is a power output that provides a particular DC voltage.

Modern ATX desktop PSUs commonly provide the following voltage outputs:

| Voltage Rail | Common Uses |
|---|---|
| +12V | CPU and GPU voltage regulation circuitry, fans, and motors |
| +5V | USB power and compatible electronic circuits and devices |
| +3.3V | Motherboard circuits and compatible components |
| -12V | Limited legacy hardware functions |
| +5VSB | Standby power for certain motherboard functions |

### Important Terms

- **+12V Rail:** Supplies power to many high-power components and voltage regulation circuits.
- **+5V Rail:** Supplies power to compatible electronic circuits and devices.
- **+3.3V Rail:** Supplies power to compatible motherboard components.
- **-12V Rail:** Primarily supports limited legacy functions.
- **+5VSB:** Provides standby power when the PSU remains connected to AC power and its main output is switched off.

**Example:**

A CPU does not normally receive its final operating voltage directly from the PSU's +12V rail. The motherboard's Voltage Regulator Module (VRM) converts the supplied voltage into the levels required by the CPU.

**Note:** Actual rail availability and power distribution depend on the PSU design and hardware platform.

---

## 5. Common PSU Connectors

A PSU uses different connectors to deliver electrical power to computer components.

### Common PSU Connectors

| Connector | Function |
|---|---|
| 24-Pin ATX | Supplies main power to the motherboard. |
| 4-Pin / 8-Pin EPS | Supplies power to the CPU voltage regulation circuitry. |
| 6-Pin / 8-Pin PCIe | Supplies additional power to compatible graphics cards. |
| 12V-2x6 | Modern high-power GPU connector used by compatible hardware. |
| SATA Power | Supplies power to SATA HDDs, SSDs, and compatible devices. |
| 4-Pin Molex | Supplies power to some older devices and accessories. |

### Important Differences

- **24-Pin ATX:** Main motherboard power connector.
- **EPS Connector:** CPU-related power connector, usually connected near the CPU socket.
- **PCIe Connector:** Additional power for compatible graphics cards.
- **SATA Power:** Supplies electrical power to SATA storage devices.

**Important Safety Rules:**

- Never force a connector into an incompatible socket.
- EPS and PCIe connectors may look similar but serve different purposes.
- Follow the motherboard and PSU manufacturer's instructions.
- Modular PSU cables are not universally interchangeable, even when their device-side connectors look similar. Use only cables approved for the exact PSU model.

---

## 6. PSU Wattage and Efficiency

### A. PSU Wattage

Wattage measures electrical power.

A PSU's rated wattage indicates its maximum specified DC output capacity under its rated operating conditions.

**Example:**

A 550W PSU is designed to provide up to its rated output capacity when operated within its specifications.

### Common PSU Wattage Categories

| PSU Wattage | General Example |
|---|---|
| 300W–400W | Basic desktop systems |
| 450W–550W | Standard desktop computers |
| 600W–750W | More powerful desktop systems |
| 850W–1000W | High-performance systems |
| 1000W+ | High-end workstations and specialized systems |

These are general examples, not fixed hardware requirements.

### Factors Affecting PSU Selection

1. CPU power requirements.
2. Graphics card power requirements.
3. Number of storage devices.
4. Additional hardware and expansion cards.
5. Future hardware upgrades.
6. PSU quality, output capacity, and connector compatibility.
7. Manufacturer-recommended power requirements.

### B. PSU Efficiency

Efficiency describes how effectively a PSU converts AC input power into usable DC output power.

For example, if a PSU delivers 400W of DC output at 90% efficiency:

\[
\text{AC Input Power} = \frac{400}{0.90} \approx 444.4W
\]

Approximately 44.4W is lost during conversion, primarily as heat.

### 80 PLUS Certification

80 PLUS is a PSU efficiency certification program that identifies products meeting specified efficiency requirements under defined testing conditions.

Common certification levels include:

- 80 PLUS
- Bronze
- Silver
- Gold
- Platinum
- Titanium

**Important:** A higher-wattage PSU does not automatically make a computer consume more electricity. The computer draws the power required by its components, subject to system design and operating conditions.

Wattage and efficiency are different measurements.

---

## 7. Power Supply in Networking Devices

Power supplies are also essential in networking equipment.

Network devices require a suitable and stable power source to operate.

### Common Networking Devices

| Device | Power Requirement |
|---|---|
| Router | Internal PSU or external power adapter |
| Network Switch | Internal PSU or external power adapter |
| Wireless Access Point | Power adapter or compatible PoE |
| Firewall | Internal or external power supply, depending on model |
| Network Server | One or more internal PSUs |

### Power over Ethernet (PoE)

PoE stands for **Power over Ethernet**.

It allows compatible network devices to receive electrical power and network data through a single Ethernet cable.

### Example

A PoE-enabled network switch can supply electrical power to a compatible wireless access point through an Ethernet cable.

### Benefits of PoE

- Reduces the need for separate power cables.
- Simplifies access point installation.
- Helps organize network cabling.
- Supports centralized power management.
- Allows compatible devices to be installed where electrical outlets are unavailable.

**Important:** The switch, cable, and powered device must support compatible PoE standards and power requirements.

PoE is a networking power-delivery technology, not a replacement for every device's internal power supply.

---

## 8. UPS — Uninterruptible Power Supply

UPS stands for **Uninterruptible Power Supply**.

A UPS is a device that provides temporary backup electrical power when the main electricity supply fails.

It generally contains a rechargeable battery and power conversion circuitry.

### Main Functions

- Provides temporary backup power.
- Helps protect connected equipment against certain power disturbances.
- Gives users time to save work and shut down equipment safely.
- Helps maintain network connectivity during short power interruptions.

### Types of UPS

| Type | Description |
|---|---|
| Offline / Standby UPS | Normally supplies utility power and switches to battery operation when input power fails. |
| Line-Interactive UPS | Provides backup power and automatic voltage regulation for certain input voltage variations. |
| Online UPS | Continuously supplies power through a conversion process, providing strong isolation from many input power disturbances. |

### UPS in Networking

A UPS can provide temporary backup power to:

- Routers
- Network switches
- Firewalls
- Servers
- Wireless controllers
- Internet equipment

### Real-Life Example

If electricity goes out in an office, a UPS can keep the router and network switch running temporarily.

However, internet connectivity will continue only if the ISP connection and all other required network equipment also remain operational.

**Important:** UPS backup time depends on:

- Battery capacity and condition.
- Total connected electrical load.
- UPS efficiency.
- Battery age.
- Operating conditions.

---

## 9. Basic Hardware Checks

Hardware checks help identify common computer problems before they become serious.

### A. Power Connection Check

- Check whether the power cable is connected properly.
- Check the wall socket or power source.
- Check the PSU power switch, if available.
- Observe the system's power indicators.
- Check whether the computer starts normally.

### B. PSU Check

- Check the PSU model and rated wattage from its physical label.
- Look for visible external damage.
- Observe unusual noises or overheating.
- Watch for unexpected shutdowns or restarts.
- Never assume that a spinning PSU fan proves the PSU is healthy.

### C. RAM Check

- Check whether installed RAM is detected by the operating system.
- Compare installed and available memory.
- Look for repeated crashes or memory-related errors.
- Use Windows Memory Diagnostic when memory problems are suspected.

### D. Storage Check

- Check whether the HDD or SSD is detected.
- Check available storage space.
- Observe unusual disk errors or performance problems.
- Check drive health using suitable manufacturer tools or supported system utilities.

### E. CPU and Temperature Check

- Identify the CPU model and specifications.
- Observe CPU usage.
- Monitor CPU temperature using suitable hardware monitoring software.
- Investigate overheating, unexpected shutdowns, or thermal throttling.

### F. Network Hardware Check

- Check whether the Ethernet cable is connected.
- Check whether the NIC is enabled.
- Check the network adapter status.
- Check link speed and IP configuration.
- Check link indicators on the NIC and switch, where available.

### Safety Precautions

- Never open a PSU casing. Dangerous electrical voltage may remain inside even after unplugging it.
- Never touch exposed electrical components while equipment is powered.
- Do not use damaged power cables.
- Disconnect power before installing or removing internal hardware.
- Avoid working inside equipment while it is connected to electrical power.
- If you notice burning smells, sparks, or unusual electrical sounds, disconnect power if it is safe to do so and seek professional inspection.

---

## 10. Practical Lab — Check Your Computer's Hardware

**Objective:** Identify basic hardware information and inspect the computer's power-related
