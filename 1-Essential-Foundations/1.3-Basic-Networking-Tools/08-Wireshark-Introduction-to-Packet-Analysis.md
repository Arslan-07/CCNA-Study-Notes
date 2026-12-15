
# Lesson 08: Wireshark – Introduction to Packet Analysis

**Study Section:** Basic Networking Tools

## 1. Introduction

Wireshark is a free and open-source network protocol analyzer used to capture, inspect, and analyze network traffic.

It allows network engineers and security professionals to examine how devices communicate by inspecting captured network frames and their decoded protocol information.

Wireshark helps investigate:

- Network communication problems.
- DNS queries and responses.
- TCP connection establishment and termination.
- TCP retransmissions and duplicate acknowledgements.
- Unexpected or suspicious network traffic.
- Protocol behaviour and communication patterns.
- Application communication delays.

**Example:**

If a user cannot access a website, Wireshark can help investigate whether DNS queries are receiving responses, TCP connections are being established, or the remote server is returning errors.

**Important:** Wireshark is an analysis tool. It helps identify evidence but does not automatically repair network problems.

## 2. Understanding Packet Analysis

Packet analysis is the process of examining captured network traffic to understand communication between devices.

During network communication, data is transmitted using different protocol data units (PDUs). Their names depend on the networking layer.

| Networking Layer | Protocol Data Unit |
|---|---|
| Application / Transport | Data or segment (depending on protocol) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

For example, when a computer sends data through Ethernet:

1. Application data is prepared for transmission.
2. Transport-layer information is added.
3. An IP packet is created.
4. The IP packet is encapsulated inside an Ethernet frame.
5. The frame is transmitted through the physical medium.

Wireshark can decode these protocol layers when the captured data contains the required information.

### Basic Communication Diagram

```text
+-----------+                       +-----------+
|   PC-01   |                       |  Server   |
|           |                       |           |
| 10.0.0.10 |                       | 10.0.0.20 |
+-----------+                       +-----------+
      |                                   |
      | -------- Network Frames -------->|
      |                                   |
      |<--------- Response Frames -------|
      |                                   |
```

**Important:** Wireshark captures traffic visible to the selected network interface. It does not automatically capture every packet travelling across the entire network.

## 3. What Is Wireshark Used For?

Common uses include:

| Purpose | Explanation |
|---|---|
| Packet Capture | Captures network traffic from a selected interface. |
| Protocol Analysis | Identifies and decodes protocols such as TCP, UDP, DNS and HTTP. |
| DNS Troubleshooting | Examines DNS queries, responses and errors. |
| TCP Analysis | Investigates handshakes, retransmissions, resets and connection behaviour. |
| Network Troubleshooting | Helps identify communication failures and unexpected behaviour. |
| Security Analysis | Helps investigate unusual or suspicious network activity. |
| Performance Investigation | Examines packet timing, retransmissions and communication patterns. |

Wireshark is useful for troubleshooting because it provides packet-level evidence rather than relying only on application error messages.

## 4. Installing Wireshark

Wireshark is available for Windows, Linux and macOS.

Official website:

https://www.wireshark.org/

Always download Wireshark from its official website or a trusted operating-system package repository.

### 4.1 Windows Installation

1. Visit the official Wireshark website.
2. Download the Windows installer.
3. Run the installer.
4. Follow the installation instructions.
5. Install Npcap when prompted.
6. Complete the installation.
7. Open Wireshark.

### What Is Npcap?

Npcap is a packet capture library used by Wireshark on Windows to capture traffic from supported network interfaces.

Without a suitable capture driver, Wireshark may open but fail to capture traffic from physical network adapters.

### 4.2 Linux Installation

On Debian or Ubuntu-based distributions, Wireshark can be installed using:

```bash
sudo apt update
sudo apt install wireshark
```

On other Linux distributions, use the appropriate package manager.

Packet capture permissions depend on the Linux distribution and installation configuration. Follow the operating system's recommended method for granting capture access.

Avoid running Wireshark with unnecessary administrative privileges.

## 5. Understanding the Wireshark Interface

When Wireshark opens, it displays available network interfaces and packet information.

The main interface contains several important sections.

### 5.1 Interface List

The interface list displays available network adapters.

Examples:

- Ethernet.
- Wi-Fi.
- Loopback.
- Virtual network adapters.

Select the interface through which you want to capture traffic.

**Tip:** Interface activity graphs can help identify which adapter is currently carrying traffic.

### 5.2 Packet List Pane

Displays captured packets in rows.

Common columns include:

| Column | Description |
|---|---|
| No. | Packet number in the capture. |
| Time | Capture timestamp. |
| Source | Source address or endpoint. |
| Destination | Destination address or endpoint. |
| Protocol | Protocol identified by Wireshark. |
| Length | Captured packet/frame length in bytes. |
| Info | Brief description of packet activity. |

The Protocol column identifies the protocol Wireshark has decoded. It does not necessarily represent the complete contents of the captured frame.

### 5.3 Packet Details Pane

Displays the selected packet's decoded protocol information in a structured format.

For example, an Ethernet frame carrying IPv4 and TCP traffic may display:

- Frame information.
- Ethernet II.
- Internet Protocol Version 4.
- Transmission Control Protocol.
- Application-layer protocol, if identified.

Expand each section to inspect its fields.

### 5.4 Packet Bytes Pane

Displays the selected packet's raw captured bytes in hexadecimal and ASCII formats.

This view is useful for deeper packet inspection and understanding how protocol fields are represented.

Not all application data will appear as readable text. Encrypted payloads generally cannot be interpreted as ordinary application content without appropriate decryption information.

## 6. How to Capture Network Traffic

Follow these steps to perform your first packet capture.

1. Open Wireshark.
2. Identify your active network interface.
3. Select the interface.
4. Double-click it to start capturing.
5. Generate network traffic by opening a website or running a command.
6. Observe the captured packets.
7. Click the red Stop button to stop capturing.

### Example: Generate ICMP Traffic

Open Windows Command Prompt:

```cmd
ping 8.8.8.8
```

While the command runs, observe the captured traffic.

You may identify:

- ICMP Echo Request packets.
- ICMP Echo Reply packets.
- Source and destination IP addresses.
- Packet lengths.
- Capture timestamps.

The traffic will be visible only if it is captured on the correct interface and is not hidden by capture conditions or filtering.

### Understanding Capture Visibility

Wireshark does not automatically show all network traffic.

Capture visibility depends on:

- The selected network interface.
- The operating system and capture driver.
- The network topology.
- Switch and wireless network behaviour.
- Capture permissions.
- Whether traffic is encrypted or otherwise unavailable for inspection.

For example, on a switched Ethernet network, a normal computer generally receives traffic intended for its own interface, along with broadcast and certain multicast traffic.

To inspect traffic between other devices, an administrator may need an authorized network TAP, switch SPAN/mirror port, or another suitable capture point.

Wireless monitor-mode capture also depends on adapter and driver support.

## 7. Understanding Capture Filters

A capture filter controls which packets Wireshark captures.

Capture filters use Berkeley Packet Filter (BPF) syntax.

They are configured in the capture options before starting a capture.

Examples:

| Capture Filter | Purpose |
|---|---|
| `icmp` | Capture ICMP traffic. |
| `tcp` | Capture TCP traffic. |
| `udp` | Capture UDP traffic. |
| `port 53` | Capture traffic using port 53. |
| `host 8.8.8.8` | Capture traffic to or from a host. |
| `net 192.168.1.0/24` | Capture traffic associated with a network. |
| `tcp port 443` | Capture TCP traffic using port 443. |
| `src host 192.168.1.10` | Capture traffic originating from a host. |
| `dst host 192.168.1.20` | Capture traffic destined for a host. |

**Important:** A capture filter determines which packets are recorded. Packets excluded by the capture filter are not available later in that capture file.

Changing a display filter cannot recover packets that were never captured.

## 8. Understanding Display Filters

Display filters control which packets are shown from the traffic already captured.

They do not delete packets from the capture file.

Examples:

| Display Filter | Purpose |
|---|---|
| `icmp` | Show ICMP packets. |
| `icmpv6` | Show ICMPv6 packets. |
| `tcp` | Show TCP packets. |
| `udp` | Show UDP packets. |
| `dns` | Show DNS traffic. |
| `http` | Show HTTP traffic. |
| `ip.addr == 192.168.1.10` | Show IPv4 packets to or from an IP address. |
| `ip.src == 192.168.1.10` | Show IPv4 packets originating from an IP address. |
| `ip.dst == 192.168.1.20` | Show IPv4 packets destined for an IP address. |
| `tcp.port == 443` | Show TCP traffic using port 443. |
| `tcp.flags.syn == 1` | Show TCP packets with the SYN flag set. |
| `tcp.flags.reset == 1` | Show TCP packets with the RST flag set. |
| `tcp.analysis.retransmission` | Show packets identified as TCP retransmissions. |
| `dns.qry.name == "example.com"` | Show DNS queries for a specific domain. |

### 8.1 Capture Filter vs Display Filter

| Feature | Capture Filter | Display Filter |
|---|---|---|
| Purpose | Controls captured traffic. | Controls displayed packets. |
| Applied | Before starting a capture. | During or after capture. |
| Syntax | BPF syntax. | Wireshark display-filter syntax. |
| Effect on capture | Excludes packets from being recorded. | Does not remove packets from the capture. |
| Flexibility | Limits what is collected. | Allows different views of existing captured traffic. |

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
| DNS | Resolves domain names and performs other DNS queries. |
| DHCP | Automatically provides IP configuration to clients. |
| HTTP | Transfers web content without transport encryption. |
| TLS | Provides encryption for network communication. |

Wireshark may display additional protocol information when it can identify and decode the relevant traffic.

**Note:** DNS, HTTP and other application protocols may use encrypted or alternative transports. For example, DNS over HTTPS and DNS over TLS do not necessarily appear as ordinary readable DNS messages.

## 10. Analyzing DNS Traffic

DNS translates domain names into IP addresses and supports other types of name-related queries.

Wireshark can help identify DNS queries and responses when the DNS messages are visible in the capture.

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
- Query and response information.
- DNS response code.
- Returned records, if present.

### Important DNS Fields

| Field | Description |
|---|---|
| Transaction ID | Helps match a DNS response with its query. |
| Queries | Contains the requested domain name and record type. |
| Answers | Contains returned DNS records, if available. |
| Response Code | Indicates the result of the DNS request. |
| Query/Response | Identifies whether the message is a query or response. |

A successful DNS response generally indicates that the resolver returned a response. It does not guarantee that the website itself is reachable.

**Important:** If DNS traffic is encrypted, a normal `dns` display filter may not reveal the DNS message contents. The capture may instead show the encrypted transport, such as HTTPS or TLS.

## 11. Analyzing ICMP Traffic

ICMP is commonly used for network diagnostics and error reporting.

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

| ICMP Message | Description |
|---|---|
| Echo Request | Sent by the source device to test reachability. |
| Echo Reply | Returned in response to an Echo Request. |
| Destination Unreachable | Indicates that a destination, network or service cannot be reached. |
| Time Exceeded | Indicates that a packet's TTL expired during forwarding. |

### Communication Flow

```text
PC                         Destination
 |                               |
 |------ Echo Request ---------->|
 |                               |
 |<----- Echo Reply -------------|
 |                               |
```

If Echo Requests are visible but Echo Replies are missing, investigate:

- Destination availability.
- Routing and return path.
- Firewall or security filtering.
- Network connectivity.
- Whether the destination is configured to respond to ICMP.

For IPv6 ICMP traffic, use:

```wireshark
icmpv6
```

**Important:** Missing Echo Replies do not automatically prove packet loss on a physical network link. ICMP traffic may be filtered or rate-limited.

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

To investigate duplicate acknowledgements:

```wireshark
tcp.analysis.duplicate_ack
```

### 12.1 Understanding Important TCP Events

| TCP Event | Meaning |
|---|---|
| SYN | A device is attempting to establish a TCP connection. |
| SYN-ACK | The receiving device acknowledges the SYN and responds with its own SYN. |
| ACK | Acknowledges received TCP data or connection information. |
| RST | Resets a TCP connection. |
| FIN | Indicates that an endpoint is closing its TCP connection. |
| Retransmission | TCP data is transmitted again when an acknowledgement is not received as expected. |
| Duplicate ACK | An acknowledgement repeats the same expected sequence information. |

### 12.2 Understanding TCP Retransmissions

A TCP retransmission may indicate:

- Packet loss.
- Network congestion.
- Delayed acknowledgements.
- Network path problems.
- Receiver or sender performance issues.

A retransmission does not automatically prove that a physical network link is faulty.

Wireshark identifies retransmissions using packet sequence and acknowledgement information. Capture gaps, asymmetric visibility and offloading features can also affect packet-analysis results.

### 12.3 Understanding TCP Connection Problems

If repeated SYN packets are visible without a corresponding SYN-ACK, possible causes include:

- The destination server is unavailable.
- The destination port is not responding.
- A firewall is filtering traffic.
- A routing problem exists.
- The return path is unavailable.

If a TCP RST is received, investigate why the connection was reset. It may be caused by an application, operating system or network security device.

**Important:** A successful TCP handshake confirms that the connection was established at the transport layer. It does not guarantee that the application will work correctly.

## 13. Following a Network Conversation

Wireshark provides a feature called **Follow Stream**.

It helps reconstruct communication between endpoints.

For TCP:

1. Select a TCP packet.
2. Right-click the packet.
3. Select **Follow**.
4. Select **TCP Stream**.

Wireshark displays the related TCP conversation.

Other available stream views may include UDP and TLS, depending on the selected packet and protocol.

### Why Is Follow Stream Useful?

- Understand communication between applications.
- Examine request and response sequences.
- Identify readable application data.
- Investigate unexpected communication behaviour.

**Security note:** Stream data may contain sensitive information. Encrypted traffic cannot normally be read as plaintext without appropriate decryption information. Do not inspect or share traffic without proper authorization.

## 14. Basic Troubleshooting Scenarios

### Scenario 1: DNS Resolution Problem

**Problem:** A user cannot access a website using its domain name.

Investigation:

1. Start packet capture.
2. Run `nslookup example.com`.
3. Apply the `dns` display filter.
4. Inspect the DNS query and response.
5. Check whether the resolver returns an error, an empty answer or no visible response.

Possible causes:

- Incorrect DNS configuration.
- DNS server unavailable.
- Firewall blocking DNS traffic.
- Domain resolution failure.
- Encrypted DNS traffic not visible as ordinary DNS messages.

### Scenario 2: TCP Connection Failure

**Problem:** An application cannot connect to a remote server.

Investigation:

1. Capture the relevant traffic.
2. Apply the `tcp` display filter.
3. Identify the destination address and port.
4. Inspect SYN, SYN-ACK and ACK packets.
5. Check for retransmissions, duplicate acknowledgements or TCP resets.

Possible causes:

- Server unavailable.
- Destination port not listening.
- Firewall filtering traffic.
- Routing or connectivity issue.
- Return-path problem.

### Scenario 3: High Network Delay

**Problem:** An application responds slowly.

Investigation:

1. Capture the relevant traffic.
2. Identify the communication endpoints.
3. Inspect TCP retransmissions and acknowledgements.
4. Review packet timestamps and response intervals.
5. Compare request and response behaviour.

Possible causes:

- Network congestion.
- Packet loss.
- Server-side processing delay.
- Network path problems.
- Application performance issues.

**Note:** Packet capture provides evidence for investigation, but additional tests may be required to identify the exact cause. A long gap between packets does not automatically identify which device or network segment caused the delay.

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
- Capture timestamp.

**Step 6: Inspect Packet Details**

Select an Echo Request packet and expand:

- Frame.
- Ethernet II.
- Internet Protocol Version 4.
- Internet Control Message Protocol.

Observe the source and destination addresses and the ICMP message type.

**Step 7: Stop Capture**

Click the red Stop button.

**Step 8: Save Capture File**

Go to:

File → Save As

Save your file as:

```text
Lab-01-ICMP-Packet-Capture.pcapng
```

### Expected Result

You should be able to identify the ICMP packets generated by your ping command, provided the traffic is visible on the selected interface.

You should also understand the difference between the captured frame information and the decoded ICMP information.

## 16. Additional Practical Lab: DNS Packet Analysis

### Objective

Observe DNS queries and responses using Wireshark.

### Lab Procedure

**Step 1:** Start a packet capture on your active network interface.

**Step 2:** Open Command Prompt.

**Step 3:** Run:

```cmd
nslookup example.com
```

**Step 4:** Apply the display filter:

```wireshark
dns
```

**Step 5:** Inspect:

- DNS query name.
- Query type.
- DNS server address.
- DNS response code.
- Returned IP address, if present.

**Step 6:** Stop the capture and save it as:

```text
Lab-02-DNS-Packet-Analysis.pcapng
```

### Expected Result

You should be able to identify the DNS query and its corresponding response when ordinary DNS traffic is visible in the capture.

If no DNS packets appear, investigate whether the query used a different interface, a cached result, or an encrypted DNS transport.

## 17. Important Security and Privacy Considerations

Network captures may contain sensitive information.

Always follow these practices:

- Capture only traffic you are authorized to inspect.
- Do not capture traffic from networks without permission.
- Protect packet capture files.
- Avoid sharing captures containing private information.
- Use secure protocols such as HTTPS instead of unencrypted HTTP.
- Be careful when analyzing authentication or application data.
- Restrict access to saved capture files.
- Remove sensitive information before sharing packet captures.
- Follow organizational security policies.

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
3. What is the difference between a packet and an Ethernet frame?
4. What is the purpose of Npcap on Windows?
5. What information is displayed in the Packet List pane?
6. What is the difference between capture filters and display filters?
7. Which display filter shows ICMP traffic?
8. Which display filter shows DNS traffic?
9. What are the three steps of the TCP three-way handshake?
10. What does a TCP retransmission indicate?
11. Why might Wireshark not capture traffic exchanged between two other devices on a switched network?
12. What is the purpose of Follow TCP Stream?
13. Why should packet capture files be protected?
14. Can Wireshark automatically decrypt all HTTPS traffic?

## 20. Quick Revision

- Wireshark is a network protocol analyzer.
- Packet analysis helps understand network communication.
- Wireshark captures traffic from selected network interfaces.
- A packet and an Ethernet frame represent different networking-layer data units.
- Capture filters determine which packets are recorded.
- Display filters determine which captured packets are displayed.
- DNS filters help investigate visible DNS queries and responses.
- ICMP filters help inspect diagnostic traffic.
- TCP analysis helps investigate connection behaviour.
- Retransmissions can indicate communication problems but do not prove a physical link failure.
- Follow Stream helps examine a communication conversation.
- Network captures must be handled securely and with authorization.

## 21. Previous and Next Lessons

**Previous Lesson:** [07 – Route and Routing Table Management](07-Route-Routing-Table-Management.md)

