
# 01 - ipconfig, ifconfig, and ip Commands
**Section:** Basic Networking Tools
## 1. Introduction

Network configuration commands are essential tools used by network administrators and engineers to inspect and manage network interfaces, verify IP addressing, and troubleshoot configuration problems.

Different operating systems provide different command-line utilities for network configuration.

The three commonly used commands are:

- **Windows:** `ipconfig`
- **Traditional Linux and Unix:** `ifconfig`
- **Modern Linux:** `ip`

These utilities help administrators inspect information such as:

- IPv4 and IPv6 addresses.
- Subnet masks and prefix lengths.
- MAC addresses.
- Network interface status.
- Default gateway and DNS configuration.
- DHCP-related information.

Understanding these commands is an important practical skill for network troubleshooting.

## 2. Understanding Network Interfaces

A network interface is a hardware or software component that enables a device to communicate with a network.

Common examples include:

| Interface | Description |
|---|---|
| Ethernet | Provides a wired network connection. |
| Wi-Fi | Provides a wireless network connection. |
| Loopback | Allows a device to communicate with itself. |
| Virtual Adapter | Supports virtual machines, VPNs, and virtual networks. |

A computer may have multiple network interfaces. Each interface can have its own IP configuration and operational state.

### 2.1 Interface Names

Interface names vary between operating systems.

Examples include:

| Operating System | Example Interface Names |
|---|---|
| Windows | Ethernet, Wi-Fi |
| Linux | `eth0`, `ens33`, `enp0s3` |
| Linux Loopback | `lo` |

Do not assume that every Linux system uses `eth0`. Modern Linux distributions commonly use predictable interface names such as `ens33` or `enp0s3`.

## 3. Windows: ipconfig Command

The `ipconfig` command displays and manages TCP/IP configuration information on Windows operating systems.

It is commonly used to inspect IP addressing, DHCP configuration, DNS information, and default gateway settings.

### 3.1 Display Basic IP Configuration

**Command:**

```cmd
ipconfig
```

Displays basic IP configuration for network adapters.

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
| Default Gateway | Provides the next-hop path to destinations outside the local network. |

### 3.2 Display Detailed Network Configuration

**Command:**

```cmd
ipconfig /all
```

Displays detailed TCP/IP configuration for all network adapters.

Important fields include:

- Host Name
- Physical Address (MAC Address)
- DHCP Enabled
- IPv4 Address
- IPv6 Address
- Subnet Mask
- Default Gateway
- DNS Servers
- DHCP Server
- Lease Obtained
- Lease Expires

**Practical Use:**

A network administrator can use `ipconfig /all` to investigate:

- Whether DHCP is enabled.
- Which DHCP server provided the configuration.
- Whether the correct IP address and gateway are assigned.
- Which DNS servers are configured.
- Which MAC address belongs to an adapter.

### 3.3 Release the Current DHCP Configuration

**Command:**

```cmd
ipconfig /release
```

Releases the current DHCP-assigned IPv4 configuration for applicable network adapters.

It is useful when a device needs to release its existing DHCP lease before requesting another configuration.

### 3.4 Request a New DHCP Configuration

**Command:**

```cmd
ipconfig /renew
```

Requests a new IPv4 configuration from a DHCP server for applicable adapters.

A common DHCP troubleshooting sequence is:

```cmd
ipconfig /release
ipconfig /renew
```

**Important:**

- These commands are intended for DHCP-configured interfaces.
- Releasing an address can temporarily interrupt network connectivity.
- A successful renewal depends on DHCP availability and network connectivity.
- These commands do not manually configure a static IP address.

### 3.5 Clear the DNS Resolver Cache

**Command:**

```cmd
ipconfig /flushdns
```

Clears the local Windows DNS resolver cache.

This can help when outdated or incorrect cached DNS information causes name-resolution problems.

Detailed DNS lookup and troubleshooting commands are covered in the dedicated NSLookup and Dig lesson.

### 3.6 Display the DNS Resolver Cache

**Command:**

```cmd
ipconfig /displaydns
```

Displays DNS records currently stored in the local DNS resolver cache.

It can help an administrator inspect locally cached DNS information.

### 3.7 Register DNS Records

**Command:**

```cmd
ipconfig /registerdns
```

Initiates dynamic registration of DNS names and IP addresses configured for the computer.

This command can be useful when investigating dynamic DNS registration problems in supported Windows network environments.

## 4. Linux: ifconfig Command

`ifconfig` stands for **Interface Configuration**.

It is a traditional Linux and Unix command-line utility used to display and configure network interfaces.

On many modern Linux distributions, `ifconfig` is not installed by default because it belongs to the older `net-tools` package.

The modern `ip` command from the `iproute2` utility suite is generally preferred.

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
| `eth0` | Network interface name. |
| `UP` | Interface is administratively enabled. |
| `RUNNING` | Indicates that the interface is operational according to the utility's reported interface flags. |
| `inet` | IPv4 address. |
| `netmask` | IPv4 subnet mask. |
| `ether` | MAC address. |

### 4.2 Display All Network Interfaces

**Command:**

```bash
ifconfig -a
```

Displays all available network interfaces, including interfaces that are currently inactive.

This is useful when an interface does not appear in the normal `ifconfig` output.

### 4.3 Enable a Network Interface

**Command:**

```bash
sudo ifconfig eth0 up
```

Administratively enables the specified network interface.

Replace `eth0` with the actual interface name on the system.

### 4.4 Disable a Network Interface

**Command:**

```bash
sudo ifconfig eth0 down
```

Administratively disables the specified network interface.

**Important:** Disabling an interface interrupts communication through that interface.

### 4.5 Assign an IPv4 Address

**Command:**

```bash
sudo ifconfig eth0 192.168.1.20 netmask 255.255.255.0
```

Assigns the IPv4 address `192.168.1.20` and subnet mask `255.255.255.0` to the specified interface.

**Note:**

- The interface name and address must match the intended network configuration.
- Changes made using `ifconfig` are generally runtime configuration changes.
- A network management service or system restart may replace these settings with its persistent configuration.
- This command does not automatically configure every other network setting, such as the default gateway or DNS servers.

## 5. Linux: Modern ip Command

The `ip` command is part of the **iproute2** utility suite.

It is the modern and recommended command-line utility for inspecting and managing Linux network interfaces, IP addresses, and routing information.

### 5.1 Display Network Interfaces

**Command:**

```bash
ip link show
```

Displays network interfaces and their link-layer information.

Example:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

Important indicators:

| Indicator | Meaning |
|---|---|
| `UP` | Interface is administratively enabled. |
| `LOWER_UP` | Lower-layer connectivity is reported as available. |
| `BROADCAST` | Interface supports broadcast communication. |
| `MULTICAST` | Interface supports multicast communication. |

An interface can be administratively enabled while its lower-layer connectivity is unavailable. Therefore, check both the administrative and operational indicators when troubleshooting.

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

This command helps verify:

- Assigned IPv4 addresses.
- Assigned IPv6 addresses.
- Prefix lengths.
- Interface associations.
- Address scope and state information.

### 5.3 Display a Specific Interface

**Command:**

```bash
ip addr show dev eth0
```

Displays IP address information for the specified interface.

Replace `eth0` with the actual interface name.

### 5.4 Enable a Network Interface

**Command:**

```bash
sudo ip link set eth0 up
```

Administratively enables the specified network interface.

### 5.5 Disable a Network Interface

**Command:**

```bash
sudo ip link set eth0 down
```

Administratively disables the specified network interface.

**Important:** Disabling an interface interrupts network communication through it. Avoid doing this on a remote system if it may disconnect your management session.

### 5.6 Assign an IPv4 Address

**Command:**

```bash
sudo ip addr add 192.168.1.20/24 dev eth0
```

Assigns the IPv4 address `192.168.1.20` with a `/24` prefix to the specified interface.

The `/24` prefix represents the subnet mask `255.255.255.0`.

**Important:** The `ip addr add` command adds an address. It does not necessarily replace existing addresses on the interface.

### 5.7 Remove an IPv4 Address

**Command:**

```bash
sudo ip addr del 192.168.1.20/24 dev eth0
```

Removes the specified IPv4 address from the interface.

The address and prefix must match the configuration being removed.

### 5.8 Display the Routing Table

**Command:**

```bash
ip route
```

Displays the Linux IPv4 routing table.

**Example Output:**

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link
```

The default route identifies the next-hop gateway used when a destination does not match a more specific routing-table entry.

Detailed routing-table inspection and route management are covered in the dedicated Route Command and Routing Table Management lesson.

## 6. Comparison of ipconfig, ifconfig, and ip

The following table compares common network configuration operations across Windows and Linux.

| Feature | Windows | Traditional Linux | Modern Linux |
|---|---|---|---|
| Main utility | `ipconfig` | `ifconfig` | `ip` |
| Display IP configuration | `ipconfig` | `ifconfig` | `ip addr show` |
| Display detailed configuration | `ipconfig /all` | `ifconfig -a` | `ip addr show` and `ip link show` |
| Display interface status | `ipconfig /all` | `ifconfig` | `ip link show` |
| Enable interface | PowerShell `Enable-NetAdapter` | `ifconfig eth0 up` | `ip link set eth0 up` |
| Disable interface | PowerShell `Disable-NetAdapter` | `ifconfig eth0 down` | `ip link set eth0 down` |
| Display routing table | `route print` | `route -n` | `ip route` |

**Important:**

- `ipconfig`, `ifconfig`, and `ip` do not provide identical functionality.
- Windows uses additional tools, such as PowerShell networking cmdlets, for some interface-management operations.
- Linux `ifconfig` and `ip` have different syntax and capabilities.
- The table shows common operations, not exact one-to-one command equivalents.

## 7. Practical Network Troubleshooting

Network configuration commands help identify incorrect or missing interface settings.

The following scenarios demonstrate how these commands can be used during initial troubleshooting.

### Scenario 1: Incorrect or Missing IP Configuration

A computer is connected to a network but cannot communicate as expected.

**Step 1: Inspect the current configuration.**

Windows:

```cmd
ipconfig /all
```

Linux:

```bash
ip addr show
```

**Step 2: Verify the following information.**

- Is an appropriate IP address assigned?
- Is the subnet mask or prefix correct?
- Is the default gateway configured where required?
- Are the expected DNS servers configured?
- Is the correct network interface enabled?

**Step 3: Check DHCP configuration if the interface uses DHCP.**

On Windows:

```cmd
ipconfig /release
ipconfig /renew
```

Do not release an address on a production system without considering the impact on its connectivity.

### Scenario 2: APIPA Address

Example:

```text
IPv4 Address: 169.254.25.10
```

An IPv4 address in the `169.254.0.0/16` range is an **Automatic Private IP Addressing (APIPA)** address.

In a typical Windows DHCP environment, this indicates that the device could not obtain an IPv4 configuration from a DHCP server and assigned itself a link-local address.

**Possible causes:**

- DHCP server is unavailable.
- Ethernet cable is disconnected.
- Switch port is incorrectly configured.
- Wireless connection has failed.
- DHCP traffic is blocked or disrupted.

**Initial troubleshooting checks:**

1. Verify physical or wireless connectivity.
2. Inspect the network adapter configuration.
3. Check the switch port and VLAN configuration where applicable.
4. Verify DHCP server availability.
5. Investigate DHCP communication before attempting another lease renewal.

### Scenario 3: Linux Network Interface Is Down

A Linux device cannot communicate through its expected network interface.

**Step 1: Check interface status.**

```bash
ip link show
```

**Step 2: Enable the interface if appropriate.**

```bash
sudo ip link set eth0 up
```

**Step 3: Verify IP configuration.**

```bash
ip addr show dev eth0
```

**Step 4: Review the result.**

Confirm that:

- The correct interface is being inspected.
- The interface is administratively enabled.
- Lower-layer connectivity is available where expected.
- The required IP address and prefix are assigned.

Enabling an interface does not automatically guarantee that it receives an IP address or obtains network connectivity.

## 8. Practical Lab: Inspect Windows Network Configuration

### Lab Objective

Learn how to inspect and document the network configuration of a Windows computer using `ipconfig`.

### Requirements

- Windows computer.
- Command Prompt.
- PowerShell (optional).

### Exercise 1: Display Basic Configuration

Open Command Prompt and execute:

```cmd
ipconfig
```

Identify the following:

- IPv4 address.
- Subnet mask.
- Default gateway.

### Exercise 2: Display Detailed Configuration

Execute:

```cmd
ipconfig /all
```

Identify and record the following information:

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
| DHCP Server | |

### Exercise 3: Display DNS Cache

Execute:

```cmd
ipconfig /displaydns
```

Observe the DNS records stored in the local resolver cache.

### Exercise 4: Clear DNS Cache

Execute:

```cmd
ipconfig /flushdns
```

Observe the command's confirmation message.

### Exercise 5: Verify Configuration Again

Execute:

```cmd
ipconfig /all
```

Review the network configuration and record your observations.

**Lab Documentation:**

Record the commands used, relevant output, and observations.

Do not publish private network information, such as personal MAC addresses, public IP addresses, or sensitive host details, unnecessarily.

## 9. Important Points to Remember

- `ipconfig` is primarily used to inspect and manage TCP/IP configuration on Windows.
- `ipconfig /all` displays detailed network adapter configuration.
- `ipconfig /release` releases an applicable DHCP-assigned IPv4 configuration.
- `ipconfig /renew` requests a new DHCP configuration.
- `ipconfig /flushdns` clears the local DNS resolver cache.
- `ifconfig` is a traditional Linux and Unix network configuration utility.
- `ip` is the modern Linux networking utility provided by `iproute2`.
- `ip link show` displays Linux network interface information.
- `ip addr show` displays IP addresses assigned to Linux interfaces.
- `ip route` displays the Linux routing table.
- Linux interface names vary between distributions and systems.
- An APIPA address commonly indicates a DHCP configuration problem in a typical Windows environment.
- Enabling an interface does not automatically guarantee IP connectivity.

## 10. Knowledge Check

1. Which command displays detailed network configuration on Windows?
2. What is the purpose of `ipconfig /renew`?
3. What does `ipconfig /flushdns` do?
4. Which Linux utility is the modern alternative to many `ifconfig` operations?
5. Which command displays IP addresses assigned to Linux interfaces?
6. What is the difference between `ip link show` and `ip addr show`?
7. What does an APIPA address commonly indicate in a typical Windows DHCP environment?
8. Which Linux command displays the routing table?
9. What does the `UP` indicator represent in Linux interface output?
10. Why might a network administrator use `ipconfig /all` during troubleshooting?

## 11. Summary

Network configuration commands are fundamental tools for network administration and troubleshooting.

Windows provides `ipconfig` to inspect and manage TCP/IP configuration, while Linux systems commonly use the traditional `ifconfig` utility or the modern `ip` command.

These commands help network engineers inspect interface status, verify IP addressing, review DHCP and DNS configuration, and identify common network configuration problems.

A strong understanding of these utilities provides an important foundation for practical network administration and CCNA studies.

---

**Previous Topic:** None — First lesson in Basic Networking Tools.

**Next Topic:** [02 - Ping Connectivity Testing](02-Ping-Connectivity-Testing.md)
