
# Lesson 07 — HDD and SSD (Storage Devices)

## 1. What is Storage?

Storage is a computer component used to save data, files, applications, and the operating system for long-term use.

Unlike RAM, storage keeps data even when the computer is turned off. This is called **non-volatile memory**.

### Examples of Storage

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- USB Flash Drive
- Memory Card

### Storage vs RAM

| RAM | Storage |
|---|---|
| Temporary memory | Long-term data storage |
| Volatile | Non-volatile |
| Faster access | Usually slower than RAM |
| Stores active data | Stores files and programs |
| Data is lost when power is off | Data remains saved |

---

## 2. Types of Storage Devices

There are different types of storage devices.

### 1. HDD (Hard Disk Drive)

HDD stores data on magnetic rotating disks called platters.

**Common uses:**
- Desktop computers
- Laptops
- Servers
- Backup systems

### 2. SSD (Solid State Drive)

SSD stores data using NAND flash memory chips. It has no moving mechanical parts.

**Common uses:**
- Modern laptops
- Desktop computers
- Servers
- High-performance systems

### 3. USB Flash Drive

A small portable storage device connected through a USB port.

**Common uses:**
- File transfer
- Backup
- Installing operating systems

### 4. Memory Card

A small storage device commonly used in mobile phones, cameras, and other portable devices.

---

## 3. HDD Working

HDD stands for **Hard Disk Drive**.

It uses magnetic technology to store data on rotating platters.

### Main Components of HDD

1. **Platters:** Magnetic disks where data is stored.
2. **Spindle:** Rotates the platters.
3. **Read/Write Head:** Reads and writes data.
4. **Actuator Arm:** Moves the read/write head.
5. **Controller Board:** Controls HDD operations.

### How HDD Works

1. The motor rotates the platters.
2. The actuator arm moves the read/write head.
3. The head reads or writes data using magnetic signals.
4. The controller manages the storage operations.

### HDD Working Diagram

```text
        HDD Structure

   +----------------------+
   |       Platters       |
   |   (Magnetic Disks)   |
   |                      |
   |    Read/Write Head   |
   |           |          |
   |      Actuator Arm    |
   |                      |
   |       Spindle        |
   |                      |
   |    Controller Board  |
   +----------------------+
```

### HDD Rotation Speed

HDD speed is commonly measured in RPM (Revolutions Per Minute).

Examples:

- 5400 RPM
- 7200 RPM
- 10000 RPM

Higher RPM can improve access performance, but it does not directly represent the data transfer speed.

### Advantages of HDD

- Lower cost per GB.
- Available in large storage capacities.
- Useful for backups and large files.

### Disadvantages of HDD

- Slower than SSD.
- Contains moving mechanical parts.
- Can produce noise and vibration.
- More sensitive to physical shocks.

---

## 4. SSD Working

SSD stands for **Solid State Drive**.

It stores data using NAND flash memory. Unlike HDD, SSD has no moving mechanical parts.

### Main Components of SSD

1. **NAND Flash Memory:** Stores data.
2. **Controller:** Manages reading, writing, and data movement.
3. **DRAM Cache (if available):** Helps manage data operations.
4. **Firmware:** Controls SSD functions.

### How SSD Works

1. The computer sends a read or write request.
2. The SSD controller processes the request.
3. NAND flash memory stores or retrieves the required data.
4. The controller sends the data back to the computer.

### SSD Working Diagram

```text
       SSD Structure

   +----------------------+
   |      SSD Controller  |
   |                      |
   |   NAND Flash Chips   |
   |                      |
   |      DRAM Cache      |
   |       (Optional)     |
   |                      |
   |       Firmware       |
   +----------------------+
```

### Advantages of SSD

- Faster than traditional HDD.
- No moving mechanical parts.
- Silent operation.
- Lower power consumption in many cases.
- Better resistance to physical shocks.

### Disadvantages of SSD

- Usually more expensive per GB than HDD.
- Flash memory has limited write endurance.
- Data recovery can be difficult in some failure cases.

---

## 5. HDD vs SSD

HDD and SSD are both storage devices, but they use different technologies.

| Feature | HDD | SSD |
|---|---|---|
| Technology | Magnetic storage | NAND flash memory |
| Moving Parts | Yes | No |
| Speed | Usually slower | Usually faster |
| Noise | Can produce noise | Silent |
| Shock Resistance | More sensitive | Generally better |
| Power Consumption | Usually higher | Often lower |
| Cost per GB | Usually lower | Usually higher |
| Best Use | Large and low-cost storage | Operating system and applications |

### Which One Should We Use?

- Use SSD for faster boot time and application performance.
- Use HDD for large storage capacity at a lower cost.
- Many computers use both: SSD for the operating system and HDD for additional storage.

---

## 6. SSD Form Factors and Interfaces

SSD drives come in different physical shapes and use different connection technologies.

### 1. 2.5-inch SATA SSD

- Similar physical size to many laptop HDDs.
- Commonly connects through SATA.
- Used in laptops and desktop computers.

### 2. M.2 SSD

- Small, thin storage device.
- Connects directly to an M.2 slot on the motherboard.
- Common in modern laptops and desktops.
- Available in different lengths, such as 2242 and 2280.

**Important:** M.2 is a form factor and connector. An M.2 SSD may use SATA or PCIe/NVMe technology.

### 3. PCIe Add-in Card SSD

- Installed in a PCIe expansion slot.
- Commonly used in high-performance systems and servers.

### Common Interfaces and Technologies

| Technology | Description |
|---|---|
| SATA | Storage connection interface |
| PCIe | High-speed connection technology |
| NVMe | Storage communication protocol commonly used over PCIe |
| USB | Used by external storage devices |

### Important Difference

- **M.2:** Physical form factor and connector.
- **SATA:** Storage interface.
- **PCIe:** High-speed connection technology.
- **NVMe:** Protocol designed for fast storage communication.

Not every M.2 slot supports both SATA and NVMe SSDs. Always check the motherboard specifications before purchasing an SSD.

---

## 7. Storage in Networking

Storage plays an important role in networking devices and network infrastructure.

### 1. Storage in Servers

Servers use storage to save:

- User files
- Applications
- Databases
- Website data
- Backups
- System logs

### 2. Storage in Routers and Switches

Networking devices use different types of memory and storage depending on their model and platform.

For example, many Cisco devices use:

| Memory Type | Purpose |
|---|---|
| RAM | Running processes and active configuration |
| NVRAM | Stores startup configuration on platforms that use it |
| Flash | Stores IOS or other system software |
| ROM | Stores startup and diagnostic code |

**Note:** Memory architecture and storage usage can vary between networking device models.

### 3. Storage for Network Backups

Network administrators save configuration backups to prevent data loss.

Examples:

- Router configuration backups
- Switch configuration backups
- Firewall backups
- Network logs
- Server backups

### Simple Network Storage Diagram

```text
        Network Users
              |
           Switch
              |
           Router
              |
          Network
              |
        +-----------+
        |  Server   |
        |           |
        |  Storage  |
        +-----------+
```

---

## 8. Practical — Check Your Computer's Storage

In this practical, we will check the storage information of our Windows computer.

### Method 1: Disk Management

1. Press `Windows + R`.
2. Type:

```text
diskmgmt.msc
```

3. Press Enter.
4. Disk Management will open.
5. Check available disks, partitions, and their sizes.

### Method 2: Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the Performance tab.
3. Select Disk.
4. Check disk information and activity.

### Method 3: PowerShell

Open PowerShell and run:

**Check Physical Disks**

```powershell
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, Size
```

**Check Partitions**

```powershell
Get-Partition | Select-Object DiskNumber, PartitionNumber, DriveLetter, Size
```

**Check Volumes**

```powershell
Get-Volume | Select-Object DriveLetter, FileSystem, Size, SizeRemaining
```

### Information to Record

| Information | Your Result |
|---|---|
| Storage Type | HDD / SSD |
| Storage Capacity | |
| Available Space | |
| File System | |
| Number of Partitions | |
| Health Status | |

**Note:** Windows may show `Unspecified` for MediaType on some systems. This does not automatically mean the drive is faulty.

---

## 9. Common Storage Problems

Storage devices can face different problems.

### 1. Slow Computer

**Possible Causes:**
- Old or slow HDD.
- Low free storage space.
- Background disk activity.
- Storage device problems.

**Solution:**
- Check disk activity in Task Manager.
- Remove unnecessary files.
- Check storage health.
- Consider an SSD upgrade if the system uses an old HDD.

### 2. Disk Not Detected

**Possible Causes:**
- Loose cable.
- Faulty port.
- Power connection problem.
- Drive failure.

**Solution:**
- Check connections.
- Try another compatible port or cable.
- Check BIOS/UEFI detection.
- Use manufacturer diagnostics if needed.

### 3. Low Storage Space

**Possible Causes:**
- Large files.
- Temporary files.
- Unnecessary applications.
- Old backups.

**Solution:**
- Remove unnecessary files.
- Uninstall unused applications.
- Move large files to another storage device.
- Keep important backups.

### 4. Disk Errors

Windows provides the CHKDSK utility to check file-system errors.

```cmd
chkdsk C:
```

To repair certain file-system errors:

```cmd
chkdsk C: /f
```

**Note:** CHKDSK checks file-system problems. It does not provide a complete physical health test of the storage device.

### 5. Windows System File Problems

Run:

```cmd
sfc /scannow
```

This command checks and repairs protected Windows system files. It does not test physical disk health.

### 6. HDD Unusual Noise

Clicking or grinding sounds may indicate a mechanical problem.

**Solution:**
- Back up important data immediately if the drive is still accessible.
- Avoid unnecessary use of the drive.
- Get professional inspection if needed.

**Important:** If you suspect drive failure, prioritize data backup. Do not format the drive before securing important data.

---

## 10. Quick Revision

- Storage saves data for long-term use.
- HDD uses magnetic rotating platters.
- SSD uses NAND flash memory.
- HDD contains moving mechanical parts.
- SSD has no moving mechanical parts.
- SSD is generally faster than traditional HDD.
- M.2 is a form factor, while NVMe is a storage protocol.
- Servers use storage for files, applications, databases, and backups.
- Network administrators maintain configuration and data backups.
- Disk Management helps us inspect storage in Windows.

---
