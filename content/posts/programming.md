---
title: "Thoughts on Programming"
date: 2024-03-04
draft: false
tags:
  - programming
  - programming-languages
  - computer-science
  - computer-architecture
  - assembly-language
  - machine-code
  - compilers
  - artificial-intelligence
  - ai-assisted-programming
  - software-development
  - future-of-programming
  - low-level-programming
---

# My thoughts on programming: where we are and what the future might look like

## History

I was not around for the early days of computing, so I am drawing on the book [*Programming from the Ground Up*](https://download-mirror.savannah.gnu.org/releases/pgubook/ProgrammingGroundUp-1-0-booksize.pdf). Computers only understand zeros and ones, which made early programming tedious compared to writing code with natural language today.

To see how abstraction evolved, look at one simple task across four eras: **adding 2 + 3**.

### Era of Machine Code

Early computers ran on raw binary instructions that controlled the hardware directly. Programs were long sequences of 0s and 1s, slow to write and easy to get wrong.

```text
10111000 00000010 00000000 00000000 00000000   ; load 2 into EAX
00000101 00000011 00000000 00000000 00000000   ; add 3 to EAX
```

![machinecode](/images/punchcard.jpg)

### Era of Assembly Language

Assembly gave programmers readable names (mnemonics) for machine instructions, like `MOV` and `ADD`. It was easier to read than binary while still mapping almost one-to-one to CPU instructions.

```asm
movl $2, %eax    # load 2 into register %eax
addl $3, %eax    # add 3 to %eax
```

![machinecode](/images/asmvsmachine.jpg)

### Era of High-Level Languages

High-level languages hid the hardware behind compilers and interpreters. Developers could focus on logic and problem-solving without tracking registers and memory addresses by hand.

```c
int sum = 2 + 3;
```

### Era of Coding Assistants

Today, many developers use LLMs like GPT and Claude to write code. You describe what you want in plain English, and the assistant generates it.

```text
"Write a function that adds two integers and returns the result."
```

## My Take: First Principles Still Matter

We have come a long way. You can ship software today without knowing anything about hardware. Still, if you want to build a better compiler or squeeze performance out of a system, you cannot treat the computer as a black box. You have to understand the basics underneath: transistors switching on and off, logic gates, flip-flops, registers, memory, and the CPU.

Reading *Programming from the Ground Up* made that concrete for me. Most modern computers follow the Von Neumann architecture, splitting the machine into a CPU (Central Processing Unit) and memory. The CPU only does what it is told. Seeing how registers work, how data moves from memory, and how a function call pushes arguments onto the stack (`%esp` and `%ebp`) changed how I look at high-level code.

![machinecode](/images/thevonneuman.png)

## What I Think the Future Looks Like

People are relying more on AI to write both code and prose. Right now, most AI coding tools output high-level languages like Python, Go, or TypeScript. I sometimes wonder what happens if a compiler gets smart enough to translate natural language straight into machine code.

That would be a huge jump, with one hard catch: machine code has to be completely deterministic, while natural language is ambiguous. Without readable source code in the middle, verifying and debugging what the CPU actually runs becomes much harder.

## Conclusion

Programming has steadily moved closer to how humans think and speak. Better compilers and AI assistants both push in that same direction, though knowing how the machine works underneath is still what lets you fix things when the abstraction leaks.
