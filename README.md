# VoltMonitor
A lightweight Windows power monitoring utility with real-time graphs, baseline calibration, and USB power consumption estimation.

# ⚡ VoltMonitor

**Monitor. Measure. Understand.**

VoltMonitor is a lightweight Windows application designed to monitor real-time laptop power consumption and estimate USB device power usage without requiring an external power meter.

## Features

- Real-time battery power monitoring
- Live power consumption graph
- Baseline power calibration
- Estimated USB device power consumption (W)
- Estimated USB device current (mA)
- Simple graphical user interface
- Standalone Windows executable
- No separate Python installation required for the EXE

## How It Works

VoltMonitor uses differential power measurement to estimate the power consumption of connected USB devices.

1. Measures the laptop's baseline power consumption.
2. Records power consumption after connecting a USB device.
3. Calculates the difference between the measurements.
4. Estimates USB current assuming a 5V supply.

## Installation

1. Open the Releases section of this repository.
2. Download the latest Windows executable.
3. Open the application.
4. No additional installation is required.

## How to Use

1. Disconnect your laptop charger.
2. Disconnect the USB device you want to test.
3. Launch VoltMonitor.
4. Start monitoring.
5. Click Calibrate and wait until calibration is complete.
6. Connect your USB device.
7. Observe the estimated power and current readings.

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- Laptop with compatible WMI battery sensors
- Battery-powered operation during testing

## Measurement Limitations

VoltMonitor estimates USB power consumption indirectly using total system battery discharge data.

Background applications, CPU activity, screen brightness, power conversion losses, and other system components may affect measurement accuracy.

VoltMonitor does not directly measure USB port voltage, current, or fan RPM. It is not a replacement for a dedicated USB power meter.

## Built With

- Python 3.12
- Tkinter
- Windows Management Instrumentation (WMI)
- PyInstaller

## Development Status

Version: 2.0.0 Beta

VoltMonitor is an experimental software project. Initial testing was successfully performed on an MSI Raider GE68HX 13VF running Windows 11.

Compatibility with other laptops has not yet been verified.

## Feedback

Bug reports, suggestions, and compatibility reports are welcome through the GitHub Issues section.

## About the Project

VoltMonitor was developed as an independent software project exploring hardware monitoring, electrical power estimation, and Python application development.

---

**VoltMonitor — Monitor. Measure. Understand.**
