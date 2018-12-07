
This section expresses a guideline on how to upgrade firmware. It contains two parts, first for using in production stage and second for
upgrading by user.

# Production Phase

**first time programing :**
* Follow [[Build and Installation]] for compiling Firmware
* Run the `bin/lynsyn_tester binary` and follow the on-screen instructions (select only MCU flashing)

**new version release:** 
* For applying some changes in Analysis Utility go to `/analysis_utility/analysis_tool/src/project/pmu.cpp` and add new software version and file crc to firmwarCRC array then Go to the analysis_utility directory and make.
* Release new lynsyn_main.bin and analysis_utility software.


# User phase

**Analysis Utility**
* Follow [[Build Instructions]] for comiling Analysis Utility application
* Run the `bin/analysis_tool` 
* open `help->Update`
* Select binary file for upgrading(lynsyn_main.bin)


