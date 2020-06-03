 * [Introduction](#introduction)  
 * [Details](#details)  
  * [Copy curve data to clipboard](#copy-curve-data-to-the-clipboard)  
![Analytics](https://ga-beacon-279122.nn.r.appspot.com/UA-56986679-3/plot-statistics?pixel)
***

## Introduction

This tutorial will show the power of GUI for online monitoring of the core process. The idea is that all statistics from the RTAB-Map algorithm are sent after every iteration to the GUI. These statistics can be plotted/viewed in different ways.

## Details

 * Open RTAB-Map application.

 * Show the Statistics panel : Menu Window -> "Show view" -> Statistics.

  [[doc/Tutorials/PlotStatistics/menu_stats.png]]

 * Show the Posterior panel : Menu Window -> "Show view" -> A posteriori PDF.

  [[doc/Tutorials/PlotStatistics/menu_pdf.png]]

 * You should see some tabs appearing at the bottom of the Statistics panel. Expand the Timing tab. You should now see a main window like this (vertical layout is set in the GUI settings of the Preferences dialog).

  [[doc/Tutorials/PlotStatistics/main_begin.png]]

 * Create a new plot figure with "Total time" statistic in the "Timing" tab.

  [[doc/Tutorials/PlotStatistics/stat_total.png]]

  [[doc/Tutorials/PlotStatistics/figure1_begin.png]]

 * You can customize some attributes of the plot with a right-click on the figure. Here we set "Maximum items shown" to 50, "Show grid" and modified the Title, xLabel and yLabel.
  
  [[doc/Tutorials/PlotStatistics/menu_figure.png]]

 * Start the detection for some images. Data should gradually be added to the plot. After a while, you can have something like that. Pause the detection.

  [[doc/Tutorials/PlotStatistics/figure1_attributes.png]]

 * Now add a new statistic to the figure 1. Add "Memory update" and "Likelihood computation" of the "Timing" tab to figure 1.

  [[doc/Tutorials/PlotStatistics/stat_mem_update.png]]

 * Resume the detection for some iterations. You should see something like this (we disabled the grid).

  [[doc/Tutorials/PlotStatistics/figure1_3stats.png]]

 * For a better viewing of some curves, you may want to hide other curves. Click on the legend "Timing/Likelihood computation/ms". 

  [[doc/Tutorials/PlotStatistics/figure1_stat_disabled.png]]

 * Another thing you may want to do is to set a threshold in the figure. Lets create a new figure with the statistic "Highest hypothesis value". So we now have a figure 2.
  
  [[doc/Tutorials/PlotStatistics/stat_hypothesis_value.png]]

 * Open the context menu of the figure and select "Add line" -> "Horizontal line ...". 

  [[doc/Tutorials/PlotStatistics/menu_figure_add_line.png]]

 * A dialog appears and set a name for the threshold.

  [[doc/Tutorials/PlotStatistics/line_name.png]]

 * Another dialog appears to set the value.

  [[doc/Tutorials/PlotStatistics/line_value.png]]

 * The resulting figure 2.
 
  [[doc/Tutorials/PlotStatistics/figure2_thr.png]]

 * One last thing is about the "A posteriori PDF" panel opened at the beginning. If the detection has run for enough time, you should see a curve with some dots. A dot represents a location in the Working Memory. The dot "-1" represents the "No loop closure" hypothesis. You can select a dot (only in graphics view mode... see right-click menu) to show up the related image corresponding to this loop closure hypothesis.
  
  [[doc/Tutorials/PlotStatistics/pdf.png]]

### Copy curve data to the clipboard

* Right-click on the related legend item, then select "Copy curve data to the clipboard":

  [[doc/Tutorials/PlotStatistics/clipboard.png]]

  Pasting here (first line is x-axis and second line is y-axis): 
   ```bash
... 12 13 14 15 16 17 18 ...
... 234.833 263.742 250.608 281.034 267.032 271.951 262.003 ...
```

* To make sure to copy all acquired data, you should enable "Keep all data": 

 [[doc/Tutorials/PlotStatistics/keepalldata.png]]