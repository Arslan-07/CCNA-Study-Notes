
# Lesson 30 — Equal-Size Subnetting (FLSM)

## 1. Learning Objectives

After completing this lesson, you should be able to:

1. Understand Fixed Length Subnet Masking (FLSM).
2. Design equal-size subnets from a parent network.
3. Select a suitable prefix based on the largest host requirement.
4. Allocate network addresses to multiple departments.
5. Calculate address utilization and wastage.
6. Verify subnet boundaries and prevent overlapping allocations.
7. Document an FLSM network design.

## 2. What is FLSM?

FLSM stands for **Fixed Length Subnet Mask**.

It is a subnetting method in which all subnets created from a parent network use the same subnet mask and prefix length.

This means every subnet has equal address capacity, regardless of the actual number of devices in each department.

### Real-World Example

Suppose a company has four departments:

| Department | Required Hosts |
|---|---:|
| Administration | 20 |
| HR | 15 |
| IT | 25 |
| Accounts | 18 |

The Network Engineer wants to allocate equal-size subnets to all departments.

FLSM is suitable for this design because every department receives the same subnet size.

## 3. FLSM Network Design

Parent network:

`192.168.40.0/24`

Required subnets:

`4`

Department requirements:

| Department | Required Hosts |
|---|---:|
| Administration | 20 |
| HR | 15 |
| IT | 25 |
| Accounts | 18 |

The largest department requires 25 usable host addresses.

Therefore, every subnet must support at least 25 usable host addresses.

## 4. Select the Subnet Size

The largest host requirement is 25.

Compare the available subnet sizes:

| Prefix | Total Addresses | Usable Addresses |
|---|---:|---:|
| /27 | 32 | 30 |
| /28 | 16 | 14 |

`/27` is sufficient because it provides 30 usable host addresses.

All four departments will receive `/27` subnets.

Subnet mask:

`255.255.255.224`

Block size:

`32`

## 5. Allocate the Four Subnets

Parent network:

`192.168.40.0/24`

Allocated prefix:

`/27`

Subnet boundaries:

`0, 32, 64, 96, 128, 160, 192, 224`

We need four subnets.

### Subnet 1 — Administration

- Network: `192.168.40.0/27`
- First usable IP: `192.168.40.1`
- Last usable IP: `192.168.40.30`
- Broadcast: `192.168.40.31`

### Subnet 2 — HR

- Network: `192.168.40.32/27`
- First usable IP: `192.168.40.33`
- Last usable IP: `192.168.40.62`
- Broadcast: `192.168.40.63`

### Subnet 3 — IT

- Network: `192.168.40.64/27`
- First usable IP: `192.168.40.65`
- Last usable IP: `192.168.40.94`
- Broadcast: `192.168.40.95`

### Subnet 4 — Accounts

- Network: `192.168.40.96/27`
- First usable IP: `192.168.40.97`
- Last usable IP: `192.168.40.126`
- Broadcast: `192.168.40.127`

## 6. Complete FLSM Allocation Table

| Department | Network | Usable Host Range | Broadcast |
|---|---|---|---|
| Administration | 192.168.40.0/27 | .1 – .30 | .31 |
| HR | 192.168.40.32/27 | .33 – .62 | .63 |
| IT | 192.168.40.64/27 | .65 – .94 | .95 |
| Accounts | 192.168.40.96/27 | .97 – .126 | .127 |

All four subnets have:

- Same prefix: `/27`
- Same subnet mask: `255.255.255.224`
- Same total addresses: 32
- Same usable addresses: 30

## 7. Address Utilization and Wastage

FLSM provides equal capacity to every department.

However, departments may not use all available addresses.

| Department | Required Hosts | Available | Unused |
|---|---:|---:|---:|
| Administration | 20 | 30 | 10 |
| HR | 15 | 30 | 15 |
| IT | 25 | 30 | 5 |
| Accounts | 18 | 30 | 12 |
| **Total** | **78** | **120** | **42** |

Total allocated usable capacity:

`4 × 30 = 120`

Total required host addresses:

`20 + 15 + 25 + 18 = 78`

Unused usable capacity:

`120 - 78 = 42`

This is an important FLSM design trade-off.

## 8. Advantages and Disadvantages of FLSM

### Advantages

1. Simple network design.
2. Easy subnet calculation.
3. Consistent subnet masks.
4. Easier IP allocation and documentation.
5. Suitable for networks with similar department sizes.

### Disadvantages

1. Can waste IP addresses.
2. Small departments receive the same capacity as large departments.
3. Less flexible than VLSM.
4. May consume more address space than necessary.

## 9. FLSM vs VLSM

| Feature | FLSM | VLSM |
|---|---|---|
| Full Form | Fixed Length Subnet Mask | Variable Length Subnet Mask |
| Prefix Length | Same for all subnets | Can differ |
| Subnet Capacity | Equal | Different |
| Address Efficiency | Can waste addresses | More efficient allocation |
| Complexity | Simpler | Requires more planning |
| Best Use | Similar-sized networks | Different-sized networks |

FLSM and VLSM are both subnetting techniques. Their main difference is how subnet sizes are allocated.

## 10. Professional Network Engineer Verification

Before implementing an FLSM design, verify:

- Every subnet has the same prefix length.
- Network addresses align with valid subnet boundaries.
- Usable host ranges do not overlap.
- Broadcast addresses are correct.
- Every subnet belongs to the parent network.
- Each department has sufficient host capacity.
- Enough address space remains for future expansion.

### Important Boundary Verification Rule

The next network address is one greater than the previous broadcast address.

Example:

- Previous broadcast: `192.168.60.95`
- Next network: `192.168.60.96`

This simple check helps identify incorrect subnet boundaries and overlapping allocations.

## 11. Practical Knowledge Check

A company receives the following parent network:

`192.168.60.0/24`

The company has four departments:

| Department | Required Hosts |
|---|---:|
| Sales | 20 |
| HR | 12 |
| IT | 25 |
| Support | 18 |

### Tasks

1. Select the required prefix length.
2. Calculate the subnet mask.
3. Calculate the block size.
4. Calculate all four subnet network addresses.
5. Find each subnet's first usable IP.
6. Find each subnet's last usable IP.
7. Find each subnet's broadcast address.
8. Calculate the total number of unused usable host addresses.

### Verified Solution

| Department | Network | First Usable | Last Usable | Broadcast |
|---|---|---|---|---|
| Sales | 192.168.60.0/27 | 192.168.60.1 | 192.168.60.30 | 192.168.60.31 |
| HR | 192.168.60.32/27 | 192.168.60.33 | 192.168.60.62 | 192.168.60.63 |
| IT | 192.168.60.64/27 | 192.168.60.65 | 192.168.60.94 | 192.168.60.95 |
| Support | 192.168.60.96/27 | 192.168.60.97 | 192.168.60.126 | 192.168.60.127 |

**Prefix:** `/27`

**Subnet Mask:** `255.255.255.224`

**Block Size:** `32`

Total usable capacity:

`4 × 30 = 120`

Total required hosts:

`20 + 12 + 25 + 18 = 75`

Unused usable addresses:

`120 - 75 = 45`

### Common Mistake Identified

An incorrect allocation might use:

`192.168.60.95/27`

as the fourth subnet network address.

This is incorrect because `.95` is the broadcast address of the third subnet.

The correct fourth subnet begins at:

`192.168.60.96/27`

Always verify subnet boundaries before assigning addresses.

