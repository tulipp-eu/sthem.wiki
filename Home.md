This wiki documents the STHEM utilities found in the [STHEM GitHub repository](https://github.com/tulipp-eu/sthem), part of the TULIPP EU Project.

The TULIPP project focuses on making the process of developing embedded image processing systems more efficient. These systems often include conflicting goals, such as high performance and low energy consumption.  They frequently use heterogeneous processing resources to meet the requirements, and they can be quite complex to design.  The TULIPP project aims to provide tools, reference platforms, example applications and guidelines to aid the designers of these kinds of systems.

# The TULIPP Toolchain: STHEM

High-productivity development of low-power image processing applications on reconfigurable platforms requires mature tool support.  The purpose of the tools is to help the developer focus on core application development by automating recurring, but critical, tasks such as performance instrumentation, design space exploration and vendor tool configuration.  In other words, the tools support the developer in efficiently carrying out the iterations of [[the development process|Development Process]] and thereby reduces the time it takes to arrive at an implementation that meets power and performance requirements.  Thus, we are adopting a broad definition of the word toolchain by including any tool that improves the efficiency of executing the generic development process.

The TULIPP toolchain is called STHEM - an acronym for *Supporting uTilities for Heterogeneous EMbedded image processing platforms*.  At a high-level, STHEM contains two types of tool packages:

* *Vendor Tools (VTs)*: VTs are existing, industry-grade tool packages that are critical to enable the generic development process on a particular platform instance, and they are commonly supplied by platform vendors or third-party companies. In the TULIPP-PI1 instance, examples of VT are the Xilinx SDSoC development environment and the HIPPEROS real-time operating system. VT are commonly large and complex, and it is both infeasible and inefficient to not use them when they are available.

* *Utilities*:  Utilities are smaller tool packages provided by the TULIPP project that are designed to resolve limitations that hamper developer productivity on a particular platform instance. To facilitate reuse across platform instances, the utilities are designed to be as independent of the VT as possible and are often stand-alone.  A utility may consist of a single hardware or software tool, or a collection of several tools working together to provide a certain functionality. 

# Contents

* [[Development Process]]
* Vendor Tools:
  * [Xilinx SDSoC 2017.4](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html) (external link)
  * [HIPPEROS](http://www.hipperos.com/) (external link)
* Utilities:
  * [Analysis Utility](Analysis-Utility)
  * [Power Measurement Utility](Power-Measurement-Utility)
* [Tutorial](Tutorial)
