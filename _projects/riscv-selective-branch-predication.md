---
title: "Selective Branch Predication in RISC-V"
summary: "Added a custom conditional-move instruction to the Rocket RISC-V core and evaluated when avoiding branch mispredictions outweighs the cost of extra instructions."
order: 4
featured: false
permalink: "/projects/riscv-selective-branch-predication/"
course: "ECE 552 — Advanced Computer Architecture I"
timeframe: ""
team: "Mila Prakapenka, Sofia Trejo Rivera, and Annie Yang"
technologies: ["RISC-V", "Chisel", "Rocket", "Verilator", "gem5", "Vivado"]
card_image: "/assets/images/riscv-pipeline.png"
card_image_alt: "Rocket pipeline diagram showing instruction decoding, predicate evaluation, and register-write and forwarding control for pmov.nz."
card_image_class: "media--contain"
main_image: "/assets/images/riscv-pipeline.png"
main_image_alt: "Rocket pipeline diagram showing instruction decoding, predicate evaluation, and register-write and forwarding control for pmov.nz."
main_image_caption: "Conditional-move support in Rocket"
show_demo: false
youtube_embed_url: ""
video_mp4: ""
video_captions: ""
video_description: ""
code_url: ""
---

## Overview

**Technologies:** {{ page.technologies | join: ", " }}

Branch mispredictions waste execution cycles, but replacing branches with predicated execution can introduce additional work. We investigated this tradeoff on the Rocket RISC-V core by adding a custom conditional-move instruction, `pmov.nz`, and manually converting selected conditional regions.

I collected Rocket branch traces, established baseline benchmark measurements, and implemented `pmov.nz` in Chisel, including instruction decoding, predicate-dependent register writes, and forwarding control. As a team, we profiled branches, selected candidates, validated the changes, and evaluated performance and hardware cost. We also worked together on the final analysis, report, and presentation.

## Interesting Points

### 01 / Adding conditional execution to Rocket

The `pmov.nz` instruction writes a source value to a destination register only when its predicate operand is nonzero. A false predicate preserves the destination’s previous value. The implementation also gates forwarding so dependent instructions receive the correct value.

### 02 / Validating more than the final result

The directed instruction suite passed all 18 tests. Tests covered true and false predicates, overlapping source and destination registers, writes to x0, dependencies, interactions with older writes, and instruction retirement. Benchmark-level checks provided additional validation for the tested inputs.

### 03 / Measuring when predication pays off

Converting both selected branches in the median benchmark produced a 1.060× speedup, equivalent to 5.7% fewer cycles. The first branch alone produced a 1.046× speedup, while the second alone slightly reduced performance.

Under the evaluated assumptions, the approximate break-even point was three additional instructions per misprediction removed. This is a workload- and processor-specific observation, not a universal rule.

{% include media.html src="/assets/images/riscv-speedup.png" alt="Speedup by conversion: median both 1.060×, median first 1.046×, SAD 0.998×, median second 0.996×, Dhrystone 0.979×, compression 0.930×." caption="Benchmark speedup. Parentheses show added instructions per misprediction removed." %}

## How It Works

1. Collect branch execution and misprediction traces.
2. Identify eligible conditional regions and estimate conversion profitability.
3. Convert selected branches into instruction sequences using `pmov.nz`.
4. Run the modified workloads on Rocket in Verilator and check correctness.
5. Compare execution cycles, instruction counts, and mispredictions.
6. Evaluate hardware resource and timing costs with Vivado.

## Challenges and Iterations

Removing a branch changes more than its own misprediction cost. It can change instruction addresses and branch-history state, which can affect predictions for other branches. This made the performance effects of separate conversions non-additive.

The gem5 profiling model matched aggregate Rocket misprediction counts reasonably well, but agreement at individual branch locations was weaker. The analysis therefore needed to account for limitations in using one simulator to select candidates for another.

Ensuring false-predicate instructions neither overwrote registers nor incorrectly forwarded values was also important for correctness.

## Results and Reflection

The best measured result was a 1.060× speedup on the median benchmark. Other conversions slowed execution: the compression microbenchmark took 7.54% more cycles despite eliminating approximately 99% of its branch mispredictions.

The evaluated implementation added 3 LUTs and 1 flip-flop to the processor core, with no change to the critical path. Small post-route timing and power differences do not establish proven benefits of the instruction.

The central finding was that fewer mispredictions do not automatically mean faster execution. Added instruction work, dependencies, and changes to predictor behavior determine whether a conversion is worthwhile.

Validation covered the tested instruction sequences and benchmark inputs; it was not a formal proof or exhaustive verification.
