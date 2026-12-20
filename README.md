# Hybrid Resonant Vessels

Ishaan Jagyasi

This repository documents seven 3D-printed vessels that were built for the installation *What Remains*. Each one has a synthesiser running on an ESP32 in its base, and a surface exciter that plays the sound into the vessel from below, so what is heard is the synthesiser coloured by the air and walls of the vessel. The seven are connected over Wi-Fi and are played as one set from a laptop.

The shapes come loosely from Indus Valley pottery. They were modelled in OpenSCAD and Python, and the air inside each vessel was simulated with a finite-difference solver to find the frequency at which it resonates. The necks of the gourd horn and the flat double lobe were then adjusted to reach a chosen pitch.

Video of the installation: https://youtu.be/0lX-KmaV8xc

## Files

The print files are too large for GitHub, so everything is in one zip on Google Drive (944 MB):

https://drive.google.com/file/d/1X8UwF5MhHvZ2PNqTo5UW6flb7jN53hjk/view?usp=sharing

Drive will warn that it cannot scan a file of this size for viruses. The zip contains:

- `1_Vessel_Design_and_Simulation`: OpenSCAD models and the Python scripts for shaping, simulating and tuning
- `2_3D_Print_Files`: Bambu Studio files for the vessels and bases
- `3_Firmware`: Arduino code for the ESP32-S3, and a test sketch for checking the wiring
- `4_Composer_and_Composition`: the browser-based composer and the piece itself
- `5_Electronics`: parts list and wiring
- `6_Design_Notes`: how the bases were designed, how the vessels were split for printing, and the order of assembly
- `7_Fusion_Projects.zip`: Fusion files for the vessels and bases

Build instructions are in the README inside the zip.

## Vessels

| No. | Vessel | Simulated fundamental |
|---|---|---|
| 1 | Gourd horn | 49 Hz |
| 2 | Flat double lobe | 73 Hz |
| 3 | Leaning bottle | 103 Hz |
| 4 | Twin bulb | 180 Hz |
| 5 | Pebble with neck | 186 Hz |
| 6 | Coral | 216 Hz |
| 7 | Chained chambers | 234 Hz |

These are estimates. The simulation covers only the air inside the vessel and leaves out the exciter and the electronics.

In the piece, the gourd horn and the flat double lobe play an octave above their resonance. Loud notes at 49 and 73 Hz drew more current than the USB supply could give, and the boards restarted.

## Hardware

The vessels were printed in translucent PLA on a Bambu Lab A1. Each base holds an ESP32-S3 DevKitC-1, a MAX98357A amplifier, a Dayton Audio DAEX25FHE-4 exciter and a strip of WS2812B LEDs, and is powered over USB-C. The parts are joined with M3 screws and heat-set inserts. The composer was made for macOS and needs Python 3 and Chrome.
