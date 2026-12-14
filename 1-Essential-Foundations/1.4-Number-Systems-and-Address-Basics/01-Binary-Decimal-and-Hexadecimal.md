# Lesson 01 — Binary, Decimal and Hexadecimal Number Systems

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand the decimal, binary and hexadecimal number systems.
- Explain positional notation and place values.
- Convert binary numbers into decimal.
- Convert decimal numbers into binary.
- Convert decimal numbers into hexadecimal.
- Convert binary numbers into hexadecimal and hexadecimal into binary.
- Understand bits, nibbles, bytes and basic data-size units.
- Explain why binary and hexadecimal are important in computer networking.

---

## 2. Introduction to Number Systems

A number system is a method of representing numbers using a specific set of digits and rules.

Computers use different number systems to process, store and represent information.

The three important number systems for networking fundamentals are:

| Number System | Base | Digits Used |
|---|---:|---|
| Decimal | 10 | 0–9 |
| Binary | 2 | 0–1 |
| Hexadecimal | 16 | 0–9 and A–F |

### 2.1 Decimal Number System (Base 10)

The decimal number system is the standard number system used in everyday life.

It uses ten digits:

`0, 1, 2, 3, 4, 5, 6, 7, 8, 9`

Each position represents a power of 10.

**Example:**

`583`

| Digit | Position | Calculation | Value |
|---|---|---:|---:|
| 5 | Hundreds | 5 × 100 | 500 |
| 8 | Tens | 8 × 10 | 80 |
| 3 | Ones | 3 × 1 | 3 |

Total:

`500 + 80 + 3 = 583`

### 2.2 Binary Number System (Base 2)

The binary number system uses only two digits:

`0 and 1`

Computers represent and process digital information using binary states.

- `0` represents a low or off state in a simplified digital model.
- `1` represents a high or on state in a simplified digital model.

Each binary position represents a power of 2.

**Example:**

`1011`

| Binary Digit | Position | Calculation | Value |
|---|---|---:|---:|
| 1 | 2³ | 1 × 8 | 8 |
| 0 | 2² | 0 × 4 | 0 |
| 1 | 2¹ | 1 × 2 | 2 |
| 1 | 2⁰ | 1 × 1 | 1 |

Total:

`8 + 0 + 2 + 1 = 11`

Therefore:

`(1011)₂ = (11)₁₀`

### 2.3 Hexadecimal Number System (Base 16)

The hexadecimal number system uses sixteen symbols:

`0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`

Letters represent decimal values from 10 to 15.

| Hexadecimal | Decimal |
|---|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 8 | 8 |
| 9 | 9 |
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

Each hexadecimal position represents a power of 16.

**Example:**

`2F`

| Hex Digit | Position | Calculation | Value |
|---|---|---:|---:|
| 2 | 16¹ | 2 × 16 | 32 |
| F | 16⁰ | 15 × 1 | 15 |

Total:

`32 + 15 = 47`

Therefore:

`(2F)₁₆ = (47)₁₀`

---

## 3. Understanding Positional Values

In positional number systems, the value of a digit depends on:

1. The digit itself.
2. Its position.
3. The base of the number system.

### 3.1 Decimal Place Values

| Position | Power | Value |
|---|---:|---:|
| Thousands | 10³ | 1000 |
| Hundreds | 10² | 100 |
| Tens | 10¹ | 10 |
| Ones | 10⁰ | 1 |

### 3.2 Binary Place Values

Binary positions are calculated using powers of 2.

| Bit Position | Power | Decimal Value |
|---:|---:|---:|
| 7 | 2⁷ | 128 |
| 6 | 2⁶ | 64 |
| 5 | 2⁵ | 32 |
| 4 | 2⁴ | 16 |
| 3 | 2³ | 8 |
| 2 | 2² | 4 |
| 1 | 2¹ | 2 |
| 0 | 2⁰ | 1 |

**Important:** An 8-bit binary number has eight positions, with place values from 128 down to 1.

### 3.3 Hexadecimal Place Values

| Position | Power | Decimal Value |
|---:|---:|---:|
| 3 | 16³ | 4096 |
| 2 | 16² | 256 |
| 1 | 16¹ | 16 |
| 0 | 16⁰ | 1 |

---

## 4. Binary to Decimal Conversion

Binary-to-decimal conversion means converting a base-2 number into a base-10 number.

### 4.1 Conversion Method

Follow these steps:

1. Write the binary number.
2. Assign powers of 2 from right to left, starting with 2⁰.
3. Multiply each bit by its corresponding place value.
4. Add all the results.

### 4.2 Worked Example

Convert:

`110101₂`

| Binary Bit | Place Value | Calculation | Result |
|---|---:|---:|---:|
| 1 | 32 | 1 × 32 | 32 |
| 1 | 16 | 1 × 16 | 16 |
| 0 | 8 | 0 × 8 | 0 |
| 1 | 4 | 1 × 4 | 4 |
| 0 | 2 | 0 × 2 | 0 |
| 1 | 1 | 1 × 1 | 1 |

Add the results:

`32 + 16 + 0 + 4 + 0 + 1 = 53`

**Final Answer:**

`(110101)₂ = (53)₁₀`

---

## 5. Decimal to Binary Conversion

Decimal-to-binary conversion means converting a base-10 number into a base-2 number.

### 5.1 Repeated Division Method

Follow these steps:

1. Divide the decimal number by 2.
2. Record the remainder.
3. Divide the quotient by 2 again.
4. Continue until the quotient becomes 0.
5. Read the remainders from bottom to top.

### 5.2 Worked Example

Convert decimal `25` into binary.

| Division | Quotient | Remainder |
|---|---:|---:|
| 25 ÷ 2 | 12 | 1 |
| 12 ÷ 2 | 6 | 0 |
| 6 ÷ 2 | 3 | 0 |
| 3 ÷ 2 | 1 | 1 |
| 1 ÷ 2 | 0 | 1 |

Read the remainders from bottom to top:

`11001`

**Final Answer:**

`(25)₁₀ = (11001)₂`

### 5.3 Verify the Result

Convert `11001₂` back into decimal:

`16 + 8 + 0 + 0 + 1 = 25`

The conversion is correct.

---

## 6. Hexadecimal to Decimal Conversion

Hexadecimal-to-decimal conversion means converting a base-16 number into a base-10 number.

### 6.1 Conversion Method

1. Write the hexadecimal number.
2. Convert any letters (A–F) into their decimal values.
3. Assign powers of 16 from right to left.
4. Multiply each digit by its positional value.
5. Add the results.

### 6.2 Worked Example

Convert:

`3A₁₆`

| Hex Digit | Decimal Value | Position | Calculation |
|---|---:|---:|---:|
| 3 | 3 | 16¹ | 3 × 16 = 48 |
| A | 10 | 16⁰ | 10 × 1 = 10 |

Total:

`48 + 10 = 58`

**Final Answer:**

`(3A)₁₆ = (58)₁₀`

---

## 7. Decimal to Hexadecimal Conversion

Decimal-to-hexadecimal conversion means converting a base-10 number into a base-16 number.

### 7.1 Repeated Division Method

1. Divide the decimal number by 16.
2. Record the remainder.
3. Divide the quotient by 16 again.
4. Continue until the quotient becomes 0.
5. Read the remainders from bottom to top.
6. Convert remainders 10–15 into A–F.

### 7.2 Worked Example

Convert decimal `250` into hexadecimal.

| Division | Quotient | Remainder |
|---|---:|---:|
| 250 ÷ 16 | 15 | 10 (A) |
| 15 ÷ 16 | 0 | 15 (F) |

Read the remainders from bottom to top:

`FA`

**Final Answer:**

`(250)₁₀ = (FA)₁₆`

### 7.3 Verify the Result

`FA₁₆`

`F = 15` and `A = 10`

`(15 × 16) + (10 × 1) = 250`

The conversion is correct.

---

## 8. Binary and Hexadecimal Conversion

Binary and hexadecimal are closely related because one hexadecimal digit represents exactly four binary bits.

Four binary bits are called a **nibble**.

### 8.1 Binary to Hexadecimal Conversion

Follow these steps:

1. Start grouping binary digits from the right.
2. Divide the number into groups of four bits.
3. Add leading zeros to the left if the first group has fewer than four bits.
4. Convert each group into its hexadecimal equivalent.

**Worked Example:**

Convert:

`10111100₂`

Divide into groups of four:

`1011 1100`

| Binary Group | Decimal Value | Hexadecimal |
|---|---:|---|
| 1011 | 11 | B |
| 1100 | 12 | C |

**Final Answer:**

`(10111100)₂ = (BC)₁₆`

### 8.2 Hexadecimal to Binary Conversion

Replace each hexadecimal digit with its corresponding 4-bit binary value.

**Worked Example:**

Convert:

`A7₁₆`

| Hexadecimal | 4-Bit Binary |
|---|---|
| A | 1010 |
| 7 | 0111 |

Combine both groups:

`1010 0111`

**Final Answer:**

`(A7)₁₆ = (10100111)₂`

### 8.3 Hexadecimal and Binary Reference Table

| Decimal | Hexadecimal | 4-Bit Binary |
|---:|---|---|
| 0 | 0 | 0000 |
| 1 | 1 | 0001 |
| 2 | 2 | 0010 |
| 3 | 3 | 0011 |
| 4 | 4 | 0100 |
| 5 | 5 | 0101 |
| 6 | 6 | 0110 |
| 7 | 7 | 0111 |
| 8 | 8 | 1000 |
| 9 | 9 | 1001 |
| 10 | A | 1010 |
| 11 | B | 1011 |
| 12 | C | 1100 |
| 13 | D | 1101 |
| 14 | E | 1110 |
| 15 | F | 1111 |

---

## 9. Bits, Nibbles and Bytes

Computers store and process information using binary digits.

### 9.1 Bit

A bit (binary digit) is the smallest basic unit of digital information.

It can have one of two values:

`0 or 1`

### 9.2 Nibble

A nibble consists of 4 bits.

Example:

`1010`

### 9.3 Byte

A byte consists of 8 bits.

Example:

`10101100`

A byte can represent 256 different combinations, ranging from decimal 0 to 255.

### 9.4 Bit and Byte Comparison

| Unit | Size |
|---|---:|
| Bit (b) | 1 binary digit |
| Nibble | 4 bits |
| Byte (B) | 8 bits |

**Important notation:**

- `b` means bit.
- `B` means byte.
- `Mbps` means megabits per second.
- `MB` means megabytes.

Network bandwidth is commonly measured in bits per second, while file sizes are commonly expressed in bytes.

---

## 10. Data Size Units and Prefixes

Digital storage and data transfer use standard measurement prefixes.

### 10.1 Decimal Prefixes (SI)

| Unit | Symbol | Value |
|---|---|---:|
| Kilobit | kb | 1,000 bits |
| Megabit | Mb | 1,000,000 bits |
| Gigabit | Gb | 1,000,000,000 bits |
| Kilobyte | kB | 1,000 bytes |
| Megabyte | MB | 1,000,000 bytes |
| Gigabyte | GB | 1,000,000,000 bytes |

### 10.2 Binary Prefixes (IEC)

Binary prefixes use powers of 2.

| Unit | Symbol | Value |
|---|---|---:|
| Kibibyte | KiB | 1,024 bytes |
| Mebibyte | MiB | 1,048,576 bytes |
| Gibibyte | GiB | 1,073,741,824 bytes |
| Tebibyte | TiB | 1,099,511,627,776 bytes |

**Important distinction:**

- `1 kB = 1,000 bytes`
- `1 KiB = 1,024 bytes`

Do not treat decimal and binary prefixes as interchangeable.

### 10.3 Networking Example

A network connection with a speed of `100 Mbps` provides a theoretical transfer rate of:

`100 ÷ 8 = 12.5 MB/s`

This conversion is theoretical. Actual file transfer speeds can be lower because of protocol overhead, network conditions and other limitations.

---

## 11. Why Number Systems Matter in Networking

Network engineers regularly work with binary, decimal and hexadecimal values.

### 11.1 Binary in IPv4 Addressing

An IPv4 address contains 32 bits, divided into four 8-bit octets.

Example:

`192.168.1.10`

Each decimal octet represents an 8-bit binary value.

| Decimal Octet | Binary |
|---:|---|
| 192 | 11000000 |
| 168 | 10101000 |
| 1 | 00000001 |
| 10 | 00001010 |

Therefore:

`192.168.1.10`

In binary:

`11000000.10101000.00000001.00001010`

**Note:** Detailed IPv4 structure and subnetting calculations are covered in their dedicated lessons.

### 11.2 Hexadecimal in MAC Addresses

Ethernet MAC addresses are commonly represented using hexadecimal notation.

Example:

`00:1A:2B:3C:4D:5E`

Each pair of hexadecimal digits represents one byte.

The detailed MAC address structure, NIC operation and address identification are covered in the NIC lesson.

### 11.3 Hexadecimal in Packet Analysis

Network engineers may encounter hexadecimal values while inspecting packet data in Wireshark.

Hexadecimal makes long binary sequences easier to read and interpret.

Example:

Binary:

`10101100`

Hexadecimal:

`AC`

Both represent the same value.

---

## 12. Common Mistakes and Important Rules

1. Binary uses only `0` and `1`.
2. Decimal uses digits from `0` to `9`.
3. Hexadecimal uses `0–9` and `A–F`.
4. Binary place values are powers of 2.
5. Decimal place values are powers of 10.
6. Hexadecimal place values are powers of 16.
7. In binary-to-hexadecimal conversion, group bits from the right.
8. Each hexadecimal digit represents four binary bits.
9. One byte contains eight bits.
10. Do not confuse `b` (bit) with `B` (byte).
11. Do not confuse decimal prefixes with binary prefixes.

---

## 13. Practical Exercises

Complete these exercises without using a calculator first.

### Exercise 1 — Binary to Decimal

Convert the following binary numbers into decimal:

- [ ] `1010`
- [ ] `1111`
- [ ] `100101`
- [ ] `11001010`

### Exercise 2 — Decimal to Binary

Convert the following decimal numbers into binary:

- [ ] `12`
- [ ] `25`
- [ ] `64`
- [ ] `100`
- [ ] `192`

### Exercise 3 — Decimal to Hexadecimal

Convert the following decimal numbers into hexadecimal:

- [ ] `15`
- [ ] `26`
- [ ] `100`
- [ ] `175`
- [ ] `255`

### Exercise 4 — Binary to Hexadecimal

Convert the following binary numbers into hexadecimal:

- [ ] `1010`
- [ ] `11110000`
- [ ] `11001100`
- [ ] `10101010`

### Exercise 5 — Hexadecimal to Binary

Convert the following hexadecimal numbers into binary:

- [ ] `1A`
- [ ] `2F`
- [ ] `A5`
- [ ] `FF`

### Exercise 6 — Networking Understanding

Answer these questions:

1. How many bits are in one byte?
2. How many bits are in one IPv4 address?
3. How many binary bits are represented by one hexadecimal digit?
4. Why is hexadecimal useful when examining MAC addresses?
5. What is the difference between Mbps and MB/s?
6. What is the difference between kB and KiB?

---

## 14. Knowledge Check

| Question | Answer |
|---|---|
| What is the base of binary? | 2 |
| What is the base of decimal? | 10 |
| What is the base of hexadecimal? | 16 |
| Which digits are used in binary? | 0 and 1 |
| What is the hexadecimal value of decimal 10? | A |
| What is the hexadecimal value of decimal 15? | F |
| How many bits are in a nibble? | 4 |
| How many bits are in a byte? | 8 |
| How many bits are in IPv4? | 32 |
| How many binary bits does one hexadecimal digit represent? | 4 |

---

## 15. Professional Network Engineer Connection

Number systems are not just mathematical concepts. They are practical tools used in everyday networking work.

A Network Engineer should be comfortable reading binary values, interpreting hexadecimal representations and understanding how these number systems relate to IP addressing, MAC addresses and packet analysis.

**Learning sequence:**

Understand → Calculate → Verify → Apply in Networking → Document

**Next Lesson:** Binary Conversion Practice and Number System Exercises
