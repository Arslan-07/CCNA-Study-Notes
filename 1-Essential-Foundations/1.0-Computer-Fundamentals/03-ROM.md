# Lesson 03 — ROM (Read-Only Memory)

**Section:** Computer Hardware Fundamentals

---

## 1. What Is ROM?

ROM stands for **Read-Only Memory**. It is a type of non-volatile memory traditionally used to store important instructions and data that must remain available even when a computer or electronic device is powered off.

ROM is commonly associated with firmware storage. Firmware contains instructions that help hardware devices initialize and operate.

Unlike RAM, ROM retains its stored information when electrical power is removed.

### Main Characteristics of ROM

1. **Non-Volatile:** Retains stored information without electrical power.
2. **Firmware Storage:** Traditionally used to store firmware in electronic devices.
3. **Data Retention:** Preserves stored information when a device is switched off.
4. **Limited Modification:** Traditional ROM cannot normally be modified after manufacturing.
5. **Different Technologies:** Some ROM-related memory technologies can be erased and reprogrammed.

### Examples of ROM and ROM-Based Storage

- Firmware storage in computer motherboards.
- Firmware in routers and switches.
- Embedded firmware in electronic devices.
- Startup-related instructions in hardware systems.

**Important:** Modern devices commonly use flash memory to store firmware. Although it is sometimes casually called ROM, flash memory can be electronically erased and updated. Technically, flash memory is a type of non-volatile memory rather than traditional read-only memory.

---

## 2. How Does ROM Work?

ROM provides stored instructions that a device can access when it starts or performs specific hardware operations.

In a computer, the processor begins executing instructions from a predefined startup location. These instructions lead to the execution of system firmware stored in non-volatile memory.

The firmware helps initialize hardware and prepares the system for the operating system boot process.

### Basic Working Process

1. **Power On:** The computer receives electrical power.
2. **Processor Starts:** The CPU begins executing instructions from its predefined startup location.
3. **Firmware Access:** The processor executes firmware instructions stored in non-volatile memory.
4. **Hardware Initialization:** Firmware initializes essential hardware components.
5. **Boot Preparation:** The firmware prepares the system to continue its configured startup process.

### Simple Working Diagram

```text
       Computer Power On
               |
               v
       CPU Starts Execution
               |
               v
      Firmware Instructions
       (Non-Volatile Memory)
               |
               v
      Hardware Initialization
               |
               v
       Boot Process Continues
```

### Real-World Example

When you turn on your computer, the processor executes startup instructions provided by system firmware. These instructions help initialize hardware and prepare the system to load Windows or Linux.

**Important:** ROM stores instructions; the CPU executes them. ROM itself does not perform processing.

> **Related Lesson:** The detailed BIOS, UEFI, POST and complete boot process will be covered separately in the dedicated BIOS, UEFI and POST lesson.

---

## 3. Types of ROM

Different ROM technologies have different methods of writing, erasing and updating stored information.

### 3.1 Mask ROM (MROM)

Mask ROM is programmed during the manufacturing process.

- Its contents are permanently defined during production.
- Users cannot normally modify or erase its contents.
- It is suitable for devices that require fixed instructions.

**Example:** Electronic devices that use factory-programmed instructions.

### 3.2 PROM (Programmable Read-Only Memory)

PROM is manufactured as blank memory and can be programmed once.

- Data is written after manufacturing.
- Once programmed, its contents cannot normally be erased.
- It is useful when permanent custom instructions are required.

**Example:** A manufacturer programs specific instructions into a device's PROM.

### 3.3 EPROM (Erasable Programmable Read-Only Memory)

EPROM can be erased using ultraviolet (UV) light and programmed again.

- It can be programmed multiple times.
- Its contents are typically erased together using UV light.
- It is an older technology and is rarely used in modern computers.

**Example:** Older electronic systems used EPROM to store firmware.

### 3.4 EEPROM (Electrically Erasable Programmable Read-Only Memory)

EEPROM can be erased and reprogrammed electrically.

- It does not require ultraviolet light for erasing.
- Stored information can be updated electronically.
- It can support more selective updates than traditional EPROM.

**Example:** Some electronic devices use EEPROM to preserve configuration settings.

### 3.5 Flash Memory

Flash memory is a type of electrically erasable non-volatile memory related to EEPROM technology.

- It retains data without electrical power.
- It can be erased and reprogrammed electronically.
- It typically erases data in blocks rather than individual bytes.
- It is widely used for firmware and software storage.

**Examples:**

- Firmware storage on modern computer motherboards.
- Operating system images in networking devices.
- Embedded firmware in electronic equipment.
- USB flash drives and memory cards.

### Comparison of ROM Technologies

| Type | How It Is Programmed or Erased | Can It Be Reprogrammed? |
|---|---|---|
| MROM | Programmed during manufacturing | No |
| PROM | Programmed after manufacturing | No, normally only once |
| EPROM | Erased using UV light | Yes |
| EEPROM | Erased electrically | Yes |
| Flash Memory | Electrically erased in blocks | Yes |

**Remember:** Flash memory is widely used in modern hardware because it allows firmware and other stored information to be updated without replacing the memory chip.

---

## 4. ROM vs RAM

ROM and RAM are both types of memory, but they have different purposes.

ROM is traditionally associated with storing firmware and persistent instructions, while RAM provides temporary working space for active programs and data.

### Comparison — ROM vs RAM

| Feature | ROM | RAM |
|---|---|---|
| Full Form | Read-Only Memory | Random Access Memory |
| Main Purpose | Stores firmware and persistent instructions | Stores active data and programs |
| Volatility | Non-volatile | Volatile |
| Power Off | Retains stored information | Normally loses stored information |
| Modification | Depends on memory technology | Easily modified during normal operation |
| Usage | Firmware and startup instructions | Running applications and processes |
| Example | Firmware flash memory | DDR4 and DDR5 RAM |

### Real-World Example

When you turn on your computer:

1. The processor begins executing startup instructions provided by firmware stored in non-volatile memory.
2. The firmware initializes hardware and prepares the system for booting.
3. The operating system and its active components are loaded into RAM.
4. The CPU uses RAM to access the data and instructions needed to run applications.

### Simple Memory Diagram

```text
+---------------------------+
|      ROM / FLASH          |
|  Firmware Instructions    |
+---------------------------+
             |
             v
+---------------------------+
|           CPU             |
|  Executes Instructions    |
+---------------------------+
             |
             v
+---------------------------+
|           RAM             |
|  Active Data and Programs |
+---------------------------+
```

**Key Difference:**

- **ROM:** Retains important information without electrical power.
- **RAM:** Provides temporary working memory while the system is operating.

---

## 5. ROM and Firmware in Networking Devices

Non-volatile memory is important in networking devices because routers and switches require stored instructions and software to start and operate.

Networking devices commonly use different memory technologies for firmware, operating system images, startup configurations and active operational data.

### 5.1 Memory Types in Cisco Devices

A traditional Cisco router architecture may use the following memory types:

| Memory Type | Main Purpose |
|---|---|
| ROM | Stores bootstrap code and diagnostic functions. |
| Flash | Stores IOS software images and other files. |
| NVRAM | Traditionally stores startup configuration. |
| RAM | Holds running IOS, running configuration and operational data. |

**Note:** Memory architecture and storage locations vary across Cisco device models and platforms. Some modern devices use different storage arrangements.

### 5.2 Basic Router Startup Process

A simplified startup process of a traditional Cisco router is:

1. **Power On:** The router receives electrical power.
2. **POST:** Hardware checks are performed, where supported by the platform.
3. **Bootstrap:** Startup code begins the boot process.
4. **IOS Loading:** The router loads its operating system image from flash or another configured source.
5. **Configuration Loading:** The router loads its startup configuration if one is available.
6. **Operation:** The router becomes ready to perform its networking functions.

### Simple Router Memory Diagram

```text
+---------------------------+
|           ROM             |
| Bootstrap / Diagnostic    |
| Code                      |
+---------------------------+

+---------------------------+
|          FLASH            |
| Cisco IOS Image           |
+---------------------------+

+---------------------------+
|          NVRAM            |
| Startup Configuration     |
+---------------------------+

+---------------------------+
|           RAM             |
| Running IOS               |
| Running Configuration     |
| Operational Data          |
+---------------------------+
```

### 5.3 Why Is Non-Volatile Memory Important in Networking?

1. **Firmware Storage:** Preserves software images and instructions required by a device.
2. **Startup Process:** Provides stored code needed to begin device initialization.
3. **Configuration Persistence:** Allows startup configuration to survive power loss when stored in persistent memory.
4. **Firmware Updates:** Allows administrators to install updated software or firmware images.
5. **Reliability:** Keeps important stored information available when the device is powered off.

**Important:** ROM, Flash and NVRAM are not interchangeable terms. They describe different memory technologies or storage roles. Always check the documentation for the particular device platform.

---

## 6. Quick Revision

| Topic | Key Point |
|---|---|
| ROM | Non-volatile memory traditionally used for persistent instructions. |
| Firmware | Software that provides low-level instructions for hardware. |
| MROM | Programmed during manufacturing. |
| PROM | Normally programmed only once. |
| EPROM | Erased using ultraviolet light. |
| EEPROM | Electrically erased and reprogrammed. |
| Flash Memory | Non-volatile memory erased and programmed in blocks. |
| RAM | Volatile working memory for active data and programs. |
| ROM in Networking | May contain bootstrap and diagnostic code. |
| Flash in Networking | Commonly stores operating system images. |
| NVRAM | Traditionally stores startup configuration on many Cisco platforms. |

---

## 7. Knowledge Check

1. What is ROM, and why is it called non-volatile memory?
2. What is the main purpose of firmware?
3. What is the difference between ROM and RAM?
4. What is the difference between PROM and EPROM?
5. How is EEPROM different from EPROM?
6. Why is flash memory commonly used in modern electronic devices?
7. What is the difference between firmware and an operating system?
8. What is the role of ROM in a traditional Cisco router?
9. What information is traditionally stored in Cisco router NVRAM?
10. Why is non-volatile memory important in networking devices?

---

## 8. Learning Method

**Learn → Understand → Verify → Document → Publish**

Study the theory first, understand the memory technologies, and then connect the concepts with computer and networking device architecture.

---

**Previous Lesson:** Lesson 02 — RAM (Random Access Memory)

**Next Lesson:** Lesson 04 — Motherboard and NIC
