# Lesson 08: Wireshark – Introduction to Packet Analysis

## 1. Introduction

Wireshark is a free and open-source network protocol analyzer used to capture, inspect, and analyze network traffic.

It allows network engineers and security professionals to examine how devices communicate across a network by inspecting individual packets.

Wireshark helps identify:

- Network communication problems.
- DNS resolution issues.
- TCP connection problems.
- Retransmissions and packet loss symptoms.
- Unexpected network traffic.
- Suspicious or unusual communication patterns.

**Example:** If a user cannot access a website, Wireshark can help investigate whether DNS queries are failing, TCP connections are being established, or the server is responding.

## 2. What Is Packet Analysis?

Packet analysis is the process of examining network packets to understand communication between devices.

When two devices communicate, information is divided into smaller units called packets.

Each packet contains information such as:

- Source and destination addresses.
- Protocol information.
- Source and destination ports, when applicable.
- Control information.
- Application data or payload.

A network engineer can inspect these packets to understand what is happening during communication.

### Basic Communication Diagram

```text
+-----------+                       +-----------+
|   PC-01   |                       |   Server  |
|           |                       |           |
| 10.0.0.10 |                       | 10.0.0.20 |
+-----------+                       +-----------+
      |                                   |
      | -------- Network Packets -------->|
      |                                   |
      |<--------- Response Packets -------|
      |                                   |
```

Wireshark captures and displays packets that are visible to the selected network interface.

## 3. What Is Wireshark Used For?

Common uses include:

| Purpose | Explanation |
|---|---|
| Packet Capture | Captures network traffic from an interface. |
| Protocol Analysis | Identifies protocols such as TCP, UDP, DNS and HTTP. |
| DNS Troubleshooting | Examines DNS queries and responses. |
| TCP Analysis | Investigates TCP connections, retransmissions and resets. |
| Network Troubleshooting | Helps identify communication failures. |
| Security Analysis | Helps investigate unusual network activity. |
| Performance Investigation | Examines delays, retransmissions and communication patterns. |

**Important:** Wireshark is an analysis tool. It does not automatically fix network problems.

## 4. Installing Wireshark

Wireshark is available for Windows, Linux and macOS.

Official website:

https://www.wireshark.org/

### Windows Installation

1. Visit the official Wireshark website.
2. Download the Windows installer.
3. Run the installer.
4. Follow the installation instructions.
5. Install Npcap when prompted.
6. Complete the installation.
7. Open Wireshark.

**What is Npcap?**

Npcap is a packet capture library used by Wireshark on Windows to capture network traffic from supported network interfaces.

Only download Wireshark from its official website.

## 5. Understanding the Wireshark Interface

When Wireshark opens, it displays available network interfaces and captured packet information.

The main interface contains several important sections.

### 5.1 Interface List

The interface list displays available network adapters.

Examples:

- Ethernet
- Wi-Fi
- Loopback
- Virtual network adapters

Select the interface through which you want to capture traffic.

### 5.2 Packet List Pane

Displays captured packets in rows.

Common columns include:

| Column | Description |
|---|---|
| No. | Packet number. |
| Time | Packet capture timestamp. |
| Source | Source IP address or endpoint. |
| Destination | Destination IP address or endpoint. |
| Protocol | Protocol identified by Wireshark. |
| Length | Packet length in bytes. |
| Info | Brief description of packet activity. |

### 5.3 Packet Details Pane

Displays the selected packet's protocol information in a structured format.

For example, an Ethernet frame may contain:

- Ethernet II
- Internet Protocol Version 4
- Transmission Control Protocol
- Hypertext Transfer Protocol

### 5.4 Packet Bytes Pane

Displays the selected packet's raw data in hexadecimal and ASCII formats.

This view is useful for deeper packet inspection.

## 6. How to Capture Network Traffic

Follow these steps to perform your first packet capture.

1. Open Wireshark.
2. Identify your active network interface.
3. Double-click the interface.
4. Wireshark starts capturing packets.
5. Generate network traffic by opening a website or running a ping command.
6. Observe the captured packets.
7. Click the red Stop button to stop capturing.

### Example: Generate Traffic

Open Windows Command Prompt:

```cmd
ping 8.8.8.8
```

While the command runs, observe the packets in Wireshark.

You should be able to identify ICMP Echo Request and Echo Reply packets if the traffic is visible on the selected interface and the destination responds.

**Note:** Capture results depend on the selected interface, network configuration and traffic visibility.

## 7. Understanding Packet Capture and Capture Filters

A capture filter controls which packets Wireshark captures.

Capture filters use the Berkeley Packet Filter (BPF) syntax.

Examples:

| Capture Filter | Purpose |
|---|---|
| `icmp` | Capture ICMP traffic. |
| `tcp` | Capture TCP traffic. |
| `udp` | Capture UDP traffic. |
| `port 53` | Capture traffic using port 53. |
| `host 8.8.8.8` | Capture traffic to or from a host. |
| `net 192.168.1.0/24` | Capture traffic associated with a network. |

Capture filters are configured before or during a capture session.

## 8. Understanding Display Filters

Display filters control which packets are shown from the traffic already captured.

They do not delete packets from the capture file.

Examples:

| Display Filter | Purpose |
|---|---|
| `icmp` | Show ICMP packets. |
| `tcp` | Show TCP packets. |
| `udp` | Show UDP packets. |
| `dns` | Show DNS traffic. |
| `http` | Show HTTP traffic. |
| `ip.addr == 192.168.1.10` | Show packets to or from an IP address. |
| `ip.src == 192.168.1.10` | Show packets originating from an IP address. |
| `ip.dst == 192.168.1.20` | Show packets destined for an IP address. |
| `tcp.port == 443` | Show TCP traffic using port 443. |
| `tcp.flags.syn == 1` | Show TCP packets with the SYN flag set. |
| `dns.qry.name == "example.com"` | Show DNS queries for a specific domain. |

### Capture Filter vs Display Filter

| Feature | Capture Filter | Display Filter |
|---|---|---|
| Purpose | Controls captured traffic. | Controls displayed packets. |
| Applied | Before or during capture. | After packets are captured. |
| Syntax | BPF syntax. | Wireshark display-filter syntax. |
| Changes stored capture | Determines what gets captured. | Does not remove captured packets. |

**Important:** Capture filters and display filters use different syntax. Do not confuse them.

## 9. Understanding Common Protocols in Wireshark

Wireshark can identify and decode many network protocols.

| Protocol | Purpose |
|---|---|
| Ethernet | Local network frame communication. |
| ARP | Resolves IPv4 addresses to MAC addresses on a local network. |
| IPv4 | Provides logical addressing and packet delivery. |
| IPv6 | Provides next-generation IP addressing. |
| ICMP | Supports network diagnostics and error reporting. |
| TCP | Provides reliable, connection-oriented transport. |
| UDP | Provides connectionless transport. |
| DNS | Resolves domain names into IP addresses and performs other DNS queries. |
| DHCP | Automatically provides IP configuration to clients. |
| HTTP | Transfers web content without transport encryption. |
| TLS | Provides encryption for network communication. |

## 10. Analyzing DNS Traffic

DNS translates domain names into IP addresses.

Wireshark can help identify DNS queries and responses.

### Practical Example

1. Start a packet capture.
2. Open Command Prompt.
3. Run:

```cmd
nslookup example.com
```

4. Return to Wireshark.
5. Apply this display filter:

```wireshark
dns
```

6. Inspect the DNS query and response.

Look for:

- Source and destination addresses.
- Requested domain name.
- DNS record type.
- Response information.
- DNS response code.

A successful DNS response generally indicates that the resolver returned an answer. It does not guarantee that the website itself is reachable.

## 11. Analyzing ICMP Traffic

ICMP is commonly used for network diagnostics.

### Practical Example

Run:

```cmd
ping 8.8.8.8
```

Apply this Wireshark display filter:

```wireshark
icmp
```

You may observe:

| ICMP Type | Description |
|---|---|
| Echo Request | Sent by the source device. |
| Echo Reply | Returned by the destination device. |
| Destination Unreachable | Indicates that a destination or network cannot be reached. |
| Time Exceeded | Indicates that a packet's TTL or Hop Limit expired. |

### Communication Flow

```text
PC                         Destination
 |                               |
 |------ Echo Request ---------->|
 |                               |
 |<----- Echo Reply -------------|
 |                               |
```

If Echo Requests are visible but Echo Replies are missing, investigate the destination, routing path and possible filtering.

## 12. Analyzing TCP Traffic

TCP establishes connections using a process called the three-way handshake.

The three main steps are:

1. SYN
2. SYN-ACK
3. ACK

### TCP Three-Way Handshake

```text
Client                         Server
  |                               |
  |----------- SYN -------------->|
  |                               |
  |<--------- SYN-ACK ------------|
  |                               |
  |----------- ACK -------------->|
  |                               |
  |       Connection Established  |
```

Use this display filter to inspect TCP traffic:

```wireshark
tcp
```

To identify SYN packets:

```wireshark
tcp.flags.syn == 1
```

To identify TCP reset packets:

```wireshark
tcp.flags.reset == 1
```

To investigate retransmissions:

```wireshark
tcp.analysis.retransmission
```

**Important:** A retransmission can indicate packet loss, congestion or delayed acknowledgements. It does not automatically prove that a physical link is faulty.

## 13. Following a Network Conversation

Wireshark provides a useful feature called Follow Stream.

It helps reconstruct a communication stream between endpoints.

For TCP:

1. Select a TCP packet.
2. Right-click the packet.
3. Select Follow.
4. Select TCP Stream.

Wireshark displays the related TCP conversation.

Other available stream views may include UDP and TLS, depending on the selected packet and protocol.

This feature is useful for understanding communication between applications.

**Security note:** Stream data may contain sensitive information. Do not inspect or share traffic without proper authorization.

## 14. Basic Troubleshooting Scenarios

### Scenario 1: DNS Resolution Problem

**Problem:** A user cannot access a website using its domain name.

Investigation:

1. Start packet capture.
2. Run `nslookup example.com`.
3. Apply `dns` filter.
4. Inspect DNS query and response.
5. Check whether the resolver returns an error or no response.

Possible causes:

- Incorrect DNS configuration.
- DNS server unavailable.
- Firewall blocking DNS traffic.
- Domain resolution failure.

### Scenario 2: TCP Connection Failure

**Problem:** An application cannot connect to a remote server.

Investigation:

1. Capture the traffic.
2. Apply `tcp` filter.
3. Identify the destination address and port.
4. Inspect SYN, SYN-ACK and ACK packets.
5. Check for retransmissions or TCP resets.

Possible causes:

- Server unavailable.
- Port not listening.
- Firewall filtering traffic.
- Routing or connectivity issue.

### Scenario 3: High Network Delay

**Problem:** An application responds slowly.

Investigation:

1. Capture relevant traffic.
2. Identify the communication endpoints.
3. Inspect TCP retransmissions.
4. Review packet timing.
5. Compare request and response behaviour.

Possible causes:

- Network congestion.
- Packet loss.
- Server-side delay.
- Network path problems.

**Note:** Packet capture provides evidence for investigation, but additional tests may be required to identify the exact cause.

## 15. Practical Lab: First Packet Capture

### Lab Objective

Capture and inspect ICMP traffic using Wireshark.

### Requirements

- Windows computer.
- Wireshark installed.
- Active network connection.
- Command Prompt.

### Lab Procedure

**Step 1: Start Wireshark**

Open Wireshark and select your active Ethernet or Wi-Fi interface.

**Step 2: Start Capturing**

Double-click the selected interface.

**Step 3: Generate ICMP Traffic**

Open Command Prompt:

```cmd
ping 8.8.8.8
```

**Step 4: Apply Display Filter**

Enter:

```wireshark
icmp
```

**Step 5: Inspect Packets**

Identify:

- Source IP address.
- Destination IP address.
- ICMP Echo Request.
- ICMP Echo Reply.
- Packet length.
- Time information.

**Step 6: Stop Capture**

Click the red Stop button.

**Step 7: Save Capture File**

Go to:

File → Save As

Save your file as:

```text
Lab-01-ICMP-Packet-Capture.pcapng
```

### Expected Result

You should be able to identify the ICMP packets generated by your ping command, provided the traffic is visible and responses are received.

## 16. Additional Practical Lab: DNS Packet Analysis

### Objective

Observe DNS queries and responses.

Run:

```cmd
nslookup example.com
```

Apply:

```wireshark
dns
```

Inspect:

- DNS query name.
- Query type.
- DNS server address.
- DNS response.
- Returned IP address, if present.

Save the capture as:

```text
Lab-02-DNS-Packet-Analysis.pcapng
```

## 17. Important Security and Privacy Considerations

Network captures may contain sensitive information.

Always follow these practices:

- Capture only traffic you are authorized to inspect.
- Do not capture traffic from networks without permission.
- Protect packet capture files.
- Avoid sharing captures containing private information.
- Use secure protocols such as HTTPS instead of unencrypted HTTP.
- Be careful when analyzing authentication or application data.

Wireshark is a legitimate network troubleshooting and security analysis tool. Its use must follow organizational policies and applicable laws.

## 18. Important Wireshark Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + E` | Start or stop packet capture. |
| `Ctrl + K` | Open capture options. |
| `Ctrl + S` | Save capture file. |
| `Ctrl + O` | Open capture file. |
| `Ctrl + F` | Find packets. |
| `Ctrl + /` | Focus the display filter bar. |

Shortcuts may vary slightly across operating systems and Wireshark versions.

## 19. Knowledge Check

Answer these questions to test your understanding.

1. What is Wireshark?
2. What is packet analysis?
3. What is the purpose of Npcap on Windows?
4. What information is displayed in the Packet List pane?
5. What is the difference between capture filters and display filters?
6. Which display filter shows ICMP traffic?
7. Which display filter shows DNS traffic?
8. What are the three steps of the TCP three-way handshake?
9. What does a TCP retransmission indicate?
10. Why should packet capture files be protected?

## 20. Quick Revision

- Wireshark is a network protocol analyzer.
- Packet analysis helps understand network communication.
- Wireshark captures packets from selected network interfaces.
- Capture filters determine which packets are captured.
- Display filters determine which captured packets are displayed.
- DNS filters help investigate name resolution.
- ICMP filters help inspect diagnostic traffic.
- TCP analysis helps investigate connection behaviour.
- Follow Stream helps examine a communication stream.
- Packet captures must be handled securely and with authorization.

## 21. Previous and Next Lessons

**Previous Lesson:** [07 – Route and Routing Table Management](07-Route-Routing-Table-Management.md)

**Next Section:** Number Systems and Address Basics

---

**Learning Principle:** Understand the traffic, inspect the packets, identify the evidence, troubleshoot the issue, and document your findings.
