# Requirements:
* Qt5 (tested with 5.9 and 5.10) with charts and sqlite support
* libusb-1.0
* llvm and clang (tested with v4.0, v5.0 and v6.0)

Requirements are met on Ubuntu 18.04 with the following command:
* sudo apt install build-essential qt5-default libqt5charts5-dev libqt5sql5 libqt5sql5-sqlite libusb-1.0-0-dev llvm-6.0 llvm-6.0-dev clang-6.0 libclang-6.0-dev clang

Requirements are met on Ubuntu 17.10 with the following command:
* sudo apt install build-essential qt5-default libqt5charts5-dev libqt5sql5 libqt5sql5-sqlite libusb-1.0-0-dev llvm-5.0 llvm-5.0-dev clang-5.0 libclang-5.0-dev

Requirements are met on Ubuntu 16.04 with the following:
* sudo apt install build-essential libusb-1.0-0-dev llvm-5.0 llvm-5.0-dev clang-5.0 libclang-5.0-dev
* Install Qt5.9 from the [Qt homepage](https://www.qt.io/download)
  * Remember to also get the charts and sql (with sqlite) modules

# Instructions:
1. Enter the analysis_utility directory
2. Edit the Makefile so that the variables at the top correspond to your environment
3. `make`

The resulting binaries are put in `analysis_utility/bin`.  `analysis_tool` is the main executable and frontend to all other tools.  You should put `analysis_utility/bin` in the path. 
