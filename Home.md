![Generic Development Process](images/development-process.png)

# Development Process

We connect all components of a platform instance -- hardware, RTOS, and tools -- using an abstraction called the \textit{generic development process} (figure~\ref{fig:developmentProcess}).  The generic development process is an iterative process used by developers to implement image processing applications that meet low-power requirements while leveraging the heterogeneous processing resources available on the platform instance for performance.

The starting point of the generic development process is a baseline application implemented in a high-level language which executes with correct sequential behaviour on a regular desktop computer. High-level partitioning decisions decide which baseline functions should be accelerated and how. Partitioning splits off into accelerator-specific development stages that later join to produce an integrated application with the same correct behaviour as the baseline. Then, the performance of the integrated application is compared to the requirements. If found lacking, new partitioning and development stages are restarted. In this manner, developers iteratively refine the baseline application to ultimately attain the required performance and power consumption.

Contents:
* [Analysis Utility](Analysis-Utility)
* [Power Measurement Utility](Power-Measurement-Utility)
* [Tutorial](Tutorial)
