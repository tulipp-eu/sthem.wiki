# USB Communication Protocol

The PMU connects to a PC through USB.  It will identify itself as a USB CDC class device with vendor:product code 10C4:8C1E.  Communication is performed by sending packets between the host and the device.  See `tulipp-tool-chain/power_measurement_utility/mcu/usbprotocol.h` for details on the individual packets.  A typical sampling session can be like the following:

1. Host sends RequestPacket with cmd set to USB_CMD_INIT.  This initializes the PMU and switches the PMU to the external JTAG controller.  PMU responds with the InitReplyPacket containing HW info.

2. Host uses the Xilinx USB cable to upload binaries to the target device

3. Host sends RequestPacket with cmd set to USB_CMD_JTAG_INIT.  This switches the PMU to the internal JTAG controller and initializes the JTAG chain. 

3. Host sends BreakPointRequestPacket with request.cmd set to USB_CMD_BREAKPOINT and the other fields set to represent the sampling start point (typically the address of main()).  PMU sets the breakpoint in the target device. 

4. Host sends BreakPointRequestPacket with request.cmd set to USB_CMD_BREAKPOINT and the other fields set to represent the sampling end point (typically the address of _exit()).  PMU sets the breakpoint in the target device. 

5. Host sends RequestPacket with cmd set to USB_CMD_START_SAMPLING.  This sets the PMU in sampling mode.  The PMU resumes the target device and waits until the target device reaches the start breakpoint.  Then the PMU will send SampleReplyPacket continously to the host until the target device reaches the ending breakpoint.  After reaching the ending breakpoint, a SampleReplyPacket with time set to -1 is sent to signal that sampling has ended, and the PMU switches to the external JTAG controller. 
