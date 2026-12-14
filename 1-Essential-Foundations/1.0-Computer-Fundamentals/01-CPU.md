
# LESSON 01 Computer Hardware Fundamentals
## CPU (Central Processing Unit)

---

## 1. What is a CPU?

CPU stands for **Central Processing Unit**. It is the main processing component of a computer system. It is commonly known as the **brain of the computer**.

The CPU executes program instructions, processes data, performs arithmetic and logical operations, and coordinates with other hardware components. It also executes instructions belonging to the operating system and applications.

### Simple Example

When we open the Calculator application and enter `10 + 20`, the CPU executes the required instructions to perform the calculation. The result, `30`, is then displayed on the screen.

---

## 2. How Does a CPU Work?

The CPU processes instructions by following a basic process called the **Fetch–Decode–Execute Cycle**.

This cycle has three main steps:

### Fetch–Decode–Execute Cycle

1. **FETCH** – Get the instruction.
2. **DECODE** – Understand the instruction.
3. **EXECUTE** – Perform the instruction.

The cycle repeats for the next instruction.

### 2.1. Fetch — Get the Instruction

Fetch means getting the next instruction that the CPU needs to process. The CPU retrieves instructions through the memory hierarchy. Instructions may be available in CPU cache or fetched from RAM when needed.

**Example:**

When we use a Calculator to calculate `10 + 20`, the CPU needs to get the required instruction to perform the addition.

### 2.2. Decode — Understand the Instruction

Decode means understanding what the instruction tells the CPU to do.

The CPU identifies:

- What operation is required?
- Which values are needed?
- Which processing unit is required?

**Example:**

The CPU understands that it needs to add `10` and `20`.

### 2.3. Execute — Perform the Instruction

Execute means performing the operation according to the instruction. The CPU uses the appropriate processing unit to perform the required task.

**Example:**

The CPU performs the addition:

`10 + 20 = 30`

The result is made available to the Calculator application.

### 2.4. Complete Example: How CPU Calculates 10 + 20

Imagine that we open the Calculator application and enter `10 + 20`.

| Step | What Happens |
|---|---|
| Fetch | CPU gets the required instructions. |
| Decode | CPU understands that addition is required. |
| Execute | CPU calculates `10 + 20`. |
| Result | The result `30` becomes available and is displayed on the screen. |

> **Important Note:** Fetch–Decode–Execute is a simplified model of CPU instruction processing. Modern CPUs use advanced technologies such as pipelining and can process multiple instructions at different stages.

---

## 3. Main Components of a CPU

A CPU has three important components:

### 3.1. ALU (Arithmetic Logic Unit)

The ALU performs mathematical and logical operations.

- **Arithmetic:** Addition, subtraction, multiplication and division.
- **Logical:** Comparisons such as greater than, less than and equal to.

**Example:** Calculating `10 + 20`.

### 3.2. CU (Control Unit)

The Control Unit manages and coordinates CPU operations.

- Controls instruction processing.
- Directs other CPU components.
- Coordinates the movement of data between components.

**Example:** It directs the appropriate CPU components to perform an addition operation.

### 3.3. Registers

Registers are very small and very fast storage locations inside the CPU.

They temporarily hold data, instructions, memory addresses and intermediate results needed during processing.

**Example:** Registers can temporarily hold the numbers `10` and `20` while the CPU performs addition.

### CPU Components Summary

| Component | Main Function |
|---|---|
| ALU | Performs calculations and comparisons. |
| Control Unit | Controls and coordinates CPU operations. |
| Registers | Temporarily hold data and instructions. |

**Remember:** ALU calculates, CU controls, and registers temporarily store information.

---

## 4. CPU Specifications

CPU specifications describe its performance, capabilities and processing features.

| Specification | Explanation |
|---|---|
| Clock Speed | Number of clock cycles per second, measured in GHz. |
| Cores | Independent physical processing units inside a CPU. |
| Threads | Execution paths supported by the CPU. |
| Cache Memory | Small, high-speed memory used to access frequently needed data quickly. |
| Architecture | CPU design and instruction-set architecture, such as x86-64 or ARM. |
| TDP | A thermal design guideline used for cooling-system planning, not a direct measurement of maximum power consumption. |

### Important Technical Terms

- **Clock Speed:** A 3.0 GHz CPU has a clock frequency of 3 billion cycles per second. One cycle does not necessarily mean one instruction.
- **Cores:** More cores can help a CPU handle multiple tasks efficiently, depending on the workload.
- **Threads:** A CPU with 4 cores and 8 logical processors can support 8 logical execution contexts.
- **Cache:** L1 is generally the smallest and fastest cache; L2 and L3 are generally larger.

---

## 5. What Is the Role of a CPU in Networking?

CPU plays an important role in networking devices such as routers, switches, firewalls and servers.

### Main Networking Responsibilities

1. **Routing Decisions:** Helps process routing protocols and maintain routing information.
2. **Network Management:** Handles management tasks such as monitoring and configuration.
3. **Control Plane:** Processes control information used to make network decisions.
4. **Security Operations:** Handles certain firewall, access-control and security functions.
5. **Protocol Processing:** Processes network protocols and management messages.

### Example — Router

A router uses its CPU to process routing protocol information and manage its operation.

### Important Technical Note

Not every network packet is processed directly by the CPU. Many modern routers and switches use specialized hardware, such as **ASICs**, to forward packets efficiently.

- **CPU:** Commonly handles control-plane and management tasks.
- **ASIC:** Accelerates packet forwarding in many networking devices.

---

## 6. Practical — Check Your Computer's CPU

You can check your CPU information using Windows.

### Method 1 — Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the **Performance** tab.
3. Select **CPU**.
4. Check the following information:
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

### What These Values Mean

| Property | Meaning |
|---|---|
| Name | CPU model |
| NumberOfCores | Number of physical cores |
| NumberOfLogicalProcessors | Number of logical processors |
| MaxClockSpeed | Reported maximum clock speed in MHz |

### Method 3 — Check Current CPU Speed

Execute:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, CurrentClockSpeed, MaxClockSpeed
```

> **Note:** These PowerShell values are reported by Windows. MaxClockSpeed is not necessarily the CPU's maximum Turbo frequency.

---

## 7. Quick Revision

| Topic | Key Points |
|---|---|
| CPU | Executes instructions and processes data. |
| CPU Cycle | Fetch → Decode → Execute. |
| ALU | Performs calculations and logical operations. |
| CU | Controls CPU operations. |
| Registers | Hold temporary processing information. |
| Clock Speed | Measured in GHz. |
| Cores | Physical processing units. |
| Threads | Logical execution paths. |
| Cache Memory | Stores frequently needed data for faster access. |
| Architecture | Defines CPU design and instruction set. |
| Networking | Supports control, management and processing tasks. |

---

**End of Lesson 01 — CPU (Central Processing Unit)**
