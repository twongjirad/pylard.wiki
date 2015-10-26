How to use the OpDetDisplay Class

##  Available canvases

* self.wfplot: for the PMT waveforms
* self.pmtdiagram: ScatterPMT class which inherits from pyqtgraph.ScatterPlotItem.  The 2D PMT diagram. (scatter plot is in the pmt_map PlotItem.)
* self.time_window: CosmicWindow class inheriting from pyqtgraph.PlotItem.  Makes a diagram of the cosmic discriminator windows. This helps to navigate the windows in the entire 6.4 ms readout.