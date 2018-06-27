![Generic Development Process](images/development-process.png)

The generic development process is an iterative process used by developers to implement image processing applications that meet low-power requirements while leveraging the heterogeneous processing resources available on the platform instance for performance.

The starting point of the generic development process is a baseline application implemented in a high-level language which executes with correct sequential behaviour on a regular desktop computer. High-level partitioning decisions decide which baseline functions should be accelerated and how. Partitioning splits off into accelerator-specific development stages that later join to produce an integrated application with the same correct behaviour as the baseline. Then, the performance of the integrated application is compared to the requirements. If found lacking, new partitioning and development stages are restarted. In this manner, developers iteratively refine the baseline application to ultimately attain the required performance and power consumption.

## Example Workflow using STHEM

The following is one possible workflow involving the TULIPP utilities,
and demonstrates how the different components of the utilities
fit together and support the generic development process. 

* Start with a SW project in SDSoC
* Profile with the [[analysis tool|Analysis Utility]] using the [[PMU|Power Measurement Utility]]
* Use the CFG and Gantt views of the analysis tool to find the hot parts of the project which are to be converted to HW using HLS
* Use the HLS compatibility analysis of the analysis tool to identify incompatibilities with the HLS tool
* Modify the source code accordingly
* Compile and profile the new SW/HW project
* Run DSE in the analysis tool on the HW function to find the best pipeline solution
