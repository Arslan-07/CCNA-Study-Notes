
# LESSON 03 — ROM (Read-Only Memory)

**Section:** Computer Hardware Fundamentals  
**Learning Level:** Beginner

---

## 1. What is ROM?

ROM stands for **Read-Only Memory**. It is a type of non-volatile memory used to store important data and instructions that must remain available even when a computer is powered off.

ROM is commonly used to store firmware, which contains low-level instructions that help hardware devices start and operate.

Unlike RAM, ROM does not normally lose its stored information when power is removed.

### Main Characteristics of ROM

1. **Non-volatile Memory:** ROM retains stored information even when the power is off.
2. **Permanent Storage:** It stores important instructions required by hardware.
3. **Firmware Storage:** ROM is commonly used to store firmware.
4. **Data Retention:** Its contents remain stored without continuous electrical power.
5. **Limited Modification:** Traditional ROM cannot be easily modified, while modern ROM-based technologies can be updated.

### Examples of ROM

- BIOS or UEFI firmware in computers.
- Firmware in routers and switches.
- Embedded firmware in electronic devices.
- Startup instructions in hardware systems.

**Important:** Modern devices commonly use flash memory to store firmware. Although people still call this ROM, flash memory can be electronically erased and updated.

---

## 2. How ROM Works

ROM stores firmware and other important instructions that a device needs to perform basic operations.

When a computer is powered on, its processor begins executing instructions from a predefined startup location. These instructions lead to the execution of firmware stored in non-volatile memory.

The firmware initializes essential hardware components and helps the system start the operating system.

### Basic Working Process

1. **Power On:** The computer receives electrical power.
2. **Processor Starts:** The CPU begins executing instructions from its predefined startup location.
3. **Firmware Execution:** The system firmware, stored in non-volatile memory, starts running.
4. **Hardware Initialization:** Firmware checks and initializes important hardware components.
5. **Boot Device Selection:** Firmware identifies an available boot device, such as an SSD or HDD.
6. **Operating System Loading:** The boot process loads the operating system into RAM.
7. **System Ready:** The operating system takes control and the computer becomes ready to use.

### Simple Working Diagram

```text
       Computer Power On
               |
               v
        CPU Starts Execution
               |
               v
       Firmware (ROM/Flash)
               |
               v
       Hardware Initialization
               |
               v
        Boot Device Selection
               |
               v
       Operating System Loading
               |
               v
         Operating System
               |
               v
          System Ready
```

### Example

When you turn on your computer, firmware helps initialize the CPU, RAM and other hardware components. It then starts the boot process so that Windows can load from the storage drive.

**Important:** ROM stores firmware instructions. The CPU executes those instructions; ROM itself does not perform processing.

---

## 3. Types of ROM

There are several types of ROM. They differ in how data is written, erased and updated.

### 3.1 Mask ROM (MROM)

Mask ROM is programmed during the manufacturing process.

- Its contents are permanently stored.
- Users cannot normally modify or erase its contents.
- It is useful for devices that require fixed instructions.

**Example:** Some electronic devices use factory-programmed ROM for permanent instructions.

### 3.2 PROM (Programmable Read-Only Memory)

PROM is manufactured as blank memory and can be programmed once.

- Data is written after manufacturing.
- Once programmed, its contents cannot normally be erased.
- It is useful when permanent custom data is required.

**Example:** A device manufacturer can program specific instructions into PROM.

### 3.3 EPROM (Erasable Programmable Read-Only Memory)

EPROM can be erased using ultraviolet (UV) light and then programmed again.

- It can be programmed multiple times.
- Its entire contents are typically erased using UV light.
- It is an older technology and is rarely used in modern computers.

**Example:** Older electronic systems used EPROM to store firmware.

### 3.4 EEPROM (Electrically Erasable Programmable Read-Only Memory)

EEPROM can be erased and reprogrammed electrically.

- It does not require UV light for erasing.
- Data can be updated electronically.
- It is useful for storing configuration data and firmware.

**Example:** Some electronic devices use EEPROM to store settings.

### 3.5 Flash ROM (Flash Memory)

Flash memory is a modern form of electrically erasable non-volatile memory.

- It retains data without power.
- It can be erased and reprogrammed electronically.
- It is commonly used to store firmware.
- It is widely used in modern computers and networking devices.

**Example:** Modern routers, switches and computer motherboards commonly use flash memory for firmware storage.

### Comparison of ROM Types

| Type | Full Name | Can Be Reprogrammed? |
|---|---|---|
| MROM | Mask ROM | No |
| PROM | Programmable ROM | No, normally programmed once |
| EPROM | Erasable Programmable ROM | Yes, after UV erasing |
| EEPROM | Electrically Erasable Programmable ROM | Yes, electrically |
| Flash ROM | Flash Memory | Yes, electronically |

**Remember:** Flash memory is widely used in modern hardware because it allows firmware updates without replacing the memory chip.

---

## 4. ROM vs RAM

ROM and RAM are both types of memory, but they have different purposes.

RAM is used for temporary working data, while ROM is traditionally used to store permanent instructions and firmware.

### Comparison: ROM vs RAM

| Feature | ROM | RAM |
|---|---|---|
| Full Form | Read-Only Memory | Random Access Memory |
| Purpose | Stores firmware and permanent instructions | Stores active data and programs |
| Volatility | Non-volatile | Volatile |
| Power Off | Retains data | Normally loses data |
| Modification | Depends on ROM technology | Easily modified during normal operation |
| Usage | Firmware and startup instructions | Running applications and active processes |
| Example | Firmware flash memory | DDR4 and DDR5 RAM |

### Real-World Example

When you turn on your computer:

1. Firmware stored in ROM/flash memory starts the hardware initialization process.
2. The boot process begins loading Windows.
3. Windows and its active data are loaded into RAM.
4. The CPU accesses the required instructions and data to run the system.

### Simple Memory Diagram

```text
+---------------------------+
|       ROM / FLASH         |
|  Firmware and Startup     |
|  Instructions             |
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

- ROM = Stores firmware and important instructions.
- RAM = Provides temporary working memory for running programs.

---

## 5. BIOS and UEFI

BIOS and UEFI are types of system firmware that help a computer initialize its hardware and start the operating system.

They are stored in non-volatile memory, commonly flash memory, on the motherboard.

### 5.1 What is BIOS?

BIOS stands for **Basic Input/Output System**.

It is traditional motherboard firmware that initializes hardware and starts the computer's boot process.

### Main Functions of BIOS

1. Performs basic hardware initialization.
2. Checks essential hardware during startup.
3. Identifies available boot devices.
4. Starts the operating system boot process.
5. Provides basic hardware configuration settings.

### 5.2 What is UEFI?

UEFI stands for **Unified Extensible Firmware Interface**.

It is the modern firmware interface designed to replace traditional BIOS functionality.

UEFI provides more advanced features and a flexible environment for starting the operating system.

### Main Features of UEFI

1. Supports modern hardware and firmware features.
2. Supports GPT partitioning and large boot drives.
3. Supports Secure Boot.
4. Can provide a graphical firmware setup interface.
5. Supports a more flexible boot process.

### BIOS vs UEFI

| Feature | BIOS | UEFI |
|---|---|---|
| Full Form | Basic Input/Output System | Unified Extensible Firmware Interface |
| Type | Traditional firmware interface | Modern firmware interface |
| Boot Support | Traditionally uses MBR | Supports GPT and can also support MBR |
| Interface | Usually text-based | Can support graphical interfaces |
| Secure Boot | Not a standard BIOS feature | Supports Secure Boot |
| Modern Usage | Older systems | Most modern computers |

### 5.3 What is POST?

POST stands for **Power-On Self-Test**.

It is a startup process that checks essential hardware components when a computer is powered on.

During POST, the firmware checks components such as:

- CPU
- RAM
- Keyboard
- Basic hardware devices

If a serious hardware problem is detected, the system may display an error message or produce beep codes, depending on the hardware.

### 5.4 What is Secure Boot?

Secure Boot is a UEFI security feature that helps prevent unauthorized or untrusted boot software from running during startup.

It checks digital signatures of boot components against trusted keys before allowing them to execute.

**Important:** BIOS and UEFI are firmware interfaces, not operating systems. They help prepare the computer to load an operating system such as Windows or Linux.

---

## 6. ROM in Networking Devices

ROM and non-volatile flash memory are important in networking devices because routers and switches need firmware and startup instructions to operate.

Networking devices commonly store firmware, boot instructions and other important files in non-volatile memory.

### 6.1 ROM/Flash Memory in a Router

A router uses firmware and startup instructions to initialize its hardware and load its network operating system.

For example, a Cisco router may use:

- **ROM:** Stores bootstrap or startup-related code and diagnostic functions, depending on the platform.
- **Flash Memory:** Stores the IOS image and other files.
- **NVRAM:** Traditionally stores the startup configuration on many Cisco platforms.
- **RAM:** Holds the running operating system, active configuration and operational data.

### Memory Types in Cisco Devices

| Memory Type | Purpose |
|---|---|
| ROM | Stores bootstrap code and diagnostic functions |
| Flash | Stores IOS software images and other files |
| NVRAM | Stores startup configuration on many platforms |
| RAM | Holds running IOS, running configuration and operational data |

### 6.2 Basic Router Startup Process

1. **Power On:** The router receives power.
2. **POST:** Hardware components are checked.
3. **Bootstrap:** Startup code begins the boot process.
4. **IOS Loading:** The router loads its IOS image from flash memory or another configured source.
5. **Configuration Loading:** The router loads its startup configuration, if available.
6. **Operation:** The router becomes ready to perform its networking functions.

### Simple Router Memory Diagram

```text
+---------------------------+
|       ROM                 |
|  Bootstrap / Startup Code |
+---------------------------+

+---------------------------+
|       FLASH MEMORY        |
|  Cisco IOS Image          |
+---------------------------+

+---------------------------+
|       NVRAM               |
|  Startup Configuration    |
+---------------------------+

+---------------------------+
|         RAM               |
|  Running IOS              |
|  Running Configuration    |
|  Routing Information      |
+---------------------------+
```

### 6.3 Why Is Non-Volatile Memory Important in Networking?

1. **Firmware Storage:** Stores the operating system and firmware required by the device.
2. **Startup Process:** Provides instructions needed to initialize the device.
3. **Configuration Storage:** Helps preserve startup configuration on devices that use NVRAM or other persistent storage.
4. **Firmware Updates:** Allows network administrators to install updated firmware or operating system images.
5. **Reliability:** Retains important information even when the device is powered off.

**Important Cisco Note:** Memory architecture differs between Cisco device models and platforms. Do not assume every router or switch uses exactly the same memory layout.

---

## 7. Practical — Check BIOS/UEFI Information in Windows

In this practical exercise, we will check BIOS/UEFI information using Windows built-in tools.

### 7.1 Method 1: Using System Information

**Step 1:** Press `Windows + R`.

**Step 2:** Type:

```powershell
msinfo32
```

**Step 3:** Press Enter.

The System Information window will open.

**Step 4:** Find these fields under System Summary:

| Field | Information |
|---|---|
| BIOS Version/Date | Firmware manufacturer, version and date |
| BIOS Mode | Shows UEFI or Legacy |
| BaseBoard Manufacturer | Motherboard manufacturer |
| BaseBoard Product | Motherboard model |

**Step 5:** Check the BIOS Mode field.

It will normally show:

- UEFI
- Legacy

**Note:** Legacy indicates that Windows is booted using the traditional BIOS-compatible boot mode. It does not necessarily mean that the motherboard has no UEFI firmware.

### 7.2 Method 2: Using PowerShell

**Step 1:** Open Windows PowerShell.

**Step 2:** Run this command:

```powershell
Get-CimInstance Win32_BIOS | Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

This command displays:

- **Manufacturer:** BIOS/firmware manufacturer.
- **SMBIOSBIOSVersion:** Reported firmware version.
- **ReleaseDate:** Reported firmware release date.

### 7.3 Method 3: Check BIOS Mode Using PowerShell

Run:

```powershell
Get-ComputerInfo -Property BiosFirmwareType
```

This command displays the firmware type reported by Windows.

### 7.4 Practical Verification Table

After completing the practical, record your system information:

| Field | Your System Information |
|---|---|
| BIOS Manufacturer | __________ |
| BIOS Version | __________ |
| BIOS Release Date | __________ |
| BIOS Mode | __________ |
| Motherboard Manufacturer | __________ |
| Motherboard Model | __________ |

### Practical Learning Outcome

After completing this exercise, you should be able to:

1. Open Windows System Information.
2. Identify BIOS/UEFI firmware details.
3. Check whether Windows is using UEFI or Legacy boot mode.
4. Use PowerShell to retrieve BIOS information.
5. Understand the role of firmware in computer startup.

**Safety Note:** Checking BIOS information is safe. Do not change firmware settings or update BIOS/UEFI during this exercise.

---

## 8. Quick Revision

| Topic | Key Point |
|---|---|
| ROM | Non-volatile memory used to store important instructions and firmware. |
| Firmware | Software stored in non-volatile memory that controls hardware operations. |
| MROM | Programmed during manufacturing. |
| PROM | Can normally be programmed only once. |
| EPROM | Erased using ultraviolet light. |
| EEPROM | Electrically erased and reprogrammed. |
| Flash Memory | Modern non-volatile memory used for firmware storage. |
| BIOS | Traditional system firmware interface. |
| UEFI | Modern firmware interface. |
| POST | Checks essential hardware during startup. |
| Secure Boot | Helps prevent unauthorized boot software from running. |
| Networking Devices | Use ROM and flash memory for startup code and firmware. |

---

## 9. Knowledge Check

1. What is ROM, and why is it called non-volatile memory?
2. What is the main difference between RAM and ROM?
3. What is the difference between PROM and EPROM?
4. Why is flash memory commonly used in modern devices?
5. What is the main purpose of BIOS and UEFI?
6. What happens during POST?
7. What is the purpose of Secure Boot?
8. What is the difference between ROM, Flash, NVRAM and RAM in a Cisco router?
9. Which Windows command opens System Information?
10. How can you check whether Windows is booted in UEFI or Legacy mode?

---

## 10. Learning Method

**Learn → Understand → Verify → Document → Publish**

Theory is studied first, followed by practical verification and documentation.

---

**Previous Lesson:** [Lesson 02 — RAM](1-CPU.md)

**Previous Lesson:** [Lesson 02 — RAM](2-RAM.md)

**Next Lesson:** Lesson 4-Motherboard
