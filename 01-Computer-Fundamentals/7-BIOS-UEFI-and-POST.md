
# Lesson 07 — BIOS, UEFI and POST

## 1. What is BIOS?

**BIOS (Basic Input/Output System)** is firmware stored on the motherboard. It helps a computer start and checks basic hardware when the computer is powered on.

BIOS is responsible for:

- Initializing basic hardware components.
- Performing the POST process.
- Finding a bootable storage device.
- Starting the operating system loading process.

### How BIOS Works

1. The computer receives power.
2. The CPU starts executing firmware instructions.
3. BIOS initializes essential hardware.
4. BIOS performs POST checks.
5. BIOS searches for a bootable device.
6. It starts the bootloader, which begins loading the operating system.

### Important Point

Traditional BIOS uses an older firmware design. Modern computers commonly use UEFI instead.

---

## 2. What is UEFI?

**UEFI (Unified Extensible Firmware Interface)** is modern firmware that initializes computer hardware and manages the operating system boot process.

It is designed to replace traditional BIOS.

### Main Features of UEFI

1. Supports modern hardware.
2. Supports GPT partitioned disks.
3. Supports Secure Boot.
4. Can provide a graphical setup interface.
5. Supports flexible boot configurations.
6. Supports large storage devices and modern boot configurations.

### How UEFI Works

1. The computer receives power.
2. UEFI firmware initializes essential hardware.
3. It performs hardware checks.
4. UEFI identifies an available boot option.
5. It loads the appropriate bootloader.
6. The operating system starts loading.

**Important:** UEFI firmware is commonly stored in flash memory on the motherboard.

---

## 3. BIOS vs UEFI

| Feature | Traditional BIOS | UEFI |
|---|---|---|
| Full Form | Basic Input/Output System | Unified Extensible Firmware Interface |
| Design | Older firmware design | Modern firmware design |
| Interface | Usually text-based | Text or graphical |
| Partition Support | Commonly MBR | Supports GPT and can also support MBR |
| Secure Boot | Not a standard BIOS feature | Supports Secure Boot |
| Boot Process | Uses traditional boot method | Uses UEFI boot manager and boot applications |
| Modern Systems | Less common | Widely used |

### Key Difference

Traditional BIOS commonly boots from an MBR disk using Legacy boot methods. UEFI commonly boots from a GPT disk using an EFI System Partition.

However, UEFI can also support MBR in some configurations.

---

## 4. What is POST?

**POST (Power-On Self-Test)** is a hardware checking process performed when a computer starts.

Its purpose is to check whether essential hardware components are working properly before the operating system loads.

### Components Checked During POST

- CPU
- RAM
- Motherboard
- Basic display hardware
- Keyboard and other essential devices (depending on firmware and configuration)

### How POST Works

1. Computer receives power.
2. Firmware starts executing.
3. Essential hardware is initialized.
4. Basic hardware checks are performed.
5. If checks pass, the boot process continues.
6. If a serious problem is detected, the computer may display an error, beep code, or diagnostic LED.

### POST Failure Examples

| Problem | Possible Indication |
|---|---|
| RAM problem | Memory error or beep code |
| CPU problem | CPU diagnostic LED or startup failure |
| Display problem | No display |
| Keyboard problem | Keyboard-related startup warning on some systems |

**Note:** Beep codes and diagnostic lights depend on the motherboard manufacturer and model.

---

## 5. Complete Computer Boot Process

The boot process is the sequence of steps a computer follows from power-on until the operating system becomes ready.

### Boot Process Steps

**Step 1 — Power On**

The power supply provides the required electrical power to the computer components.

**Step 2 — Firmware Starts**

BIOS or UEFI firmware begins executing its startup instructions.

**Step 3 — Hardware Initialization**

Firmware initializes essential hardware components.

**Step 4 — POST**

The firmware performs basic hardware checks.

**Step 5 — Boot Device Selection**

Firmware identifies a bootable device according to the configured boot order.

**Step 6 — Bootloader Starts**

The firmware starts the appropriate bootloader.

**Step 7 — Operating System Loads**

The bootloader starts loading the operating system kernel and required components.

**Step 8 — Login Screen**

The operating system completes startup and displays the login screen.

### Boot Process Diagram

```text
       Computer Power On
               |
               v
       Power Supply Starts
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
          Login Screen
```

### Why Is This Important for Network Engineers?

Network engineers may troubleshoot computers and servers that cannot start because of:

- Incorrect boot order.
- Missing boot devices.
- Firmware configuration problems.
- Storage failures.
- Operating system bootloader errors.

---

## 6. Boot Modes: MBR and GPT

MBR and GPT are partitioning methods used to organize storage devices.

They define how a disk's partitions are structured.

### 1. MBR (Master Boot Record)

MBR is an older disk partitioning method.

**Main Features:**

- Supports up to four primary partitions.
- Supports larger partition arrangements through extended and logical partitions.
- Commonly supports disks up to approximately 2 TB with standard 512-byte logical sectors.
- Commonly used with Legacy BIOS boot mode.

### 2. GPT (GUID Partition Table)

GPT is a modern disk partitioning method.

**Main Features:**

- Supports very large storage devices.
- Supports many partitions, depending on the operating system.
- Stores backup partition information.
- Uses partition integrity checks.
- Commonly used with UEFI boot mode.

### MBR vs GPT

| Feature | MBR | GPT |
|---|---|---|
| Full Form | Master Boot Record | GUID Partition Table |
| Technology | Older | Modern |
| Partition Limit | Four primary partitions | Usually many partitions |
| Disk Size | Commonly up to about 2 TB | Supports very large disks |
| Backup Partition Data | No standard backup copy | Backup partition information |
| Common Boot Mode | Legacy BIOS | UEFI |

### Relationship Between BIOS, UEFI, MBR and GPT

| Firmware Mode | Common Disk Configuration |
|---|---|
| Legacy BIOS | MBR |
| UEFI | GPT |

**Important:** These are common configurations, not absolute rules. Some systems support additional combinations.

---

## 7. BIOS / UEFI Settings

BIOS and UEFI provide configuration options that control how a computer starts and manages certain hardware features.

### Common Settings

**1. Boot Order**

Controls which device the computer tries to boot from first.

Examples:

- SSD
- HDD
- USB Drive
- Network Boot (PXE), if supported

**2. Secure Boot**

A UEFI security feature that helps prevent unauthorized or untrusted boot software from loading.

**3. Virtualization Technology**

Allows supported CPUs and systems to run virtual machines more efficiently.

Examples:

- Intel VT-x
- AMD-V

**4. TPM (Trusted Platform Module)**

A security feature used for hardware-based security functions, including support for technologies such as BitLocker.

**5. SATA Mode**

Controls how compatible SATA storage devices are presented to the operating system.

Examples:

- AHCI
- RAID

**6. System Date and Time**

Allows configuration of the firmware clock.

### Important Safety Note

Do not change BIOS/UEFI settings without understanding their purpose.

Incorrect settings may prevent the operating system from booting. Before changing settings, record the original values.

---

## 8. Practical Lab — Check Your BIOS / UEFI

In this practical, we will check the firmware information of our Windows computer.

### Method 1 — Using System Information

1. Press `Windows + R`.
2. Type:

```text
msinfo32
```

3. Press Enter.
4. Find these fields:

| Field | Information |
|---|---|
| BIOS Version/Date | Firmware version and date |
| BIOS Mode | UEFI or Legacy |
| BaseBoard Manufacturer | Motherboard manufacturer |
| BaseBoard Product | Motherboard model |

### Method 2 — Using PowerShell

Open PowerShell and run:

**Check BIOS Information**

```powershell
Get-CimInstance Win32_BIOS |
Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

**Check Firmware Boot Mode**

```powershell
Get-ComputerInfo -Property BiosFirmwareType
```

**Check Motherboard Information**

```powershell
Get-CimInstance Win32_BaseBoard |
Select-Object Manufacturer, Product, Version
```

### Method 3 — Check Disk Partition Style

Open PowerShell and run:

```powershell
Get-Disk |
Select-Object Number, FriendlyName, PartitionStyle, Size
```

This command displays the partition style of detected disks, such as GPT or MBR.

### Practical Record

| Information | Your Result |
|---|---|
| BIOS Manufacturer | |
| BIOS Version | |
| BIOS Mode | |
| Motherboard Model | |
| Disk Partition Style | |

**Note:** A computer may have multiple disks with different partition styles. Check the disk containing Windows when investigating its boot configuration.

---

## 9. Common Boot Problems

Boot problems occur when a computer cannot complete its startup process.

### 1. No Bootable Device Found

**Possible Causes:**

- SSD or HDD is not detected.
- Incorrect boot order.
- Missing operating system.
- Damaged bootloader.

**Solution:**

- Check whether the storage device is detected in firmware settings.
- Verify the boot order.
- Check storage connections.
- Use Windows recovery tools if required.

### 2. Computer Turns On but No Display

**Possible Causes:**

- RAM problem.
- Display cable problem.
- Graphics hardware problem.
- Motherboard issue.

**Solution:**

- Check the monitor and display cable.
- Check diagnostic LEDs or beep codes.
- If comfortable and safe, inspect RAM connections with the computer powered off and unplugged.

### 3. Computer Restarts Repeatedly

**Possible Causes:**

- Hardware failure.
- Power supply problem.
- Overheating.
- Operating system startup failure.

**Solution:**

- Check hardware diagnostic indicators.
- Check cooling and power connections.
- Use Windows recovery options when appropriate.

### 4. Incorrect Boot Order

**Problem:** The computer tries to start from the wrong device.

**Solution:**

- Open BIOS/UEFI setup.
- Check the boot order.
- Select the correct Windows boot option or system drive.
- Save changes only after confirming the correct settings.

### 5. UEFI and Legacy Boot Mode Mismatch

**Problem:** The firmware boot mode may not match the installed operating system's boot configuration.

**Solution:**

- Check the current BIOS Mode in System Information.
- Check the Windows disk partition style.
- Avoid switching Legacy/UEFI settings without checking the installation configuration.

### 6. Windows Bootloader Problem

**Possible Causes:**

- Corrupted boot files.
- Failed system update.
- Damaged system partition.

**Solution:**

- Use Windows Recovery Environment.
- Try Startup Repair.
- Use appropriate recovery tools and backups.

**Important:** Do not format the system disk or change partition settings without securing important data.

---

## 10. Quick Revision

- BIOS is traditional motherboard firmware.
- UEFI is the modern firmware interface used by most modern computers.
- POST checks essential hardware during startup.
- The boot process starts with power-on and ends when the operating system becomes ready.
- MBR and GPT are disk partitioning methods.
- UEFI commonly works with GPT.
- Secure Boot is a UEFI security feature.
- Boot order controls which device is checked first.
- `msinfo32` displays BIOS mode and firmware information.
- PowerShell can display firmware and disk partition information.

---

**Previous Lesson:** [Lesson 06 — HDD and SSD](06-HDD-and-SSD-Storage-Devices.md)

**Next Lesson:** Lesson 08 — To Be Announced
