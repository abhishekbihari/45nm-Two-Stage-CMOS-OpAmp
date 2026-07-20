# 45nm Two-Stage CMOS Operational Amplifier

## Overview

This project presents the design and simulation of a **two-stage CMOS operational amplifier** using **Cadence Virtuoso** in **45nm CMOS technology**. The operational amplifier is designed using a differential input stage followed by a common-source gain stage to achieve high voltage gain and stable operation. The design was verified through DC operating point analysis, AC analysis, transient response, and layout implementation.

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology | 45nm CMOS |
| Supply Voltage | 1 V |
| Design Tool | Cadence Virtuoso |
| Topology | Two-Stage CMOS Operational Amplifier |

---

# Complete Schematic

The complete transistor-level schematic of the two-stage operational amplifier designed in Cadence Virtuoso.

![Complete Schematic](schematics.png.jpg)

---

# DC Operating Point

The DC operating point analysis verifies that all MOS transistors are biased in the **saturation region**, which is essential for proper amplifier operation.

## NMOS Operating Point

The figure below shows the operating point of all NMOS transistors.

![NMOS](dc_operating_points_nmos.jpg)

---

## PMOS Operating Point

The figure below shows the operating point of all PMOS transistors.

![PMOS](dc_operating_points_pmos.jpg)

---

## Combined DC Operating Point

The combined operating point confirms the correct biasing of all transistors in the amplifier.

![Combined DC](combined_dc_op.jpg)

---

# Layout

The layout of the two-stage CMOS operational amplifier was implemented in Cadence Virtuoso using **45nm CMOS technology**.

![Layout](layout.png.jpg)

---

# AC Analysis

The AC analysis was performed to evaluate the voltage gain, bandwidth, and phase characteristics of the amplifier.


## AC Gain Response

The AC gain response of the two-stage CMOS operational amplifier obtained from AC analysis. This plot illustrates the variation of output gain with frequency. It is used to evaluate the amplifier's frequency response, gain characteristics, and bandwidth.

<p align="center">
  <img src="Gain_plot.png" width="800">
</p>


## Phase Response

The phase response of the two-stage CMOS operational amplifier obtained from AC analysis. This plot illustrates the phase shift of the amplifier as a function of frequency and is used to analyze the stability and dynamic behavior of the amplifier.

<p align="center">
  <img src="Phase_plot.png" width="800">
</p>

# Transient Analysis

Transient simulation was performed to verify the time-domain response of the operational amplifier.

![Transient Response](transient.png)

---

# Tools Used

- Cadence Virtuoso
- 45nm CMOS Technology
- Analog Design Environment (ADE)

---

# Project Features

- Two-stage CMOS operational amplifier
- Differential input stage
- Current mirror biasing
- Active load implementation
- DC Operating Point Analysis
- AC Analysis
- Transient Analysis
- Layout Design

---

# Author

**Abhishek Pratap Rana**

M.Tech (Research), Electronics and Communication Engineering  
Indian Institute of Technology (ISM) Dhanbad
