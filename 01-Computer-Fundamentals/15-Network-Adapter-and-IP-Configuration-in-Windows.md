# Lesson 16 --- Network Adapter & IP Configuration in Windows

> **Learning approach:** Revise concepts already introduced in earlier
> lessons, then focus on configuring, inspecting, and troubleshooting a
> Windows network connection. Detailed IPv4 theory and subnetting
> calculations will be covered in the dedicated IPv4 and subnetting
> lessons.

------------------------------------------------------------------------

## 1. Quick Revision --- Network Adapter, NIC & MAC Address

### 1.1 What is a Network Adapter?

A Network Adapter is a hardware or virtual interface that allows a
computer to connect to a network and send or receive data.

A Network Interface Card (NIC) is the network interface hardware
installed in or connected to a computer.

### 1.2 Common Types of Network Adapters

**Ethernet adapter** - Connects through a wired Ethernet connection. -
Commonly uses an RJ-45 port. - Frequently used for desktops, servers,
offices, and network labs.

**Wireless adapter** - Connects to a network using Wi-Fi radio
signals. - Common in laptops, phones, and tablets.

**USB network adapter** - Connects through a USB port. - Can provide
Ethernet or Wi-Fi connectivity.

**Virtual network adapter** - A software-created network interface. -
Commonly used by virtual machines, VPN software, and virtualization
platforms.

### 1.3 MAC Address --- Quick Revision

A MAC address is a Layer 2 address associated with a network interface.
It is used for communication on a local network.

Example:

`A4-B1-C1-22-33-44`

Remember: - MAC address: Layer 2. - IP address: Layer 3. - Some
operating systems and devices support MAC address randomization or
changing the configured MAC address.

> **Already studied:** NIC and MAC Address were introduced in Lesson 05.
> This section is a short revision, not a repeat of the full NIC lesson.

------------------------------------------------------------------------

## 2. Ethernet vs Wi-Fi

Ethernet and Wi-Fi are two common ways to connect a device to a network.

  -----------------------------------------------------------------------
  Feature                 Ethernet                Wi-Fi
  ----------------------- ----------------------- -----------------------
  Connection              Physical cable          Wireless radio signals

  Mobility                Limited by cable        Allows movement within
                                                  coverage

  Stability               Generally stable        Can be affected by
                                                  interference and signal
                                                  strength

  Common use              Desktops, servers,      Laptops, phones,
                          offices, labs           tablets

  Connection medium       Ethernet cable          Wireless access
                                                  point/router
  -----------------------------------------------------------------------

**Example:** - A desktop connected to a switch using an Ethernet cable
is using Ethernet. - A laptop connected to a wireless router is using
Wi-Fi.

**Important:** Ethernet is not automatically faster in every situation.
Actual performance depends on adapter capability, link speed, equipment,
cable quality, and network conditions.

------------------------------------------------------------------------

## 3. IP Configuration --- The Four Settings to Recognize

A computer commonly uses four important settings to communicate on an IP
network:

1.  IP address
2.  Subnet mask
3.  Default gateway
4.  DNS server

These settings work together. You will inspect them in Windows during
the practical sections.

### 3.1 IP Address --- Quick Introduction

An IP address is a logical address assigned to a network interface. It
helps identify the interface for communication across IP networks.

Example IPv4 address:

`192.168.1.10`

IPv4 uses 32 bits and is written as four decimal octets. IPv6 uses 128
bits and is written in hexadecimal groups separated by colons.

Example IPv6 address:

`2001:db8::1`

**Keep the focus clear:** - This lesson focuses on viewing and
understanding IP configuration in Windows. - Detailed IPv4 structure,
address ranges, network ID, host ID, and address types belong in next Lessons. - CIDR, subnet masks in binary, and subnetting calculations belong
in the later subnetting lessons.

### 3.2 Subnet Mask --- Configuration Role

A subnet mask identifies the network portion and host portion of an IPv4
address. A computer uses the IP address and subnet mask together to
determine whether a destination is local or must be reached through a
router.

Example configuration:

-   IP address: `192.168.1.10`
-   Subnet mask: `255.255.255.0`
-   Prefix: `/24`

For this example, the network address is `192.168.1.0`.

### 3.3 Default Gateway

A default gateway is the device that forwards traffic from a local
network toward other networks when no more specific route is available.

In a typical home or small office network, the router's local IP address
commonly acts as the default gateway.

Example:

``` text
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

When a computer needs to communicate with a destination outside its
local subnet, it normally sends the traffic to its default gateway.

**Important:** The default gateway is not the Internet itself. It is the
next-hop device used to reach other networks.

### 3.4 DNS Server

DNS stands for Domain Name System.

A DNS server or resolver helps translate domain names into IP addresses
so devices can locate network services.

Example:

`www.google.com`

A simplified DNS lookup process:

1.  You enter a website name in your browser.
2.  Your computer checks available DNS information, including its cache.
3.  If needed, it sends a query to a DNS resolver.
4.  The resolver obtains the relevant IP address.
5.  Your computer can use that address to connect to the destination.

Common public DNS resolver addresses include:

  Provider            IPv4 address
  ------------------- --------------
  Google Public DNS   `8.8.8.8`
  Google Public DNS   `8.8.4.4`
  Cloudflare DNS      `1.1.1.1`
  Cloudflare DNS      `1.0.0.1`

**Important:** DNS helps resolve names. It does not itself provide an
Internet connection.

------------------------------------------------------------------------

## 4. DHCP vs Static IP

An IP configuration can be assigned automatically or configured
manually.

### 4.1 DHCP

DHCP stands for Dynamic Host Configuration Protocol.

A DHCP server can automatically provide a device with: - IP address -
Subnet mask - Default gateway - DNS server

**Example:** A laptop joins an office Wi-Fi network and automatically
receives its IP configuration from the network's DHCP server.

### 4.2 Static IP

A static IP configuration is entered manually by an administrator or
user.

Example:

-   IP address: `192.168.1.50`
-   Subnet mask: `255.255.255.0`
-   Default gateway: `192.168.1.1`
-   DNS server: `8.8.8.8`

### 4.3 DHCP vs Static IP --- Comparison

  -----------------------------------------------------------------------
  Feature                 DHCP                    Static IP
  ----------------------- ----------------------- -----------------------
  Configuration           Automatic               Manual

  Management              Easier for many user    Requires planning and
                          devices                 tracking

  Address changes         May change according to Normally remains as
                          the lease/configuration configured

  Common use              User computers and      Servers and selected
                          phones                  network devices

  Common risk             DHCP service or         Incorrect settings or
                          reachability failure    duplicate IP addresses
  -----------------------------------------------------------------------

**Useful note:** A DHCP reservation can give a device a predictable IP
address while keeping address management centralized.

------------------------------------------------------------------------

## 5. Windows Network Inspection --- CMD

The following commands help inspect your existing network configuration.

### 5.1 Open Network Connections

1.  Press `Windows + R`.
2.  Type `ncpa.cpl`.
3.  Press Enter.
4.  Identify available adapters, such as Ethernet, Wi-Fi, and virtual
    adapters.
5.  Observe which adapter is connected and which is disconnected.

### 5.2 Open Command Prompt

1.  Press `Windows + R`.
2.  Type `cmd`.
3.  Press Enter.

### 5.3 Check Basic IP Configuration

Run:

``` cmd
ipconfig
```

This displays basic IP information for network adapters.

Look for: - IPv4 Address - Subnet Mask - Default Gateway

### 5.4 Check Detailed IP Configuration

Run:

``` cmd
ipconfig /all
```

Look for: - Adapter Description - Physical Address (MAC) - DHCP
Enabled - IPv4 Address - Subnet Mask - Default Gateway - DNS Servers -
DHCP Server

**Why this command matters:** It gives a more complete view of the
settings Windows is using for each network interface.

------------------------------------------------------------------------

## 6. Windows Network Inspection --- PowerShell

Open PowerShell and run the following commands.

### 6.1 List Network Adapters

``` powershell
Get-NetAdapter
```

This displays information such as: - Interface name - Interface
description - Status - Link speed - MAC address

### 6.2 View IP Configuration

``` powershell
Get-NetIPConfiguration
```

This displays IP configuration associated with network interfaces,
including addresses and gateway information.

### 6.3 Compare CMD and PowerShell

  --------------------------------------------------------------------------
  Task                    CMD                     PowerShell
  ----------------------- ----------------------- --------------------------
  Basic IP configuration  `ipconfig`              `Get-NetIPConfiguration`

  Detailed IP             `ipconfig /all`         `Get-NetIPConfiguration`
  configuration                                   

  Adapter status and link Not as directly         `Get-NetAdapter`
  speed                   presented               
  --------------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Basic Connectivity and DNS Tests

Use these commands to check different parts of network communication.

### 7.1 Test the Local TCP/IP Stack

``` cmd
ping 127.0.0.1
```

This tests the local TCP/IP stack on your computer.

### 7.2 Test Reachability of a Public IP Address

``` cmd
ping 8.8.8.8
```

This tests whether your computer can reach that destination using its
current network path, provided ICMP traffic is allowed.

### 7.3 Test a Domain Name

``` cmd
ping google.com
```

This tests name resolution and attempts to reach the resolved
destination using ICMP.

### 7.4 Test DNS Resolution

``` cmd
nslookup google.com
```

This sends a DNS query and displays the resolver response.

### 7.5 Understand the Results

  Test                    What it helps check
  ----------------------- -----------------------------------------
  `ping 127.0.0.1`        Local TCP/IP stack
  `ping 8.8.8.8`          IP reachability to a public destination
  `ping google.com`       DNS resolution plus ICMP reachability
  `nslookup google.com`   DNS name resolution

**Troubleshooting note:** A failed ping does not always mean the network
is down. A firewall or network policy may block ICMP. Use more than one
test before deciding where the fault is.

------------------------------------------------------------------------

## 8. Practical Lab --- Inspect Your Own Windows Network

### Objective

Identify your active network adapter and document its actual
configuration without changing any settings.

### Task 1 --- Identify Network Adapters

1.  Open Network Connections using `ncpa.cpl`.
2.  Identify Ethernet, Wi-Fi, and any virtual adapters.
3.  Record the adapter that is currently connected.

### Task 2 --- Collect IP Information

Run:

``` cmd
ipconfig /all
```

Record the active adapter's: - Adapter description - Physical address -
IPv4 address - Subnet mask - Default gateway - DNS server - DHCP enabled
status

### Task 3 --- Inspect the Adapter in PowerShell

Run:

``` powershell
Get-NetAdapter
```

Record the adapter status and link speed.

Then run:

``` powershell
Get-NetIPConfiguration
```

Compare its IP information with the output of `ipconfig /all`.

### Task 4 --- Perform Connectivity Tests

Run each command separately:

``` cmd
ping 127.0.0.1
ping 8.8.8.8
ping google.com
nslookup google.com
```

Record the result of each test. Do not assume that a failed ping proves
the entire network is unavailable.

### Practical Record

  Information                             Your Result
  --------------------------------------- -------------
  Adapter name                            
  Adapter type (Ethernet/Wi-Fi/Virtual)   
  Connection status                       
  Link speed                              
  MAC address                             
  IPv4 address                            
  Subnet mask                             
  Default gateway                         
  DNS server                              
  DHCP enabled (Yes/No)                   
  `ping 127.0.0.1` result                 
  `ping 8.8.8.8` result                   
  `ping google.com` result                
  `nslookup google.com` result            

------------------------------------------------------------------------

## 9. Troubleshooting Scenarios

Use the concepts and commands from this lesson to reason through these
situations.

### Scenario 1 --- No Network Connection

A computer shows that its Ethernet adapter is disconnected.

Check: 1. Is the Ethernet cable properly connected? 2. Is the switch
port active? 3. Is the correct network adapter enabled? 4. Does Windows
show the adapter as connected?

### Scenario 2 --- Connected, but No Access to Other Networks

A computer has an IP address but cannot reach destinations outside its
local subnet.

Check: 1. Is the subnet mask correct? 2. Is a default gateway
configured? 3. Is the gateway reachable? 4. Are there routing or network
policy issues?

### Scenario 3 --- IP Address Works, but Website Name Does Not

A computer can reach a known IP destination, but domain names do not
resolve.

Check: 1. Which DNS server is configured? 2. Does `ipconfig /all` show
the expected DNS server? 3. What does `nslookup google.com` report? 4.
Is the DNS resolver reachable and responding?

### Scenario 4 --- DHCP Configuration Is Not Received

A computer does not receive the expected automatic IP configuration.

Check: 1. Is DHCP enabled on the adapter? 2. Is the device connected to
the correct network? 3. Is the DHCP server available? 4. Is the device
able to communicate with the DHCP service?

> These are investigation steps, not instructions to change network
> settings. Understand and document the current configuration before
> making any changes.

------------------------------------------------------------------------

## 10. Practical Assignment & Documentation

Complete the following tasks:

-   [ ] Identify all available network adapters.
-   [ ] Identify the active Ethernet or Wi-Fi adapter.
-   [ ] Find its MAC address.
-   [ ] Find its IPv4 address.
-   [ ] Identify its subnet mask.
-   [ ] Find its default gateway.
-   [ ] Identify the configured DNS server.
-   [ ] Check whether DHCP is enabled.
-   [ ] Find the adapter's link speed.
-   [ ] Run the connectivity and DNS tests.
-   [ ] Compare CMD and PowerShell output.
-   [ ] Complete the practical record table.

### Save Your Evidence

Save a document containing your results and screenshots of:

1.  Network Connections window.
2.  `ipconfig /all` output.
3.  `Get-NetAdapter` output.
4.  `Get-NetIPConfiguration` output.
5.  Ping and `nslookup` test results.

**Safety note:** Do not change your IP address, subnet mask, gateway, or
DNS settings during this inspection lab. First understand and document
your existing configuration.

------------------------------------------------------------------------

## 11. Quick Revision

1.  A network adapter connects a computer to a network.
2.  Ethernet uses a physical cable; Wi-Fi uses wireless signals.
3.  A MAC address is a Layer 2 address.
4.  An IP address is a Layer 3 logical address.
5.  A subnet mask identifies network and host portions of an IPv4
    address.
6.  A default gateway forwards traffic toward other networks.
7.  DNS helps resolve domain names into IP addresses.
8.  DHCP automatically provides IP configuration.
9.  Static IP configuration is entered manually.
10. `ipconfig /all` displays detailed Windows IP configuration.
11. `Get-NetAdapter` displays network adapter information.
12. `nslookup` is used to query DNS.

------------------------------------------------------------------------
