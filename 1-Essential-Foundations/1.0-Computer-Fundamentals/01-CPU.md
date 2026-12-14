# Lesson 01 — CPU (Central Processing Unit)

**Section:** Computer Hardware Fundamentals

## 1. What Is a CPU?

CPU stands for **Central Processing Unit**. It is the main processing component of a computer system and is commonly known as the **brain of the computer**.

The CPU executes program instructions, processes data, performs arithmetic and logical operations, and coordinates with other hardware components. It also executes instructions belonging to the operating system and applications.

### Simple Example

When we open the Calculator application and enter `10 + 20`, the CPU executes the required instructions to perform the calculation. The result, `30`, is then made available to the application and displayed on the screen.

---

## 2. How Does a CPU Work?

The CPU processes instructions through a basic process called the **Fetch–Decode–Execute Cycle**.

This simplified cycle has three main stages:

1. **Fetch** — Retrieve the next instruction.
2. **Decode** — Understand the instruction.
3. **Execute** — Perform the required operation.

The cycle repeats as the CPU processes further instructions.

### 2.1 Fetch — Retrieve the Instruction

Fetch means retrieving the next instruction that the CPU needs to process.

Instructions are retrieved through the memory hierarchy. They may already be available in CPU cache or need to be fetched from RAM.

**Example:** When using Calculator, the CPU retrieves the instructions required to perform an addition operation.

### 2.2 Decode — Understand the Instruction

Decode means interpreting the instruction to determine what operation needs to be performed.

The CPU identifies:

- What operation is required?
- Which data or operands are needed?
- Which processing resources are required?

**Example:** The CPU interprets an instruction that requires adding two values.

### 2.3 Execute — Perform the Instruction

Execute means carrying out the operation specified by the instruction.

The CPU uses the appropriate processing resources to perform the required task.

**Example:**

`10 + 20 = 30`

The result becomes available to the Calculator application.

### 2.4 Complete Example — Calculating 10 + 20

| Stage | What Happens |
|---|---|
| Fetch | CPU retrieves the required instructions. |
| Decode | CPU interprets the instruction as an addition operation. |
| Execute | CPU performs the calculation. |
| Result | The result `30` becomes available to the application. |

> **Important:** Fetch–Decode–Execute is a simplified model of instruction processing. Modern CPUs use advanced techniques such as pipelining, instruction-level parallelism and out-of-order execution to improve performance.

---

## 3. Main Components of a CPU

Three important components traditionally used to explain CPU operation are:

### 3.1 Arithmetic Logic Unit (ALU)

The ALU performs arithmetic and logical operations.

**Arithmetic operations:**
- Addition
- Subtraction
- Multiplication
- Division

**Logical operations:**
- Comparisons such as greater than, less than and equal to.
- Boolean operations such as AND, OR and NOT.

**Example:** Performing the calculation `10 + 20`.

### 3.2 Control Unit (CU)

The Control Unit coordinates and controls CPU operations.

Its responsibilities include:

- Directing instruction processing.
- Coordinating CPU components.
- Controlling the movement of data between processing resources.

**Example:** The Control Unit helps coordinate the resources needed to execute an addition instruction.

### 3.3 Registers

Registers are very small and extremely fast storage locations inside the CPU.

They temporarily hold information required during processing, including:

- Data
- Instructions
- Memory addresses
- Intermediate results

**Example:** Registers can hold the operands and intermediate information required while the CPU performs a calculation.

### CPU Components Summary

| Component | Main Function |
|---|---|
| ALU | Performs arithmetic and logical operations. |
| Control Unit | Coordinates and controls CPU operations. |
| Registers | Temporarily hold processing information. |

**Remember:** ALU calculates, CU controls, and registers temporarily store information.

---

## 4. CPU Specifications

CPU specifications describe its capabilities, design and performance characteristics.

| Specification | Explanation |
|---|---|
| Clock Speed | Operating frequency measured in Hz, commonly GHz. |
| Cores | Independent physical processing units inside a CPU. |
| Threads | Logical execution contexts supported by a CPU. |
| Cache Memory | Small, high-speed memory that stores frequently needed instructions and data. |
| Architecture | CPU design and instruction-set architecture, such as x86-64 or ARM. |
| TDP | Thermal Design Power, a guideline used for designing the cooling system. |

### Important Technical Terms

**Clock Speed**

A 3.0 GHz CPU has a clock frequency of approximately 3 billion cycles per second.

One clock cycle does not necessarily represent one instruction. Actual performance also depends on CPU architecture, workload, core count and other factors.

**Cores**

Cores are physical processing units inside a CPU. Multiple cores allow a processor to handle multiple tasks or instruction streams more efficiently, depending on the workload.

**Threads**

Threads are logical execution contexts. For example, a CPU with 4 physical cores and support for 8 logical processors can expose 8 logical execution contexts to the operating system.

**Cache Memory**

Cache is high-speed memory located inside or closely integrated with the CPU.

- **L1 Cache:** Generally the smallest and fastest cache.
- **L2 Cache:** Usually larger than L1.
- **L3 Cache:** Often larger and may be shared among multiple CPU cores.

Cache helps reduce the time required to access frequently needed information.

**Architecture**

CPU architecture describes how a processor is designed and which instructions it supports.

Common examples include:

- x86-64
- ARM

**TDP (Thermal Design Power)**

TDP is a thermal design guideline used to help determine cooling requirements. It should not be treated as a direct measurement of maximum electrical power consumption.

---

## 5. Role of a CPU in Networking

The CPU plays an important role in networking devices such as:

- Routers
- Switches
- Firewalls
- Network servers

### Main Networking Responsibilities

1. **Routing Decisions:** Processes routing protocols and helps maintain routing information.
2. **Network Management:** Handles configuration, monitoring and management operations.
3. **Control Plane:** Processes control information used to make network decisions.
4. **Security Operations:** Handles certain firewall, access-control and security functions.
5. **Protocol Processing:** Processes network protocols and management messages.

### Example — Router

A router uses its CPU to process routing protocol information, maintain routing tables and manage its operation.

### CPU vs ASIC in Networking Devices

Not every network packet is processed directly by the CPU.

Many modern routers and switches use specialized hardware called **Application-Specific Integrated Circuits (ASICs)** to forward packets efficiently.

| Component | Main Responsibility |
|---|---|
| CPU | Commonly handles control-plane and management tasks. |
| ASIC | Accelerates packet forwarding in supported networking devices. |

**Important:** The division of work between the CPU and specialized forwarding hardware depends on the architecture and capabilities of the networking device.

---

## 6. Practical — Check Your Computer's CPU

Windows provides several ways to inspect CPU information.

### Method 1 — Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the **Performance** tab.
3. Select **CPU**.
4. Review the following information:
   - Processor name
   - Current speed
   - Base speed
   - Number of cores
   - Logical processors

### Method 2 — PowerShell

Open PowerShell and execute:

```powershell
Get-CimInstance Win32_Processor | Format-List Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
```

### Understanding the Output

| Property | Meaning |
|---|---|
| Name | CPU model name. |
| NumberOfCores | Number of physical CPU cores. |
| NumberOfLogicalProcessors | Number of logical processors reported to Windows. |
| MaxClockSpeed | Reported maximum clock speed in MHz. |

### Method 3 — Check Current CPU Speed

Execute:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, CurrentClockSpeed, MaxClockSpeed
```

**Note:** These values are reported by Windows. `MaxClockSpeed` is not necessarily the processor's maximum Turbo frequency. Actual CPU speed can change depending on workload, temperature and power settings.

---

## 7. Quick Revision

| Topic | Key Points |
|---|---|
| CPU | Executes instructions and processes data. |
| CPU Cycle | Fetch → Decode → Execute. |
| ALU | Performs arithmetic and logical operations. |
| Control Unit | Coordinates CPU operations. |
| Registers | Temporarily hold processing information. |
| Clock Speed | Operating frequency measured in GHz. |
| Cores | Physical processing units. |
| Threads | Logical execution contexts. |
| Cache Memory | Stores frequently needed data for faster access. |
| Architecture | Defines CPU design and instruction-set capabilities. |
| Networking | Supports control-plane, management and processing tasks. |
| ASIC | Accelerates packet forwarding in many networking devices. |

---
