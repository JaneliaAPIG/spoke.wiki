
# Algorithm Overview

Spoke is a consumer of the SpikeGLX data production software. It retrieves, processes, and displays data collected from a SpikeGLX data stream. Its role is to offer selective spike-triggered display modes not currently provided by SpikeGLX, as opposed to the standard continuous display for each channel provided by SpikeGLX. Some future work may also generalize this to other selective display modes, e.g. stimulus triggered. 

A MATLAB Timer object is used to process the SpikeGLX data stream one batch at a time, at a regular interval. The callback function is _zcbkTimerFcn()_. The processing pipeline is depicted here:
![image not found](https://raw.githubusercontent.com/wiki/JaneliaAPIG/spoke/images/Pipeline.png)




