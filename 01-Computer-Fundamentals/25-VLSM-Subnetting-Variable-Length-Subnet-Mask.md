
# Lesson 31 — VLSM Subnetting (Variable Length Subnet Mask)

## 1. What is VLSM?

VLSM stands for **Variable Length Subnet Mask**.

VLSM allows a network engineer to divide one parent network into multiple subnets of different sizes.

Each subnet can have a different subnet mask according to its host requirements.

### Real-World Example

Imagine a company has four departments:

| Department | Required Hosts |
|---|---:|
| Administration | 100 |
| HR | 50 |
| IT | 25 |
| CCTV | 5 |

Administration needs 100 hosts, while CCTV needs only 5.

If every department receives the same-size subnet, many IP addresses may be wasted.

VLSM solves this problem by allocating different subnet sizes according to actual requirements.

---

## 2. FLSM vs VLSM

### FLSM — Fixed Length Subnet Mask

All subnets use the same subnet mask, even if departments have different host requirements.

### VLSM — Variable Length Subnet Mask

Each subnet can use a different subnet mask according to its host requirements.

| Feature | FLSM | VLSM |
|---|---|---|
| Subnet sizes | Equal | Different |
| Subnet masks | Same | Different |
| IP utilization | Can waste addresses | More efficient |
| Planning | Simpler | Requires careful planning |
| Flexibility | Limited | High |

### Why Do Network Engineers Use VLSM?

VLSM helps network engineers:

1. Reduce IP address wastage.
2. Allocate addresses according to department size.
3. Support networks with different host requirements.
4. Use the parent network more efficiently.
5. Design scalable IP addressing plans.

**Important:** VLSM does not create additional IP addresses. It helps us use the available address space more efficiently.

---

## 3. The Most Important VLSM Rule: Largest to Smallest

VLSM allocation should start with the department that requires the largest number of hosts.

Recommended workflow:

1. List all departments and their host requirements.
2. Arrange requirements from largest to smallest.
3. Calculate the required subnet prefix for each department.
4. Allocate the first subnet.
5. Allocate the next subnet from the next available valid network boundary.
6. Verify that no subnets overlap.

### Why Largest to Smallest?

Allocating smaller subnets first can fragment the available address space.

A larger subnet may then fail to fit into the remaining available space.

Therefore, the recommended approach is to allocate the largest subnet first and continue toward smaller subnets.

---

## 4. Selecting the Correct Subnet Size

Each department needs a subnet that provides enough usable host addresses.

Previously learned host formula:

`2^h - 2 >= Required Hosts`

Where:

- `h` = number of host bits.
- 2 addresses are traditionally reserved for network and broadcast.

Prefix calculation:

`Prefix = 32 - h`

### Example

A department requires 25 usable host addresses.

- 4 host bits provide 14 usable hosts — insufficient.
- 5 host bits provide 30 usable hosts — sufficient.
- Required prefix = `/27`.

In VLSM, this calculation is performed separately for every department.

### Common Subnet Sizes

| Required Usable Hosts | Prefix | Subnet Mask | Total Addresses |
|---:|---:|---|---:|
| 100 | /25 | 255.255.255.128 | 128 |
| 50 | /26 | 255.255.255.192 | 64 |
| 25 | /27 | 255.255.255.224 | 32 |
| 12 | /28 | 255.255.255.240 | 16 |
| 5 | /29 | 255.255.255.248 | 8 |
| 2 | /30 | 255.255.255.252 | 4 |

**Remember:** Total addresses and usable host addresses are different.

---

## 5. Practical VLSM Example

A company has the following parent network:

**Parent Network:** `192.168.10.0/24`

Department requirements:

| Department | Required Hosts |
|---|---:|
| Administration | 100 |
| HR | 50 |
| IT | 25 |
| CCTV | 5 |

Our task is to allocate suitable subnets without overlapping.

### Step 1 — Arrange Requirements

Arrange departments from largest to smallest:

| Order | Department | Required Hosts |
|---:|---|---:|
| 1 | Administration | 100 |
| 2 | HR | 50 |
| 3 | IT | 25 |
| 4 | CCTV | 5 |

### Step 2 — Select Subnet Prefixes

| Department | Required Hosts | Host Bits | Prefix |
|---|---:|---:|---:|
| Administration | 100 | 7 | /25 |
| HR | 50 | 6 | /26 |
| IT | 25 | 5 | /27 |
| CCTV | 5 | 3 | /29 |

Every department now has a different subnet size.

### Step 3 — Allocate the First Subnet

Administration requires 100 hosts.

- Network: `192.168.10.0/25`
- Subnet mask: `255.255.255.128`
- Usable range: `192.168.10.1 – 192.168.10.126`
- Broadcast: `192.168.10.127`

The next available address is `192.168.10.128`.

### Step 4 — Allocate the Second Subnet

HR requires 50 hosts.

- Network: `192.168.10.128/26`
- Subnet mask: `255.255.255.192`
- Usable range: `192.168.10.129 – 192.168.10.190`
- Broadcast: `192.168.10.191`

The next available address is `192.168.10.192`.

### Step 5 — Allocate the Third Subnet

IT requires 25 hosts.

- Network: `192.168.10.192/27`
- Subnet mask: `255.255.255.224`
- Usable range: `192.168.10.193 – 192.168.10.222`
- Broadcast: `192.168.10.223`

The next available address is `192.168.10.224`.

### Step 6 — Allocate the Fourth Subnet

CCTV requires 5 hosts.

- Network: `192.168.10.224/29`
- Subnet mask: `255.255.255.248`
- Usable range: `192.168.10.225 – 192.168.10.230`
- Broadcast: `192.168.10.231`

### Step 7 — Final VLSM Allocation Table

| Department | Network / Prefix | Usable Host Range | Broadcast |
|---|---|---|---|
| Administration | `192.168.10.0/25` | `.1 – .126` | `.127` |
| HR | `192.168.10.128/26` | `.129 – .190` | `.191` |
| IT | `192.168.10.192/27` | `.193 – .222` | `.223` |
| CCTV | `192.168.10.224/29` | `.225 – .230` | `.231` |

All four subnets are correctly allocated without overlapping.

---

## 6. Understanding Network Boundaries in VLSM

A subnet cannot start at an arbitrary IP address.

It must start at a valid network boundary for its prefix.

### Example: /27

A `/27` subnet has a block size of 32.

Valid last-octet network boundaries are:

`0, 32, 64, 96, 128, 160, 192, 224`

Therefore:

- `192.168.10.192/27` is valid.
- `192.168.10.200/27` is not a valid network address.

### Common Block Sizes

| Prefix | Block Size |
|---|---:|
| /25 | 128 |
| /26 | 64 |
| /27 | 32 |
| /28 | 16 |
| /29 | 8 |
| /30 | 4 |

**Important Rule:** The next subnet should start at the next available address after the previous subnet's broadcast address, provided that address is a valid network boundary for the new prefix.

---

## 7. Understanding Remaining IP Addresses

Our parent network:

`192.168.10.0/24`

Total available addresses:

`256`

Allocated addresses:

| Department | Total Addresses |
|---|---:|
| Administration | 128 |
| HR | 64 |
| IT | 32 |
| CCTV | 8 |
| **Total Allocated** | **232** |

Remaining addresses:

`256 - 232 = 24`

Remaining range:

`192.168.10.232 – 192.168.10.255`

These 24 addresses are still part of the parent network and have not been allocated to our departments.

**Important:** Unused addresses do not automatically form one subnet. They must still follow valid network boundaries when allocated later.

---

## 8. VLSM Verification Checklist

Before finalizing an IP addressing plan, verify:

1. Every department has enough usable host addresses.
2. Each subnet starts at a valid network boundary.
3. Network and broadcast addresses are correct.
4. No two allocated subnets overlap.
5. Every subnet belongs to the original parent network.
6. Remaining address space is documented.
7. Gateway addresses are reserved from the usable host range where required.

---

## 9. Common VLSM Mistakes

| Mistake | Why It Is Wrong |
|---|---|
| Allocating the smallest subnet first | Can fragment available address space |
| Selecting an insufficient prefix | Department cannot accommodate all hosts |
| Ignoring network boundaries | Creates an invalid subnet address |
| Forgetting broadcast addresses | Causes incorrect host-range calculations |
| Overlapping two subnets | Creates conflicting IP addressing |
| Allocating outside the parent network | Violates the original address allocation |
| Counting total addresses as usable hosts | Network and broadcast addresses are reserved in traditional IPv4 subnets |

---

## 10. Professional Network Engineer Perspective

In an actual organization, a network engineer does not just calculate subnet masks.

They create an **IP Address Allocation Plan** that other engineers can understand and maintain.

A professional plan should document:

- Department name
- VLAN ID, if applicable
- Network address
- Subnet mask and prefix
- Default gateway
- Usable IP range
- Broadcast address
- Required host capacity
- Reserved and remaining addresses

This documentation becomes useful when configuring:

- VLANs
- Router interfaces
- DHCP scopes
- Firewalls
- Routing

---
