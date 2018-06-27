# The TULIPP Toolchain: STHEM

High-productivity development of low-power image processing applications on reconfigurable platforms requires mature tool support.
The purpose of the tools is to help the developer focus on core application development by automating recurring, but critical, tasks such as performance instrumentation, design space exploration and vendor tool configuration.
In other words, the tools support the developer in efficiently carrying out the iterations of the generic development process and thereby reduces the time it takes to arrive at an implementation that meets power and performance requirements.  Thus, we are adopting a broad definition of the word toolchain by including any tool that improves the efficiency of executing the generic development process.

The TULIPP toolchain is called STHEM -- an acronym for *Supporting uTilities for Heterogeneous EMbedded image processing platforms*.
At a high-level, STHEM contains two types of tool packages:

* *VT*: VT are existing, industry-grade tool packages that are critical to enable the generic development process on a particular platform instance, and they are commonly supplied by platform vendors or third-party companies. In the TULIPP-PI1 instance, examples of VT are the Xilinx SDSoC development environment and the HIPPEROS real-time operating system. VT are commonly large and complex, and it is both infeasible and inefficient to not use them when they are available.

* *Utilities*:  Utilities are smaller tool packages provided by the TULIPP project that are designed to resolve limitations that hamper developer productivity on a particular platform instance. To facilitate reuse across platform instances, the utilities are designed to be as independent of the VT as possible and are often stand-alone.  A utility may consist of a single hardware or software tool, or a collection of several tools working together to provide a certain functionality. 

# Development Process

![Generic Development Process](images/development-process.png)

The generic development process is an iterative process used by developers to implement image processing applications that meet low-power requirements while leveraging the heterogeneous processing resources available on the platform instance for performance.

The starting point of the generic development process is a baseline application implemented in a high-level language which executes with correct sequential behaviour on a regular desktop computer. High-level partitioning decisions decide which baseline functions should be accelerated and how. Partitioning splits off into accelerator-specific development stages that later join to produce an integrated application with the same correct behaviour as the baseline. Then, the performance of the integrated application is compared to the requirements. If found lacking, new partitioning and development stages are restarted. In this manner, developers iteratively refine the baseline application to ultimately attain the required performance and power consumption.

## Example Workflow using STHEM

The following is one possible workflow involving the analysis utility,
and demonstrates how the different components of the analysis utility
fit together and supports the generic development process. 

* Start with a SW project in SDSoC
* Profile with the analysis utility
* Use the CFG and Gantt views to find the hot parts of the project which are to be converted to HW using HLS
* Use the HLS compatibility analysis to identify incompatibilities with the HLS tool
* Modify the source code accordingly
* Compile and profile the new SW/HW project
* Run DSE on the HW function to find the best pipeline solution

# Contents

* [Analysis Utility](Analysis-Utility)
* [Power Measurement Utility](Power-Measurement-Utility)
* [Tutorial](Tutorial)
