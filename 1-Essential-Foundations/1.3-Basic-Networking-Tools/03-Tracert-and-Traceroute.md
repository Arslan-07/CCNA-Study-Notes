
# 03 - Tracert and Traceroute – Network Path Tracing
**Section:** Basic Networking Tools

## 1. Introduction

`tracert` and `traceroute` are command-line network diagnostic utilities used to discover the Layer 3 path that probes take from a source device toward a destination.

They help network administrators and engineers investigate routing paths, identify where responses stop, and examine response-time changes across a network.

- **Windows:** Uses `tracert`.
- **Linux and Unix-like systems:** Commonly use `traceroute`.
- **Cisco IOS:** Provides the `traceroute` command.
- **Main purpose:** Discover responding network hops between a source and destination.

Traceroute complements `ping`: ping tests whether a destination responds, while traceroute helps reveal the path taken by diagnostic probes.

## 2. What Is a Hop?

A **hop** is one Layer 3 forwarding step, normally performed by a router, along a packet's path toward its destination.

When a packet travels between different IP networks, routers forward it toward the next network. Each router that forwards the packet generally represents one hop.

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

Each responding hop may reveal:

- Its IP address.
- The time taken for a probe to receive a response.
- Whether it responds to the diagnostic probes.

**Important points:**

- A Layer 2 switch does not normally appear as a separate IP hop because it forwards Ethernet frames rather than routing IP packets.
- A hop generally represents a router or another Layer 3 forwarding device.
- Some routers do not respond to traceroute probes.
- The displayed path is a diagnostic view, not necessarily a complete map of the physical network.

## 3. How Does Traceroute Work?

Traceroute discovers a path by sending probes with gradually increasing **Time To Live (TTL)** values.

### 3.1 Understanding TTL

TTL is an 8-bit field in the IPv4 header. It limits how many router forwarding steps a packet can take before being discarded.

Each router that forwards an IPv4 packet decreases its TTL by at least one. If the TTL reaches zero, the router discards the packet and normally sends an ICMP Time Exceeded message to the source.

### 3.2 Traceroute Process

The source begins with a probe using TTL 1.

1. The source sends a probe with TTL 1.
2. The first router decreases the TTL to zero and discards the probe.
3. The router normally returns an ICMP Time Exceeded message.
4. The source sends another probe with TTL 2.
5. The second router normally returns the next ICMP Time Exceeded message.
6. The process continues with increasing TTL values until the destination responds or the maximum hop limit is reached.

### Simplified Process Diagram

```text
Probe 1: TTL = 1

Source PC
   |
   v
Router 1
   |
   | TTL reaches 0
   | ICMP Time Exceeded
   v
Source PC


Probe 2: TTL = 2

Source PC
   |
   v
Router 1
   |
   v
Router 2
   |
   | TTL reaches 0
   | ICMP Time Exceeded
   v
Source PC


Probe 3: TTL = 3

Source PC
   |
   v
Router 1
   |
   v
Router 2
   |
   v
Destination
   |
   | Destination response
   v
Source PC
```

The destination response depends on the probe method. For example, a UDP-based traceroute may receive an ICMP Port Unreachable message, while an ICMP-based trace may receive an Echo Reply.

### 3.3 IPv4 TTL and IPv6 Hop Limit

IPv4 uses the **TTL** field, while IPv6 uses the **Hop Limit** field.

Both fields limit how many Layer 3 forwarding steps a packet can take.

When an IPv6 packet's Hop Limit reaches zero, a router normally discards it and sends an ICMPv6 Time Exceeded message.

**Remember:** TTL is not a measurement of time in seconds. In traceroute, it is used to control the number of router hops a probe can travel.

### 3.4 Probe Methods

Traceroute implementations can use different types of probes.

| Probe Method | Description |
|---|---|
| UDP | Commonly used by traditional Linux/Unix traceroute implementations. |
| ICMP Echo | Uses ICMP Echo Request probes, similar to the probes used by ping. |
| TCP | Uses TCP probes, which can be useful when other probe types are filtered. |

Different operating systems and implementations may use different default probe methods. This can cause their traceroute results to differ.

## 4. Tracert in Windows

Windows provides the `tracert` command through Command Prompt.

### 4.1 Basic Tracert Command

```cmd
tracert google.com
```

This command attempts to discover the route toward the IP address resolved for `google.com`.

You can also trace a route using an IP address:

```cmd
tracert 8.8.8.8
```

### 4.2 Important Windows Tracert Options

| Command | Purpose |
|---|---|
| `tracert google.com` | Trace the route to a hostname. |
| `tracert 8.8.8.8` | Trace the route to an IP address. |
| `tracert -d 8.8.8.8` | Display IP addresses without resolving hostnames. |
| `tracert -h 20 8.8.8.8` | Set the maximum number of hops to 20. |
| `tracert -w 1000 8.8.8.8` | Set the response timeout to 1000 milliseconds. |
| `tracert -4 google.com` | Force IPv4. |
| `tracert -6 google.com` | Force IPv6. |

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

The IP addresses above are illustrative examples.

Each row represents a hop. Windows normally sends three probes for each hop.

| Output | Meaning |
|---|---|
| `1`, `2`, `3` | Hop number. |
| `2 ms`, `10 ms` | Response time for an individual probe. |
| `192.168.1.1` | IP address of the responding hop. |
| `Trace complete` | The trace process has finished. |

The three response-time values are separate measurements. They may differ because of network conditions and router response behaviour.

### 4.4 Understanding Asterisks (*)

Example:

```text
  1     2 ms     2 ms     1 ms   192.168.1.1
  2     *        *        *      Request timed out.
  3    15 ms    16 ms    14 ms   203.0.113.1
```

An asterisk indicates that a probe did not receive a response within the configured timeout.

Possible reasons include:

- A router does not respond to traceroute probes.
- A firewall filters diagnostic traffic.
- ICMP messages are rate-limited.
- Network congestion or packet loss affects the probes.
- The router is configured to restrict diagnostic responses.

**Important:** A timeout at one hop does not automatically mean that the router or network is down. If later hops respond, the probes reached those later devices, although different routing paths or load balancing may affect the result.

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
| `traceroute google.com` | Trace the route to a hostname. |
| `traceroute -n 8.8.8.8` | Display numeric IP addresses without hostname resolution. |
| `traceroute -m 20 8.8.8.8` | Set the maximum number of hops to 20. |
| `traceroute -w 2 8.8.8.8` | Wait up to 2 seconds for a probe response. |
| `traceroute -q 1 8.8.8.8` | Send one probe per hop. |
| `traceroute -4 google.com` | Use IPv4. |
| `traceroute -6 google.com` | Use IPv6. |
| `traceroute -I 8.8.8.8` | Use ICMP Echo probes. |
| `traceroute -T 8.8.8.8` | Use TCP probes in implementations that support this option. |

**Note:** Linux traceroute options can vary by implementation. The examples above apply to common implementations of the `traceroute` utility.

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

`tracepath` can be used to investigate network paths and Path MTU information. Its available features and behaviour may differ from `traceroute`.

## 6. Tracert vs Traceroute

| Feature | Windows | Linux |
|---|---|---|
| Command | `tracert` | `traceroute` |
| Main purpose | Route tracing | Route tracing |
| Basic usage | `tracert 8.8.8.8` | `traceroute 8.8.8.8` |
| Default probe method | ICMP Echo | Commonly UDP |
| Maximum hops | `-h` | `-m` |
| Timeout | `-w` in milliseconds | `-w` in seconds in common implementations |
| Numeric output | `-d` | `-n` |
| IPv4 | `-4` | `-4` |
| IPv6 | `-6` | `-6` |

Both utilities perform a similar diagnostic function, but their syntax, default probe methods, and output can differ.

## 7. Understanding Traceroute Response Times

Traceroute commonly displays multiple response-time measurements for each hop.

Example:

```text
  1     2 ms     3 ms     2 ms   192.168.1.1
  2    12 ms    15 ms    13 ms   10.20.0.1
  3    45 ms    48 ms    44 ms   203.0.113.1
```

These values represent the round-trip time (RTT) for individual probes sent with a particular TTL value.

A higher response time may be associated with:

- Longer network distance.
- Congestion or queuing.
- Router processing delays.
- Different routing paths.
- Delayed or rate-limited diagnostic responses.

### Important: Do Not Misinterpret a High Response Time

A traceroute response time is not a direct measurement of the time required for normal application traffic to pass through that router.

For example:

```text
  1     2 ms     2 ms     2 ms   192.168.1.1
  2   150 ms   155 ms   149 ms   10.20.0.1
  3    25 ms    26 ms    24 ms   203.0.113.1
  4    30 ms    29 ms    31 ms   203.0.113.10
```

Hop 2 reports a much higher response time, but the later hops respond with lower times.

This can happen when a router delays or deprioritizes diagnostic responses while forwarding ordinary traffic normally.

**Professional troubleshooting rule:** Do not conclude that a router is causing network latency based only on a high response time at that hop. Compare later hops and test the actual application or destination as well.

## 8. Practical Network Troubleshooting

Traceroute is useful when investigating connectivity problems and unusual network response times.

### Scenario 1: Destination Is Not Reachable

Run:

```cmd
tracert 8.8.8.8
```

Check whether:

- The first hop responds.
- Intermediate hops respond.
- The destination responds or the trace reaches its maximum hop count.

If the first hop does not respond, investigate local connectivity and the default gateway. However, first-hop filtering or disabled diagnostic responses can also cause a timeout.

Use the IP configuration and connectivity checks covered in the previous lessons to investigate the local network.

### Scenario 2: High Response Time at an Intermediate Hop

Example:

```text
  1     2 ms     2 ms     3 ms   192.168.1.1
  2    10 ms    11 ms     9 ms   10.20.0.1
  3   150 ms   155 ms   149 ms   203.0.113.1
  4    35 ms    36 ms    34 ms   203.0.113.10
```

The third hop has a noticeably higher response time, but the fourth hop responds much faster.

Possible explanations include delayed diagnostic responses, ICMP rate limiting, or different forwarding and response paths.

Further investigation is required before identifying the cause.

### Scenario 3: Asterisks at an Intermediate Hop

Example:

```text
  1     2 ms     2 ms     2 ms   192.168.1.1
  2     *        *        *      Request timed out.
  3    20 ms    21 ms    19 ms   203.0.113.1
```

The third hop responds even though the second hop does not.

This indicates that probes reached the third hop. The second hop may be forwarding traffic without responding to traceroute probes.

Do not automatically treat this as a network failure.

### Recommended Troubleshooting Sequence

1. Review the source device's IP configuration.
2. Confirm local connectivity and default gateway reachability.
3. Test the destination using `ping`, where appropriate.
4. Run `tracert` or `traceroute`.
5. Compare response patterns across multiple hops.
6. Check whether timeouts or unusually high response times continue at later hops.
7. Investigate routing, firewall policies, ISP connectivity, and application performance as appropriate.

## 9. Cisco Router Traceroute

Cisco IOS provides a built-in `traceroute` command.

### 9.1 Basic Cisco Traceroute

From privileged EXEC mode:

```cisco
Router# traceroute 8.8.8.8
```

This helps identify the responding Layer 3 hops from the Cisco router toward the destination.

### 9.2 Extended Traceroute

Cisco IOS also supports an interactive traceroute process:

```cisco
Router# traceroute
```

The router prompts for parameters such as:

- Protocol.
- Destination address.
- Source address.
- Maximum number of hops.
- Timeout.
- Probe count.

Extended traceroute is useful when testing connectivity from a specific source address or interface.

For example, a network engineer can select a source interface to investigate whether traffic from that particular network follows the expected path.

### 9.3 Cisco Ping vs Traceroute

| Command | Purpose |
|---|---|
| `ping 8.8.8.8` | Test destination reachability. |
| `traceroute 8.8.8.8` | Discover the responding network hops. |
| `show ip route` | Inspect the IPv4 routing table. |
| `show ip interface brief` | Check interface status and IP addresses. |

These commands provide different types of diagnostic information and can be used together during troubleshooting.

## 10. Practical Lab – Trace a Network Route

### Objective

Learn how to use traceroute utilities, observe network hops, and interpret their output.

### Requirements

- Windows computer or Linux system.
- Internet connectivity.
- Command Prompt or Linux terminal.

### Windows Lab

**Step 1: Open Command Prompt.**

**Step 2: Review the network configuration.**

```cmd
ipconfig /all
```

**Step 3: Test destination connectivity.**

```cmd
ping 8.8.8.8
```

**Step 4: Trace the route.**

```cmd
tracert 8.8.8.8
```

**Step 5: Repeat without hostname resolution.**

```cmd
tracert -d 8.8.8.8
```

**Step 6: Save the output for documentation.**

```cmd
tracert 8.8.8.8 > traceroute-results.txt
```

The output file is saved in the current working directory.

### Linux Lab

**Step 1: Open the terminal.**

**Step 2: Review the network configuration.**

```bash
ip addr
```

**Step 3: Test destination connectivity.**

```bash
ping -c 4 8.8.8.8
```

**Step 4: Trace the route.**

```bash
traceroute 8.8.8.8
```

**Step 5: Display only numeric addresses.**

```bash
traceroute -n 8.8.8.8
```

**Step 6: Save the output for documentation.**

```bash
traceroute -n 8.8.8.8 > traceroute-results.txt
```

### Lab Documentation

Record your observations:

| Test | Your Observation |
|---|---|
| Operating System | |
| Destination | |
| Total responding hops | |
| First responding hop | |
| Last responding hop | |
| Highest observed response time | |
| Any timeout or asterisks? | |
| Did the trace reach the destination? | |
| Any unusual response-time pattern? | |

**Note:** Internet routes can change depending on location, ISP, destination, routing policies, and network conditions. Your output may differ from another person's results.

### Verification and Analysis

After completing the lab, verify that you can:

- Identify the hop number and responding IP address.
- Recognize a probe timeout.
- Explain why an intermediate hop may not respond.
- Compare response times across multiple hops.
- Distinguish a diagnostic response delay from confirmed application latency.

## 11. Important Limitations

Traceroute is a diagnostic tool, not a complete network performance monitor.

Remember:

- Some routers do not respond to traceroute probes.
- Firewalls can filter ICMP, UDP, TCP, or other diagnostic traffic.
- Different probe methods may produce different results.
- Load balancing can cause probes to follow different paths.
- The forward and return paths may be different (asymmetric routing).
- A high response time at one hop does not prove that the hop is causing application latency.
- A successful trace does not guarantee that a particular application or service is working.
- The displayed path may not reveal every device or physical connection in the network.

Always combine traceroute results with connectivity tests, interface checks, routing-table inspection, and application-level testing.

## 12. Quick Revision

- `tracert` is the Windows route-tracing command.
- `traceroute` is commonly used on Linux and other Unix-like systems.
- A hop generally represents a Layer 3 forwarding step.
- IPv4 uses TTL; IPv6 uses Hop Limit.
- Routers normally send ICMP Time Exceeded messages when a probe's TTL or Hop Limit reaches zero.
- Traceroute implementations can use UDP, ICMP, or TCP probes.
- Asterisks indicate missing probe responses, not necessarily network failure.
- A high response time at one hop does not automatically identify a forwarding problem.
- Load balancing and asymmetric routing can affect the observed path.
- Cisco IOS also supports the `traceroute` command.

## 13. Knowledge Check

1. What is the main purpose of `tracert` and `traceroute`?
2. What is a hop in networking?
3. What does TTL stand for?
4. Why does traceroute increase TTL gradually?
5. What happens when an IPv4 packet's TTL reaches zero?
6. What is the IPv6 equivalent of TTL?
7. Which command is used for route tracing in Windows?
8. Which command is commonly used in Linux?
9. What does an asterisk (*) indicate in traceroute output?
10. Does a timeout at one intermediate hop always indicate network failure?
11. Why should a high response time at one hop be compared with later hops?
12. What is one difference between the default probe methods of Windows `tracert` and common Linux `traceroute` implementations?
13. Which Cisco IOS command can display the IPv4 routing table?

## 14. Previous and Next Lessons

**Previous Lesson:** [02 – Ping Connectivity Testing](02-Ping-Connectivity-Testing.md)

**Next Lesson:** [04 – NSLookup and Dig DNS Tools](04-NSLookup-and-Dig-DNS-Tools.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Execute → Observe → Troubleshoot → Document
