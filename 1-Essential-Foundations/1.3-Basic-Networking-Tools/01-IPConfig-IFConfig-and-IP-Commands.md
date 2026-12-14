# 01 - ipconfig, ifconfig, and ip Commands

## 1. Introduction

Network configuration commands are essential tools used by network administrators and engineers to inspect, configure, and troubleshoot network interfaces.

Different operating systems provide different command-line utilities for managing network configuration.

The three commonly used commands are:

- `ipconfig` — Windows
- `ifconfig` — Traditional Linux and Unix systems
- `ip` — Modern Linux systems

These commands provide information about network interfaces, IP addresses, subnet masks, MAC addresses, and interface status.

## 2. Understanding Network Interfaces

A network interface is a hardware or software component that enables a device to communicate with a network.

Common examples include:

| Interface | Description |
|---|---|
| Ethernet | Provides a wired network connection. |
| Wi-Fi | Provides a wireless network connection. |
| Loopback | Enables communication within the local device. |
| Virtual Adapter | Supports virtual machines, VPNs, and virtual networks. |

A computer may have multiple network interfaces, each with its own configuration.

## 3. Windows: ipconfig Command

The `ipconfig` command displays and manages TCP/IP network configuration on Windows operating systems.

### 3.1 Display Basic IP Configuration

**Command:**

```cmd
ipconfig
```

This command displays basic network configuration information, including:

- IPv4 Address
- IPv6 Address
- Subnet Mask
- Default Gateway

**Example Output:**

```text
Ethernet adapter Ethernet:

   IPv4 Address. . . . . . . . . . : 192.168.1.10
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.168.1.1
```

**Explanation:**

| Field | Description |
|---|---|
| IPv4 Address | Identifies the device on an IPv4 network. |
| Subnet Mask | Identifies the network and host portions of an IPv4 address. |
| Default Gateway | Provides a path to destinations outside the local network. |

### 3.2 Display Detailed Network Configuration

**Command:**

```cmd
ipconfig /all
```

Displays detailed information about all network adapters.

Important fields include:

- Host Name
- Physical Address (MAC Address)
- DHCP Enabled
- IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Servers
- DHCP Server
- Lease Obtained
- Lease Expires

This command is particularly useful when troubleshooting DHCP, DNS, and IP addressing problems.

### 3.3 Release the Current DHCP Configuration

**Command:**

```cmd
ipconfig /release
```

Releases the current DHCP-assigned IPv4 configuration for applicable network adapters.

This command is useful when a device needs to release its existing DHCP lease.

### 3.4 Request a New DHCP Configuration

**Command:**

```cmd
ipconfig /renew
```

Requests a new IPv4 configuration from the DHCP server.

A common troubleshooting sequence is:

```cmd
ipconfig /release
ipconfig /renew
```

**Important:** These commands may temporarily interrupt network connectivity. They are intended for DHCP-configured interfaces.

### 3.5 Clear the DNS Resolver Cache

**Command:**

```cmd
ipconfig /flushdns
```

Clears the local DNS resolver cache.

This can help resolve problems caused by outdated or incorrect cached DNS records.

### 3.6 Display the DNS Resolver Cache

**Command:**

```cmd
ipconfig /displaydns
```

Displays DNS records currently stored in the local DNS resolver cache.

### 3.7 Register DNS Records

**Command:**

```cmd
ipconfig /registerdns
```

Initiates dynamic registration of DNS names and IP addresses for the computer.

## 4. Linux: ifconfig Command

`ifconfig` stands for Interface Configuration.

It is a traditional Linux and Unix command used to display and configure network interfaces.

On many modern Linux distributions, `ifconfig` is not installed by default because it belongs to the older `net-tools` package.

### 4.1 Display Network Interfaces

**Command:**

```bash
ifconfig
```

Displays network interface configuration.

**Example Output:**

```text
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>
      inet 192.168.1.20
      netmask 255.255.255.0
      ether 00:1A:2B:3C:4D:5E
```

**Explanation:**

| Field | Description |
|---|---|
| eth0 | Network interface name. |
| UP | Interface is administratively enabled. |
| RUNNING | Driver reports an operational interface. |
| inet | IPv4 address. |
| netmask | IPv4 subnet mask. |
| ether | MAC address. |

### 4.2 Display All Network Interfaces

**Command:**

```bash
ifconfig -a
```

Displays all network interfaces, including interfaces that are currently inactive.

### 4.3 Enable a Network Interface

**Command:**

```bash
sudo ifconfig eth0 up
```

Enables the specified network interface.

### 4.4 Disable a Network Interface

**Command:**

```bash
sudo ifconfig eth0 down
```

Disables the specified network interface.

### 4.5 Assign an IPv4 Address

**Command:**

```bash
sudo ifconfig eth0 192.168.1.20 netmask 255.255.255.0
```

Assigns an IPv4 address and subnet mask to the specified interface.

**Note:** Configuration changes made through `ifconfig` are generally temporary and may be overwritten by the system's network management service.

## 5. Linux: Modern ip Command

The `ip` command is part of the `iproute2` utility suite.

It is the modern and recommended command-line utility for inspecting and managing Linux network interfaces, IP addresses, and routing information.

### 5.1 Display Network Interfaces

**Command:**

```bash
ip link show
```

Displays network interfaces and their link-layer status.

### 5.2 Display IP Addresses

**Command:**

```bash
ip addr show
```

Displays IPv4 and IPv6 addresses assigned to network interfaces.

**Short Form:**

```bash
ip a
```

### 5.3 Display a Specific Interface

**Command:**

```bash
ip addr show dev eth0
```

Displays IP address information for the specified interface.

### 5.4 Enable a Network Interface

**Command:**

```bash
sudo ip link set eth0 up
```

Administratively enables the specified interface.

### 5.5 Disable a Network Interface

**Command:**

```bash
sudo ip link set eth0 down
```

Administratively disables the specified interface.

### 5.6 Assign an IPv4 Address

**Command:**

```bash
sudo ip addr add 192.168.1.20/24 dev eth0
```

Assigns the IPv4 address `192.168.1.20` with a `/24` prefix to the specified interface.

### 5.7 Remove an IPv4 Address

**Command:**

```bash
sudo ip addr del 192.168.1.20/24 dev eth0
```

Removes the specified IPv4 address from the interface.

### 5.8 Display the Routing Table

**Command:**

```bash
ip route
```

Displays the Linux routing table.

**Example Output:**

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link
```

The default route identifies the next-hop gateway used when a destination does not match a more specific routing-table entry.

## 6. Comparison of ipconfig, ifconfig, and ip

| Feature | Windows | Traditional Linux | Modern Linux |
|---|---|---|---|
| Main command | `ipconfig` | `ifconfig` | `ip` |
| Display IP configuration | `ipconfig` | `ifconfig` | `ip addr` |
| Display all interfaces | `ipconfig /all` | `ifconfig -a` | `ip link show` |
| Display interface status | `ipconfig /all` | `ifconfig` | `ip link show` |
| Enable interface | GUI or PowerShell | `ifconfig eth0 up` | `ip link set eth0 up` |
| Disable interface | GUI or PowerShell | `ifconfig eth0 down` | `ip link set eth0 down` |
| Display routing table | `route print` | `route -n` | `ip route` |

**Important:** These commands have different capabilities and syntax. The comparison shows common operations rather than exact one-to-one equivalents.

## 7. Practical Network Troubleshooting

### Scenario 1: No Internet Connectivity

A computer is connected to a network but cannot access the internet.

**Step 1: Check IP configuration**

Windows:

```cmd
ipconfig /all
```

Linux:

```bash
ip addr show
```

**Step 2: Verify the following information:**

- Is a valid IP address assigned?
- Is the subnet mask correct?
- Is the default gateway configured?
- Are DNS servers configured?
- Is the network interface operational?

**Step 3: Check DHCP configuration**

On Windows, if the interface uses DHCP:

```cmd
ipconfig /release
ipconfig /renew
```

### Scenario 2: APIPA Address

Example:

```text
IPv4 Address: 169.254.25.10
```

An IPv4 address in the `169.254.0.0/16` range is an Automatic Private IP Addressing (APIPA) address.

In a typical Windows DHCP environment, this indicates that the device could not obtain an IPv4 configuration from a DHCP server.

**Possible causes:**

- DHCP server is unavailable.
- Ethernet cable is disconnected.
- Switch port is incorrectly configured.
- Wireless connection has failed.
- DHCP traffic is blocked or disrupted.

**Troubleshooting checks:**

1. Verify physical or wireless connectivity.
2. Check the switch port and VLAN configuration.
3. Verify DHCP server availability.
4. Renew the DHCP lease.

### Scenario 3: Linux Network Interface Is Down

**Step 1: Check interface status**

```bash
ip link show
```

**Step 2: Enable the interface if appropriate**

```bash
sudo ip link set eth0 up
```

**Step 3: Verify IP configuration**

```bash
ip addr show eth0
```

**Step 4: Inspect the routing table**

```bash
ip route
```

## 8. Practical Lab: Inspect Windows Network Configuration

### Lab Objective

Learn how to inspect and document the network configuration of a Windows computer.

### Requirements

- Windows computer
- Command Prompt
- PowerShell

### Exercise 1: Display Basic Configuration

```cmd
ipconfig
```

Identify the IPv4 address, subnet mask, and default gateway.

### Exercise 2: Display Detailed Configuration

```cmd
ipconfig /all
```

Identify the following information:

| Information | Your Result |
|---|---|
| Host Name | |
| Network Adapter | |
| IPv4 Address | |
| Subnet Mask | |
| Default Gateway | |
| MAC Address | |
| DNS Server | |
| DHCP Enabled | |

### Exercise 3: Display DNS Cache

```cmd
ipconfig /displaydns
```

Observe the DNS records stored in the local resolver cache.

### Exercise 4: Clear DNS Cache

```cmd
ipconfig /flushdns
```

Observe the command's confirmation message.

### Exercise 5: Verify Configuration Again

```cmd
ipconfig /all
```

Review the network configuration and record your observations.

**Lab Documentation:** Record command outputs and observations. Do not publish private network information, such as personal MAC addresses, unnecessarily.

## 9. Important Points to Remember

- `ipconfig` is primarily used to inspect and manage TCP/IP configuration on Windows.
- `ifconfig` is a traditional Linux and Unix network configuration utility.
- `ip` is the modern Linux networking utility.
- `ipconfig /all` displays detailed Windows network configuration.
- `ipconfig /renew` requests a new DHCP configuration.
- `ipconfig /flushdns` clears the local DNS resolver cache.
- `ip addr` displays Linux IP address information.
- `ip link` displays Linux network interface information.
- `ip route` displays the Linux routing table.
- APIPA addresses commonly indicate DHCP configuration problems in Windows environments.

## 10. Knowledge Check

1. Which command displays detailed network configuration on Windows?
2. What is the purpose of `ipconfig /renew`?
3. What does `ipconfig /flushdns` do?
4. Which Linux utility is the modern alternative to many `ifconfig` operations?
5. Which command displays IP addresses assigned to Linux interfaces?
6. What is the difference between `ip link show` and `ip addr show`?
7. What does an APIPA address indicate in a typical Windows DHCP environment?
8. Which Linux command displays the routing table?
9. What information does a MAC address identify?
10. Why might a network administrator use `ipconfig /all` during troubleshooting?

## 11. Summary

Network configuration commands are fundamental tools for network administration and troubleshooting.

They allow network engineers to inspect interface status, verify IP addressing, identify gateway and DNS configuration, and diagnose common connectivity problems.

A strong understanding of these commands provides an important foundation for CCNA studies and practical network engineering.

---

**Previous Topic:** None — First lesson in Basic Networking Tools.

**Next Topic:** [02 - Ping Connectivity Testing](02-Ping-Connectivity-Testing.md)
