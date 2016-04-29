
# Algorithm Overview

Spoke is a consumer of the SpikeGLX data production software. It retrieves, processes, and displays data collected from a SpikeGLX data stream. Its role is to offer selective spike-triggered display modes not currently provided by SpikeGLX, as opposed to the standard continuous display for each channel provided by SpikeGLX. Some future work may also generalize this to other selective display modes, e.g. stimulus triggered. 

A MATLAB Timer object is used to process the SpikeGLX data stream one batch at a time, at a regular interval. The callback function is _zcbkTimerFcn()_. The processing pipeline is depicted here:
![image not found](https://raw.githubusercontent.com/wiki/JaneliaAPIG/spoke/images/Pipeline.png)

A couple of notes. First, the order of these steps is important. Second, the general approach taken is to be as memoryless as possible. In other words, little to no memory should be carried over from one timer iteration (i.e. one data stream batch) to the next. However, in some cases, some data must be carried over across iterations, as discussed below.

Following is a brief description of each step.

_Get Data_
Retrieve data from the SpikeGLX data stream, using the TCP/IP based MATLAB interface released as part of Spoke. 




## ASSORTED NOTES 

_Global Mean Subtraction_
Needed for 1) RMS determination, 2) Plotting (plot units), 3) Spike detection

_Units of Processing_
Processing is done in volts/bit through most of pipeline. Conversion to volts done only in spots where needed: threshold determination (if in volts units) & plotting (if in volts units).

_Volts vs RMS Cases_

Case notation: (spikeAmpUnits,thresholdType)

Case 1: ('volts','volts')
* Suitable if noise is consistent across channels 

Case 2: ('volts', 'rmsMultiple')
* Threshold line differs per channel
* Can compensate if noise varies significantly per channel

Case 3: ('rmsMultiple', 'volts')
* Threshold line differs per channel

Case 4: ('rmsMultiple', 'rmsMultiple')
* 




