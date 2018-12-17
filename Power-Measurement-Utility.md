![PMU board](images/lynsyn.jpg)

The PMU (see the figure above) is a device designed to measure current for up to 7 different components at the same time, in addition to sample the program counters (PC) of the board under investigation.  

* 7 current sensors

* Non-intrusive sampling of PC from all cores through JTAG, correlated with the current measurements

* Up to 10k measurements per second

* USB connection to the host computer

* The board has a JTAG switch that can programmatically switch between the internal JTAG controller and an external JTAG device

The PMU is controlled using SW running on a host PC.  The [[Analysis Utility]] can be used for this (see the [[Tutorial]] for getting started).  Alternatively, a custom program can be written to communicate with the PMU using libusb (see [[USB protocol description|Firmware Description]]).

# Contents

* [[PMU Overview]]
* [[Build and Installation]]
* [[HW Description]]
* [[Firmware Description]]
* [[Calibration]]
