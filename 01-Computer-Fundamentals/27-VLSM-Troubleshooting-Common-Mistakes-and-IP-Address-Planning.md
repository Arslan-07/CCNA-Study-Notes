
# Lesson 33 — VLSM Troubleshooting, Common Mistakes & IP Address Planning

## Repetition Review

Previous lessons already covered:

- Lesson 28: Subnetting Fundamentals
- Lesson 29: Subnetting Calculation Method
- Lesson 30: Equal-Size Subnetting (FLSM)
- Lesson 31: VLSM Subnetting Fundamentals
- Lesson 32: Complete VLSM Subnet Calculation & Allocation Practice

This lesson focuses on new practical troubleshooting skills rather than repeating subnetting calculations.

**New topics:**
- Invalid network address detection
- Overlapping subnet detection
- Insufficient host capacity
- Incorrect subnet mask
- Incorrect default gateway
- Parent network violations
- DHCP scope problems
- Professional IP address planning
- Network troubleshooting workflow

---

## 1. Why VLSM Troubleshooting Is Important

A network engineer's responsibility is not limited to calculating subnets. They must also verify that the network design is correct before implementation.

Incorrect subnet planning can cause:

- IP address conflicts.
- Overlapping networks.
- Incorrect default gateways.
- Communication failures.
- DHCP allocation problems.
- Wasted IP address space.

**Real-world example:**

A company has three departments:

| Department | Network |
|---|---|
| Sales | `192.168.20.0/25` |
| HR | `192.168.20.64/26` |
| IT | `192.168.20.128/27` |

At first glance, the addressing plan looks reasonable. However, Sales and HR overlap.

A network engineer must identify and correct this problem before implementation.

## 2. Troubleshooting Invalid Network Addresses

A subnet must start at a valid network boundary.

Consider:

`192.168.10.200/27`

A `/27` subnet has a block size of 32.

Valid network boundaries:

```text
0, 32, 64, 96, 128, 160, 192, 224
```

Therefore, `192.168.10.200/27` is not a valid network address.

The correct subnet containing this address is:

| Detail | Value |
|---|---|
| Network | `192.168.10.192/27` |
| First usable | `192.168.10.193` |
| Last usable | `192.168.10.222` |
| Broadcast | `192.168.10.223` |

**Troubleshooting rule:** Always verify the network address against the subnet's block size.

## 3. Troubleshooting Overlapping Subnets

Overlapping subnets occur when two subnet ranges share one or more IP addresses.

### Problem Example

A company has the parent network:

`192.168.50.0/24`

An engineer allocates:

| Department | Allocated Subnet |
|---|---|
| Sales | `192.168.50.0/25` |
| HR | `192.168.50.64/26` |
| IT | `192.168.50.128/27` |

Let's identify the address ranges.

**Sales:**

- Network: `192.168.50.0`
- Usable: `192.168.50.1 – 192.168.50.126`
- Broadcast: `192.168.50.127`

**HR:**

- Network: `192.168.50.64`
- Usable: `192.168.50.65 – 192.168.50.126`
- Broadcast: `192.168.50.127`

**Problem:** Sales and HR overlap because both subnets cover part of the same address space.

### Corrected Allocation

| Department | Correct Network | Usable Range | Broadcast |
|---|---|---|---|
| Sales | `192.168.50.0/25` | `.1 – .126` | `.127` |
| HR | `192.168.50.128/26` | `.129 – .190` | `.191` |
| IT | `192.168.50.192/27` | `.193 – .222` | `.223` |

Now all three subnets are non-overlapping.

## 4. Troubleshooting Insufficient Host Capacity

A subnet must provide enough usable IP addresses for the required hosts.

### Problem Example

A department requires 50 usable host addresses.

An engineer assigns:

`192.168.30.0/27`

A `/27` provides:

- Total addresses: 32
- Usable hosts: 30

**Problem:** The department requires 50 hosts, but the subnet supports only 30.

### Correct Solution

Use `/26`.

- Total addresses: 64
- Usable hosts: 62

Correct allocation:

`192.168.30.0/26`

This subnet supports the department's requirement.

## 5. Troubleshooting Incorrect Subnet Mask

An IP address and subnet mask must match the planned network.

### Problem Example

A PC is configured with:

- IP address: `192.168.40.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.40.1`

However, the department's actual subnet is:

`192.168.40.0/26`

Correct subnet mask:

`255.255.255.192`

The PC has an incorrect subnet mask.

### Why Is This a Problem?

The PC may consider addresses outside its actual subnet to be local destinations.

This can cause incorrect packet forwarding and communication failures.

### Correct Configuration

| Setting | Correct Value |
|---|---|
| IP Address | `192.168.40.10` |
| Subnet Mask | `255.255.255.192` |
| Default Gateway | `192.168.40.1` |

## 6. Troubleshooting Incorrect Default Gateway

The default gateway must belong to the same subnet as the host.

### Problem Example

Network:

`192.168.60.0/26`

PC configuration:

| Setting | Address |
|---|---|
| IP Address | `192.168.60.10` |
| Subnet Mask | `255.255.255.192` |
| Default Gateway | `192.168.60.65` |

The gateway `192.168.60.65` belongs to another `/26` subnet.

**Problem:** Incorrect default gateway.

### Correct Configuration

Use a gateway within the same subnet:

- IP: `192.168.60.10`
- Mask: `255.255.255.192`
- Gateway: `192.168.60.1`

The gateway must also be configured and reachable on the actual router or Layer 3 interface.

## 7. Troubleshooting Parent Network Violations

Every allocated subnet must belong to the original parent network.

### Problem Example

Parent network:

`192.168.100.0/24`

An engineer allocates:

`192.168.101.0/26`

This subnet is outside the parent network.

### Correct Approach

Allocate a subnet inside:

`192.168.100.0 – 192.168.100.255`

For example:

`192.168.100.0/26`

Always verify the entire subnet range, not just its starting IP address.

## 8. Troubleshooting DHCP Scope Problems

DHCP automatically assigns IP configuration to clients.

A DHCP scope must match the subnet where the clients are connected.

### Problem Example

Department subnet:

`192.168.70.0/26`

Correct gateway:

`192.168.70.1`

But the DHCP server is configured to distribute:

`192.168.70.100 – 192.168.70.200`

This range is not entirely within the subnet.

The subnet's usable range is:

`192.168.70.1 – 192.168.70.62`

### Correct DHCP Scope Example

- Network: `192.168.70.0/26`
- Subnet mask: `255.255.255.192`
- Gateway: `192.168.70.1`
- DHCP pool: `192.168.70.10 – 192.168.70.62`

Ensure the gateway and other reserved addresses are excluded from dynamic allocation.

## 9. VLSM Troubleshooting Checklist

Before implementing a VLSM design, check:

| Check | What to Verify |
|---|---|
| Host capacity | Enough usable addresses |
| Network boundary | Valid subnet starting address |
| Subnet mask | Correct prefix and mask |
| Overlap | No shared address ranges |
| Parent network | All allocations within parent |
| Gateway | Gateway belongs to subnet |
| DHCP | Correct scope and exclusions |
| Broadcast | Correct broadcast address |
| Documentation | All assignments recorded |

## 10. Professional IP Address Planning

A professional network engineer should maintain a centralized IP Address Management (IPAM) record or an organized IP addressing spreadsheet.

This makes it easier to track:

- Allocated networks.
- Available address ranges.
- Department gateways.
- VLAN assignments.
- DHCP scopes.
- Reserved IP addresses.
- Network changes.

### Example IP Address Management Table

| Department | VLAN | Network | Gateway | DHCP Range | Status |
|---|---:|---|---|---|---|
| ADMIN | 10 | `192.168.0.0/25` | `192.168.0.1` | `.10 – .126` | Allocated |
| HR | 20 | `192.168.0.128/26` | `192.168.0.129` | `.140 – .190` | Allocated |
| IT | 30 | `192.168.0.192/27` | `192.168.0.193` | `.200 – .222` | Allocated |
| CCTV | 40 | `192.168.1.32/29` | `192.168.1.33` | Reserved/static | Allocated |

*Note: DHCP ranges are illustrative and exclude the gateway addresses.*

## 11. Practical Troubleshooting Tools

When a network has addressing problems, use the appropriate commands.

### Windows Commands

| Command | Purpose |
|---|---|
| `ipconfig` | View IP configuration |
| `ipconfig /all` | View detailed adapter configuration |
| `ipconfig /release` | Release DHCP address |
| `ipconfig /renew` | Request a new DHCP address |
| `ping` | Test reachability |
| `tracert` | Trace the network path |
| `arp -a` | View ARP entries |

### Cisco IOS Commands

| Command | Purpose |
|---|---|
| `show ip interface brief` | Check interface status and IP addresses |
| `show running-config` | Inspect current configuration |
| `show ip route` | Check routing table |
| `show ip interface` | Inspect interface details |
| `show ip dhcp binding` | View DHCP-assigned addresses |
| `show ip dhcp pool` | Inspect DHCP pool utilization |

**Important:** These commands help investigate configuration and connectivity problems. They do not automatically detect every possible VLSM overlap. You must compare the actual network ranges.

## 12. Troubleshooting Workflow

Use this process when investigating an IP addressing issue:

1. Identify the affected department or device.
2. Check its IP address.
3. Verify the subnet mask.
4. Calculate its actual network and broadcast addresses.
5. Check the default gateway.
6. Compare the subnet against the IP addressing plan.
7. Check for overlapping allocations.
8. Inspect DHCP configuration if applicable.
9. Verify interfaces and routing.
10. Test connectivity and document the result.

### Practical Example

A PC cannot communicate with another department.

Start with:

```bash
ipconfig /all
```

Check:

- IP address
- Subnet mask
- Default gateway
- DHCP configuration

Then test:

```bash
ping 127.0.0.1
ping <own-IP-address>
ping <default-gateway>
ping <remote-PC-IP>
```

If the gateway responds but the remote PC does not, investigate routing, VLAN configuration, ACLs and the remote network.
