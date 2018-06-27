The analysis tool is designed to integrate nicely with SDSoC.  See the [[Tutorial]] for an example on how to open an SDSoC project.

In addition, the analysis tool supports creating custom, or stand-alone, projects where SDSoC is not used.  When creating a custom project, all parameters otherwise read from the SDSoC project file must now be specified manually in the "File->Project settings" dialogue in order.

The profiler can also be run on a custom project without compiling the project through the analysis tool.  In that case, a custom elf file (compiled elsewhere) must be provided in the "File->Project settings->Profiler" dialogue. 
