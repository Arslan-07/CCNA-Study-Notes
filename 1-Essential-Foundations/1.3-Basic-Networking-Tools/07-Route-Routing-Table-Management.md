# Lesson 07: Route Command and Routing Table Management

## 1. Introduction

The `route` command is a network troubleshooting and administration tool used to view and manage a computer's routing table.

A routing table contains information that helps a computer decide where to send outgoing IP packets.

Whenever a computer communicates with another device, it checks the destination IP address and uses its routing table to determine the appropriate next hop or network interface.

**Example:**

Suppose your computer has the following network configuration:

- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

If your computer wants to communicate with `192.168.1.20`, the destination is on the local network.

However, if it wants to communicate with `8.8.8.8`, it needs to forward the packet through its default gateway.

The routing table helps the computer make this decision.

## 2. What Is a Routing Table?

A routing table is a data structure maintained by an operating system that contains routes to different IP networks and destinations.

Each routing entry generally contains:

| Field | Description |
|---|---|
| Destination | Destination network or host |
| Netmask / Prefix | Identifies the destination network size |
| Gateway / Next Hop | Router address used to reach a destination |
| Interface | Local network interface used to forward packets |
| Metric | Cost or preference of a route |

The exact columns and terminology differ between Windows and Linux.

### Example Routing Table

| Destination | Netmask | Gateway | Interface |
|---|---|---|---|
| `192.168.1.0` | `255.255.255.0` | On-link | `192.168.1.10` |
| `0.0.0.0` | `0.0.0.0` | `192.168.1.1` | `192.168.1.10` |

The first entry represents the directly connected local network.

The second entry represents the default route.

## 3. How Does Routing Work?

When a computer needs to send an IP packet, it checks its routing table to determine the best matching route.

A simplified process:

1. The computer identifies the destination IP address.
2. It checks the available routing entries.
3. It selects the most specific matching route.
4. It identifies the next hop and outgoing interface.
5. It forwards the packet through the selected interface.

### Routing Decision Diagram

```text
        Computer
            |
            | Packet for destination IP
            |
     Check Routing Table
            |
            v
    Find Best Matching Route
            |
       +----+----+
       |         |
       v         v
   Local       Remote
   Network     Network
       |         |
       v         v
   Directly   Default Gateway
   Connected       |
       |           v
       v        Router
   Destination
```

**Important:** Routers also maintain routing tables, but a computer's operating-system routing table and a router's routing table are separate. A computer normally uses its default gateway to reach remote networks.

## 4. Important Routing Concepts

### 4.1 Directly Connected Route

A directly connected route represents a network that is available through one of the computer's active network interfaces.

Example:

```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
Network:    192.168.1.0/24
```

The computer can communicate with other devices on this local subnet without sending traffic to its default gateway.

### 4.2 Default Route

A default route is used when no more specific routing-table entry matches the destination.

It is commonly used to reach networks outside the local network.

IPv4 default route:

```text
0.0.0.0/0
```

Example:

```text
Destination: 0.0.0.0
Gateway:     192.168.1.1
```

This tells the computer to send otherwise-unmatched IPv4 traffic to `192.168.1.1`.

For IPv6, the default route is:

```text
::/0
```

### 4.3 Static Route

A static route is manually configured by an administrator.

Example:

```text
Destination Network: 10.10.10.0/24
Next-Hop Gateway:    192.168.1.254
```

A static route tells the computer to use `192.168.1.254` to reach `10.10.10.0/24`.

### 4.4 Metric

A metric represents the cost or preference associated with a route.

When multiple routes match a destination with the same prefix length, the routing implementation can use metrics and other route-selection rules to choose between them.

A lower metric is generally preferred when comparing otherwise equivalent routes.

### 4.5 Longest Prefix Match

The most specific matching route is normally selected.

For example, suppose a routing table contains:

```text
10.0.0.0/8
10.10.0.0/16
10.10.10.0/24
```

For destination `10.10.10.25`, the `/24` route is the most specific match.

This selection principle is called **Longest Prefix Match**.

## 5. Windows Route Command

Windows provides the `route` command to display and modify the IPv4 and IPv6 routing tables.

Open Command Prompt or PowerShell.

### 5.1 Display the Routing Table

Command:

```cmd
route print
```

Displays the routing table and related network interface information.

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

Displays matching route information for the specified destination.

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

**Note:** Run Command Prompt as Administrator when administrative privileges are required.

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

Without `-p`, the manually added route is generally temporary.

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

### 5.8 Change an Existing Route

Syntax:

```cmd
route change <destination> mask <subnet-mask> <new-gateway>
```

Example:

```cmd
route change 10.10.10.0 mask 255.255.255.0 192.168.1.253
```

Changes the gateway for the existing route.

### 5.9 Set a Route Metric

Example:

```cmd
route add 10.20.20.0 mask 255.255.255.0 192.168.1.254 metric 20
```

Adds a route with a metric of `20`.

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

Here, `12` is an example interface index. Use the actual index from your computer.

## 6. Linux Route Management

Linux provides the legacy `route` command and the modern `ip route` command.

The `ip route` command is preferred on modern Linux distributions.

### 6.1 Display the Routing Table

Modern command:

```bash
ip route
```

Alternative:

```bash
ip route show
```

Displays the IPv4 routing table.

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

### 6.3 Display IPv6 Routes

```bash
ip -6 route
```

Displays the IPv6 routing table.

### 6.4 Find the Route to a Specific Destination

```bash
ip route get 8.8.8.8
```

This command asks the Linux routing system how it would reach `8.8.8.8`.

It can display the selected gateway, interface, and source address.

### 6.5 Add a Static Route

Syntax:

```bash
sudo ip route add <destination-network> via <gateway>
```

Example:

```bash
sudo ip route add 10.10.10.0/24 via 192.168.1.254
```

Adds a route to `10.10.10.0/24` through `192.168.1.254`.

### 6.6 Add a Default Route

```bash
sudo ip route add default via 192.168.1.1
```

Adds a default route through `192.168.1.1`.

Only configure a default route when the gateway is reachable through the appropriate interface and the configuration is intended for that machine.

### 6.7 Delete a Static Route

```bash
sudo ip route del 10.10.10.0/24
```

Removes the specified route.

### 6.8 Change or Replace a Route

```bash
sudo ip route replace 10.10.10.0/24 via 192.168.1.253
```

Creates the route if it does not exist or replaces the existing matching route.

### 6.9 Specify a Network Interface

```bash
sudo ip route add 10.20.20.0/24 via 192.168.1.254 dev eth0
```

Specifies `eth0` as the outgoing interface.

Replace `eth0` with the actual interface name on your Linux system.

### 6.10 Set a Route Metric

```bash
sudo ip route add 10.30.30.0/24 via 192.168.1.254 metric 100
```

Adds the route with a metric of `100`.

### 6.11 Legacy Linux Route Command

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

The legacy command may not be installed by default. Prefer `ip route` for modern Linux administration.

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

## 8. Practical Routing Examples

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

### Scenario 2: Incorrect Default Gateway

Suppose a computer has an incorrect default gateway:

```text
Incorrect Gateway: 192.168.1.254
Correct Gateway:   192.168.1.1
```

Check the routing table:

Windows:

```cmd
route print
```

Linux:

```bash
ip route
```

An incorrect default route may prevent the computer from reaching external networks.

Correct the configuration using the appropriate network configuration method for your operating system. Do not blindly add another default route, as multiple defaults can affect route selection.

### Scenario 3: Multiple Network Interfaces

A computer has two interfaces:

```text
Ethernet:
192.168.1.10

Wi-Fi:
192.168.2.10
```

It may have multiple routes and gateways.

Check which interface and gateway will be used:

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
| Static route not working | Incorrect next-hop address | Verify gateway reachability |
| Route disappears after restart | Route was not persistent | Configure persistent routing |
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

**Step 2: Check the Routing Table**

Windows:

```cmd
route print
```

Linux:

```bash
ip route
```

**Step 3: Check the Default Gateway**

Windows:

```cmd
ipconfig
```

Linux:

```bash
ip route show default
```

**Step 4: Test the Gateway**

```cmd
ping 192.168.1.1
```

**Step 5: Check the Route to a Remote Destination**

Linux:

```bash
ip route get 8.8.8.8
```

Windows:

```cmd
route print
```

**Step 6: Trace the Network Path**

Windows:

```cmd
tracert 8.8.8.8
```

Linux:

```bash
traceroute 8.8.8.8
```

A missing or incorrect route is only one possible cause of connectivity failure. Firewalls, interface status, DNS, and remote network configuration can also affect communication.

## 10. Practical Lab: Inspect and Understand Your Routing Table

### Lab Objective

Learn how to inspect your computer's routing table, identify its default gateway, and understand how local and remote destinations are handled.

### Requirements

- Windows computer
- Command Prompt or PowerShell
- Internet connection (optional)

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

- IPv4 Address
- Subnet Mask
- Default Gateway
- Network Interface

**Step 3: Display Routing Table**

```cmd
route print
```

Identify:

- Network Destination
- Netmask
- Gateway
- Interface
- Metric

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

**Step 2: Display Routing Table**

```bash
ip route
```

**Step 3: Identify Default Gateway**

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

**Important:** This initial lab is read-only. Do not modify your computer's routing table unless you understand the route and have permission to make the change.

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
- Directly connected routes, default routes, and static routes.
- Routing metrics and Longest Prefix Match.
- How to display and manage routes in Windows.
- How to inspect and manage routes in Linux.
- How to identify routing problems.
- How to inspect your own routing table through a practical lab.

**Key Takeaway:** A routing table helps a computer decide where to send IP packets. Understanding routing-table entries is essential for troubleshooting local and remote network connectivity.

---

## Previous and Next Lessons

- Previous: [Lesson 06 – Netstat and SS: Network Connections](06-Netstat-and-SS-Network-Connections.md)
- Next: [Lesson 08 – Wireshark: Introduction to Packet Analysis](08-Wireshark-Introduction-to-Packet-Analysis.md)
