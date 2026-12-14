

# 03 - Tracert and Traceroute – Network Path Tracing

## 1. Introduction

`tracert` and `traceroute` are command-line network diagnostic utilities used to identify the path that network packets follow from a source device to a destination.

They help network administrators understand how traffic travels through different routers and identify possible network delays or connectivity problems along the path.

- **Windows:** Uses `tracert`.
- **Linux:** Uses `traceroute`.
- **Purpose:** Discover network hops between the source and destination.

## 2. What Is a Hop?

A hop represents one routing step that a packet takes when travelling through a network.

Whenever a packet passes through a router on its way to another network, that router generally represents one hop.

### Example Network Path

```text
Source PC
   |
   | Hop 1
   v
Default Gateway
   |
   | Hop 2
   v
ISP Router
   |
   | Hop 3
   v
Intermediate Router
   |
   | Hop 4
   v
Destination Network
   |
   v
Destination Server
```

Each responding router can reveal its IP address and the time taken for a probe to receive a response.

**Important:** A hop does not necessarily represent a physical device that you can access. Some routers may not respond to diagnostic probes.

## 3. How Does Traceroute Work?

Traceroute discovers the network path by sending probes with gradually increasing TTL (Time To Live) values.

### Understanding TTL

TTL is an IPv4 header field that limits how many router hops a packet can travel before being discarded.

- The source sends a packet with TTL 1.
- The first router reduces TTL to 0 and discards the packet.
- The router normally sends an ICMP Time Exceeded message back.
- The source then sends another probe with TTL 2.
- The process continues with increasing TTL values.

Eventually, a probe reaches the destination or the maximum hop limit is reached.

### Traceroute Process

```text
Source PC
   |
   | Probe: TTL = 1
   v
Router 1
   |
   | ICMP Time Exceeded
   v
Source PC

Source PC
   |
   | Probe: TTL = 2
   v
Router 1
   |
   v
Router 2
   |
   | ICMP Time Exceeded
   v
Source PC

Source PC
   |
   | Probe: TTL = 3
   v
Router 1
   |
   v
Router 2
   |
   v
Destination
```

**Note:** The TTL field is called Hop Limit in IPv6. Traceroute implementations can use different probe methods, including UDP, ICMP and TCP.

## 4. Tracert in Windows

Windows provides the `tracert` command through Command Prompt.

### 4.1 Basic Tracert Command

```cmd
tracert google.com
```

This command displays the route from your computer to Google's destination address.

You can also trace a route using an IP address:

```cmd
tracert 8.8.8.8
```

### 4.2 Important Windows Tracert Options

| Command | Purpose |
|---|---|
| `tracert google.com` | Trace the route to a hostname |
| `tracert 8.8.8.8` | Trace the route to an IP address |
| `tracert -d 8.8.8.8` | Do not resolve IP addresses into hostnames |
| `tracert -h 20 8.8.8.8` | Set maximum hops to 20 |
| `tracert -w 1000 8.8.8.8` | Set response timeout to 1000 milliseconds |
| `tracert -4 google.com` | Force IPv4 |
| `tracert -6 google.com` | Force IPv6 |

### 4.3 Understanding Windows Output

Example:

```text
Tracing route to example.com

  1     2 ms     1 ms     2 ms   192.168.1.1
  2    10 ms     9 ms    11 ms   10.20.0.1
  3    18 ms    20 ms    17 ms   203.0.113.1
  4    25 ms    23 ms    26 ms   203.0.113.10

Trace complete.
```

The addresses above are illustrative examples.

Each row represents a hop.

| Output | Meaning |
|---|---|
| `1`, `2`, `3` | Hop number |
| `2 ms`, `10 ms` | Response time for individual probes |
| `192.168.1.1` | IP address of the responding hop |
| `Trace complete` | The trace has finished |

Windows normally sends three probes for each hop.

### 4.4 Understanding Asterisks (*)

Example:

```text
1     2 ms     2 ms     1 ms   192.168.1.1
2     *        *        *      Request timed out.
3    15 ms    16 ms    14 ms   203.0.113.1
```

Asterisks indicate that a probe did not receive a response within the configured timeout.

Possible reasons include:

- A router does not respond to traceroute probes.
- A firewall filters diagnostic traffic.
- ICMP messages are rate-limited.
- Network congestion or packet loss occurs.
- The router is configured to restrict diagnostic responses.

**Important:** Asterisks at one hop do not automatically mean that the router or network is down. If later hops respond, traffic is continuing beyond that point.

## 5. Traceroute in Linux

Linux commonly uses the `traceroute` utility.

### 5.1 Basic Traceroute Command

```bash
traceroute google.com
```

Trace a route using an IP address:

```bash
traceroute 8.8.8.8
```

### 5.2 Important Linux Traceroute Options

| Command | Purpose |
|---|---|
| `traceroute google.com` | Trace the route to a hostname |
| `traceroute -n 8.8.8.8` | Display numeric IP addresses without hostname resolution |
| `traceroute -m 20 8.8.8.8` | Set maximum hops to 20 |
| `traceroute -w 2 8.8.8.8` | Set response wait time to 2 seconds |
| `traceroute -q 1 8.8.8.8` | Send one probe per hop |
| `traceroute -4 google.com` | Use IPv4 |
| `traceroute -6 google.com` | Use IPv6 |
| `traceroute -I 8.8.8.8` | Use ICMP Echo probes |

**Note:** Linux traceroute options can vary by implementation. The examples above apply to common implementations of the traceroute utility.

### 5.3 If Traceroute Is Not Installed

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install traceroute
```

On Fedora:

```bash
sudo dnf install traceroute
```

Some Linux distributions also provide the `tracepath` utility:

```bash
tracepath google.com
```

## 6. Tracert vs Traceroute

| Feature | Windows | Linux |
|---|---|---|
| Command | `tracert` | `traceroute` |
| Main purpose | Route tracing | Route tracing |
| Basic usage | `tracert 8.8.8.8` | `traceroute 8.8.8.8` |
| Maximum hops | `-h` | `-m` |
| Timeout | `-w` (milliseconds) | `-w` (seconds in common implementations) |
| Numeric output | `-d` | `-n` |
| IPv4 | `-4` | `-4` |
| IPv6 | `-6` | `-6` |

Both utilities perform a similar diagnostic function, but their syntax and default probe methods may differ.

## 7. Understanding Response Time

Traceroute commonly displays three response-time measurements for each hop.

Example:

```text
1     2 ms     3 ms     2 ms   192.168.1.1
2    12 ms    15 ms    13 ms   10.20.0.1
3    45 ms    48 ms    44 ms   203.0.113.1
```

These values represent the time taken for individual probes to receive responses.

A higher response time at a particular hop may indicate:

- Network congestion.
- Longer physical distance.
- Router processing or response delays.
- Different routing paths.
- ICMP response rate limiting.

**Important:** A router's response time is not necessarily the same as the time required for normal application traffic to pass through that router. A router may delay diagnostic responses while forwarding ordinary traffic normally.

## 8. Practical Network Troubleshooting

Traceroute is useful when investigating connectivity and performance problems.

### Scenario 1: Destination Is Not Reachable

Run:

```cmd
tracert 8.8.8.8
```

Check whether:

- The first hop responds.
- Intermediate routers respond.
- The destination is reached.

If the first hop fails, investigate the local network and default gateway.

### Scenario 2: High Response Time

Example:

```text
1     2 ms     2 ms     3 ms   192.168.1.1
2    10 ms    11 ms     9 ms   10.20.0.1
3   150 ms   155 ms   149 ms   203.0.113.1
```

The third hop has a noticeably higher response time.

Further investigation is needed to determine whether this reflects actual forwarding delay, congestion, or delayed diagnostic responses.

Compare the results with later hops and application performance before identifying the cause.

### Scenario 3: Asterisks at an Intermediate Hop

Example:

```text
1     2 ms     2 ms     2 ms   192.168.1.1
2     *        *        *      Request timed out.
3    20 ms    21 ms    19 ms   203.0.113.1
```

The third hop responds even though the second hop does not.

This suggests that the second router is forwarding traffic but may not be responding to traceroute probes.

Do not automatically treat this as a network failure.

### Recommended Troubleshooting Sequence

1. Check local IP configuration using `ipconfig /all`.
2. Test the local TCP/IP stack using `ping 127.0.0.1`.
3. Test the default gateway using `ping`.
4. Test an external IP address.
5. Run `tracert` or `traceroute`.
6. Compare hop response times and identify where the behaviour changes.
7. Investigate firewall rules, routing and ISP connectivity where appropriate.

## 9. Cisco Router Traceroute

Cisco IOS provides a built-in traceroute command.

### 9.1 Basic Cisco Traceroute

```cisco
Router> traceroute 8.8.8.8
```

This helps identify the routing path from the Cisco device to the destination.

### 9.2 Extended Traceroute

```cisco
Router> traceroute
```

The router starts an interactive traceroute process and asks for parameters such as:

- Protocol.
- Destination address.
- Source address.
- Maximum number of hops.
- Timeout.
- Probe count.

This is useful when testing connectivity from a specific router interface or source address.

### 9.3 Cisco Ping vs Traceroute

| Command | Purpose |
|---|---|
| `ping 8.8.8.8` | Test destination reachability |
| `traceroute 8.8.8.8` | Identify the network path |
| `show ip route` | Inspect routing table |
| `show ip interface brief` | Check interface status |

## 10. Practical Lab – Trace a Network Route

### Objective

Learn how to use traceroute utilities and interpret their output.

### Requirements

- Windows computer or Linux system.
- Internet connectivity.
- Command Prompt or Linux terminal.

### Windows Lab

**Step 1:** Open Command Prompt.

**Step 2:** Check your IP configuration.

```cmd
ipconfig /all
```

**Step 3:** Test destination connectivity.

```cmd
ping 8.8.8.8
```

**Step 4:** Trace the route.

```cmd
tracert 8.8.8.8
```

**Step 5:** Repeat without hostname resolution.

```cmd
tracert -d 8.8.8.8
```

**Step 6:** Save the output for documentation.

```cmd
tracert 8.8.8.8 > traceroute-results.txt
```

### Linux Lab

**Step 1:** Open the terminal.

**Step 2:** Check the network configuration.

```bash
ip addr
```

**Step 3:** Check connectivity.

```bash
ping -c 4 8.8.8.8
```

**Step 4:** Trace the route.

```bash
traceroute 8.8.8.8
```

**Step 5:** Display only numeric addresses.

```bash
traceroute -n 8.8.8.8
```

### Lab Documentation

Record the following information:

| Test | Your Observation |
|---|---|
| Destination | |
| Total responding hops | |
| First responding hop | |
| Last responding hop | |
| Highest observed response time | |
| Any timeout or asterisks? | |
| Did the trace complete? | |

**Note:** Internet routes can change depending on location, ISP, destination and network conditions. Your output may differ from another person's results.

## 11. Important Limitations

Traceroute is a diagnostic tool, not a complete network performance monitor.

Remember:

- Some routers do not respond to traceroute probes.
- Firewalls can filter ICMP, UDP or other probe traffic.
- Different probes may follow different network paths.
- Load balancing can cause different probes to appear to follow different routes.
- A high response time at one hop does not prove that the hop is causing application latency.
- A successful trace does not guarantee that a particular application or service is working.

Always combine traceroute results with ping, interface checks, routing-table inspection and application-level testing.

## 12. Quick Revision

- `tracert` is the Windows route-tracing command.
- `traceroute` is commonly used on Linux and other Unix-like systems.
- A hop represents a routing step.
- TTL limits the number of router hops a packet can travel.
- Routers commonly send ICMP Time Exceeded messages when TTL reaches zero.
- Asterisks indicate missing probe responses, not necessarily network failure.
- Traceroute helps identify network paths and investigate connectivity issues.
- Cisco IOS also supports the `traceroute` command.

## 13. Knowledge Check

1. What is the main purpose of tracert and traceroute?
2. What is a hop in networking?
3. What does TTL stand for?
4. Why does traceroute increase TTL gradually?
5. Which command is used for route tracing in Windows?
6. Which command is commonly used in Linux?
7. What does an asterisk (*) indicate in traceroute output?
8. Does a timeout at one intermediate hop always indicate network failure?
9. What is the difference between ping and traceroute?
10. Which Cisco IOS command can display the routing table?

## 14. Previous and Next Lessons

**Previous Lesson:** [02 – Ping Connectivity Testing](02-Ping-Connectivity-Testing.md)

**Next Lesson:** [04 – NSLookup and Dig DNS Tools](04-NSLookup-and-Dig-DNS-Tools.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Execute → Observe → Troubleshoot → Document

