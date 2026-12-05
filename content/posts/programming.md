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

Let's start from history and look at how programming worked back then. I am not speaking from personal experience, of course. I am referencing the book [*Programming from the Ground Up*](https://download-mirror.savannah.gnu.org/releases/pgubook/ProgrammingGroundUp-1-0-booksize.pdf). Computers only understand zeros and ones, so programming was a lot of work compared to today's era of natural language.

To see how far abstraction has come, let's trace one simple task across four eras: **adding two numbers (2 + 3)**.

### Era of Machine Code

Early computers were programmed using raw binary instructions that controlled the hardware directly. Programs were sequences of 0s and 1s, which made them slow to write and very error-prone.

```text
10111000 00000010 00000000 00000000 00000000   ; load 2 into EAX
00000101 00000011 00000000 00000000 00000000   ; add 3 to EAX
```

![machinecode](/images/punchcard.jpg)

### Era of Assembly Language

Assembly language gave programmers symbolic names (mnemonics) for machine instructions, such as `MOV` and `ADD`. It was much easier to read than binary, while still mapping almost one-to-one to CPU instructions.

```asm
movl $2, %eax    # load 2 into register %eax
addl $3, %eax    # add 3 to %eax
```

![machinecode](/images/asmvsmachine.jpg)

### Era of High-Level Languages

High-level languages hid the hardware details behind compilers and interpreters. Developers could focus on logic and problem-solving instead of tracking registers and memory addresses.

```c
int sum = 2 + 3;
```

### Era of Coding Assistants

Today, many developers rely on LLMs like GPT and Claude to write code. You describe the intent in plain English, and the assistant generates the implementation.

```text
"Write a function that adds two integers and returns the result."
```

## My Take: First Principles Still Matter

It is mind-blowing how much we have progressed. Today, a programmer does not need to know anything about hardware to ship software. Still, if we want to build the next great compiler or optimize systems at scale, we cannot treat the computer as a black box. We have to think from first principles: transistors switching on and off, logic gates, flip-flops, registers, memory, and the CPU.

Reading *Programming from the Ground Up* made this real for me. Most modern computers follow the Von Neumann architecture, which splits the machine into two main parts: the CPU (Central Processing Unit) and memory. The CPU only does exactly what it is told. Learning how registers work, how data is fetched from memory, and how a simple function call pushes arguments onto the stack (`%esp` and `%ebp`) changed how I see high-level code. Every abstraction we use today still compiles down to those basic steps.

![machinecode](/images/thevonneuman.png)

## What I Think the Future Looks Like

People are relying more on AI to write code and prose alike. Right now, most AI coding tools generate high-level languages like Python, Go, or TypeScript. I sometimes wonder: what if a compiler became smart enough to translate natural language directly into machine code?

That jump would be huge, though it comes with a hard problem. Machine code must be completely deterministic, while natural language is full of ambiguity. Without a readable high-level language in between, how do you verify or debug what the CPU is actually going to run? Solving that trust and verification gap is where the real challenge lies.

## Conclusion

The whole history of programming moves in one direction: bringing instructions closer to how humans think and speak. Whether through better compilers or smarter AI assistants, the goal stays the same: less friction, more clarity, and better tools, backed by a solid grasp of how the machine works underneath.
