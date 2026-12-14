

# 04 - NSLookup and Dig – DNS Lookup and Troubleshooting Tools

## 1. Introduction

`nslookup` and `dig` are command-line utilities used to query the Domain Name System (DNS).

DNS translates human-readable domain names into IP addresses and provides other information about domain names, mail servers and DNS infrastructure.

Network administrators use these tools to:

- Check domain name resolution.
- Find the IP address associated with a domain.
- Identify DNS servers responsible for answering queries.
- Inspect DNS records.
- Troubleshoot DNS resolution problems.
- Verify mail server and name server configurations.

**Operating System Support:**

- `nslookup`: Windows, Linux and macOS.
- `dig`: Linux, macOS and other Unix-like systems; may require installation on Windows.

## 2. Understanding DNS

DNS stands for Domain Name System.

Computers communicate using IP addresses, but people usually access websites using domain names.

For example:

```text
Domain Name: google.com
IP Address: 142.250.x.x
```

The actual IP address can change depending on DNS responses, geographic location and load balancing.

DNS allows users to access services without remembering numerical IP addresses.

### Basic DNS Resolution Process

```text
User enters google.com
          |
          v
     Client Computer
          |
          v
     DNS Resolver
          |
          v
    DNS Infrastructure
          |
          v
     DNS Response
          |
          v
     IP Address
          |
          v
    Website Connection
```

A DNS resolver may answer from its cache or obtain the information from other DNS servers.

## 3. What Is NSLookup?

`nslookup` stands for Name Server Lookup.

It is a command-line utility used to query DNS servers and retrieve information about domain names.

It is available by default on most Windows installations.

### 3.1 Basic NSLookup Command

```cmd
nslookup google.com
```

This command queries the configured DNS server to find DNS information for `google.com`.

Example output:

```text
Server:  dns.example.net
Address: 192.168.1.1

Non-authoritative answer:
Name:    google.com
Addresses: 142.250.x.x
```

**Output Explanation:**

| Output | Meaning |
|---|---|
| Server | DNS server used for the query |
| Address | IP address of the DNS server |
| Name | Queried domain name |
| Addresses | IP addresses returned by DNS |
| Non-authoritative answer | Response provided by a server that is not authoritative for the queried zone |

The example is illustrative. Actual output depends on the DNS server and network.

### 3.2 Find the IP Address of a Domain

```cmd
nslookup microsoft.com
```

This performs a DNS lookup for the domain.

### 3.3 Query a Specific DNS Server

```cmd
nslookup google.com 8.8.8.8
```

This sends the query to Google's public DNS resolver at `8.8.8.8` instead of using the system's configured DNS server.

Another example:

```cmd
nslookup google.com 1.1.1.1
```

This queries Cloudflare's public DNS resolver.

### 3.4 Find a Specific DNS Record

Use `-type` to request a particular DNS record.

**A Record:**

```cmd
nslookup -type=A google.com
```

Returns IPv4 address records.

**AAAA Record:**

```cmd
nslookup -type=AAAA google.com
```

Returns IPv6 address records.

**MX Record:**

```cmd
nslookup -type=MX google.com
```

Finds mail exchange records.

**NS Record:**

```cmd
nslookup -type=NS google.com
```

Finds authoritative name server records.

**TXT Record:**

```cmd
nslookup -type=TXT google.com
```

Finds text records, commonly used for email authentication and domain verification.

**CNAME Record:**

```cmd
nslookup -type=CNAME www.example.com
```

Queries the canonical name record, if one exists.

### 3.5 Reverse DNS Lookup

Reverse DNS lookup finds a hostname associated with an IP address when a PTR record exists.

```cmd
nslookup 8.8.8.8
```

The result depends on whether a corresponding reverse DNS record is configured.

### 3.6 Interactive NSLookup Mode

You can enter interactive mode by running:

```cmd
nslookup
```

Then enter commands:

```text
> server 8.8.8.8
> set type=MX
> google.com
> set type=NS
> google.com
> exit
```

This allows multiple DNS queries without repeatedly starting the utility.

## 4. What Is DIG?

`dig` stands for Domain Information Groper.

It is a command-line DNS query utility commonly used on Linux and Unix-like systems.

Network engineers and system administrators use it to examine DNS responses in more detail.

Compared with basic `nslookup` output, `dig` provides additional information such as:

- DNS question section.
- Answer section.
- Authority section.
- Additional section.
- Query time.
- DNS server used.
- Message size.

### 4.1 Basic DIG Command

```bash
dig google.com
```

This performs a DNS lookup using the system's configured DNS resolver.

### 4.2 Understanding DIG Output

Example:

```text
; <<>> DiG <<>> google.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR

;; QUESTION SECTION:
;google.com.             IN      A

;; ANSWER SECTION:
google.com.      300     IN      A       142.250.x.x

;; Query time: 20 msec
;; SERVER: 192.168.1.1#53
;; WHEN: ...
;; MSG SIZE  rcvd: ...
```

**Output Explanation:**

| Field | Meaning |
|---|---|
| HEADER | DNS response header information |
| status | Result of the DNS query |
| QUESTION SECTION | Original DNS question |
| ANSWER SECTION | DNS records returned |
| TTL | Time To Live of the DNS record |
| IN | Internet DNS class |
| A | IPv4 address record type |
| Query time | Time taken to receive the response |
| SERVER | DNS server that answered the query |
| MSG SIZE | Size of the DNS response |

### 4.3 Common DIG Status Codes

| Status | Meaning |
|---|---|
| `NOERROR` | Query completed without a DNS error |
| `NXDOMAIN` | Requested domain name does not exist |
| `SERVFAIL` | DNS server failed to complete the query |
| `REFUSED` | DNS server refused the query |
| `FORMERR` | DNS server detected a malformed query |

**Important:** `NOERROR` does not always mean that the requested record exists. For example, a response can have `NOERROR` with an empty answer section when the name exists but the requested record type is unavailable.

### 4.4 Query a Specific DNS Record

**A Record:**

```bash
dig google.com A
```

**AAAA Record:**

```bash
dig google.com AAAA
```

**MX Record:**

```bash
dig google.com MX
```

**NS Record:**

```bash
dig google.com NS
```

**TXT Record:**

```bash
dig google.com TXT
```

**CNAME Record:**

```bash
dig www.example.com CNAME
```

### 4.5 Query a Specific DNS Server

```bash
dig @8.8.8.8 google.com
```

This sends a DNS query to Google's public DNS resolver.

Another example:

```bash
dig @1.1.1.1 google.com
```

This sends the query to Cloudflare's public DNS resolver.

### 4.6 Short DNS Response

To display only the returned answer:

```bash
dig google.com +short
```

Example output:

```text
142.250.x.x
```

This is useful when you only need the returned IP address.

### 4.7 Reverse DNS Lookup

```bash
dig -x 8.8.8.8
```

This queries the reverse DNS system for a PTR record associated with the IP address.

### 4.8 Trace DNS Delegation

```bash
dig google.com +trace
```

This follows the DNS delegation process, starting from the DNS root servers and continuing through the relevant DNS hierarchy.

It helps investigate DNS delegation and authoritative DNS responses.

**Important:** `dig +trace` is different from network path tracing with `traceroute`. It traces DNS resolution, not the network route taken by ordinary application packets.

## 5. Common DNS Record Types

DNS supports several record types. Each record serves a different purpose.

| Record | Purpose | Example Use |
|---|---|---|
| A | Maps a hostname to an IPv4 address | Website address |
| AAAA | Maps a hostname to an IPv6 address | IPv6 website address |
| CNAME | Creates an alias for another hostname | `www` alias |
| MX | Identifies mail servers for a domain | Email delivery |
| NS | Identifies DNS name servers for a zone | DNS delegation |
| TXT | Stores text information | SPF, DKIM and domain verification |
| PTR | Maps an IP address to a hostname | Reverse DNS |
| SOA | Provides administrative information about a DNS zone | Zone management |
| SRV | Identifies servers and ports for specific services | Service discovery |

## 6. NSLookup vs DIG

| Feature | NSLookup | DIG |
|---|---|---|
| Full name | Name Server Lookup | Domain Information Groper |
| Main purpose | DNS queries | Detailed DNS queries |
| Windows support | Built in on most systems | Usually requires additional installation |
| Linux support | Available on many distributions | Commonly available or installable |
| Query specific DNS server | Yes | Yes |
| Query DNS record types | Yes | Yes |
| Reverse lookup | Yes | Yes |
| Detailed DNS sections | Limited presentation | Detailed output |
| DNS delegation trace | Not a standard equivalent | `+trace` |
| Short answer output | Limited formatting | `+short` |

Both tools are useful for DNS troubleshooting. The best choice depends on the operating system and the level of detail required.

## 7. DNS Troubleshooting Scenarios

### Scenario 1: Domain Name Is Not Resolving

A user reports that a website does not open by domain name.

First, test connectivity using an IP address:

```cmd
ping 8.8.8.8
```

Then test DNS resolution:

```cmd
nslookup google.com
```

If the IP connectivity test succeeds but DNS resolution fails, investigate DNS configuration and resolver availability.

### Scenario 2: Check Whether DNS Server Is Responding

Query a specific DNS server:

```cmd
nslookup google.com 8.8.8.8
```

On Linux:

```bash
dig @8.8.8.8 google.com
```

Compare the response with your configured DNS resolver.

### Scenario 3: Check Mail Server Records

If an organization is experiencing email delivery problems, inspect its MX records:

```cmd
nslookup -type=MX example.com
```

Or:

```bash
dig example.com MX
```

Verify that the returned mail server records match the organization's expected configuration.

### Scenario 4: Domain Does Not Exist

Run:

```bash
dig invalid-domain-example-12345.com
```

If the DNS server returns `NXDOMAIN`, it indicates that the queried domain name does not exist according to that DNS response.

### Scenario 5: DNS Server Failure

Run:

```bash
dig @8.8.8.8 google.com
```

If the response returns `SERVFAIL`, investigate the DNS resolver, DNSSEC validation, upstream DNS availability and domain configuration.

Do not assume that every `SERVFAIL` has the same cause.

## 8. DNS Troubleshooting Workflow

Use this sequence when diagnosing DNS resolution problems:

```text
Start
  |
  v
Check IP Configuration
  |
  v
Identify Configured DNS Server
  |
  v
Test DNS Server Reachability
  |
  v
Run NSLookup or DIG
  |
  v
Check DNS Response
  |
  +------ Successful ------> Verify Application Access
  |
  +------ Failed ----------> Query Another DNS Resolver
                                  |
                                  v
                           Compare DNS Responses
                                  |
                                  v
                           Investigate DNS Settings
```

Useful commands:

**Windows:**

```cmd
ipconfig /all
nslookup google.com
nslookup google.com 8.8.8.8
ipconfig /flushdns
```

**Linux:**

```bash
ip addr
ip route
cat /etc/resolv.conf
dig google.com
dig @8.8.8.8 google.com
```

Note that Linux systems using `systemd-resolved` or other network managers may manage DNS settings outside `/etc/resolv.conf`.

## 9. Practical Lab – DNS Lookup and Verification

### Objective

Use NSLookup and DIG to investigate DNS records and verify name resolution.

### Requirements

- Windows or Linux computer.
- Internet connectivity.
- Command Prompt or terminal.
- Access to a DNS resolver.

### Part A: Windows NSLookup Lab

**Step 1:** Open Command Prompt.

**Step 2:** Identify configured DNS servers.

```cmd
ipconfig /all
```

**Step 3:** Find the IPv4 address of a domain.

```cmd
nslookup google.com
```

**Step 4:** Query a specific DNS server.

```cmd
nslookup google.com 8.8.8.8
```

**Step 5:** Query different DNS records.

```cmd
nslookup -type=A google.com
nslookup -type=AAAA google.com
nslookup -type=MX google.com
nslookup -type=NS google.com
nslookup -type=TXT google.com
```

**Step 6:** Perform a reverse lookup.

```cmd
nslookup 8.8.8.8
```

### Part B: Linux DIG Lab

**Step 1:** Open the terminal.

**Step 2:** Perform a basic lookup.

```bash
dig google.com
```

**Step 3:** Display a short response.

```bash
dig google.com +short
```

**Step 4:** Query a specific DNS server.

```bash
dig @8.8.8.8 google.com
```

**Step 5:** Query different DNS record types.

```bash
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
dig google.com TXT
```

**Step 6:** Perform a reverse DNS lookup.

```bash
dig -x 8.8.8.8
```

**Step 7:** Trace DNS delegation.

```bash
dig google.com +trace
```

### Lab Documentation

Record your findings:

| Test | Observation |
|---|---|
| Domain queried | |
| Configured DNS server | |
| Returned IPv4 address | |
| Returned IPv6 address | |
| MX records found | |
| NS records found | |
| Reverse lookup result | |
| DNS response status | |
| Query time | |

**Note:** DNS responses can change because of caching, geographic DNS services, load balancing and record updates.

## 10. Important Security Considerations

DNS is an essential network service, but it can also be involved in security incidents.

Network administrators should understand:

- DNS spoofing: An attacker attempts to provide false DNS information.
- DNS cache poisoning: Incorrect DNS data is inserted into a resolver's cache.
- DNS tunneling: DNS queries or responses are misused to carry data.
- DNSSEC: Provides authentication and integrity mechanisms for DNS data.
- Secure DNS configuration: Organizations should use trusted resolvers and appropriate access controls.

Never assume that a DNS response is trustworthy solely because a lookup command returned an answer.

## 11. Quick Revision

- DNS translates domain names into network information such as IP addresses.
- `nslookup` and `dig` are DNS query utilities.
- A records identify IPv4 addresses.
- AAAA records identify IPv6 addresses.
- MX records identify mail servers.
- NS records identify name servers.
- TXT records store text information.
- PTR records are used for reverse DNS.
- `dig +short` displays a concise answer.
- `dig +trace` investigates DNS delegation.
- DNS troubleshooting involves checking resolver configuration, responses and connectivity.

## 12. Knowledge Check

1. What does DNS stand for?
2. What is the main purpose of NSLookup?
3. What is the main purpose of DIG?
4. Which DNS record maps a hostname to an IPv4 address?
5. Which DNS record is used for IPv6?
6. Which DNS record identifies mail servers?
7. How can you query Google's public DNS resolver?
8. What does `NXDOMAIN` mean?
9. What is the purpose of `dig +short`?
10. What is the difference between `dig +trace` and `traceroute`?

## 13. Previous and Next Lessons

**Previous Lesson:** [03 – Tracert and Traceroute](03-Tracert-and-Traceroute.md)

**Next Lesson:** [05 – ARP (Address Resolution Protocol)](05-ARP-Address-Resolution-Protocol.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Execute → Observe → Troubleshoot → Document

