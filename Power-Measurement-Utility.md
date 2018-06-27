# Overview

![PMU board](images/lynsyn.jpg)

The extended PMU (see the figure above) is a device designed to measure current for up to 7 different components at the same time, in addition to sample the program counters (PC) of the board under investigation.  

* 7 current sensors

* Non-intrusive sampling of PC from all cores through JTAG, correlated with the current measurements

* 10k measurements per second

* USB connection to the host computer

* The board has a JTAG switch that can programmatically switch between the internal JTAG controller and an external JTAG device

![PMU overview](images/lynsyn_overview.png)

The figure above shows an overview of the PMU and how it is communicating with different connected devices.  The dotted box represents the PMU.  As can be seen, power supply wires are routed through the current sensors and the PMU is connected to the JTAG port of the device under investigation.  A USB connection to the host computer is used for sending commands from the analysis utility to the PMU and for sending measurement data from the PMU to the analysis utility.

# Build and Installation

## HW Installation

1. Go to the power_measurement_utility directory
2. `sudo make install_hw`

## Compiling Firmware and Support SW

This is not necessary, unless you want to change the firmware. 

Requirements:
* SiLabs gecko SDK (get it by installing SimplicityStudio)
* Xilinx FPGA development tools with support for Artix devices
* libusb-1.0 (sudo apt-get install libusb-1.0-0-dev)

Instructions:
1. Go to the power_measurement_utility directory
2. Edit the Makefile such that SDK points to your gecko SDK directory
3. `make`

The resulting binaries are put in `analysis_utility/bin`.

## Running the Test and Calibration Program

The test and calibration program is used to flash the firmware (both MCU and FPGA) to the board and run some board test and calibration procedures.

Requirements:
* Xilinx FPGA development tools in the path.  Tested with SDSoC 2017.2. 
* Xilinx USB cable (or compatible device)
* SiLabs Simplicity Commander in the path.  https://www.silabs.com/products/mcu/programming-options
* EFM32 development board capabale of programming external devices
* JTAG cable (Xilinx 14 pin)

Instructions:
1. Run the bin/lynsyn_tester binary and follow the on-screen instructions

# Main Features

## Sampling Mode

The main purpose of the PMU is to provide correlated current
measurements and PC samples.  When the board is in sampling mode
it will repeatedly measure current on all sensors and read out
PC for all cores over JTAG.  This data is packaged together as
one measurement package and sent to the analysis utility over USB. 

## JTAG Debugger Mode

In order to start and stop measurements accurately at predefined
locations in the application running on the target, the PMU needs
to have some simple JTAG debugger capabilities.  The following JTAG
debugger functionality is available:

* Read out the PCSR from any core.  The PCSR is a
  non-intrusive way of sampling the PC of the target.  PCSR
  can be read without halting the core
* Set HW breakpoint
* Clear HW breakpoint
* Resume execution

## JTAG Pass-Through Mode

To avoid excessive unplugging of JTAG cables and also to get access to advanced JTAG debugging features that are too time consuming to develop for this project, the PMU allows passing through JTAG signals from any standard JTAG debugger device.

This is illustrated in the figure above.  The PMU is connected to the JTAG port of the target device.  In addition, there is a standard Xilinx JTAG debugger connected to the PMU.  The PMU contains a digital switch such that it is possible to choose programmatically if the PMU JTAG core or the external Xilinx JTAG debugger is controlling the output JTAG port and thus the target device.

The purpose of this is to enable the analysis utility to choose to control the target device using either the simpler PMU JTAG controller or the much more feature complete standard Xilinx JTAG debugger.  When the analysis utility (or the developer) needs advanced debugger functionality, the standard JTAG debugger is switched in.  A typical situation is when uploading binaries to the target, or when the developer needs to debug the target with GDB.  When in sampling mode and speed and accuracy is needed, the PMU's JTAG core is switched in.

# Current Sensors

| Shunt size (Rs) | Current range |
|-----------------|---------------|
| 0.025 ohm       |  0A - 5A      |
| 0.05 ohm        |  0A - 2.5A    |
| 0.1 ohm         |  0A - 1.25A   |
| 1 ohm           | 0mA - 125mA   |
| 10 ohm          | 0mA - 12.5mA  |

The size of the shunt resistors R14-R20 determines the current range of the sensors S1-S7.  Best precision and accuracy is achieved when the current range is as small as possible.  The shunt resistor must, therefore, be chosen based on the application.  The table above shows example shunt sizes and corresponding current ranges.  If these ranges are not enough, the following equation can be used to calculate a suitable value for Rs:

Rs = 0.125 / Imax

The following shunt resistors are mounted as default:

| Sensor | Shunt resistor | Shunt size | Current range |
|--------|----------------|------------|---------------|
| S1     | R14            | 0.025 ohm  | 0A - 5A       |
| S2     | R15            | 0.05 ohm   | 0A - 2.5A     |
| S3     | R16            | 0.05 ohm   | 0A - 2.5A     |
| S4     | R17            | 0.1 ohm    | 0A - 1.25A    |
| S5     | R18            | 0.1 ohm    | 0A - 1.25A    | 
| S6     | R19            | 1 ohm      | 0mA - 125mA   |
| S7     | R20            | 10 ohm     | 0mA - 12.5mA  |

# Ports

| Port number | Port Name       | Functionality                           |
|-------------|-----------------|-----------------------------------------|
| J1          | USB             | Connects to the host PC                 |
| J2          | Current sensors | Devices to be measured connects here    |
| J3          | JTAG_out        | Connects to device to be sampled        |
| J4          | JTAG_in         | Connects to a standard Xilinx USB cable |
| J5          | FPGA_debug      | Used for flashing the FPGA Flash        |
| J6          | MCU_debug       | Used for flashing the MCU               |

# USB Communication Protocol

The PMU connects to a PC through USB.  It will identify itself as a USB CDC class device with vendor:product code 10C4:8C1E.  Communication is performed by sending packets between the host and the device.  See `tulipp-tool-chain/power_measurement_utility/mcu/usbprotocol.h` for details on the individual packets.  A typical sampling session can be like the following:

1. Host sends RequestPacket with cmd set to USB_CMD_INIT.  This initializes the PMU and switches the PMU to the external JTAG controller.  PMU responds with the InitReplyPacket containing HW info.

2. Host uses the Xilinx USB cable to upload binaries to the target device

3. Host sends RequestPacket with cmd set to USB_CMD_JTAG_INIT.  This switches the PMU to the internal JTAG controller and initializes the JTAG chain. 

3. Host sends BreakPointRequestPacket with request.cmd set to USB_CMD_BREAKPOINT and the other fields set to represent the sampling start point (typically the address of main()).  PMU sets the breakpoint in the target device. 

4. Host sends BreakPointRequestPacket with request.cmd set to USB_CMD_BREAKPOINT and the other fields set to represent the sampling end point (typically the address of _exit()).  PMU sets the breakpoint in the target device. 

5. Host sends RequestPacket with cmd set to USB_CMD_START_SAMPLING.  This sets the PMU in sampling mode.  The PMU resumes the target device and waits until the target device reaches the start breakpoint.  Then the PMU will send SampleReplyPacket continously to the host until the target device reaches the ending breakpoint.  After reaching the ending breakpoint, a SampleReplyPacket with time set to -1 is sent to signal that sampling has ended, and the PMU switches to the external JTAG controller. 

# Calibration

The device should be calibrated for accurate results.  This is done during production, but can also be done later (e.g when the shunt resistors are changed).

Use the `lynsyn_tester` software to test and calibrate the PMU.

If only doing sensor calibration, the following is needed:

* Adjustable current source (or several fixed sources)

If doing the complete process with all tests and flashing of FPGA and MCU, the following will be needed:

* [Xilinx FPGA development tools](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html) in the path.  Tested with SDSoC 2017.2. 
* [Xilinx USB cable](https://www.xilinx.com/products/boards-and-kits/hw-usb-ii-g.html) (or compatible device)
* [SiLabs Simplicity Commander](https://www.silabs.com/products/mcu/programming-options) in the path.
* [EFM32 starter kit or development kit](https://www.silabs.com/products/development-tools/mcu/32-bit) capabale of programming external devices
* Additional JTAG cable (Xilinx 14 pin)
* Multimeter
* Adjustable current source (or several fixed sources)

Run `lynsyn_tester` and follow the on-screen instructions.
