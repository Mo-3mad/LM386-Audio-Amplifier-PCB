<div align="center">

# LM386 Audio Amplifier Circuit & PCB

**Low-voltage LM386 audio power amplifier designed, simulated with WAV audio signals in Proteus ISIS, routed as a clean single-layer Top Copper PCB in Proteus ARES (0 DRC / 0 CRC errors), and exported as a 21-board panelized etching layout.**

[![Proteus](https://img.shields.io/badge/Proteus%208.11-Schematic%20%26%20PCB-0071C5?style=for-the-badge)](PCB/New%20Project.pdsprj)
[![IC](https://img.shields.io/badge/Amplifier-LM386%20(12V)-10b981?style=for-the-badge)](System/New%20Project.pdsprj)
[![DRC](https://img.shields.io/badge/PCB%20Checks-0%20DRC%20%7C%200%20CRC-38bdf8?style=for-the-badge)](PCB/Screenshot%202023-03-14%20235342.jpg)

[Routed PCB Capture](PCB/Screenshot%202023-03-14%20235342.jpg) · [Panelized Copper Artwork (`PCB.pdf`)](PCB/PCB.pdf) · [Proteus PCB Project](PCB/New%20Project.pdsprj) · [Proteus Audio Sim](System/New%20Project.pdsprj)

</div>

---

## Single-Layer PCB Layout Preview

<p align="center">
  <img src="PCB/Screenshot%202023-03-14%20235342.jpg" alt="Proteus ARES LM386 Single-Layer PCB Layout (No DRC / No CRC Errors)" width="88%" />
</p>

<p align="center">
  <sub>Proteus 8 ARES Top Copper routing showing component placement (<code>U1, RV2, R1, R4, C1, C5, C6, J1–J5</code>) with <b>No CRC errors</b> and <b>No DRC errors</b>.</sub>
</p>

---

## Hardware Architecture & Bill of Materials

### Signal Path

```mermaid
flowchart LR
  In["Audio Input (J4/Audio)"] --> R4["56k Series Resistor (R4)"] --> Pot["10k Log/Trim Pot (RV1 / RV2)"]
  Pot --> Pin3["U1 LM386 Pin 3 (+IN)"]
  Gain["Gain Network (Pins 1 & 8)<br/>R1 1k + C1/C3 0.1uF"] -.-> Pin3
  V12["12V Supply + C5 1000uF"] --> Pin3
  Pin3 --> Out["Pin 5 (OP)"] --> C6["C6 1000uF DC-Blocking Cap"] --> Spk["8 Ohm Speaker / Output Header"]
```

### Component Inventory

| RefDes | Value / Part | Simulation (`System/`) vs. PCB (`PCB/`) Role |
|---|---|---|
| `U1` | `LM386` (`DIL08`) | Low-voltage audio power amplifier (Pin 2 &amp; Pin 4 grounded; Pin 7 bypass NC) |
| `R1`, `C1` (`C3`) | `1k` (`RES40`) + `0.1µF` (`ELEC-RAD10`) | Gain-setting RC network across pins 1 &amp; 8 |
| `R4` | `56k` (`RES40`) | Input series attenuation resistor |
| `RV1` / `RV2` | `10k` Potentiometer / `3352T-1-103LF` Trimmer | Adjustable input volume divider feeding `+IN` (Pin 3) |
| `C5` | `1000µF` (`ELEC-RAD10`) | Supply rail decoupling capacitor (connected with jumper pads on board) |
| `C6` | `1000µF` (`ELEC-RAD10`) | Output DC-blocking coupling capacitor driving `8 Ω` speaker load |
| `J1 – J5` | 2-Pin Headers (`CON2_2X1` / `CON2_1X2`) | PCB power, audio input, jumper, and speaker interfaces (replacing sim probes) |

---

## Repository Structure

```text
LM386-Audio-Amplifier-PCB/
├── System/
│   ├── New Project.pdsprj              # Proteus 8.11 ISIS audio simulation (12V, $AUDIOGEN, Oscilloscope)
│   ├── BabyElephantWalk60.wav          # 60s mono 22.05 kHz 16-bit PCM test audio
│   └── StarWars3.wav                   # 3s mono 22.05 kHz 16-bit PCM test audio
├── PCB/
│   ├── New Project.pdsprj              # Schematic + single-layer Top Copper PCB (0 DRC / 0 CRC)
│   ├── PCB.pdf                         # 3×7 (21-board) panelized copper artwork ready for etching
│   ├── Screenshot 2023-03-14 235342.jpg # Routed PCB layout capture
│   ├── BabyElephantWalk60.wav
│   └── StarWars3.wav
└── README.md
```

---

## Getting Started

1. **Audio Simulation ([`System/New Project.pdsprj`](System/New%20Project.pdsprj)):**
   - Open in **Proteus 8 Professional (`8.11 SP0+`)**.
   - Before pressing Play, double-click the **`$AUDIOGEN`** generator and relink its WAV file path to [`System/BabyElephantWalk60.wav`](System/BabyElephantWalk60.wav) (or [`System/StarWars3.wav`](System/StarWars3.wav)) on your machine, then inspect waveforms on the virtual 4-channel oscilloscope (`$IOSCILLOSCOPE`) and listen via the real-time speaker probe (`LS1`, `8 Ω`).
2. **PCB Layout & Fabrication ([`PCB/New Project.pdsprj`](PCB/New%20Project.pdsprj)):**
   - Open in Proteus ARES to inspect the `Top Copper` routing (`0 DRC / 0 CRC errors`), or print [`PCB/PCB.pdf`](PCB/PCB.pdf) directly at 100% scale for toner-transfer copper etching (panelized `3×7` = 21 copies).

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)
