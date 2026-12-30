---
title: "FPGA-Controlled Biped Walking Robot"
summary: "A six-servo walking robot driven by a custom 32-bit processor built in Verilog, with assembly software coordinating three walking modes."
order: 1
featured: false
permalink: "/projects/fpga-biped-walking-robot/"
course: "ECE 350 — Digital Systems"
timeframe: ""
team: "Anna Carpenter and Sofia Trejo Rivera"
technologies: ["Verilog", "FPGA", "Assembly", "Memory-Mapped I/O", "PWM", Vivado, GTKWave]
card_image: "/assets/images/walking-views.png"
card_image_alt: "Front, side, and back views of the assembled FPGA-controlled biped."
card_image_class: "media--contain"
main_image: "/assets/images/walking-views.png"
main_image_alt: "Front, side, and back views of the assembled FPGA-controlled biped."
main_image_caption: "Front, side, and back views"
show_demo: true
youtube_embed_url: ""
video_mp4: "/assets/videos/fpga-biped-walking-robot.mp4"
video_captions: ""
video_description: ""
code_url: ""
---

## Overview

**Technologies:** {{ page.technologies | join: ", " }}

Anna Carpenter and I each individually built a 32-bit processor in Verilog before teaming up to build a six-servo walking robot. We used a custom processor running on an FPGA to drive the robot, with onboard switches selecting slow forward, fast forward, or backward walking.

For the robot, we worked together on processor extensions, assembly software, FPGA interfaces, and physical integration. Our assembly program reads stored gait frames, converts joint angles with a custom `dut` instruction, and writes commands to memory-mapped servo registers. Dedicated PWM hardware continuously drives the servos while the processor selects and sequences the motion.

We assembled and tested the robot, debugged reset and power issues, and refined its balance and gait timing. We adapted an existing mechanical design and gait derivations to work with our processor-based control system.

## Interesting Points

### 01 / Building the processor

I built my own 32-bit processor in Verilog, supporting addition, subtraction, multiplication, division, and shift operations. Anna independently built her own processor as well. This gave us experience implementing the hardware that executes instructions before using a custom processor to control a physical system.

In the robot, the processor runs an assembly program stored in instruction memory, while data memory holds the gait frames. Loads retrieve joint angles and switch states, arithmetic and branches manage frame sequencing and delays, and stores send position commands to the servo registers. The processor therefore controls which motion to perform and when to advance it; the PWM modules generate the continuous electrical signals for the servos.

### 02 / Extending the processor with a custom instruction

We added a `dut` instruction that converts an 8-bit joint angle into a PWM-compatible value in the processor’s execute stage. Each gait frame loads six joint values, applies the instruction to each value, and stores the results to the servo registers. This kept gait data expressed as angles and simplified the assembly control loop.

### 03 / Connecting software to physical motion

Memory-mapped I/O provides a consistent interface between the assembly program and hardware. Switches are read at addresses 200–202, servo commands are written at 220–225, and LEDs provide debugging feedback. The wrapper captures servo writes in registers that feed the PWM modules.

{% include media.html src="/assets/images/walking-wiring.png" alt="Servo wiring labeled ground, power, and control from the FPGA." caption="Servo wiring" %}

### 04 / Separating motion sequencing from pulse generation

Each servo’s PWM module uses a 20 ms period, corresponding to 50 Hz, with a 25 MHz system clock. The processor updates commanded positions while the PWM hardware maintains the output signals independently. Slow and fast forward motion use the same gait sequence with different frame delays.

## How It Works

{% include media.html class="media--portrait" src="/assets/images/walking-flow.png" alt="Signal flow from processor writes at addresses 220–225 through wrapper registers and PWM modules to the servos." caption="Processor-to-servo signal flow" %}

1. Read the FPGA switches and select standing, slow forward, fast forward, or backward motion.
2. Load the next frame’s six joint angles from data memory.
3. Convert each angle using the custom `dut` instruction.
4. Store the converted values in memory-mapped servo registers.
5. Hold the frame for the selected delay, advance the frame pointer, and repeat.
6. Check switch inputs between frames so the robot can return to standing when movement is disabled.

## Challenges and Iterations

An early integration issue prevented the FPGA from producing servo output. We used LED-based memory-mapped tests to isolate the problem and discovered that the reset signal’s active-low polarity was keeping the processor in reset.

Intermittent servo failures also made it difficult to distinguish software problems from electrical problems. Improving the servo supply and reinforcing wiring restored more reliable operation.

Mechanical balance required additional iteration because the mounted electronics shifted the robot’s weight distribution. We adjusted servo positions and added a support to improve stability.

The angle-conversion approach evolved from wrapper-based conversion to precomputed duty-cycle values, and finally to the custom processor instruction.

## Results and Reflection

The FPGA-controlled robot executed slow forward, fast forward, and backward gait sequences. Switch inputs selected the expected modes, and LED debugging confirmed the intended control flow and memory-mapped activity.

Slow forward walking was the most stable. Fast walking showed minor instability, while backward walking was less stable because of weight distribution and a small inconsistency in left-hip movement.

The project demonstrated integration from instruction-set changes through assembly software and FPGA interfaces to physical motion. Future improvements include wireless control, additional gait patterns, and more systematic gait tuning.

## Attribution

The mechanical design and initial gait derivations were based on “Arduino controlled robotic biped” by Technovation/Instructables.
