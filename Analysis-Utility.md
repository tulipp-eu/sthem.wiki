# Overview

The analysis utility is designed to help developers of embedded vision systems improve the quality of their software and HLS code.  

The analysis utility has three main features:

* It gives the developer the possibility to do both visual and automatic analysis of the project code.  This is a static analysis based on the CFG of the code.

* The utility gives extended support for profiling using the PMU.  Run-time, power and energy profiling is provided, and profiling data is correlated with the program code.  The profile is visualised in several different ways, providing the developer with different angles of view to the system under investigation.

* The last major feature of the analysis utility is the automatic DSE component.  In the current version, the DSE component enables the developer to automatically search through different variants of the HLS parts of the system and present the best solution to the developer.

[[Build Instructions]]

# Build Instructions

Requirements:
* Qt5.9 with charts and serialport
* libusb-1.0
* clang (tested with v4.0, v5.0 and v6.0)

Requirements are met on Ubuntu 18.04 with the following command:
* sudo apt install build-essential qt5-default libqt5charts5-dev libqt5serialport5-dev libusb-1.0-0-dev clang-6.0 libclang-6.0-dev

Requirements are met on Ubuntu 17.10 with the following command:
* sudo apt install build-essential qt5-default libqt5charts5-dev libqt5serialport5-dev libusb-1.0-0-dev clang-5.0 libclang-5.0-dev

Requirements are met on Ubuntu 16.04 with the following:
* sudo apt install build-essential libusb-1.0-0-dev clang-5.0 libclang-5.0-dev
* Install Qt5.9 from the [Qt homepage](https://www.qt.io/download)

Instructions:
1. Enter the analysis_utility directory
2. Edit the Makefile so that the variables at the top correspond to your environment
3. `make`

The resulting binaries are put in `analysis_utility/bin`.  `analysis_tool` is the main executable and frontend to all other tools. 

# CFG Analysis

One of the main features of the analysis utility is that it constructs a CFG from the program code, which is then used both internally for automatic analyses, but also for providing a visualisation of the structure of the code.  The constructed CFG is a type of hierarchical and extended CFG, and its hierarchical nature makes it suitable for quick browsing and navigation.

![Analysis Tool](images/analysis.png)

The figure above shows the CFG tab of the analysis utility.  This is where all activities related to the CFG are accessible for the user.  To the left there is a hierarchical list view of the program structure.  Clicking in the list view will select which part of the program is visualised in the middle part of the window.  In the middle there is a graphical, interactive view of the CFG.  Individual hierarchical boxes can be expanded by double-clicking, and control flow (edges in the graph) can be highlighted.  The source code corresponding to the CFG is shown to the right of the CFG view.  When clicking on any box in the CFG view, the corresponding source code lines are highlighted to show which parts of the code has been compiled to that specific box in the CFG.

The CFG consists of the following main hierarchical entities:

* *Module*: Represents an entire compilation unit (an entire source file)

* *Function*: A software or hardware function

* *Loop*: Each loop is represented by the loop box

* *Region*: A region is a part of the CFG that has a single entry and a single exit.  A typical if-statement is an example, and all detected regions are represented by the region box.

* *BasicBlock*: Each basic block is represented by the BasicBlock box.  If expanded, instructions of the basic block are shown.  Function call instructions can be expanded to the full function.  The possibility to visually expand function calls within functions makes a CFG view of the `main()` function a full hierarchical view of the entire program.

At any time, the user may run a static analysis of the selected part of the CFG to find possible incompatibilities with the Xilinx HLS tool.  If any incompatibilities are found, they are listed at the bottom right so that the user may correct them before targeting the code for HLS synthesis.  This static analysis is almost instant and is therefore much faster than running the HLS tool just to find possible incompatibilities.  The analysis is based on the Xilinx HLS user guide which provides an overview of how to write C code in a way compatible with the HLS tool.  The results are simple and easy to understand and is helpful in the initial phase of converting a SW function into a HW function.

# Profiling

A major feature of the analysis utility is to provide better or different profiling of an SDSoC project than is possible using SDSoC itself.  The main limitation of SDSoC is the lack of power and energy profiling.  The analysis utility provides this through the use of the PMU.

Run-time, power and energy profile data is correlated with the code to make it easier to find out where to optimise.  It is desirable to get profiling information on a finer granularity level than the typical function level granularity you get in most profiling tools.  The analysis utility reports profiling results on a basic block granularity level.  This means that e.g. for a complex function with several loops it will be possible to identify how much time or energy is spent in each loop.

One of the most important aspects of a profiling tool is to visualise data in a way that helps the user pinpoint hot areas to optimise.  The analysis utility offers three different ways of visualising the profile.

## CFG Profile View

![CFG Profile](images/cfgprofile.png)

The figure above shows how profile data can be overlayed on the CFG visualisation.  Instead of displaying each box of the CFG using a colour based on its type, the colour instead shows how "hot" that box is.  As an example, if the energy profile is selected, the colour of each box in the CFG is painted with a colour whose intensity corresponds with the energy consumption of that box.  The result is an intuitive and graphical way of finding the hot parts of the software code after profiling.

## Gantt Profile View

![Gantt Profile](images/gantt.png)

Showing profile data in the CFG view highlights how hot different parts of the program structure are.  However, it gives no temporal information.  Different parts of the program are active at different times, and this information is lost in the CFG view.  A Gantt-like graph is available which provides this information.  This is shown in the figure above.  Here the power graph is shown at the top visualising how the power profile changes over time.  Under the power graph there are horizontal bars showing which parts of the program are active at any point in time.

## Table Profile View

![Table Profile](images/table.png)

The last visualisation mode is the traditional profile table shown in the figure above.  This is similar to what is provided by traditional profiling tools, like gprof.  This table provides more or less the same information as the CFG view, but in a table form with user-selectable sorting.

# Automatic Design Space Exploration

Automatic DSE is the last major feature of the analysis utility.  The DSE component allows automatically compiling and profiling a large number of variants of the code, in order to find the best one.  This is useful when there is some parameter that can be tuned, where it is not obvious which parameter value is the best one.  The DSE component can then search through the parameter space and report the best one.

In the current version of the analysis utility, the DSE component supports tuning at the loop pipeline level.  In an HLS HW function, loops can be pipelined and unrolled.  To get the best possible performance, the designer has to specify pipelining using #pragma statements.  If there is a hierarchy of loops, the HLS tool needs to know at which loop level the iterations are to be executed in a single cycle.  Every loop below this level will then be unrolled.  See the Xilinx HLS user guide for more information on loop pipelining.

It is not always easy to see which loop level is the best one, or how choosing different levels will affect run-time, energy consumption and logic size.  An automatic DSE algorithm will allow you to automatically try out a large number of solutions and report the results in a graph.  The DSE component of the analysis utility provides this feature.

![DSE results](images/dseresults.png)
![DSE results](images/dseresults2.png)

The figures above shows how results are visualised after completion of the automatic DSE.  The best solution, given a property to optimise for, is displayed at the top.  The user can choose to copy the best solution to the project directory and continue development on that one.  A graph with all solutions are shown at the bottom.  Different properties can be chosen for the different axes in order to display different dimensions of the solution space.  One figure shows run-time vs energy.  For this application the relationship is completely linear, so the pareto front consists of just a single point.  A more interesting pareto front is found in the other figure where the number of utilised DSPs vs energy is shown.

# Project Creation

The analysis tool is designed to integrate nicely with SDSoC.  See the [[Tutorial]] for an example on how to open an SDSoC project.

In addition, the analysis tool supports creating custom, or stand-alone, projects where SDSoC is not used.  When creating a custom project, all parameters otherwise read from the SDSoC project file must now be specified manually in the "File->Project settings" dialogue in order.

The profiler can also be run on a custom project without compiling the project through the analysis tool.  In that case, a custom elf file (compiled elsewhere) must be provided in the "File->Project settings->Profiler" dialogue. 

# Intended Workflow

The following is one possible workflow involving the analysis utility,
and demonstrates how the different components of the analysis utility
fit together:

* Start with a SW project in SDSoC

* Profile with the analysis utility

* Use the CFG and Gantt views to find the hot parts of the project which are to be converted to HW using HLS

* Use the HLS compatibility analysis to identify incompatibilities with the HLS tool

* Modify the source code accordingly

* Compile and profile the new SW/HW project

* Run DSE on the HW function to find the best pipeline solution

