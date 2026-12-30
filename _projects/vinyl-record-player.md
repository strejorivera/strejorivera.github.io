---
title: "Custom Vinyl Record Player"
summary: "A custom vinyl record player combining regulated platter speed, analog audio processing, and wireless song identification, with an interactive LCD control menu."
order: 2
featured: false
permalink: "/projects/custom-vinyl-record-player/"
course: "ECE 459 — Embedded Systems Senior Design"
timeframe: "December 2026"
team: "Rally Lin, Colton Schwabe, Sofia Trejo Rivera, and Annie Yang"
technologies: ["Raspberry Pi Pico", "Embedded Control", "LCD", "I2C", "Analog Audio"]
card_image: "/assets/images/record-player-video.jpg"
card_image_alt: "Completed record player with platter, LCD controls, speakers, and album-art display."
card_image_class: ""
main_image: "/assets/images/record-player-video.jpg"
main_image_alt: "Completed record player with platter, LCD controls, speakers, and album-art display."
main_image_caption: "The completed record player"
show_demo: true
youtube_embed_url: ""
video_mp4: "/assets/videos/custom-vinyl-record-player.mp4"
video_captions: ""
video_description: ""
code_url: ""
---

## Overview

**Technologies:** {{ page.technologies | join: ", " }}

Our team designed and built a vinyl record player that combines embedded control, analog audio processing, and mechanical playback. A motor-driven platter and commercial cartridge work with an analog amplification and filtering circuit, while a separate Pico 2 W identifies songs and displays album artwork.

I developed the control menu and LCD interface and worked with teammates on the PI controller and mechanical design. The rotary encoder and 16×2 LCD let users control playback, select a speed, see the measured speed, and adjust controller settings. The analog audio and song-identification subsystems were part of the broader team effort.

## Interesting Points

### 01 / Giving users direct control and feedback

The rotary encoder and LCD provide a compact interface for playback control, speed selection, measured-speed feedback, and adjustment of the PI controller’s gains. The motor-control Pico communicates with the LCD over I2C.

### 02 / Regulating platter speed

The system measures encoder pulses and adjusts motor PWM using a PI controller. The report records observed platter speeds from 33.08 to 33.51 RPM at the 33⅓ RPM setting, meeting the project’s ±5% target.

This was the observed test range, not a guarantee across all operating conditions. The reported measurements do not establish the same performance at 45 RPM.

### 03 / Combining analog playback with digital identification

The cartridge signal passes through analog amplification and filtering before reaching active speakers. A separate Pico 2 W records a short microphone sample, sends it to AudD over Wi-Fi, and retrieves album artwork for the VGA display.

{% include media.html src="/assets/images/record-circuitry.jpg" alt="Analog amplification and filtering circuits assembled on prototyping boards." caption="Analog audio circuit" %}

## How It Works

1. The user operates the rotary encoder and LCD menu.
2. The motor-control Pico reads encoder feedback and adjusts PWM to regulate speed.
3. The stylus and cartridge produce an electrical audio signal from the record.
4. The analog circuit amplifies and filters the signal for active speakers.
5. On request, a separate Pico 2 W captures microphone audio, identifies the song, and displays album artwork.

## Challenges and Iterations

The team initially explored digital audio processing but encountered noise and switched to a fully analog signal chain.

Mechanical iterations addressed belt slippage between the motor pulley and platter. A crowned geometry helped the belt remain in place.

The system also needed clear user feedback and fault behavior. The report describes stopping the motor after three seconds without encoder pulses and allowing motor control to continue independently of song-identification failures.

{% include media.html src="/assets/images/record-print2.jpg" alt="A 3D-printed platter and crowned pulley prototype." caption="Platter and pulley prototype" %}

## Results and Reflection

The player demonstrated vinyl playback, interactive controls, and successful song identification. The observed 33.08–33.51 RPM range met the speed target for 33⅓ RPM operation.

Listening checks indicated recognizable audio, but these were informal evaluations rather than standardized audio-quality measurements. The analog filter approximated RIAA equalization with available components.

The project brought together user interaction, embedded control, analog electronics, and mechanical integration. My contribution centered on making the system’s controls and operating state accessible through the LCD menu, alongside shared work on the PI controller and mechanical design.
