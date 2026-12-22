# KiCAD PCB Design — AIAA Design-Build-Fly Mission 3

PCB work in KiCAD for the Manhattan University entry in the AIAA Design/Build/Fly (DBF) competition, plus the introductory board that got me started with the tool.

**Author:** Daniel Rawdah

---

## The 2026–27 DBF mission

The 2026–27 competition asks teams to design, build, and test a UAV with a towed sensor. Missions cover delivering the UAV, transporting sensors in shipping containers, and surveillance by deploying, operating, and recovering the towed sensor. The fly-off is April 15–18, 2027 in Tucson, Arizona.

### Mission 3: Sensor Flight

The payload for Mission 3 is the sensor. The flight sequence in the rules is:

1. After take-off, the sensor is deployed by remote command and must be fully deployed before the first downwind 180-degree turn. The sensor lights are **OFF** at this point.
2. After the first lap, the lights are commanded to **SOLID ON** before the next upwind turn.
3. After the second lap, the lights are commanded to **FLASHING ON** before the next upwind turn.
4. After the final lap, the lights are commanded **OFF** and the sensor is stowed by remote command. It must be fully inside the aircraft before landing.

The mission has a 5-minute window, and the score depends on the number of laps flown and the sensor weight. A successful landing is required to score.

### What the sensor must contain

The rules set these requirements on the sensor's electronics:

- Three separate lights along the sensor body: a forward light, a center light, and an aft light.
- Three light modes: OFF, SOLID ON, and FLASHING ON.
- Remote control of the modes through the flight or payload transmitter, with the payload receiver in the airplane and not in the sensor.
- Control electronics that change the light modes must be in the sensor. The mode signal comes from the airplane over the tow line.
- The sensor carries its own battery for the lights and control electronics.
- The sensor deploys on a tow line to at least 1.5 times the wingspan, measured from the airplane's exit point to the front of the sensor.

## My Mission 3 board

I designed this basic Arduino Nano circuit in KiCAD for Mission 3.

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

- An Arduino Nano footprint (A1) as the controller
- Three LEDs (D1–D3)
- Three 330 Ω current-limiting resistors (R1–R3), one in each LED path
- A 3-pin header (J1) for the off-board connection

### How it fits the rest of the aircraft

The mission sets up a chain from the pilot to the sensor lights. The payload transmitter sends a command, the receiver in the airplane receives it, and the signal runs down the tow line to the electronics in the sensor, which set the light mode. This board covers the last link in that chain:

- **Three lights:** D1, D2, and D3 give the three independent lights the rules require (forward, center, and aft).
- **Mode control:** the Arduino Nano is the controller that turns the three lights OFF, SOLID ON, or FLASHING ON in the order the mission requires: OFF at deployment, SOLID ON after lap 1, FLASHING ON after lap 2, and OFF again before stowing.
- **Connection to the aircraft:** header J1 is where the board connects to the rest of the system, so the airplane's signal and the sensor's power reach the controller.
- **Resistors:** R1–R3 limit the current through each LED.

---

## Introductory practice board

My first KiCAD project was an introductory board that I built to start practicing PCB design. I did not design that circuit; it was an exercise in learning the KiCAD workflow, and the skills carried over to the Mission 3 board.

The circuit is built around an LM324 op-amp package (U1) with two 1N914 diodes, 2N2222 and 2N2907 transistors, and a 4 Ω load (R1), along with resistors and capacitors from 10 Ω to 470 µF.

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

## Team context

This work is part of the Manhattan University DBF effort with AIAA. On the electronics side my responsibilities include lighting control, servo control, and custom PCB integration.

## Source

Mission details are from the official [2026–27 Design, Build, Fly Rules](https://aiaa.org/wp-content/uploads/2026/09/DBF-2027-Rules-Draft.pdf) (sections 3.1 and 3.3.3.3) and the [AIAA DBF competition page](https://www.aiaa.org/dbf).
