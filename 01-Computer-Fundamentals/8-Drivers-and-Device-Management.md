
# Lesson 09 — Drivers and Device Management

## 1. What is a Device Driver?

A **Device Driver** is software that allows the operating system to communicate with and control a hardware device.

The operating system uses drivers to send instructions to hardware and receive information from it.

### Why Are Drivers Important?

- They allow hardware devices to work correctly.
- They help the operating system communicate with hardware.
- They provide support for device features.
- They help maintain hardware compatibility and performance.

### How a Device Driver Works

1. The operating system receives a request.
2. The operating system communicates with the appropriate driver.
3. The driver translates the request into instructions understood by the hardware.
4. The hardware performs the requested operation.
5. The driver returns information to the operating system.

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

### Example

When you connect a USB keyboard:

1. Windows detects the keyboard.
2. Windows loads a suitable driver.
3. The driver allows Windows to communicate with the keyboard.
4. You can start typing.

---

## 2. Types of Device Drivers

Different hardware devices require different drivers.

### 1. Network Driver

Allows the operating system to communicate with wired and wireless network adapters.

Examples:
- Ethernet driver
- Wi-Fi driver

### 2. Display Driver

Allows the operating system to communicate with graphics hardware.

Examples:
- Intel Graphics driver
- NVIDIA Graphics driver
- AMD Graphics driver

### 3. Audio Driver

Controls sound-related hardware.

Examples:
- Realtek Audio driver
- High Definition Audio driver

### 4. Printer Driver

Allows the operating system to communicate with printers.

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

Supports communication with USB controllers and connected devices.

### Driver Types Summary

| Driver Type | Purpose |
|---|---|
| Network | Network communication |
| Display | Graphics and screen output |
| Audio | Sound input and output |
| Printer | Printing operations |
| Storage | Storage communication |
| USB | USB device communication |

---

## 3. What is Device Manager?

**Device Manager** is a Windows management tool used to view and manage hardware devices and their drivers.

It helps administrators identify hardware problems, check driver information, and manage connected devices.

### Main Functions

- View installed hardware devices.
- Check driver status.
- Update drivers.
- Disable and enable devices.
- Uninstall devices and drivers.
- Identify hardware problems.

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
2. Search for Device Manager.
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
| Universal Serial Bus controllers | USB controllers and devices |
| Processors | Detected CPU logical processors |

---

## 4. Important Device Manager Icons

Device Manager uses icons to show device status.

### 1. Normal Device Icon

A normal device icon generally indicates that Windows recognizes the device and does not currently report a problem.

### 2. Yellow Warning Triangle

A yellow warning symbol indicates that Windows has detected a problem with the device.

Possible causes:
- Driver problem.
- Device configuration problem.
- Hardware issue.
- Resource conflict.

### 3. Down Arrow Icon

A down arrow indicates that the device is disabled.

The device is installed but cannot operate normally until enabled.

### 4. Unknown Device

An unknown device means Windows cannot properly identify or configure the hardware.

Possible causes:
- Missing driver.
- Incorrect driver.
- Hardware detection issue.

### Important Note

Device Manager icons help identify problems, but you should always open the device properties and check its status message and error code.

---

## 5. Network Driver — Special Focus

A **Network Driver** allows Windows to communicate with a Network Interface Card (NIC).

Without a suitable working driver, a network adapter may not function correctly.

### Types of Network Drivers

**1. Ethernet Driver**

Supports wired network connections through an Ethernet port.

**2. Wireless Driver**

Supports Wi-Fi communication.

### How a Network Driver Works

1. Windows sends network data to the network driver.
2. The driver communicates with the network adapter.
3. The network adapter transmits data through the network.
4. Incoming network data is received by the adapter.
5. The driver passes the received data to Windows.

### Network Communication Diagram

```text
        Windows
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

For Wi-Fi, the adapter communicates wirelessly with a wireless access point instead of using an Ethernet cable.

### Common Network Driver Problems

- Missing network driver.
- Outdated driver.
- Corrupted driver.
- Incorrect driver version.
- Adapter not detected.
- Network adapter showing a warning symbol.

### Important Point

A network connection problem is not always caused by a driver. It can also be caused by a faulty cable, disabled adapter, incorrect IP configuration, switch port issue, or router problem.

---

## 6. How to Update a Driver

Drivers should be updated carefully using trusted sources.

### Method 1: Device Manager

1. Open Device Manager.
2. Expand the required device category.
3. Right-click the device.
4. Select **Update driver**.
5. Select **Search automatically for drivers**.
6. Follow the instructions.

### Method 2: Manufacturer Website

You can download official drivers from the hardware manufacturer's website.

Examples:

- Intel
- Realtek
- Dell
- HP
- Lenovo
- ASUS

### Important Driver Update Rules

- Download drivers from trusted sources.
- Check your exact hardware model.
- Select the correct Windows version.
- Avoid unknown driver download websites.
- Create a restore point before major driver changes when possible.
- Keep a backup of important network settings.

**Note:** Windows may report that the best driver is already installed even when a newer version is available from the hardware manufacturer.

---

## 7. Disable and Enable a Network Adapter

Windows allows users to disable and enable network adapters through Device Manager.

### Disable a Network Adapter

1. Open Device Manager.
2. Expand Network adapters.
3. Right-click your Ethernet or Wi-Fi adapter.
4. Select **Disable device**.
5. Confirm if Windows asks.

### Enable a Network Adapter

1. Open Device Manager.
2. Expand Network adapters.
3. Right-click the disabled adapter.
4. Select **Enable device**.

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

**Important:**

- Replace `Ethernet` with your actual adapter name.
- Run PowerShell as Administrator if required.
- Disabling an adapter disconnects its network connection.
- If you are connected remotely through that adapter, you may lose access to the computer.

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

This command displays network adapter information.

### Practical 03 — Check Driver Information

Run:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
Where-Object {$_.DeviceClass -eq "NET"} |
Select-Object DeviceName, DriverProviderName, DriverVersion, DriverDate
```

This command displays network driver information such as:

- Device name
- Driver provider
- Driver version
- Driver date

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

---

## 9. Troubleshooting Scenario

Let's understand some common real-world situations.

### Scenario 1: Ethernet Adapter Is Missing

**Problem:** You open Device Manager, but your Ethernet adapter is not visible under Network adapters.

**Possible Causes:**

- Missing driver.
- Disabled device.
- Hardware detection problem.
- Faulty network adapter.

**Troubleshooting Steps:**

1. Open Device Manager.
2. Select View → Show hidden devices.
3. Check Network adapters.
4. Check Other devices for unknown hardware.
5. Look for the correct driver on the computer manufacturer's website.
6. Check BIOS/UEFI settings if the onboard network adapter is disabled.

### Scenario 2: Yellow Warning Symbol on Network Adapter

**Problem:** A yellow warning symbol appears beside the network adapter.

**Possible Causes:**

- Driver problem.
- Incorrect driver.
- Device configuration error.

**Troubleshooting Steps:**

1. Right-click the adapter.
2. Select Properties.
3. Check Device status.
4. Note the error code.
5. Try updating or reinstalling the correct driver.

### Scenario 3: Wi-Fi Adapter Is Disabled

**Problem:** Wi-Fi is not available on the computer.

**Troubleshooting Steps:**

1. Open Device Manager.
2. Expand Network adapters.
3. Find the wireless adapter.
4. Right-click it.
5. Select Enable device.
6. Check whether Wi-Fi is available again.

### Scenario 4: Ethernet Adapter Works but Internet Is Not Available

**Problem:** The network adapter appears normal, but the computer cannot access the internet.

**Possible Causes:**

- Incorrect IP configuration.
- DHCP problem.
- Faulty Ethernet cable.
- Switch or router issue.
- ISP problem.

**Troubleshooting Commands:**

```cmd
ipconfig /all
```

Check the IP address, subnet mask, DHCP status, and default gateway.

```cmd
ping 127.0.0.1
```

Tests the local TCP/IP stack.

```cmd
ping 192.168.1.1
```

Tests connectivity to the gateway, if that is your actual gateway address.

**Important:** A working network driver does not guarantee internet connectivity. Troubleshoot the complete network path.

---

## 10. Quick Revision

- A device driver allows the operating system to communicate with hardware.
- Different hardware devices require different drivers.
- Device Manager is used to manage hardware and drivers in Windows.
- A yellow warning symbol indicates a device problem.
- A down arrow indicates a disabled device.
- A network driver allows Windows to communicate with a NIC.
- Drivers should be downloaded from trusted manufacturer sources.
- PowerShell can display and manage network adapters.
- `devmgmt.msc` opens Device Manager.
- `Get-NetAdapter` displays network adapter information.
- `ipconfig /all` displays detailed IP configuration.

---

**Previous Lesson:** [Lesson 07 — BIOS, UEFI and POST](7-BIOS-UEFI-and-POST.md)

**Next Lesson:** Lesson 09 — To Be Announced

