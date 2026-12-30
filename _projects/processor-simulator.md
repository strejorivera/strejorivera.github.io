---
title: "MIPS Processor and Cache Simulator"
summary: "A C++ simulator that executes MIPS ELF binaries, handles selected system calls, and models L1/L2 cache behavior to study memory-access performance."
order: 3
featured: false
permalink: "/projects/mips-processor-cache-simulator/"
course: "ECE 391 — Independent Study"
timeframe: ""
team: "Independent study with Dr. Drew Hilton"
technologies: ["C++", "MIPS", "ELF", "Cache Simulation", "GNU objdump"]
card_image: "/assets/images/mips-hit-rates.png"
card_image_alt: "L1 and L2 cache hit rates against matrix size."
card_image_class: "media--contain"
main_image: "/assets/images/mips-hit-rates.png"
main_image_alt: "L1 and L2 cache hit rates against matrix size."
main_image_caption: "Cache hit rates by matrix size"
show_demo: false
youtube_embed_url: ""
video_mp4: ""
video_captions: ""
video_description: ""
code_url: ""
---

## Overview

**Technologies:** {{ page.technologies | join: ", " }}

I built a functional MIPS simulator in C++ during an independent study with Dr. Drew Hilton. It loads ELF binaries, executes supported instructions, handles selected system calls, and models L1/L2 cache behavior.

I used factorial and matrix-multiplication programs to check execution and explore how workload size and compiler optimization affect memory access. Instruction-level debugging helped me extend instruction coverage and investigate unexpected cache statistics. The focus was functional execution and cache modeling, rather than cycle-accurate pipeline timing.

## Interesting Points

### 01 / Running compiled programs

The ELF loader validates the supported executable format, reads program headers, loads program segments into simulated memory, and begins execution at the program’s entry point.

{% include media.html class="media--portrait" src="/assets/images/mips-elf-loader.png" alt="ELF-loading sequence from compiling multMatrix.cpp through validation, program headers, segment loading, and simulator readiness." caption="Loading an ELF binary" %}

### 02 / Providing selected operating-system services

The simulator handles selected calls such as read, write, open, close, brk, and exit so supported programs can perform basic I/O and memory-management operations. Some additional calls were stubbed to return success; this is not a complete operating-system implementation.

### 03 / Understanding cache behavior through experiments

Loads and stores trigger L1 lookups, followed by L2 on a miss. The model tracks hits and misses and adds modeled memory-access penalties. Matrix multiplication provides a workload for examining cache behavior as the working set grows.

{% include media.html src="/assets/images/mips-mpki.png" alt="L1 and L2 misses per thousand instructions against matrix size." caption="Cache misses per thousand instructions by matrix size" %}

## How It Works

1. Compile a supported program into a MIPS ELF binary.
2. Load executable segments into simulated memory.
3. Fetch, decode, and execute supported instructions.
4. Handle memory operations through the cache model.
5. Intercept supported system calls.
6. Record execution and cache statistics for analysis.

## Challenges and Iterations

Initial matrix-multiplication results showed a load/store ratio around 2:1 and cache hit rates near 99.99%, prompting a closer investigation of the compiled workload.

Recompiling with `-O3` changed the instruction and memory-access patterns, but also introduced instructions the simulator did not yet support, including multiply-add. I extended instruction support and compared the revised cache results with hand calculations.

This process highlighted the importance of checking whether a benchmark’s generated instructions actually represent the behavior being studied.

## Results and Reflection

The simulator ran factorial and matrix-multiplication demonstration programs and produced cache statistics across workload sizes.

The experiments illustrated how larger working sets pressure the modeled cache hierarchy and how compiler optimization can substantially change the memory-access workload. The work strengthened my C++ development, instruction-level debugging, and understanding of executable loading, system calls, and cache behavior.
