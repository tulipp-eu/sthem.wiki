This section presents a short tutorial on how to perform energy profiling on an SDSoC project.  Note that not all the functionality of the analysis utility will be covered in this tutorial, but it will be enough to get started.

Part of this tutorial will use the Linux command line.  Deep knowledge about the command line is not necessary, but you will have to know how to open the command line terminal in your Linux system, how to navigate through the file system and how to execute scripts and commands. 

# Preparations

To follow this tutorial, the analysis utility must be built and installed and the PMU must be installed.  This can all be done with the install.sh script found in the sthem directory.  Execute it like this:

`$ ./install.sh`

If you want to build and install the tools manually, read [[Analysis Tool - Build and Installation]] and [[PMU - Build and Installation|Build and Installation]]. 

In addition, SDSoC must be available and in the path.  This is typically done by sourcing the Xilinx settings file in the same terminal as you later will use to run the analysis tool.  The exact syntax depends on your SDSoC installation but is probably done like this:

`$ . /opt/Xilinx/SDx/2018.2/settings64.sh`

Note that you need to do this every time you start a new terminal where you want to use STHEM and/or the Xilinx tools. 

# Tool Configuration

Open the analysis utility.  It must be configured before it can be used if this is the first time.  Open the "File->Settings" dialogue and make sure the configuration corresponds to your system.

The most important thing to configure is:

* Main - Workspace: Your local SDSoC workspace directory

In addition, make sure the following also are correct for your system (the default values are usually OK):

* Build - clang: Name (possibly with full path) of clang executable
* Build - clang++: Name (possibly with full path) of clang++ executable
* Build - llc: Name (possibly with full path) of llc executable
* Build - llvm_ir_parser: Name (possibly with full path) of the
  command line tool built as part of the analysis utility (see the analysis_utility/bin directory).  This must be built using the same LLVM version
  as the clang+llvm binaries above.
* Build - tulipp_source_tool: Name (possibly with full path) of the
  command line tool built as part of the analysis utility (see the analysis_utility/bin directory)
* Build - Assembler and linker: Assemblers and linkers used for Zynq and Zynq Ultrascale+ targets

Make sure that all the command line tools you provided above are available and working. If you did not specify full path, the command line tools must be available in the shell command search path. 

When this is done, the "File->Open SDSoC project" menu will be populated with all the SDSoC projects on your computer.

# Project Creation and Configuration

The first step is to create a project in SDSoC that you want to profile.  The analysis utility reads the build configuration from the SDSoC project so it is important that the project builds and runs correctly from SDSoC before the analysis utility is invoked.

Open the project you want to profile.

# Building

![Toolbars explained](images/toolbar_explained.svg.png)

The project should be built using the analysis utility.  Even if you have built it earlier in SDSoC it should be rebuilt here to get full access to all features of the analysis tool. 

Use the build toolbar (see the figure above).  "Make CFG" will be fast and only build the CFG which will then be visualised.  This is useful if you only want to investigate the CFG of a project without going through the entire build process.  "Make bin" will build the entire project, including CFG, binary and FPGA bitfile.

Press "Make bin".  After completion, you will see the CFG visualised in the centre of the window.  The CFG is interactive, so use double clicks and right clicks to explore the CFG.

# Connecting the PMU

![Lynsyn connected](images/lynsyn_connected_explained.svg.png)

The PMU must be connected before we can create a profile.  See the figure above.  Connect the JTAG_out port to the target device and connect a Xilinx JTAG debugger to the JTAG_in port.  Connect the PMU to the computer running the analysis utility using a standard USB cable.

This is sufficient if only a run-time profile is necessary.  If a power or energy profile is required, the power supplies that are to be measured must be routed through the current sensors on the board.  Connect the power supply to be measured to one of the positive inputs on the screw terminal block (see [[HW Description]] for information about the different current sensors) and connect the corresponding negative output of the screw terminal block to the target device power input.

# Configuring the Profiler

The profiler is configured in the "File->Project settings" dialogue.  In the profiler page you can configure the profiler and enter the specifics of your PMU and target device.  This must be done prior to running the profiler.

# Running the Profiler

The profiler can now be run.  If you left the project settings untouched, the default values will make the profiler measure the entire application on the target, so make sure the application actually exits from main(). If not, the profiler will never complete. 

Click the "Profile" button on the build toolbar and wait until completion.

# Examining the Results

When done, a summary of the results is found by pressing the "Summary" button on the build toolbar.

To visualise profile data in the CFG, make sure to select the "CFG" tab and then choose which profile parameter to visualise with the combobox widget in the CFG toolbar.  To visualise the profile data in a Gantt-like graph, choose the "Profile Graph" tab.  To visualise the profile data in a table, choose the "Profile Table" tab.

For all the visualisations, only one core and one current sensor is visualised at a time.  Two combobox widgets in the main toolbar are used to select core and sensor.
