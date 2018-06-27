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

Contents:
* [Analysis Utility](Analysis-Utility)
* [Power Measurement Utility](Power-Measurement-Utility)
* [Tutorial](Tutorial)
