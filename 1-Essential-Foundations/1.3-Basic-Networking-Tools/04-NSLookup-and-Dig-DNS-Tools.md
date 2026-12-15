
# 04 - NSLookup and Dig – DNS Lookup and Troubleshooting Tools

**Section:** Basic Networking Tools

## 1. Introduction

`nslookup` and `dig` are command-line utilities used to query the Domain Name System (DNS).

DNS translates domain names into IP addresses and provides other information about domain names, mail servers, and DNS infrastructure.

Network administrators and engineers use these tools to:

- Check domain name resolution.
- Find IPv4 and IPv6 addresses associated with a domain.
- Query specific DNS servers.
- Inspect DNS records.
- Investigate DNS resolution failures.
- Verify mail server and name server configurations.
- Examine DNS responses and delegation.

**Operating System Support:**

- `nslookup`: Available on Windows, Linux, and macOS.
- `dig`: Commonly available on Linux, macOS, and other Unix-like systems. It may require installation on Windows.

## 2. Understanding DNS

DNS stands for **Domain Name System**.

Computers use IP addresses to communicate across IP networks, while people generally access services using human-readable domain names.

For example:

```text
Domain Name: google.com
IPv4 Address: 142.250.x.x
```

The actual IP address returned by DNS can vary depending on DNS configuration, geographic location, caching, and load balancing.

DNS allows users to access network services without remembering numerical IP addresses.

### 2.1 Basic DNS Resolution Process

```text
User enters google.com
         |
         v
    Client Computer
         |
         v
   Configured DNS Resolver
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

A DNS resolver may answer a query from its cache. If the required information is not cached, it may contact other DNS servers to obtain the answer.

### 2.2 DNS Resolver and Authoritative DNS Server

Two important DNS server roles are:

| Component | Purpose |
|---|---|
| Recursive DNS Resolver | Receives client queries and obtains DNS answers, using its cache or querying other DNS servers. |
| Authoritative DNS Server | Stores and provides DNS records for the DNS zones for which it is authoritative. |

A recursive resolver can return a cached answer without contacting an authoritative server for every query.

**Important:** The DNS resolver configured on a computer is not necessarily the authoritative server for the queried domain.

## 3. What Is NSLookup?

`nslookup` stands for **Name Server Lookup**.

It is a command-line utility used to query DNS servers and retrieve information about domain names.

It is available on most Windows installations and is also supported on many Linux and macOS systems.

### 3.1 Basic NSLookup Command

```cmd
nslookup google.com
```

This command queries the configured DNS resolver for DNS information about `google.com`.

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
| Server | DNS server used for the query. |
| Address | Address of the DNS server. |
| Name | Queried domain name. |
| Addresses | IP addresses returned by DNS. |
| Non-authoritative answer | The displayed answer was not provided as an authoritative answer for the queried DNS zone. |

The example is illustrative. Actual output depends on the DNS resolver and network configuration.

### 3.2 Query a Specific DNS Server

You can specify which DNS server should receive the query.

```cmd
nslookup google.com 8.8.8.8
```

This sends the query to Google's public DNS resolver at `8.8.8.8`.

Another example:

```cmd
nslookup google.com 1.1.1.1
```

This queries Cloudflare's public DNS resolver.

Querying a specific resolver helps compare its response with the resolver configured on your computer.

### 3.3 Query Specific DNS Record Types

Use `-type` to request a particular DNS record type.

**A Record:**

```cmd
nslookup -type=A google.com
```

Queries IPv4 address records.

**AAAA Record:**

```cmd
nslookup -type=AAAA google.com
```

Queries IPv6 address records.

**MX Record:**

```cmd
nslookup -type=MX google.com
```

Queries mail exchange records.

**NS Record:**

```cmd
nslookup -type=NS google.com
```

Queries name server records.

**TXT Record:**

```cmd
nslookup -type=TXT google.com
```

Queries text records commonly used for email authentication and domain verification.

**CNAME Record:**

```cmd
nslookup -type=CNAME www.example.com
```

Queries the canonical name record, if one exists for the queried name.

**SOA Record:**

```cmd
nslookup -type=SOA example.com
```

Queries the Start of Authority record, which contains administrative information about a DNS zone.

### 3.4 Reverse DNS Lookup

Reverse DNS lookup finds a hostname associated with an IP address when a corresponding PTR record exists.

```cmd
nslookup 8.8.8.8
```

The result depends on whether a reverse DNS record is configured.

Reverse DNS uses the `in-addr.arpa` domain for IPv4 and the `ip6.arpa` domain for IPv6.

### 3.5 Interactive NSLookup Mode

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

`dig` stands for **Domain Information Groper**.

It is a command-line DNS query utility commonly used on Linux and Unix-like systems.

Network engineers and system administrators use it to inspect DNS responses in detail.

Compared with basic `nslookup` output, `dig` provides additional information such as:

- DNS response header.
- Question section.
- Answer section.
- Authority section.
- Additional section.
- Query time.
- DNS server used.
- Response size.

### 4.1 Basic DIG Command

```bash
dig google.com
```

This performs a DNS lookup using the system's configured DNS resolver.

By default, `dig` queries for an A record when no record type is specified.

### 4.2 Understanding DIG Output

Example:

```text
; <<>> DiG <<>> google.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345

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
| HEADER | DNS response header information. |
| status | Result of the DNS query. |
| QUESTION SECTION | Original DNS question. |
| ANSWER SECTION | DNS records returned in the answer. |
| TTL | Remaining cache lifetime of the returned DNS record. |
| IN | Internet DNS class. |
| A | IPv4 address record type. |
| Query time | Time taken to receive the DNS response. |
| SERVER | DNS server that answered the query. |
| MSG SIZE | Size of the DNS response message. |

### 4.3 Understanding DNS Response Status Codes

| Status | Meaning |
|---|---|
| `NOERROR` | The DNS query completed without a DNS error. |
| `NXDOMAIN` | The queried domain name does not exist according to the DNS response. |
| `SERVFAIL` | The DNS server failed to complete the query. |
| `REFUSED` | The DNS server refused the query. |
| `FORMERR` | The DNS server detected a malformed query. |

**Important:** `NOERROR` does not always mean that the requested record exists.

For example, a DNS response can have `NOERROR` with an empty answer section when the queried name exists but the requested record type is unavailable. This is commonly called **NODATA**.

### 4.4 Query Specific DNS Record Types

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

**SOA Record:**

```bash
dig example.com SOA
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

The `@` symbol specifies the DNS server to query.

### 4.6 Short DNS Response

To display a concise answer:

```bash
dig google.com +short
```

Example output:

```text
142.250.x.x
```

This is useful when you only need the returned record data rather than the complete DNS response.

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

It helps investigate:

- DNS delegation.
- Name server referrals.
- Authoritative DNS responses.
- Problems between DNS hierarchy levels.

**Important:** `dig +trace` is different from network path tracing with `traceroute`.

- `dig +trace` investigates DNS resolution and delegation.
- `traceroute` investigates the network path taken by diagnostic probes.

## 5. Common DNS Record Types

DNS supports different record types. Each record serves a specific purpose.

| Record | Purpose | Example Use |
|---|---|---|
| A | Maps a hostname to an IPv4 address. | Website IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. | Website IPv6 address. |
| CNAME | Creates an alias for another hostname. | `www` alias. |
| MX | Identifies mail servers for a domain. | Email delivery. |
| NS | Identifies DNS name servers for a zone. | DNS delegation. |
| TXT | Stores text information. | SPF, DKIM, and domain verification. |
| PTR | Maps an IP address to a hostname. | Reverse DNS. |
| SOA | Provides administrative information about a DNS zone. | Zone management. |
| SRV | Identifies servers and ports for specific services. | Service discovery. |

**Note:** A CNAME record points to another hostname, not directly to an IP address. DNS then resolves the target hostname to obtain its address records.

## 6. NSLookup vs DIG

| Feature | NSLookup | DIG |
|---|---|---|
| Full name | Name Server Lookup | Domain Information Groper |
| Main purpose | DNS queries | Detailed DNS queries |
| Windows support | Built in on most systems | Usually requires additional installation |
| Linux support | Available on many distributions | Commonly available or installable |
| Query specific DNS server | Yes | Yes |
| Query record types | Yes | Yes |
| Reverse lookup | Yes | Yes |
| Detailed DNS sections | Limited presentation | Detailed output |
| DNS delegation trace | No standard equivalent | `+trace` |
| Short answer output | Limited formatting | `+short` |

Both tools are useful for DNS troubleshooting. The best choice depends on the operating system and the level of detail required.

## 7. DNS Troubleshooting Scenarios

### Scenario 1: Domain Name Is Not Resolving

A user reports that a website does not open using its domain name.

First, test basic IP connectivity to a known reachable destination:

```cmd
ping 8.8.8.8
```

Then test DNS resolution:

```cmd
nslookup google.com
```

If IP connectivity works but DNS resolution fails, investigate:

- Configured DNS server.
- DNS resolver availability.
- DNS filtering or firewall policies.
- Domain or record configuration.

**Important:** A successful ping to a public IP does not prove that DNS is working. Similarly, a failed ping does not automatically prove that DNS is the cause.

### Scenario 2: Compare DNS Resolvers

Query your configured resolver:

```cmd
nslookup google.com
```

Then query a specific resolver:

```cmd
nslookup google.com 8.8.8.8
```

On Linux:

```bash
dig google.com
dig @8.8.8.8 google.com
```

Compare the responses.

If one resolver answers and another fails, investigate the affected resolver, network access to it, and possible DNS policy differences.

Different resolvers may return different valid answers because of caching, geographic services, and load balancing.

### Scenario 3: Check Mail Server Records

If an organization experiences email delivery problems, inspect its MX records:

```cmd
nslookup -type=MX example.com
```

Or:

```bash
dig example.com MX
```

Verify that the returned mail server records match the organization's expected configuration.

An MX lookup alone does not prove that the mail server is reachable or accepting email.

### Scenario 4: Domain Does Not Exist

Run:

```bash
dig invalid-domain-example-12345.com
```

If the DNS response returns `NXDOMAIN`, the queried domain name does not exist according to that response.

Verify that the domain name is spelled correctly before investigating further.

### Scenario 5: DNS Server Failure

Run:

```bash
dig @8.8.8.8 google.com
```

If the response returns `SERVFAIL`, investigate possible causes such as:

- DNS resolver problems.
- DNSSEC validation failures.
- Upstream DNS availability.
- Domain configuration problems.

Do not assume that every `SERVFAIL` has the same cause.

### Scenario 6: DNS Record Is Missing

Query a specific record type:

```bash
dig example.com MX
```

If the query returns `NOERROR` but the answer section is empty, the domain may exist without the requested MX record.

Check the authoritative DNS configuration and confirm whether the record is expected.

## 8. DNS Troubleshooting Workflow

Use the following sequence when diagnosing DNS resolution problems:

```text
Start
  |
  v
Review Network Configuration
  |
  v
Identify Configured DNS Resolver
  |
  v
Check Basic Network Connectivity
  |
  v
Run NSLookup or DIG
  |
  v
Inspect DNS Response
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
                                  |
                                  v
                          Check Records and Policies
```

Useful commands:

**Windows:**

```cmd
ipconfig /all
nslookup google.com
nslookup google.com 8.8.8.8
ipconfig /flushdns
```

`ipconfig /flushdns` clears the local Windows DNS resolver cache. It does not clear the cache of an external DNS resolver.

**Linux:**

```bash
ip addr
ip route
cat /etc/resolv.conf
dig google.com
dig @8.8.8.8 google.com
```

Note that Linux systems using `systemd-resolved` or other network managers may manage DNS settings outside `/etc/resolv.conf`.

The following command can help inspect DNS configuration on systems using `systemd-resolved`:

```bash
resolvectl status
```

## 9. Practical Lab – DNS Lookup and Verification

### Objective

Use NSLookup and DIG to investigate DNS records, query DNS resolvers, and verify name resolution.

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

**Step 3:** Find the IP address of a domain.

```cmd
nslookup google.com
```

**Step 4:** Query a specific DNS server.

```cmd
nslookup google.com 8.8.8.8
```

**Step 5:** Query different DNS record types.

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

**Step 7:** Save the output for documentation.

```cmd
nslookup google.com > dns-results.txt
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

**Step 8:** Save the output for documentation.

```bash
dig google.com > dns-results.txt
```

### Lab Documentation

Record your findings:

| Test | Observation |
|---|---|
| Operating System | |
| Domain queried | |
| Configured DNS server | |
| Returned IPv4 address | |
| Returned IPv6 address | |
| MX records found | |
| NS records found | |
| Reverse lookup result | |
| DNS response status | |
| Query time | |

**Note:** DNS responses can change because of caching, geographic DNS services, load balancing, and record updates. Your results may differ from another person's results.

## 10. Important Security Considerations

DNS is an essential network service, but it can also be involved in security incidents.

Network administrators should understand:

- **DNS Spoofing:** An attacker attempts to provide false DNS information.
- **DNS Cache Poisoning:** Incorrect DNS data is inserted into a resolver's cache.
- **DNS Tunneling:** DNS queries or responses are misused to carry data.
- **DNSSEC:** Provides authentication and integrity mechanisms for DNS data.
- **Secure DNS Configuration:** Organizations should use trusted resolvers and appropriate access controls.

DNSSEC helps validate DNS data, but it does not encrypt DNS queries.

Never assume that a DNS response is trustworthy solely because a lookup command returned an answer.

## 11. Quick Revision

- DNS translates domain names into network information such as IP addresses.
- `nslookup` and `dig` are DNS query utilities.
- Recursive resolvers obtain DNS answers for clients.
- Authoritative DNS servers provide records for their zones.
- A records identify IPv4 addresses.
- AAAA records identify IPv6 addresses.
- MX records identify mail servers.
- NS records identify name servers.
- TXT records store text information.
- PTR records are used for reverse DNS.
- `dig +short` displays a concise answer.
- `dig +trace` investigates DNS delegation.
- `NXDOMAIN` indicates that the queried domain name does not exist according to the response.
- `SERVFAIL` indicates that the DNS server could not complete the query.
- DNS troubleshooting involves checking resolver configuration, DNS responses, records, and network connectivity.

## 12. Knowledge Check

1. What does DNS stand for?
2. What is the main purpose of NSLookup?
3. What is the main purpose of DIG?
4. What is the difference between a recursive resolver and an authoritative DNS server?
5. Which DNS record maps a hostname to an IPv4 address?
6. Which DNS record is used for IPv6?
7. Which DNS record identifies mail servers?
8. How can you query Google's public DNS resolver?
9. What does `NXDOMAIN` mean?
10. What does `SERVFAIL` indicate?
11. What is the purpose of `dig +short`?
12. What is the difference between `dig +trace` and `traceroute`?
13. Does a successful DNS lookup guarantee that a website is accessible?
14. What does DNSSEC help protect?

## 13. Previous and Next Lessons

**Previous Lesson:** [03 – Tracert and Traceroute](03-Tracert-and-Traceroute.md)

**Next Lesson:** [05 – ARP (Address Resolution Protocol)](05-ARP-Address-Resolution-Protocol.md)

---

**Study Section:** Essential Foundations → Basic Networking Tools

**Learning Workflow:** Understand → Execute → Observe → Troubleshoot → Document
