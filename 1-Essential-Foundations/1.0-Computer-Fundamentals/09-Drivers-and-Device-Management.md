# Lesson 09 — Drivers and Device Management

**Section:** Computer Hardware Fundamentals

## 1. What Is a Device Driver?

A **Device Driver** is system software that allows an operating system to communicate with and control a hardware device.

The operating system uses drivers to send instructions to hardware and receive information from it. A driver acts as an interface between the operating system and the device.

### Why Are Drivers Important?

- They allow hardware devices to work correctly.
- They help the operating system communicate with hardware.
- They provide access to specific device features.
- They help maintain hardware compatibility.
- They can improve device stability, performance, and security.

### How a Device Driver Works

1. A user application or operating system component requests a hardware operation.
2. The operating system passes the request through the appropriate driver.
3. The driver communicates with the hardware using device-specific instructions.
4. The hardware performs the requested operation.
5. The driver communicates the result back to the operating system.

### Simple Diagram

```text
       User Application
              |
              v
       Operating System
              |
              v
         Device Driver
              |
              v
        Hardware Device
```

### Example: Connecting a USB Keyboard

1. You connect a USB keyboard to the computer.
2. Windows detects the connected device.
3. Windows identifies and loads a suitable driver.
4. The driver enables communication between Windows and the keyboard.
5. You can start typing.

**Important:** Modern operating systems include many built-in drivers. Some devices require additional drivers from their manufacturers.

---

## 2. Types of Device Drivers

Different hardware devices require different drivers.

### 1. Network Driver

Allows the operating system to communicate with wired and wireless network adapters.

Examples:
- Ethernet driver
- Wi-Fi driver

### 2. Display Driver

Allows the operating system to communicate with graphics hardware and control display-related features.

Examples:
- Intel Graphics driver
- NVIDIA Graphics driver
- AMD Graphics driver

### 3. Audio Driver

Supports communication with audio hardware for sound input and output.

Examples:
- Realtek Audio driver
- High Definition Audio driver

### 4. Printer Driver

Allows the operating system and applications to send print jobs to a printer in a format the printer understands.

Examples:
- HP Printer driver
- Canon Printer driver

### 5. Storage Driver

Helps the operating system communicate with storage controllers and devices.

Examples:
- SATA controller driver
- NVMe controller driver
- RAID controller driver

### 6. USB Driver

Supports communication with USB controllers and connected USB devices.

Examples:
- USB host controller driver
- USB device driver

### Driver Types Summary

| Driver Type | Main Purpose |
|---|---|
| Network | Network communication |
| Display | Graphics and screen output |
| Audio | Sound input and output |
| Printer | Printing operations |
| Storage | Storage communication |
| USB | USB controller and device communication |

---

## 3. What Is Device Manager?

**Device Manager** is a built-in Windows management tool used to view and manage hardware devices and their drivers.

It helps users and administrators identify hardware problems, check driver information, and manage connected devices.

### Main Functions

- View installed and detected hardware devices.
- Check device status.
- View driver details.
- Update drivers.
- Enable and disable devices.
- Uninstall devices and drivers.
- Identify hardware problems through status messages and error codes.

### How to Open Device Manager

**Method 1: Run Command**

1. Press `Windows + R`.
2. Type:

```text
devmgmt.msc
```

3. Press Enter.

**Method 2: Start Menu**

1. Open the Start Menu.
2. Search for `Device Manager`.
3. Open it.

### Common Device Categories

| Category | Purpose |
|---|---|
| Network adapters | Ethernet and Wi-Fi adapters |
| Display adapters | Graphics hardware |
| Disk drives | Storage devices |
| Keyboards | Keyboard devices |
| Mice and other pointing devices | Mouse and pointing devices |
| Sound, video and game controllers | Audio and multimedia hardware |
| Universal Serial Bus controllers | USB controllers |
| Processors | Detected logical processors |

**Note:** Device categories and displayed devices may vary depending on the computer's hardware and Windows configuration.

---

## 4. Important Device Manager Icons

Device Manager uses icons to indicate device status.

### 1. Normal Device Icon

A normal device icon generally indicates that Windows recognizes the device and does not currently report a problem.

### 2. Yellow Warning Triangle

A yellow warning symbol indicates that Windows has detected a problem with the device.

Possible causes:

- Missing or incorrect driver.
- Driver configuration problem.
- Hardware malfunction.
- Device resource conflict.

### 3. Down Arrow Icon

A down arrow indicates that the device is disabled.

The device is installed but cannot operate normally until it is enabled.

### 4. Unknown Device

An unknown device means Windows cannot properly identify or configure the hardware.

Possible causes:

- Missing driver.
- Incorrect driver.
- Hardware detection issue.
- Unsupported device.

### Checking Device Status

1. Open Device Manager.
2. Find the device.
3. Right-click it.
4. Select **Properties**.
5. Open the **General** tab.
6. Check the Device status message.

If Windows reports a problem, note the error code before attempting repairs.

**Important:** Device Manager icons provide useful clues, but the device status message and error code are more helpful for troubleshooting.

---

## 5. Network Driver — Special Focus

A **Network Driver** allows the operating system to communicate with a Network Interface Card (NIC).

Without a suitable working driver, a network adapter may not function correctly.

### Types of Network Drivers

**1. Ethernet Driver**

Supports wired network connections through an Ethernet port.

**2. Wireless Driver**

Supports Wi-Fi communication between a wireless adapter and a wireless access point.

### How a Network Driver Works

1. The operating system passes network data to the network driver.
2. The driver communicates with the network adapter.
3. The network adapter prepares and transmits data through the network medium.
4. Incoming network data is received by the adapter.
5. The driver makes the received data available to the operating system.

### Wired Network Communication Diagram

```text
       Operating System
              |
              v
        Network Driver
              |
              v
        Network Adapter
              |
              v
        Ethernet Cable
              |
              v
            Switch
              |
              v
            Router
              |
              v
            Network
```

For Wi-Fi, the wireless adapter communicates with a wireless access point through radio signals instead of an Ethernet cable.

### Common Network Driver Problems

- Missing network driver.
- Outdated driver.
- Corrupted driver.
- Incorrect driver version.
- Network adapter not detected.
- Network adapter showing a warning symbol.
- Wireless adapter not functioning correctly.

### Important Point

A network connection problem is not always caused by a driver.

Other possible causes include:

- Faulty Ethernet cable.
- Disabled network adapter.
- Incorrect IP configuration.
- Switch port issue.
- Router or access point problem.
- DHCP or DNS issue.
- Internet Service Provider (ISP) problem.

---

## 6. How to Update a Driver

Drivers should be updated carefully using trusted sources.

### Method 1: Using Device Manager

1. Open Device Manager.
2. Expand the required device category.
3. Right-click the device.
4. Select **Update driver**.
5. Select **Search automatically for drivers**.
6. Follow the instructions.

Windows will search for a suitable driver using the available driver sources.

### Method 2: Manufacturer Website

You can download official drivers from the hardware or computer manufacturer's website.

Examples:

- Intel
- Realtek
- Dell
- HP
- Lenovo
- ASUS

Before downloading, check:

- Exact computer or hardware model.
- Hardware revision, if applicable.
- Supported Windows version.
- Correct driver type and architecture.

### Important Driver Update Rules

- Download drivers from trusted sources.
- Prefer the computer manufacturer's support page for model-specific drivers.
- Avoid unknown driver download websites.
- Do not install drivers intended for a different hardware model.
- Create a restore point before major driver changes when possible.
- Keep a backup of important network settings.
- Follow the manufacturer's installation instructions.

**Important Note:** Windows may report that the best driver is already installed even when a newer compatible version is available from the manufacturer's website or Windows Update.

A newer driver is not automatically better. Install updates when they are needed, recommended, or resolve a known problem.

---

## 7. Disable and Enable a Network Adapter

Windows allows users to disable and enable network adapters through Device Manager.

### Disable a Network Adapter

1. Open Device Manager.
2. Expand **Network adapters**.
3. Right-click your Ethernet or Wi-Fi adapter.
4. Select **Disable device**.
5. Confirm if Windows asks.

### Enable a Network Adapter

1. Open Device Manager.
2. Expand **Network adapters**.
3. Find the disabled adapter.
4. Right-click it.
5. Select **Enable device**.

### Using PowerShell

First, check available adapters:

```powershell
Get-NetAdapter
```

Disable an adapter:

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Enable an adapter:

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

### Important Notes

- Replace `Ethernet` with your actual adapter name.
- Run PowerShell as Administrator when required.
- Disabling an adapter disconnects its network connection.
- If you are connected remotely through that adapter, you may lose access to the computer.
- Enabling an adapter does not automatically guarantee Internet connectivity.

---

## 8. Practical Lab — Inspect Your Network Driver

In this practical, we will inspect the network adapter and its driver information in Windows.

### Practical 01 — Open Device Manager

1. Press `Windows + R`.
2. Type:

```text
devmgmt.msc
```

3. Press Enter.
4. Expand **Network adapters**.
5. Identify your Ethernet and Wi-Fi adapters, if available.
6. Check whether any warning icons are displayed.

### Practical 02 — Check Network Adapter Information

Open PowerShell and run:

```powershell
Get-NetAdapter
```

This command displays information such as:

- Adapter name.
- Interface description.
- MAC address.
- Link speed.
- Connection status.

### Practical 03 — Check Network Driver Information

Run:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
Where-Object {$_.DeviceClass -eq "NET"} |
Select-Object DeviceName, DriverProviderName, DriverVersion, DriverDate
```

This command displays network driver information such as:

- Device name.
- Driver provider.
- Driver version.
- Driver date.

### Practical 04 — Check Network Adapter Configuration

Run:

```cmd
ipconfig /all
```

Check:

- Adapter description.
- Physical Address (MAC address).
- IPv4 address.
- Subnet mask.
- Default gateway.
- DHCP status.

### Practical Record

Record the information from your computer.

| Information | Your Result |
|---|---|
| Network Adapter Name | |
| Adapter Type | Ethernet / Wi-Fi |
| Driver Provider | |
| Driver Version | |
| Driver Date | |
| MAC Address | |
| IPv4 Address | |
| Default Gateway | |
| Device Status | Working / Problem |

**Learning Outcome:** You should be able to identify your network adapter, inspect its driver information, and check its basic IP configuration.

---

## 9. Troubleshooting Scenarios

Let's understand common real-world situations and how to investigate them.

### Scenario 1: Ethernet Adapter Is Missing

**Problem:** You open Device Manager, but your Ethernet adapter is not visible under Network adapters.

**Possible Causes:**

- Missing driver.
- Disabled or unavailable onboard adapter.
- Hardware detection problem.
- Faulty network adapter.
- BIOS/UEFI configuration issue.

**Troubleshooting Steps:**

1. Open Device Manager.
2. Select **View → Show hidden devices**.
3. Check the Network adapters category.
4. Check **Other devices** for unknown hardware.
5. Check whether Windows detects the device.
6. Download the correct driver from the computer manufacturer's official website if required.
7. Check BIOS/UEFI settings if the onboard network adapter may be disabled.
8. If the adapter is still not detected, investigate possible hardware problems.

### Scenario 2: Yellow Warning Symbol on Network Adapter

**Problem:** A yellow warning symbol appears beside the network adapter.

**Possible Causes:**

- Driver problem.
- Incorrect driver.
- Device configuration error.
- Hardware issue.

**Troubleshooting Steps:**

1. Right-click the adapter.
2. Select **Properties**.
3. Open the General tab.
4. Check Device status.
5. Note the error code.
6. Search for the cause of that specific error code.
7. Try updating or reinstalling the correct driver if appropriate.

### Scenario 3: Wi-Fi Adapter Is Disabled

**Problem:** Wi-Fi is not available on the computer.

**Troubleshooting Steps:**

1. Open Device Manager.
2. Expand Network adapters.
3. Find the wireless adapter.
4. Right-click it.
5. Select **Enable device**.
6. Check whether Wi-Fi becomes available again.
7. If Wi-Fi is still unavailable, investigate the wireless driver, hardware switch, or Windows wireless settings.

### Scenario 4: Ethernet Adapter Works but Internet Is Not Available

**Problem:** The network adapter appears normal, but the computer cannot access the Internet.

**Possible Causes:**

- Incorrect IP configuration.
- DHCP problem.
- Faulty Ethernet cable.
- Switch or router issue.
- DNS problem.
- ISP problem.

**Troubleshooting Commands:**

Check the network configuration:

```cmd
ipconfig /all
```

Check the local TCP/IP stack:

```cmd
ping 127.0.0.1
```

Check connectivity to the default gateway:

```cmd
ping 192.168.1.1
```

Replace `192.168.1.1` with your actual default gateway address.

**Important:** A working network driver does not guarantee Internet connectivity. Troubleshoot the complete network path, including the adapter, cable or wireless link, switch or access point, IP configuration, gateway, DNS, and Internet connection.

---

## 10. Quick Revision

- A device driver allows the operating system to communicate with hardware.
- Different hardware devices require different drivers.
- Device Manager is used to manage hardware and drivers in Windows.
- A yellow warning symbol indicates that Windows has detected a device problem.
- A down arrow indicates a disabled device.
- A network driver allows the operating system to communicate with a NIC.
- Ethernet and Wi-Fi adapters use different network communication methods.
- Drivers should be downloaded from trusted manufacturer sources.
- PowerShell can display and manage network adapters.
- `devmgmt.msc` opens Device Manager.
- `Get-NetAdapter` displays network adapter information.
- `ipconfig /all` displays detailed IP configuration.
- A working network driver does not guarantee Internet connectivity.

---

**Previous Lesson:** [Lesson 08 — Power Supply and Basic Hardware Checks](08-Power-Supply-and-Basic-Hardware-Checks.md)

Basic Topics Covered In **Section:** Computer Hardware Fundamentals
