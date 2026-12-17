# MSI Afterburner – Auto Hardware OSD

<p align="center">
  <strong>A clean, dynamic and hardware-aware gaming overlay.</strong>
</p>

A customized MSI Afterburner configuration designed to display essential hardware statistics in a clean, organized, and easy-to-read On-Screen Display (OSD).

Unlike traditional configurations with hardcoded hardware names, this setup uses RTSS dynamic macros to automatically identify and display CPU and GPU names.

**No manual hardware name editing required.**

---

## Features

### 🖥️ Automatic Hardware Identification
- **GPU Name:** Automatically displays the detected graphics card using `%GPU%`.
- **CPU Name:** Automatically displays the processor using `%CPU%`.
- **RAM:** Displays the system memory information using `%RAM%`.
- **Application Detection:** Uses `<APP>` to identify the running graphics application/API.

### 🎮 GPU Monitoring
Real-time graphics card statistics:

- GPU Utilization (%)
- GPU Temperature (°C)
- GPU Power Consumption (W)
- GPU Core Clock (MHz)
- VRAM Usage

### ⚡ CPU Monitoring
Real-time processor statistics:

- CPU Utilization (%)
- CPU Temperature (°C)
- CPU Power Consumption (W)
- CPU Clock Speed (MHz)

### 📊 Gaming Performance
Monitor your gaming performance with:

- Real-time FPS
- Average FPS (AVG)
- 1% Low FPS
- Frametime Monitoring
- Frametime Graph

### 🎨 Clean OSD Layout
- Organized hardware sections.
- Separate CPU and GPU information.
- Color-coded statistics.
- Adjustable text sizing and alignment.
- Frametime graph visualization.
- Designed for an easy-to-read gaming overlay.

---

## OSD Layout

The overlay is organized into four main sections:

| Section | Information |
|---|---|
| GPU | Name, Load, Temperature, Power, Clock, VRAM |
| CPU | Name, Load, Temperature, Power, Clock |
| Memory | RAM Usage |
| Gaming | FPS, AVG, 1% Low, Frametime Graph |

---

## Installation

**Requirements**
- MSI Afterburner
- RivaTuner Statistics Server (RTSS)

**Setup**

1. Close MSI Afterburner and RTSS.
2. Back up your existing configuration.
3. Locate your MSI Afterburner installation directory.
4. Navigate to the `Profiles` folder.
5. Replace the existing `MSIAfterburner.cfg` with the provided configuration.
6. Restart MSI Afterburner and RTSS.
7. Launch a game and check your OSD.

**Default installation path:**

`C:\Program Files (x86)\MSI Afterburner\Profiles\`

---

## Important Notes

- Automatic hardware identification depends on RTSS macro support.
- Available monitoring sensors depend on your hardware and drivers.
- AVG and 1% Low statistics require benchmark recording to update.
- Some hardware configurations may require adjustments to sensor selection.
- Always back up your original configuration before replacing it.

This configuration has not been verified across every hardware combination. Compatibility may vary depending on MSI Afterburner, RTSS, GPU, CPU, and driver versions.

---

## Project Goal

The goal of this project is to provide a portable, hardware-aware MSI Afterburner OSD configuration that can be used across different gaming PCs without manually changing CPU and GPU names.

**One configuration. Different hardware. Automatic identification.**

---

*Made for gamers who want clean, informative, real-time hardware monitoring.*
