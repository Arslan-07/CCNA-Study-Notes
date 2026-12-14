# Lesson 06 — HDD and SSD (Storage Devices)
**Section:** Computer Hardware Fundamentals
---
This lesson explains computer storage, Hard Disk Drives (HDDs), Solid State Drives (SSDs), their working principles, components, advantages, disadvantages, interfaces, form factors, networking applications, and practical Windows storage inspection.

It also covers common storage problems and basic troubleshooting techniques.

---

## 1. What Is Storage?

Storage is a computer component or device used to save data, files, applications, and operating systems for long-term use.

Unlike RAM, storage retains data when the computer is turned off. This is known as **non-volatile storage**.

### Examples of Storage Devices

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- USB Flash Drive
- Memory Card

### Storage vs RAM

| RAM | Storage |
|---|---|
| Temporary working memory | Long-term data storage |
| Volatile | Non-volatile |
| Used for active programs and data | Used for files, applications, and operating systems |
| Data is normally lost when power is removed | Data remains saved when power is removed |
| Generally much faster | Generally slower than RAM |

**Important:** RAM and storage perform different functions. Storage keeps data for future use, while RAM provides temporary working space for currently running processes.

---

## 2. Types of Storage Devices

There are different types of storage devices used in computers and other electronic systems.

### 1. HDD — Hard Disk Drive

HDD stores data using magnetic technology on rotating disks called platters.

**Common Uses:**
- Desktop computers
- Laptops
- Servers
- Backup systems
- Large-capacity storage systems

### 2. SSD — Solid State Drive

SSD stores data using NAND flash memory chips. It has no moving mechanical parts.

**Common Uses:**
- Modern laptops
- Desktop computers
- Servers
- High-performance systems

### 3. USB Flash Drive

A USB flash drive is a small portable storage device connected through a USB port.

**Common Uses:**
- File transfer
- Data backup
- Operating system installation
- Portable file storage

### 4. Memory Card

A memory card is a small storage device commonly used in mobile phones, cameras, and other portable equipment.

**Common Uses:**
- Photos and videos
- Mobile device storage
- Camera storage
- Portable data storage

---

## 3. HDD — Hard Disk Drive

HDD stands for **Hard Disk Drive**.

It is a non-volatile storage device that uses magnetic technology to store digital data on rotating platters.

### Main Components of an HDD

1. **Platters:** Circular disks with magnetic surfaces where data is stored.
2. **Spindle:** Rotates the platters at a specified speed.
3. **Read/Write Heads:** Read and write data on the platter surfaces.
4. **Actuator Arm:** Moves the read/write heads to the required positions.
5. **Controller Board:** Controls drive operations and communication with the computer.

### How an HDD Works

1. The spindle motor rotates the platters.
2. The actuator moves the read/write heads to the required track.
3. The heads read or write data using magnetic signals.
4. The controller manages data operations and communication with the computer.

### HDD Working Diagram

```text
          HDD Structure

   +-------------------------+
   |                         |
   |       Platters          |
   |    (Magnetic Disks)     |
   |                         |
   |     Read/Write Heads    |
   |             |           |
   |        Actuator Arm     |
   |                         |
   |          Spindle        |
   |                         |
   |      Controller Board   |
   |                         |
   +-------------------------+
```

### HDD Rotation Speed

HDD rotational speed is commonly measured in RPM (Revolutions Per Minute).

Examples:

- 5400 RPM
- 7200 RPM
- 10000 RPM

Higher RPM can improve certain access operations because the platters rotate faster. However, RPM alone does not determine the complete data transfer performance of an HDD.

Other factors include:

- Data density
- Cache size
- Interface
- Firmware
- Workload type

### Advantages of HDD

- Lower cost per GB in many capacity ranges.
- Available in large storage capacities.
- Useful for backups and large files.
- Suitable for bulk data storage.

### Disadvantages of HDD

- Generally slower than SSDs.
- Contains moving mechanical parts.
- Can produce noise and vibration.
- More sensitive to physical shocks.
- Mechanical components can wear out.

---

## 4. SSD — Solid State Drive

SSD stands for **Solid State Drive**.

It is a non-volatile storage device that stores data using NAND flash memory.

Unlike HDDs, SSDs have no moving mechanical parts.

### Main Components of an SSD

1. **NAND Flash Memory:** Stores data in non-volatile memory cells.
2. **Controller:** Manages reading, writing, error correction, and data movement.
3. **DRAM Cache (if available):** Helps manage mapping information and certain storage operations.
4. **Firmware:** Controls SSD operations and internal management.

**Note:** Not all SSDs contain a dedicated DRAM cache. Some SSDs use other techniques, such as Host Memory Buffer (HMB), where supported.

### How an SSD Works

1. The computer sends a read or write request.
2. The SSD controller receives and processes the request.
3. NAND flash memory stores or retrieves the required data.
4. The controller manages internal operations such as error correction and wear management.
5. The requested data is transferred between the SSD and the computer.

### SSD Working Diagram

```text
          SSD Structure

   +-------------------------+
   |                         |
   |     SSD Controller      |
   |                         |
   |     NAND Flash Chips    |
   |                         |
   |       DRAM Cache        |
   |        (Optional)       |
   |                         |
   |        Firmware         |
   |                         |
   +-------------------------+
```

### Important SSD Technologies

- **Wear Leveling:** Distributes write operations across memory cells to help manage flash memory wear.
- **TRIM:** Allows the operating system to inform a supported SSD about data blocks that are no longer in use.
- **Garbage Collection:** Helps the SSD organize and reclaim flash memory space for future writes.
- **ECC:** Error Correction Code helps detect and correct certain data errors.

### Advantages of SSD

- Generally faster than traditional HDDs.
- No moving mechanical parts.
- Silent operation.
- Often lower power consumption.
- Better resistance to physical shocks.
- Faster application loading and system startup in many cases.

### Disadvantages of SSD

- Usually more expensive per GB than HDDs.
- NAND flash memory has limited write endurance.
- Data recovery can be difficult in some failure cases.
- Performance and endurance vary by model and technology.

---

## 5. HDD vs SSD

HDD and SSD are both non-volatile storage devices, but they use different technologies.

### Comparison Table

| Feature | HDD | SSD |
|---|---|---|
| Technology | Magnetic storage | NAND flash memory |
| Moving Parts | Yes | No |
| Performance | Generally slower | Generally faster |
| Noise | May produce noise | Silent |
| Shock Resistance | More sensitive | Generally better |
| Power Consumption | Often higher | Often lower |
| Cost per GB | Usually lower | Usually higher |
| Best Use | Large, low-cost storage | Operating systems and applications |

### Which One Should We Use?

**Use an SSD when:**
- You need faster system startup.
- You want applications to load quickly.
- You need better general storage responsiveness.
- You are upgrading an older computer.

**Use an HDD when:**
- You need large storage capacity at a lower cost.
- You want to store large files.
- You need additional backup or archive storage.

### Using Both HDD and SSD

Many computers use both storage technologies.

Example:

- SSD: Operating system and frequently used applications.
- HDD: Large files, media, and additional storage.

**Important:** Actual performance depends on the drive model, interface, workload, and system configuration.

---

## 6. SSD Form Factors and Interfaces

SSDs are available in different physical shapes and use different connection technologies.

### 1. 2.5-Inch SATA SSD

- Has a rectangular physical design.
- Commonly connects through the SATA interface.
- Often used in laptops and desktop computers.
- Can replace a compatible 2.5-inch HDD.

### 2. M.2 SSD

- Small, thin storage device.
- Installs directly into a compatible M.2 slot.
- Common in modern laptops and desktop computers.
- Available in different physical lengths, such as 2242 and 2280.

**Important:** M.2 is a physical form factor and connector specification. An M.2 SSD may use SATA or PCIe/NVMe technology, depending on the drive and motherboard support.

### 3. PCIe Add-In Card SSD

- Installed in a compatible PCIe expansion slot.
- Commonly used in high-performance systems and servers.
- Can provide high storage performance.

### Common Interfaces and Technologies

| Technology | Description |
|---|---|
| SATA | Storage interface used by many HDDs and SSDs. |
| PCIe | High-speed connection technology used by modern SSDs. |
| NVMe | Storage communication protocol commonly used over PCIe. |
| USB | Connection interface used by external storage devices. |

### Important Differences

- **M.2:** Physical form factor and connector.
- **SATA:** Storage interface.
- **PCIe:** High-speed connection technology.
- **NVMe:** Storage communication protocol.

**Important:** Not every M.2 slot supports both SATA and NVMe SSDs. Always check the motherboard or laptop manufacturer's specifications before purchasing a drive.

---

## 7. Storage in Networking

Storage plays an important role in network infrastructure and IT environments.

### 1. Storage in Servers

Servers use storage to save:

- User files
- Applications
- Databases
- Website data
- Backups
- System logs
- Virtual machine files

### 2. Storage in Routers and Switches

Networking devices use different types of memory and storage depending on their model and platform.

For example, many traditional Cisco platforms use the following memory architecture:

| Memory Type | General Purpose |
|---|---|
| RAM | Running processes, operational data, and active configuration |
| NVRAM | Stores startup configuration on platforms that use it |
| Flash | Stores IOS images and other system software |
| ROM | Stores startup and diagnostic code |

**Note:** Cisco memory architecture varies across device families. Not every router or switch uses exactly the same arrangement.

### 3. Storage for Network Backups

Network administrators maintain backups to protect important configurations and data.

Examples:

- Router configuration backups
- Switch configuration backups
- Firewall configuration backups
- Server backups
- Network logs
- Database backups

### Simple Network Storage Diagram

```text
         Network Users
               |
               |
            Switch
               |
               |
             Router
               |
               |
            Network
               |
               |
         +-------------+
         |   Server    |
         |             |
         |   Storage   |
         |             |
         +-------------+
```

**Important:** This section introduces storage in networking environments. Detailed Cisco device memory architecture and configuration backup procedures belong in the relevant networking lessons.

---

## 8. Practical Lab — Check Your Computer's Storage

**Objective:** Identify storage devices, inspect partitions, check volumes, and understand basic storage information using Windows.

### Practical 01 — Disk Management

1. Press `Windows + R`.
2. Type:

```text
diskmgmt.msc
```

3. Press Enter.
4. Disk Management will open.
5. Inspect the available disks and partitions.
6. Check their sizes, drive letters, and file systems.

**What You Should Observe:**

- Disk numbers.
- Partition sizes.
- Drive letters.
- Partition status.
- Unallocated space, if available.

### Practical 02 — Check Storage in Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the Performance tab.
3. Select Disk.
4. Inspect the displayed disk information.

You may see:

- Disk model.
- Disk type, where detected.
- Active time.
- Read speed.
- Write speed.
- Capacity.

**Note:** Available details depend on the Windows version and storage device.

### Practical 03 — Check Physical Disks Using PowerShell

Open PowerShell and run:

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, HealthStatus, Size
```

This command displays physical disk information where supported by the system and storage controller.

**Note:** Some systems may report `Unspecified` for `MediaType`. This does not automatically mean the drive is faulty.

### Practical 04 — Check Partitions

Run:

```powershell
Get-Partition |
Select-Object DiskNumber, PartitionNumber, DriveLetter, Size
```

This command displays partition information, including disk number, partition number, drive letter, and size.

### Practical 05 — Check Volumes

Run:

```powershell
Get-Volume |
Select-Object DriveLetter, FileSystem, Size, SizeRemaining
```

This command displays volume information, including:

- Drive letter.
- File system.
- Total size.
- Remaining free space.

### Practical Record

| Storage Information | Your Result |
|---|---|
| Storage Device Model | |
| Storage Type | HDD / SSD / Unknown |
| Total Capacity | |
| Available Space | |
| File System | |
| Number of Disks | |
| Number of Partitions | |
| Health Status | |

**Important:** Windows may not identify the storage type or health status correctly on every system. Verify uncertain information using the drive manufacturer's supported tools.

---

## 9. Common Storage Problems and Troubleshooting

Storage devices can experience different problems that affect computer performance and data availability.

### 1. Slow Computer

**Possible Causes:**
- Older or slow HDD.
- Low free storage space.
- High background disk activity.
- Storage device problems.
- Other CPU, RAM, or software limitations.

**Initial Checks:**
- Check disk activity in Task Manager.
- Check available storage space.
- Identify background processes using the disk.
- Inspect drive health using supported diagnostic tools.

**Possible Solution:**
- Remove unnecessary files.
- Reduce unnecessary startup applications.
- Investigate disk errors.
- Consider an SSD upgrade if the system uses an older HDD.

### 2. Disk Not Detected

**Possible Causes:**
- Loose data cable.
- Faulty storage port.
- Power connection problem.
- Firmware configuration issue.
- Drive failure.

**Initial Checks:**
- Check SATA data and power connections, where applicable.
- Check the compatible storage port.
- Check whether the drive appears in BIOS/UEFI.
- Inspect storage controller settings.
- Use manufacturer diagnostics where appropriate.

### 3. Low Storage Space

**Possible Causes:**
- Large files.
- Temporary files.
- Unnecessary applications.
- Old backups.
- Downloaded media.

**Possible Solutions:**
- Remove unnecessary files.
- Uninstall unused applications.
- Move large files to another storage device.
- Review backup storage.
- Maintain separate backups of important data.

### 4. File System Errors

Windows provides the CHKDSK utility to check file-system errors.

To check the C: drive:

```cmd
chkdsk C:
```

To repair certain file-system errors:

```cmd
chkdsk C: /f
```

**Important:** CHKDSK checks file-system structures. It is not a complete physical health test of an HDD or SSD.

The `/f` option attempts to repair file-system errors. Depending on drive usage, Windows may ask to schedule the operation for the next restart.

### 5. Windows System File Problems

Run:

```cmd
sfc /scannow
```

This command checks and repairs protected Windows system files.

**Important:** SFC checks Windows system files. It does not test the physical health of a storage device.

### 6. HDD Unusual Noise

Clicking, grinding, or repeated unusual mechanical sounds may indicate a serious HDD problem.

**Recommended Actions:**

- Prioritize backing up important data if the drive is still accessible.
- Avoid unnecessary use of the drive.
- Do not repeatedly restart a suspected failing HDD.
- Seek professional inspection if the data is important.

**Important:** Do not format or initialize a drive before securing important data when data recovery is required.

### 7. SSD Performance or Health Problems

**Possible Causes:**
- Drive nearing its capacity.
- High write workload.
- Firmware issues.
- NAND flash wear.
- Controller or hardware failure.

**Initial Checks:**
- Check free storage space.
- Inspect health information using manufacturer tools.
- Check for firmware updates from the manufacturer.
- Review operating system storage warnings.

**Important:** SSD health indicators are model-dependent. Do not rely on one generic value to diagnose every SSD.

---

## 10. Quick Revision

| Topic | Key Point |
|---|---|
| Storage | Saves data for long-term use. |
| Non-Volatile | Retains data when power is removed. |
| HDD | Uses magnetic rotating platters. |
| SSD | Uses NAND flash memory. |
| HDD Moving Parts | Contains mechanical components. |
| SSD Moving Parts | Has no moving mechanical parts. |
| RPM | Measures HDD rotational speed. |
| NAND Flash | Stores data inside SSDs. |
| M.2 | Physical form factor and connector. |
| SATA | Storage interface. |
| PCIe | High-speed connection technology. |
| NVMe | Storage communication protocol. |
| Disk Management | Windows utility for inspecting disks and partitions. |
| CHKDSK | Checks and repairs certain file-system errors. |
| SFC | Checks and repairs protected Windows system files. |

---

## Knowledge Check

1. What is the difference between RAM and storage?
2. What does non-volatile mean?
3. How does an HDD store data?
4. What are the main components of an HDD?
5. What does RPM measure?
6. How does an SSD store data?
7. What is NAND flash memory?
8. What is the difference between HDD and SSD?
9. What is the difference between M.2 and NVMe?
10. What is the purpose of SATA?
11. Why do servers require storage?
12. What is the purpose of Disk Management?
13. What does the `Get-PhysicalDisk` command display?
14. What is the purpose of CHKDSK?
15. Why should important data be backed up before attempting major storage repairs?

**Learning Outcome:** After completing this lesson, you should understand HDD and SSD technologies, identify common storage interfaces and form factors, inspect storage devices in Windows, and perform basic storage troubleshooting.
