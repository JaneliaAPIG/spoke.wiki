
# Algorithm Overview

Spoke is a consumer of the SpikeGLX data production software. It retrieves, processes, and displays data collected from a SpikeGLX data stream. Its role is to offer selective spike-triggered display modes not currently provided by SpikeGLX, as opposed to the standard continuous display for each channel provided by SpikeGLX. Some future work may also generalize this to other selective display modes, e.g. stimulus triggered. 

A MATLAB Timer object is used to process the SpikeGLX data stream one batch at a time, at a regular interval. The callback function is _zcbkTimerFcn()_. The processing pipeline is depicted here:
![image not found](https://raw.githubusercontent.com/wiki/JaneliaAPIG/spoke/images/Pipeline.png)

A couple of notes. First, the order of these steps is important. Second, the general approach taken is to be as memoryless as possible. In other words, little to no memory should be carried over from one timer iteration (i.e. one data stream batch) to the next. However, in some cases, some data must be carried over across iterations, as discussed below.

Following is a brief description of each step.

_Get Data_
Retrieve data from the SpikeGLX data stream, using the TCP/IP based MATLAB interface released as part of Spoke. 




## ASSORTED NOTES 

### Global Mean Subtraction
Needed for 1) RMS determination, 2) Plotting (plot units), 3) Spike detection

### Units of Processing
Processing is done in volts/bit through most of pipeline. Conversion to volts done only in spots where needed: threshold determination (if in volts units) & plotting (if in volts units).

### Volts vs RMS Cases
The properties {spikeAmpUnits,thresholdType} can each be 'volts' or 'rmsMultiple'. Each of the 4 cases has distinct uses and characteristics.

Case 1: {'volts','volts'}
* Use: Signal (peak heights) & noise levels (RMS) are consistent across channels 

Case 2: {'volts', 'rmsMultiple'}
* Use: Noise varies significantly across channels
* Characteristic: Threshold line differs per channel

Case 3: ('rmsMultiple', 'volts')
* Use: Signal (peak heights) varies significantly across channels
* Characteristic: Threshold line differs per channel

Case 4: ('rmsMultiple', 'rmsMultiple')
* Use: Noise & signal both vary significantly across channels




