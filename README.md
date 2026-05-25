# Buffer Overflow & ASLR Bypass — Shellcode, Stack Smashing & Memory Exploitation

A hands-on walkthrough of **buffer overflow exploitation**, shellcode execution, **ASLR (Address Space Layout Randomization) bypass**, and stack canary detection. Covers the fundamentals of memory corruption vulnerabilities and the security mechanisms designed to prevent them.

---

## Tools & Environment

| Tool | Purpose |
|------|---------|
| GCC | Compiling vulnerable C programs |
| GDB | Debugging and memory inspection |
| Kali Linux | Lab environment |
| Python | Exploit scripting |

---

## Step 1 — Shellcode Execution

Compiled and ran a shellcode execution program (`call_shellcode.c`) to test whether arbitrary shellcode can be executed from the stack:

![screenshot-01](screenshots/screenshot-01.png)

**Observations:**
- Compiler warning: implicit declaration of `strcpy` — resolved by adding `#include <string.h>`
- Execution produced no visible output initially due to NULL bytes in the shellcode terminating execution prematurely
- The `-z execstack` flag is required to mark the stack as executable, allowing shellcode to run

---

## Step 2 — Buffer Overflow Basics

Compiled a vulnerable C program and demonstrated how writing beyond a buffer's boundary corrupts adjacent memory:

![screenshot-02](screenshots/screenshot-02.png)

---

## Step 3 — Stack Layout Analysis

Used GDB to inspect the stack layout — identifying the buffer base address and frame pointer to calculate the offset needed to overwrite the return address:

![screenshot-03](screenshots/screenshot-03.png)

---

## Step 4 — Exploit Development

Crafted an exploit payload designed to overwrite the return address and redirect execution to the shellcode:

![screenshot-04](screenshots/screenshot-04.png)

---

## Step 5 — ASLR Testing

**ASLR (Address Space Layout Randomization)** randomizes memory addresses on every execution, making it harder to predict where shellcode will land.

**With ASLR enabled:**

![screenshot-05](screenshots/screenshot-05.png)

![screenshot-06](screenshots/screenshot-06.png)

**Result:** Exploit failed with a segmentation fault — ASLR randomized the stack address, making the hardcoded return address invalid.

**Disabling ASLR for analysis:**
```bash
sysctl -w kernel.randomize_va_space=0
```

With ASLR disabled, memory addresses became consistent across runs — allowing the exploit to be reliably crafted and tested.

---

## Step 6 — Stack Canary Detection

Compiled the vulnerable program with GCC's stack protection enabled and attempted the buffer overflow:

![screenshot-07](screenshots/screenshot-07.png)

**Result:** GCC's stack protector detected the overflow and terminated the program:
```
*** stack smashing detected ***: terminated
Aborted
```

**How stack canaries work:** A random value (the "canary") is placed between the buffer and the return address. Before the function returns, the canary is checked — if it has been modified by a buffer overflow, the program aborts immediately.

To bypass stack canary protection:
```bash
gcc -fno-stack-protector -z execstack vulnerable.c -o vulnerable
```

---

## Step 7 — Successful Exploitation (ASLR off, No Stack Protector)

With ASLR disabled and stack protection removed, the buffer overflow successfully overwrote the return address:

![screenshot-08](screenshots/screenshot-08.png)

**Known addresses used:**
- Buffer base address: `0xbfffeb30`
- Frame pointer: `0xbfffeb48`

---

## Step 8 — Advanced Exploit Refinement

Refined the exploit payload to improve reliability and handle edge cases:

![screenshot-09](screenshots/screenshot-09.png)

![screenshot-10](screenshots/screenshot-10.png)

![screenshot-11](screenshots/screenshot-11.png)

---

## Security Mechanisms Summary

| Mechanism | Purpose | Bypass Method |
|-----------|---------|--------------|
| **ASLR** | Randomizes memory addresses | Disable with `kernel.randomize_va_space=0` or use information leak |
| **Stack Canary** | Detects stack corruption before return | Compile with `-fno-stack-protector` |
| **NX / DEP** | Marks stack as non-executable | Use Return-Oriented Programming (ROP) |
| **RELRO** | Makes GOT read-only | Partial RELRO can be bypassed |

---

## Key Takeaways

- Buffer overflows occur when input exceeds the allocated buffer size, corrupting adjacent memory including the return address
- ASLR is an effective mitigation — but can be defeated when combined with an information disclosure vulnerability
- Stack canaries add a detection layer but are not a complete solution — they must be combined with ASLR and NX
- Compiling with `-fno-stack-protector -z execstack` removes critical protections and should never be done in production
- Understanding how these attacks work at the memory level is fundamental to writing secure C code and conducting low-level penetration tests

---

## Disclaimer

All buffer overflow and exploitation techniques were performed in a controlled, isolated lab environment on systems owned by the tester. These techniques must only be used on systems you own or have explicit authorization to test.
