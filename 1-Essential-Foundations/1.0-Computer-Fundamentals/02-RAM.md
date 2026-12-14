# Lesson 02 — RAM (Random Access Memory)

**Section:** Computer Hardware Fundamentals

---

## 1. What Is RAM?

RAM stands for **Random Access Memory**. It is the computer's main working memory. It temporarily holds data and program instructions that the CPU needs while applications are running.

RAM provides fast access to active information. It is **volatile memory**, which means its contents are normally lost when the computer is powered off.

### Simple Example

When you open a web browser, the operating system loads the required application data from storage into RAM. The CPU can then access the instructions and data it needs while the browser is running.

---

## 2. How Does RAM Work?

RAM works as temporary working space for a computer. When an application is opened, the operating system loads the required program data from long-term storage into RAM.

The CPU accesses the required instructions and data through the computer's memory hierarchy, which includes CPU registers, cache and main memory.

### Basic Working Process

1. **Application Launch:** You open an application.
2. **Data Loading:** The operating system loads the required application data from an SSD or HDD into RAM.
3. **CPU Access:** The CPU retrieves the required instructions and data through the memory system.
4. **Processing:** The CPU executes instructions and performs the required operations.
5. **Active Data:** RAM continues to hold data that applications need while they are running.

### How CPU, RAM and Storage Work Together

The following diagram shows a simplified relationship between these components:

```text
+---------------------------+
|      STORAGE (SSD/HDD)    |
|   Applications and Files  |
+---------------------------+
              |
              | Required data is loaded
              v
+---------------------------+
|           RAM             |
|    Active Data and        |
|    Instructions           |
+---------------------------+
              |
              | CPU accesses required data
              v
+---------------------------+
|           CPU             |
|   Executes Instructions   |
|   and Processes Data      |
+---------------------------+
```

### Example — Opening a Web Browser

| Step | What Happens |
|---|---|
| 1. Open | You click the browser icon. |
| 2. Load | The operating system loads the required application data from storage into RAM. |
| 3. Access | The CPU accesses the required instructions and data. |
| 4. Run | The browser starts and displays its interface. |
| 5. Continue | RAM holds active browser data while you use it. |

**Important:** RAM stores data temporarily; it does not perform instruction execution. The CPU performs the actual processing.

---

## 3. Types of RAM

RAM is available in different types. Two important categories are **SRAM** and **DRAM**.

### 3.1 Static RAM (SRAM)

SRAM stands for **Static Random Access Memory**.

- Stores data using electronic circuits called flip-flops.
- Does not require periodic refreshing while power is supplied.
- Is generally faster and more expensive than DRAM.
- Commonly used for CPU cache memory.

### 3.2 Dynamic RAM (DRAM)

DRAM stands for **Dynamic Random Access Memory**.

- Stores data using capacitors and transistors.
- Requires periodic refreshing to retain stored data.
- Is generally less expensive and available in higher capacities than SRAM.
- Commonly used as a computer's main system memory.

### SRAM vs DRAM

| Feature | SRAM | DRAM |
|---|---|---|
| Full Form | Static RAM | Dynamic RAM |
| Storage Method | Flip-flop circuits | Capacitors and transistors |
| Refreshing | Not periodically required | Periodically required |
| Speed | Generally faster | Generally slower |
| Cost | More expensive | Less expensive |
| Common Use | CPU cache | Main system memory |

### What Are DDR4 and DDR5?

DDR stands for **Double Data Rate**. DDR memory is a type of SDRAM (Synchronous Dynamic Random Access Memory).

Common generations include:

- DDR3
- DDR4
- DDR5

DDR4 and DDR5 are different memory generations with differences in performance, capacity and electrical characteristics. They are not interchangeable in ordinary motherboard memory slots.

**Important:** SRAM and DRAM describe memory technologies, while DDR4 and DDR5 identify generations of synchronous DRAM used in system memory.

---

## 4. RAM vs Storage

RAM and storage both hold data, but they serve different purposes.

RAM provides temporary working space for active tasks, while storage keeps files and applications for long-term use.

### Comparison — RAM vs Storage

| Feature | RAM | Storage |
|---|---|---|
| Purpose | Holds active data temporarily | Keeps files and applications long-term |
| Volatility | Volatile | Non-volatile |
| Power Off | Contents are normally lost | Data is retained |
| Speed | Generally faster to access | Generally slower than RAM |
| Typical Capacity | Usually smaller | Usually larger |
| Examples | DDR4, DDR5 memory | SSD, HDD |

### Real-World Example

Imagine that you are editing a document in Microsoft Word:

1. The document file is stored on your SSD or HDD.
2. When you open it, the operating system loads the required data into RAM.
3. The CPU processes your typing, formatting and other actions.
4. When you save the document, the updated file is written to storage.

**Remember:**
- RAM = Temporary working memory.
- SSD/HDD = Long-term storage.

---

## 5. Why Is RAM Important?

RAM is important because it keeps active data readily available to the CPU.

Having sufficient RAM helps the operating system and applications work smoothly, especially when several programs are open.

### Main Reasons RAM Is Important

1. **Faster Access to Active Data:** RAM allows the CPU to access currently needed information more quickly than repeatedly retrieving it from long-term storage.
2. **Multitasking:** RAM provides working space for multiple applications running at the same time.
3. **System Responsiveness:** Sufficient RAM helps reduce delays when switching between applications and performing everyday tasks.
4. **Support for Demanding Workloads:** Virtual machines, databases, development environments and network simulators can require significant memory.
5. **Efficient Application Operation:** RAM holds the data and instructions needed by active applications.

### Example — Network Engineer's Workstation

A Network Engineer may use several applications simultaneously:

- Cisco Packet Tracer
- A web browser
- Visual Studio Code
- Documentation tools
- Virtual machines

Each running application uses system memory. If available RAM is insufficient, the computer may become slow, especially when several resource-intensive applications are running.

### What Happens When RAM Is Insufficient?

When physical RAM becomes limited, the operating system may use part of the storage drive as **virtual memory**.

In Windows, virtual memory is managed through mechanisms that include a paging file.

Because SSDs and HDDs are generally slower than physical RAM, heavy paging can reduce system performance.

**Important:** Virtual memory helps the operating system manage memory demands, but it is not a complete replacement for physical RAM.

---

## 6. Practical — Check Your Computer's RAM

You can inspect installed memory information using Windows.

### Method 1 — Task Manager

1. Press `Ctrl + Shift + Esc`.
2. Open the **Performance** tab.
3. Select **Memory**.
4. Review the following information:
   - Total installed memory
   - Memory currently in use
   - Available memory
   - Memory speed
   - Number of memory slots used (when reported)
   - Hardware reserved memory

### Method 2 — PowerShell

Open PowerShell and execute:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer, Capacity, Speed, ConfiguredClockSpeed, PartNumber
```

### Understanding the Output

| Property | Meaning |
|---|---|
| Manufacturer | Memory module manufacturer |
| Capacity | Capacity of an individual memory module, in bytes |
| Speed | Reported memory speed in MHz |
| ConfiguredClockSpeed | Configured memory clock speed in MHz, when reported |
| PartNumber | Memory module model or part number |

### Method 3 — Check Total Installed RAM

Execute:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object @{Name="TotalRAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}
```

This command displays the total physical memory reported by Windows in gigabytes.

**Note:** Available memory and usable memory may differ from the installed physical capacity because some memory can be reserved for hardware or system use.

---

## 7. Quick Revision

| Topic | Key Point |
|---|---|
| RAM | Temporary working memory used by active applications. |
| Volatile Memory | RAM normally loses its contents when power is off. |
| Working Process | Application data is loaded from storage into RAM for CPU access. |
| SRAM | Fast memory commonly used for CPU cache. |
| DRAM | Memory commonly used as main system RAM. |
| DDR4/DDR5 | Generations of synchronous DRAM. |
| RAM vs Storage | RAM is temporary; storage keeps data long-term. |
| Multitasking | RAM provides working space for multiple active applications. |
| Insufficient RAM | Can cause slow performance and increased paging. |
| Virtual Memory | Uses storage-backed mechanisms to support memory management. |

---

## 8. Knowledge Check

1. What is the main purpose of RAM?
2. What happens to the contents of RAM when a computer is powered off?
3. What is the main difference between RAM and storage?
4. What is the difference between SRAM and DRAM?
5. Why can insufficient RAM make a computer slow?
6. Why might a Network Engineer need sufficient RAM when using virtual machines?
7. What is the difference between DDR4 and DDR5?

---

**Learning Method:** Learn → Understand → Verify → Document → Publish

**Next Lesson:** Lesson 03 — ROM (Read-Only Memory)
