This section presents a short tutorial on how to perform energy profiling on an SDSoC project.  Note that not all the functionality of the analysis utility will be covered in this tutorial, but it will be enough to get started.

# Tool Configuration

Open the analysis utility.  If this is the first time, it must be configured before it can be used.  Open the "File->Settings" dialogue and make sure the configuration corresponds to your system.

The most important things to configure are:

* Main - SDSoC directory: Where you have installed SDSoC
* Main - Workspace: Your local SDSoC workspace
* Main - SDSoC version: The version of your SDSoC installation

* Build - clang: Name (possibly with full path) of clang executable
* Build - clang++: Name (possibly with full path) of clang++ executable
* Build - llc: Name (possibly with full path) of llc executable

* Build - llvm_ir_parser: Name (possibly with full path) of the
  command line tool.  This must be built using the same LLVM version
  as the clang+llvm binaries above.

* Build - tulipp_source_tool: Name (possibly with full path) of the
  command line tool

* Build - Assembler and linker paths: Path to assembler and linkers used for Zynq and Zynq Ultrascale+ targets

When this is done, the "File->Open SDSoC project" menu will be populated with all the SDSoC projects on your computer.

# Project Creation and Configuration

The first step is to create a project in SDSoC that you want to profile.  The analysis utility reads the build configuration from the SDSoC project so it is important that the project builds and runs correctly from SDSoC before the analysis utility is invoked.

Open the project you want to profile.

You might need to modify the system include directories in order to do a successful compile.

Open the "File->Project settings" dialogue and edit the "Build - System include directories" field. 

# Building

![Toolbars explained](images/toolbar_explained.svg.png)

The project must be built using the analysis utility.  Even if you have built it earlier in SDSoC it must be rebuilt here because the build process is different.

Use the build toolbar (see the figure above).  "Make CFG" will be fast and only build the CFG which will then be visualised.  This is useful if you only want to investigate the CFG of a project without going through the entire build process.  "Make bin" will build the entire project, including CFG, binary and FPGA bitfile.

Press "Make bin".  After completion, you will see the CFG visualised in the centre of the window.  The CFG is interactive, so use double clicks and right clicks to explore the CFG.

# Connecting the PMU

![Lynsyn connected](images/lynsyn_connected_explained.svg.png)

The PMU must be connected before we can create a profile.  See the figure above.  Connect the JTAG out port to the target device and connect a Xilinx JTAG debugger to the JTAG in port.  Connect the PMU to the computer running the analysis utility using a standard USB cable.

This is sufficient if only a run-time profile is necessary.  If a power or energy profile is required, the power supplies that are to be measured must be routed through the current sensors on the board.  Connect the power supply to be measured to one of the inputs on the screw terminal block and connect the corresponding output of the screw terminal block to the target device power input.

# Configuring the Profiler

The profiler is configured in the "File->Project settings" dialogue.  In the profiler page you can configure the profiler and enter the specifics of your PMU and target device.  This must be done prior to running the profiler. 

# Running the Profiler

The profiler can now be run.  The profiler will measure the entire application on the target, so make sure the application actually exits from main().

Click the "Profile" button on the build toolbar and wait until completion.

# Examining the Results

When done, a summary of the results is found by pressing the "Summary" button on the build toolbar.

To visualise profile data in the CFG, make sure to select the "CFG" tab and then choose which profile parameter to visualise with the combobox widget in the CFG toolbar.  To visualise the profile data in a Gantt-like graph, choose the "Profile Graph" tab.  To visualise the profile data in a table, choose the "Profile Table" tab.

For all the visualisations, only one core and one current sensor is visualised at a time.  Two combobox widgets in the main toolbar are used to select core and sensor.
