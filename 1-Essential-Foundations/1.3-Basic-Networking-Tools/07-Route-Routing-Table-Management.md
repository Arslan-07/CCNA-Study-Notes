
# 07 - Route Command and Routing Table Management

## 1. Introduction

The `route` command and routing-table utilities are used to inspect and manage the routes maintained by an operating system.

A routing table contains information that helps a computer determine where to forward outgoing IP packets.

Whenever a computer sends an IP packet, its operating system examines the destination IP address and selects an appropriate route. This route identifies the outgoing network interface and, when required, the next-hop gateway.

**Example:**

Suppose a computer has the following network configuration:

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
```

Consider two destinations:

- `192.168.1.20`: This destination belongs to the computer's local subnet. The computer can communicate with it directly.
- `8.8.8.8`: This destination is outside the local subnet. The computer normally forwards the packet through its default gateway.

The routing table helps the operating system make this forwarding decision.

**Important:** This lesson focuses on routing tables maintained by Windows and Linux computers. Router routing tables and routing protocols are related concepts but are not the same as a computer's operating-system routing table.

## 2. What Is a Routing Table?

A routing table is a data structure maintained by an operating system that contains routes to different IP networks and destinations.

Each routing entry generally contains:

| Field | Description |
|---|---|
| Destination | Destination network or host |
| Netmask / Prefix | Identifies the destination network size |
| Gateway / Next Hop | Router address used to reach a destination, when required |
| Interface | Local network interface used to forward packets |
| Metric | Route preference or cost used by the operating system |

The exact columns and terminology differ between Windows and Linux.

### Example Routing Table

| Destination | Netmask | Gateway | Interface |
|---|---|---|---|
| `192.168.1.0` | `255.255.255.0` | On-link | `192.168.1.10` |
| `0.0.0.0` | `0.0.0.0` | `192.168.1.1` | `192.168.1.10` |

The first entry represents the directly connected local network.

The second entry represents the IPv4 default route.

**Note:** This is a simplified example. Actual routing tables may contain additional routes for host addresses, loopback networks, VPNs, IPv6, and other network interfaces.

## 3. How Does Routing Work?

When a computer needs to send an IP packet, its operating system checks the routing table to determine the appropriate route.

A simplified process:

1. The computer identifies the destination IP address.
2. It examines the available routing entries.
3. It identifies routes that match the destination.
4. It selects the most specific matching route.
5. It determines the outgoing interface and next hop, if required.
6. It forwards the packet through the selected interface.

### Routing Decision Diagram

```text
             Computer
                 |
                 v
        Packet for Destination
                 |
                 v
         Check Routing Table
                 |
                 v
       Find Best Matching Route
                 |
          +------+------+
          |             |
          v             v
      Local Route    Remote Route
          |             |
          v             v
    Direct Delivery  Next-Hop Gateway
          |             |
          v             v
      Destination     Router
```

**Important:** The computer's routing table determines how the computer forwards its own packets. A router independently examines its routing table when forwarding packets received from other devices.

## 4. Important Routing Concepts

### 4.1 Directly Connected Route

A directly connected route represents a network available through an active local network interface.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
Network:     192.168.1.0/24
```

The computer can communicate with other devices in the same local subnet without sending the packet to its default gateway.

The operating system uses the local interface to deliver the packet.

For IPv4 Ethernet networks, the computer may need to resolve the destination's MAC address before sending the frame. IPv6 uses Neighbor Discovery for address resolution.

### 4.2 Default Route

A default route is used when no more specific route matches the destination.

It is commonly used to reach networks outside the local network.

IPv4 default route:

```text
0.0.0.0/0
```

Example:

```text
Destination: 0.0.0.0
Netmask:     0.0.0.0
Gateway:     192.168.1.1
```

This tells the computer to forward otherwise-unmatched IPv4 traffic through `192.168.1.1`.

For IPv6, the default route is:

```text
::/0
```

A computer does not necessarily have a default route. If no matching route exists, the operating system may be unable to forward the packet.

### 4.3 Static Route

A static route is manually configured by an administrator.

Example:

```text
Destination Network: 10.10.10.0/24
Next-Hop Gateway:    192.168.1.254
```

This route tells the computer to use `192.168.1.254` to reach `10.10.10.0/24`.

The next-hop gateway must be reachable through an appropriate network interface.

Static routes are useful when a computer needs to access a specific remote network through a gateway other than its normal default gateway.

### 4.4 Dynamic Routes

Some routes are learned or installed automatically rather than manually configured.

Examples include:

- Routes associated with active network interfaces.
- Default gateways received through DHCP.
- IPv6 routes learned through Router Advertisements.
- Routes installed by VPN software.
- Routes learned through routing protocols on systems configured to participate in routing.

The exact route sources depend on the operating system and network configuration.

### 4.5 Route Metric

A metric represents a route's cost or preference.

When multiple routes have the same destination prefix length, the operating system may use metrics and other route-selection rules to choose between them.

A lower metric is generally preferred when comparing otherwise equivalent routes.

**Windows:** Route selection can consider both the route metric and interface metric.

**Linux:** Route metrics help distinguish routes with otherwise equivalent destinations and priorities.

Metric behaviour is platform-dependent, so do not assume that a metric value has identical meaning across every operating system.

### 4.6 Longest Prefix Match

The most specific matching route is normally preferred.

For example, suppose a routing table contains:

```text
10.0.0.0/8
10.10.0.0/16
10.10.10.0/24
```

For destination `10.10.10.25`, all three entries match.

However, the `/24` route is the most specific match because it contains the greatest number of network bits.

This selection principle is called **Longest Prefix Match (LPM)**.

**Important:** Longest Prefix Match is evaluated before comparing route preferences for routes with the same prefix length. A less-specific route with a lower metric does not normally override a more-specific matching route.

## 5. Windows Route Command

Windows provides the `route` command to display and modify IPv4 and IPv6 routing tables.

Open Command Prompt or PowerShell to execute these commands.

### 5.1 Display the Routing Table

```cmd
route print
```

Displays routing-table information and network interface details.

### 5.2 Display IPv4 Routes

```cmd
route print -4
```

Displays IPv4 routing entries.

### 5.3 Display IPv6 Routes

```cmd
route print -6
```

Displays IPv6 routing entries.

### 5.4 Display Routes for a Specific Destination

```cmd
route print 192.168.1.0
```

Displays matching routing information for the specified destination.

### 5.5 Add a Static Route

Syntax:

```cmd
route add <destination> mask <subnet-mask> <gateway>
```

Example:

```cmd
route add 10.10.10.0 mask 255.255.255.0 192.168.1.254
```

This adds a route to `10.10.10.0/24` through gateway `192.168.1.254`.

Administrative privileges may be required. Open Command Prompt as Administrator when necessary.

### 5.6 Add a Persistent Static Route

Syntax:

```cmd
route -p add <destination> mask <subnet-mask> <gateway>
```

Example:

```cmd
route -p add 10.10.10.0 mask 255.255.255.0 192.168.1.254
```

The `-p` option makes the route persistent across system restarts.

Without `-p`, a manually added route is generally temporary and may disappear after a restart.

### 5.7 Delete a Static Route

Syntax:

```cmd
route delete <destination>
```

Example:

```cmd
route delete 10.10.10.0
```

Removes the matching route to the specified destination.

If multiple matching entries exist, verify the routing table before deleting a route.

### 5.8 Change an Existing Route

Syntax:

```cmd
route change <destination> mask <subnet-mask> <new-gateway>
```

Example:

```cmd
route change 10.10.10.0 mask 255.255.255.0 192.168.1.253
```

Changes the gateway associated with an existing route.

The destination route must already exist.

### 5.9 Set a Route Metric

Example:

```cmd
route add 10.20.20.0 mask 255.255.255.0 192.168.1.254 metric 20
```

Adds a route with a route metric of `20`.

The effective route preference on Windows can also be influenced by the interface metric.

### 5.10 Use a Specific Network Interface

Windows can use an interface index to associate a route with a particular network interface.

First, display interface indexes:

```cmd
route print
```

Then use the interface index:

```cmd
route add 10.30.30.0 mask 255.255.255.0 192.168.1.254 if 12
```

Here, `12` is an example interface index.

Use the actual index displayed by your computer.

## 6. Linux Route Management

Linux provides the legacy `route` command and the modern `ip route` command.

The `ip route` command is preferred on modern Linux distributions and is part of the `iproute2` utility suite.

### 6.1 Display the Routing Table

Modern command:

```bash
ip route
```

Alternative:

```bash
ip route show
```

Displays the main IPv4 routing table.

### 6.2 Display the Default Gateway

```bash
ip route show default
```

Example output:

```text
default via 192.168.1.1 dev eth0
```

Explanation:

- `default`: Default route.
- `via 192.168.1.1`: Next-hop gateway.
- `dev eth0`: Outgoing network interface.

### 6.3 Display IPv4 Routes

```bash
ip -4 route
```

Displays IPv4 routing entries.

### 6.4 Display IPv6 Routes

```bash
ip -6 route
```

Displays IPv6 routing entries.

### 6.5 Find the Route to a Specific Destination

```bash
ip route get 8.8.8.8
```

This command asks the Linux routing system how it would reach `8.8.8.8`.

It can display the selected gateway, outgoing interface, and source address.

This is particularly useful when a computer has multiple network interfaces or gateways.

### 6.6 Add a Static Route

Syntax:

```bash
sudo ip route add <destination-network> via <gateway>
```

Example:

```bash
sudo ip route add 10.10.10.0/24 via 192.168.1.254
```

Adds a route to `10.10.10.0/24` through `192.168.1.254`.

The next-hop gateway must be reachable through an appropriate interface.

### 6.7 Add a Default Route

```bash
sudo ip route add default via 192.168.1.1
```

Adds a default route through `192.168.1.1`.

Only configure a default route when the gateway is reachable and the configuration is intended for that computer.

### 6.8 Delete a Static Route

```bash
sudo ip route del 10.10.10.0/24
```

Removes the specified route.

### 6.9 Change or Replace a Route

```bash
sudo ip route replace 10.10.10.0/24 via 192.168.1.253
```

Creates the route if it does not exist or replaces the matching route if it already exists.

### 6.10 Specify a Network Interface

```bash
sudo ip route add 10.20.20.0/24 via 192.168.1.254 dev eth0
```

Specifies `eth0` as the outgoing interface.

Replace `eth0` with the actual interface name on your Linux system.

### 6.11 Set a Route Metric

```bash
sudo ip route add 10.30.30.0/24 via 192.168.1.254 metric 100
```

Adds the route with a metric of `100`.

When comparing otherwise equivalent routes, the metric helps determine route preference.

### 6.12 Legacy Linux Route Command

Some Linux systems also support the older `route` command.

Display routes:

```bash
route -n
```

Add a network route:

```bash
sudo route add -net 10.10.10.0 netmask 255.255.255.0 gw 192.168.1.254
```

Delete a network route:

```bash
sudo route del -net 10.10.10.0 netmask 255.255.255.0
```

The legacy command may not be installed by default.

Prefer `ip route` for modern Linux administration.

**Important:** Routes added with `ip route` are normally runtime configuration. They may disappear after a restart or network service reconfiguration. Persistent routes should be configured through the appropriate network management system, such as NetworkManager, Netplan, or systemd-networkd.

## 7. Windows vs Linux Route Commands

| Task | Windows | Linux |
|---|---|---|
| Display routing table | `route print` | `ip route` |
| Display IPv4 routes | `route print -4` | `ip -4 route` |
| Display IPv6 routes | `route print -6` | `ip -6 route` |
| Display default route | `route print` | `ip route show default` |
| Add static route | `route add` | `ip route add` |
| Delete static route | `route delete` | `ip route del` |
| Replace route | `route change` | `ip route replace` |
| Check destination route | `route print` | `ip route get` |
| Set route metric | `metric` option | `metric` option |

## 8. Understanding Route Selection with Examples

### Scenario 1: Reach a Remote Network

Network configuration:

```text
Computer:
IP Address: 192.168.1.10
Subnet:     255.255.255.0
Gateway:    192.168.1.1

Remote Network:
10.10.10.0/24
```

Suppose the network administrator confirms that gateway `192.168.1.254` can reach the remote network.

A static route can be added on Windows:

```cmd
route add 10.10.10.0 mask 255.255.255.0 192.168.1.254
```

Or Linux:

```bash
sudo ip route add 10.10.10.0/24 via 192.168.1.254
```

The computer can now use the specified next hop for matching destinations, provided the gateway and remote network are correctly configured.

### Scenario 2: Longest Prefix Match

Suppose a routing table contains these routes:

```text
10.0.0.0/8       via 192.168.1.1
10.10.0.0/16    via 192.168.1.2
10.10.10.0/24   via 192.168.1.254
```

A computer needs to reach:

```text
Destination: 10.10.10.25
```

All three routes match the destination.

The `/24` route is selected because it is the most specific matching route.

This is an example of Longest Prefix Match.

### Scenario 3: Incorrect Default Gateway

Suppose a computer has an incorrect default gateway:

```text
Incorrect Gateway: 192.168.1.254
Correct Gateway:   192.168.1.1
```

Check the routing table.

Windows:

```cmd
route print
```

Linux:

```bash
ip route
```

An incorrect default route may prevent the computer from reaching external networks.

Correct the configuration using the appropriate network configuration method for your operating system.

Do not blindly add another default route, because multiple default routes can affect route selection.

### Scenario 4: Multiple Network Interfaces

A computer has two interfaces:

```text
Ethernet:
192.168.1.10

Wi-Fi:
192.168.2.10
```

It may have multiple routes and gateways.

Check which interface and gateway will be used.

Windows:

```cmd
route print
```

Linux:

```bash
ip route get 8.8.8.8
```

This helps identify the selected path for outgoing traffic.

## 9. Routing Troubleshooting

The routing table is an important part of network troubleshooting.

### Common Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Cannot reach remote network | Missing route | Check routing table |
| Internet not working | Incorrect default gateway | Verify default route |
| Traffic uses wrong interface | Incorrect route or metric | Check route selection |
| Static route not working | Incorrect or unreachable next hop | Verify gateway reachability |
| Route disappears after restart | Route was not configured persistently | Configure persistent routing |
| Some destinations work, others fail | Missing or incorrect specific route | Check matching destination routes |

### Recommended Troubleshooting Sequence

**Step 1: Check IP Configuration**

Windows:

```cmd
ipconfig /all
```

Linux:

```bash
ip addr
```

Verify the IP address, subnet configuration, and active network interface.

**Step 2: Check the Routing Table**

Windows:

```cmd
route print
```

Linux:

```bash
ip route
```

Look for directly connected routes, static routes, and the default route.

**Step 3: Check the Default Gateway**

Windows:

```cmd
ipconfig
```

Linux:

```bash
ip route show default
```

Confirm that the configured gateway is correct for the network.

**Step 4: Test the Gateway**

```cmd
ping 192.168.1.1
```

A successful response provides evidence of connectivity to the gateway. A failed response does not automatically prove that the gateway is unreachable because ICMP may be filtered.

**Step 5: Check the Selected Route**

Linux:

```bash
ip route get 8.8.8.8
```

Windows:

```cmd
route print
```

Inspect the matching destination route, gateway, interface, and metric.

**Step 6: Trace the Network Path**

Windows:

```cmd
tracert 8.8.8.8
```

Linux:

```bash
traceroute 8.8.8.8
```

These commands help investigate the network path beyond the local computer.

A missing or incorrect route is only one possible cause of connectivity failure. Firewalls, interface status, DNS, and remote network configuration can also affect communication.

## 10. Practical Lab: Inspect and Understand Your Routing Table

### Lab Objective

Learn how to inspect your computer's routing table, identify its default gateway, and understand how local and remote destinations are handled.

### Requirements

- Windows computer.
- Command Prompt or PowerShell.
- Internet connection (optional).
- Linux system or virtual machine for the optional Linux section.

### Part A: Windows Practical

**Step 1: Open Command Prompt**

Press:

```text
Windows + R
```

Type:

```text
cmd
```

Press Enter.

**Step 2: Check IP Configuration**

```cmd
ipconfig /all
```

Record:

- IPv4 Address.
- Subnet Mask.
- Default Gateway.
- Network Interface.

**Step 3: Display the Routing Table**

```cmd
route print
```

Identify:

- Network Destination.
- Netmask.
- Gateway.
- Interface.
- Metric.

**Step 4: Identify the Default Route**

Look for:

```text
Network Destination: 0.0.0.0
Netmask:             0.0.0.0
```

Record its gateway and interface.

**Step 5: Check IPv4 and IPv6 Routes**

```cmd
route print -4
route print -6
```

Compare the results.

### Part B: Linux Practical

If Linux is available, open the terminal.

**Step 1: Check Network Interfaces**

```bash
ip addr
```

**Step 2: Display the Routing Table**

```bash
ip route
```

**Step 3: Identify the Default Gateway**

```bash
ip route show default
```

**Step 4: Check a Destination**

```bash
ip route get 8.8.8.8
```

**Step 5: Display IPv6 Routes**

```bash
ip -6 route
```

### Lab Documentation

Record your results:

| Item | Your Result |
|---|---|
| Operating System | |
| IPv4 Address | |
| Subnet Mask / Prefix | |
| Default Gateway | |
| Network Interface | |
| Default Route | |
| Route to `8.8.8.8` | |

**Important:** This initial lab is read-only. Do not modify your computer's routing table unless you understand the route, have permission to make the change, and can restore the original configuration.

## 11. Security Considerations

Incorrect routing configuration can cause connectivity problems and expose traffic to unintended network paths.

Important security practices:

- Do not add unknown gateways or routes.
- Restrict administrative access to routing configuration.
- Review unexpected routing-table changes.
- Use trusted gateways and network interfaces.
- Avoid exposing internal networks through unintended routes.
- Document changes made to static routes.
- Understand the impact before changing a default route.
- Review routes installed by unfamiliar VPNs or network software.

## 12. Important Commands Quick Reference

### Windows

```cmd
route print
route print -4
route print -6

route add 10.10.10.0 mask 255.255.255.0 192.168.1.254

route -p add 10.10.10.0 mask 255.255.255.0 192.168.1.254

route delete 10.10.10.0

route change 10.10.10.0 mask 255.255.255.0 192.168.1.253
```

### Linux

```bash
ip route
ip route show default
ip -4 route
ip -6 route
ip route get 8.8.8.8

sudo ip route add 10.10.10.0/24 via 192.168.1.254

sudo ip route add default via 192.168.1.1

sudo ip route del 10.10.10.0/24

sudo ip route replace 10.10.10.0/24 via 192.168.1.253
```

## 13. Knowledge Check

Answer these questions to test your understanding.

1. What is a routing table?
2. What is the purpose of the `route` command?
3. What does `0.0.0.0/0` represent?
4. What is a default gateway?
5. What is the difference between a directly connected route and a static route?
6. Which Windows command displays the routing table?
7. Which modern Linux command displays the routing table?
8. What does the Windows `-p` option do?
9. What is the purpose of a route metric?
10. What is Longest Prefix Match?
11. Which Linux command shows the selected route to `8.8.8.8`?
12. Why should you check the routing table when troubleshooting connectivity problems?

## 14. Lesson Summary

In this lesson, you learned:

- What a routing table is and why it is important.
- How computers select routes for outgoing packets.
- Directly connected routes, default routes, static routes, and dynamically installed routes.
- Routing metrics and Longest Prefix Match.
- How to display and manage routes in Windows.
- How to inspect and manage routes in Linux.
- How to identify routing problems.
- How to inspect your own routing table through a practical lab.

**Key Takeaway:** A routing table helps a computer decide where to send IP packets. Understanding routing-table entries, route selection, and next-hop information is essential for troubleshooting local and remote network connectivity.

---

## Previous and Next Lessons

- Previous: [Lesson 06 – Netstat and SS: Network Connections](06-Netstat-and-SS-Network-Connections.md)
- Next: [Lesson 08 – Wireshark: Introduction to Packet Analysis](08-Wireshark-Introduction-to-Packet-Analysis.md)
