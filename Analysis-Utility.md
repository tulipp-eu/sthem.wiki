The analysis utility is designed to help developers of embedded vision systems improve the quality of their software and HLS code.  

The analysis utility has three main features:

* It gives the developer the possibility to do both visual and automatic analysis of the project code.  This is a static analysis based on the CFG of the code.

* The utility gives extended support for profiling using the PMU.  Run-time, power and energy profiling is provided, and profiling data is correlated with the program code.  The profile is visualised in several different ways, providing the developer with different angles of view to the system under investigation.

* The last major feature of the analysis utility is the automatic DSE component.  In the current version, the DSE component enables the developer to automatically search through different variants of the HLS parts of the system and present the best solution to the developer.

# Contents

[[Build Instructions]]

[[CFG Analysis]]

[[Profiling]]

[[Automatic Design Space Exploration]]

[[Project Creation]]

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

