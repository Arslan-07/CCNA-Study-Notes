
# Lesson 24 — Subnetting Calculation Method (Step-by-Step)

## 1. Learning Objectives

After completing this lesson, you should be able to:

1. Identify subnetting requirements.
2. Determine a suitable prefix length.
3. Calculate subnet boundaries.
4. Identify network, usable host range, and broadcast addresses.
5. Verify subnet calculations.
6. Document IP address allocations professionally.

## 2. Network Engineer's Subnetting Workflow

Follow this sequence when solving subnetting problems:

1. **Identify Requirements:** Understand the given network and required number of hosts or subnets.
2. **Select Prefix Length:** Determine the appropriate subnet size.
3. **Calculate Subnet Boundaries:** Identify network and broadcast addresses.
4. **Verify Address Range:** Check usable host addresses and subnet boundaries.
5. **Document Allocation:** Record the subnet information in an IP allocation table.

## 3. Worked Example — Host Requirement

A company has the following network:

`192.168.20.0/24`

The Network Engineer needs a subnet for 50 devices.

Calculate:

- Suitable prefix length.
- Subnet mask.
- Network address.
- First usable IP.
- Last usable IP.
- Broadcast address.

### Step 1: Identify the Requirement

Required usable host addresses:

`50`

### Step 2: Determine the Required Host Bits

We need enough host bits to support at least 50 usable addresses.

| Host Bits | Total Addresses | Usable Addresses |
|---:|---:|---:|
| 5 | 32 | 30 |
| 6 | 64 | 62 |
| 7 | 128 | 126 |

Six host bits are sufficient because they provide 62 usable host addresses.

### Step 3: Calculate Prefix Length

IPv4 contains 32 bits.

Formula:

`Prefix Length = 32 - Host Bits`

Calculation:

`32 - 6 = 26`

Required prefix:

`/26`

Subnet mask:

`255.255.255.192`

### Step 4: Calculate Block Size

The interesting octet is the fourth octet.

Formula:

`Block Size = 256 - Interesting Octet Mask`

Calculation:

`256 - 192 = 64`

Block size:

`64`

Subnet boundaries:

| Subnet Number | Network Address |
|---:|---|
| 1 | 192.168.20.0 |
| 2 | 192.168.20.64 |
| 3 | 192.168.20.128 |
| 4 | 192.168.20.192 |

### Step 5: Identify the Address Range

The first subnet is:

`192.168.20.0/26`

| Address Type | IP Address |
|---|---|
| Network Address | 192.168.20.0 |
| First Usable IP | 192.168.20.1 |
| Last Usable IP | 192.168.20.62 |
| Broadcast Address | 192.168.20.63 |

The subnet provides 62 usable host addresses.

Therefore, it satisfies the requirement of 50 devices.

## 4. Verify the Calculation

A Network Engineer should verify the result instead of relying only on the final answer.

Check the following:

1. Prefix `/26` corresponds to subnet mask `255.255.255.192`.
2. Block size is 64.
3. Network address `.0` is a valid subnet boundary.
4. Broadcast address `.63` comes immediately before the next subnet `.64`.
5. Usable host range is `.1` through `.62`.
6. The subnet provides 62 usable host addresses.
7. The required 50 devices fit within the available host capacity.

## 5. IP Allocation Documentation

Network Engineers document subnet calculations to maintain accurate IP addressing records.

Example allocation table:

| Field | Value |
|---|---|
| Parent Network | 192.168.20.0/24 |
| Department | Example Department |
| Required Hosts | 50 |
| Allocated Prefix | /26 |
| Subnet Mask | 255.255.255.192 |
| Network Address | 192.168.20.0 |
| Usable Range | 192.168.20.1–192.168.20.62 |
| Broadcast Address | 192.168.20.63 |
| Total Usable Capacity | 62 |
| Remaining Usable Capacity | 12 |

Remaining capacity:

`62 - 50 = 12`

The subnet has 12 additional usable host addresses.

## 6. Important Calculation Rules

- Always identify the actual host requirement before selecting a prefix.
- Choose a subnet that provides enough usable addresses.
- Verify the subnet mask against the selected prefix.
- Calculate the correct subnet boundary.
- Network and broadcast addresses are not normally assigned to individual hosts in conventional IPv4 subnets.
- Verify that the calculated range remains inside the parent network.
- Document allocations to avoid future subnet overlap.
