One of the main features of the analysis utility is that it constructs a CFG from the program code, which is then used both internally for automatic analyses, but also for providing a visualisation of the structure of the code.  The constructed CFG is a type of hierarchical and extended CFG, and its hierarchical nature makes it suitable for quick browsing and navigation.

![Analysis Tool](images/analysis.png)

The figure above shows the CFG tab of the analysis utility.  This is where all activities related to the CFG are accessible for the user.  To the left there is a hierarchical list view of the program structure.  Clicking in the list view will select which part of the program is visualised in the middle part of the window.  In the middle there is a graphical, interactive view of the CFG.  Individual hierarchical boxes can be expanded by double-clicking, and control flow (edges in the graph) can be highlighted.  The source code corresponding to the CFG is shown to the right of the CFG view.  When clicking on any box in the CFG view, the corresponding source code lines are highlighted to show which parts of the code has been compiled to that specific box in the CFG.

The CFG consists of the following main hierarchical entities:

* *Module*: Represents an entire compilation unit (an entire source file)

* *Function*: A software or hardware function

* *Loop*: Each loop is represented by the loop box

* *Region*: A region is a part of the CFG that has a single entry and a single exit.  A typical if-statement is an example, and all detected regions are represented by the region box.

* *BasicBlock*: Each basic block is represented by the BasicBlock box.  If expanded, instructions of the basic block are shown.  Function call instructions can be expanded to the full function.  The possibility to visually expand function calls within functions makes a CFG view of the `main()` function a full hierarchical view of the entire program.

At any time, the user may run a static analysis of the selected part of the CFG to find possible incompatibilities with the Xilinx HLS tool.  If any incompatibilities are found, they are listed at the bottom right so that the user may correct them before targeting the code for HLS synthesis.  This static analysis is almost instant and is therefore much faster than running the HLS tool just to find possible incompatibilities.  The analysis is based on the Xilinx HLS user guide which provides an overview of how to write C code in a way compatible with the HLS tool.  The results are simple and easy to understand and is helpful in the initial phase of converting a SW function into a HW function.
