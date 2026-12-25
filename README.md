# KiCAD PCB Design — AIAA Design-Build-Fly Mission 3

PCB work in KiCAD related to the Manhattan University entry in the AIAA Design/Build/Fly (DBF) competition, plus the introductory board that got me started with the tool.

**Author:** Daniel Rawdah

---

## Mission 3 LED board

I designed this basic Arduino Nano LED circuit in KiCAD as a prototype of the light-control electronics for Mission 3 (the sensor lights). For the official mission description and requirements, see the [AIAA DBF competition page](https://www.aiaa.org/dbf) and the official 2026–27 DBF rules.

<table align="center">
  <tr>
    <td align="center">
      <img src="Screenshot%202026-12-22%20151913.png" width="460" alt="3D render of the Mission 3 Arduino Nano PCB in KiCAD"><br>
      <sub>3D view in KiCAD.</sub>
    </td>
    <td align="center">
      <img src="KiCAD_PCB_Images/images/dbf_mission3_pcb_layout.jpg" width="460" alt="KiCAD PCB layout of the Mission 3 board"><br>
      <sub>PCB layout in KiCAD.</sub>
    </td>
  </tr>
</table>

The board carries:

- An Arduino Nano footprint (A1) as the intended controller
- Three LEDs (D1–D3)
- Three 330 Ω current-limiting resistors (R1–R3), one in each LED path
- A 3-pin header (J1) for an off-board connection

### Scope and current status

- **Prototype, not the final sensor assembly:** the three LEDs are mounted on this PCB. They are not placed at separate positions along the sensor body, so this board is a circuit prototype and not the finished sensor lighting.
- **Firmware:** the Arduino Nano is intended to drive the LEDs, but light-mode firmware is not included in this repository.
- **Header J1:** the pin assignments are not yet documented here.
- **What it demonstrates:** schematic capture, footprint selection, and PCB layout in KiCAD for a small microcontroller-and-LED circuit.

---

## Introductory practice board

My first KiCAD project was an introductory board that I built to start practicing PCB design. I did not design that circuit; it was an exercise in learning the KiCAD workflow, and the skills carried over to the Mission 3 board.

The circuit is built around an LM324 op-amp package (U1) with two 1N914 diodes, 2N2222 and 2N2907 transistors, and a 4 Ω load (R1), along with various resistors and capacitors.

<p align="center">
  <img src="KiCAD_Intro_Project_Images/images/intro_pcb_schematic.png" width="900" alt="Schematic of the introductory KiCAD practice circuit"><br>
  <sub>Schematic.</sub>
</p>

<table align="center">
  <tr>
    <td align="center">
      <img src="KiCAD_Intro_Project_Images/images/intro_pcb_3d_render.png" width="440" alt="3D render of the introductory practice board"><br>
      <sub>3D view.</sub>
    </td>
    <td align="center">
      <img src="KiCAD_Intro_Project_Images/images/intro_pcb_layout.png" width="440" alt="PCB layout of the introductory practice board"><br>
      <sub>PCB layout.</sub>
    </td>
  </tr>
</table>

## Source

Competition details: [AIAA DBF competition page](https://www.aiaa.org/dbf).
