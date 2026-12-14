
# Lesson 08 — TCP vs UDP (Deep Understanding, Headers, Ports & Practical Examples)

## 1. Introduction to TCP and UDP

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are Transport Layer protocols.

Their main responsibility is to provide process-to-process communication between applications running on different devices.

For example:
- A web browser communicates with a web server.
- An email application communicates with a mail server.
- A DNS client communicates with a DNS server.

TCP and UDP use port numbers to identify the sending and receiving applications.

## 2. TCP — Transmission Control Protocol

TCP is a connection-oriented and reliable transport protocol.

Before exchanging application data, TCP normally establishes a connection between the communicating devices.

### 2.1 Main Characteristics of TCP

- Connection-oriented communication.
- Reliable data delivery.
- Uses acknowledgements (ACK).
- Retransmits lost data.
- Maintains data order.
- Provides flow control.
- Provides congestion control.
- Uses sequence and acknowledgement numbers.

### 2.2 TCP Three-Way Handshake

The three-way handshake establishes a TCP connection.

**Step 1 — SYN**

The client sends a SYN segment to request a connection.

**Step 2 — SYN-ACK**

The server responds with SYN-ACK to acknowledge the request and synchronize its sequence number.

**Step 3 — ACK**

The client sends ACK to confirm the server's response.

The TCP connection is now established.

```text
Client                         Server
  |                              |
  | -------- SYN --------------> |
  |                              |
  | <------ SYN-ACK ------------ |
  |                              |
  | -------- ACK --------------> |
  |                              |
  |       Connection             |
  |       Established            |
```

### 2.3 TCP Sequence and Acknowledgement Numbers

TCP uses sequence numbers to identify the position of data bytes in a stream.

Acknowledgement numbers tell the sender which byte the receiver expects next.

Example:

Suppose a device sends bytes numbered 1001–1500.

If the receiver successfully receives all these bytes, it may send:

```text
Acknowledgement Number = 1501
```

This means the receiver expects byte 1501 next.

### 2.4 Reliable Data Delivery

TCP provides reliability through:

- Acknowledgements.
- Sequence numbers.
- Retransmission.
- Error detection.
- Ordered delivery.

If TCP detects that data has not been acknowledged, it can retransmit the missing data.

TCP reliability does not mean that the network never loses packets. It means TCP has mechanisms to recover from certain delivery problems.

### 2.5 TCP Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver.

TCP uses a receiver-advertised window to communicate how much additional data the receiver can accept.

Example:

If a receiver advertises a receive window of 8,000 bytes, the sender can use this information to control how much unacknowledged data it sends.

The receive window can change as the receiver's available buffer space changes.

### 2.6 TCP Congestion Control

Congestion control helps prevent excessive traffic from overwhelming the network.

Important concepts include:

- **Congestion Window (cwnd):** Controls how much unacknowledged data TCP can have in transit.
- **Slow Start:** Initially increases the sending rate cautiously, then grows the congestion window rapidly.
- **Congestion Avoidance:** Uses a more gradual increase to reduce the risk of congestion.
- **Fast Retransmit:** Can retransmit a missing segment after receiving duplicate acknowledgements.
- **Fast Recovery:** Helps TCP recover from certain congestion events without always returning to the beginning of slow start.

Flow control protects the receiver, while congestion control protects the network.

### 2.7 TCP Connection Termination

TCP normally uses FIN and ACK flags to close a connection gracefully.

A typical termination sequence involves four segments:

```text
Client                         Server
  |                              |
  | -------- FIN --------------> |
  |                              |
  | <------- ACK --------------- |
  |                              |
  | <------- FIN --------------- |
  |                              |
  | -------- ACK --------------> |
  |                              |
  |       Connection Closed      |
```

FIN indicates that a device has finished sending data.

RST is used to reset a connection immediately rather than closing it gracefully.

The exact number of packets can vary because FIN and ACK may sometimes be combined.

## 3. TCP Header Structure

The TCP header contains control information required for reliable communication.

### 3.1 TCP Header Size

- Minimum header size: 20 bytes.
- Maximum header size: 60 bytes.
- Options and padding can increase the header size.

### 3.2 Important TCP Header Fields

| Field | Purpose |
|---|---|
| Source Port | Identifies the sending application |
| Destination Port | Identifies the receiving application |
| Sequence Number | Identifies the position of data bytes |
| Acknowledgement Number | Identifies the next expected byte |
| Data Offset | Indicates the TCP header length |
| Reserved Bits | Reserved for future use |
| Control Flags | Control connection and data-transfer behavior |
| Window Size | Advertises the receiver's available window |
| Checksum | Detects corruption in the TCP segment |
| Urgent Pointer | Identifies urgent data when URG is set |
| Options | Provides additional TCP capabilities |

### 3.3 TCP Control Flags

TCP uses nine control bits:

| Flag | Full Name | Purpose |
|---|---|---|
| SYN | Synchronize | Establishes a connection |
| ACK | Acknowledgement | Acknowledges received data |
| FIN | Finish | Gracefully closes a connection |
| RST | Reset | Resets a connection |
| PSH | Push | Requests prompt delivery to the application |
| URG | Urgent | Indicates that the urgent pointer is meaningful |
| ECE | ECN-Echo | Supports Explicit Congestion Notification |
| CWR | Congestion Window Reduced | Indicates congestion-window reduction |
| NS | Nonce Sum | An additional ECN-related control bit |

### 3.4 TCP Options

TCP options provide additional capabilities.

Important examples:

- **MSS (Maximum Segment Size):** Specifies the maximum TCP data size a receiver is willing to accept in a segment.
- **Window Scaling:** Allows larger receive windows.
- **SACK (Selective Acknowledgement):** Helps identify specific blocks of received data.
- **Timestamp:** Supports timing measurements and helps with certain sequence-number protection mechanisms.

### 3.5 TCP Checksum

The TCP checksum helps detect corruption in TCP data.

It covers:
- TCP header.
- TCP data.
- An IP pseudo-header.

The checksum provides error detection, not encryption or data confidentiality.

## 4. UDP — User Datagram Protocol

UDP is a connectionless transport protocol.

Unlike TCP, UDP does not establish a connection through a handshake before sending data.

It sends independent datagrams with a small header.

### 4.1 Main Characteristics of UDP

- Connectionless communication.
- No built-in delivery acknowledgement.
- No built-in retransmission.
- No guaranteed ordering.
- No built-in flow control.
- No built-in congestion control equivalent to TCP.
- Low header overhead.
- Useful for applications that need low delay or manage reliability themselves.

UDP does not guarantee that data will arrive. An application can implement its own reliability mechanisms when required.

### 4.2 UDP Header Structure

The UDP header has a fixed size of 8 bytes.

| Field | Size | Purpose |
|---|---:|---|
| Source Port | 16 bits | Identifies the sending application |
| Destination Port | 16 bits | Identifies the receiving application |
| Length | 16 bits | Specifies UDP header and data length |
| Checksum | 16 bits | Detects errors in the UDP datagram |

### 4.3 UDP Checksum

The UDP checksum helps detect corruption in the UDP header and data.

- In IPv4, the UDP checksum is optional.
- In IPv6, the UDP checksum is mandatory in normal operation, with limited exceptions.

### 4.4 What Happens if a UDP Datagram Is Lost?

UDP itself does not retransmit lost datagrams.

For example:

If a voice packet is lost during a live call, UDP does not automatically resend it.

The application may tolerate the loss or implement its own recovery mechanism.

## 5. TCP vs UDP — Complete Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Built-in reliability mechanisms | No built-in delivery guarantee |
| Acknowledgement | Yes | No |
| Retransmission | Yes | No built-in retransmission |
| Data Ordering | Maintains ordered byte stream | No ordering guarantee |
| Flow Control | Yes | No built-in flow control |
| Congestion Control | Yes | No built-in TCP-style congestion control |
| Header Size | 20–60 bytes | 8 bytes |
| Communication | Byte stream | Datagram-based |
| Overhead | Higher | Lower |
| Common Uses | Web, SSH, file transfer | DNS, DHCP, real-time applications |

Neither protocol is universally better. The correct choice depends on application requirements.

## 6. Understanding Port Numbers

A port number identifies a particular application or service on a device.

IP addresses identify network interfaces or hosts, while port numbers help identify the application endpoint.

### 6.1 Port Number Range

TCP and UDP use 16-bit port numbers.

The range is 0–65535.

IANA divides port numbers into three ranges:

| Range | Category | Description |
|---|---|---|
| 0–1023 | Well-Known Ports | Common standard services |
| 1024–49151 | Registered Ports | Registered application services |
| 49152–65535 | Dynamic/Private Ports | Commonly used for temporary client ports |

### 6.2 Common Network Ports

| Port | Protocol | Service |
|---:|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67 | UDP | DHCP Server |
| 68 | UDP | DHCP Client |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 443 | TCP | HTTPS |
| 443 | UDP | HTTP/3 over QUIC |

A service can use different transport protocols depending on its design. DNS, for example, uses both UDP and TCP.

### 6.3 Source Port and Destination Port

When a client communicates with a server:

- Source port identifies the client's application endpoint.
- Destination port identifies the server service.

Example:

```text
Client IP:       192.168.1.10
Client Port:     51520

Server IP:       93.184.216.34
Server Port:     443

Protocol:        TCP
```

The client uses a temporary source port, while the server listens on port 443.

### 6.4 What Is a Socket?

A socket is a communication endpoint used by an application.

A TCP connection is commonly identified by four values:

1. Source IP address.
2. Source port.
3. Destination IP address.
4. Destination port.

The transport protocol is also relevant when distinguishing connections.

TCP and UDP have separate port namespaces. The same numerical port can be used independently by TCP and UDP.

## 7. Real-World TCP and UDP Applications

### 7.1 Web Browsing

Traditional HTTPS commonly uses TCP port 443 with TLS encryption.

However, HTTP/3 uses QUIC over UDP, normally on UDP port 443.

### 7.2 DNS

DNS commonly uses UDP port 53 for standard queries.

DNS can also use TCP port 53, including for some large responses and zone transfers.

### 7.3 SSH

SSH uses TCP port 22.

It provides secure remote command-line access to network devices and servers.

### 7.4 DHCP

DHCP uses UDP ports 67 and 68.

- Server: UDP 67.
- Client: UDP 68.

DHCP helps devices obtain IP configuration automatically.

### 7.5 VoIP and Video Communication

Real-time voice and video applications commonly use UDP because low delay is important.

Some applications implement their own recovery, buffering, or congestion-management mechanisms.

### 7.6 QUIC and HTTP/3

QUIC is a modern transport protocol built on top of UDP.

It provides capabilities such as:

- Reliable data delivery.
- Connection establishment.
- Stream multiplexing.
- Congestion control.
- Integrated security using TLS 1.3.

HTTP/3 uses QUIC instead of traditional TCP transport.

This demonstrates that UDP can support advanced reliable communication when the application or transport protocol adds those mechanisms.

## 8. Practical — Inspect TCP and UDP Connections in Windows

These commands help a Network Engineer investigate active network endpoints and connections.

### 8.1 Display Active Connections

```powershell
netstat -ano
```

Displays:
- Local addresses.
- Local ports.
- Remote addresses.
- Remote ports.
- Connection states.
- Process IDs (PIDs).

### 8.2 Identify the Application Using a Connection

```powershell
netstat -abno
```

Displays executable information along with network connections.

Run PowerShell or Command Prompt as Administrator when necessary.

### 8.3 Display TCP Connections Using PowerShell

```powershell
Get-NetTCPConnection
```

Displays active TCP connection information.

### 8.4 Display UDP Endpoints

```powershell
Get-NetUDPEndpoint
```

Displays local UDP endpoints.

Note: UDP does not establish TCP-style connections, so this command does not show remote UDP peers in the same way as TCP connection listings.

### 8.5 Identify a Process Using Its PID

```powershell
tasklist /FI "PID eq 1234"
```

Replace `1234` with the PID found in the network command output.

### 8.6 Test a TCP Port

```powershell
Test-NetConnection google.com -Port 443
```

This checks TCP connectivity to the destination on port 443.

Important: `Test-NetConnection` with `-Port` tests TCP, not UDP.

### 8.7 Practical Documentation

Record your findings:

| Item | Observation |
|---|---|
| Local IP Address | |
| Local Port | |
| Remote IP Address | |
| Remote Port | |
| Protocol | |
| Connection State | |
| Process ID | |
| Application Name | |

## 9. TCP and UDP Troubleshooting

### 9.1 Connection Refused

Possible causes:
- Destination device is reachable, but no service is listening on the requested TCP port.
- Service is stopped.
- Firewall or security software actively rejects the connection.

Investigation:

```powershell
Test-NetConnection 192.168.1.20 -Port 443
```

### 9.2 Connection Timeout

Possible causes:
- Destination is unreachable.
- Firewall silently drops traffic.
- Routing problem.
- Server is not responding.

A timeout alone does not identify the exact cause.

### 9.3 DNS Not Responding

Possible causes:
- Incorrect DNS server.
- DNS service unavailable.
- UDP or TCP port 53 blocked.
- Network connectivity problem.

Useful command:

```powershell
nslookup google.com
```

### 9.4 UDP Application Not Responding

Possible causes:
- Incorrect destination port.
- UDP traffic blocked by a firewall.
- Application service unavailable.
- Incorrect IP configuration.
- Application-specific response or timeout issue.

Remember: UDP does not provide a built-in connection handshake, so the absence of a response does not automatically identify where the problem exists.

## 10. Important Concepts for Network Engineers

A Network Engineer should understand:

1. Why TCP establishes a connection before normal data transfer.
2. How the three-way handshake works.
3. How sequence and acknowledgement numbers support reliable delivery.
4. The difference between flow control and congestion control.
5. How TCP header flags control communication.
6. Why UDP has a smaller header.
7. Why some applications prefer UDP.
8. How port numbers identify services.
9. How to identify active TCP connections and UDP endpoints.
10. How to investigate blocked or unavailable ports.

## 11. Quick Revision

- TCP is connection-oriented.
- UDP is connectionless.
- TCP supports reliable, ordered byte-stream delivery.
- UDP does not provide built-in delivery or ordering guarantees.
- TCP uses a minimum 20-byte header.
- UDP uses an 8-byte header.
- TCP establishes connections using SYN, SYN-ACK and ACK.
- FIN is used for graceful TCP connection termination.
- RST resets a TCP connection.
- TCP uses flow control and congestion control.
- Port numbers identify application endpoints.
- DNS commonly uses UDP and TCP port 53.
- HTTPS commonly uses TCP port 443.
- HTTP/3 uses QUIC over UDP port 443.
- `netstat -ano` displays network connections and PIDs.
- `Get-NetTCPConnection` displays TCP connections.
- `Get-NetUDPEndpoint` displays local UDP endpoints.
