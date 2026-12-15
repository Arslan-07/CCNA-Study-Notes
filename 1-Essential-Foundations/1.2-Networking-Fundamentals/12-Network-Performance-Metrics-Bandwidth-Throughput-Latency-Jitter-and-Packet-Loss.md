
# LESSON 12 — Network Performance Metrics: Bandwidth, Throughput, Latency, Jitter and Packet Loss

**Section:** Networking-Fundamentals

---

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define bandwidth and throughput.
- Differentiate between available capacity and actual data transfer rate.
- Explain latency and round-trip time (RTT).
- Understand processing, queuing, transmission and propagation delays.
- Define jitter and understand its impact on real-time applications.
- Calculate packet loss percentage.
- Identify common causes of network performance degradation.
- Use basic network tools and Cisco IOS commands to investigate performance.
- Interpret common performance symptoms and identify suitable troubleshooting steps.

---

## 2. What Are Network Performance Metrics?

**Network performance metrics** are measurements used to evaluate how effectively a network transfers data and delivers services.

They help network engineers:

- Measure network capacity and utilization.
- Identify congestion and performance bottlenecks.
- Investigate delay and inconsistent communication.
- Detect packet loss and interface problems.
- Maintain reliable network services.
- Evaluate whether network performance meets application requirements.

Five important network performance metrics are:

1. Bandwidth
2. Throughput
3. Latency
4. Jitter
5. Packet Loss

These metrics are related, but they measure different aspects of network performance.

---

## 3. Bandwidth

**Bandwidth** describes the data-carrying capacity of a communication link.

In digital networking, it is commonly expressed as a bit rate, such as bits per second (bps).

The configured or advertised link rate represents a nominal capacity. Actual usable application performance can be lower because of protocol overhead, congestion and other limitations.

### 3.1 Common Units

| Unit | Meaning |
|---|---|
| bps | Bits per second |
| Kbps | Kilobits per second |
| Mbps | Megabits per second |
| Gbps | Gigabits per second |
| Tbps | Terabits per second |

**Important:** Networking speeds are normally expressed in bits per second, while file sizes are commonly displayed in bytes.

- 1 byte = 8 bits.
- 100 Mbps is theoretically equivalent to 12.5 MB/s before protocol overhead and other limitations.

### 3.2 Example

Suppose an organization has an Internet connection with a nominal capacity of 100 Mbps.

This means the connection is designed to carry data at a rate of up to 100 megabits per second under suitable conditions.

It does not guarantee that every application will continuously transfer data at 100 Mbps.

### 3.3 Real-World Example

Think of bandwidth as the capacity of a highway.

- A wider highway can carry more vehicles at the same time.
- A narrower highway has less carrying capacity.

Similarly, a higher-bandwidth connection can carry more data per second under suitable conditions.

### 3.4 Bandwidth vs Utilization

Bandwidth represents capacity, while utilization describes how much of that capacity is currently being used.

Example:

- Link capacity: 100 Mbps.
- Current traffic rate: 60 Mbps.
- Approximate utilization: 60%.

A heavily utilized link may experience queuing and increased delay, depending on traffic patterns and network design.

---

## 4. Throughput

**Throughput** is the actual rate at which data is successfully transferred over a network during a particular period.

It is commonly measured in bits per second.

Throughput may be lower than the available link capacity because of:

- Network congestion.
- Protocol overhead.
- Packet retransmissions.
- Hardware limitations.
- Server or application limitations.
- Wireless interference.
- Traffic shaping or rate limiting.

### 4.1 Example

Suppose:

- Available link capacity = 100 Mbps.
- Measured throughput = 75 Mbps.

The measured throughput is 75 Mbps.

This means the observed data transfer rate is lower than the nominal link capacity.

### 4.2 Bandwidth vs Throughput

| Bandwidth | Throughput |
|---|---|
| Describes link capacity | Describes actual data transfer rate |
| Represents potential capacity | Represents achieved performance |
| Commonly specified by link or service rate | Measured during actual traffic transfer |
| Does not guarantee application speed | Reflects the observed transfer result |

### 4.3 Goodput

**Goodput** is the rate of useful application data delivered to the destination.

Unlike raw throughput, goodput excludes protocol overhead and retransmitted data.

For example:

- A connection may carry 80 Mbps of total traffic.
- Some of that traffic may contain headers, acknowledgements or retransmissions.
- The useful application data delivered may be 72 Mbps.

In this example:

- Throughput = 80 Mbps.
- Goodput = 72 Mbps.

Goodput helps evaluate how much useful data an application actually receives.

### 4.4 Real-World Example

A highway may have the capacity to carry 100 vehicles per minute, but traffic conditions may allow only 70 vehicles per minute to pass.

- Highway capacity represents bandwidth.
- Actual traffic flow represents throughput.

---

## 5. Latency

**Latency** is the time delay associated with data travelling from one point to another in a network.

It is commonly measured in milliseconds (ms).

Latency is especially important for applications that require quick responses.

Examples include:

- Online gaming.
- Video calls.
- Voice over IP (VoIP).
- Remote desktop sessions.
- Real-time monitoring.
- Interactive cloud applications.

### 5.1 Round-Trip Time (RTT)

**Round-Trip Time (RTT)** is the total time taken for a packet or request to travel to a destination and for a response to return.

For example:

- A computer sends an ICMP Echo Request.
- The destination returns an ICMP Echo Reply.
- The measured round-trip time is 40 ms.

This means the observed RTT is approximately 40 milliseconds.

**Important:** RTT is not the same as one-way latency. It includes the forward and return paths, which may have different delays.

### 5.2 Components of Network Delay

Network delay can include four main components:

#### A. Processing Delay

The time required for a network device to examine and process a packet.

Examples:

- Checking packet headers.
- Performing routing lookups.
- Applying forwarding policies.

#### B. Queuing Delay

The time a packet waits in a queue before it can be transmitted.

Queuing delay can increase when a network interface receives more traffic than it can transmit immediately.

#### C. Transmission Delay

The time required to place all packet bits onto a communication link.

It depends on:

- Packet size.
- Link transmission rate.

A simplified formula is:

\[
\text{Transmission Delay} =
\frac{\text{Packet Size in Bits}}{\text{Link Rate in bps}}
\]

Example:

A 12,000-bit packet transmitted over a 1 Mbps link:

\[
\frac{12,000}{1,000,000}=0.012\text{ seconds}
\]

Transmission delay = 12 milliseconds.

#### D. Propagation Delay

The time required for a signal to travel through the physical medium from one point to another.

It depends on:

- Physical distance.
- Signal propagation speed.
- Transmission medium.

### 5.3 Real-World Example

Imagine calling someone over the Internet.

If you speak and the other person hears your voice after a noticeable delay, high latency may be affecting the conversation.

### 5.4 Latency Is Not the Same as Bandwidth

A high-bandwidth connection can still have high latency.

For example, a connection may support 1 Gbps but have a long physical path to a remote destination.

Similarly, a connection with low latency may still have limited bandwidth.

---

## 6. Jitter

**Jitter** is the variation in packet delay over time.

In simple words, packets do not always experience the same amount of delay.

### 6.1 Example

Suppose packets experience these delays:

| Packet | Observed Delay |
|---|---:|
| Packet 1 | 20 ms |
| Packet 2 | 22 ms |
| Packet 3 | 45 ms |
| Packet 4 | 21 ms |

The packet delays are inconsistent.

This variation is called jitter.

### 6.2 Why Is Jitter Important?

High jitter can affect real-time applications such as:

- Voice calls.
- Video conferencing.
- Online gaming.
- Live streaming.
- Interactive communication systems.

It may cause:

- Distorted or interrupted audio.
- Video freezing.
- Delayed communication.
- Uneven playback.

### 6.3 Common Causes of Jitter

- Network congestion.
- Variable queuing delay.
- Wireless interference.
- Traffic bursts.
- Route changes.
- Inconsistent network processing.

### 6.4 Jitter Buffer

Some real-time applications use a **jitter buffer**.

A jitter buffer temporarily stores incoming packets and helps deliver media at a more consistent timing.

However, buffering can add delay.

A buffer that is too small may not absorb enough variation, while a buffer that is too large may increase conversational delay.

**Important:** Jitter is not simply the average latency. It measures variation in delay.

---

## 7. Packet Loss

**Packet loss** occurs when one or more transmitted packets fail to reach their intended destination.

Packets may be dropped because of:

- Network congestion.
- Faulty cables or interfaces.
- Wireless interference.
- Hardware problems.
- Configuration errors.
- Routing problems.
- Overloaded network devices.
- Physical-layer transmission errors.

### 7.1 Packet Loss Calculation

The packet loss percentage can be calculated using:

\[
\text{Packet Loss \%} =
\frac{\text{Lost Packets}}{\text{Total Packets Sent}}
\times 100
\]

### Example

Suppose a device sends 100 packets.

- Total packets sent = 100.
- Packets lost = 2.

\[
\frac{2}{100}\times100=2\%
\]

Observed packet loss = 2%.

### 7.2 Why Is Packet Loss Important?

Packet loss can cause:

- Slow file transfers.
- Interrupted voice calls.
- Video quality problems.
- Retransmissions in TCP communication.
- Unstable application performance.

### 7.3 TCP vs UDP and Packet Loss

TCP can detect missing data and retransmit it when required.

This improves reliable data delivery but can add delay and reduce effective throughput.

UDP does not automatically retransmit lost packets.

Real-time applications using UDP may tolerate some loss rather than waiting for retransmission, depending on the application's design.

**Important:** UDP itself does not guarantee delivery, ordering or retransmission. Applications may implement their own recovery mechanisms.

### 7.4 Packet Loss Does Not Always Mean a Link Is Broken

A destination or intermediate router may limit or deprioritize ICMP responses.

Therefore, packet loss reported by `ping` does not always prove that application traffic is being dropped.

Compare multiple tests and examine interface counters and application behavior before identifying the root cause.

---

## 8. Comparison of Network Performance Metrics

| Metric | Meaning | Common Unit | Main Concern |
|---|---|---|---|
| Bandwidth | Available link capacity | bps, Mbps, Gbps | Capacity |
| Throughput | Actual data transfer rate | bps, Mbps, Gbps | Achieved transfer |
| Goodput | Useful application data delivered per second | bps, Mbps, Gbps | Useful data |
| Latency | Time delay | ms | Responsiveness |
| Jitter | Variation in packet delay | ms | Consistency |
| Packet Loss | Percentage of packets lost | % | Delivery reliability |

### Quick Difference

- **Bandwidth:** How much capacity is available?
- **Throughput:** How much data is actually transferred?
- **Goodput:** How much useful application data is delivered?
- **Latency:** How long does communication take?
- **Jitter:** How much does the delay vary?
- **Packet Loss:** How many packets fail to reach the destination?

---

## 9. How These Metrics Affect Real-World Applications

### 9.1 Web Browsing

- Bandwidth supports downloading website content.
- Throughput affects actual download performance.
- Latency affects how quickly requests receive responses.
- Packet loss may cause retransmissions and slower loading.

### 9.2 Video Conferencing

- Bandwidth supports audio and video streams.
- Throughput affects the available media transfer rate.
- Latency causes conversation delays.
- Jitter can make audio and video inconsistent.
- Packet loss may cause missing audio or video information.

### 9.3 Online Gaming

- Latency affects how quickly actions are reflected in the game.
- Jitter causes inconsistent response times.
- Packet loss can cause missing updates or interruptions.
- Bandwidth is important, but high bandwidth alone does not guarantee a good gaming experience.

### 9.4 File Transfers

- Bandwidth provides potential transfer capacity.
- Throughput determines the actual transfer rate.
- Goodput measures useful delivered file data.
- Packet loss may trigger retransmissions.
- Latency can influence performance, especially when protocols require frequent acknowledgements.

---

## 10. Practical Network Performance Checks

Network engineers use different tools to examine performance.

No single command measures every performance metric. Use multiple sources of evidence.

### 10.1 Ping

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

Example output:

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 20ms, Maximum = 25ms, Average = 22ms
```

This indicates that all four probes received replies and the observed average RTT was 22 ms.

**Important:**

- Ping measures RTT, not one-way latency.
- A device may block or rate-limit ICMP traffic.
- A failed ping does not always mean the destination or application is unavailable.
- A short ping test is only a sample of network behavior.

### 10.2 Continuous Ping

Windows:

```cmd
ping -t 8.8.8.8
```

This sends repeated ping requests until manually stopped with `Ctrl + C`.

It can help identify intermittent response problems.

### 10.3 Traceroute

Windows:

```cmd
tracert 8.8.8.8
```

Linux:

```bash
traceroute 8.8.8.8
```

Traceroute helps identify the network path and intermediate routers towards a destination.

It can help investigate:

- Unexpected routing paths.
- Changes in path behavior.
- Possible delay at particular hops.

**Important:** Some routers do not respond to traceroute probes or treat them with low priority. Missing responses do not automatically indicate packet-forwarding failure.

### 10.4 Pathping

Windows:

```cmd
pathping 8.8.8.8
```

Pathping combines route discovery with repeated measurements to help examine packet loss and delay along a network path.

Intermediate-hop results must be interpreted carefully because routers may limit diagnostic responses without dropping normal transit traffic.

### 10.5 Check Interface Statistics on Cisco IOS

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
- Queue and drop information where supported.

These statistics can help identify possible physical-layer, interface or congestion-related problems.

### Useful Cisco IOS Checks

```text
show interfaces gigabitEthernet 0/0
```

Displays detailed information about a specific interface.

```text
show interfaces counters errors
```

Displays interface error counters on platforms that support this command.

```text
show interfaces status
```

Displays interface status and related information on supported switches.

**Note:** Available commands and displayed fields vary by Cisco platform and IOS version.

### 10.6 Throughput Testing

A speed test or controlled file-transfer test can help measure actual throughput.

For a more controlled network test, tools such as `iperf3` can measure TCP or UDP performance between two test endpoints.

Example:

```bash
iperf3 -s
```

Starts an iperf3 server.

On another test device:

```bash
iperf3 -c 192.168.1.20
```

Starts a test towards the server at `192.168.1.20`.

UDP test example:

```bash
iperf3 -c 192.168.1.20 -u -b 10M
```

This sends UDP traffic at a configured target rate of 10 Mbps.

Use controlled test environments and suitable bandwidth limits. Do not run high-volume tests on production networks without authorization.

---

## 11. Practical Troubleshooting Scenarios

### Scenario A: Slow File Download

**User complaint:** Files are downloading slowly.

Possible causes:

- Limited available bandwidth.
- Network congestion.
- Low throughput.
- Packet loss and TCP retransmissions.
- Slow remote server.
- Application or device limitations.

Useful checks:

```cmd
ping 8.8.8.8
```

Use an appropriate speed test or controlled file-transfer test to measure throughput.

On Cisco IOS:

```text
show interfaces
```

Review interface utilization, errors and drops.

### Scenario B: Poor Voice Call Quality

**User complaint:** A VoIP call has broken audio.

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

**User complaint:** Connectivity works sometimes but fails at other times.

Possible causes:

- Intermittent cable faults.
- Wireless interference.
- Interface errors.
- Congestion.
- Unstable upstream connectivity.

Useful checks:

Windows:

```cmd
ping -t 8.8.8.8
```

Cisco IOS:

```text
show interfaces
```

Compare interface counters over time instead of relying on one isolated reading.

### Scenario D: High Bandwidth but Poor Application Performance

**User complaint:** The Internet package has high bandwidth, but applications respond slowly.

Possible causes:

- High latency.
- High jitter.
- Packet loss.
- Remote server delay.
- Application processing delay.
- Congestion on another part of the path.

**Key Lesson:** Bandwidth alone does not determine the overall user experience.

---

## 12. Basic Performance Troubleshooting Method

Use a structured approach instead of immediately changing network configurations.

### Step 1 — Identify the Symptom

Determine whether the user is experiencing:

- Slow downloads.
- Delayed responses.
- Unstable voice or video.
- Intermittent connectivity.
- Complete service failure.

### Step 2 — Establish a Baseline

Collect initial measurements:

- Link capacity.
- Current throughput.
- RTT.
- Packet loss.
- Interface errors and drops.

### Step 3 — Compare Different Destinations

Test more than one destination when appropriate.

For example:

- Local default gateway.
- An internal server.
- An external destination.

This helps narrow down where the problem may exist.

### Step 4 — Inspect the Network Path

Use traceroute or pathping to investigate possible path-related issues.

Remember that diagnostic responses may be filtered or rate-limited.

### Step 5 — Inspect Device and Interface Statistics

On Cisco devices, examine interface status, errors, utilization and drops.

Look for increasing error counters rather than relying only on historical totals.

### Step 6 — Identify the Likely Cause

Use the collected evidence to determine whether the problem is related to:

- Physical connectivity.
- Network congestion.
- Routing.
- Wireless conditions.
- Remote services.
- Application behavior.

### Step 7 — Verify the Result

After an approved corrective action:

- Repeat the relevant tests.
- Compare measurements with the baseline.
- Confirm that the application works as expected.
- Document the findings.

---

## 13. Important Concepts to Remember

- Bandwidth describes available data-carrying capacity.
- Throughput measures actual data transfer rate.
- Goodput measures useful application data delivered.
- Latency measures communication delay.
- RTT includes the forward and return journey.
- Jitter measures variation in packet delay.
- Packet loss measures packets that fail to reach the destination.
- High bandwidth does not automatically mean low latency.
- Low latency does not automatically mean high throughput.
- TCP may retransmit missing data, affecting performance.
- UDP does not automatically retransmit lost packets.
- Ping measures ICMP response behavior, not every application service.
- Cisco interface counters provide evidence of possible interface problems.
- Performance troubleshooting should use multiple measurements and a baseline.

---

## 14. Knowledge Check

1. What is bandwidth?
2. What is throughput?
3. What is the difference between bandwidth and throughput?
4. What is goodput?
5. In which unit is latency commonly measured?
6. What is Round-Trip Time (RTT)?
7. Name the four common components of network delay.
8. What is jitter?
9. Mention three possible causes of packet loss.
10. Why is low latency important for online gaming?
11. Which command can be used to test basic network reachability?
12. Which Cisco IOS command displays interface statistics?
13. Does high bandwidth always guarantee good video-call quality?
14. What is the purpose of a jitter buffer?
15. Why should ping results be compared with other troubleshooting evidence?
16. What is the difference between throughput and goodput?

---

## 15. Summary

Network performance metrics help engineers understand the capacity, speed, delay, consistency and reliability of a network.

- **Bandwidth:** Available data-carrying capacity.
- **Throughput:** Actual data transfer rate.
- **Goodput:** Useful application data delivered per second.
- **Latency:** Time delay associated with communication.
- **Jitter:** Variation in packet delay.
- **Packet Loss:** Packets that fail to reach their intended destination.

Understanding these metrics is essential for network monitoring, performance troubleshooting and maintaining reliable network services.

**Key Concept:**

A healthy network is not defined by bandwidth alone. It must also provide suitable throughput, acceptable latency, consistent packet delivery and minimal packet loss for the applications it supports.

---

**Previous Lesson:** [Lesson 11 — Encapsulation and Decapsulation](11-Encapsulation-and-Decapsulation.md)

**Next Lesson:** [Lesson 13 — Unicast, Multicast, Broadcast and Anycast](13-Unicast-Multicast-Broadcast-and-Anycast.md)
