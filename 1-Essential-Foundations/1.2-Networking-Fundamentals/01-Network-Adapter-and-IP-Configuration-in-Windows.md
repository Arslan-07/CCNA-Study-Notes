# Lesson 01 — Network Adapter and IP Configuration in Windows

**Section:** Networking-Fundamentals

---

## 1. Network Adapter, NIC and MAC Address — Quick Revision

### 1.1 What Is a Network Adapter?

A **network adapter** is a hardware or software-based network interface that allows a computer or virtual machine to connect to a network and send or receive data.

A **Network Interface Card (NIC)** is the hardware component that provides network connectivity. It may be integrated into the motherboard or installed as a separate expansion card.

Network adapters can represent physical interfaces or software-created virtual interfaces.

### 1.2 Common Types of Network Adapters

| Type | Description | Common Use |
|---|---|---|
| Ethernet adapter | Provides wired network connectivity | Desktops, servers and offices |
| Wireless adapter | Connects using Wi-Fi radio signals | Laptops, phones and tablets |
| USB network adapter | Provides network connectivity through USB | Adding Ethernet or Wi-Fi |
| Virtual network adapter | Software-created network interface | Virtual machines, VPNs and virtualization |

### 1.3 MAC Address — Quick Revision

A **Media Access Control (MAC) address** is a Layer 2 address associated with a network interface. Ethernet networks use MAC addresses for local network frame delivery.

Example:

`A4-B1-C1-22-33-44`

Remember:

- MAC address: Layer 2.
- IP address: Layer 3.
- MAC addresses may be randomized or locally administered by an operating system.
- A MAC address and an IP address serve different purposes.

> **Previously covered:** Computer Fundamentals — Lesson 05: Network Interface Card (NIC). This section is only a revision.

---

## 2. Ethernet vs Wi-Fi

Ethernet and Wi-Fi are two common technologies used to connect devices to networks.

| Feature | Ethernet | Wi-Fi |
|---|---|---|
| Connection | Physical cable | Wireless radio signals |
| Mobility | Limited by cable | Allows movement within coverage |
| Stability | Generally consistent | Can be affected by interference and signal strength |
| Common use | Desktops, servers and network labs | Laptops, phones and tablets |
| Network equipment | Switch or router | Wireless access point or wireless router |

**Examples:**

- A desktop connected to a switch through an Ethernet cable uses a wired Ethernet connection.
- A laptop connected to a wireless access point uses Wi-Fi.

**Important:** Ethernet is not automatically faster in every situation. Actual performance depends on adapter capability, link speed, cable quality, equipment and network conditions.

---

## 3. Understanding the Four Main IP Configuration Settings

A computer commonly needs four important configuration settings to communicate over an IP network:

1. IP address
2. Subnet mask
3. Default gateway
4. DNS server

These settings work together to support local communication and communication with other networks.

### 3.1 IP Address

An **IP address** is a logical address assigned to a network interface. It helps identify the interface for communication across IP networks.

There are two major IP versions:

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Representation | Four decimal octets | Hexadecimal groups |
| Example | `192.168.1.10` | `2001:db8::1` |

An IPv4 address is written as four decimal octets separated by dots.

An IPv6 address is written using hexadecimal groups separated by colons.

**Scope of this lesson:** We will inspect IP configuration in Windows. Detailed IPv4 addressing, address ranges, network and host portions, and subnetting calculations will be studied in their dedicated lessons.

### 3.2 Subnet Mask

A **subnet mask** identifies which bits of an IPv4 address represent the network portion and which represent the host portion.

Example:

| Setting | Value |
|---|---|
| IP address | `192.168.1.10` |
| Subnet mask | `255.255.255.0` |
| Prefix length | `/24` |
| Network address | `192.168.1.0` |

A computer uses its IP address and subnet mask to determine whether a destination belongs to its local subnet.

If the destination is outside the local subnet, the computer normally forwards the traffic through its default gateway.

Detailed subnet mask calculations and CIDR concepts are covered in the subnetting section.

### 3.3 Default Gateway

A **default gateway** is the next-hop device used to forward traffic toward other networks when no more specific route is available.

In a typical home or small office network, the router's local IP address commonly acts as the default gateway.

Example:

```text
Computer
IP: 192.168.1.10
        |
        | Local Network
        |
Router — Default Gateway
IP: 192.168.1.1
        |
        |
Other Networks / Internet
```

When a computer communicates with a destination outside its local subnet, it normally sends the traffic to the configured default gateway.

**Important:** The default gateway is not the Internet itself. It is the next-hop device used to reach other networks.

### 3.4 DNS Server

**DNS (Domain Name System)** translates domain names into IP addresses through DNS resolution.

For example, when you enter:

`www.google.com`

Your computer needs to obtain the relevant IP address before it can establish communication with the destination.

A simplified DNS lookup process:

1. You enter a website name in your browser.
2. Your computer checks available DNS information, including its cache.
3. If necessary, it sends a query to a DNS resolver.
4. The resolver obtains the relevant DNS response.
5. Your computer can use the returned address to connect to the destination.

Common public DNS resolver addresses include:

| Provider | IPv4 Address |
|---|---|
| Google Public DNS | `8.8.8.8` |
| Google Public DNS | `8.8.4.4` |
| Cloudflare DNS | `1.1.1.1` |
| Cloudflare DNS | `1.0.0.1` |

**Important:** DNS helps resolve domain names. It does not independently provide an Internet connection.

---

## 4. DHCP vs Static IP Configuration

An IP configuration can be assigned automatically or configured manually.

### 4.1 DHCP

**DHCP (Dynamic Host Configuration Protocol)** automatically provides network configuration to client devices.

A DHCP server can provide:

- IP address
- Subnet mask or prefix information
- Default gateway
- DNS server addresses
- Other network configuration options

**Example:** An employee connects a laptop to the office Wi-Fi network. The DHCP server automatically provides the laptop with the required IP configuration.

### 4.2 Static IP

A **static IP configuration** is entered manually by an administrator or user.

Example:

| Setting | Value |
|---|---|
| IP address | `192.168.1.50` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| DNS server | `8.8.8.8` |

Before manually configuring an IP address, an administrator must ensure that the address is valid for the network and does not conflict with another device.

### 4.3 DHCP vs Static IP — Comparison

| Feature | DHCP | Static IP |
|---|---|---|
| Configuration | Automatic | Manual |
| Management | Easier for many client devices | Requires planning and tracking |
| Address assignment | Managed through DHCP leases | Configured directly |
| Common use | User computers, phones and laptops | Servers and selected network devices |
| Common risk | DHCP service or reachability failure | Incorrect settings or duplicate addresses |

**Useful note:** A DHCP reservation allows an administrator to associate a predictable IP address with a device while keeping address management centralized.

---

## 5. Windows Network Adapter Inspection — Network Connections

Windows provides a graphical interface for viewing available network adapters.

### Steps

1. Press `Windows + R`.
2. Type `ncpa.cpl`.
3. Press Enter.
4. Identify available adapters, such as Ethernet, Wi-Fi and virtual adapters.
5. Observe which adapters are connected, disconnected or disabled.

The Network Connections window helps identify the available network interfaces and their connection status.

---

## 6. Windows Network Inspection — Command Prompt

### 6.1 Open Command Prompt

1. Press `Windows + R`.
2. Type `cmd`.
3. Press Enter.

### 6.2 Check Basic IP Configuration

Run:

```cmd
ipconfig
```

This command displays basic IP configuration information for available network adapters.

Look for:

- IPv4 Address
- Subnet Mask
- Default Gateway

### 6.3 Check Detailed IP Configuration

Run:

```cmd
ipconfig /all
```

This command provides more detailed information about network adapters.

Important fields include:

| Field | Meaning |
|---|---|
| Description | Network adapter description |
| Physical Address | Adapter MAC address |
| DHCP Enabled | Whether DHCP is enabled |
| IPv4 Address | Configured IPv4 address |
| Subnet Mask | IPv4 subnet mask |
| Default Gateway | Configured default gateway |
| DNS Servers | Configured DNS server addresses |
| DHCP Server | DHCP server that provided the lease, when applicable |
| Lease Obtained | Time the DHCP lease was obtained |
| Lease Expires | DHCP lease expiration time |

**Why this command matters:** `ipconfig /all` provides a detailed view of the network configuration Windows is using.

---

## 7. Windows Network Inspection — PowerShell

PowerShell provides networking cmdlets that display structured information about network interfaces and their IP configuration.

Open PowerShell and run the following commands.

### 7.1 List Network Adapters

```powershell
Get-NetAdapter
```

This command displays information such as:

- Interface name
- Interface description
- Interface status
- Link speed
- MAC address

### 7.2 View IP Configuration

```powershell
Get-NetIPConfiguration
```

This command displays IP configuration associated with network interfaces, including IP addresses, gateway information and DNS configuration.

### 7.3 Check DHCP Configuration

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
Select-Object InterfaceAlias, Dhcp, ConnectionState
```

This command helps identify whether DHCP is enabled for each IPv4 interface.

### 7.4 View DNS Server Configuration

```powershell
Get-DnsClientServerAddress
```

This command displays the DNS server addresses configured for network interfaces.

### 7.5 Compare CMD and PowerShell

| Task | Command Prompt | PowerShell |
|---|---|---|
| Basic IP configuration | `ipconfig` | `Get-NetIPConfiguration` |
| Detailed IP configuration | `ipconfig /all` | `Get-NetIPConfiguration` and related cmdlets |
| Adapter status | `ipconfig` provides limited details | `Get-NetAdapter` |
| Adapter link speed | Not directly shown | `Get-NetAdapter` |
| DHCP configuration | `ipconfig /all` | `Get-NetIPInterface` |
| DNS server configuration | `ipconfig /all` | `Get-DnsClientServerAddress` |

**Important:** PowerShell cmdlets provide more focused and structured information. A single PowerShell command does not necessarily display every field provided by `ipconfig /all`.

---

## 8. Basic Connectivity and DNS Testing

Different commands help investigate different parts of network communication.

### 8.1 Test the Local TCP/IP Stack

```cmd
ping 127.0.0.1
```

The address `127.0.0.1` is the IPv4 loopback address.

This test checks the local TCP/IP stack on your computer. It does not verify the physical NIC, Ethernet cable, Wi-Fi connection or router.

### 8.2 Test Reachability of a Public IP Address

```cmd
ping 8.8.8.8
```

This attempts to test IP connectivity to Google's public DNS address using ICMP.

A successful response indicates that ICMP communication with that destination is working through the current network path.

A failed response does not necessarily mean the Internet connection is unavailable. ICMP traffic may be blocked or filtered.

### 8.3 Test a Domain Name

```cmd
ping google.com
```

This command attempts to resolve the domain name and send ICMP echo requests to the resulting address.

It therefore involves both name resolution and ICMP reachability.

### 8.4 Test DNS Resolution

```cmd
nslookup google.com
```

This command sends a DNS query and displays the resolver's response.

It can help determine whether a DNS server is responding with information for the requested name.

### 8.5 Understand the Results

| Command | What It Helps Check |
|---|---|
| `ping 127.0.0.1` | Local TCP/IP stack |
| `ping 8.8.8.8` | IP reachability to a public destination |
| `ping google.com` | DNS resolution and ICMP reachability |
| `nslookup google.com` | DNS resolution |

**Troubleshooting note:** A failed ping does not automatically prove that a network is down. Firewalls, network policies and destination configurations can block ICMP. Use multiple tests before identifying the fault.

---

## 9. Practical Lab — Inspect Your Windows Network Configuration

### Lab Objective

Identify your active network adapter, inspect its configuration and perform basic connectivity tests without changing any existing network settings.

### Task 1 — Identify Available Network Adapters

1. Open Network Connections using `ncpa.cpl`.
2. Identify Ethernet, Wi-Fi and virtual adapters.
3. Record which adapter is currently connected.
4. Note the adapter's connection status.

### Task 2 — Collect IP Configuration

Run:

```cmd
ipconfig /all
```

Record the active adapter's:

- Adapter description
- Physical address
- IPv4 address
- Subnet mask
- Default gateway
- DNS server
- DHCP enabled status

### Task 3 — Inspect Adapter Information in PowerShell

Run:

```powershell
Get-NetAdapter
```

Record:

- Interface name
- Interface status
- Link speed
- MAC address

Then run:

```powershell
Get-NetIPConfiguration
```

Compare its IP information with the output of `ipconfig /all`.

### Task 4 — Check DHCP and DNS Configuration

Run:

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
Select-Object InterfaceAlias, Dhcp, ConnectionState
```

Then:

```powershell
Get-DnsClientServerAddress
```

Record the DHCP status and configured DNS server addresses for the active adapter.

### Task 5 — Perform Connectivity Tests

Run each command separately:

```cmd
ping 127.0.0.1
ping 8.8.8.8
ping google.com
nslookup google.com
```

Record the result of each test.

Do not assume that a failed ping proves the entire network is unavailable.

### Practical Record

| Information | Your Result |
|---|---|
| Adapter name | |
| Adapter type (Ethernet/Wi-Fi/Virtual) | |
| Connection status | |
| Link speed | |
| MAC address | |
| IPv4 address | |
| Subnet mask | |
| Default gateway | |
| DNS server | |
| DHCP enabled (Yes/No) | |
| `ping 127.0.0.1` result | |
| `ping 8.8.8.8` result | |
| `ping google.com` result | |
| `nslookup google.com` result | |

---

## 10. Troubleshooting Scenarios

Use the commands and concepts from this lesson to investigate the following situations.

### Scenario 1 — No Network Connection

A computer shows that its Ethernet adapter is disconnected.

Investigate:

1. Is the Ethernet cable properly connected?
2. Is the switch port active?
3. Is the correct network adapter enabled?
4. Does Windows show the adapter as connected?
5. Is there a physical link indication on the adapter or switch?

### Scenario 2 — Connected, but Cannot Reach Other Networks

A computer has an IP address but cannot reach destinations outside its local subnet.

Investigate:

1. Is the IP address and subnet mask correct?
2. Is a default gateway configured?
3. Does the configured gateway belong to the expected local subnet?
4. Can the computer reach the gateway?
5. Are there routing, firewall or network policy issues?

### Scenario 3 — IP Connectivity Works, but Website Names Do Not Resolve

A computer can reach a known IP destination, but domain names do not resolve.

Investigate:

1. Which DNS server is configured?
2. Does `ipconfig /all` show the expected DNS server?
3. What does `nslookup google.com` report?
4. Is the configured DNS resolver reachable and responding?
5. Are there DNS-related network or firewall restrictions?

### Scenario 4 — DHCP Configuration Is Not Received

A computer does not receive the expected automatic IP configuration.

Investigate:

1. Is DHCP enabled on the adapter?
2. Is the device connected to the correct network?
3. Is the DHCP server available?
4. Can the device communicate with the DHCP service?
5. Are there VLAN, relay or network configuration issues?

> These are investigation steps, not instructions to change network settings. Understand and document the existing configuration before making any changes.

---

## 11. Practical Assignment and Documentation

Complete the following tasks:

- [ ] Identify all available network adapters.
- [ ] Identify the active Ethernet or Wi-Fi adapter.
- [ ] Find its MAC address.
- [ ] Find its IPv4 address.
- [ ] Identify its subnet mask.
- [ ] Find its default gateway.
- [ ] Identify the configured DNS server.
- [ ] Check whether DHCP is enabled.
- [ ] Find the adapter's link speed.
- [ ] Run the connectivity and DNS tests.
- [ ] Compare CMD and PowerShell output.
- [ ] Complete the practical record table.

### Save Your Evidence

Prepare a document containing your results and screenshots of:

1. Network Connections window.
2. `ipconfig /all` output.
3. `Get-NetAdapter` output.
4. `Get-NetIPConfiguration` output.
5. DHCP and DNS inspection output.
6. Ping and `nslookup` test results.

**Safety note:** Do not change your IP address, subnet mask, default gateway or DNS settings during this inspection lab. First understand and document your existing configuration.

Before publishing screenshots, hide any public IP addresses, usernames, device names or other information you do not want to share.

---

## 12. Quick Revision

1. A network adapter provides a hardware or virtual network interface.
2. Ethernet uses a physical cable; Wi-Fi uses wireless radio signals.
3. A MAC address is associated with Layer 2 communication.
4. An IP address is a logical Layer 3 address.
5. A subnet mask identifies network and host portions of an IPv4 address.
6. A default gateway forwards traffic toward other networks.
7. DNS resolves domain names into IP addresses.
8. DHCP automatically provides network configuration.
9. Static IP configuration is entered manually.
10. `ipconfig /all` displays detailed Windows IP configuration.
11. `Get-NetAdapter` displays network adapter information.
12. `Get-NetIPConfiguration` displays IP configuration.
13. `Get-NetIPInterface` helps inspect DHCP settings.
14. `Get-DnsClientServerAddress` displays configured DNS servers.
15. `nslookup` is used to query DNS.
16. A successful loopback ping does not prove that the physical network connection is working.

---


**Next Lesson**

[Lesson 02 — Network Types: PAN, LAN, MAN and WAN](02-Network-Types-PAN-LAN-MAN-and-WAN.md)
