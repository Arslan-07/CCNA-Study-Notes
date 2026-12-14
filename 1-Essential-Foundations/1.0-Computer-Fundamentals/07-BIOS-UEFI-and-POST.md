# Lesson 07 — BIOS, UEFI and POST
**Section:** Computer Hardware Fundamentals
-
This lesson explains BIOS, UEFI, Power-On Self-Test (POST), the computer boot process, MBR and GPT partitioning, firmware settings, and common startup problems.

It also includes practical Windows commands to inspect firmware information, boot mode, disk partition style, and Secure Boot status.

---

## 1. What Is BIOS?

**BIOS (Basic Input/Output System)** is traditional motherboard firmware that provides low-level instructions to initialize computer hardware and begin the operating system boot process.

BIOS firmware is stored in non-volatile memory on the motherboard, so its instructions remain available when the computer is turned off.

When a computer is powered on, the CPU begins executing firmware instructions from its predefined startup location.

### Main Responsibilities of BIOS

1. Initializes essential hardware components.
2. Performs the Power-On Self-Test (POST).
3. Identifies available boot devices.
4. Applies configured hardware and boot settings.
5. Locates boot code on the selected boot device.
6. Transfers control to the next stage of the boot process.

### How Traditional BIOS Works

1. The computer receives electrical power.
2. The CPU begins executing firmware instructions.
3. BIOS initializes essential hardware.
4. BIOS performs POST checks.
5. BIOS identifies a bootable device according to the configured boot order.
6. BIOS loads or transfers control to the boot code.
7. The bootloader begins loading the operating system.

### Important Point

Traditional BIOS is an older firmware design. Most modern computers use UEFI firmware instead.

---

## 2. What Is UEFI?

**UEFI (Unified Extensible Firmware Interface)** is a modern firmware interface that initializes computer hardware and manages the early stages of the operating system boot process.

UEFI was designed to overcome several limitations of traditional BIOS and provides a more flexible environment for modern computers.

### Main Features of UEFI

1. Supports modern hardware and system configurations.
2. Supports GPT-partitioned disks.
3. Provides Secure Boot functionality.
4. Supports graphical or text-based setup interfaces.
5. Supports flexible boot entries and boot applications.
6. Supports modern storage configurations and large disks.
7. Provides firmware services and configuration options.

### How UEFI Works

1. The computer receives electrical power.
2. The CPU begins executing firmware instructions.
3. UEFI initializes essential hardware.
4. Firmware performs startup checks.
5. UEFI Boot Manager identifies an available boot option.
6. UEFI loads the selected boot application, such as an operating system bootloader.
7. The operating system begins loading.

**Important:** UEFI firmware is commonly stored in flash memory on the motherboard.

### What Is UEFI Boot Manager?

UEFI Boot Manager manages available boot options and determines which boot application should run.

Examples of boot options include:

- Windows Boot Manager.
- Linux bootloader.
- USB boot device.
- Network boot option (PXE), if supported.

UEFI boot entries are commonly stored in firmware's non-volatile configuration storage.

---

## 3. BIOS vs UEFI

BIOS and UEFI perform similar basic responsibilities, but their designs and boot methods are different.

### Comparison Table

| Feature | Traditional BIOS | UEFI |
|---|---|---|
| Full Form | Basic Input/Output System | Unified Extensible Firmware Interface |
| Design | Older firmware design | Modern firmware interface |
| Interface | Usually text-based | Text or graphical |
| Boot Method | Traditional BIOS boot process | UEFI Boot Manager |
| Partition Support | Commonly MBR | Commonly GPT |
| Secure Boot | Not a standard BIOS feature | Supports Secure Boot |
| Boot Applications | Traditional boot code | EFI boot applications |
| Modern Systems | Less common | Widely used |

### Key Difference

Traditional BIOS commonly starts the boot process using boot code stored in the Master Boot Record (MBR).

UEFI commonly uses a GPT disk and loads an EFI boot application from the EFI System Partition (ESP).

However, some UEFI systems also support legacy boot through Compatibility Support Module (CSM), depending on firmware configuration.

**Important:** MBR and GPT are disk partitioning schemes, not firmware types.

---

## 4. What Is POST?

**POST (Power-On Self-Test)** is an initial hardware checking process performed by system firmware during computer startup.

Its purpose is to identify basic hardware problems before the system continues with the boot process.

### Components Checked During POST

Depending on the computer and firmware, POST may check:

- CPU initialization.
- RAM availability and basic operation.
- Motherboard and chipset initialization.
- Basic graphics/display hardware.
- Essential connected hardware and controllers.

The exact checks depend on the motherboard, firmware, and hardware configuration.

### How POST Works

1. The computer receives power.
2. The CPU begins executing firmware instructions.
3. Firmware initializes essential hardware.
4. POST performs initial hardware checks.
5. If required checks pass, startup continues.
6. If a serious problem is detected, the system may display an error, beep code, or diagnostic LED.

### POST Failure Examples

| Problem | Possible Indication |
|---|---|
| RAM problem | Memory error, beep code, or diagnostic LED |
| CPU problem | CPU diagnostic LED or startup failure |
| Display problem | No display or graphics-related warning |
| Motherboard problem | Diagnostic LED or failure to complete startup |
| Keyboard problem | Keyboard-related startup warning on some systems |

**Note:** Beep codes, diagnostic LEDs, and error messages vary by manufacturer and motherboard model.

### Why Is POST Important?

POST helps identify hardware-related startup problems before the operating system loads.

It is particularly useful when troubleshooting computers that power on but fail to start normally.

---

## 5. Complete Computer Boot Process

The boot process is the sequence of operations a computer performs from power-on until the operating system becomes ready.

### Boot Process Steps

**Step 1 — Power On**

The power supply provides the required electrical power to the computer components.

**Step 2 — CPU Starts Execution**

The CPU begins executing instructions from the system's firmware startup location.

**Step 3 — Firmware Initialization**

BIOS or UEFI initializes essential hardware and prepares the system for startup.

**Step 4 — POST**

The firmware performs initial hardware checks.

**Step 5 — Boot Device Selection**

The firmware identifies a bootable device according to the configured boot order or boot entries.

**Step 6 — Bootloader Starts**

The firmware transfers control to the appropriate boot code or boot application.

**Step 7 — Operating System Loads**

The bootloader loads or starts the operating system kernel and required components.

**Step 8 — Operating System Initialization**

The operating system initializes drivers, services, and other required components.

**Step 9 — Login Screen**

The operating system completes startup and displays the login screen or desktop.

### Boot Process Diagram

```text
         Computer Power On
                 |
                 v
         CPU Starts Execution
                 |
                 v
          BIOS / UEFI Starts
                 |
                 v
       Hardware Initialization
                 |
                 v
                POST
                 |
                 v
       Boot Device Selection
                 |
                 v
             Bootloader
                 |
                 v
       Operating System Loads
                 |
                 v
      Services and Drivers Start
                 |
                 v
           Login Screen
```

**Important:** The exact boot sequence differs between Legacy BIOS and UEFI systems. This diagram represents a simplified general startup process. Hardware initialization and POST may overlap rather than occur as completely separate stages.

### Why Is the Boot Process Important for Network Engineers?

Network engineers may need to troubleshoot computers, servers, and networking equipment that fail to start.

Common problems include:

- Incorrect boot order.
- Missing boot devices.
- Firmware configuration problems.
- Storage device failures.
- Operating system bootloader errors.
- Network boot configuration problems.

---

## 6. MBR and GPT Partitioning

MBR and GPT are disk partitioning schemes used to organize storage devices.

They define how partitions are structured and how information about those partitions is stored.

### 6.1 MBR — Master Boot Record

MBR is an older disk partitioning scheme.

### Main Features

1. Supports up to four primary partition entries.
2. Extended and logical partitions can be used to create additional partitions.
3. Commonly supports disks up to approximately 2 TB with standard 512-byte logical sectors.
4. Commonly used with Legacy BIOS boot mode.
5. Stores its primary partition information in the disk's MBR sector.

### 6.2 GPT — GUID Partition Table

GPT is a modern disk partitioning scheme.

### Main Features

1. Supports very large storage devices.
2. Supports multiple partitions; the actual limit depends on the operating system and implementation.
3. Maintains backup partition information.
4. Uses CRC checks to help detect corruption in partition structures.
5. Commonly used with UEFI boot mode.

### MBR vs GPT

| Feature | MBR | GPT |
|---|---|---|
| Full Form | Master Boot Record | GUID Partition Table |
| Technology | Older | Modern |
| Partition Limit | Four primary partition entries | Usually many partitions |
| Disk Size | Commonly up to about 2 TB with 512-byte logical sectors | Supports very large disks |
| Backup Partition Data | No equivalent backup partition table | Stores backup partition information |
| Data Integrity | Limited partition structure checks | Uses CRC checks |
| Common Boot Mode | Legacy BIOS | UEFI |

### EFI System Partition (ESP)

The **EFI System Partition (ESP)** is a special partition used by UEFI systems.

It stores EFI boot applications and related files needed to start operating systems.

For example, a Windows UEFI installation normally uses an EFI System Partition containing Windows Boot Manager files.

### Relationship Between BIOS, UEFI, MBR and GPT

| Firmware Mode | Common Disk Configuration |
|---|---|
| Legacy BIOS | MBR |
| UEFI | GPT |

**Important:** These are common configurations, not absolute rules. Some systems support additional combinations. For a standard Windows installation using native UEFI boot, GPT is normally required.

Do not confuse firmware mode with disk partition style.

---

## 7. BIOS / UEFI Settings

BIOS and UEFI provide configuration options that control hardware initialization, security, and the computer's boot process.

### 7.1 Boot Order

Boot order controls which device or boot option the firmware tries first.

Examples:

- SSD.
- HDD.
- USB drive.
- Network boot (PXE), if supported.

**Practical Example:** If USB is configured before the internal SSD, the computer may attempt to boot from a connected USB drive first.

### 7.2 Secure Boot

Secure Boot is a UEFI security feature that helps prevent unauthorized or untrusted boot software from loading during startup.

It verifies boot components using trusted digital signatures and firmware security policies.

**Purpose:** Helps protect the startup process against certain types of boot-level malware.

### 7.3 Virtualization Technology

Hardware virtualization allows supported processors to provide features used by virtual machine software.

Examples:

- Intel VT-x.
- AMD-V.

**Practical Use:** Virtualization is useful for running virtual machines and network labs using platforms such as VMware and VirtualBox.

### 7.4 TPM — Trusted Platform Module

TPM is a security technology that provides hardware-based security functions.

It can support:

- Secure storage of cryptographic keys.
- Platform integrity measurements.
- Windows security features.
- BitLocker-related security operations.

**Important:** TPM and Secure Boot are different security technologies. They can work together, but one does not replace the other.

### 7.5 SATA Mode

SATA mode controls how supported SATA storage devices are presented to the operating system.

Common options include:

- AHCI.
- RAID.

Changing this setting after operating system installation can sometimes cause startup problems if the required drivers or configuration are not available.

**Note:** AHCI is a SATA controller mode. It is not the operating mode for NVMe drives.

### 7.6 System Date and Time

Firmware settings may include system clock configuration.

Incorrect date and time can affect operating system timekeeping and may cause problems with certificates and network authentication.

### Important Safety Note

Do not change BIOS/UEFI settings without understanding their purpose.

Incorrect settings may prevent the operating system from booting.

Before changing any setting:

1. Record its original value.
2. Understand why the change is required.
3. Confirm that the computer supports the selected option.
4. Save changes only after verification.

---

## 8. Practical Lab — Check Your BIOS / UEFI Information

In this practical, we will inspect firmware information and boot configuration on a Windows computer.

No firmware settings need to be changed.

### Method 1 — Using System Information

1. Press `Windows + R`.
2. Type:

```text
msinfo32
```

3. Press Enter.
4. Find the following fields:

| Field | Information |
|---|---|
| BIOS Version/Date | Firmware version and date |
| BIOS Mode | UEFI or Legacy |
| BaseBoard Manufacturer | Motherboard manufacturer |
| BaseBoard Product | Motherboard model |
| Secure Boot State | Secure Boot status, when supported |

### Method 2 — Using PowerShell

Open PowerShell.

**Check BIOS Information**

```powershell
Get-CimInstance Win32_BIOS |
Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

This command displays the BIOS manufacturer, firmware version, and release date.

**Check Firmware Boot Mode**

```powershell
Get-ComputerInfo -Property BiosFirmwareType
```

This command displays the firmware type reported by Windows.

**Check Motherboard Information**

```powershell
Get-CimInstance Win32_BaseBoard |
Select-Object Manufacturer, Product, Version
```

This command displays motherboard manufacturer and product information.

### Method 3 — Check Disk Partition Style

Open PowerShell and run:

```powershell
Get-Disk |
Select-Object Number, FriendlyName, PartitionStyle, Size
```

This command displays the partition style of detected disks, such as GPT or MBR.

### Method 4 — Check Secure Boot Status

On a supported UEFI Windows system, run:

```powershell
Confirm-SecureBootUEFI
```

Possible results:

- `True`: Secure Boot is enabled.
- `False`: Secure Boot is disabled.
- An error may appear if the system does not support this command or is running in Legacy BIOS mode.

### Practical Record

| Information | Your Result |
|---|---|
| BIOS Manufacturer | |
| BIOS Version | |
| BIOS Mode | |
| Motherboard Model | |
| Secure Boot State | |
| Windows Disk Partition Style | |

**Note:** A computer may contain multiple disks with different partition styles. Identify the disk containing Windows when investigating its boot configuration.

---

## 9. Common Boot Problems and Troubleshooting

Boot problems occur when a computer cannot complete its startup process.

### 9.1 No Bootable Device Found

**Possible Causes:**

- SSD or HDD is not detected.
- Incorrect boot order.
- Missing operating system.
- Damaged bootloader.
- Incorrect firmware boot configuration.

**Troubleshooting:**

1. Check whether the storage device is detected in BIOS/UEFI.
2. Verify the configured boot order.
3. Check storage connections if the device is not detected.
4. Confirm the firmware boot mode.
5. Use operating system recovery tools if required.

### 9.2 Computer Turns On but No Display

**Possible Causes:**

- RAM problem.
- Display cable problem.
- Graphics hardware problem.
- Motherboard issue.

**Troubleshooting:**

1. Check the monitor power and display cable.
2. Check diagnostic LEDs or beep codes.
3. Verify the display connection.
4. If comfortable and safe, inspect RAM connections with the computer powered off and unplugged.

### 9.3 Computer Restarts Repeatedly

**Possible Causes:**

- Hardware failure.
- Power supply problem.
- Overheating.
- Operating system startup failure.

**Troubleshooting:**

1. Check hardware diagnostic indicators.
2. Check cooling and power connections.
3. Review recent hardware or software changes.
4. Use Windows recovery options when appropriate.

### 9.4 Incorrect Boot Order

**Problem:** The computer tries to start from the wrong device.

**Troubleshooting:**

1. Open BIOS/UEFI setup.
2. Check the boot order.
3. Select the correct Windows Boot Manager or system drive.
4. Save changes only after confirming the correct configuration.

### 9.5 UEFI and Legacy Boot Mode Mismatch

**Problem:** The firmware boot mode does not match the installed operating system's boot configuration.

**Troubleshooting:**

1. Check BIOS Mode in System Information.
2. Check the Windows disk partition style.
3. Confirm the installation's original boot configuration.
4. Avoid switching Legacy/UEFI settings without understanding the consequences.

### 9.6 Windows Bootloader Problem

**Possible Causes:**

- Corrupted boot files.
- Failed system update.
- Damaged system partition.

**Troubleshooting:**

1. Open Windows Recovery Environment.
2. Try Startup Repair.
3. Use appropriate recovery tools.
4. Restore from a backup if required.

**Important:** Do not format the system disk or change partition settings without securing important data.

---

## 10. Quick Revision

| Topic | Key Point |
|---|---|
| BIOS | Traditional motherboard firmware |
| UEFI | Modern firmware interface |
| POST | Initial hardware checking process |
| Bootloader | Starts the operating system loading process |
| Boot Order | Determines which boot option is tried first |
| MBR | Older disk partitioning scheme |
| GPT | Modern disk partitioning scheme |
| ESP | Stores UEFI boot applications |
| Secure Boot | Helps prevent unauthorized boot software |
| TPM | Provides hardware-based security functions |
| Virtualization | Supports virtual machine operation |
| AHCI | SATA controller mode |
| `msinfo32` | Displays system and firmware information |

---

## 11. Knowledge Check

1. What is BIOS, and what is its purpose?
2. What does UEFI stand for?
3. What are the main differences between BIOS and UEFI?
4. What is POST, and why is it important?
5. What happens after POST completes successfully?
6. What is the role of a bootloader?
7. What is the difference between MBR and GPT?
8. What is the purpose of the EFI System Partition?
9. What is Secure Boot?
10. What is the purpose of TPM?
11. Why should BIOS/UEFI settings be changed carefully?
12. Which Windows command can display BIOS Mode?
13. Which PowerShell command displays disk partition style?
14. What could cause a No Bootable Device error?

---

## 12. Learning Method

**Learn → Understand → Verify → Troubleshoot → Document → Publish**

First understand the firmware and boot process. Then inspect your own computer's firmware information using Windows tools.

Do not change firmware settings during this introductory practical.

---

**Previous Lesson:** [Lesson 06 — HDD and SSD](06-HDD-and-SSD-Storage-Devices.md)

**Next Lesson:** [Lesson 08 — Power Supply and Basic Hardware Checks](08-Power-Supply-and-Basic-Hardware-Checks.md)
