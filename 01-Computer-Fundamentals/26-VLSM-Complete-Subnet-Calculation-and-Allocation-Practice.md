
# Lesson 27 — VLSM Complete Subnet Calculation & Allocation Practice

## 1. Real-World Network Design Scenario

Imagine you are working as a Network Engineer for a company.

The company has one parent network:

**Parent Network:** `192.168.0.0/23`

The company has eight departments with different host requirements.

| Department | Required Hosts |
|---|---:|
| ADMIN | 100 |
| HR | 50 |
| IT | 25 |
| ACCOUNTS | 20 |
| SALES | 12 |
| SUPPORT | 10 |
| CCTV | 5 |
| MANAGEMENT | 2 |

### Your Responsibilities

Design a complete VLSM addressing plan that:

1. Provides enough usable IP addresses to every department.
2. Uses the available address space efficiently.
3. Avoids subnet overlap.
4. Reserves gateway addresses.
5. Documents all network information professionally.

---

## 2. Understand the Parent Network

Our parent network is:

`192.168.0.0/23`

Subnet mask:

`255.255.254.0`

Address information:

- Network address: `192.168.0.0`
- First address: `192.168.0.1`
- Last address: `192.168.1.254`
- Broadcast address: `192.168.1.255`
- Total addresses: `512`

Calculation:

`2^(32-23) = 2^9 = 512`

The parent network contains two consecutive /24 address ranges:

- `192.168.0.0/24`
- `192.168.1.0/24`

We will allocate smaller subnets from this available address space.

---

## 3. Step 1 — Sort Departments by Host Requirements

VLSM allocation starts with the largest host requirement.

| Order | Department | Required Hosts |
|---:|---|---:|
| 1 | ADMIN | 100 |
| 2 | HR | 50 |
| 3 | IT | 25 |
| 4 | ACCOUNTS | 20 |
| 5 | SALES | 12 |
| 6 | SUPPORT | 10 |
| 7 | CCTV | 5 |
| 8 | MANAGEMENT | 2 |

This order helps us allocate larger address blocks first.

---

## 4. Step 2 — Calculate the Required Prefix

For every department, calculate the minimum number of host bits required.

Previously learned formula:

`2^h - 2 >= Required Hosts`

Where:

- `h` = number of host bits.
- 2 addresses are traditionally reserved for network and broadcast.

Prefix calculation:

`Prefix = 32 - h`

### Department Prefix Calculation

| Department | Required Hosts | Host Bits | Prefix | Total Addresses |
|---|---:|---:|---:|---:|
| ADMIN | 100 | 7 | /25 | 128 |
| HR | 50 | 6 | /26 | 64 |
| IT | 25 | 5 | /27 | 32 |
| ACCOUNTS | 20 | 5 | /27 | 32 |
| SALES | 12 | 4 | /28 | 16 |
| SUPPORT | 10 | 4 | /28 | 16 |
| CCTV | 5 | 3 | /29 | 8 |
| MANAGEMENT | 2 | 2 | /30 | 4 |

IT and ACCOUNTS both require `/27` subnets.

SALES and SUPPORT both require `/28` subnets.

Different host requirements do not always mean different subnet sizes.

---

## 5. Step 3 — Calculate Subnet Masks and Block Sizes

| Prefix | Subnet Mask | Block Size |
|---|---|---:|
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |

These block sizes help us identify valid network boundaries.

---

## 6. Step 4 — Allocate the First Subnet (ADMIN)

Required hosts: 100

Selected prefix: `/25`

Subnet mask: `255.255.255.128`

Start with the first available address:

`192.168.0.0`

The `/25` block contains 128 addresses.

- Network: `192.168.0.0`
- First usable: `192.168.0.1`
- Last usable: `192.168.0.126`
- Broadcast: `192.168.0.127`

**Next available address:**

`192.168.0.128`

---

## 7. Step 5 — Allocate the Second Subnet (HR)

Required hosts: 50

Selected prefix: `/26`

Subnet mask: `255.255.255.192`

Start from:

`192.168.0.128`

The `/26` block contains 64 addresses.

- Network: `192.168.0.128`
- First usable: `192.168.0.129`
- Last usable: `192.168.0.190`
- Broadcast: `192.168.0.191`

**Next available address:**

`192.168.0.192`

---

## 8. Step 6 — Allocate the Third Subnet (IT)

Required hosts: 25

Selected prefix: `/27`

Subnet mask: `255.255.255.224`

Start from:

`192.168.0.192`

The `/27` block contains 32 addresses.

- Network: `192.168.0.192`
- First usable: `192.168.0.193`
- Last usable: `192.168.0.222`
- Broadcast: `192.168.0.223`

**Next available address:**

`192.168.0.224`

---

## 9. Step 7 — Allocate the Fourth Subnet (ACCOUNTS)

Required hosts: 20

Selected prefix: `/27`

Subnet mask: `255.255.255.224`

Start from:

`192.168.0.224`

The `/27` block contains 32 addresses.

- Network: `192.168.0.224`
- First usable: `192.168.0.225`
- Last usable: `192.168.0.254`
- Broadcast: `192.168.0.255`

**Next available address:**

`192.168.1.0`

The allocation has moved into the second /24 portion of our parent `/23` network.

---

## 10. Step 8 — Allocate the Fifth Subnet (SALES)

Required hosts: 12

Selected prefix: `/28`

Subnet mask: `255.255.255.240`

Start from:

`192.168.1.0`

The `/28` block contains 16 addresses.

- Network: `192.168.1.0`
- First usable: `192.168.1.1`
- Last usable: `192.168.1.14`
- Broadcast: `192.168.1.15`

**Next available address:**

`192.168.1.16`

---

## 11. Step 9 — Allocate the Sixth Subnet (SUPPORT)

Required hosts: 10

Selected prefix: `/28`

Subnet mask: `255.255.255.240`

Start from:

`192.168.1.16`

- Network: `192.168.1.16`
- First usable: `192.168.1.17`
- Last usable: `192.168.1.30`
- Broadcast: `192.168.1.31`

**Next available address:**

`192.168.1.32`

---

## 12. Step 10 — Allocate the Seventh Subnet (CCTV)

Required hosts: 5

Selected prefix: `/29`

Subnet mask: `255.255.255.248`

Start from:

`192.168.1.32`

The `/29` block contains 8 addresses.

- Network: `192.168.1.32`
- First usable: `192.168.1.33`
- Last usable: `192.168.1.38`
- Broadcast: `192.168.1.39`

**Next available address:**

`192.168.1.40`

---

## 13. Step 11 — Allocate the Eighth Subnet (MANAGEMENT)

Required hosts: 2

Selected prefix: `/30`

Subnet mask: `255.255.255.252`

Start from:

`192.168.1.40`

The `/30` block contains 4 addresses.

- Network: `192.168.1.40`
- First usable: `192.168.1.41`
- Last usable: `192.168.1.42`
- Broadcast: `192.168.1.43`

**Next available address:**

`192.168.1.44`

A `/30` provides two traditional usable IPv4 host addresses. It is suitable for a small two-endpoint network, including a point-to-point link.

---

## 14. Step 12 — Complete VLSM Allocation Table

This is the final IP addressing plan.

| Department | Network / Prefix | Subnet Mask | Usable Host Range | Broadcast |
|---|---|---|---|---|
| ADMIN | `192.168.0.0/25` | `255.255.255.128` | `192.168.0.1 – 192.168.0.126` | `192.168.0.127` |
| HR | `192.168.0.128/26` | `255.255.255.192` | `192.168.0.129 – 192.168.0.190` | `192.168.0.191` |
| IT | `192.168.0.192/27` | `255.255.255.224` | `192.168.0.193 – 192.168.0.222` | `192.168.0.223` |
| ACCOUNTS | `192.168.0.224/27` | `255.255.255.224` | `192.168.0.225 – 192.168.0.254` | `192.168.0.255` |
| SALES | `192.168.1.0/28` | `255.255.255.240` | `192.168.1.1 – 192.168.1.14` | `192.168.1.15` |
| SUPPORT | `192.168.1.16/28` | `255.255.255.240` | `192.168.1.17 – 192.168.1.30` | `192.168.1.31` |
| CCTV | `192.168.1.32/29` | `255.255.255.248` | `192.168.1.33 – 192.168.1.38` | `192.168.1.39` |
| MANAGEMENT | `192.168.1.40/30` | `255.255.255.252` | `192.168.1.41 – 192.168.1.42` | `192.168.1.43` |

All eight subnets are correctly allocated without overlapping.

---

## 15. Step 13 — Default Gateway Planning

In a typical LAN design, a router or Layer 3 switch provides a default gateway for each subnet.

For this exercise, reserve the first usable IP address as the gateway.

| Department | Network | Default Gateway |
|---|---|---|
| ADMIN | `192.168.0.0/25` | `192.168.0.1` |
| HR | `192.168.0.128/26` | `192.168.0.129` |
| IT | `192.168.0.192/27` | `192.168.0.193` |
| ACCOUNTS | `192.168.0.224/27` | `192.168.0.225` |
| SALES | `192.168.1.0/28` | `192.168.1.1` |
| SUPPORT | `192.168.1.16/28` | `192.168.1.17` |
| CCTV | `192.168.1.32/29` | `192.168.1.33` |
| MANAGEMENT | `192.168.1.40/30` | `192.168.1.41` |

**Important:** The first usable address is a design convention for this example, not a universal requirement.

---

## 16. Step 14 — Calculate Total Address Utilization

Parent network:

`192.168.0.0/23`

Total available addresses:

`512`

Allocated addresses:

| Department | Prefix | Total Addresses |
|---|---|---:|
| ADMIN | /25 | 128 |
| HR | /26 | 64 |
| IT | /27 | 32 |
| ACCOUNTS | /27 | 32 |
| SALES | /28 | 16 |
| SUPPORT | /28 | 16 |
| CCTV | /29 | 8 |
| MANAGEMENT | /30 | 4 |
| **Total Allocated** | | **300** |

Remaining addresses:

`512 - 300 = 212`

### Address Utilization

`(300 / 512) × 100 = 58.59%`

The company has allocated 300 addresses out of 512.

The remaining 212 addresses are available for future planning.

### Remaining Address Range

`192.168.1.44 – 192.168.1.255`

These addresses are not currently assigned to any of the eight departments.

Remember that future subnet allocations must also follow valid network boundaries.

---

## 17. Step 15 — Verify the Complete VLSM Design

A professional network engineer must verify every subnet before using it.

### Verification 1 — Host Capacity

| Department | Required Hosts | Usable Hosts | Status |
|---|---:|---:|---|
| ADMIN | 100 | 126 | Pass |
| HR | 50 | 62 | Pass |
| IT | 25 | 30 | Pass |
| ACCOUNTS | 20 | 30 | Pass |
| SALES | 12 | 14 | Pass |
| SUPPORT | 10 | 14 | Pass |
| CCTV | 5 | 6 | Pass |
| MANAGEMENT | 2 | 2 | Pass |

Every department has sufficient usable host capacity.

### Verification 2 — Network Boundaries

Check the starting address of each subnet:

| Department | Network Boundary |
|---|---|
| ADMIN | `192.168.0.0` |
| HR | `192.168.0.128` |
| IT | `192.168.0.192` |
| ACCOUNTS | `192.168.0.224` |
| SALES | `192.168.1.0` |
| SUPPORT | `192.168.1.16` |
| CCTV | `192.168.1.32` |
| MANAGEMENT | `192.168.1.40` |

All allocations follow their required block boundaries.

### Verification 3 — Overlap Check

Each subnet starts immediately after the previous subnet's broadcast address.

There are no overlapping allocations.

### Verification 4 — Parent Network Check

All allocated subnets belong to:

`192.168.0.0/23`

No subnet exceeds the parent network's address range.

**Final Result:** The VLSM allocation plan is valid.

---

## 18. Professional IP Address Planning Template

A network engineer should maintain a clear addressing spreadsheet.

Recommended columns:

| Field | Description |
|---|---|
| Department | Department name |
| VLAN ID | Associated VLAN number |
| Required Hosts | Number of required hosts |
| Network Address | Subnet network address |
| Prefix | CIDR prefix |
| Subnet Mask | Dotted-decimal mask |
| Default Gateway | Router or Layer 3 gateway |
| First Usable IP | First available host address |
| Last Usable IP | Last available host address |
| Broadcast | Subnet broadcast address |
| Status | Allocated / Reserved / Available |

This documentation helps when configuring:

- VLANs
- Router interfaces
- DHCP scopes
- Firewalls
- Routing

---

## 19. Important VLSM Design Rules

1. Always start with the largest host requirement.
2. Calculate each department's subnet size separately.
3. Use the smallest suitable subnet that meets the requirement.
4. Start each subnet on a valid network boundary.
5. Never allow subnet overlap.
6. Keep every allocation inside the parent network.
7. Reserve gateway addresses according to the network design.
8. Document remaining address space.
9. Verify the complete plan before implementation.

### Special IPv4 Prefix Notes

- `/30`: Traditionally provides two usable host addresses.
- `/31`: Can provide two endpoint addresses on point-to-point links when RFC 3021 support is used.
- `/32`: Represents a single IPv4 address, commonly used for host routes and loopbacks.

These exceptions should not be confused with ordinary LAN subnet calculations.

---
