# Overview

The analysis utility is designed to help developers of embedded vision systems improve the quality of their software and HLS code.  

The analysis utility has three main features:

* It gives the developer the possibility to do both visual and automatic analysis of the project code.  This is a static analysis based on the CFG of the code.

* The utility gives extended support for profiling using the PMU.  Run-time, power and energy profiling is provided, and profiling data is correlated with the program code.  The profile is visualised in several different ways, providing the developer with different angles of view to the system under investigation.

* The last major feature of the analysis utility is the automatic DSE component.  In the current version, the DSE component enables the developer to automatically search through different variants of the HLS parts of the system and present the best solution to the developer.

[[Build Instructions]]

[[CFG Analysis]]

[[Profiling]]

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

