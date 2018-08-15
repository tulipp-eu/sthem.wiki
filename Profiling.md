A major feature of the analysis utility is to provide better or different profiling of an SDSoC project than is possible using SDSoC itself.  The main limitation of SDSoC is the lack of power and energy profiling.  The analysis utility provides this through the use of the PMU.

Run-time, power and energy profile data is correlated with the code to make it easier to find out where to optimise.  It is desirable to get profiling information on a finer granularity level than the typical function level granularity you get in most profiling tools.  The analysis utility reports profiling results on a basic block granularity level.  This means that e.g. for a complex function with several loops it will be possible to identify how much time or energy is spent in each loop.

One of the most important aspects of a profiling tool is to visualise data in a way that helps the user pinpoint hot areas to optimise.  The analysis utility offers three different ways of visualising the profile.

# CFG Profile View

![CFG Profile](images/cfgprofile.png)

The figure above shows how profile data can be overlayed on the CFG visualisation.  Instead of displaying each box of the CFG using a colour based on its type, the colour instead shows how "hot" that box is.  As an example, if the energy profile is selected, the colour of each box in the CFG is painted with a colour whose intensity corresponds with the energy consumption of that box.  The result is an intuitive and graphical way of finding the hot parts of the software code after profiling.

# Gantt Profile View

![Gantt Profile](images/gantt.png)

Showing profile data in the CFG view highlights how hot different parts of the program structure are.  However, it gives no temporal information.  Different parts of the program are active at different times, and this information is lost in the CFG view.  A Gantt-like graph is available which provides this information.  This is shown in the figure above.  Here the power graph is shown at the top visualising how the power profile changes over time.  Under the power graph there are horizontal bars showing which parts of the program are active at any point in time.

You can look at a subset of the timeline by clicking and dragging the left mouse button.  Use the right mouse button to restore to a full view of the profile.  Ctrl++ and Ctrl+- (or Ctrl+scrollwheel) changes the size of the display.

# Table Profile View

![Table Profile](images/table.png)

The last visualisation mode is the traditional profile table shown in the figure above.  This is similar to what is provided by traditional profiling tools, like gprof.  This table provides more or less the same information as the CFG view, but in a table form with user-selectable sorting.
