![PMU board](images/lynsyn.jpg)

The extended PMU (see the figure above) is a device designed to measure current for up to 7 different components at the same time, in addition to sample the program counters (PC) of the board under investigation.  

* 7 current sensors

* Non-intrusive sampling of PC from all cores through JTAG, correlated with the current measurements

* 10k measurements per second

* USB connection to the host computer

* The board has a JTAG switch that can programmatically switch between the internal JTAG controller and an external JTAG device

![PMU overview](images/lynsyn_overview.png)

The figure above shows an overview of the PMU and how it is communicating with different connected devices.  The dotted box represents the PMU.  As can be seen, power supply wires are routed through the current sensors and the PMU is connected to the JTAG port of the device under investigation.  A USB connection to the host computer is used for sending commands from the analysis utility to the PMU and for sending measurement data from the PMU to the analysis utility.

[[Build and Installation]]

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

* [[Current Sensors]]
* [[HW Description]]
* [[Firmware Description]]
* [[Calibration]]
