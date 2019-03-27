# Current development version
* Analysis Utility
  * Bugfixes
  * Added support for -files (splitting HW functions over several files)
  * Added support for exporting measurements to a CSV file
* PMU
  * Autodetecting target board configuration
  * Receives idcode/irlen values over USB
  * Support for single samples over USB

# V1.5
* Analysis Utility
  * Bugfixes
  * Better custom project support
* PMU
  * Added support for ZU4-EV

# V1.4
* Analysis Utility
  * Bugfixes
  * FW upgrade support
  * Support SDSoC 2018.2
  * Compiler wrapper to be used when integrating into an external build system
* PMU
  * Bugfixes
  * Two point calibration
  * USB firmware upgrade

# V1.3
* Analysis Utility
  * Bugfixes
* PMU
  * Frame support
  * Bugfixes

# V1.2
* Analysis Utility
  * Bugfixes
  * SQL database for measurements
  * Controllable from the command line
  * Instrumentation (functioncall / loopcount)
* PMU
  * Performance improvement
  * Added support for triggering sampling through GPIO
  * Profile without PC sampling
  * Profile without breakpoints
  * I2C sampling

# V1.1
* Analysis Utility
  * Support for SDSoC 2017.4
  * Better automatic detection of SDSoC environment
  * Fixed many bugs (not reported in the issue tracker)
* PMU
  * Fixed [issue 1](https://github.com/tulipp-eu/sthem/issues/1)
  * Fixed [issue 2](https://github.com/tulipp-eu/sthem/issues/2)

# V1.0
* First public release.
* Analysis Utility
  * Support for SDSoC 2016.2 and 2017.2
* PMU
  * Support for EMC2DP with TE0715 (zynq) and TE0820 (zynq ultrascale+)
