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
