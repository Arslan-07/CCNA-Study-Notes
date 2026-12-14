
# Lesson 12: Network Performance Metrics — Bandwidth, Throughput, Latency, Jitter and Packet Loss

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define bandwidth and throughput.
- Understand the difference between bandwidth and actual data transfer speed.
- Explain latency and its impact on network communication.
- Define jitter and understand why it matters for real-time applications.
- Explain packet loss and its common causes.
- Identify common tools and commands used to examine network performance.
- Understand how these metrics affect real-world network services.

---

## 2. What Are Network Performance Metrics?

Network performance metrics are measurements used to evaluate how effectively a network transfers data.

They help network engineers identify performance problems, troubleshoot connectivity issues, and maintain reliable network services.

Five important network performance metrics are:

1. Bandwidth
2. Throughput
3. Latency
4. Jitter
5. Packet Loss

---

## 3. Bandwidth

Bandwidth is the maximum data-carrying capacity of a network connection or communication link under specified conditions.

It is commonly measured in bits per second (bps).

### Common Units

| Unit | Meaning |
|---|---|
| bps | Bits per second |
| Kbps | Kilobits per second |
| Mbps | Megabits per second |
| Gbps | Gigabits per second |
| Tbps | Terabits per second |

### Example

Suppose an organization has an Internet connection with a capacity of 100 Mbps.

This means the connection has a nominal bandwidth of 100 megabits per second.

It does not guarantee that every application will continuously transfer data at 100 Mbps.

### Real-World Example

Think of bandwidth as the width of a highway.

- A wider highway can carry more vehicles at the same time.
- A narrower highway has less carrying capacity.

Similarly, a higher-bandwidth connection can carry more data per second under suitable conditions.

---

## 4. Throughput

Throughput is the actual rate at which data is successfully transferred over a network during a particular period.

It is commonly measured in bits per second.

Throughput can be lower than the available bandwidth because of:

- Network congestion.
- Protocol overhead.
- Packet retransmissions.
- Hardware limitations.
- Server or application limitations.
- Wireless interference.

### Example

Suppose:

- Available link bandwidth = 100 Mbps.
- Actual measured data transfer rate = 75 Mbps.

The measured throughput is 75 Mbps.

### Important Difference

Bandwidth describes the available capacity of a connection.

Throughput describes the actual data transfer rate achieved.

### Real-World Example

A highway may have the capacity to carry 100 vehicles per minute, but traffic conditions may allow only 70 vehicles per minute to pass.

The highway capacity represents bandwidth, while the actual traffic flow represents throughput.

---

## 5. Latency

Latency is the time taken for data to travel from a source to a destination.

It is commonly measured in milliseconds (ms).

Latency is especially important for applications that require quick responses.

Examples include:

- Online gaming.
- Video calls.
- Voice over IP (VoIP).
- Remote desktop sessions.
- Real-time monitoring.

### Example

Suppose a computer sends a packet to a server and receives a response.

If the round-trip time is 40 ms, the packet took approximately 40 milliseconds to travel to the destination and for the response to return.

### Types of Delay

Network delay can include several components:

1. **Processing delay:** Time required for a device to examine and process a packet.
2. **Queuing delay:** Time a packet waits in a queue before transmission.
3. **Transmission delay:** Time required to place all packet bits onto the communication link.
4. **Propagation delay:** Time required for the signal to travel through the physical medium.

### Real-World Example

Imagine calling someone over the Internet.

If you speak and the other person hears your voice after a noticeable delay, high latency may be affecting the conversation.

---

## 6. Jitter

Jitter is the variation in packet delay over time.

In simple words, it means packets do not always arrive after the same amount of time.

### Example

Suppose packets experience these delays:

| Packet | Delay |
|---|---:|
| Packet 1 | 20 ms |
| Packet 2 | 22 ms |
| Packet 3 | 45 ms |
| Packet 4 | 21 ms |

The packet delays are inconsistent.

This variation is called jitter.

### Why Is Jitter Important?

High jitter can affect real-time applications such as:

- Voice calls.
- Video conferencing.
- Online gaming.
- Live streaming.

It may cause:

- Distorted or interrupted audio.
- Video freezing.
- Delayed communication.
- Uneven playback.

### Jitter Buffer

Some real-time applications use a jitter buffer.

A jitter buffer temporarily stores incoming packets and helps play them in a more consistent sequence and timing.

However, buffering can add delay.

---

## 7. Packet Loss

Packet loss occurs when one or more packets fail to reach their intended destination.

Packets may be dropped because of:

- Network congestion.
- Faulty cables or interfaces.
- Wireless interference.
- Hardware problems.
- Configuration errors.
- Routing problems.
- Overloaded network devices.

### Example

Suppose a device sends 100 packets to another device.

If 2 packets do not reach the destination, the observed packet loss is:

Packet Loss Percentage = (Lost Packets / Total Packets Sent) × 100

= (2 / 100) × 100

= 2%

### Why Is Packet Loss Important?

Packet loss can cause:

- Slow file transfers.
- Interrupted voice calls.
- Video quality problems.
- Retransmissions in TCP communication.
- Unstable application performance.

TCP can retransmit missing data when required, while real-time UDP applications may not retransmit lost packets automatically.

---

## 8. Comparison of Network Performance Metrics

| Metric | Meaning | Common Unit | Main Concern |
|---|---|---|---|
| Bandwidth | Maximum link capacity | bps, Mbps, Gbps | Available capacity |
| Throughput | Actual successful transfer rate | bps, Mbps, Gbps | Real data transfer |
| Latency | Time taken for data to travel | ms | Delay |
| Jitter | Variation in packet delay | ms | Delay consistency |
| Packet Loss | Percentage of packets lost | % | Delivery reliability |

---

## 9. How These Metrics Affect Real-World Applications

### Web Browsing

- Bandwidth supports downloading website content.
- Throughput affects actual download performance.
- Latency affects how quickly a website responds.
- Packet loss may cause retransmissions and slower loading.

### Video Conferencing

- Bandwidth supports audio and video streams.
- Throughput affects actual media quality.
- Latency causes conversation delays.
- Jitter can make audio and video inconsistent.
- Packet loss may cause missing audio or video information.

### Online Gaming

- Latency affects how quickly actions are reflected in the game.
- Jitter causes inconsistent response times.
- Packet loss can cause missing updates or interruptions.
- Bandwidth is important, but high bandwidth alone does not guarantee a good gaming experience.

### File Transfers

- Bandwidth provides the potential transfer capacity.
- Throughput determines the actual transfer rate.
- Packet loss may trigger retransmissions.
- Latency can influence performance, especially when protocols require frequent acknowledgements.

---

## 10. Practical Network Performance Checks

Network engineers use different tools to examine network performance.

### Command 1: Ping

Windows:

```cmd
ping 8.8.8.8
```

Linux:

```bash
ping 8.8.8.8
```

Ping can help check:

- Whether a destination responds to ICMP Echo Requests.
- Round-trip time.
- Packet loss observed during the test.

**Important:** A device may block ICMP traffic. Therefore, a failed ping does not always mean the destination or application is unavailable.

### Command 2: Continuous Ping

Windows:

```cmd
ping -t 8.8.8.8
```

This sends repeated ping requests until manually stopped with `Ctrl + C`.

It can help identify intermittent response problems.

### Command 3: Traceroute

Windows:

```cmd
tracert 8.8.8.8
```

Linux:

```bash
traceroute 8.8.8.8
```

Traceroute helps identify the network path and intermediate routers toward a destination.

Some routers may not respond to traceroute probes, so missing responses do not automatically indicate packet forwarding failure.

### Command 4: Pathping

Windows:

```cmd
pathping 8.8.8.8
```

Pathping combines route discovery with repeated measurements to help examine packet loss along a network path.

### Command 5: Check Interface Statistics

On Cisco IOS devices:

```text
show interfaces
```

This command displays interface information, including:

- Interface status.
- Traffic statistics.
- Input errors.
- Output errors.
- CRC errors.
- Packet counters.

These statistics can help identify possible physical-layer or interface-related problems.

---

## 11. Practical Troubleshooting Examples

### Scenario A: Slow File Download

A user reports that files are downloading slowly.

Possible causes:

- Low available bandwidth.
- Network congestion.
- Low throughput.
- Packet loss.
- Slow remote server.

Useful checks:

```cmd
ping 8.8.8.8
```

Use an appropriate speed test or file-transfer test to measure throughput.

### Scenario B: Poor Voice Call Quality

A user reports that a VoIP call has broken audio.

Possible causes:

- High jitter.
- Packet loss.
- High latency.
- Network congestion.

Useful checks:

- Examine application call statistics.
- Check network interface errors.
- Monitor latency and packet loss.
- Investigate congestion and QoS configuration.

### Scenario C: Unstable Network Connection

A user reports that connectivity works sometimes but fails at other times.

Possible causes:

- Intermittent cable faults.
- Wireless interference.
- Interface errors.
- Congestion.
- Unstable upstream connectivity.

Useful checks:

```cmd
ping -t 8.8.8.8
```

On Cisco IOS:

```text
show interfaces
```

---

## 12. Important Concepts to Remember

- Bandwidth is the available capacity of a connection.
- Throughput is the actual data transfer rate.
- Latency measures delay.
- Jitter measures variation in delay.
- Packet loss measures packets that fail to reach their destination.
- High bandwidth does not automatically mean low latency.
- Low latency does not automatically mean high throughput.
- A good network should provide suitable capacity, consistent performance, and reliable packet delivery.

---

## 13. Knowledge Check

1. What is bandwidth?
2. What is throughput?
3. What is the main difference between bandwidth and throughput?
4. In which unit is latency commonly measured?
5. What is jitter?
6. What is packet loss?
7. Mention three possible causes of packet loss.
8. Why is low latency important for online gaming?
9. Which command can be used to test basic network reachability?
10. Which Cisco IOS command displays interface error statistics?
11. Does high bandwidth always guarantee good video-call quality?
12. What is the purpose of a jitter buffer?

---

## 14. Summary

Network performance metrics help engineers understand the capacity, speed, delay, consistency, and reliability of a network.

- **Bandwidth:** Available data-carrying capacity.
- **Throughput:** Actual successful data transfer rate.
- **Latency:** Time taken for data to travel.
- **Jitter:** Variation in packet delay.
- **Packet Loss:** Packets that fail to reach their destination.

Understanding these metrics is essential for network monitoring, troubleshooting, and maintaining reliable network services.
